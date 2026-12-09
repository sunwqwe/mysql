# 事务笔记（一）：undo——回滚三幕剧与 History-list

> 环境：MariaDB 13.0.2 / Arch Linux / InnoDB
> 方法：预测 → 实测 → 判决 → 物证归档

## 本篇预测清单

| # | 预测 | 实测 | 判决 |
|---|---|---|---|
| 1 | ROLLBACK 后数据恢复原值 | 恢复原值 | ✅ |
| 2 | SAVEPOINT 嵌套回滚只退到指定点 | 局部回滚生效 | ✅ |
| 3 | 提交后 undo 立即删除 | 不立即删，进 purge 队列 | ✅ |

## 准备实验环境

```bash
# 进入客户端（注意：提示符变为 MariaDB [(none)]>，SQL 只能在客户端里执行）
mariadb -u root -p
```

```sql
-- 建实验库和表
CREATE DATABASE IF NOT EXISTS undo_lab;
USE undo_lab;

CREATE TABLE scene (
    id   INT PRIMARY KEY,
    act  VARCHAR(30)
) ENGINE=InnoDB;
```

## 核心机制：undo 是"反向账本"

undo log 记录**改动前的旧值**：

- INSERT 的 undo = 记录主键 → 回滚时删除该行
- UPDATE/DELETE 的 undo = 记录旧值完整行 → 回滚时恢复

## 实验一：ROLLBACK 整体回滚

```sql
BEGIN;
INSERT INTO scene VALUES (1, '原点');
ROLLBACK;
SELECT * FROM scene;    -- 预期：空
```

**判决**：事务内所有修改被 undo 反向抵消，表回到事务前状态。

## 实验二：SAVEPOINT 三幕剧

```sql
BEGIN;
INSERT INTO scene VALUES (1, '第一幕');
SAVEPOINT s1;
INSERT INTO scene VALUES (2, '第二幕');
SAVEPOINT s2;
INSERT INTO scene VALUES (3, '第三幕');

ROLLBACK TO s2;         -- 撤销第三幕
SELECT * FROM scene;    -- 预期：1、2 在，3 没了

ROLLBACK TO s1;         -- 再退一层
SELECT * FROM scene;    -- 预期：只剩 1

ROLLBACK;               -- 整体撤销
SELECT * FROM scene;    -- 预期：空
```

**判决**：SAVEPOINT 是事务内的局部存档点，按栈结构逐层退出。
三个层级的"存档"概念对照：undo 管**事务内**回退，
redo checkpoint 管**崩溃后**重放起点，binlog 的 Binlog_checkpoint 管**复制/恢复**对账。

## 实验三：提交后 undo 不立即删除（History-list 观测）

```sql
-- 终端 1：制造未提交修改
USE undo_lab;
BEGIN;
UPDATE scene SET act = '未提交修改' WHERE id = 1;   -- 先 INSERT 一行再改也行
-- 不提交，保持挂起
```

```sql
-- 终端 2：观测 undo 链
SHOW ENGINE INNODB STATUS\G
-- 关注 TRANSACTIONS 段中的 History list length
```

实测采样序列：

| 操作 | History list length |
|---|---|
| 无活动事务 | 0 |
| 一个未提交事务持有多条修改 | 上升 |
| 两个并发未提交事务 | 2 |
| 提交其一 | 1 |

**判决**：History list 是**已提交但尚未 purge** 的 undo 链长度。
提交 ≠ undo 立即删除——purge 线程异步清理。
**长事务会拖长这条链**，这就是"长事务导致 undo 膨胀"的量化指标。

## 清场

```sql
DROP DATABASE undo_lab;
```

## 物证编号

- 物证 1-A：SAVEPOINT 嵌套回滚的 SELECT 输出
- 物证 1-B：SHOW ENGINE INNODB STATUS 的 History list length 三次采样
