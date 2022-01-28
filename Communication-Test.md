# **Communication Test Flow** <br>
#### To confirm the data streaming is fine, please test the following.
> &emsp;&emsp;&emsp;&emsp;Start  
> &emsp;&emsp;&emsp;&emsp;&emsp;**↓**  <br>
> [Test 1: Receiving Data from the Sensor to MQTT](#-communication-test-1--receiving-data-from-the-sensor-to-mqtt) → *Error :&ensp;[Check Status 1](#-check-status-1--snort-mqtt)*<br> 
> &emsp;&emsp;&emsp;&emsp;&emsp;**↓**  <br>
> [Test 2: Receiving Data from the Sensor to Kafka](#-communication-test-2--receiving-data-from-the-sensor-to-kafka) → *Error :&ensp;[Check Status 2](#-check-status-2--kafka)*<br> 
> &emsp;&emsp;&emsp;&emsp;&emsp;**↓**  <br>
> [Test 3: Checking the jobs on Spark and Hadoop](#-communication-test-3--checking-the-jobs-on-spark-and-hadoop) → *Error :&ensp;[Check Status 3](#-check-status-3--spark-hadoop)*<br>
> &emsp;&emsp;&emsp;&emsp;&emsp;**↓**  <br>
> [Test 4: Receiving Data from the Internet to Data Base](#-communication-test-4--receiving-data-from-the-internet-to-data-base) → *Error :&ensp;[Check Status 4](#check-status-4--mongodb-cassandra)*<br>
> &emsp;&emsp;&emsp;&emsp;&emsp;**↓**  <br>
> [Test 5: Receiving Data from the Internet to Kaspa Dashboard](#-communication-test-5--receiving-data-from-the-internet-to-kaspa-dashboard) → *Error :&ensp;[Check Status 5](#-check-status-5--kaspa-dashboard)*<br>
> &emsp;&emsp;&emsp;&emsp;&emsp;**↓**  <br>
> [Test 6: Receiving Data from the Internet to Stevia](#-communication-test-6--receiving-data-from-the-internet-to-stevia) → *Error :&ensp;[Check Status 6](#-check-status-6--stevia)*<br>
> &emsp;&emsp;&emsp;&emsp;&emsp;**↓**  <br>
> &emsp;&emsp;&emsp;&emsp;Finish  
<br>

## Start
## Test 1 : Receiving Data from the Sensor to MQTT
#### 1. Open the MQTT Client（e.g. [MQTTX](https://mqttx.app/)), check for incoming messages.
- Filtering with icmp might make it easier to see.
#### 2. Attack to the protected subnet or the snort server

<br>

> #### When you got an error : >> [Check Status 1](#-check-status-1--snort-mqtt)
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

> #### When you cannot find the data with Kafka : >> [Check Status 2](#-check-status-2--kafka)
<br>

## Test 3 : Checking the jobs on Spark and Hadoop
#### 1. Open Spark master
```
http:// Public IP or DNS of the Spark server:8080
```

#### 2. Click `Application ID` of Runnning Application. Then, select `Application Detail UI` to check the job status.

#### 3. Attack to the protected subnet or the snort server

#### 4. If you could see that the tasks of `Active Jobs` is working, you've succeeded. 
- You can see the task running at the bottom of the page.

#### 5. Open hadoop on a browser
```
http:// Public IP or DNS of the Hadoop server:9870
```

- If Hadoop is running, you can view this page.

> #### When you got an error: >> [Check Status 3](#-check-status-3--spark-hadoop)
<br>

## Test 4 : Receiving Data from the Internet to Data Base
#### 1. Open client of MongoDB (e.g. [MongoDB Compass](https://www.mongodb.com/products/compass)) and Cassandra (e.g. [Table Plus (https://tableplus.com/)]


#### 2. Make sure that the dates of the data registered in the databases are the latest.


> #### When you got an error : >> [Check Status 4](#-check-status-4--mongodb-cassandra)
<br>

## Test 5 : Receiving Data from the Internet to Kaspa Dashboard
#### 1. Open Kaspa Dashboard, login with your user account and password
-Use the browser-
```
http:// Public IP or DNS of the Kafpa server:8800
```

#### 2. Select `Monitoring` and click `Sensor Static`.
#### 3. Make sure that the current data is not zero.

> #### When you got an error : >> [Check Status 5](#-check-status-5--kaspa-dashboard)

<br>

## Test 6 : Receiving Data from the Internet to Stevia
-Use the browser-
```
http:// Public IP or DNS of the Stevia server:1228
```
- If Stevia is running, you can view this page.
  
> #### When you got an error : >> [Check Status 6](#-check-status-6--stevia)
<br>

## Finish
[>> Back to the communication test flow](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/Communication-Test/#communication-test-flow-)
<br>
<br>
<br>

## Check Status 1 : Snort, MQTT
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

## Check Status 2 : Kafka
#### 1. Open Kafka <br>
-Use the browser- <br>
```
http:// Public IP or DNS of the Kafka server:9021
```
- If you could open Kafka, it means that Kafka is working.
- Make sure that you can open Kafka on the browser
<br>

## Check Status 3 : Spark, Hadoop
#### 1. Open Spark master
```
http:// Public IP or DNS of the Spark server:8080
```
- If you could open Spark master, it means that Spark is working.
- Make sure that the spark application is working

> - When you got the error to submit the spark application, see [Dealing with Errors](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/Dealing-with-Errors#case-1--error-for-the-submit-of-spark-application)

#### 2. Open Hadoop on the browser, then check the filesystem.
```
http:// Public IP or DNS of the Hadoop server:9870
```
#### 3. Select `Utilities` → `Browse the file system`.
#### 4. Click the `User` → [your username] → `kaspa`.
- Make sure that there are files in [your username].
- Make sure that there are data in `kaspa`
<br>

## Check Status 4 : MongoDB, Cassandra

#### 1. MongoDB 

- Check MongoDB service is active.
```
systemctl status mongod
```

#### 2. Cassandra

- Check Cassandra service is active.
```
systemctl status cassandra
```

- Start Cassandra manually and check the start-up log.
```
/usr/sbin/cassandra -R -f
```

- Check java version is "1.8" or "8".
```
java -version
```
  - If not,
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
update-alternatives: using /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java to provide /usr/bin/java (java) in manual mode
```

```
sudo update-alternatives --config java
```
```
There are 2 choices for the alternative java (providing /usr/bin/java).

  Selection    Path                                            Priority   Status
------------------------------------------------------------
  0            /usr/lib/jvm/java-11-openjdk-amd64/bin/java      1111      auto mode
  1            /usr/lib/jvm/java-11-openjdk-amd64/bin/java      1111      manual mode
* 2            /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java   1081      manual mode

Press <enter> to keep the current choice[*], or type selection number:
```


## Check Status 5 : Kaspa Dashboard
-Use the browser-
```
http:// Public IP or DNS of the Kafpa server:8800
```
- If Kaspa Dashboard is running, you can view this page.
<br>

## Check Status 6 : Stevia
-Use the browser-
```
http:// Public IP or DNS of the Stevia server:1228
```
- If Stevia is running, you can view this page.
<br>

[>> Back to the communication test flow](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/Communication-Test/#communication-test-flow-)