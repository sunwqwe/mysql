# 锁笔记（四）：幻读——MVCC快照与innodb_snapshot_isolation实验

> 前置：[锁笔记（一）表级锁](./锁笔记%20（一）：%20表级锁全景——全局锁、MDL 革前与意向锁.md)、
> [锁笔记（二）行锁三兄弟](./锁笔记%20（二）：%20行锁三兄弟——记录锁、间隙锁与临键锁.md)、
> [锁笔记（三）死锁](./锁笔记%20（三）：%20死锁——成因、尸检与预防.md)
>
> 所有数据来自本地 MariaDB 双会话实测，非转述文档。

## 一、要验证的命题

> REPEATABLE READ 隔离级别下，一次 `FOR UPDATE` 当前读之后，
> 后续的快照读是否还能看到"建快照那一刻"的世界？

MariaDB 11.6 引入 `innodb_snapshot_isolation`，**11.8 起默认 ON**。
它的真实语义是：**「当前读是否允许推进快照边界」**——
ON 反而是在放松快照隔离，OFF 才是教科书级的可重复读。

## 二、实验环境

| 项目 | 值 |
|---|---|
| 数据库 | MariaDB（InnoDB） |
| 隔离级别 | `REPEATABLE-READ`（双会话一致） |
| 开关 | `innodb_snapshot_isolation`，ON / OFF 各跑一轮 |
| 测试表 | `lock_demo`，主键 `id`，初始 5 行 |
| 会话 | A（观察者）/ B（写入者） |

## 三、时序铁律

```
A 建快照 (COUNT=5)  →  B 插入+提交 (COUNT=6)  →  A 三连读
```

**A 的建快照读必须是全局第一个动作**。任何一步顺序颠倒，实验作废
（本次实验前四轮全部翻车于此：B 的插入跑在 A 建快照之前）。

## 四、完整实验命令（可直接复制执行）

### 4.0 环境验证（每轮必做，状态不能假设必须查询）

```sql
-- A、B 各自执行
SHOW VARIABLES LIKE 'innodb_snapshot_isolation';
SELECT @@transaction_isolation;
SELECT @@autocommit;
```

### 4.1 清场（五条，依次执行）

```sql
A> COMMIT;
A> SET autocommit = 1;
B> SET autocommit = 1;
A> DELETE FROM lock_demo WHERE id = 25;   -- 预期 1 row affected
A> SELECT COUNT(*) FROM lock_demo;        -- 必须 = 5，不是 5 就停
```

### 4.2 阶段①：A 建快照（B 保持空闲，什么都别做！）

```sql
A> SET autocommit = 0;
A> SELECT @@autocommit;                   -- 必须 = 0
A> SELECT COUNT(*) FROM lock_demo;        -- 🔑 必须 = 5
```

这一刻 A 的 ReadView 已定格在「幻影不存在」的状态。
**读到 6 就停，贴出排查，不要继续。**

### 4.3 阶段②：B 插入幻影（A 的 5 确认后才轮到 B）

```sql
B> SET autocommit = 0;
B> SELECT @@autocommit;                   -- 必须 = 0
B> INSERT INTO lock_demo VALUES (25, '幻影');   -- 预期 1 row affected
B> COMMIT;
B> SELECT COUNT(*) FROM lock_demo;        -- 必须 = 6
```

### 4.4 阶段③：A 三连读（B 的 6 确认后回 A）

```sql
A> SELECT COUNT(*) FROM lock_demo;             -- ① 纯快照读
A> SELECT COUNT(*) FROM lock_demo FOR UPDATE;  -- ② 当前读（加锁）
A> SELECT COUNT(*) FROM lock_demo;             -- ③ 复读（判决点）
A> SHOW ENGINE INNODB STATUS\G                 -- 在 COMMIT 之前拍！
```

STATUS 输出很长，重点找 `TRANSACTIONS` 段里 `Trx read view` 附近几行。

### 4.5 收尾

```sql
A> COMMIT;
A> SET autocommit = 1;
A> SET SESSION innodb_snapshot_isolation = ON;

B> SET autocommit = 1;
B> SET SESSION innodb_snapshot_isolation = ON;
B> DELETE FROM lock_demo WHERE id = 25;   -- 1 row affected
B> SELECT COUNT(*) FROM lock_demo;        -- 回到 5
```

## 五、实验数据

| 模式 | ① 快照读 | ② 当前读 FOR UPDATE | ③ 复读 |
|---|---|---|---|
| **ON**（11.8+ 默认） | 5 | 6 | **6** |
| **OFF**（传统行为） | 5 | 6 | **5** |

## 六、InnoDB STATUS 关键证据

OFF 模式下，A 刚做完 FOR UPDATE、手握 7 把行锁，read view 边界纹丝未动：

```
---TRANSACTION 1100846, ACTIVE 142 sec, 2 lock struct(s), 7 row lock(s)
    Trx read view will not see trx with id >= 1100842, sees < 1100842
```

- `7 row lock(s)`：证明②确实走了当前读加锁路径（5 行记录 + 间隙/supremum）
- `sees < 1100842`：read view 边界在加锁后**没有推进**——这正是③=5 的底层原因
- 第二条活跃事务是 B 在 COMMIT 后因 `autocommit=0` 挂着的新读事务，
  边界 `sees < 1100846` 包含幻影，所以它看到 6

## 七、结论

1. **两种模式下，纯快照读都防幻读**（① 恒为 5）——
   MVCC + ReadView 的基本盘不受此开关影响。
2. **分水岭在「当前读之后」**：
   - ON：FOR UPDATE 会推进 ReadView 边界到最新，
     后续快照读"看到"幻影（③=6），RR 语义被打破
   - OFF：ReadView 严格不可变，当前读拿了锁、见了真数据，
     但快照不受污染（③=5）
3. **反直觉**：OFF 反而是更"教科书"的可重复读。
   该参数的真实语义是「当前读是否允许推进快照」——
   ON 实际上是在**放松**快照隔离，而非加强。

## 八、方法论（双会话并发实验通用规范）

1. **时序本身就是变量**：观察者的快照建立必须是第一个动作，结果要明文验证
2. **状态不能假设，必须查询**：`autocommit`、隔离级别、开关参数，
   每轮都要 `SELECT @@xxx` / `SHOW VARIABLES` 看实际值，而不是"以为"
3. **中间数字不符就停表**：闸门数字异常应立即停止排查，不带病继续
4. **逐段确认，不抢跑**：多阶段实验分四段执行，
   每段结果确认后再进入下一段——连续抢跑是最常见的翻车原因

## 参考

- Percona Blog: *MariaDB's Snapshot Isolation: A Fix That Breaks More Than It Fixes*
- Jepsen: *MySQL 8.0.34 isolation anomalies analysis*
- [MariaDB InnoDB System Variables](https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-system-variables)
