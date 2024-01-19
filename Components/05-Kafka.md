# 05.Kafka

## 05.01. Kafka Topics
Kafka Topics is a tail of traces. Kafka Topics UI can be accessible at https://topics-ui.external.test/.

![Screenshot](img/05-Kafka-Topics.png?raw=true "Kafka Topics UI")

## 05.02. Kafka Connect

Kafka Connect is a sink service that extracts items from the queue and performs processes. It extracts traces from the traces topic and saves them in minio.
Kafka Topics UI can be accessible at https://connect-ui.external.test/.

![Screenshot](img/05-Kafka-Connect.png?raw=true  "Kafka Connect UI")

The configuration of Kafka connect can be found at https://github.com/e-ucm/simva-infra/blob/master/docker-stacks/config/kafka/connect/simva-sink-template.json.

Here you can also find the updated configuration : 
```
connector.class=io.confluent.connect.s3.S3SinkConnector
topics.dir=kafka-topics
flush.size=100
tasks.max=1
topics=traces
s3.part.size=26214400
rotate.interval.ms=600000
store.url=https://minio.external.test
aws.secret.access.key=uok3Ohyieb0keip
partition.field.name=_id
key.converter.schemas.enable=false
format.class=io.confluent.connect.s3.format.json.JsonFormat
partitioner.class=io.confluent.connect.storage.partitioner.JsonFieldPartitioner
value.converter.schemas.enable=false
aws.access.key.id=simva-sink
```