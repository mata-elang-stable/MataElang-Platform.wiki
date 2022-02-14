[Back to HOME](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki)

- [Time Zone and NTP](#time-zone-and-ntp)
- [Snort](#snort)
- [Cassandra](#cassandra)
- [MongoDB](#mongodb)
- [Hadoop](#hadoop)
- [Kafka](#kafka)
- [Spark & KaspaCore](#spark--kaspacore)
- [Kaspa Dashboard](#kaspa-dashboard)

## Time Zone and NTP

### /etc/ntp.conf

| Configuration | Value| Description |
| :--- | :--- | :--- | 
| restrict [network address] mask [netmask] [options]| restrict <u>172.20.1.0</u> mask <u>255.255.255.0</u> notrap nomodify | Allows the specified network to access NTP server.<br>- notrap: denies control message trap service.<br>- nomodify: responds to time queries, but ignores requests to change the time. |
| server [NTP server] prefer | server 127.127.1.0 prefer | Specifies the preferred NTP server.<br>127.127.1.0 is a pseudo IP address to refer myself used in NTP. |
| fudge [clock server] stratum 10 | fudge 127.127.1.0 stratum 10 | Reads the hardware clock of the specified host (usually itself), with stratum set to the 10th lowest priority.<br>If you want to refer to an external NTP server, you can comment it out. |

*Reference : http://manpages.ubuntu.com/manpages/bionic/man5/ntp.conf.5.html*

### /etc/systemd/timesyncd.conf

| Configuration | Value | Description |
| :--- | :--- | :--- | 
| NTP | 0.id.pool.ntp.org (for Internet available network) <br>or<br><u>172.20.1.188</u> (for closed network) | Specifies the NTP server. |

*Reference : http://manpages.ubuntu.com/manpages/bionic/man5/timesyncd.conf.5.html*

## Snort

### Setup

| Configuration | Value | Description | 
| :--- | :--- | :--- | 
| Protected Subnet | <u>172.16.1.0/24</u> | Protected network address.<br>This is same as "$HOME_NET" of Snort. |
| External Subnet | any | External network address | 
| MQTT Topic | snoqttv5 |     | 
| Mosquitto (MQTT Broker) IP | <u>172.16.2.24</u> | IPv4 address of MQTT in Defense Center |
| Mosquitto (MQTT Broker) Port | 1883 |      | 
| Device ID | <u>sensor_001</u> | Sensor ID | 
| Network Interface | eth1 | NIC connected to the network tap | 
| Company | <u>PT.ABC</u> | Your company or organization | 
| What kind rules do you want to use? | 2. Registered | Snort rule you prefer to use. Community or Registered. | 
| Oinkcode | <u>9b58xxxxxxxxxxb4a8</u> | Download key associated with your snort account | 

### /etc/network/interfaces

```
auto eth1
iface eth1 inet manual
  address 0.0.0.0/0
  up ip link set eth1 promisc on
  down ip link set eth1 promisc off

auto eth2
iface eth2 inet static
  address 172.16.2.24/24    # IP of eht2
```

*Reference : http://manpages.ubuntu.com/manpages/trusty/man5/interfaces.5.html*

## Cassandra

### /etc/cassandra/cassandra.yaml

| Configuration | Value | Description |
| :--- | :--- | :--- | 
| authenticator | PasswordAuthenticator | Authenticates users with names and hashed passwords. |
| rpc_address | 0.0.0.0 | Listens on all interfaces.<br>You must set the broadcast_rpc_address to a value other than 0.0.0.0. |
| broadcast_rpc_address | localhost | The RPC address for broadcast to drivers and other Cassandra nodes. |

*Reference : https://docs.datastax.com/en/cassandra-oss/3.0/cassandra/configuration/configCassandra_yaml.html*

## MongoDB

### /etc/mongod.conf

| Configuration | Value | Description | 
| :--- | :--- | :--- | 
| net.port | 27017 | Default port number of the MongoDB server|
| net.bindIp | 0.0.0.0 | Allow access on all interfaces |
| replication.replSetName | rs0 | The name of the replica set |
| security.authorization | enabled | Enable user authentication |

*Reference : https://docs.mongodb.com/manual/reference/configuration-options/#configuration-file*

## Hadoop

### ~/.bashrc

| Configuration | Value | Description | 
| :--- | :--- | :--- | 
| JAVA_HOME | /usr/lib/jvm/java-8-openjdk-amd64 | Defines the path where Java was installed. |
| HADOOP_HOME | /usr/local/hadoop | Defines the path where Hadoop was installed. |
| PATH | $PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin | Sets the paths to look in when commands are executed. |

### /usr/local/hadoop/etc/hadoop/hadoop-env.sh

| Configuration | Value | Description | 
| :--- | :--- | :--- | 
| JAVA_HOME | /usr/lib/jvm/java-8-openjdk-amd64 | Notifies Hadoop service of the path where Java was installed. |

### /usr/local/hadoop/etc/hadoop/core-site.xml

| Configuration | Value | Description | 
| :--- | :--- | :--- | 
| fs.defaultFS | hdfs://localhost:9000 | Defines the default file system. |

*Reference: https://hadoop.apache.org/docs/r3.1.4/hadoop-project-dist/hadoop-common/ClusterSetup.html*

*Reference: https://hadoop.apache.org/docs/r3.1.4/hadoop-project-dist/hadoop-common/core-default.xml*

### /usr/local/hadoop/etc/hadoop/hdfs-site.xml

| Configuration | Value | Description | 
| :--- | :--- | :--- | 
| dfs.namenode.name.dir | /home/ubuntu/hadoop/dfs/name | Defines the path where the DFS name node should stores the data. |
| dfs.datanode.data.dir | /home/ubuntu/hadoop/dfs/data | Defines the path where the DFS data node should stores the data. |
| dfs.replication | 1 | Defines the default number of block replication. If set to 1, it means no replication. |
| dfs.namenode.rpc-bind-host | 0.0.0.0 | Allows access to the name node on all interfaces. |

*Reference: https://hadoop.apache.org/docs/r3.1.4/hadoop-project-dist/hadoop-common/ClusterSetup.html*

*Reference: https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/hdfs-default.xml*

## Kafka

### docker-compose.yml

| Configuration | Value | Description | 
| :--- | :--- | :--- | 
| KAFKA_ADVERTISED_LISTENERS | PLAINTEXT://broker:29092,<br>PLAINTEXT_HOST://<u>172.16.2.40</u>:9092 | Specifies the address to access Kafka broker from outside the Docker container. |

*Reference : https://docs.confluent.io/platform/current/installation/docker/config-reference.html*

### connector.json

| Configuration | Value | Description | 
| :--- | :--- | :--- | 
| connect.mqtt.hosts | tcp://<u>172.16.2.30</u>:1833 | Specifies the address of MQTT broker. |

*Reference: https://docs.lenses.io/4.3/integrations/connectors/stream-reactor/sources/mqttsourceconnector/#options*

## Spark & KaspaCore

### ~/.bashrc

| Configuration | Value | Description | 
| :--- | :--- | :--- | 
| SPARK_HOME | /usr/local/spark | Defines the path where Spark was installed. |
| PATH | $PATH:$SPARK_HOME/sbin:$SPARK_HOME/bin | Sets the paths to look in when commands are executed. |

### /usr/local/spark/conf/spark-env.sh

| Configuration | Value | Description | 
| :--- | :--- | :--- | 
| SPARK_MASTER_HOST | <u>localhost</u> | The address of Spark master |
| SPARK_MASTER_PORT | 7077 | Default port number of Spark master |
| SPARK_PUBLIC_DNS | <u>172.16.2.50</u> | The public address of the Spark master |
| SPARK_WORKER_OPTS | "-D<u>x=y</u> -D<u>x=y</u> ..." | Configuration properties that apply only to the worker in the form "-Dx=y".<br>See below for a list of possible options. |

SPARK_WORKER_OPTS supports the following properties:

| Property (x) | Value (y) | Description | 
| :--- | :--- | :--- |
| spark.worker.cleanup.enabled | true | Enables periodic cleanup of worker / application directories. |
| spark.worker.cleanup.appDataTtl | 604800 | The number of seconds to retain application work directories.<br>604800 secs = 7 days (7 * 24 * 3600) |

*Reference : https://spark.apache.org/docs/latest/spark-standalone.html*

### /usr/local/spark/conf/log4j.properties

| Configuration | Value | Description | 
| :--- | :--- | :--- | 
| log4j.rootCategory | ERROR, console | Sets default logger level of Spark to ERROR and output to console. |

### KaspaCoreSystem/src/main/resources/application.conf 

| Configuration | Value | Description | 
| :--- | :--- | :--- | 
| KAFKA_BROKER_URL | "<u>172.16.2.40</u>:9092" | The connection URL for Kafka broker |
| SCHEMA_REGISTRY_URL | "http://<u>172.16.2.40</u>:8081" | The connection URL for schema registry |
| KAFKA_INPUT_TOPIC | "snoqttv5" | The name of MQTT topic |
| KAFKA_STARTING_OFFSET | "latest" | Kafka consumption starts at the latest offset |
| KAFKA_BROKER_URL_OUTPUT |    | Unused |
| KAFKA_OUTPUT_TOPIC |    | Unused |
| SPARK_MASTER | "spark://<u>localhost</u>:7077" | The connection URL of Spark master |
| SPARK_APP_NAME | "Kaspa Core System Ultimate" | The name of Spark application |
| SPARK_APP_ID | "KaspaCoreUltimate" | The ID of Spark application |
| SPARK_CASSANDRA_CONNECTION_HOST | "<u>172.16.2.70</u>" | The address of Cassandra server |
| GEOIP_PATH | "hdfs://localhost:9000/user/ubuntu/file/maxmind/GeoLite2-City.mmdb" | The connection URL of GeoIP |
| GEOIP_FILENAME | "GeoLite2-City.mmdb" | The file name of GeoIP |
| HADOOP_EVENT_FILE_PATH | "hdfs://localhost:9000/user/ubuntu/kaspa/" | The folder path of HDFS event |
| HADOOP_SCHEMA_FILE_PATH |    | Unused |
| CHECKPOINT_LOCATION | "hdfs://localhost:9000/user/ubuntu/kaspa-checkpoint/" | The folder path of Kaspa checkpoint |
| KAFKA_CHECKPOINT_LOCATION |    | Unused |
| CASSANDRA_USERNAME | "<u>user</u>" | The username of Cassandra account |
| CASSANDRA_PASSWORD | "<u>password</u>" | The password of Cassandra account |
| CASSANDRA_KEYSPACE | "kaspa" | Cassandra keyspace for Kaspa |
| MONGODB_URI | "mongodb://<u>user:password@172.16.2.80</u>:27017/stevia?replicaSet=rs0&authSource=admin" | The connection URL for MongoDB |

### KaspaCoreSystem/src/main/scala/me/mamotis/kaspacore/jobs/DataStream.scala

```
### Line 487
val writeConfig: WriteConfig = WriteConfig(Map("uri" -> "mongodb://user:password@172.16.2.80:27017/stevia.event?replicaSet=rs0&authSource=admin"))    # Connection URL for MongoDB
### Line 717
.foreach(writerMongoSig("mongodb://user:password@172.16.2.80:27017/stevia.event1s?replicaSet=rs0&authSource=admin"))    # Connection URL for MongoDB
```

### spark-submit

```
spark-submit --master spark://SPARK_MASTER_HOST:SPARK_MASTER_PORT --class me.mamotis.kaspacore.jobs.DataStream --total-executor-cores 4 --conf spark.submit.deployMode=client --conf spark.executor.cores=1 --conf spark.executor.memory=2g file:///usr/local/spark/jars/KaspaCore-assembly-0.1.jar
```

| Configuration | Value | Description | 
| :--- | :--- | :--- | 
| --master | spark://SPARK_MASTER_HOST:SPARK_MASTER_PORT | Spark master URL | 
| --class | me.mamotis.kaspacore.jobs.DataStream | The entry point for the application | 
| --total-executor-cores | 4 | Total cores for all executors | 
| --conf | \<key\>=\<value\> | Configurations | 

| Key | Value | Description | 
| :--- | :--- | :--- | 
| spark.submit.deployMode | clinet | The deploy mode, "client" means to launch the driver program locally | 
| spark.executor.cores | 1 | The number of cores to use on each executor | 

*Reference : https://spark.apache.org/docs/latest/submitting-applications.html*

*Reference : https://spark.apache.org/docs/latest/configuration.html*

## Kaspa Dashboard

### ~/dashboard/KaspaServices/kaspaservices.env
|  Configuration | Sample Value |  Description  |
| ---- | ---- | ---- |
| CASSANDRA_USERNAME=[Cassandra user]| user | Set the ID to login Cassandra |
| CASSANDRA_PASSWORD=[Cassandra password]| password | Set the password to login Cassandra | 
| CASSANDRA_CLUSTER_HOST=[Cassandra server]| 172.16.2.70 | IP address of the Cassandra server |

## Stevia

### ~/stevia/resources/values.js
|  Configuration | Sample Value |  Description  |
| ---- | ---- | ---- |
| mongoUrl: [connection URL of MongoDB] | mongodb://user:password@172.16.2.80:27017/ | The connection URL for reading to MongoDB|