## 1.执行引擎  
    
    set hive.execution.engine=mr;                                                 -- 设置执行引擎为MR
    
    set hive.execution.engine=spark;                                              -- 设置执行引擎为Spark，Hive1.1版本支持Spark执行引擎
    set spark.eventLog.enabled=true;                                              -- 
    set spark.eventLog.dir=${hdfsPath};                                           -- 
    set spark.executor.memory=1g;                                                 -- 
    set spark.executor.instances=50;                                              -- 
    set spark.driver.memory=1g;                                                   -- 
    set spark.serializer=org.apache.spark.serializer.KryoSerializer;              -- 

***

## 2.MapReduce配置优化  
### 合理分配task数（Map）  
    
    set mapreduce.input.fileinputformat.split.minsize=200000000;                  -- 输入文件split最小大小(byte)，(默认为1)
    set mapreduce.input.fileinputformat.split.maxsize=300000000;                  -- 输入文件split最大大小(byte)，(默认为Long.MAX_VALUE)
    set mapreduce.input.fileinputformat.split.minsize.per.node=200000000;         -- 
    set mapreduce.input.fileinputformat.split.minsize.per.rack=200000000;         -- 
    --set hive.input.format=org.apache.hadoop.hive.ql.io.CombineHiveInputFormat;  -- 默认值，不需要设置
    
    Tip: 
    mapred.min.split.size = mapreduce.input.fileinputformat.split.minsize
    mapred.max.split.size = mapreduce.input.fileinputformat.split.maxsize
    mapred.min.split.size.per.rack = mapreduce.input.fileinputformat.split.minsize.per.rack
    mapred.min.split.size.per.node = mapreduce.input.fileinputformat.split.minsize.per.node

	
Map task数量：  
&nbsp;&nbsp;&nbsp;&nbsp;1).通过mapred.max.split.size，mapred.max.split.size，dfs.blockSize逻辑（参考以下三者关系）生成splitSize，以splitSize分割；  
&nbsp;&nbsp;&nbsp;&nbsp;2).1)分割的余数如果大于mapred.min.split.size.per.node配置，生成一个split，否则保留；  
&nbsp;&nbsp;&nbsp;&nbsp;3).合并每个rack碎片，碎片大于mapred.min.split.size.per.rack配置，生成一个split，否则保留；  
&nbsp;&nbsp;&nbsp;&nbsp;4).所有碎片合并大小如果大于splitSize生成一个split，无论剩余长度多大都生成一个split；  
&nbsp;&nbsp;&nbsp;&nbsp;Hadoop 2.x默认的block大小是128MB，Hadoop 1.x默认的block大小是64MB，可以在hdfs-site.xml中设置dfs.block.size(单位byte)  
&nbsp;&nbsp;&nbsp;&nbsp;所以存在关系: splitSize >= mapred.min.split.size.per.node >= mapred.min.split.size.per.rack  

splitSize(Map数)由mapred.min.split.size & mapred.max.split.size & dfs.block.size决定，关系如下:   

&nbsp;&nbsp;&nbsp;&nbsp;_**num_map_tasks = max[${mapred.min.split.size},min(${dfs.block.size},${mapred.max.split.size})]**_  

&nbsp;&nbsp;&nbsp;&nbsp;当mapreduce.input.fileinputformat.split.maxsize > mapreduce.input.fileinputformat.split.minsize > dfs.blockSize的情况下，此时的splitSize将由mapreduce.input.fileinputformat.split.minsize参数决定。  
&nbsp;&nbsp;&nbsp;&nbsp;当mapreduce.input.fileinputformat.split.maxsize > dfs.blockSize > mapreduce.input.fileinputformat.split.minsize的情况下，此时的splitSize将由dfs.blockSize配置决定。  
&nbsp;&nbsp;&nbsp;&nbsp;当dfs.blockSize > mapreduce.input.fileinputformat.split.maxsize > mapreduce.input.fileinputformat.split.minsize的情况下，此时的splitSize将由mapreduce.input.fileinputformat.split.maxsize参数决定。  

