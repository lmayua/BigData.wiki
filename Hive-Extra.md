## partition & bucket
    
  partition:  
    
    --set hive.mapred.mode=strict                                                             -- 默认分区为严格模式，查询不带分区会报错；设置成nostrict则可以查询不带分区

  bucket:  
     
    set hive.enforce.bucketing=true                                                           -- 默认为false，使用buckets划分表数据时，必须设置成true
    --set mapreduce.job.reduces=${bucketsNums}                                                -- 可选，指定buckets数量
    create table ...
    ...
    clustered by (${fieldName}) into ${bucketsNums} buckets;                                  -- 创建表时，定义划分buckets的列名和个数

    select * from ${tableName} tablesample(bucket ${bucketsNo} out of ${bucketsNums} on id);  -- 查询时，使用关键字'tablesample'指定bucket查询

优点 & 场景：  
&nbsp;&nbsp;&nbsp;&nbsp;1、方便抽样；常用于数据抽样  
&nbsp;&nbsp;&nbsp;&nbsp;2、提高join查询效率；适用于全量数据，非基于partiton增量数据  

缺点：  
&nbsp;&nbsp;&nbsp;&nbsp;如果通过数据文件LOAD到分桶表中，会存在额外的MR负担；  
&nbsp;&nbsp;&nbsp;&nbsp;bucket一经分配数量确定，不能动态增长；  
&nbsp;&nbsp;&nbsp;&nbsp;实际生产中分桶策略使用频率较低，一般partition，更常见的还是使用数据分区  

***
## 存储文件格式

### textfile: 
    默认方式，无需指定  
    显示指定：  
        stored as textfile  
        or  
        stored as inputformat 'org.apache.hadoop.mapred.TextInputFormat'   
                  outputformat 'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'  
    行式存储，在insert/update速度较快，查询（特别只查几个字段）性能低；空间利用率低；
  
### sequencefile:  
    以二进制格式存储，并压缩，压缩方式：none,record(默认),block  
	显示指定：  
        stored as sequecefile  
        or  
        stored as inputformat 'org.apache.hadoop.mapred.SequenceFileInputFormat'   
                  outputformat 'org.apache.hadoop.hive.ql.io.HiveSequenceFileOutputFormat'  
    行式存储，相对textfile节省空间，IO性能较好  
  	
### rcfile:  
    以二进制格式存储，并压缩，基于列式存储  
    显示指定：  
        stored as rcfile  
        or   
        STORED AS INPUTFORMAT 'org.apache.hadoop.hive.ql.io.RCFileInputFormat'   
                  OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.RCFileOutputFormat'  
    列式存储，列重复高，所以压缩效率更高，IO更小  
  
### orcfile：  
    对rcfile的优化格式，  
    显示指定：  
        stored as orc  
        or  
        stored as inputformat 'org.apache.hadoop.hive.ql.io.orc.OrcInputFormat'   
                  outputformat 'org.apache.hadoop.hive.ql.io.orc.OrcOutputFormat'  
	

和RCFile相比，ORC File格式的优点：  
&nbsp;&nbsp;(1)、每个task只输出单个文件，这样可以减少NameNode的负载；  
&nbsp;&nbsp;(2)、支持各种复杂的数据类型，比如： datetime, decimal, 以及一些复杂类型(struct, list, map, and union)；  
&nbsp;&nbsp;(3)、在文件中存储了一些轻量级的索引数据；  
&nbsp;&nbsp;(4)、基于数据类型的块模式压缩：a、integer类型的列用行程长度编码(run-length encoding);b、String类型的列用字典编码 (dictionary encoding)；  
&nbsp;&nbsp;(5)、用多个互相独立的RecordReaders并行读相同的文件；  
&nbsp;&nbsp;(6)、无需扫描markers就可以分割文件；  
&nbsp;&nbsp;(7)、绑定读写所需要的内存；  
&nbsp;&nbsp;(8)、metadata的存储是用 Protocol Buffers的，所以它支持添加和删除一些列。  

***
## HQL执行顺序
join on && where执行顺序  
区别：  
&nbsp;&nbsp;&nbsp;&nbsp;on是对中间结果进行筛选，where是对最终结果筛选  
执行顺序：  
&nbsp;&nbsp;&nbsp;&nbsp;先进行on的过滤, 而后才进行join  
&nbsp;&nbsp;&nbsp;&nbsp;如果是inner join, 放on和放where产生的结果一样;  
&nbsp;&nbsp;&nbsp;&nbsp;如果有outer join (left or right), 就有区别了, 因为on生效在先, 已经提前过滤了一部分数据, 而where生效在后  

SQL语句执行顺序：  
    from … where … group by … having … select … order by …   
    from … on … join … where … group by … having … select … distinct … order by … limit  

hive语句执行顺序：  
    from … where … select … group by … having … order by …  