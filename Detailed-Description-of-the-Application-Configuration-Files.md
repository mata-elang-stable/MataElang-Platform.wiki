# 1. Time Zone and NTP
## /etc/ntp.conf
|  Configuration | Sample value  |  Description  |
| ---- | ---- | ---- |
|  restrict [your network address] mask [your netmask] [option] |  172.20.1.0 / 255.255.255.0 | NTP通信を許可するためのアクセスリストにネットワークアドレスを追加する。<br>--option--<br>nomodify:時刻問い合わせに応答するが、時刻の変更要求などは無視する 。<br>notrap:制御メッセージプロトコルトラップを防ぐ|
|  server [IP address of the server] prefer  |  127.127.1.0  |   時刻を同期する上位NTPサーバーを指定  |
|  fudge [IP address of the server] stratum 10  | 127.127.1.0 |  指定したホスト（たいていは自分自身）のハードウェア時計を読み込む。Strumが10番目と優先度は低く、最終手段としてハードウェアの時計を読み込む設定　(外部の NTP サーバーを参照するなら、コメントアウトでも OK。）   |

## /etc/systemd/timesyncd.conf
|  Configuration | Sample value  |  Description  |
| ---- | ---- | ---- |
|  NTP=[NTP server] or [your own NTP Server]  | 0.id.pool.ntp.org / 172.20.1.188 | 同期サーバを指定する  |

# 5. MongoDB
## /etc/mongod.conf
|  Configuration | Sample value  |  Description  |
| ---- | ---- | ---- |
| net: <br> &nbsp; &nbsp; port: [port number] | 27017 | Default port number of the MondoDB server|
| net: <br> &nbsp; &nbsp; bindIp: [IP address] | 0.0.0.0 | 全てのクライアントからアクセスを許可する|
| replication: <br> &nbsp; &nbsp; replSetName: [name] | rs0 | The name of the replica set |
| security: <br> &nbsp; &nbsp; authorization: [status] | enabled | ユーザー認証を有効にする |

*Reference : https://docs.mongodb.com/manual/reference/configuration-options/#configuration-file*

# 7.Kafka
## ~/Work_Kafka/docker-compose.yml
|  Configuration | Sample value  |  Description  |
| ---- | ---- | ---- |
| KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://broker:29092,PLAINTEXT_HOST://[Kafka Server]:9092 | 172.16.2.40 |This will allow you to access Kafka from outside the container by advertising the location of Kafka on the Docker host./ Dockerホスト上のKafkaの場所を宣伝することで、コンテナ外からKafkaにアクセスできるようになります。 |

*Reference : https://docs.confluent.io/platform/current/installation/docker/config-reference.html*

## ~/Work_Kafka/connector.json
|  Configuration | Sample value  |  Description  |
| ---- | ---- | ---- |
|"connect.mqtt.hosts" : "tcp://[MQTT server]:1883",| 172.16.2.30 | Contains the MQTT connection end points. Set a private IP to connect the MQTT server. MQTT接続のエンドポイントを含みます|

*Reference: https://docs.lenses.io/4.3/integrations/connectors/stream-reactor/sources/mqttsourceconnector/#options*

# 8. Apache Spark
## usr/local/spark/conf/spark-env.sh
|  Configuration | Sample value  |  Description  |
| ---- | ---- | ---- |
| SPARK_MASTER_HOST=[IP address] | localhost | Bind the master to a specific hostname or IP address, for example a public one. マスターを特定のホスト名またはIPアドレス（例えば公開されているもの）にバインドします。|
| SPARK_MASTER_PORT=[Port number] | 7077 | Start the master on a different port (default: 7077).マスターを別のポートで起動する（デフォルト：7077）。 |
| SPARK_PUBLIC_DNS=[Public Address of Spark Server] | 172.16.2.50 | The public DNS name of the Spark master and workers (default: none). SparkマスターとワーカーのパブリックDNS名（デフォルト：なし）。|
| SPARK_WORKER_OPTS=-Dspark.worker.cleanup.enabled=[true/false] |true | Configuration properties that apply only to the worker in the form "-Dx=y" (default: none). Enable periodic cleanup of worker / application directories. Note that this only affects standalone mode, as YARN works differently. Only the directories of stopped applications are cleaned up. This should be enabled if spark.shuffle.service.db.enabled is "true" Dx=y" の形式でワーカーにのみ適用される設定プロパティ (デフォルト: なし)。Worker / アプリケーションディレクトリの定期的なクリーンアップを有効にします。YARN は異なる動作をするので、これはスタンドアロン・モードのみに影響することに注意してください。停止したアプリケーションのディレクトリのみがクリーンアップされます。spark.shuffle.service.db.enabled が "true" の場合、この機能を有効にする必要があります。|

*Reference : https://spark.apache.org/docs/latest/spark-standalone.html*

## ~/Work_Spark/KaspaCoreSystem/src/main/resources/application.conf 
|  Configuration | Sample value  |  Description  |
| ---- | ---- | ---- |
| KAFKA_BROKER_URL = "[Kafka Server]:9092" | 172.16.2.40 | |
| SCHEMA_REGISTRY_URL = "http://[Kafka Server]:8081"| (e.g. 172.16.2.40) | |
| KAFKA_INPUT_TOPIC = "snoqttv5"| snoqttv5 | |
| KAFKA_STARTING_OFFSET = "latest" | latest | |
| KAFKA_BROKER_URL_OUTPUT = "[Kafka Server]:9092" |  (e.g. 172.16.2.40) | |
| KAFKA_OUTPUT_TOPIC = "hitcountsec" | - | |
| SPARK_MASTER = "spark://localhost:7077" | - | |
| SPARK_APP_NAME = "Kaspa Core System Ultimate" | - | |
| SPARK_APP_ID = "KaspaCoreUltimate" | - | |
| SPARK_CASSANDRA_CONNECTION_HOST = "[Cassandra Server]"| (e.g. 172.16.2.70) | |
| GEOIP_PATH = "hdfs://localhost:9000/user/[username]/file/maxmind/GeoLite2-City.mmdb" | - | |
| GEOIP_FILENAME = "GeoLite2-City.mmdb" | - | |
| HADOOP_EVENT_FILE_PATH = "hdfs://localhost:9000/user/[username]/kaspa/" | - | |
| HADOOP_SCHEMA_FILE_PATH = "hdfs://localhost:9000/user/[username]/schema/raw_kaspa/schema.json" | - | |
| CHECKPOINT_LOCATION = "hdfs://localhost:9000/user/[username]/kaspa-checkpoint/" | - | |
| KAFKA_CHECKPOINT_LOCATION = "hdfs://localhost:9000/user/[username]/kafka-checkpoint/" | - | |
| CASSANDRA_USERNAME = "[Cassandra User]" | - | |
| CASSANDRA_PASSWORD = "[Cassandra Password]"| - | |
| CASSANDRA_KEYSPACE = "kaspa" | - | |
| MONGODB_URI = "mongodb://[MongoDB User]:[MongoDB Password]@[MongoDB Server]:27017/stevia?replicaSet=rs0&authSource=admin"| (e.g. 172.16.2.80) | |

## ~/Work_Spark/KaspaCoreSystem/src/main/scala/me/mamotis/kaspacore/jobs/DataStream.scala
|  Configuration |  value  |  Description  |
| ---- | ---- | ---- |
|val writeConfig: WriteConfig = WriteConfig(Map("uri" -> "mongodb://[MongoDB User]:[MongoDB Password]@[MongoDB Server]:27017/stevia.event?replicaSet=rs0&authSource=admin"))| (e.g. 172.16.2.80) | Writes to MongoDB. Set a private IP to connect the MongoDB Server. mongoDBへの書き込み処理|
| .foreach(writerMongoSig("mongodb://[MongoDB User]:[MongoDB Password]@[mongoDB server]:27017/stevia.event1s?replicaSet=rs0&authSource=admin"))| (e.g. 172.16.2.80) | JavaScript function to apply to each document from the cursor. Override the abstract method. set the private IP to connect to the mongoDB server. カーソルから各文書に適用するJavaScript関数です。 抽象メソッドをオーバーライドします。mongoDBサーバーに接続するためのプライベートIPを設定します。|

# 9. Kaspa Dashboard
## ~/dashboard/KaspaServices/kaspaservices.env
|  Configuration |  value  |  Description  |
| ---- | ---- | ---- |
| CASSANDRA_USERNAME=[Cassandra User]| - | set ID to login cassandra |
| CASSANDRA_PASSWORD=[Cassandra Password]| - | set password to login cassandra | 
| CASSANDRA_CLUSTER_HOST=[cassandra server]| (e.g. 172.16.2.70) | Configure the host to use the Cassandra cluster カサンドラのクラスターを利用するために、ホストを設定します|

# 10. Stevia
## ~/stevia/resources/values.js
|  Configuration |  value  |  Description  |
| ---- | ---- | ---- |
| mongoUrl: mongodb://[MongoDB User]:[MongoDB Password]@[mongoDB server]:27017/,| (e.g. 172.16.2.80)| Set a private IP to connect the mongoDB server mongoDBサーバーに接続するためのプライベートIPを設定します。|