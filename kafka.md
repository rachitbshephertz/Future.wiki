#Set environment variable for zookeeper
#Start zookeeper 
zkserver
#Start Spark server
.\bin\windows\kafka-server-start.bat .\config\server.properties
#Create topic
kafka-topics.bat --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test
#Start producer
kafka-console-producer.bat --broker-list localhost:9092 --topic test
#Start consumer
kafka-console-consumer.bat --topic test --from-beginning --bootstrap-server localhost:9092


#Links
https://dzone.com/articles/running-apache-kafka-on-windows-os
https://stackoverflow.com/questions/34844209/consumer-not-receiving-messages-kafka-console-new-consumer-api-kafka-0-9