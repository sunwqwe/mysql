# SQL 优化实验手册：update 优化——行锁实证

> 环境：MariaDB 13 / emp 表 20 万行 / 双 SSH 会话
> 用法：开两个终端登录 MariaDB，分别贴 A / B 段命令，按序号交替执行
> ⚠️ 全程铁律：**动手前 `SELECT @@autocommit` 必须 = 0**（`SET` 是会话级，收尾恢复 1 后下一轮必须重设）

---

## 0. 环境准备

### 0.1 会话标记（区分 A/B 窗口）

```bash
# 终端 1 登录即标记
mariadb -u root -p --prompt="A> " demo

# 终端 2
mariadb -u root -p --prompt="B> " demo
```

或登录后临时改：

```sql
-- A 窗口
prompt A>
-- B 窗口
prompt B>
```

### 0.2 记录连接 ID（排查锁等待时对号入座的钥匙）

```sql
-- A 执行，记下结果（假设 3）
SELECT CONNECTION_ID();

-- B 执行，记下结果（假设 4）
SELECT CONNECTION_ID();
```

### 0.3 确认锁超时参数

```sql
SELECT @@innodb_lock_wait_timeout;   -- 默认 50（秒）
```

---

## 1. 实验①：行锁的正确姿势——异行不挡、同行排队

### 1.1 关闭自动提交（两边都做，缺一不可）

```sql
-- ========== 会话 A ==========
SET autocommit = 0;
SELECT @@autocommit;    -- 必须看到 0 再往下走

-- ========== 会话 B ==========
SET autocommit = 0;
SELECT @@autocommit;    -- 必须看到 0 再往下走
```

### 1.2 A 锁定 id=100000，挂住不提交

```sql
-- ========== 会话 A ==========
UPDATE emp SET salary = salary + 1 WHERE id = 100000;
-- Query OK, 1 row affected —— 不 COMMIT，行锁挂着
```

### 1.3 B 更新不同的行 → 预期顺利

```sql
-- ========== 会话 B ==========
UPDATE emp SET salary = salary + 1 WHERE id = 200000;
-- Query OK, 1 row affected ✅ 不同行互不干扰
```

### 1.4 B 撞同一行 → 预期卡 50s 报错

```sql
-- ========== 会话 B ==========
UPDATE emp SET salary = salary + 1 WHERE id = 100000;
-- ⏳ 卡住约 50 秒后：
-- ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

### 1.5 B 卡住期间，回 A 跑排查三板斧

```sql
-- ========== 会话 A（趁 B 还在等锁）==========

-- ① 看等锁的会话：B 的 Command=Query，State 含等待字样
SHOW PROCESSLIST;

-- ② 看事务状态：A=RUNNING（持锁），B=LOCK WAIT（等锁）
SELECT trx_mysql_thread_id, trx_state, trx_rows_locked, trx_started
FROM information_schema.INNODB_TRX\G
-- 注意：\G 后面不要跟分号，\G 本身就是结束符

-- ③ 看锁结构明细（TRANSACTIONS 段找 LOCK WAIT 字样）
SHOW ENGINE INNODB STATUS\G
```

### 1.6 A 普通读不受锁影响（MVCC 快照读）

```sql
-- ========== 会话 A ==========
SELECT COUNT(*) FROM emp WHERE dept_id = 1;
-- 顺利返回 ✅ 普通 SELECT 不加锁，呼应 MVCC
```

### 1.7 解锁收尾

```sql
-- ========== 会话 A ==========
COMMIT;    -- 释放行锁

-- ========== 会话 B ==========
-- 若还在 50s 内，卡住的 UPDATE 立即返回；已超时则重跑一次即可
COMMIT;
```

> MariaDB 10.5+ 已移除 INNODB_LOCKS / INNODB_LOCK_WAITS 表，排查只用 INNODB_TRX。

---

## 2. 实验②：无索引 WHERE 的"表锁"真相

### 2.1 清场（防上一轮残留事务）

```sql
-- ========== 会话 A ==========
SELECT * FROM information_schema.INNODB_TRX\G
-- 必须 Empty set 才继续；有残留就 COMMIT / ROLLBACK
```

### 2.2 A 用无索引的 name 条件 update，挂住

```sql
-- ========== 会话 A ==========
SET autocommit = 0;
SELECT @@autocommit;

UPDATE emp SET salary = salary + 1 WHERE name = '员工5';
-- Query OK, 1 row affected（耗时约 0.2~0.4s：全表扫描 20 万行）
-- 只改 1 行，但全扫时逐行加锁！不 COMMIT

-- 看名义锁数：
SELECT trx_mysql_thread_id, trx_state, trx_rows_locked
FROM information_schema.INNODB_TRX\G
-- 预期 trx_rows_locked ≈ 200578 ← 只改 1 行，名义锁了全表！

-- 看真实锁结构：
SHOW ENGINE INNODB STATUS\G
-- TRANSACTIONS 段预期：
-- 579 lock struct(s), heap size 90144, 200578 row lock(s)
```

### 2.3 B 更新非匹配行 → 实测顺利（证伪关键①）

```sql
-- ========== 会话 B ==========
SET autocommit = 0;
SELECT @@autocommit;

