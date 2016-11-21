***

* [kafka install](KafkaInstall)

* 客户端消费数据

```
./kafka-console-consumer.sh --topic stream.gatherdata.daily --zookeeper 172.16.1.140:2181/kafka --from-beginning
```

* 生产数据

```
./kafka-console-producer.sh --broker-list 172.16.1.182:9092 --topic open.sys.home

```

***