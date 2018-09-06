## 0.8.1
### Producer:
    metadata.broker.list=192.168.2.105:9092,192.168.2.106:9092 # kafka节点列表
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
### Consumer:
    group.id=xxx # 消费组ID
    zookeeper.connect=xxx # 指定zookeeper的连接的字符串，格式是hostname：port
    consumer.id=xxx # 不需要设置，一般自动产生
    socket.timeout.ms=30*1000 # 网络请求的超时限制，默认值30*1000。真实的超时限制是 max.fetch.wait + socket.timeout.ms
    socket.receive.buffer.bytes=64*1024	# socket用于接收网络请求的缓存大小，默认值64*1024
    fetch.message.max.bytes=1024*1024 # 每次fetch请求中，针对每次fetch消息的最大字节数，默认值1024*1024
    num.consumer.fetchers=1 # 用于fetch数据的fetcher线程数，默认值1
    auto.commit.enable=true # 如果为true，consumer所fetch的消息的offset将会自动的同步到zookeeper，默认true
    auto.commit.interval.ms=60*1000 # consumer向zookeeper提交offset的频率，默认值60*1000
    queued.max.message.chunks=2	# 用于缓存消息的最大数目，以供consumption。每个chunk必须和fetch.message.max.bytes相同
    rebalance.max.retries=4 # 当新的consumer加入到consumer group时，consumers集合试图重新平衡分配到每个consumer的partitions数目。如果consumers集合改变了，当分配正在执行时，这个重新平衡会失败并重入
    fetch.min.bytes=1 # 每次fetch请求时，server应该返回的最小字节数。如果没有足够的数据返回，请求会等待，直到足够的数据才会返回。
    fetch.wait.max.ms=100 # 如果没有足够的数据能够满足fetch.min.bytes，则此项配置是指在应答fetch请求之前，server会阻塞的最大时间。
    rebalance.backoff.ms=2000 # 在重试reblance之前backoff时间
    refresh.leader.backoff.ms=200 # 在试图确定某个partition的leader是否失去他的leader地位之前，需要等待的backoff时间
    auto.offset.reset=largest # zookeeper中没有初始化的offset时，如果offset是以下值的回应：smallest：自动复位offset为smallest的offsetlargest：自动复位offset为largest的offsetanything else：向consumer抛出异常
    consumer.timeout.ms=-1 # 如果没有消息可用，即使等待特定的时间之后也没有，则抛出超时异常
    exclude.internal.topics=true # 是否将内部topics的消息暴露给consumer
    paritition.assignment.strategy=range # 选择向consumer 流分配partitions的策略，可选值：range，roundrobin
    client.id=xxx # 是用户特定的字符串，用来在每次请求中帮助跟踪调用。它应该可以逻辑上确认产生这个请求的应用
    zookeeper.session.timeout.ms=6000 # zookeeper 会话的超时限制。如果consumer在这段时间内没有向zookeeper发送心跳信息，则它会被认为挂掉了，并且reblance将会产生
    zookeeper.connection.timeout.ms=6000 # 客户端在建立通zookeeper连接中的最大等待时间
    zookeeper.sync.time.ms=2000 # ZK follower可以落后ZK leader的最大时间
    offsets.storage=zookeeper # 用于存放offsets的地点： zookeeper或者kafka
    offset.channel.backoff.ms=1000 # 重新连接offsets channel或者是重试失败的offset的fetch/commit请求的backoff时间
    offsets.channel.socket.timeout.ms=10000 # 当读取offset的fetch/commit请求回应的socket 超时限制。此超时限制是被consumerMetadata请求用来请求offset管理
    offsets.commit.max.retries=5 重试offset commit的次数。这个重试只应用于offset commits在shut-down之间。
    dual.commit.enabled=true # 如果使用“kafka”作为offsets.storage，你可以二次提交offset到zookeeper(还有一次是提交到kafka）。在zookeeper-based的offset storage到kafka-based的offset storage迁移时，这是必须的。对任意给定的consumer group来说，比较安全的建议是当完成迁移之后就关闭这个选项
    partition.assignment.strategy=range # 在“range”和“roundrobin”策略之间选择一种作为分配partitions给consumer 数据流的策略； 循环的partition分配器分配所有可用的partitions以及所有可用consumer 线程。它会将partition循环的分配到consumer线程上。如果所有consumer实例的订阅都是确定的，则partitions的划分是确定的分布。循环分配策略只有在以下条件满足时才可以：（1）每个topic在每个consumer实力上都有同样数量的数据流。（2）订阅的topic的集合对于consumer group中每个consumer实例来说都是确定的。