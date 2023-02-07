## MySQL Query Plan Bug
在 TPCC 的 StockLevel 查询中，BenchmarkSQL 的查询语句是：
```sql
SELECT count(*) AS low_stock FROM (
    SELECT s_w_id, s_i_id, s_quantity
        FROM bmsql_stock
        WHERE s_w_id = ? AND s_quantity < ? AND s_i_id IN (
            SELECT ol_i_id
                FROM bmsql_district
                JOIN bmsql_order_line ON ol_w_id = d_w_id
                 AND ol_d_id = d_id
                 AND ol_o_id >= d_next_o_id - 20
                 AND ol_o_id < d_next_o_id
                WHERE d_w_id = ? AND d_id = ?
        )
    ) AS L
```
其中最内层嵌套查询很考验 SQL 优化器，MySQL 8.0 某个版本引入了一个 Bug, 导致了错误的 Query Plan, 这即是本文要阐明的东西。

对这个最内层子查询，我们将其中的 `?` 替换为一组实际的参数 `1` 和 `5` 然后 explain 一下：
```sql
EXPLAIN SELECT ol_i_id
    FROM bmsql_district
    JOIN bmsql_order_line ON ol_w_id = d_w_id
     AND ol_d_id = d_id
     AND ol_o_id >= d_next_o_id - 20
     AND ol_o_id < d_next_o_id
    WHERE d_w_id = 1 AND d_id = 5;
+----+-------------+------------------+------------+-------+---------------+---------+---------+-------------+--------+----------+-------------+
| id | select_type | table            | partitions | type  | possible_keys | key     | key_len | ref         | rows   | filtered | Extra       |
+----+-------------+------------------+------------+-------+---------------+---------+---------+-------------+--------+----------+-------------+
|  1 | SIMPLE      | bmsql_district   | p0         | const | PRIMARY       | PRIMARY | 8       | const,const |      1 |   100.00 | NULL        |
|  1 | SIMPLE      | bmsql_order_line | p0         | ref   | PRIMARY       | PRIMARY | 8       | const,const | 120517 |    11.11 | Using where |
+----+-------------+------------------+------------+-------+---------------+---------+---------+-------------+--------+----------+-------------+
```
它生成的 Query Plan 有问题，我们来逐步地详细展开：

bmsql_order_line 的主键是四个字段的联合主键: `(ol_w_id, ol_d_id, ol_o_id, ol_number)`。

这个 Query 中 JOIN 的另一个表是 bmsql_district, 其主键是两个字段的联合主键:  `(d_w_id, d_id)`, 从而我们知道最后的 `WHERE d_w_id = 1 AND d_id = 5` 只会返回一条结果，所以 JOIN 顺序中它是第一个。

接下来用这两个字段与 bmsql_order_line 进行 JOIN, 但是匹配这两个字段的数据在 bmsql_order_line 中**非常多**，我们看看相应的 cardinality
> 最快捷的方式 `show index from {table}`, 但这个命令输出的信息太多，我们只看感兴趣的，用下面这个命令:
```sql
select INDEX_NAME,SEQ_IN_INDEX,COLUMN_NAME,CARDINALITY 
  from information_schema.statistics where TABLE_NAME = 'bmsql_order_line';
+------------+--------------+-------------+-------------+
| INDEX_NAME | SEQ_IN_INDEX | COLUMN_NAME | CARDINALITY |
+------------+--------------+-------------+-------------+
| PRIMARY    |            1 | ol_w_id     |         580 |
| PRIMARY    |            2 | ol_d_id     |        5080 |
| PRIMARY    |            3 | ol_o_id     |   106780048 |
| PRIMARY    |            4 | ol_number   |  1067810688 |
+------------+--------------+-------------+-------------+
```
从中我们可以看到，`(d_w_id, d_id)` 相同的数据在 `bmsql_order_line` 中实在**太多了**(平均 ~ 1067810688/5080 = `210199`)，聪明的优化器应该考虑另外两个条件：
```sql
ol_o_id >= d_next_o_id - 20 AND ol_o_id < d_next_o_id
```
这两个条件限定了 `ol_o_id` 的不同值只有 20 个，`(d_w_id, d_id)` 和 `ol_o_id` 都相同的数据在 bmsql_order_line 有 106780048 条，只比总数少 10倍，用这个 10 乘以前面的 `20`，大约只有 200 条数据，这相比 `210199` 差了 `1千倍`！所以优化器应该选择生成这个 20 个不同的值，然后再用 `(d_w_id, d_id, ol_o_id)` 作为 key 去搜 bmsql_order_line。

