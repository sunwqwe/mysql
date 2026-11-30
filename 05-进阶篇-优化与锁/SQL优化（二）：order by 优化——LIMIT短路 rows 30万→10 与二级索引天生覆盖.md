# SQL 优化（二）：order by 优化——LIMIT 短路、二级索引天生覆盖 (name,id)、ASC+DESC 混排翻车

> 索引优化系列的实战续集，衔接 EXPLAIN 详解（filesort 初见）与最左前缀法则。

## 一、两种排序方式

| Extra 显示 | 方式 | 开销 |
|---|---|---|
| `Using index` / 无排序字样 | **index 排序**：沿索引 B+Tree 顺序读，天然有序 | ✅ 零额外开销 |
| `Using filesort` | 把结果捞进 sort_buffer 排完再返回 | ❌ 大数据量下灾难 |

**优化目标：让排序字段吃到索引，消掉 filesort。** 能否吃到又回到最左前缀法则。

## 二、实验数据（30 万行 pk_test）

| 实验 | SQL | type | key | rows | Extra |
|---|---|---|---|---|---|
| ① 基线（无索引） | ORDER BY name LIMIT 10 | ALL | NULL | 299380 | Using filesort |
| ③ 建索引后 | 同上 | **index** | idx_name | **10** | **Using index** |
| ⑤ 全字段 | SELECT * ORDER BY name LIMIT 10 | index | idx_name | 10 | Using index |
| ⑥a 升升 | ORDER BY name ASC, id ASC LIMIT 10 | index | idx_name | 10 | Using index |
| ⑥b 混排 | ORDER BY name ASC, id DESC LIMIT 10 | index | idx_name | **299380** | Using index; **Using filesort** |

> 实验① 基线在本次会话建索引前未捕获，待补跑（DROP INDEX → EXPLAIN → 重建），完整对比见文末 TODO。

## 三、四个关键发现

### 1️⃣ LIMIT 短路：rows 30 万 → 10

索引序天然满足 `ORDER BY name`，配合 `LIMIT 10` 只需沿 idx_name 读 **10 个条目就停**，剩下 299,990 行不碰。
对比 filesort 路径：捞 30 万行进 sort_buffer → 全排 → 取 10。**一行一排序 vs 直接读 10 条**。

### 2️⃣ SELECT * 依然是 Using index —— 二级索引天生覆盖

表只有 (id, name) 两列，而 InnoDB 二级索引叶子节点存 `(name, id)`——**主键是二级索引的免费尾巴**。
「SELECT *」所需的全部字段都在索引里，覆盖索引达成，零回表。
→ 呼应索引笔记（五）：不是所有 SELECT * 都回表，要看列是否恰好被「索引列+主键」覆盖。

### 3️⃣ ASC+ASC 不用建联合索引，ASC+DESC 立刻翻车

- `name ASC, id ASC` 走索引：因为二级索引叶子节点**天然按 (name, id) 双列有序**（name 相同时按 id 排），无需 (name,id) 联合索引。
- `name ASC, id DESC` 翻车 rows=299380：索引树顺序固定 `name↑, id↑`，要 `name↑, id↓` 就得倒着读 id，索引做不到 → 全表 299,380 行扔进 sort_buffer。

**MariaDB 13 / MySQL 8.0+ 降序索引补救方案（待实测）**：

```sql
CREATE INDEX idx_name_id_desc ON pk_test(name ASC, id DESC);
EXPLAIN SELECT id, name FROM pk_test ORDER BY name ASC, id DESC LIMIT 10;
```

### 4️⃣ key_len = 83 的 MariaDB 偏差实锤

理论：varchar(20) utf8mb4 = 20×4 + 2 = **82**；实测 **83**，差 1 字节。
与笔记（四）「MariaDB ICP 计账 54 vs MySQL 教科书 49」同源，**MariaDB 的 key_len 计账与 MySQL 教科书存在系统性偏差**，记一条实锤即可，不影响结论。

## 四、查询结果的字典序彩蛋 🥚

```
员工1 → 员工10 → 员工100 → 员工1000 → 员工10000 → 员工100000 → 员工100001 ...
```

name 是 varchar，按**字符逐位**比较："1"<"10"<"100"<"1000"。要数字序需：

```sql
ORDER BY CAST(name AS UNSIGNED)        -- 但对列做函数 → 索引失效
ORDER BY LENGTH(name), name            -- 同样失效
-- 根治：入库时就用定长/补零格式，或单独存数字列
```

→ 呼应索引失效场景（二）「函数运算」。

## 五、TODO

- [ ] 补跑实验①基线（DROP INDEX → EXPLAIN/PROFILE → 重建索引），把 ALL+filesort 的真实耗时挂进对比表
- [ ] 实测降序索引 `name ASC, id DESC` 能否消掉 filesort
- [ ] 下一节：group by 优化（关注 Using temporary 消除）
