# SQL 优化（七）：count 优化——NULL 语义 5000 行分毫实锤与最窄索引树

> 道具复用 join 优化节的 emp 20 万行（idx_dept_id 在场）。
> 本篇四大收获：四种 COUNT 写法同一计划、COUNT(字段) 的 NULL 语义精确实锤、
> 最窄索引树选型、SHOW TABLE STATUS 行数估算真相。

## 〇、实验命令复现（完整版，可整段粘贴）

### 0.1 道具复用说明

emp 表 20 万行 + idx_dept_id 索引，建表与灌数见《SQL 优化（六）：join 优化》0.1 节。
注意：本轮灌数时 name/salary 每行都有值（无 NULL），这是"彩蛋哑火"的原因（发现 2）。

### 0.2 实验①：四种写法横向对比

```sql
USE demo;
SET profiling = 1;

-- 每种跑两遍（第一遍冷缓存，看第二遍）
SELECT COUNT(*)    FROM emp;    -- 200000
SELECT COUNT(1)    FROM emp;    -- 200000
SELECT COUNT(id)   FROM emp;    -- 200000
SELECT COUNT(name) FROM emp;    -- 200000（道具无 NULL，彩蛋哑火）
SELECT COUNT(salary) FROM emp;  -- 200000

SELECT COUNT(*)    FROM emp;    -- 200000
SELECT COUNT(1)    FROM emp;    -- 200000
SELECT COUNT(id)   FROM emp;    -- 200000
SELECT COUNT(name) FROM emp;    -- 200000
SELECT COUNT(salary) FROM emp;  -- 200000
```

实测耗时（第二轮）：38.5 / 41.3 / 42.9 / 40.0 ms——**同一量级，无本质差异**。

### 0.3 实验②：EXPLAIN 揭秘——各写法走哪个索引

```sql
EXPLAIN SELECT COUNT(*)    FROM emp;
EXPLAIN SELECT COUNT(1)    FROM emp;
EXPLAIN SELECT COUNT(id)   FROM emp;
EXPLAIN SELECT COUNT(salary) FROM emp;
```

实测：
- 前三者**逐字节相同**：`type=index, key=idx_dept_id, key_len=5, Extra=Using index`
- `COUNT(salary)`：`type=ALL, key=NULL`——被迫全扫

### 0.4 实验③：带条件的 count

```sql
EXPLAIN SELECT COUNT(*) FROM emp WHERE dept_id = 5;
SELECT COUNT(*) FROM emp WHERE dept_id = 5;      -- 208

EXPLAIN SELECT COUNT(*) FROM emp WHERE salary > 15000;
SELECT COUNT(*) FROM emp WHERE salary >15000;    -- 58632
```

实测：dept_id 走 `ref + Using index`，**0.7 ms**；salary 无索引 ALL 全扫 42.4ms——**60 倍差距**。

### 0.5 实验④：NULL 语义实锤（彩蛋正确触发姿势）

```sql
-- 造 NULL：前 5000 行 name 置空
UPDATE emp SET name = NULL WHERE id <= 5000;   -- 5000 rows affected

SELECT COUNT(*), COUNT(name) FROM emp;
-- 实测：200000 vs 195000 —— 精确少 5000，分毫不差！

EXPLAIN SELECT COUNT(name) FROM emp;
-- 实测：type=ALL，且 Extra 为空（连 Using where 都没有——必须真读字段判 NULL）

SELECT COUNT(name) FROM emp;    -- 195000

-- 联动彩蛋：InnoDB 行数是估算值
SHOW TABLE STATUS LIKE 'emp'\G
-- 实测：Rows = 199641（≠ 200000，差 359 行，索引采样估算）

-- 恢复道具
UPDATE emp SET name = CONCAT('员工', id) WHERE id <= 5000;
SELECT COUNT(name) FROM emp;    -- 200000，精确复原
```

## 一、实测成绩单（SHOW PROFILES 汇总）

