# SQL 优化（四）：大分页优化——延迟关联只快 3% 的真相与游标分页快 100 倍

> 30 万行 pk_test（仅 id 主键 + name），翻到第 29000 页附近实测。
> 本篇价值：教科书方案（延迟关联）在薄表上**翻车**——比"成功复现"更值得记。

## 〇、实验命令复现

```sql
USE demo;
SET profiling = 1;

-- 实验①：深分页基线
EXPLAIN SELECT id, name FROM pk_test LIMIT 290000, 10;
SELECT id, name FROM pk_test LIMIT 290000, 10;

-- 实验②：覆盖索引 + 延迟关联（教科书解法）
EXPLAIN
SELECT t.id, t.name FROM pk_test t
JOIN (SELECT id FROM pk_test ORDER BY id LIMIT 290000, 10) tmp ON t.id = tmp.id;

SELECT t.id, t.name FROM pk_test t
JOIN (SELECT id FROM pk_test ORDER BY id LIMIT 290000, 10) tmp ON t.id = tmp.id;

-- 实验③：游标分页（生产主流解法）
SELECT id, name FROM pk_test WHERE id > 290000 ORDER BY id LIMIT 10;
EXPLAIN SELECT id, name FROM pk_test WHERE id > 290000 ORDER BY id LIMIT 10;

-- 一次性看三句耗时，算加速比
SHOW PROFILES;
```

## 一、LIMIT 的真相：真扫，不跳读

`LIMIT 290000, 10` = 先取前 290010 行，**扔掉 29 万，只回最后 10 行**。页码越深白干越多。
LIMIT 短路的单位是"行"不是"偏移量"——order by 笔记里 LIMIT 10 只读 10 行，
这里 offset 的 29 万是**物理白干**，无法短路。

EXPLAIN 实测：`type=ALL, rows=300558, Extra 空`——无 filesort（聚簇索引天然 id 序，排序免费），但行数一行不少。

## 二、实测成绩单（SHOW PROFILES）

| 方案 | 耗时 | vs 基线 |
|---|---|---|
| ① `LIMIT 290000, 10` | **68.5 ms** | — |
| ② 延迟关联（子查询先取 id，再 join 回表） | **66.7 ms** | **仅快 3%，几乎无效** ❗ |
| ③ 游标分页 `WHERE id > 290000 ORDER BY id LIMIT 10` | **0.68 ms** | **快 100 倍** ✅ |

## 三、核心发现 1️⃣：延迟关联不是银弹——收益前提被这张表瓦解

教科书承诺"快几十倍"，实测 3%。拆解收益前提：**内层子查询走一条比数据行窄得多的二级索引**。

本表只有 (id, name) 两列 → 聚簇索引叶子 = 整张表 → 子查询扫 PRIMARY = 扫全表数据，
"省回表"收益 = 0，还倒贴 join 开销。EXPLAIN 实锤：

```
| 1 | PRIMARY | <derived2> | ALL    | 290010 |          ← 派生表全扫 29 万
| 1 | PRIMARY | t          | eq_ref | PRIMARY | 1 |     ← 回表确实只有 10 次 ✅
| 2 | DERIVED | pk_test    | index  | PRIMARY | 300558 |  ← 内层扫聚簇索引 = 扫全表
```

> **修正结论**：延迟关联收益来自"内层走窄二级索引 + 外层少量回表"。
> **排序列是主键、表列极少时，聚簇索引已覆盖一切，方案退化为两次全扫 + join。**
> 表越宽、非索引列越大收益越大；反之趋近于零。真正的经典适用场景：宽表 + ORDER BY 二级索引列。

## 四、核心发现 2️⃣：游标分页为什么快 100 倍

`WHERE id > 290000` 直接 range 定位 B+Tree 位置，29 万条历史数据**压根不碰**。

EXPLAIN：`type=range, key=PRIMARY, rows=21260, Extra=Using where`
——rows 估的是**剩余区间**（290001~300558 ≈ 2.1 万），不是全表 30 万；
而 LIMIT 10 短路后**实际只读 10 行**。`ORDER BY id` 无 filesort（range 定位后天然有序）。

**代价（生产选型要点）**：
1. 前端必须传"上一页最后一个 id"（游标），**无法跳页**——只适合"下一页/无限滚动"
2. 分页键必须单调递增——主键优化笔记"主键要递增"的第三条实战理由（页分裂、插入性能之后）

## 五、三方案选型速查

| 方案 | 适用 | 本表实测 |
|---|---|---|
| LIMIT offset,size | 浅页码（前几页）内部后台 | 68.5ms @29万 |
| 延迟关联 | **宽表** + 非主键排序列 | 66.7ms（薄表无效） |
| 游标分页 | C 端信息流、无限滚动 | **0.68ms** ⭐ |

## 六、TODO

- [ ] 宽表复测：给 pk_test 加一个大字段列后重跑延迟关联，验证"表越宽收益越大"
