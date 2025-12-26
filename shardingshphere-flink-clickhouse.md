shardingshphere
分布式事务
转为分片键查询
clickhouse
数据分片后的查询：
1. minmax，适合范围查询，如时间
2. set()适合基数小的in查询，如省市区，低基数
3. bloom_filter，适合非主键的二级索引equals，大海捞针，中高基数，false_positive误判率，越小误判越少，开销大
4. n_grambf，适用like？按n拆分单词，只能查>=n的
5. tokenbf，适用全文本搜索，将文本tokenize，只能按token查，不能查token内的like

clickhouse join 使用的hash join，右表写入内存，要求表要小
推荐使用物化视图，提前join

物化视图和Projections可以改变原表结构，进行一些预处理，Projections用于单表，物化视图是跨表

数据打平，指将多表的数据，合并成一个宽表，这样不用Join