| 写法/条件 | 结果 | EXPLAIN 关键 | 耗时 |
|---|---|---|---|
| `COUNT(*)` | 200000 | index, idx_dept_id, Using index | 38~65ms |
| `COUNT(1)` | 200000 | 同上（逐字节相同） | 38.5ms |
| `COUNT(id)` | 200000 | **同上，没走 PRIMARY** | 41.3ms |
| `COUNT(name)` 无 NULL | 200000 | （道具干净，等价全表非空列） | 42.9ms |
| `COUNT(salary)` | 200000 | **ALL 全扫**（salary 无索引） | 40~48ms |
| `COUNT(name)` 造 5000 NULL | **195000** | ALL，Extra 空 | 44ms |
| `WHERE dept_id=5` | 208 | ref + Using index | **0.7ms** |
| `WHERE salary>15000` | 58632 | ALL + Using where | 42.4ms |

## 二、核心发现 1️⃣：四种写法一个计划——"最窄索引树"选型实锤

`COUNT(*)`、`COUNT(1)`、`COUNT(id)` 三份 EXPLAIN 逐字节相同：**全部走 idx_dept_id，没人走 PRIMARY**。

- count 只需沿某棵索引树数条目，**不回表**
- InnoDB 选树原则：**挑最窄的**——idx_dept_id（int+PK，key_len=5）远窄于聚簇索引（整行）
- `COUNT(id)` 虽带字段名，但 id 是 PK **不可能为 NULL**，优化器直接当 `COUNT(*)` 处理

**结论：`COUNT(*)` 和 `COUNT(1)` 性能完全相同（官方文档背书），
日常统一用 `COUNT(*)`，没有更快一说。**

## 三、核心发现 2️⃣：COUNT(字段) 的语义陷阱——数的是"非 NULL"，不是行数

彩蛋哑火复盘：首轮 `COUNT(name)` 也返回 200000，因为**道具里根本没有 NULL**（灌数时每行都有值）。
这暴露了真实的坑：数据干净时 `COUNT(字段)` 与 `COUNT(*)` 结果相同，让人误以为二者等价。

造 5000 个 NULL 后真相大白：

```
COUNT(*)     = 200000   （行数）
COUNT(name)  = 195000   （非 NULL 值个数，200000 - 5000 分毫不差）
```

**生产教训：统计行数用 `COUNT(*)`；`COUNT(字段)` 只在"统计有效值个数"时才用。
字段允许 NULL 时混用二者，就是"报表对不上账"类 bug 的经典来源。**

## 四、核心发现 3️⃣：COUNT(salary) 的 ALL——为什么连 Using where 都没有

`COUNT(name)` 的 EXPLAIN Extra 为空：

- 它不是在"过滤行"，而是**每一行都必须读出字段值判断是否 NULL**
- name/salary 不在任何索引 → 无覆盖可用 → 只能扫聚簇索引整行
- 耗时 ~40ms 与走索引的 count 同量级（20 万行规模 + buffer pool 热数据），
  但数据量上千万后"窄索引树 vs 聚簇整行"的 IO 差距才会拉开

## 五、核心发现 4️⃣：SHOW TABLE STATUS 的 Rows = 199641——InnoDB 没有免费行数

```
实际行数：200000
估算行数：199641（差 359，偏差约 0.18%）
```

- InnoDB **从不维护精确总行数**（MVCC 下不同事务看到的行数都不同，维护精确值无意义）
- 该值来自索引页采样估算，与 EXPLAIN 的 rows 同一来源
- 对照 EXPLAIN 笔记：`Select tables optimized away` 是 **MyISAM 专属**（它存了精确行数），
  InnoDB 想要精确 count 只能老老实实扫树

## 六、count 优化速查

1. **统一 `COUNT(*)`**——与 `COUNT(1)` 同速，语义最清晰；`COUNT(id)` 无额外收益
2. **`COUNT(字段)` 只用于统计非 NULL 值个数**——字段可空时与行数不等
3. **带条件的 count 复用条件列索引**——`WHERE dept_id=5` 走 ref 覆盖索引 0.7ms vs 无索引全扫 42ms（60 倍）
4. **别相信 SHOW TABLE STATUS 的 Rows**——估算值，精确数只有 `COUNT(*)` 一条路

## 七、TODO

- [ ] update 优化（行锁升级表锁）——SQL 优化篇最后一节
