# 0.8.1
## Producer:
    API: 
    new kafka.javaapi.producer.Producer.Producer<K, V>(java.util.Properties).send(new KeyedMessage<K, V>(${String_topicName}, ${String_key}, ${String_message}))

## Consumer:
### high-level API:
***

    kafka.javaapi.consumer.ConsumerConnector = kafka.consumer.Consumer.createJavaConsumerConnector(new ConsumerConfig(java.util.Properties)) // 生成ConsumerConnector
    Map<${String_topicName}, List<KafkaStream<byte[], byte[]>>> = ConsumerConnector.createMessageStreams(Map<${String_topicName}, ${Integer_threadsNum}>)// 获取topic对应的流信息
    ConsumerIterator<byte[], byte[]> = KafkaStream<byte[], byte[]>.iterator()
    while (ConsumerIterator<byte[], byte[]>.hasNext()){
    	String = ConsumerIterator<byte[], byte[]>.next().message() // 获取消息
    }

### low-level API: 关注offset -> TODO

***

1. 获得所有的parition 
2. 然后获得遍历每个partition，找到每个partition的offset 
3. 然后消费数据

***

# 0.8.2
  新特性：Producer不区分sync、async，新的Producer API（参考0.10）

***

# 0.9
  新特性：Consumer没有high-level和low-level之分，新的Comsumer API（支持消息订阅，外部存储offset，支持多线程）（参考0.10）；
  其他：安全特性、Kafka Connect模块

***

# 0.10
  新特性：Message中加入Timestamp，如果没有被用户声明，该字段会被自动设为被发送的时间；
  其他：机架感知，SASL增强等

***

## Producer:
    API:
    KafkaProducer<K, V>.send(new ProducerRecord<K, V>(${topicName}, ${Integer_partitionNo}, ${long_timestamp}, ${Object_key}, ${Object_value}), org.apache.kafka.clients.producer.Callback<I>)
    ${Integer_partitionNo}: 分区号，如果使用默认分区器或者自定义分区器，则为null
    ${long_timestamp}: 数据时间戳，使得Consumer可以通过除了offset方式获取历史信息

自定义分区器类通过配置partitioner.class设置，继承org.apache.kafka.clients.producer.Partitioner，重写 public int partition(String topic, Object key, byte[] keyBytes, Object value, byte[] valueBytes, Cluster cluster);
    
    默认分区器org.apache.kafka.clients.producer.internals.DefaultPartitioner
    
    public int partition(String topic, Object key, byte[] keyBytes, Object value, byte[] valueBytes, Cluster cluster) {
    	List<PartitionInfo> partitions = cluster.partitionsForTopic(topic); // 获取该topic的分区
    	int numPartitions = partitions.size();
    	if (keyBytes == null) {
    		int nextValue = nextValue(topic);// 使消息均匀分布在不同partition下
    		List<PartitionInfo> availablePartitions = cluster.availablePartitionsForTopic(topic);
    		if (availablePartitions.size() > 0) {
    			int part = Utils.toPositive(nextValue) % availablePartitions.size();
    			return availablePartitions.get(part).partition();
    		} else {
    			// no partitions are available, give a non-available partition
    			return Utils.toPositive(nextValue) % numPartitions;
    		}
    	} else {
    		// hash the keyBytes to choose a partition
    		return Utils.toPositive(Utils.murmur2(keyBytes)) % numPartitions;
    	}
    }
    
    private int nextValue(String topic) {
    	AtomicInteger counter = topicCounterMap.get(topic);
    	if (null == counter) {
    		counter = new AtomicInteger(new Random().nextInt());
    		AtomicInteger currentCounter = topicCounterMap.putIfAbsent(topic, counter);
    		if (currentCounter != null) {
    			counter = currentCounter;
    		}
    	}
    	return counter.getAndIncrement();
    }

## Consumer：
    API:
    comsumer = new org.apache.kafka.clients.consumer.KafkaConsumer<String, String>(java.util.Properties)
    consumer.subscribe(${List<String>_topicNames)) // 消息订阅（0.9版本引入）
    while (true){
    org.apache.kafka.clients.consumer.ConsumerRecords.ConsumerRecords<String, String> records = consumer.poll(${long_timeout}) // 阻塞方式
    for (ConsumerRecord<String, String> record : records) {
        record.topic()
        record.key()
        record.value()
        record.checksum()
        record.offset()
        record.partition()
        record.serializedKeySize()
        record.serializedValueSize()
        record.timestamp()
    }
    // consumer.commitSync();// 同步方式提交，阻塞直至成功或者异常 
                             // 只支持kafka存储的offset方式，其他外部存储维护offset则不适合该API
    }

***
# 0.11
  新特性：支持EOS（exactly-once semantics）[Kafka 0.11.0.0 是如何实现 Exactly-once 语义的](https://blog.csdn.net/zhangjun5965/article/details/78218169)；
  
  其他：...