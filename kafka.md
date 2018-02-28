```
./kafka-topics.sh --zookeeper=lmidkfi01.mnt.fr:2181,lmidkfi02.mnt.fr:2181,lmidkfi03.mnt.fr:2181 --describe --topic=__consumer_offsets
Topic:__consumer_offsets          PartitionCount:50            ReplicationFactor:1         Configs:segment.bytes=104857600,cleanup.policy=compact,compression.type=producer
               Topic: __consumer_offsets         Partition: 0         Leader: 1            Replicas: 1          Isr: 1
               […]
               Topic: __consumer_offsets         Partition: 49       Leader: 1            Replicas: 1          Isr: 1
```

```
cat ../../consumer_offsets_to_cluster_replication_factor_3.json 
{"version":1,
  "partitions":[
     {"topic":"__consumer_offsets","partition":0,"replicas":[1,2,3]},
     […]
     {"topic":"__consumer_offsets","partition":49,"replicas":[1,2,3]}
]}

```
``` 
./kafka-reassign-partitions.sh --zookeeper=lmidkfi01.mnt.fr:2181,lmidkfi02.mnt.fr:2181,lmidkfi03.mnt.fr:2181 --reassignment-json-file=../../consumer_offsets_to_cluster_replication_factor_3.json --execute
Current partition replica assignment
Successfully started reassignment of partitions
```

```
./kafka-topics.sh --zookeeper=lmidkfi01.mnt.fr:2181,lmidkfi02.mnt.fr:2181,lmidkfi03.mnt.fr:2181 --describe --topic=__consumer_offsetsTopic:__consumer_offsets     PartitionCount:50               ReplicationFactor:3         Configs:segment.bytes=104857600,cleanup.policy=compact,compression.type=producer
               Topic: __consumer_offsets         Partition: 0         Leader: 1            Replicas: 1,2,3   Isr: 1,3,2
               […]
               Topic: __consumer_offsets         Partition: 49       Leader: 1            Replicas: 1,2,3   Isr: 1,3,2
```

