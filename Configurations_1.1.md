[Back to HOME](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/0.-HOME-_1.1)

- [Time Zone and NTP](#time-zone-and-ntp)
- [Snort](#snort)
- [Mosquitto](#mosquitto)
- [Hadoop](#hadoop)
- [Kafka](#kafka)
- [Spark](#spark)
- [OpenSearch](#opensearch)
- [Zabbix](#zabbix)

---

## Time Zone and NTP

### /etc/systemd/timesyncd.conf

| Configuration | Value | Description |
| :--- | :--- | :--- | 
| NTP | 0.id.pool.ntp.org (for Internet available network) <br>or<br><u>172.20.1.188</u> (for closed network) | Specifies the NTP server. |

*Reference : http://manpages.ubuntu.com/manpages/bionic/man5/timesyncd.conf.5.html*

### /etc/ntp.conf

| Configuration | Value| Description |
| :--- | :--- | :--- | 
| restrict [network address] mask [netmask] [options]| restrict <u>172.20.1.0</u> mask <u>255.255.255.0</u> notrap nomodify | Allows the specified network to access NTP server.<br>- notrap: denies control message trap service.<br>- nomodify: responds to time queries, but ignores requests to change the time. |
| server [NTP server] prefer | server 127.127.1.0 prefer | Specifies the preferred NTP server.<br>127.127.1.0 is a pseudo IP address to refer myself used in NTP. |
| fudge [clock server] stratum 10 | fudge 127.127.1.0 stratum 10 | Reads the hardware clock of the specified host (usually itself), with stratum set to the 10th lowest priority.<br>If you want to refer to an external NTP server, you can comment it out. |

*Reference : http://manpages.ubuntu.com/manpages/bionic/man5/ntp.conf.5.html*

---

## Snort

### ~/sensor/docker-compose.yaml

| Configuration | Value | Description |
| :--- | :--- | :--- | 
| NETWORK_INTERFACE | eth1 | Specify the monitored network interface |
| MQTT_HOST | 172.16.2.30 | IP address of MQTT host |
| MQTT_USERNAME<br>MQTT_PASSWORD | mataelang<br>mataelang | The username and password for MQTT authentication |
| MAX_PCAP_FILES | 5 | The maximum retention number of PCAP files |
| SENSOR_ID | _<machine-id_> | The ID for identifying the sensor. If SENSOR_ID is not set, the text of '<machine-id>' will be automatically replaced with the contents of /etc/machine-id. |
| MQTT_TOPIC | mataelang/sensor/v3/<sensor-id> | Specify the MQTT topic. `<sensor-id>` will be replaced with content from SENSOR_ID env var |
| SNORT_ALERT_FILE_PATH | /var/log/snort/alert_json.txt | Specify the log file location |

*Reference : https://docs.confluent.io/platform/current/installation/docker/config-reference.html*

### ~/sensor/snort/snort.lua

| Configuration | Value | Description |
| :--- | :--- | :--- | 
| HOME_NET | 'any' | 'any' by default, set the network address you protect to HOME_NET if you want to suppress the alert. |
| EXTERNAL_NET | 'any' | 'any' by default, leave as 'any' in most situations |
| alert_json.limit<br>log_pcap.limit | 100 | Specify the maximum size (MB) of log files |

*Reference : https://github.com/snort3/snort3/blob/master/lua/snort.lua*

### ~/sensor/snort/pulledpork.conf

| Configuration | Value | Description |
| :--- | :--- | :--- | 
| oinkcode | _<your-oinkcode_> | Specify the oinkcode you have |

*Reference : [What is an oinkcode?](https://www.snort.org/oinkcodes)*

*Reference : [How to find your oinkcode](https://snort.org/documents/how-to-find-and-use-your-oinkcode)*

### /etc/network/interfaces

| Configuration | Value | Description |
| --- | --- | --- | 
| auto [network interface] | auto <u>eth1</u><br>auto <u>eth2</u> | Specify the network interface to be brought up at system boot. |
| iface [network interface] inet [manual/static] | iface <u>eth1</u> inet <u>manual</u><br>iface <u>eth2</u> inet <u>static</u> | logical interfaces start with a line consisting of the word "iface". The  interface name is followed by the name of the address family that the interface uses (e.g. `inet` `ipx` `inet6`). Following that is the name of the method used to configure the interface (e.g. `manual` `static`). `manual` method  may  be  used  to  define  interfaces  for which no configuration is done by default. `static` for `inet` method may be used to define Ethernet interfaces with statically allocated IPv4 addresses. |
| address [IP address] | address <u>0.0.0.0/0</u><br>address <u>172.16.2.10/24</u> | Specify an IP address in CIDR format for the interface.<br />One is for the monitoring interface and the other is for the DC side network.<br />Mata Elang normally uses IP address 0.0.0.0/0 for the monitoring interface. |
| [up/down] ip link set [network interface] promisc [on/off] | <u>up</u> ip link set <u>eth1</u> promisc <u>on</u><br><u>down</u> ip link set <u>eth1</u> promisc <u>off</u> | Enable/Disable promiscuous mode when the interface is up/down.<br />In promiscuous mode, the network interface passes all incoming traffic.<br />Promiscuous mode is set on the monitoring network interface. |

| Command | Sample | Description |
| --- | --- | --- |
| auto [network interface] | auto <u>eth1</u><br>auto <u>eth2</u> | Specify the network interface to be brought up at system boot. |
| iface [network interface] inet [manual/static] | iface <u>eth1</u> inet <u>manual</u><br>iface <u>eth2</u> inet <u>static</u> | logical interfaces start with a line consisting of the word "iface". The  interface name is followed by the name of the address family that the interface uses (e.g. `inet` `ipx` `inet6`). Following that is the name of the method used to configure the interface (e.g. `manual` `static`). `manual` method  may  be  used  to  define  interfaces  for which no configuration is done by default. `static` for `inet` method may be used to define Ethernet interfaces with statically allocated IPv4 addresses. |
| address [IP address] | address <u>0.0.0.0/0</u><br>address <u>172.16.2.10/24</u> | Specify an IP address in CIDR format for the interface.<br />One is for the monitoring interface and the other is for the DC side network.<br />Mata Elang normally uses IP address 0.0.0.0/0 for the monitoring interface. |
| [up/down] ip link set [network interface] promisc [on/off] | <u>up</u> ip link set <u>eth1</u> promisc <u>on</u><br><u>down</u> ip link set <u>eth1</u> promisc <u>off</u> | `up` and `down` for the manual method for inet can configure interfaces. `promisc` enable/disable promiscous mode. |

*Reference : http://manpages.ubuntu.com/manpages/trusty/man5/interfaces.5.html*

```
source-directory /etc/network/interfaces.d

auto eth1
iface eth1 inet manual
  address 0.0.0.0/0
  up ip link set eth1 promisc on
  down ip link set eth1 promisc off

auto eth2
iface eth2 inet static
  address <YOUR_CIDR_IP_ADDRESS (e.g. 172.16.2.10/24)>
```

---

## Mosquitto

### ~/mosquitto/docker-compose.yaml

You don't need to configure or change by yourself, you can use the provided file as it is.

### ~/mosquitto/mosquitto.conf

<details><summary>Configuration</summary>

```
listener 1883
allow_anonymous false
persistence true
persistence_location /mosquitto/data/
autosave_interval 60
queue_qos0_messages true
store_clean_interval 20
max_queued_messages 100000
max_inflight_messages 10000

connection_messages true
log_dest stdout

persistent_client_expiration 1h

password_file /mosquitto/config/password_file
```

</details>

---

## Hadoop

### Setup

| Item| Value |
| --- | :---: |
| Hadoop IP address (network interface) | 172.16.2.50 |
| Hadoop IP address (docker0 interface) | 172.17.0.1  |
| User who runs Hadoop service          | ubuntu      |

### ~/.bashrc

<details><summary>Configuration</summary>

```
### Append to the end of the file.
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export HADOOP_HOME=/usr/local/hadoop
export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin
```

</details>

### /usr/local/hadoop/etc/hadoop/hadoop-env.sh

<details><summary>Configuration</summary>

```
### Line 55: Change JAVA_HOME.
# export JAVA_HOME=
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
```

</details>

### /usr/local/hadoop/etc/hadoop/core-site.xml

<details><summary>Configuration</summary>

```
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
  <property>
    <name>fs.defaultFS</name>
    <value>hdfs://172.17.0.1:9000</value>
  </property>
</configuration>
```

*Reference: https://hadoop.apache.org/docs/r3.1.4/hadoop-project-dist/hadoop-common/ClusterSetup.html*

*Reference: https://hadoop.apache.org/docs/r3.1.4/hadoop-project-dist/hadoop-common/core-default.xml*

</details>

### /usr/local/hadoop/etc/hadoop/hdfs-site.xml

<details><summary>Configuration</summary>

```
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
  <property>
    <name>dfs.namenode.name.dir</name>
    <value>/home/ubuntu/hadoop/dfs/name</value>
  </property>
  <property>
    <name>dfs.datanode.data.dir</name>
    <value>/home/ubuntu/hadoop/dfs/data</value>
  </property>
  <property>
    <name>dfs.replication</name>
    <value>1</value>
  </property>
  <property>
    <name>dfs.namenode.rpc-bind-host</name>
    <value>0.0.0.0</value>
  </property>
</configuration>
```

*Reference: https://hadoop.apache.org/docs/r3.1.4/hadoop-project-dist/hadoop-common/ClusterSetup.html*

*Reference: https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/hdfs-default.xml*

</details>

---

## Kafka

### Setup

| Item| Value |
| --- | :---: |
| Mosquitto IP address                     | 172.16.2.30   |
| Kafka IP address                         | 172.16.2.40   |
| MQTT_USERNAME                            | (Username defined on Mosquitto) |
| MQTT_PASSWORD                            | (Password defined on Mosquitto) |

### ~/kafka/docker-compose.yaml

<details><summary>Configuration</summary>

```
  mqtt-source:
    image: mataelang/kafka-mqtt-source:1.1
    container_name: mqtt-source
    environment:
      MQTT_HOST: <MQTT_HOST_IP_OR_NAME (e.g. 172.16.2.30)>
      MQTT_PORT: 1883
      MQTT_USERNAME: <MQTT_USERNAME>
      MQTT_PASSWORD: <MQTT_PASSWORD>
      MQTT_TOPIC: mataelang/sensor/v3/+
      KAFKA_BOOSTRAP_SERVERS: kafka:9092
      KAFKA_PRODUCE_TOPIC: sensor_events

  kafka:
    image: confluentinc/cp-kafka:7.3.0
    depends_on:
      - zookeeper
    ports:
      - target: 9093
        published: 9093
        protocol: tcp
        mode: host
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,EXTERNAL:PLAINTEXT
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092,EXTERNAL://<Kafka IP address (e.g. 172.16.2.40)>:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
```

*Reference : https://docs.confluent.io/platform/current/installation/docker/config-reference.html*

</details>

---

## Spark

### Setup

| Item| Value |
| --- | :---: |
| Spark IP address                      | 172.16.2.50  |
| Hadoop IP address (docker0 interface) | 172.17.0.1 |
| Kafka IP address                      | 172.16.2.40  |
| Hadoop user                           | ubuntu       |

### ~/spark/.env

<details><summary>Configuration</summary>

```
HADOOP_USER_NAME=ubuntu
SPARK_EVENTLOG_DIR=hdfs://172.17.0.1:9000/user/ubuntu/spark/spark-events
SPARK_APP_JAR_PATH=hdfs://172.17.0.1:9000/user/ubuntu/kaspacore/files/kaspacore.jar
SPARK_HISTORY_OPTS="-Dspark.history.fs.logDirectory=hdfs://172.17.0.1:9000/user/ubuntu/spark/spark-events"
```

*Reference : https://spark.apache.org/docs/latest/spark-standalone.html*

</details>

### ~/spark/conf/app.properties

<details><summary>Configuration</summary>

```
SPARK_MASTER=spark://spark-master:7077
SPARK_CHECKPOINT_PATH=hdfs://172.17.0.1:9000/user/ubuntu/kafka-checkpoint
TIMEZONE=UTC

KAFKA_BOOTSTRAP_SERVERS=172.17.0.1:9093
KAFKA_INPUT_STARTING_OFFSETS=latest

SENSOR_STREAM_INPUT_TOPIC=sensor_events
SENSOR_STREAM_OUTPUT_TOPIC=sensor_events_with_geoip

MAXMIND_DB_PATH=hdfs://172.17.0.1:9000/user/ubuntu/kaspacore/files/GeoLite2-City.mmdb
MAXMIND_DB_FILENAME=GeoLite2-City.mmdb
```

</details>

### ~/spark/conf/spark-defaults.conf

<details><summary>Configuration</summary>

```
# Worker
spark.worker.cleanup.enabled=true
spark.worker.cleanup.interval=1800
spark.worker.cleanup.appDataTtl=14400

# History Server
spark.history.ui.port=18080
spark.history.retainedApplications=10
spark.history.fs.update.interval=10s
spark.history.fs.cleaner.enabled=true
spark.history.fs.cleaner.interval=1d
spark.history.fs.cleaner.maxAge=7d

# App Configuration
spark.master=spark://spark-master:7077
spark.eventLog.enabled=true
```

</details>

### ~/spark/conf/log4j.properties

<details><summary>Configuration</summary>

```
log4j.rootLogger=ERROR, console

# set the log level for these components
log4j.logger.com.test=DEBUG
log4j.logger.org=ERROR
log4j.logger.org.apache.spark=ERROR
log4j.logger.org.spark-project=ERROR
log4j.logger.org.apache.hadoop=ERROR
log4j.logger.io.netty=ERROR
log4j.logger.org.apache.zookeeper=ERROR

# add a ConsoleAppender to the logger stdout to write to the console
log4j.appender.console=org.apache.log4j.ConsoleAppender
log4j.appender.console.layout=org.apache.log4j.PatternLayout
# use a simple message format
log4j.appender.console.layout.ConversionPattern=%d{yyyy-MM-dd HH:mm:ss} %-5p %c{1}:%L - %m%n
```

</details>

---

## OpenSearch

### Setup

| Item | Value |
| --- | :---: |
| Kafka IP address      | 172.16.2.40 |
| OpenSearch IP address | 172.16.2.60 |
| OpenSearch user       | (user and password will be set below) |

### /etc/sysctl.conf

<details><summary>Configuration</summary>

```
### Append to the end of the file.
vm.max_map_count=262144
```

</details>

### ~/opensearch/pipeline.conf

<details><summary>Configuration</summary>

```
input {
  kafka {
    bootstrap_servers => "172.17.0.1:9093"
  }
}

output {
  opensearch {
    user => "admin"
    password => "admin"
  }
}
```

</details>

### ~/opensearch/docker-compose.yaml

You don't need to configure or change by yourself, you can use the provided file as it is.

---

## Zabbix

### Setup

| Item | Value |
| --- | :---: |
| Zabbix server     | 172.16.2.110 |
| Zabbix agent      | (Installed on all sensors and servers) |
| Zabbix user       | Admin (default password is zabbix) |
| MySQL root user   | root (password will be set below) |
| MySQL zabbix user | zabbix (password will be set below) |

### ~/zabbix/docker-compose.yaml

You don't need to configure or change by yourself, you can use the provided file as it is.

### /etc/zabbix/zabbix_agentd.conf

<details><summary>Configuration</summary>

```
### Line 117: Set the IP or DNS names of the Zabbix server
#Server=127.0.0.1
Server=<ZABBIX_SERVER_IP_OR_NAME (e.g. 172.16.2.110)>,172.16.238.0/24

### Line 182: Set the hostname of the Zabbix agent.
#Hostname=Zabbix server
Hostname=<HOSTNAME_OF_AGENT (e.g. zabbix)>
```

</details>