***

### 避免生成小文件（Reduce）：  
小文件问题：  
1).占用NameNode内存，增大NameNode压力并且读文件耗时长（HDFS元数据信息存放在，NameNode内存中；文件过多，存放在不同的DataNode，NameNode大量通信）  
2).如果没有配置CombineHiveInputFormat，MR会根据文件数量生成Map，浪费资源；  
    
    set hive.merge.mapfiles=true;                               -- 在Map-only的任务结束时合并小文件
    set hive.merge.mapredfiles=true;                            -- 在Map-Reduce的任务结束时合并小文件
    set hive.merge.smallfiles.avgsize=16000000;                 -- 当输出文件的平均大小小于该值时，启动一个独立的map-reduce任务进行文件merge
    set hive.merge.size.per.task=256000000;                     -- 合并文件的大小


## 3.列裁剪 & 分区裁剪
列裁剪：根据业务需要查询指定列，而非使用select * from ...，（hive.optimize.cp=true（默认为true））
分区裁剪：查询分区表时，在WHERE子句或ON子句中限制分区范围（hive.optimize.pruner=true（默认为true））

## 4.Hql优化
### 1).JOIN
在编写带有 join 操作的代码语句时，应该将条目少的表/子查询放在 Join 操作符的左边。 
因为在 Reduce 阶段，位于 Join 操作符左边的表的内容会被加载进内存，载入条目较少的表 可以有效减少 OOM（out of memory）即内存溢出。
所以对于同一个 key 来说，对应的 value 值小的放前，大的放后，这便是“小表放前”原则。 若一条语句中有多个 Join，依据 Join 的条件相同与否，有不同的处理方法。

### 2).MAP JOIN
如果你有一张表非常非常小，而另一张关联的表非常非常大的时候，你可以使用mapjoin此Join 操作在 Map 阶段完成，不再需要Reduce，也就不需要经过Shuffle过程，从而能在一定程度上节省资源提高JOIN效率前提条件是需要的数据在 Map 的过程中可以访问到。比如查询：
Hive版本0.11之后，Hive默认启动该优化，不在需要显示的使用MAPJOIN标记，其会在必要的时候触发该优化操作将普通JOIN转换成MapJoin

### 3).GROUP BY  
  Map端部分聚合（Hive已默认配置，不需要配置）  
  
    hive.map.aggr=true                              -- (默认为true)
    hive.groupby.mapaggr.checkinterval=100000       -- 设定map端进行聚合操作的条目数
  
  GROUP BY造成的数据倾斜  
    
    set hive.groupby.skewindata=true                -- 负载均衡设置  
                                                    -- 先不按GroupBy字段分发，随机分发做一次聚合；额外启动一轮job，用之前预聚合过的数据按GroupBy字段分发再计算最终结果  
												  
### 4).关联产生的数据倾斜  
&nbsp;&nbsp;&nbsp;&nbsp;NULL && 获取业务的某些特殊值  
&nbsp;&nbsp;&nbsp;&nbsp;关联的数据类型不同  
&nbsp;&nbsp;&nbsp;&nbsp;数据分布不均匀  
  
&nbsp;&nbsp;&nbsp;&nbsp;解决方法：  
&nbsp;&nbsp;&nbsp;&nbsp;单独处理倾斜值  
&nbsp;&nbsp;&nbsp;&nbsp;随机值打散  
  
### 5).其他
&nbsp;&nbsp;&nbsp;&nbsp;消灭子查询内的 group by  
&nbsp;&nbsp;&nbsp;&nbsp;消灭子查询内的 COUNT(DISTINCT)，MAX，MIN。  
&nbsp;&nbsp;&nbsp;&nbsp;消灭子查询内的 JOIN  
&nbsp;&nbsp;&nbsp;&nbsp;GROUP BY替代COUNT(DISTINCT)达到优化效果  

参考：[Hive性能优化](https://blog.csdn.net/mrlevo520/article/details/76339075)