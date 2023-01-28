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

```
services:
  snort:
    environment:
      - NETWORK_INTERFACE=eth1

  snort-parser:
    image: mataelang/snort3-parser:1.1
    environment:
      - MQTT_HOST=172.16.2.30
      - MQTT_PORT=1883
      - MQTT_USERNAME=mataelang
      - MQTT_PASSWORD=mataelang
      - MAX_PCAP_FILES=5
      - SENSOR_ID=<machine-id>
      - MQTT_TOPIC=mataelang/sensor/v3/<sensor-id>
      - SNORT_ALERT_FILE_PATH=/var/log/snort/alert_json.txt
```

| Configuration | Description |
| --- | --- |
| NETWORK_INTERFACE     | Network interface to be monitored by Snort. |
| snort-parser.image    | Image name of snort-parser. |
| MQTT_HOST             | IP address of MQTT server. |
| MQTT_PORT             | Port number of MQTT server. |
| MQTT_USERNAME         | Username for MQTT authentication. |
| MQTT_PASSWORD         | Password for MQTT authentication. |
| MAX_PCAP_FILES        | Maximum retention number of PCAP files. |
| SENSOR_ID             | ID for identifying the sensor.<br />If no ID is specified, `<machine-id>` is automatically replaced by the contents of `/etc/machine-id`. |
| MQTT_TOPIC            | MQTT topic.<br />`<sensor-id>` is replaced with content of environment variable `SENSOR_ID`. |
| SNORT_ALERT_FILE_PATH | The path of the snort alert file. |

### ~/sensor/snort/snort.lua

```
---------------------------------------------------------------------------
-- 1. configure defaults
---------------------------------------------------------------------------

-- HOME_NET and EXTERNAL_NET must be set now
-- setup the network addresses you are protecting
HOME_NET = 'any'

-- set up the external network addresses.
-- (leave as "any" in most situations)
EXTERNAL_NET = 'any'

---------------------------------------------------------------------------
-- 7. configure outputs
---------------------------------------------------------------------------

alert_json = {
    file = true,
    limit = 100,
}

log_pcap = {
    limit = 100, -- in MBytes
}
```

| Configuration | Description |
| --- | --- |
| HOME_NET         | `any` by default. Set the network address you are protecting. |
| EXTERNAL_NET     | `any` by default. Leave as `any` in most situations. |
| alert_json.file  | If `true`, output to file instead of stdout. |
| alert_json.limit | Maximum size (MB) of the log file. `0` is unlimited. |
| log_pcap.limit   | Maximum size (MB) of PCAP file. `0` is unlimited. |

*Reference : https://github.com/snort3/snort3/blob/master/lua/snort.lua*

### ~/sensor/snort/pulledpork.conf

```
# Your Snort oinkcode is required for snort/talos Subscription, Light_SPD, and Registered rulesets
oinkcode = <your-oinkcode>
```

| Configuration | Description |
| --- | --- |
| oinkcode | Specify the oinkcode you have.<br />The oinkcode acts as an API key for downloading rule packages. |

