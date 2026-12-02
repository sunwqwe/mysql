# SQL 优化（五）：join 优化——BNL 现身 12.76 秒与加索引 219 倍救赎

> 道具：dept 小表 1000 行 + emp 大表 20 万行（dept_id 故意不建索引）。
> 本篇三大收获：BNL 的乘法级代价实锤、const 塌缩消解一切、eq_ref 终于现身。

## 〇、实验命令复现（完整版，可整段粘贴）

### 0.1 建道具（约 1 分钟）

```sql
USE demo;

-- 部门表：小表 1000 行
DROP TABLE IF EXISTS dept;
DROP TABLE IF EXISTS emp;

CREATE TABLE dept (
    id   INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(10) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 员工表：大表 20 万行，dept_id 故意不建索引（这就是实验素材）
CREATE TABLE emp (
    id      INT PRIMARY KEY AUTO_INCREMENT,
    name    VARCHAR(10) DEFAULT NULL,
    dept_id INT DEFAULT NULL,
    salary  INT DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 灌 dept：1000 行
DELIMITER //
CREATE PROCEDURE ins_dept(IN n INT)
BEGIN
    DECLARE i INT DEFAULT 1;
    START TRANSACTION;
    WHILE i <= n DO
        INSERT INTO dept (name) VALUES (CONCAT('部门', i));
        SET i = i + 1;
    END WHILE;
    COMMIT;
END //
DELIMITER ;

-- 灌 emp：20 万行，dept_id 随机 1~1000（每个部门约 200 名员工）
DELIMITER //
CREATE PROCEDURE ins_emp(IN n INT)
BEGIN
    DECLARE i INT DEFAULT 1;
    START TRANSACTION;
    WHILE i <= n DO
        INSERT INTO emp (name, dept_id, salary)
        VALUES (CONCAT('员工', i), FLOOR(1 + RAND() * 1000), FLOOR(3000 + RAND() * 17000));
        SET i = i + 1;
    END WHILE;
    COMMIT;
END //
DELIMITER ;

CALL ins_dept(1000);        -- 实测 0.036s
CALL ins_emp(200000);       -- 实测 3.352s（单事务批量写，呼应主键优化笔记）
DROP PROCEDURE ins_dept;
DROP PROCEDURE ins_emp;

SELECT COUNT(*) FROM dept;   -- 1000
SELECT COUNT(*) FROM emp;    -- 200000
```

> 💡 本次无 INSERT IGNORE 翻车风险（dept_id 非唯一键）；20 万行在 1.9G 内存下无压力。

### 0.2 实验①：join 列无索引 + WHERE d.id=5

```sql
SET profiling = 1;

EXPLAIN
SELECT e.name, d.name
FROM emp e JOIN dept d ON e.dept_id = d.id
WHERE d.id = 5;

SELECT e.name, d.name
FROM emp e JOIN dept d ON e.dept_id = d.id
WHERE d.id = 5;
```

实测 EXPLAIN：`d=const PRIMARY / e=ALL NULL rows=199641 Using where`
实测耗时：**43.1 ms**（返回 208 行）
注意：**没有出现 Using join buffer**——const 塌缩，见发现 2。

### 0.3 实验②：给 join 列建索引（救赎）

```sql
CREATE INDEX idx_dept_id ON emp(dept_id);   -- 实测 0.392s

EXPLAIN
SELECT e.name, d.name
FROM emp e JOIN dept d ON e.dept_id = d.id
WHERE d.id = 5;

SELECT e.name, d.name
FROM emp e JOIN dept d ON e.dept_id = d.id
WHERE d.id = 5;
```

实测 EXPLAIN：`d=const / e=ref idx_dept_id rows=208`
实测耗时：**3.06 ms**（快 14 倍）

### 0.4 实验③：STRAIGHT_JOIN 强制驱动顺序（被 const 绑架的对照组）

```sql
-- A：强制小表 dept 驱动
EXPLAIN
SELECT STRAIGHT_JOIN e.name, d.name
FROM dept d JOIN emp e ON e.dept_id = d.id
WHERE d.id = 5;

-- B：强制大表 emp 驱动
EXPLAIN
SELECT STRAIGHT_JOIN e.name, d.name
FROM emp e JOIN dept d ON e.dept_id = d.id
WHERE d.id = 5;
```

实测：**两份计划一模一样**（都是 d=const + e=ref 208）——const 表不参与顺序竞争，见发现 3。

### 0.5 实验③'：去掉 WHERE，让 STRAIGHT_JOIN 真正生效

```sql
EXPLAIN SELECT STRAIGHT_JOIN COUNT(*) FROM dept d JOIN emp e ON e.dept_id = d.id;
SELECT STRAIGHT_JOIN COUNT(*) FROM dept d JOIN emp e ON e.dept_id = d.id;   -- 小表驱动

EXPLAIN SELECT STRAIGHT_JOIN COUNT(*) FROM emp e JOIN dept d ON e.dept_id = d.id;
SELECT STRAIGHT_JOIN COUNT(*) FROM emp e JOIN dept d ON e.dept_id = d.id;   -- 大表驱动
```

实测：
- A 小表驱动：`d=ALL 1000 → e=ref 201`，耗时 **58.2 ms**
- B 大表驱动：`e=index → d=eq_ref ref=demo.e.dept_id`，耗时 **70.9 ms**（慢 18%）

### 0.6 实验①'：删索引，让 BNL 真身现形（全系列最贵的一跑）

