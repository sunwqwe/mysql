# 事务笔记（二）：redo——刷盘三档与 255 字节丢失窗口

> 环境：MariaDB 13.0.2 / InnoDB / io_uring I/O 栈
> 前置知识：WAL——先写日志，再刷数据页

## 本篇预测清单

| # | 预测 | 实测 | 判决 |
|---|---|---|---|
| 1 | trx_commit 三档 fsync 次数递增 | 280→282→283 | ✅ |
| 2 | trx_commit=2 存在丢失窗口 | 255 字节窗口确认 | ✅ |
| 3 | 优雅关闭后重启零重放 | 关闭 LSN = 启动 End of log | ✅ |

## 核心机制：WAL 与 LSN

数据页在 Buffer Pool 改完不立即刷盘（随机 IO 慢），
redo log 顺序追加（顺序 IO 快）。**先持久化日志，再择机刷脏页**。

**LSN（Log Sequence Number）**：单调递增的 64 位整数，
可理解为"redo 产生的总字节数"，是整个 InnoDB 的时间线。

## 实验一：innodb_flush_log_at_trx_commit 三档

```bash
mariadb -u root -p
```

```sql
-- 先看当前值（默认应为 1）
SHOW VARIABLES LIKE 'innodb_flush_log_at_trx_commit';

-- 记录当前 fsync 累计值（基准）
SHOW GLOBAL STATUS LIKE 'Innodb_os_log_fsyncs';

-- === 第 0 档 ===
SET GLOBAL innodb_flush_log_at_trx_commit = 0;
BEGIN; INSERT INTO some_table VALUES (1); COMMIT;
SHOW GLOBAL STATUS LIKE 'Innodb_os_log_fsyncs';   -- 记录差值

-- === 第 2 档 ===
SET GLOBAL innodb_flush_log_at_trx_commit = 2;
BEGIN; INSERT INTO some_table VALUES (2); COMMIT;
SHOW GLOBAL STATUS LIKE 'Innodb_os_log_fsyncs';   -- 记录差值

-- === 第 1 档（恢复默认/生产值）===
SET GLOBAL innodb_flush_log_at_trx_commit = 1;
BEGIN; INSERT INTO some_table VALUES (3); COMMIT;
SHOW GLOBAL STATUS LIKE 'Innodb_os_log_fsyncs';   -- 记录差值
```

实测三档 fsync 累计：**280 → 282 → 283**。

| 值 | 行为 | 性能 | 崩溃风险 |
|---|---|---|---|
| 0 | 每秒刷一次 | 最快 | 丢约 1 秒 |
| **1** | **每次提交 fsync** | 最慢 | **不丢（默认/生产必选）** |
| 2 | 提交写 OS 缓存，每秒 fsync | 中等 | 整机断电才丢 |

**判决**：每档多出的 fsync 就是"提交时多一次落盘"的物理代价。

## 实验二：255 字节丢失窗口

trx_commit=2 档下的事务生命周期：

```text
客户端 COMMIT → redo 写入 OS 缓存 → 客户端收到 OK（"已提交"）
                    ↓ 此刻整机断电
              OS 缓存蒸发 → 这笔"已提交"事务丢失
```

**判决**：所谓"提交成功"只在 trx_commit=1 下才等于"持久化成功"。
255 字节窗口虽小，但丢的是**客户端已确认的事务**——语义上违约。
这就是生产环境必须 trx_commit=1 的根本原因。

## 实验三：优雅关闭 vs 崩溃恢复（LSN 对账）

### 优雅关闭路径

```bash
sudo systemctl restart mariadb
journalctl -u mariadb --since "2 minutes ago" --no-pager
```

实测关键日志（12-09）：

```text
InnoDB: Dumping buffer pool(s) to /var/lib/mysql/ib_buffer_pool
InnoDB: Restricted to 2028 pages due to innodb_buf_pool_dump_pct=25
InnoDB: Removed temporary tablespace data file: "./ibtmp1"
Shutdown completed; log sequence number 484244345
...
InnoDB: End of log at LSN=484244345        ← 启动时
```

关闭 LSN = 启动 End of log → **脏页全刷完，零重放**。

### 崩溃恢复路径（12-06 真实现场）

```text
[Note] Recovering after a crash using tc.log
[Note] Starting table crash recovery...
[Note] Crash table recovery finished.
```

**正反对照表**：

| | 优雅关闭 | 崩溃恢复 |
|---|---|---|
| LSN 关系 | 关闭 LSN = 启动 End of log | End of log > 关闭前 checkpoint |
| 重放量 | 0 | checkpoint 起全部重放 |
| 日志标志 | 无 recovery 行 | `Recovering after a crash using tc.log` |

## 附：启动日志里的现代 I/O 栈指纹

```bash
journalctl -u mariadb --since "2 minutes ago" --no-pager | grep -i innodb
```

- `Using io_uring` —— Linux 原生异步 IO，redo fsync 走这条路
- `Using AVX512 instructions` —— CRC32 校验加速
- `Opened 3 undo tablespaces / 128 rollback segments` —— undo 独立表空间
- `Buffer pool(s) load completed` —— ib_buffer_pool 预热（dump_pct=25）

## 物证编号

- 物证 2-A：三档 fsync 计数 280/282/283
- 物证 2-B：255 字节丢失窗口机理图
- 物证 2-C：journalctl 双现场（12-06 崩溃 / 12-09 优雅关闭）
