[Back to HOME](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/0.-HOME-_1.1)

- [Prerequisite](#prerequisite)
- [Setup Spark](#setup-spark)
- [Admin Web UI](#admin-web-ui)
- [Useful Commands](#useful-commands)

![spark](https://user-images.githubusercontent.com/11935643/213183428-97a8b489-0756-4c27-8cfe-fd42fd63c824.png)

### Example Environment

| Item| Value |
| --- | :---: |
| Spark IP address                      | 172.16.2.50 |
| Hadoop IP address (network interface) | 172.16.2.50<br />(*Must be the same host as Spark) |
| Hadoop IP address (docker0 interface) | 172.17.0.1  |
| Kafka IP address                      | 172.16.2.40 |
| Hadoop user                           | ubuntu      |


## Prerequisite

✅ Ubuntu 20.04 LTS installed and updated with the following command.

```
sudo apt update && sudo apt -y upgrade
```

✅ [Time Zone and NTP](/mata-elang-stable/mataelang-platform/wiki/1.-time-zone-and-ntp-_1.1) already set.

✅ Docker 20.10 or later installed with the following command.

```
sudo apt -y install docker.io
```

✅ Docker Compose 2.13 or later installed with the following command.

```
sudo curl -L "https://github.com/docker/compose/releases/download/v2.13.0/docker-compose-$(uname -s)-$(uname -m)"\
 -o /usr/bin/docker-compose && sudo chmod +x /usr/bin/docker-compose
```


## Setup Spark

### 1. Configure Spark

▶️ Clone [Mata-Elang-Stable/spark-asset](https://github.com/mata-elang-stable/spark-asset.git) from GitHub to your server.

```
git clone https://github.com/mata-elang-stable/spark-asset.git ~/spark
```

▶️ Configure `.env` to set the environment variables.

```
mv ~/spark/.env.example ~/spark/.env
```

```
nano ~/spark/.env
```

<details open><summary>Configuration</summary>
<p>

🔑 Change `ubuntu` of `HADOOP_USER_NAME` to your user account if necessary. (e.g. `hadoop`)

🔑 Change `ubuntu` of "/user/ubuntu" to your user account if necessary. (e.g. `/user/hadoop`)

```
HADOOP_USER_NAME=ubuntu
SPARK_EVENTLOG_DIR=hdfs://172.17.0.1:9000/user/ubuntu/spark/spark-events
SPARK_APP_JAR_PATH=hdfs://172.17.0.1:9000/user/ubuntu/kaspacore/files/kaspacore.jar
SPARK_HISTORY_OPTS="-Dspark.history.fs.logDirectory=hdfs://172.17.0.1:9000/user/ubuntu/spark/spark-events"
```

</p>
</details>

▶️ Create a Hadoop-HDFS directory.

🔑 Change `ubuntu` of "/user/ubuntu" to your user account if necessary. (e.g. `/user/hadoop`)

```
hdfs dfs -mkdir -p hdfs://localhost:9000/user/ubuntu/spark/spark-events
```

▶️ Configure `app.properties`.

```
mv ~/spark/conf/app.properties.example ~/spark/conf/app.properties
```

```
nano ~/spark/conf/app.properties
```

<details open><summary>Configuration</summary>
<p>

🔑 Change `ubuntu` of "/user/ubuntu" to your user account if necessary. (e.g. `/user/hadoop`)

🔑 Change `TIMEZONE` to match your time zone if necessary. (e.g. `Asia/Jakarta`)

🔑 Change `KAFKA_BOOTSTRAP_SERVERS` to the Kafka server IP address and port number. (e.g. `172.16.2.40:9093`)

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

</p>
</details>

▶️ Prepare `spark-defaults.conf`.

```
mv ~/spark/conf/spark-defaults.conf.example ~/spark/conf/spark-defaults.conf
```

<details close><summary>Click here if you want to edit the configuration.</summary>
<p>

▶️ Configure `spark-defaults.conf`.

```
nano ~/spark/conf/spark-defaults.conf
```

The contents of the configuration file are as follows:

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

</p>
</details>

▶️ Prepare `log4j2.properties`.

```
mv ~/spark/conf/log4j2.properties.example ~/spark/conf/log4j2.properties
```

<details close><summary>Click here if you want to edit the configuration.</summary>
<p>

```
nano ~/spark/conf/log4j2.properties
```

The contents of the configuration file are as follows:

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

</p>
</details>

▶️ Configure `docker-compose.yaml`.

```
nano ~/spark/docker-compose.yaml
```

<details open><summary>Configuration</summary>
<p>

🔑 Change `services.spark-worker.deploy.replicas` to increase the number of workers as needed.

```
services:
  spark-worker:
    environment:
      <<: *spark-worker-default-env
      SPARK_WORKER_CORES: 2
      SPARK_WORKER_MEMORY: 4G
    deploy:
      mode: replicated
      replicas: 2
```

</p>
</details>

### 2. Start Spark

▶️ Start Spark service.

```
sudo docker-compose -f ~/spark/docker-compose.yaml up -d
```

▶️ Confirm the containers are running.

```
sudo docker-compose -f ~/spark/docker-compose.yaml ps -a
```

<details open><summary>Result: It takes about 30 seconds for the spark-submit-* services to successfully complete the registration process.</summary>
<p>

```
spark-spark-historyserver-1   "/opt/entrypoint.sh …"   spark-historyserver   running             0.0.0.0:18080->18080/tcp, :::18080->18080/tcp
spark-spark-master-1          "/opt/entrypoint.sh …"   spark-master          running             0.0.0.0:8080->8080/tcp, :::8080->8080/tcp
spark-spark-submit-aggr-1     "/opt/entrypoint.sh …"   spark-submit-aggr     exited (0)
spark-spark-submit-enrich-1   "/opt/entrypoint.sh …"   spark-submit-enrich   exited (0)
spark-spark-worker-1          "/opt/entrypoint.sh …"   spark-worker          running
spark-spark-worker-2          "/opt/entrypoint.sh …"   spark-worker          running
```

</p>
</details>


## Admin Web UI

▶️ Open the following URL to see the Spark Master.

- URL: `http://<SPARK_SERVER_IP_OR_NAME (e.g. 172.16.2.50)>:8080/`

<details><summary>Click to view screen image</summary>
<p>

![spark](https://user-images.githubusercontent.com/11935643/211025520-a3ac3f86-4e69-4288-9280-b9d263ff6618.png)

</p>
</details>

▶️ Open the following URL to see the Spark History Server.

- URL: `http://<SPARK_SERVER_IP_OR_NAME (e.g. 172.16.2.50)>:18080/`

<details><summary>Click to view screen image</summary>
<p>

![history](https://user-images.githubusercontent.com/11935643/211024976-b02132d5-8f2c-4979-a2a1-0ade498f8ca7.png)

</p>
</details>


## Useful Commands

<details><summary>Click to show commands</summary>
<p>

### Service Commands

✅ Show service status

```
sudo docker-compose -f ~/spark/docker-compose.yaml ps -a
```

<details open><summary>Result</summary>
<p>

```
spark-spark-historyserver-1   "/opt/entrypoint.sh …"   spark-historyserver   running             0.0.0.0:18080->18080/tcp, :::18080->18080/tcp
spark-spark-master-1          "/opt/entrypoint.sh …"   spark-master          running             0.0.0.0:8080->8080/tcp, :::8080->8080/tcp
spark-spark-submit-aggr-1     "/opt/entrypoint.sh …"   spark-submit-aggr     exited (0)
spark-spark-submit-enrich-1   "/opt/entrypoint.sh …"   spark-submit-enrich   exited (0)
spark-spark-worker-1          "/opt/entrypoint.sh …"   spark-worker          running
spark-spark-worker-2          "/opt/entrypoint.sh …"   spark-worker          running
```

</p>
</details>

✅ Start services

```
sudo docker-compose -f ~/spark/docker-compose.yaml up -d
```

✅ Stop services (and remove containers)

```
sudo docker-compose -f ~/spark/docker-compose.yaml down
```

✅ Stop services (and keep containers)

```
sudo docker-compose -f ~/spark/docker-compose.yaml stop
```

✅ Restart services

```
sudo docker-compose -f ~/spark/docker-compose.yaml restart
```

### Maintenance Commands

✅ Build Mata Elang Spark image.

- Please prepare another host to build the image.

```
# update packages and install docker
sudo apt update && sudo apt -y upgrade
sudo apt -y install docker.io

# download Spark
wget -P ~/ https://dlcdn.apache.org/spark/spark-3.3.1/spark-3.3.1-bin-hadoop3-scala2.13.tgz
tar -xzf ~/spark-3.3.1-bin-hadoop3-scala2.13.tgz -C ~/

# build docker image
cd ~/spark-3.3.1-bin-hadoop3-scala2.13
sudo docker build -t <REPOSITORY>/<IMAGE>[:TAG] -f kubernetes/dockerfiles/spark/Dockerfile .

# push image to your Docker Hub
sudo docker login -u <USERNAME>
Password:
sudo docker push <REPOSITORY>/<IMAGE>[:TAG]
```

### Configuration Commands

✅ Show environment variables

```
sudo docker inspect --format='{{range .Config.Env}}{{println .}}{{end}}' spark-spark-master-1
```
```
sudo docker inspect --format='{{range .Config.Env}}{{println .}}{{end}}' spark-spark-worker-1
```
```
sudo docker inspect --format='{{range .Config.Env}}{{println .}}{{end}}' spark-spark-submit-enrich-1
```
```
sudo docker inspect --format='{{range .Config.Env}}{{println .}}{{end}}' spark-spark-submit-aggr-1
```
```
sudo docker inspect --format='{{range .Config.Env}}{{println .}}{{end}}' spark-spark-historyserver-1
```

✅ Show the loaded configurations

```
sudo docker-compose -f ~/spark/docker-compose.yaml exec spark-master cat /opt/spark/conf/app.properties
```
```
sudo docker-compose -f ~/spark/docker-compose.yaml exec spark-master cat /opt/spark/conf/spark-defaults.conf
```
```
sudo docker-compose -f ~/spark/docker-compose.yaml exec spark-master cat /opt/spark/conf/log4j2.properties
```

### Log Commands

✅ Show Spark log

```
sudo docker-compose -f ~/spark/docker-compose.yaml logs spark-master
```
```
sudo docker-compose -f ~/spark/docker-compose.yaml logs spark-worker
```
```
sudo docker-compose -f ~/spark/docker-compose.yaml logs spark-submit-aggr
```
```
sudo docker-compose -f ~/spark/docker-compose.yaml logs spark-submit-enrich
```
```
sudo docker-compose -f ~/spark/docker-compose.yaml logs spark-historyserver
```

### Version Commands

✅ Show Spark version

```
sudo docker-compose -f ~/spark/docker-compose.yaml exec spark-master /opt/spark/bin/spark-shell --version
```

✅ Show Docker version

```
sudo docker version
```

✅ Show Docker Compose version

```
docker-compose version
```

✅ Show OS version

```
cat /etc/os-release
```

</p>
</details>


##
  
[Next Step >>](https://github.com/mata-elang-stable/mataElang-platform/wiki/7.-OpenSearch-_1.1)
