 bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test-mysql-jdbc-employee --from-beginning --max-messages 100

bin/connect-standalone.sh config/connect-standalone.properties config/connect-mysql-source.properties

bin/kafka-topics.sh --list --zookeeper localhost:2181

/opt/kafka/bin/kafka-console-consumer.sh  --bootstrap-server 172.31.61.236:9092 --topic test-topic3 --from-beginning