```sql
DROP INDEX idx_dept_id ON emp;   -- 实测 0.011s

EXPLAIN
SELECT STRAIGHT_JOIN COUNT(*)
FROM dept d JOIN emp e ON e.dept_id = d.id;

SELECT STRAIGHT_JOIN COUNT(*)
FROM dept d JOIN emp e ON e.dept_id = d.id;
-- 预期：Extra 出现 Using join buffer (flat, BNL join)
-- 代价：1000 × 20万 ≈ 2 亿次内存比对，实测 12.76 秒，耐心等

-- 恢复索引收尾
CREATE INDEX idx_dept_id ON emp(dept_id);   -- 实测 0.293s

SHOW PROFILES;   -- 所有耗时全在这，算加速比
```

实测 EXPLAIN：`d=ALL 1000 / e=ALL 199641 Using where; Using join buffer (flat, BNL join)`
实测耗时：**12.76 秒** → 加回索引后同款查询 58.2ms，**提速 219 倍**

## 一、实测成绩单（SHOW PROFILES 汇总）

| 实验 | 场景 | 耗时 | EXPLAIN 关键 |
|---|---|---|---|
| ① 无索引 + `WHERE d.id=5` | const 塌缩成单表全扫 | 43.1 ms | d=const, e=ALL 199641 |
| ② 加 idx_dept_id | ref 定位 | **3.06 ms**（快 14 倍） | e=ref 208 |
| ③'-A 小表驱动（有索引） | 1000 次 ref 区间扫 | **58.2 ms** | d=ALL 1000 → e=ref 201 |
| ③'-B 大表驱动（有索引） | 20 万次 eq_ref 点查 | 70.9 ms（慢 18%） | e=index → d=**eq_ref** |
| ①' **BNL 现身**（无索引） | 1000×20万 次比对 | **12.76 s** | Using join buffer (flat, BNL join) |

**加回索引：12.76s → 58ms，提速 219 倍**——全系列最大加速比（此前记录：索引 718 倍、LOAD DATA 106 倍）。

## 二、核心发现 1️⃣：BNL 的代价是乘法级的

对比实验①和①'，同为"join 列无索引"，结局差 300 倍：

| | 驱动侧行数 | 被驱动表索引 | 实际比对次数 | 耗时 |
|---|---|---|---|---|
| 实验① | 1（const） | 无 | 1 × 20万 = **20 万次** | 43 ms |
| 实验①' | 1000 | 无 | 1000 × 20万 = **2 亿次** | **12.76 s** |

Block Nested-Loop：被驱动表 join 列无索引时，只能把驱动表数据分块灌进 join buffer，
与被驱动表整表逐块比对。**比对总次数 = 驱动行数 × 被驱动行数**——驱动表返回行数决定灾难是线性还是平方级。
MariaDB 显示为 `Using join buffer (flat, BNL join)`，与 Using temporary / filesort 并列三大坏字样。

## 三、核心发现 2️⃣：const 塌缩——expected BNL 没出现的原因

实验①预期看到 BNL，结果只有 `Using where`。推演：

```
WHERE d.id = 5 → dept 主键查 → type=const（单行）
→ 优化器把 d 的值当常量代入 join 条件
→ ON e.dept_id = d.id 退化为 WHERE e.dept_id = 5
→ "两表 join" 塌缩成 "单表全扫"，根本不需要 join buffer
```

EXPLAIN 中 d 行的 `ref=const` 就是代入动作的铁证。
**推论：驱动顺序讨论的前提是两表都是真实访问（ALL/range/ref）——一边 const，顺序问题消解。**

## 四、核心发现 3️⃣：STRAIGHT_JOIN 被 const 表"绑架"

③-B 明明写了 `FROM emp e straight_join dept d` 强制大表驱动，
执行计划里 d 依然 const、e 依然 ref——顺序被优化器悄悄调回。

原因：**const 表在优化早期就被取出并代成常量，不参与 join 顺序竞争**，STRAIGHT_JOIN 管不到它。
所以 A、B 两份计划一模一样。去掉 WHERE（实验③'）后强制顺序才真正生效。

## 五、核心发现 4️⃣：eq_ref 现身 & 小表驱动为何只快 18%

- `d=eq_ref, ref=demo.e.dept_id`：被驱动表按主键点查、一次一行——**join 场景的最优访问类型**（大分页笔记埋的钩子收线）
- 有索引时小表驱动只快 18%：A 方案沿 idx_dept_id 扫 20 万条索引条目即完事（count(*) 不回表）；
  B 方案同样扫 20 万条，但多付 20 万次主键点查
- **驱动顺序的生死局在被驱动表无索引时**（12.76s 实验）；两边索引齐全时，优化器的选择已经足够好

## 六、join 优化三原则（一句话版）

1. **被驱动表的 join 列必须建索引**——没有它就是 12.76s 的 BNL，有它 219 倍提速
2. **小表驱动大表**——用小结果集做驱动表，让被驱动表走 ref/eq_ref；驱动顺序的代价随数据量平方级放大
3. **EXPLAIN 里盯三样**：被驱动表的 type（≥ref 才合格）、rows 乘积、有没有 Using join buffer

## 七、TODO

- [ ] 顺带验证：把 STRAIGHT_JOIN 换成优化器自主选择（无 WHERE 全量 join），确认它默认选了小表驱动（EXPLAIN 里 d 在前）
