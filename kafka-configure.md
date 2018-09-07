## 0.8.1
### Producer:
    metadata.broker.list=xxx # kafka节点列表
    partitioner.class=com.meituan.mafka.client.producer.CustomizePartitioner # 指定分区处理类。默认kafka.producer.DefaultPartitioner，表通过key哈希到对应分区
    compression.codec=none # 是否压缩，默认0表示不压缩，1表示用gzip压缩，2表示用snappy压缩。
                           # 压缩后消息中会有头来指明消息压缩类型，故在消费者端消息解压是透明的无需指定
    serializer.class=kafka.serializer.StringEncoder # 指定序列化处理类，默认为kafka.serializer.DefaultEncoder,即byte[]
                                                    # serializer.class=kafka.serializer.DefaultEncoder
                                                    # serializer.class=kafka.serializer.StringEncoder

    request.required.acks=0  # producer接收消息ack的时机.默认为0.   
                             # 0: producer不会等待broker发送ack   
                             # 1: 当leader接收到消息之后发送ack
                             # 2: 当所有的follower都同步消息成功后发送ack.

                             # 在向producer发送ack之前,broker允许等待的最大时间
                             # 如果超时,broker将会向producer发送一个error ACK.意味着上一次消息因为某种
                             # 原因未能成功(比如follower未能同步成功)
    request.timeout.ms=10000 # 请求超时时间
       
    
    
    producer.type=sync # 同步还是异步发送消息，默认“sync”表同步，"async"表异步。异步可以提高发送吞吐量,
                       # 也意味着消息将会在本地buffer中,并适时批量发送，但是也可能导致丢失未发送过去的消息  
    ############## 异步发送 (以下四个异步参数可选) ####################  
    queue.buffering.max.ms = 5000 # 在async模式下,当message被缓存的时间超过此值后,将会批量发送给broker,默认为5000ms
                                  # 此值和batch.num.messages协同工作

    queue.buffering.max.messages=20000 # 在async模式下,producer端允许buffer的最大消息量 
                                       # 无论如何,producer都无法尽快的将消息发送给broker,从而导致消息在producer端大量沉积
                                       # 此时,如果消息的条数达到阀值,将会导致producer端阻塞或者消息被抛弃，默认为10000 

    batch.num.messages=500 # 如果是异步，指定每次批量发送数据量，默认为200

    queue.enqueue.timeout.ms=-1 # 当消息在producer端沉积的条数达到"queue.buffering.max.meesages"后
                                # 阻塞一定时间后,队列仍然没有enqueue(producer仍然没有发送出任何消息)
                                # 此时producer可以继续阻塞或者将消息抛弃,此timeout值用于控制"阻塞"的时间
                                # -1: 无阻塞超时限制,消息不会被抛弃
                                # 0:立即清空队列,消息被抛弃


    message.send.max.retries=3  # 当producer接收到error ACK,或者没有接收到ACK时,允许消息重发的次数
                                # 因为broker并没有完整的机制来避免消息重复,所以当网络异常时(比如ACK丢失)
                                # 有可能导致broker接收到重复的消息,默认值为3
       

    topic.metadata.refresh.interval.ms=60000 # producer刷新topic metada的时间间隔,producer需要知道partition leader的位置,以及当前topic的情况
                                             # 因此producer需要一个机制来获取最新的metadata,当producer遇到特定错误时,将会立即刷新
                                             # (比如topic失效,partition丢失,leader失效等),此外也可以通过此参数来配置额外的刷新机制，默认值600000

***


