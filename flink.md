exactly-once
flink前置rocketMQ或kafka，可以在故障时，指定位点重新消费
后置rocketMQ或kafka，是依赖事务消息

1. JM负责发送Barrier
2. TM负责在预提交阶段，发送半消息（消费都不可见，但已经在MQ）会返回transactionID
3. SinkOperator将事务元数据transactionID存入快照
4. 提交时，将快照中的transactionID取出，调用MQ将消息可见