UPDATE emp SET salary = salary + 1 WHERE id = 200000;
-- 实测：Query OK 秒过！
-- 教材说"锁全表谁动谁卡"，但 InnoDB 对 WHERE 不匹配的行
-- 判断后当场释放锁，真正持有的只有匹配行（id=5）
```

### 2.4 B 更新匹配行 id=5 → 预期卡死（证伪关键②）

```sql
-- ========== 会话 B ==========
UPDATE emp SET salary = salary + 1 WHERE id = 5;
-- ⏳ 预期卡死！id=5 就是 name='员工5' 那一行
-- （id=999999 不存在，无锁可撞，别用不存在的行做实验）
```

### 2.5 B 卡住期间，回 A 截 LOCK WAIT 证据

```sql
-- ========== 会话 A ==========
SELECT trx_mysql_thread_id, trx_state, trx_rows_locked, trx_started
FROM information_schema.INNODB_TRX\G
-- 预期两条事务：
--   A：RUNNING，200578 行锁
--   B：LOCK WAIT ← 等锁状态实锤
SHOW PROCESSLIST;
-- B 的 Command=Query（正在等锁，区别于已执行完的 Sleep）
```

### 2.6 解锁收尾

```sql
-- ========== 会话 A ==========
COMMIT;    -- B 的 UPDATE 立即通过（耗时 = 等待时长，如 11.786s）

-- ========== 会话 B ==========
COMMIT;
```

---

## 3. 实验③：建索引后锁范围收敛（对照组）

### 3.1 建索引前先清场（防 MDL 阻塞 DDL）

```sql
-- ========== 会话 A ==========
SELECT * FROM information_schema.INNODB_TRX\G
-- 必须 Empty set！
-- 教训：未提交事务持有表级 MDL（元数据锁），
-- 连 CREATE INDEX 都会被卡死——行锁之外的第二种锁
```

### 3.2 建索引

```sql
-- ========== 会话 A ==========
CREATE INDEX idx_name ON emp(name);
-- Query OK，顺利建成
```

### 3.3 A 再挂同样的锁，看真实锁数

```sql
-- ========== 会话 A ==========
SET autocommit = 0;
SELECT @@autocommit;

UPDATE emp SET salary = salary + 1 WHERE name = '员工5';
-- Query OK（耗时约 0.001s，vs 无索引的 0.2s，快 200 倍）
-- 注意别手滑写成 salary = salary + salary + 1（会把工资翻倍 😄）

SHOW ENGINE INNODB STATUS\G
-- 预期：
-- 4 lock struct(s), heap size 1120, 3 row lock(s)
-- vs 无索引：579 structs / 90144 / 200578 —— 锁范围收敛全指标碾压

SELECT trx_rows_locked FROM information_schema.INNODB_TRX\G
-- 预期 ≈3（近似计数；真实持锁看 SHOW ENGINE INNODB STATUS）
```

### 3.4 B 更新其他行 → 预期顺利

```sql
-- ========== 会话 B ==========
SET autocommit = 0;
SELECT @@autocommit;

UPDATE emp SET salary = salary + 1 WHERE id = 200000;
-- Query OK，顺利通过 ✅
```

### 3.5 最终收尾

```sql
-- ========== 会话 A ==========
COMMIT;
SET autocommit = 1;

-- ========== 会话 B ==========
COMMIT;
SET autocommit = 1;
```

---

## 4. 实测数据汇总

| 场景 | A 持锁 | B 的操作 | B 的结果 |
|---|---|---|---|
| 主键点更新 id=100000 | 1 行 | UPDATE id=200000 | 秒过 ✅ |
| 主键点更新 id=100000 | 1 行 | UPDATE id=100000 | 卡 50s → ERROR 1205 |
| 无索引 name='员工5' | 名义 200578 行（真实 1 行） | UPDATE id=200000（非匹配） | **秒过**（非匹配行锁当场释放） |
| 无索引 name='员工5' | 同上 | UPDATE id=5（匹配行） | **卡死**，A COMMIT 后通过（实测 11.786s） |
| 有 idx_name | 真实 3 行（4 structs） | UPDATE id=200000 | 秒过 ✅ |

## 5. 结论

1. **update/delete 的 WHERE 条件必须走索引**：
   - 扫描代价：全扫 0.2s vs 索引 0.001s（200 倍）
   - 锁开销：579 锁结构/90KB 堆 vs 4 个/1KB
   - 老版本/特殊隔离级别仍有全锁风险
2. **"行锁升级表锁"在 MariaDB 13 实测不成立**：非匹配行锁当场释放，真锁只有匹配行；`trx_rows_locked` 是"获取过的锁数"不是"当前持有数"
3. **未提交事务会阻塞 DDL**（MDL 元数据锁），建索引前先查 `INNODB_TRX`
4. **锁等待排查链路**：ERROR 1205 → `SHOW PROCESSLIST` 找 Query 状态会话 → `INNODB_TRX` 看 `trx_mysql_thread_id`（= `CONNECTION_ID()`）定持锁者 → `SHOW ENGINE INNODB STATUS` 看锁链

## 6. 翻车记录（比结论更值钱）

| 翻车 | 现象 | 根因 | 铁律 |
|---|---|---|---|
| autocommit 没关 | B 秒过不卡 | 收尾恢复了 autocommit=1，下轮忘重设；UPDATE 自动提交即放锁 | 动手前 `SELECT @@autocommit` 必须 = 0 |
| 测试行不存在 | UPDATE id=999999 秒过 | emp 只有 20 万行，无锁可撞 | 测试行先 SELECT 确认存在 |
| CREATE INDEX 卡死被 Ctrl-C | DDL 挂起 | 未提交事务持表级 MDL | DDL 前查 `INNODB_TRX` 清长事务 |
| `INNODB_TRX\G;` 报错 | ERROR: No query specified | `\G` 本身是结束符 | `\G` 后不跟分号 |
| salary 手滑 | 工资被翻倍 +1 | 写成 `salary + salary + 1` | update 语句执行前读一遍 SET 子句 |