### Consumer：
    zookeeper.connect=192.168.2.225:2181,192.168.2.225:2182,192.168.2.225:2183 # zookeeper连接服务器地址
    
    zookeeper.session.timeout.ms=5000 # zookeeper的session过期时间，默认5000ms，用于检测消费者是否挂掉，当消费者挂掉，其他消费者要等该指定时间才能检查到并且触发重新负载均衡
    zookeeper.connection.timeout.ms=10000  
    
    zookeeper.sync.time.ms=2000 # 指定多久消费者更新offset到zookeeper中
                                # 注意offset更新时基于time而不是每次获得的消息。一旦在更新zookeeper发生异常并重启，将可能拿到已拿到过的消息  
    
    group.id=xxx #指定消费组

    auto.commit.enable=true # 当consumer消费一定量的消息之后,将会自动向zookeeper提交offset信息
                            # 注意offset信息并不是每消费一次消息就向zk提交一次,而是现在本地保存(内存),并定期提交,默认为true

    auto.commit.interval.ms=1000 # 自动更新时间。默认60 * 1000
    
    conusmer.id=xxx # 当前consumer的标识,可以设定,也可以有系统生成,主要用来跟踪消息消费情况,便于观察
    
    client.id=xxxx # 消费者客户端编号，用于区分不同客户端，默认客户端程序自动产生

    queued.max.message.chunks=50 # 最大取多少块缓存到消费者(默认10)

    rebalance.max.retries=5  # 当有新的consumer加入到group时,将会reblance,此后将会有partitions的消费端迁移到新
                             # 的consumer上,如果一个consumer获得了某个partition的消费权限,那么它将会向zk注册
                             # "Partition Owner registry"节点信息,但是有可能此时旧的consumer尚没有释放此节点,
                             # 此值用于控制,注册节点的重试次数.

    fetch.min.bytes=6553600  # 获取消息的最大尺寸,broker不会像consumer输出大于此值的消息chunk
                             # 每次feth将得到多条消息,此值为总大小,提升此值,将会消耗更多的consumer端内存

    fetch.wait.max.ms=5000 # 当消息的尺寸不足时,server阻塞的时间,如果超时,消息将立即发送给consumer

    socket.receive.buffer.bytes=655360
    
    auto.offset.reset=smallest # 如果zookeeper没有offset值或offset值超出范围。那么就给个初始的offset。有smallest、largest、
                               # anything可选，分别表示给当前最小的offset、当前最大的offset、抛异常。默认largest
    
    derializer.class=kafka.serializer.DefaultDecoder # 指定序列化处理类，默认为kafka.serializer.DefaultDecoder,即byte[]