MySQL 的 Bug 就在这里，它的优化器选择了用 `(d_w_id, d_id)` 去 bmsql_order_line 中确定起始位置，然后逐行扫描，看是否满足查询条件，前面的 explain 结果中bmsql_order_line 的 key_len 字段为 8（两个 int32）, 就说明了这一点，rows = `120517` 也说明了优化器**知道**大约要扫描这么多行。

老版本的 MySQL 没有这个问题，阿里云的 PolarDB 也没有这个问题，我一开始以为这是 MyRocks 引入的一个 Bug，还去提交了 [一个 issue](https://github.com/facebook/mysql-5.6/issues/1268)，最后证实在原版 MySQL 上(yum 安装的 mysql-8.0.30)也有这个问题。

象这种隐藏得很深的问题，基本上只能等上游来修，我们只能想办法去规避它，我们的方案简单直接：**强迫让 bmsql_order_line 使用 `(d_w_id, d_id, ol_o_id)` 去搜 bmsql_order_line**!

所以，我们就需要先生成 `ol_o_id` 的那 20 个不同的值，要生成这 20 个不同的值，我就得先生成 1~20 这 20 个数字，最简单的方案是直接枚举，但我们还是要更通用一点，所以使用这个语句：
```sql
WITH RECURSIVE nums AS (SELECT 1 AS value UNION ALL
                        SELECT value + 1 AS value
                        FROM nums WHERE nums.value < 20)
 SELECT * from nums;
```
接下来，就是生成 `(d_w_id, d_id, ol_o_id)` 列表，只需要替换一下前面的 SELECT：
```sql
WITH RECURSIVE nums AS (SELECT 1 AS value UNION ALL
                        SELECT value + 1 AS value
                        FROM nums WHERE nums.value < 20)
SELECT d_w_id, d_id, d_next_o_id - value
  FROM nums CROSS JOIN bmsql_district
 WHERE d_w_id = 1 AND d_id = 5;
+--------+------+------------------------+
| d_w_id | d_id | d_next_o_id - value    |
+--------+------+------------------------+
|      1 |    5 |               11579    |
|      1 |    5 |               11578    |
|      1 |    5 | more... total 20 lines |
+--------+------+------------------------+
```
最终，整个 subquery 就是：
```sql
SELECT  ol_i_id FROM bmsql_order_line
 WHERE (ol_w_id, ol_d_id, ol_o_id) IN
(
  WITH RECURSIVE nums AS (SELECT 1 AS value UNION ALL
                          SELECT value + 1 AS value
                          FROM nums WHERE nums.value < 20)
  SELECT d_w_id, d_id, d_next_o_id - value
    FROM nums CROSS JOIN bmsql_district
   WHERE d_w_id = 1 AND d_id = 5;
)
```
我们用 explain 看一下：
```
+----+-------------+------------------+------------+-------+---------------+---------+---------+------------------+------+----------+----------------------------+
| id | select_type | table            | partitions | type  | possible_keys | key     | key_len | ref              | rows | filtered | Extra                      |
+----+-------------+------------------+------------+-------+---------------+---------+---------+------------------+------+----------+----------------------------+
|  1 | PRIMARY     | bmsql_district   | p0         | const | PRIMARY       | PRIMARY | 8       | const,const      |    1 |   100.00 | NULL                       |
|  1 | PRIMARY     | <derived3>       | NULL       | ALL   | NULL          | NULL    | NULL    | NULL             |    3 |   100.00 | Start temporary            |
|  1 | PRIMARY     | bmsql_order_line | p0         | ref   | PRIMARY       | PRIMARY | 12      | const,const,func |   10 |   100.00 | Using where; End temporary |
|  3 | DERIVED     | NULL             | NULL       | NULL  | NULL          | NULL    | NULL    | NULL             | NULL |     NULL | No tables used             |
|  4 | UNION       | nums             | NULL       | ALL   | NULL          | NULL    | NULL    | NULL             |    2 |    50.00 | Recursive; Using where     |
+----+-------------+------------------+------------+-------+---------------+---------+---------+------------------+------+----------+----------------------------+
```
bmsql_order_line 的 `key_len` 正是我们想要的 12，不过这里预估的 `rows` 严重偏低，但这没关系，我们是在人肉 Query Plan，我们知道自己在干什么！

这里有两个不常用功能：
### 1. CROSS JOIN
CROSS JOIN 即笛卡尔积，学过数据库理论的都知道这个概念，也非常适合用作一个不错的面试题：代码实现任意个 `vector<int>` 的笛卡尔积。

在实践中我们最常用的是 INNER JOIN，其它类型的 JOIN 一般很少使用，LEFT/RIGHT/FULL (OUTER) JOIN 还会偶尔使用，CROSS JOIN 在实践几乎从来不会用到，它的存在更多的是体现其理论价值。然而在这里，CROSS JOIN 是必须的，用来把那个从 bmsql_district 中搜到的唯一的一条数据，复制 20 份，然后依次给每个副本后面添加 `d_next_o_id - 1`, `d_next_o_id - 2` ...

值得注意的是，在 INNER JOIN 中，如果连接键在被连接的多个表中有重复，在结果集中就体现为连接键相等的那些数据被 CROSS JOIN 了！

### 2. IN 语句的元素为 tuple 多元组数据
IN 语句的一般用法是 `WHERE xx IN (v1, v2, ...)`, 但其实这只是 IN 语句的特殊情形，其中的 xx 和 v1, v2 ... 均可以是 tuple 多元组数据，在本例中，是 `(ol_w_id, ol_d_id, ol_o_id)` 这个 tuple 三元组。

我们看看 Query Plan 的改进效果，先看原先的（连续运行一个晚上）：
![image](https://user-images.githubusercontent.com/1574991/217139933-9aa05294-ffca-40c0-8121-d21ab819bed4.png)
其中灰色线条就是有问题的 StockLevel，现在看改进之后的：
![image](https://user-images.githubusercontent.com/1574991/217139957-4c975542-ec26-48ac-ad48-c862eae8f226.png)

## 绿色线条 ORDER_STATUS 问题

在改进之前，也能看到绿色线条 ORDER_STATUS 一直在上涨，只是相比 STOCK_LEVEL，它只是个不起眼的小问题。当我们解决灰色的 STOCK_LEVEL 之后，原先只是有点小问题的它就凸显成了大问题。

ORDER_STATUS 和 STOCK_LEVEL 查询在 tpcc 标准中都只各占 4%，我们把它改成 84%，其它查询相应改小，然后 `show full processlist` 抓到几个完整查询，explain 一下：
```sql
explain SELECT max(o_id) FROM bmsql_oorder
         WHERE o_w_id = 201 AND o_d_id = 10 AND o_c_id = 118;
+----+-------------+--------------+------------+------+---------------------------+---------+---------+-------------+-------+----------+-------------+
| id | select_type | table        | partitions | type | possible_keys             | key     | key_len | ref         | rows  | filtered | Extra       |
+----+-------------+--------------+------------+------+---------------------------+---------+---------+-------------+-------+----------+-------------+
|  1 | SIMPLE      | bmsql_oorder | p0         | ref  | PRIMARY,bmsql_oorder_idx1 | PRIMARY | 8       | const,const | 13244 |    10.00 | Using where |
+----+-------------+--------------+------------+------+---------------------------+---------+---------+-------------+-------+----------+-------------+
```
再看看 `SHOW CREATE TABLE bmsql_oorder`:
```sql
CREATE TABLE bmsql_oorder (
  o_w_id int NOT NULL,
  o_d_id int NOT NULL,
  o_id int NOT NULL,
  o_c_id int DEFAULT NULL,
  o_carrier_id int DEFAULT NULL,
  o_ol_cnt int DEFAULT NULL,
  o_all_local int DEFAULT NULL,
  o_entry_d timestamp NULL DEFAULT NULL,
  PRIMARY KEY (o_w_id,o_d_id,o_id),
  UNIQUE KEY bmsql_oorder_idx1 (o_w_id,o_d_id,o_carrier_id,o_id)
)
```
几乎立刻就可以看到，这是**缺少索引**，加上即可：
```sql
create index bmsql_oorder_idx2 on bmsql_oorder(o_w_id, o_d_id, o_c_id);
```

总体而言，关键修改就两处，我们都放在 github 上了:
1. [修改 StockLevel 查询](https://github.com/topling/benchmarksql/commit/373fcd07b08eca8a5bf0ccaaf12f8368a652c3f8)
1. [为 bmsql_oorder 添加索引](https://github.com/topling/benchmarksql/commit/99826b1d09513b0e2bf13a8278f17748f2aa6f11)