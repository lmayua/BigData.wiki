# 0.8.1> 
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
## Producer:
    API:
    KafkaProducer<K, V>.send(new ProducerRecord<K, V>(${topicName}, ${Integer_partitionNo}, ${long_timestamp}, ${Object_key}, ${Object_value}), org.apache.kafka.clients.producer.Callback<I>)
    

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