*Reference : [What is an oinkcode?](https://www.snort.org/oinkcodes); [How to find your oinkcode.](https://snort.org/documents/how-to-find-and-use-your-oinkcode)*

### /etc/network/interfaces

```
source-directory /etc/network/interfaces.d

auto eth1
iface eth1 inet manual
  address 0.0.0.0/0
  up ip link set eth1 promisc on
  down ip link set eth1 promisc off

auto eth2
iface eth2 inet static
  address 172.16.2.10/24
```

| Configuration | Description |
| --- | --- | 
| auto [network interface]                                   | Specify the network interface to be brought up at system boot.<br />The network interface can be found with `ip a` command. |
| iface [network interface] inet [static/manual]             | Define the configuration method of the network interface.<br />`static` is used to allocate a static IP address.<br />`manual` is used to configure with `up/down` commands as shown below. |
| address [IP address]                                       | Specify the IP address in CIDR format for the interface.<br />One is for the monitoring interface and the other is for the DC side interface.<br />Mata Elang normally uses IP address `0.0.0.0/0` for the monitoring interface. |
| [up/down] ip link set [network interface] promisc [on/off] | Enable/Disable promiscuous mode when the interface is up/down.<br />A promiscuous mode makes a network interface pass all incoming traffic and is set on the monitoring interface. |

*Reference : http://manpages.ubuntu.com/manpages/trusty/man5/interfaces.5.html*

[\[TOP\]](#)

---

## Mosquitto

### ~/mosquitto/docker-compose.yaml

```
services:
  mosquitto:
    image: eclipse-mosquitto:2.0.15
    ports:
      - 1883:1883
```

| Configuration | Description |
| --- | --- |
| mosquitto.image | Image name of mosquitto. |
| mosquitto.ports | Exposed ports of host and container for mosquitto. |

### ~/mosquitto/mosquitto.conf

```
listener 1883
allow_anonymous false
persistence true
persistence_location /mosquitto/data/
autosave_interval 60
queue_qos0_messages true
max_queued_messages 100000
max_inflight_messages 10000

connection_messages true
log_dest stdout

persistent_client_expiration 1h

password_file /mosquitto/config/password_file
```

| Configuration | Description |
| --- | --- |
| listener                     | Listen for incoming network connection on the specified port. A second optional argument allows the listener to be bound to a specific ip address/hostname. If this variable is used and neither the global bind_address nor port options are used then the default listener will not be started. |
| allow_anonymous              | Boolean value that determines whether clients that connect without providing a username are allowed to connect. If set to false then another means of connection should be created to control authenticated client access. |
| persistence                  | If true, connection, subscription and message data will be written to the disk in mosquitto.db at the location dictated by persistence_location. When mosquitto is restarted, it will reload the information stored in mosquitto.db. The data will be written to disk when mosquitto closes and also at periodic intervals as defined by autosave_interval. Writing of the persistence database may also be forced by sending mosquitto the SIGUSR1 signal. If false, the data will be stored in memory only. Defaults to false. |
| persistence_location         | The path where the persistence database should be stored. If not given, then the current directory is used. |
| autosave_interval            | The number of seconds that mosquitto will wait between each time it saves the in-memory database to disk. If set to 0, the in-memory database will only be saved when mosquitto exits or when receiving the SIGUSR1 signal. Note that this setting only has an effect if persistence is enabled. Defaults to 1800 seconds (30 minutes). |
| queue_qos0_messages          | Set to true to queue messages with QoS 0 when a persistent client is disconnected. When bridges topics are configured with QoS level 1 or 2 incoming QoS 0 messages for these topics are also queued. These messages are included in the limit imposed by max_queued_messages. Defaults to false. |
| max_queued_messages          | The maximum number of QoS 1 or 2 messages to hold in the queue (per client) above those messages that are currently in flight. Defaults to 1000. Set to 0 for no maximum (not recommended). See also the queue_qos0_messages and max_queued_bytes options. |
| max_inflight_messages        | The maximum number of outgoing QoS 1 or 2 messages that can be in the process of being transmitted simultaneously. This includes messages currently going through handshakes and messages that are being retried. Defaults to 20. Set to 0 for no maximum. If set to 1, this will guarantee in-order delivery of messages. |
| connection_messages          | If set to true, the log will include entries when clients connect and disconnect. If set to false, these entries will not appear. |
| log_dest                     | Send log messages to a particular destination. Possible destinations are: stdout stderr syslog topic file dlt. |
| persistent_client_expiration | This option allows the session of persistent clients (those with clean session set to false) that are not currently connected to be removed if they do not reconnect within a certain time frame. This is a non-standard option in MQTT v3.1. MQTT v3.1.1 and v5.0 allow brokers to remove client sessions. |
| password_file                | Set the path to a password file. If defined, the contents of the file are used to control client access to the broker. The file can be created using the [mosquitto_passwd](https://mosquitto.org/man/mosquitto_passwd-1.html)(1) utility. If mosquitto is compiled without TLS support (it is recommended that TLS support is included), then the password file should be a text file with each line in the format "username:password", where the colon and password are optional but recommended. If allow_anonymous is set to false, only users defined in this file will be able to connect. Setting allow_anonymous to true when password_fileis defined is valid and could be used with acl_file to have e.g. read only guest/anonymous accounts and defined users that can publish. |

*Reference : https://mosquitto.org/man/mosquitto-conf-5.html*


[\[TOP\]](#)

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