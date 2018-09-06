# 0.8.1> 
## producer:
sync、async，通过producer.type配置，默认sync

    API: 
    new kafka.javaapi.producer.Producer.Producer<K, V>(java.util.Properties).send(new KeyedMessage<K, V>(${String_topicName}, ${String_key}, ${String_message}))

## consumer:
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
