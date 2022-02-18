# **Communication Test Flow** <br>
#### To confirm the data streaming is fine, please test the following.
> &emsp;&emsp;&emsp;&emsp;Start  
> &emsp;&emsp;&emsp;&emsp;&emsp;**↓**  <br>
> [Test 1: Receiving Data from the Sensor to MQTT](#-communication-test-1--receiving-data-from-the-sensor-to-mqtt) → *If you failed, go to [Check 1](#-check-status-1--snort-mqtt)*<br> 
> &emsp;&emsp;&emsp;&emsp;&emsp;**↓**  <br>
> [Test 2: Receiving Data from the Sensor to Kafka](#-communication-test-2--receiving-data-from-the-sensor-to-kafka) → *If you failed, go to [Check 2](#-check-status-2--kafka)*<br> 
> &emsp;&emsp;&emsp;&emsp;&emsp;**↓**  <br>
> [Test 3: Checking the jobs on Spark and Hadoop](#-communication-test-3--checking-the-jobs-on-spark-and-hadoop) → *If you failed, go to [Check 3](#check-3-hadoop--spark)*<br>
> &emsp;&emsp;&emsp;&emsp;&emsp;**↓**  <br>
> [Test 4: Receiving Data from the Internet to Database](#-communication-test-4--receiving-data-from-the-internet-to-database) → *If you failed, go to [Check 4](#check-4-cassandra--mongodb)*<br>
> &emsp;&emsp;&emsp;&emsp;&emsp;**↓**  <br>
> [Test 5: Receiving Data from the Internet to Kaspa Dashboard](#-communication-test-5--receiving-data-from-the-internet-to-kaspa-dashboard) → *If you failed, go to [Check 5](#-check-status-5--kaspa-dashboard)*<br>
> &emsp;&emsp;&emsp;&emsp;&emsp;**↓**  <br>
> [Test 6: Receiving Data from the Internet to Stevia](#-communication-test-6--receiving-data-from-the-internet-to-stevia) → *If you failed, go to [Check 6](#-check-status-6--stevia)*<br>
> &emsp;&emsp;&emsp;&emsp;&emsp;**↓**  <br>
> &emsp;&emsp;&emsp;&emsp;Finish  

> #### List of Check 1 ~ 6 including Startup Confirmation Commands 
> [Check 1 : Snort & Mosuitto](#-check-status-1--snort-mqtt) <br>
> [Check 2 : Kafka](#-check-status-2--kafka) <br>
> [Check 3 : Hadoop & Spark](#check-3-hadoop--spark) <br>
> [Check 4 : Cassandra & MongoDB](#check-4-cassandra--mongodb) <br>
> [Check 5 : Kaspa Dashboard](#-check-status-5--kaspa-dashboard) <br>
> [Check 6 : Stevia](#-check-status-6--stevia) <br>

## Start
## Test 1 : Receiving Data from the Sensor to MQTT
#### 1. Open the MQTT Client（e.g. [MQTTX](https://mqttx.app/)), check for incoming messages.
- Filtering with icmp might make it easier to see.
#### 2. Attack to the protected subnet or the snort server

<br>

> #### When you got an error : >> [Check 1](#-check-status-1--snort-mqtt)
<br>

## Test 2 : Receiving Data from the Sensor to Kafka
#### 1. Open Kafka <br>
-Use the browser- <br>
```
http:// Public IP or DNS of the Kafka server:9021
```

#### 2. Select `Topics` → `messeges`. 

#### 3. Attack to the protected subnet or the snort server <br>　
- if you could see the data in a data table, Kafka is receiving data correctly.

> #### When you cannot find the data with Kafka : >> [Check 2](#-check-status-2--kafka)
<br>

## Test 3 : Checking the jobs on Spark and Hadoop
#### 1. Open Spark master
```
http:// Public IP or DNS of the Spark server:8080
```

#### 2. Click `Application ID` of Running Application. Then, select `Application Detail UI` to check the job status.

#### 3. Attack to the protected subnet or the snort server

#### 4. If you could see that the tasks of `Active Jobs` is working, you've succeeded. 
- You can see the task running at the bottom of the page.

#### 5. Open hadoop on a browser
```
http:// Public IP or DNS of the Hadoop server:9870
```

- If Hadoop is running, you can view this page.

> #### When you got an error: >> [Check 3](#check-3-hadoop--spark)
<br>

## Test 4 : Receiving Data from the Internet to Database

#### 1. Open client of MongoDB (e.g. [MongoDB Compass](https://www.mongodb.com/products/compass)) and Cassandra (e.g. [Table Plus (https://tableplus.com/)]


#### 2. Make sure that the dates of the data registered in the databases are the latest.


> #### When you got an error : >> [Check 4](#check-4-cassandra--mongodb)
<br>

## Test 5 : Receiving Data from the Internet to Kaspa Dashboard
#### 1. Open Kaspa Dashboard, login with your user account and password
-Use the browser-
```
http:// Public IP or DNS of the Kafpa server:8800
```

#### 2. Select `Monitoring` and click `Sensor Static`.
#### 3. Make sure that the current data is not zero.

> #### When you got an error : >> [Check 5](#-check-status-5--kaspa-dashboard)

<br>

## Test 6 : Receiving Data from the Internet to Stevia
-Use the browser-
```
http:// Public IP or DNS of the Stevia server:1228
```
- If Stevia is running, you can view this page.
  
> #### When you got an error : >> [Check 6](#-check-status-6--stevia)
<br>

## Finish
[>> Back to the communication test flow](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/Communication-Test/#communication-test-flow-)
<br>
<br>
<br>

## Check 1 : Snort, MQTT

#### 1. Check Snort with Snort REST API  
-Use the browser-
```
http://snort.aws.tokyo-ict.com:5000/snort/api/v0.1/checkstatus
```
> Result:  
>  ->   "running": true, 
> - If you could see the result of `"running": true,`, the Snort is working correctly.

#### 2. Make sure you can connect MQTTX
- If you could connect to [MQTTX](https://mqttx.app/), it means that MQTT is working.
 <br>

## Check 2 : Kafka

#### 1. Open Kafka <br>
-Use the browser- <br>
```
http:// Public IP or DNS of the Kafka server:9021
```
- If you could open Kafka, it means that Kafka is working.
- Make sure that you can open Kafka on the browser
<br>

## Check 3: Hadoop & Spark

#### 1. Hadoop

- [x] 1.1 Check Hadoop dashboard is active.
```
http://<Hadoop Server>:9870/
```

- [x] 1.2 Check Hadoop datanodes are in-service.

- [x] 1.3 Check HDFS is accessible from Utilities menu.

#### 2. Spark

- [x] 2.1 Check Spark dashboard is active.
```
http://<Spark Server>:8080/
```

- [x] 2.2 Check Spark workers are alive.

- [x] 2.3 Check Spark applications are running.

- [x] 2.4 Check the boot parameters of the slave node matches IP address of the master node.
```
start-slave.sh spark://127.0.1.1:7077
```
![Master IP](https://user-images.githubusercontent.com/11935643/151662256-afbd2b9e-57fa-4036-91bc-787b75a838b2.png)


- If Spark application is not running,
- [x] 2.5 Submit Spark application manually and see if there are any problems in the log.
```
spark-submit --master spark://SPARK_MASTER_HOST:SPARK_MASTER_PORT --class me.mamotis.kaspacore.jobs.DataStream --total-executor-cores 2 --conf spark.submit.deployMode=client --conf spark.executor.cores=1 --conf spark.executor.memory=2g file:///usr/local/spark/jars/KaspaCore-assembly-0.1.jar
```

- If the above checks can not solve the problem,
- [x] 2.6 refer to [Dealing with Errors](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/Dealing-with-Errors#case-1--error-for-the-submit-of-spark-application).


## Check 4: Cassandra & MongoDB 

#### 1. Cassandra

- [x] 1.1 Check Cassandra service is active.
```
systemctl status cassandra
```

- [x] 1.2 Check java version is "1.8" or "8".
```
java -version
```
```
openjdk version "1.8.0_312"
```

If not, change java version as below.
```
sudo update-alternatives --config java
```
```
There are 2 choices for the alternative java (providing /usr/bin/java).

  Selection    Path                                            Priority   Status
------------------------------------------------------------
* 0            /usr/lib/jvm/java-11-openjdk-amd64/bin/java      1111      auto mode
  1            /usr/lib/jvm/java-11-openjdk-amd64/bin/java      1111      manual mode
  2            /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java   1081      manual mode

Press <enter> to keep the current choice[*], or type selection number: 2
```
```
  Selection    Path                                            Priority   Status
------------------------------------------------------------
  0            /usr/lib/jvm/java-11-openjdk-amd64/bin/java      1111      auto mode
  1            /usr/lib/jvm/java-11-openjdk-amd64/bin/java      1111      manual mode
* 2            /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java   1081      manual mode
```

- [x] 1.3 Start Cassandra manually and check if the boot log is normal.
```
/usr/sbin/cassandra -R -f
```

#### 2. MongoDB 

- [x] 2.1 Check MongoDB service is active.
```
systemctl status mongod
```


## Check 5 : Kaspa Dashboard
-Use the browser-
```
http:// Public IP or DNS of the Kafpa server:8800
```
- If Kaspa Dashboard is running, you can view this page.
<br>

## Check 6 : Stevia
-Use the browser-
```
http:// Public IP or DNS of the Stevia server:1228
```
- If Stevia is running, you can view this page.
<br>

[>> Back to the communication test flow](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/Communication-Test/#communication-test-flow-)