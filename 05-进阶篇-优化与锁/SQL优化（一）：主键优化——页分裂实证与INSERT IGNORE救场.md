# SQL 优化（一）：主键优化——页分裂实证：空间膨胀 2.05 倍、写入慢 1.8 倍

> 接批量插入实验（性能分析四），从「写多快」转向「写多省」——验证 InnoDB 顺序主键 vs 随机主键的物理代价。

## 一、理论前提

InnoDB 数据按主键**顺序**存储在聚簇索引 B+Tree 的叶子节点上，由此推出主键设计两条铁律：

| 原则 | 原因 |
|---|---|
| 主键尽量递增（AUTO_INCREMENT） | 顺序追加到最后一页，页满才开新页，填充率 ~15/16 |
| 主键尽量短（忌 UUID 当主键） | 所有二级索引叶子节点都存一份主键值，主键越长每个二级索引都被撑大 |

**页分裂**：乱序插入时新行可能落进已满的页中间 → 新页分配 + 数据搬移 + 碎片。

## 二、实验设计

| 表 | 主键 | 行数 | 插入方式 |
|---|---|---|---|
| pk_test | 自增递增 | 30 万 | 存储过程 + 事务包裹 |
| pk_random | `FLOOR(1+RAND()*n)` 随机 | 实际 31,795 | 存储过程 + INSERT IGNORE |

```sql
CREATE TABLE pk_test (
    id INT NOT NULL AUTO_INCREMENT,
    name VARCHAR(20) DEFAULT NULL,
    PRIMARY KEY (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

delimiter //
CREATE PROCEDURE pk_sequential(IN n INT)
BEGIN
    DECLARE i INT DEFAULT 1;
    START TRANSACTION;
    WHILE i <= n DO
        INSERT INTO pk_test (name) VALUES (CONCAT('员工', i));
        SET i = i + 1;
    END WHILE;
    COMMIT;
END //
delimiter ;

CREATE TABLE pk_random (
    id INT NOT NULL,
    name VARCHAR(20) DEFAULT NULL,
    PRIMARY KEY (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

delimiter //
CREATE PROCEDURE pk_shuffle(IN n INT)
BEGIN
    DECLARE i INT DEFAULT 1;
    START TRANSACTION;
    WHILE i <= n DO
        INSERT IGNORE INTO pk_random VALUES (FLOOR(1+RAND()*n), CONCAT('员工', i));
        SET i = i + 1;
    END WHILE;
    COMMIT;
END //
delimiter ;
```

空间占用查询：

```sql
SELECT table_name, table_rows,
       ROUND(data_length/1024/1024, 1) AS data_mb,
       ROUND((data_length+index_length)/1024/1024, 1) AS total_mb
FROM information_schema.tables
WHERE table_schema='demo' AND table_name IN ('pk_test','pk_random');
```

## 三、实验数据

| 指标 | pk_test（顺序） | pk_random（乱序） | 结论 |
|---|---|---|---|
| 实际行数 | 300,000 | 31,795 | 5 万次随机抽号命中 63.6% |
| 总耗时 | **4.415 s** | **0.836 s**（5 万次尝试） | — |
| 单行耗时 | ≈14.7 μs | ≈26.3 μs | **写入慢 1.8 倍** |
| data_mb | 11.5 MB | 2.5 MB | — |
| 单行空间 | ≈40.2 B | ≈82.4 B | **空间膨胀 2.05 倍** |

### 附带结论：事务的力量再次实锤

- 性能分析（四）：5 万行逐条自动提交 → **24.24 s**
- 本次：30 万行事务包裹 → **4.415 s**（行数 ×6、耗时 ÷5.5）

## 四、生日悖论彩蛋 🎲

5 万次随机抽 1~5 万的号，理论命中率为 `1 - 1/e ≈ 63.2%`，实测 31,795/50,000 = **63.6%** ✅

→ 随机主键的隐藏代价：**36% 的插入白干**（撞号跳过），即使没有页分裂也在浪费写入。

## 五、踩坑合集 🕳️

| 坑 | 现象 | 教训 |
|---|---|---|
| `auto auto_increment` | 1064 语法错 | 关键字手滑合集 +1 |
| `DELIMITER;` 无空格 | "DELIMITER must be followed by a delimiter character" | DELIMITER 后必须有分隔符参数 |
| 首版 pk_shuffle 无 INSERT IGNORE | ERROR 1062 中断 + 事务挂起 | 先 ROLLBACK 清理挂起事务，再 DROP PROCEDURE |
| 重写过程漏写 COMMIT | 31795 行挂在未提交事务，断线即回滚 | 同会话能看见 ≠ 已持久化，**写完立刻 COMMIT** |
| affected_rows 31454 vs COUNT 31795 | 计数口径不同 | 以 COUNT(*) 为准 |

## 六、主键选型速查

| 方案 | 递增 | 长度 | 二级索引代价 | 结论 |
|---|---|---|---|---|
| BIGINT AUTO_INCREMENT | ✅ | 8 B | 最小 | ⭐ 默认首选 |
| 业务号（含日期前缀） | 近似 | 中 | 中 | 注意别超长 |
| UUID 字符串 | ❌ 随机 | 36 B | 每个二级索引暴涨 | ❌ 别当主键 |
| 雪花 ID | ✅ 趋势 | 8 B | 小 | 分布式 ✅ |

## 七、附带观察

- `table_rows=299844` ≠ 300,000：information_schema 是**采样估算值**，与 EXPLAIN 的 rows 同源，不是丢数据。
- 乱序版单行空间 82.4 B ≈ 顺序版 40.2 B 的两倍，对应页填充率从 ~15/16 跌到约一半——页分裂从 data_length 直接量出来了。
