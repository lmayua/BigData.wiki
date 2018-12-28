[windows安装hadoop-2.7.6](https://blog.csdn.net/taogumo/article/details/80693292)
[windows安装mysql-8.0](https://www.cnblogs.com/tangyb/p/8971658.html)
[windows安装hive-2.1.1](https://www.2cto.com/net/201805/742855.html)

HDFS:
NameNode:接受客户端请求，管理DataNode映射，通过HeartBeat监控DataNode健康状态；1个
SencondaryNameNode：冷备份方式，同时分担NameNode工作；1个
DataNode：存放HDFS block：多个节点

例如存放1T文件，需要3T物理空间，3T网络带宽；即数据会生成3个副本
1.如果客户端为DataNode，则存放的数据为：A.本客户端DataNode；B.其他机架上的DataNode；C.同B的机架上不同的DataNode；
2.客户端非DataNode，则存放的数据为：A.随机DataNode；B、C同上；

写流程：
File --> 分为多个block --> 每个block分为多个package --> 多个package根据上边的规则存放到不同DataNode上 --> 依次把所有block存完 --> 通知NameNode流程结束

读流程：
客户端发送请求 --> NameNode --> 发送请求到不同DataNode --> 以就近原则获取组成文件的block



HBase：
二级索引：
1.创建索引表
创建列信息和RowKey的二级索引表；
列过多不适合

2.列索引
使用单独列族存储索引，索引列值存储用户数据的列索引，或者索引列族不存储任何值而是用RowKey关联用户数据的列索引。

适合单行有上百万Qualifier的数据模型，如网盘应用中网盘ID作为rowkey，网盘的目录元数据都存储在一个hbase row内。（facebook消息模型也是此方案）

缺点：
本质是空间换时间的做法

3.coprocessor
Observer & Endpoint
Observer：相当于触发器，在get、put、delete、scan操作前或者后会有相应的处理（preGet、prePut或者postGet、postPut等），性能比HBase的Filter高；
Endpoint：相当于存储过程，通过回调方法，写HBase的相关操作，其实底层封装了一个HTable（比如计算行数，最小值最大值等）

Observer和Endpoint都需要在HBase服务端运行，需要导出Jar包，在服务端设置加载方式（hbase-site.xml或者执行命令加载）



Kafka：
为什么要用Kafka，消息队列？
解耦；并发控制；顺序执行；负载均衡；降低复杂度；相对轻量级（一般只需要依赖Zookeeper）；高吞吐量（10M/s）;

RabbitMq：重量级；Redis：不适合大数据量消息

相关概念：
Producer：生成者
Customer：消费者
Broker：节点
Topic：主题
Group：组
Partition：分区
Offset：偏移量，消息顺序

配置策略：
At most once ：消息可能会丢失，但绝不会重复传输
At least one ：消息觉不会丢，但可能会重复传输
Exactly once ：每条消息肯定会被传输一次且仅传输一次，很多时候这是用户所想要的；

考虑数据丢失和重复传输问题，考虑引入Offset（低层API）;

重复：
底层根本原因：已经消费了数据，但offset没提交
原因1：强行kill线程，导致消费后的数据，offset没有提交。
原因2：设置offset为自动提交，关闭Kafka时，如果在close之前，调用consumer.unsubscribe()则有可能部分offset没提交，下次重启会重复消费
原因3（重复消费最常见的原因）：消费后的数据，当offset还没有提交时，partition就断开连接。比如，通常会遇到消费的数据，处理很耗时，导致超过了Kafka的session timeout时间（0.10.x版本默认是30秒），那么就会reblance重平衡，此时有一定几率offset没提交，会导致重平衡后重复消费。

丢失：
猜测：设置offset为自动定时提交，但offset被自动定时提交时，数据还在内存中为处理，此时刚好把线程kill掉，那么offset已经提交了，但是数据为处理，导致这部分内存中的数据丢失。

解决方案：
理论上记录offset，下一个group consumer可以接着记录的offset位置继续消费。

offset记录方案：
每次消费是更新每个topic+partition位置的offset在内存中，
Map<key,value>，key = topic + '-' + partition，value=offset
当调用关闭consumer线程是，把上面的Map的offset数据记录到文件中（分布式集群可能要记录到Redis中）；
下一次启动consumer，需要读取上一次的offset信息，方法是以当前的topic+partition为key，以上次的Map中去寻找offset，然后使用consumer.seek()方法指定到上次的offset位置。

***
[spark jar包冲突](https://www.jianshu.com/p/0fe48bc43a8c)

