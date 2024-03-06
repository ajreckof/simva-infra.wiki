# 00.01. Utils

Environment variables (url, users, passwords, keys, etc) can be found at : https://github.com/e-ucm/simva-infra/blob/master/docker-stacks/etc/simva.d/simva-env.sh

By default the external domain of SIMVA is https://external.test/.

# 00.02. Traefik

Traefik is a gateway where services are registered to provide a gateway for components to access the outside world and can be acessible at https://traefik.external.test.

![Screenshot](img/01-Traefik-Traefik.png?raw=true "Traefik")

# 00.03. Keycloak

![Screenshot](img/02-Keycloak-Keycloak.png?raw=true "Keycloak")

KeyCloak is used for user authentication, Roles and permissions management and Policy management and can be accessible via https://sso.external.test/.

![Screenshot](img/02-Keycloak-Keycloak-Admin.png?raw=true "Keycloak Administration")

## 00.03.01. User authentication

## 00.03.02. Roles and permissions management

![Screenshot](img/02-KeyCloak-Roles.png?raw=true "Keycloak Roles")

## 00.03.03. Policy management

# 00.04. Mail

A SMTP server is running to validate mails in SIMVA.

# 00.05. LimeSurvey

![Screenshot](img/03-LimeSurvey.png?raw=true "LimeSurvey")

## 00.05.01. LimeSurvey
LimeSurvey is used for create surveys and validate studies via a survey. It can be accessible via https://limesurvey.external.test/.

![Screenshot](img/03-LimeSurvey-create-import-survey.png?raw=true "LimeSurvey Create Survey")

LimeSurvey use a SAML custom plugin for keycloak auth.

## 00.05.02. RemoteControl API

The remote Control API for LimeSurvey can be found at :
* [Official Documentation](https://manual.limesurvey.org/RemoteControl_2_API)
* Endpoint : https://limesurvey.external.test/admin/remotecontrol/

![Screenshot](img/03-LimeSurvey-RemoteControlAPI.png?raw=true "RemoteControl API")

# 00.06. Minio

Minio is used for trace storage. It is a Amazon S3 clone and uses buckets for file management. 

Minio is accessible at https://minio.external.test.

![Screenshot](img/04-Minio.png?raw=true "Minio")

# 00.07.Kafka

## 00.07.01. Kafka Topics
Kafka Topics is a tail of traces. Kafka Topics UI can be accessible at https://topics-ui.external.test/.

![Screenshot](img/05-Kafka-Topics.png?raw=true "Kafka Topics UI")

## 00.07.02. Kafka Connect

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
# 00.07. Portainer logs
Portainer is use for display all Docker logs and container monitoring. It allows quick debugging of infrastructure components. It is accessible at https://portainer.external.test/.

![Screenshot](img/09-SIMVA-Portainer.png?raw=true "Portainer Homepage")

![Screenshot](img/09-SIMVA-Portainer-Stacks.png?raw=true "Portainer List of stacks")

![Screenshot](img/09-SIMVA-Portainer-Containers.png?raw=true "Portainer List of containers")

![Screenshot](img/09-SIMVA-Portainer-Logs.png?raw=true "Portainer Logs")