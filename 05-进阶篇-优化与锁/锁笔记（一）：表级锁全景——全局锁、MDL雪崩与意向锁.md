# 锁笔记（一）：表级锁全景——全局锁、MDL 雪崩与意向锁

> 环境：MariaDB 13 / emp 20 万行 / 三会话（A、B、C）实测
> 前情：update 优化篇实锤行锁三查铁律，本节补齐表级以上的锁体系

## 0. 锁的全景图

```
MySQL/MariaDB 锁体系
├── 全局锁       FTWRL，全库只读（备份）
├── 表级锁
│   ├── 表锁     LOCK TABLES READ/WRITE（显式）
│   ├── MDL      自动加：DML→SHARED_*，DDL→EXCLUSIVE
│   └── 意向锁   IS/IX，行锁的路标，自动加
└── 行级锁（InnoDB，下节）
    ├── 记录锁   Record Lock（update 篇实锤）
    ├── 间隙锁   Gap Lock
    └── 临键锁   Next-Key Lock
```

粒度规律：粗锁开销小并发差，细锁开销大并发好。MyISAM 只有表锁，InnoDB 行锁为主。

## 1. 全局锁实验

```sql
A> FLUSH TABLES WITH READ LOCK;
B> SELECT COUNT(*) FROM emp;          -- ✅ 秒过（读放行）
B> INSERT ... VALUES(300001, ...);    -- ⏳ 卡 69.272s
A> SHOW PROCESSLIST;
-- B: Query, Waiting for backup lock   ← MariaDB 字样！
-- （MySQL 是 Waiting for global read lock）
A> SELECT * FROM information_schema.INNODB_TRX\G   -- Empty set！
-- 全局锁/MDL 在 InnoDB 事务层之上，INNODB_TRX 看不到
A> UNLOCK TABLES;                     -- B 放行
```

**要点**：
- 全局锁卡**写**放**读**——方向与行锁相反
- `Waiting for backup lock` = MariaDB 的全局锁等待指纹
- `lock_wait_timeout` 默认 **86400s（一天）**——元数据类锁几乎不超时，比行锁（50s）危险得多
- 生产备份用 `mysqldump --single-transaction`（MVCC 快照），不再 FTWRL

## 2. MDL 三会话雪崩（本节精华）

```sql
A> SET autocommit = 0;
A> UPDATE emp SET salary = salary + 1 WHERE id = 5;   -- 挂住，持 SHARED_WRITE MDL
B> ALTER TABLE emp ADD COLUMN age INT DEFAULT 0;      -- ⏳ 卡 3min27s
C> SELECT * FROM emp WHERE id = 5;                    -- ⏳ 无辜卡 54.989s！
A> SHOW PROCESSLIST;
-- B: Waiting for table metadata lock (alter)
-- C: Waiting for table metadata lock (select)  ← 雪崩铁证
A> COMMIT;
-- B 的 ALTER 立即执行；C 的 SELECT 隠约间放行
-- 且 C 的结果里已带 age 列 → 证明 C 排在 ALTER 之后执行（FIFO 防饿死）
```

**机制**：MDL 持续到**事务结束**；EXCLUSIVE 请求入队后，后来的 SHARED_READ 也不能插队（防饿死）→ **一个未提交事务 + 一个 DDL = 全表读写停摆**。

**生产防御三件套**：
1. DDL 前查 `INNODB_TRX trx_started` 找长事务
2. DDL 会话先 `SET SESSION lock_wait_timeout = 5;` 快速失败不堵队列
3. 加列用 `ALGORITHM=INSTANT`（MariaDB 10.3+），MDL 窗口极短

## 3. 携向锁实验

```sql
A> SET autocommit = 0;
A> UPDATE emp SET salary = salary + 1 WHERE id = 100000;  -- 挂住
A> SHOW ENGINE INNODB STATUS\G
-- TRANSACTION 1100754, ACTIVE 23 sec
-- 2 lock struct(s), heap size 1120, 1 row lock(s)
-- ↑ 2 structs = 表级 IX + 行级 X；对比无索引 update 的 579 structs

B> UPDATE ... id = 200000;   -- ✅ 秒过：IX 互相兼容，不挡行操作
B> LOCK TABLES emp WRITE;    -- ⏳ 卡 23.760s
A> COMMIT;                   -- B 立即通过
```

**要点**：
- 行锁之前**必先加表级意向锁**（加 S 行锁前加 IS，加 X 行锁前加 IX）
- 意向锁之间全兼容（IS↔IX 皆可），**只和表级 S/X 冲突**
- 作用：表锁申请时看一眼表级 IX 即知有行锁，**不用逐行检查**——「路标」
- `lock_wait_timeout=86400` 解释了为什么 MDL/表锁等待不报 1205：那是行锁的参数

## 4. 速查表

| 锁类型 | 粒度 | 加锁 | 攒续到 | 卡谁 | 指纹 State |
|---|---|---|---| changes | --- |
| 全局锁 | 库 | FTWRL 显式 | UNLOCK/断连 | 所有写 | `Waiting for backup lock` |
| 表锁 | 表 | LOCK TABLES | UNLOCK | 按模式 | `Waiting for table metadata lock` |
| MDL | speed | 自动 | **事务结束** | DDL↔DML | 同上，三会话雪崩 |
| 意向锁 | 表 | 自动（行锁前置） |  tries事务结束 | 只挡表级 S/X | STATUS 里 `IX lock` |
| 行锁 | speed | 自动 | 试图事务结束 | 同行写 | `INNOC_DB_TRX` LOCK WAIT |

一句话总结：**全局锁保备份、MDL 保结构、意向锁保「表锁判定不扫全表」**；行锁是 InnoDB 并发主战场（下节）。
