## MySQL Query Plan Bug
在 StockLevel 查询中，BenchmarkSQL 的查询语句是：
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
其中最内层嵌套查询很考验 SQL 优化器，MySQL 8.0 某个版本引入了一个 Bug, 导致了错误的 Query Plan，我们将其中的 `?` 替换为一组实际的参数 `1` 和 `5` 然后 explain 一下
：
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
它生成的 Query Plan 有问题，我们来慢慢地详细展开：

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
从这两个条件我们可以知道这个条件限定了 `ol_o_id` 的不同值只有 20 个，`(d_w_id, d_id)` 和 `ol_o_id` 都相同的数据在 bmsql_order_line 有 106780048 条，只比总数少 10倍，用这个 10 乘以前面的 `20`，大约只有 200 条数据，这相比 `210199` 差了 `1千倍`！所以优化器应该选择生成这个 20 个不同的值，然后再用 `(d_w_id, d_id, ol_o_id)` 作为 key 去搜 bmsql_order_line。

MySQL 的 Bug 就在这里，它的优化器选择了用 `(d_w_id, d_id)` 去 bmsql_order_line 中确定起始位置，然后逐行扫描，看是否满足查询条件，前面的 explain 结果中bmsql_order_line 的 key_len 字段为 8, 就说明了这一点，rows = `120517` 也说明了优化器知道大约要扫描这么多行。

老版本的 MySQL 没有这个问题，阿里云的 PolarDB 也没有这个问题，我一开始以为这是 MyRocks 引入的一个 Bug，还去提交了 [一个 issue](https://github.com/facebook/mysql-5.6/issues/1268)，最后证实在原版 MySQL 上(yum 安装的 mysql-8.0.30)也有这个问题。

象这种隐藏得很深的问题，基本上只能等上游来修，我们只能想办法去规避它！
