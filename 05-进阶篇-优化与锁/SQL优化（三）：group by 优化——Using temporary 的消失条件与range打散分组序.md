# SQL 优化（三）：group by 优化——Using temporary 的消失条件与 range 打散分组序

> 套路与 order by（SQL优化二）完全相同：让分组列在读取顺序中天然有序。观察指标从 filesort 换成 temporary。
> 本篇最大收获是一个**推翻预测的翻车实验**：联合索引 (id,name) 救得了覆盖、救不了分组。

## 〇、实验命令复现（基于 30 万行 pk_test，仅 id 主键 + name）

```sql
USE demo;
SET profiling = 1;

-- 实验①：有 idx_name，按 name 分组 → 走索引分组，无 temporary
CREATE INDEX idx_name ON pk_test(name);
EXPLAIN SELECT name, COUNT(*) AS cnt FROM pk_test GROUP BY name;

-- 实验②：主键分组 → 聚簇索引天然有序，Extra 全空
EXPLAIN SELECT id, COUNT(*) FROM pk_test GROUP BY id;

-- 实验③：无索引列分组 → 翻车现场（Using temporary + Using filesort）
ALTER TABLE pk_test ADD COLUMN dept VARCHAR(10) DEFAULT 'it';
EXPLAIN SELECT dept, COUNT(*) FROM pk_test GROUP BY dept;

-- 实验④：给 dept 建索引 → temporary 消失，低区分度照样香
CREATE INDEX idx_dept ON pk_test(dept);
EXPLAIN SELECT dept, COUNT(*) FROM pk_test GROUP BY dept;

-- 实验⑤：where 范围 + group by 不同列 → 各吃一头，temporary 仍在
EXPLAIN SELECT name, COUNT(*) FROM pk_test WHERE id BETWEEN 1 AND 10000 GROUP BY name;

-- 实验⑥：等值 + group by 不同列 → 选择率 100%，索引被弃用
EXPLAIN SELECT name, COUNT(*) FROM pk_test WHERE dept = 'it' GROUP BY name;

-- 实验⑦：验证联合索引 (id, name) —— 翻车现场：救覆盖不救分组
CREATE INDEX idx_id_name ON pk_test(id, name);
EXPLAIN SELECT name, COUNT(*) FROM pk_test WHERE id BETWEEN 1 AND 10000 GROUP BY name;
-- 结果：Using index 出现 ✅，但 temporary + filesort 纹丝不动 ❌

-- ===== 清理 =====
DROP INDEX idx_name ON pk_test;
DROP INDEX idx_dept ON pk_test;
DROP INDEX idx_id_name ON pk_test;
ALTER TABLE pk_test DROP COLUMN dept;
```

## 一、两种分组方式

| Extra 显示 | 方式 | 开销 |
|---|---|---|
| `Using index` / 无字样 | **走索引分组**：索引序=分组序，相同的值连续出现，扫一遍即分组 | ✅ 零开销 |
| `Using temporary` | 捞进临时表再分组聚合 | ❌ 内存+可能落盘 |

## 二、实验数据（30 万行 pk_test，idx_name 在场）

| 场景 | 走的索引 | temporary | 关键逻辑 |
|---|---|---|---|
| GROUP BY name | idx_name (type=index) | ❌ | 索引序=分组序，Loose Index Scan |
| GROUP BY id | PRIMARY (type=index) | ❌ | **Extra 全空**：聚簇索引数据即叶子，无所谓覆盖 |
| GROUP BY dept（无索引） | NULL (type=ALL) | ✅ | 全表捞进临时表 |
| GROUP BY dept（有索引） | idx_dept (type=index) | ❌ | 低区分度也值得：省掉临时表 |
| WHERE id range + GROUP BY name（无联合索引） | PRIMARY (type=range) | ✅ | 各吃一头 |
| WHERE id range + GROUP BY name（加 idx_id_name） | idx_id_name (type=range) | ✅ **仍在** | 翻车：见下 |
| WHERE dept='it' + GROUP BY name | NULL (type=ALL) | ✅ | 等值选择率 100%，索引被弃用 |

key_len 累计实锤：idx_name=83（理论82）、idx_dept=43（理论42）——MariaDB 计账系统性 +1，与 ICP 场景 54 vs 49 同源，规律坐实。

## 三、核心发现 1️⃣：低区分度索引在 group by 场景照样香

dept 全表只有一个值 'IT'，优化器仍选 idx_dept——走 Loose Index Scan 沿索引扫一遍即可分组，
**省掉"临时表+排序"两笔大开销**，扫 299844 个索引条目依然划算。
结论：低区分度 ≠ 索引无用，要看替代方案多贵。同一索引，group by 场景香、where 等值场景臭（见发现3）。

## 四、核心发现 2️⃣：range 打散分组序——联合索引救覆盖不救分组 🎯

预测：加 (id, name) 联合索引，range 区间内 name 有序 → temporary 消失。
实测：**temporary + filesort 纹丝不动**，只多赚了一个 Using index。

原因推演：range 跑在第一列 id 上，每个 id 只有一行，输出流是 id 序——
name 在流中完全乱序，相同 name 不连续 → 分组无从谈起。
"区间内有序"只对**单个 id 值下有多行**才成立。

> **修正结论**：联合索引 (A, B)，`WHERE A 范围 + GROUP BY B` 时，B 的索引序被 range 打散，
> temporary 基本不可避免；联合索引只能救覆盖（Using index），救不了排序分组。
> 真正消 temporary 两条路：**分组列=范围列**（group by id 走 PRIMARY），或**等值列在范围列前面**
> （`WHERE dept='it' GROUP BY name` 配 (dept,name)——等值不打散后面的序）。

## 五、核心发现 3️⃣：等值 vs 范围的下场对照

| 条件形态 | 配套索引 | 结果 |
|---|---|---|
| `WHERE dept='it'`（等值，匹配100%行） | idx_dept | type=ALL 索引被弃（选择率崩） |
| `WHERE id BETWEEN ...`（范围） | idx_id_name | range 索引可用，但分组序被打散 |

同为"where + group by 各吃一头"，等值坏在选择率、范围坏在打散序——**失败的机制完全不同**。

## 六、一句话总结

group by 优化的本质 = **让分组列在读取顺序中天然有序**。
单列看单列索引；where + group by 组合看联合索引最左前缀，且**等值列必须排在范围列/分组列之前**。