***
##  0.9 && 0.10
### Producer:
具体参数参考官方文档：[kafka0.101 Producer配置](http://kafka.apache.org/0101/documentation.html#consumerconfigs)

    常用参数：
    
    bootstrap.servers : broker列表

    key.serializer : 用于实现Serializer接口的Serializer类，例如：org.apache.kafka.common.serialization.StringSerializer
    value.serializer : 用于实现Serializer接口的值的Serializer类，例如：org.apache.kafka.common.serialization.StringSerializer

    ack : 在完成请求之前，Producer要求leader收到的确认数量。这可以控制发送记录的持久性，默认1
          acks=0 生产者将不会等待来自服务器的任何确认。该记录将立即添加到套接字缓冲区并视为已发送。在这种情况下，无法保证服务器已收到记录，并且retries配置将不会生效（因为客户端通常不会知道任何故障）。为每条记录返回的偏移量始终设置为-1。
          acks=1这将意味着leader将记录写入其本地日志，但无需等待所有关注者的完全确认即可做出回应。在这种情况下，如果leader在确认记录后立即失败但在关注者复制之前，则记录将丢失。
          acks=all or acks=-1这意味着leader将等待整套同步副本以确认记录。这保证了只要至少一个同步副本仍然存活，记录就不会丢失。这是最强有力的保证。这相当于acks = -1设置。
    
    buffer.memory : Producer可用于缓冲等待发送到服务器的记录的内存总字节数，默认33554432（32M）。如果记录的发送速度快于可以传送到服务器的记录，则生产者将阻止记录，max.block.ms之后它将抛出异常。
                    此设置应大致对应于生产者将使用的总内存，但不是硬约束，因为并非生产者使用的所有内存都用于缓冲。一些额外的内存将用于压缩（如果启用压缩）以及维护正在进行的请求。
    
    compression.type : Producer生成的所有数据的压缩类型。默认值为none（即无压缩）。有效值是none，gzip，snappy，或lz4。压缩是完整批次的数据，因此批处理的功效也会影响压缩比（更多的批处理意味着更好的压缩）
    retries :  设置大于零的值将导致客户端重新发送任何发送失败且具有潜在瞬态错误的记录，默认0。请注意，此重试与客户端在收到错误时重新发送记录时没有什么不同。允许重试而不设置max.in.flight.requests.per.connection为1可能会更改记录的顺序，因为如果将两个批次发送到单个分区，并且第一个失败并重试但第二个批次成功，则第二个批次中的记录可能首先出现
    request.timeout.ms : 配置控制客户端等待请求响应的最长时间。如果在超时之前未收到响应，则客户端将在必要时重新发送请求，或者如果重试耗尽则请求失败。
    
    # 0.9版本引入的可选安全配置
    ssl.key.password : 密钥库文件中私钥的密码，默认null。这对于客户来说是可选的
    ssl.keystore.location : 密钥库文件的位置，默认null。这对于客户端是可选的，可用于客户端的双向身份验证
    ssl.keystore.password : 密钥库文件的商店密码，默认null。这对于客户端是可选的，仅在配置了ssl.keystore.location时才需要
    ssl.truststore.location : 信任库文件的位置，默认null
    ssl.truststore.password : 信任库文件的密码，默认null
### Consumer:
[kafka0.101 Consumer配置](http://kafka.apache.org/0101/documentation.html#consumerconfigs)
    
    常用参数：

    bootstrap.servers : broker 列表，不需要全部的broker信息，内部会自动发现brokers，0.8版本之前zookeeper.connect参数，consumer直接和zookeeper通信，对其压力大，存在性能问题；0.9版本直与broker通信，brokers选举一个group coordinator，与zookeeper通信（负载均衡consumer与partition等）
    key.deserializer : 实现Deserializer接口的Key反序列化器类，例如：org.apache.kafka.common.serialization.StringDeserializer
    value.deserializer : 用于实现Deserializer接口的Value的反序列化器类，例如：org.apache.kafka.common.serialization.StringDeserializer
    
    fetch.min.bytes : 服务器应为获取请求返回的最小数据量，默认1。如果数据不足，请求将在回答请求之前等待那么多数据累积。默认设置为1个字节意味着只要单个字节的数据可用或者提取请求超时等待数据到达，就会应答提取请求。将此值设置为大于1将导致服务器等待更大量的数据累积，这可能会以一些额外的延迟为代价来提高服务器吞吐量
    group.id : 消费组Id
    heartbeat.interval.ms : 与Consumer Coordinator的心跳时间。心跳用于确保Consumer的会话保持活动状态，并在新Consumer加入或离开群组时促进重新平衡。该值必须设置为低于session.timeout.ms，但通常应设置为不高于该值的1/3。它可以调整得更低，以控制正常重新平衡的预期时间
    max.partition.fetch.bytes : 服务器将返回的每个分区的最大数据量，默认1048576。如果获取的第一个非空分区中的第一条消息大于此限制，则仍将返回该消息以确保消费者可以取得进展。代理接受的最大消息大小通过message.max.bytes（代理配置）或max.message.bytes（主题配置）定义。请参阅fetch.max.bytes以限制使用者请求大小
    session.timeout.ms : 使用Kafka的组管理工具时检测消费者故障的超时时间，默认10000。消费者定期发送心跳以指示Comsumer Management的活跃性。如果在此会话超时到期之前代理没有收到心跳，则代理将从该组中删除此使用者并启动重新负载均衡。请注意，该值必须在代理配置中由group.min.session.timeout.msand 配置的允许范围内group.max.session.timeout.ms
    
    # 0.9引入安全机制
    ssl.key.password : 密钥库文件中私钥的密码。这对于客户来说是可选的，默认null
    ssl.keystore.location : 密钥库文件的位置。这对于客户端是可选的，可用于客户端的双向身份验证，默认null
    ssl.keystore.password : 密钥库文件的商店密码。这对于客户端是可选的，仅在配置了ssl.keystore.location时才需要，默认null
    ssl.truststore.location : 信任库文件的位置，默认null
    ssl.truststore.password : 信任库文件的密码，默认null