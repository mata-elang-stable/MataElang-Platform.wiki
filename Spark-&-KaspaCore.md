[Back to HOME](https://github.com/mata-elang-stable/mataelang-platform/wiki)

- [Prerequisite](#prerequisite)
- [Install Java](#install-java)
- [Install sbt and Scala](#install-sbt-and-scala)
- [Install Spark](#install-spark)
- [Configure Spark](#configure-spark)
- [Start Spark](#start-spark)
- [Install KaspaCore](#install-kaspacore)
- [Configure KaspaCore](#configure-kaspacore)
- [Start KaspaCore](#start-kaspacore)
- [Useful Commands](#useful-commands)

![Spark](https://user-images.githubusercontent.com/11935643/156883066-236d9811-ba5e-4862-a8c8-3d8b480767a1.png)


- [x] Ubuntu 20.04 LTS installed and updated with `sudo apt update && sudo apt -y upgrade` command.
- [x] [Time Zone and NTP](/mata-elang-stable/mataelang-platform/wiki/1.-time-zone-and-ntp-_1.1) already set.
- [x] Docker 20.10 or later installed with `sudo apt -y install docker.io` command.
- [x] Docker Compose 2.13 or later installed with `sudo curl -L "https://github.com/docker/compose/releases/download/v2.13.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/bin/docker-compose && sudo chmod +x /usr/bin/docker-compose` command.


## Setup Spark

### 1. Download spark-asset.

Clone [Mata-Elang-Stable/spark-asset](https://github.com/mata-elang-stable/spark-asset.git) from GitHub to your server.

```
git clone https://github.com/mata-elang-stable/spark-asset.git ~/spark
```

## Start Mosquitto

```
sudo docker-compose -f ~/spark/docker-compose.yml up -d
```

Confirm the container is running.

```
sudo docker-compose -f ~/spark/docker-compose.yml ps -a
```

<details open><summary>Result</summary>

```
NAME                   COMMAND                  SERVICE             STATUS              PORTS
spark-spark-master-1   "/opt/entrypoint.sh …"   spark-master        running             0.0.0.0:7077->7077/tcp, :::7077->7077/tcp, 0.0.0.0:8180->8080/tcp, :::8180->8080/tcp
spark-spark-worker-1   "/opt/entrypoint.sh …"   spark-worker        running
spark-spark-worker-2   "/opt/entrypoint.sh …"   spark-worker        running
spark-spark-worker-3   "/opt/entrypoint.sh …"   spark-worker        running
```
</details>


## Useful Commands




## Install Java

**1. Install Java JDK 8 and check its version.**

```
sudo apt -y install openjdk-8-jdk
```
```
java -version
```
- Result
```
openjdk version "1.8.0_312"
```

## Install sbt and Scala

**2. Prepare the package database for installation.**

```
echo "deb https://repo.scala-sbt.org/scalasbt/debian all main" | sudo tee /etc/apt/sources.list.d/sbt.list
```
```
curl -sL "https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x2EE0EA64E40A89B84B2DF73499E82A75642AC823" | sudo apt-key add
```
```
sudo apt update
```

**3. Install sbt and check version.**

```
sudo apt -y install sbt
```
```
cd ~
```
```
sbt -V
```
- Result
```
sbt version in this project: 1.6.2
sbt script version: 1.6.2
```

**4. Install Scala and check the version.**

```
sudo apt -y install scala
```
```
scala -version
```
- Result
```
Scala code runner version 2.11.12 -- Copyright 2002-2017, LAMP/EPFL
```

## Install Spark

**5. Download Spark and extract it to the specified directory.**

```
cd ~
```
```
wget https://archive.apache.org/dist/spark/spark-2.4.8/spark-2.4.8-bin-hadoop2.7.tgz
```
```
tar -xvf spark-2.4.8-bin-hadoop2.7.tgz
```
```
sudo mv spark-2.4.8-bin-hadoop2.7 /usr/local/spark
```

## Configure Spark

**6. Add the following statements at the end of ".bashrc".**

```
nano ~/.bashrc
```
- Configuration
```
export SPARK_HOME=/usr/local/spark
export PATH=$PATH:$SPARK_HOME/sbin:$SPARK_HOME/bin
```

**7. Load the new environment.**

```
source ~/.bashrc
```

**8. Configure environment variables of Spark.**

```
cp -p /usr/local/spark/conf/spark-env.sh.template /usr/local/spark/conf/spark-env.sh
``` 

```
nano /usr/local/spark/conf/spark-env.sh
```
- Configuration
```
SPARK_MASTER_HOST=localhost
SPARK_MASTER_PORT=7077
SPARK_PUBLIC_DNS=<Public Address of Spark Server (e.g. 172.16.2.50)>
SPARK_WORKER_OPTS="-Dspark.worker.cleanup.enabled=true -Dspark.worker.cleanup.appDataTtl=604800"
```

**9. Configure log settings.**

```
cp -p /usr/local/spark/conf/log4j.properties.template /usr/local/spark/conf/log4j.properties
```

```
nano /usr/local/spark/conf/log4j.properties    
```
- Configuration
```
#log4j.rootCategory=INFO, console
log4j.rootCategory=ERROR, console
```

**10. Test Spark and check version.**

```
cd ~
```
```
spark-shell
```
- Result
```
Using Spark's default log4j profile: org/apache/spark/log4j-defaults.properties
Setting default log level to "WARN".
To adjust logging level use sc.setLogLevel(newLevel). For SparkR, use setLogLevel(newLevel).
Spark context Web UI available at http://172.16.2.50:4040
Spark context available as 'sc' (master = local[*], app id = local-1640801792681).
Spark session available as 'spark'.
Welcome to
      ____              __
     / __/__  ___ _____/ /__
    _\ \/ _ \/ _ `/ __/  '_/
   /___/ .__/\_,_/_/ /_/\_\   version 2.4.8
      /_/

Using Scala version 2.11.12 (OpenJDK 64-Bit Server VM, Java 1.8.0_312)
```
Exit from Spark shell.
```
scala> :quit
```

## Start Spark

**11. Start Spark service.**

```
start-master.sh
```
```
start-slave.sh spark://localhost:7077
```

**12. Check running processes.**

```
jps
```
- Result
```
14692 Worker
14743 Jps
14639 Master
```

**13. Check out the Spark UI from the following URL on your PC's browser**

- URL: `http://<Spark Server (e.g. 172.16.2.50)>:8080/`

![Spark Master](https://user-images.githubusercontent.com/11935643/153784051-7b9b8b31-58b2-4b40-863b-abe0f4d467b4.png)

## Install KaspaCore

**14. Make clone of [Mata-Elang-Stable/KaspaCoreSystem](https://github.com/Mata-Elang-Stable/KaspaCoreSystem) from GitHub.**

```
cd ~
```
```
git clone https://github.com/Mata-Elang-Stable/KaspaCoreSystem.git
```

## Configure KaspaCore

**15. Edit "application.conf".**

```
cp -p ~/KaspaCoreSystem/src/main/resources/application.conf.example ~/KaspaCoreSystem/src/main/resources/application.conf
``` 

```
nano ~/KaspaCoreSystem/src/main/resources/application.conf
```
- Configuration
```
//CONFIGURATION FILE FOR JOBS

//KAFKA CONFIGURATION
KAFKA_BROKER_URL = "<Kafka Server (e.g. 172.16.2.40)>:9092"
SCHEMA_REGISTRY_URL = "http://<Kafka Server (e.g. 172.16.2.40)>:8081"
KAFKA_INPUT_TOPIC = "snoqttv5"
KAFKA_STARTING_OFFSET = "latest"
KAFKA_BROKER_URL_OUTPUT = "<Kafka Server (e.g. 172.16.2.40)>:9092"
KAFKA_EVENT1S_OUTPUT_TOPIC = "event_1s"

//SPARK SESSION & CONTEXT CONFIGURATION
SPARK_MASTER = "spark://localhost:7077"
SPARK_APP_NAME = "Kaspa Core System Ultimate"
SPARK_APP_ID = "KaspaCoreUltimate"
SPARK_CASSANDRA_CONNECTION_HOST = "<Cassandra Server (e.g. 172.16.2.70)>"

//MAXMIND CONFIGURATION
GEOIP_PATH = "hdfs://localhost:9000/user/<username>/file/maxmind/GeoLite2-City.mmdb"  
GEOIP_FILENAME = "GeoLite2-City.mmdb"

//HADOOP SAVE PATH
HADOOP_EVENT_FILE_PATH = "hdfs://localhost:9000/user/<username>/kaspa/"
HADOOP_SCHEMA_FILE_PATH = "hdfs://localhost:9000/user/<username>/schema/raw_kaspa/schema.json"
CHECKPOINT_LOCATION = "hdfs://localhost:9000/user/<username>/kaspa-checkpoint/"
KAFKA_CHECKPOINT_LOCATION = "hdfs://localhost:9000/user/<username>/kafka-checkpoint/"

//CASSANDRA CONFIGURATION
CASSANDRA_USERNAME = "<Cassandra User>"
CASSANDRA_PASSWORD = "<Cassandra Password>"
CASSANDRA_KEYSPACE = "kaspa"
```

**16. Build jar file.**

- It may take 5 - 10 minutes.

```
cd ~/KaspaCoreSystem
```
```
sbt assembly
```
```
cp -p ./target/scala-2.11/KaspaCore-assembly-0.1.jar /usr/local/spark/jars
```

## Start KaspaCore

**17. Submit Spark application to Spark.**

```
cd ~/KaspaCoreSystem
```
```
spark-submit --master spark://localhost:7077 --class me.mamotis.kaspacore.jobs.DataStream --total-executor-cores 4 --conf spark.submit.deployMode=cluster --conf spark.executor.cores=1 --conf spark.executor.memory=2g file:///usr/local/spark/jars/KaspaCore-assembly-0.1.jar
```

**18. Check Spark application from the following URL on your PC's browser.**

- URL: `http://<Spark Server (e.g. 172.16.2.50)>:4040/`

![Kaspa Core](https://user-images.githubusercontent.com/11935643/153783246-a50cd4f5-9ffb-4824-929e-f492f8e992f4.png)

## Useful Commands

- Start service: `start-master.sh && start-slave.sh spark://localhost:7077`
- Stop service: `stop-slave.sh && stop-master.sh`
- Show version: `spark-shell`

##
  
[Next Step >>](https://github.com/mata-elang-stable/mataelang-platform/wiki/elk-dashboard)
