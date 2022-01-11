# 1. Time Zone and NTP
## /etc/ntp.conf
|  Configuration | Sample value  |  Description  |
| ---- | ---- | ---- |
|  restrict [your network address] mask [your netmask] [option] |  172.20.1.0 / 255.255.255.0 | Allow the specified IP address to access NTP <br>----<br>option:<br>&nbsp; &nbsp; nomodify: &nbsp; &nbsp; Responds to time queries, but ignores requests to change the time <br> &nbsp; &nbsp; notrap:  &nbsp; &nbsp; Prevent control message protocol traps|
|  server [IP address of the server] prefer  |  127.127.1.0  | Specifies the preferred NTP server when synchronizing the time |
|  fudge [IP address of the server] stratum 10  | 127.127.1.0 | Reads the hardware clock of the specified host (usually itself), with Strum set to the tenth lowest priority. (If you want to refer to an external NTP server, you can comment it out.) |

## /etc/systemd/timesyncd.conf
|  Configuration | Sample value  |  Description  |
| ---- | ---- | ---- |
|  NTP=[NTP server] or [your own NTP Server]  | 0.id.pool.ntp.org / 172.20.1.188 | Specify the synchronization server |

# 5. MongoDB
## /etc/mongod.conf
|  Configuration | Sample value  |  Description  |
| ---- | ---- | ---- |
| net: <br> &nbsp; &nbsp; port: [port number] | 27017 | Default port number of the MongoDB server|
| net: <br> &nbsp; &nbsp; bindIp: [IP address] | 0.0.0.0 | Allow access from all clients |
| replication: <br> &nbsp; &nbsp; replSetName: [name] | rs0 | The name of the replica set |
| security: <br> &nbsp; &nbsp; authorization: [status] | enabled | Enable user authentication |

*Reference : https://docs.mongodb.com/manual/reference/configuration-options/#configuration-file*

# 7.Kafka
## docker-compose.yml
|  Configuration | Sample value  |  Description  |
| ---- | ---- | ---- |
| KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://broker:29092,PLAINTEXT_HOST://[Kafka broker]:9092 | 172.16.2.40 |Specify the address to access the Kafka broker from outside the Docker container |

*Reference : https://docs.confluent.io/platform/current/installation/docker/config-reference.html*

## connector.json
|  Configuration | Sample value  |  Description  |
| ---- | ---- | ---- |
|"connect.mqtt.hosts" : "tcp://[MQTT broker]:1883"| 172.16.2.30 | Address of MQTT broker |

*Reference: https://docs.lenses.io/4.3/integrations/connectors/stream-reactor/sources/mqttsourceconnector/#options*

# 8. Spark & KaspaCore
## /usr/local/spark/conf/spark-env.sh
|  Configuration | Sample value  |  Description  |
| ---- | ---- | ---- |
| SPARK_MASTER_HOST=[IP address] | localhost | Allow only access to the Spark master from yourself and prohibit access from outside |
| SPARK_MASTER_PORT=[Port number] | 7077 | Default port number of the Spark master |
| SPARK_PUBLIC_DNS=[Public Address of Spark Server] | 172.16.2.50 | The public DNS name or IP address of the Spark master and workers.|
| SPARK_WORKER_OPTS=[option] | -Dspark.worker.cleanup.enabled=true | Configuration properties that apply only to the worker in the form "-Dx=y". <br>----<br>option:<br>&nbsp; &nbsp; -Dspark.worker.cleanup.enabled: &nbsp; &nbsp; Enable periodic cleanup of worker / application directories. <br>|

*Reference : https://spark.apache.org/docs/latest/spark-standalone.html*

## KaspaCoreSystem/src/main/resources/application.conf 
|  Configuration | Sample value  |  Description  |
| ---- | ---- | ---- |
| KAFKA_BROKER_URL = "[Kafka Server]:9092" | 172.16.2.40 | |
| SCHEMA_REGISTRY_URL = "http://[Kafka Server]:8081"| 172.16.2.40 | |
| KAFKA_INPUT_TOPIC = "snoqttv5"| snoqttv5 | |
| KAFKA_STARTING_OFFSET = "latest" | latest | |
| KAFKA_BROKER_URL_OUTPUT = "[Kafka Server]:9092" | 172.16.2.40 | |
| KAFKA_OUTPUT_TOPIC = "hitcountsec" | - | |
| SPARK_MASTER = "spark://localhost:7077" | - | |
| SPARK_APP_NAME = "Kaspa Core System Ultimate" | - | |
| SPARK_APP_ID = "KaspaCoreUltimate" | - | |
| SPARK_CASSANDRA_CONNECTION_HOST = "[Cassandra Server]"| 172.16.2.70 | |
| GEOIP_PATH = "hdfs://localhost:9000/user/[username]/file/maxmind/GeoLite2-City.mmdb" | - | |
| GEOIP_FILENAME = "GeoLite2-City.mmdb" | - | |
| HADOOP_EVENT_FILE_PATH = "hdfs://localhost:9000/user/[username]/kaspa/" | - | |
| HADOOP_SCHEMA_FILE_PATH = "hdfs://localhost:9000/user/[username]/schema/raw_kaspa/schema.json" | - | |
| CHECKPOINT_LOCATION = "hdfs://localhost:9000/user/[username]/kaspa-checkpoint/" | - | |
| KAFKA_CHECKPOINT_LOCATION = "hdfs://localhost:9000/user/[username]/kafka-checkpoint/" | - | |
| CASSANDRA_USERNAME = "[Cassandra User]" | - | |
| CASSANDRA_PASSWORD = "[Cassandra Password]"| - | |
| CASSANDRA_KEYSPACE = "kaspa" | - | |
| MONGODB_URI = "mongodb://[MongoDB User]:[MongoDB Password]@[MongoDB Server]:27017/stevia?replicaSet=rs0&authSource=admin"| 172.16.2.80 | |

## KaspaCoreSystem/src/main/scala/me/mamotis/kaspacore/jobs/DataStream.scala
|  Configuration |  value  |  Description  |
| ---- | ---- | ---- |
|val writeConfig: WriteConfig = WriteConfig(Map("uri" -> "[Connection URL of MongoDB]"))| mongodb://user:password@172.16.2.80:27017/stevia.event?replicaSet=rs0&authSource=admin | Connection URL for writing to mongoDB |
| .foreach(writerMongoSig("[Connection URL of MongoDB]"))| mongodb://user:password@172.16.2.80:27017/stevia.event1s?replicaSet=rs0&authSource=admin | Connection URL for writing to mongoDB |

# 9. Kaspa Dashboard
## ~/dashboard/KaspaServices/kaspaservices.env
|  Configuration |  value  |  Description  |
| ---- | ---- | ---- |
| CASSANDRA_USERNAME=[Cassandra User]| user | set ID to login cassandra |
| CASSANDRA_PASSWORD=[Cassandra Password]| password | set password to login cassandra | 
| CASSANDRA_CLUSTER_HOST=[cassandra server]| 172.16.2.70 | IP address of the Cassandra server |

# 10. Stevia
## ~/stevia/resources/values.js
|  Configuration |  value  |  Description  |
| ---- | ---- | ---- |
| mongoUrl: [Connection URL of MongoDB] | mongodb://user:password@172.16.2.80:27017/ | Connection URL for reading to mongoDB|