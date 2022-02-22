# Dealing with Errors
- [Case 1 : Error for the Submit of Spark Application](#case-1--error-for-the-submit-of-spark-application)
- [Case 2 : Error to Log in to Kaspa Dashboard](#case-2--error-to-log-in-to-kaspa-dashboard)
- [Case 3 : Installation Error of Apache Cassandra](#case-3-installation-error-of-apache-cassandra)
- [Case 4 : Error for the Version Check of Apache Hadoop](#case-4-error-for-the-version-check-of-apache-hadoop)
- [Case 5 : Error for using JAVA_HOME while Starting Hadoop dfs](#case-5-error-for-using-java_home-while-starting-hadoop-dfs)
- [Case 6 : Notes on Changing the Port of Hadoop](#case-6-notes-on-changing-the-port-of-hadoop)
- [Case 7 : Error for the Kafka Connector](#case-7-error-for-the-kafka-connector)
- [Case 8 : Error for Cassandra](#case-8-error-for-cassandra)

## Case 1 : Error for the Submit of Spark Application 
**The example of error :**  
> **ERROR** MicroBatchExecution: Query [id = 4bc1c418-0e17-47a3-9b6a-4927a2e1b55c, runId = 96457dcd-ba81-4598-aa1c-195f29b4a6f8] terminated with error
> java.lang.IllegalStateException: Partition snoqttv5-0's offset was changed from 59311 to 182, some data may have been missed. 
 > Some data may have been lost because they are not available in Kafka any more; either the
 > data was aged out by Kafka or the topic may have been deleted before all the data in the
 > topic was processed. If you don't want your streaming query to fail on such cases, set the
 > source option "failOnDataLoss" to "false".

#### You will need to reset the Hadoop-HDFS files. Please check that `start-dfs.sh` is already working. <br> Then, execute the following commands to deal with the error:
----
### 1. Stop Kafka
```
cd ~/MataElang-Confluent  
sudo docker-compose down
```

### 2. Reset HDFS files of Hadoop
Use a file `reset-mataelang-hdfs.sh` 
```
clone https://github.com/Mata-Elang-Stable/MataElang-Hadoop.git
sh ~/MataElang-Hadoop/reset-mataelang-hdfs.sh
```  
>***NOTE :** Check that **the current user** is the same user for Hadoop-HDFS directories.*  

> **The main contents of the reset-mataelang-hdfs.sh :**  
> #Delete directories
> hdfs dfs -rm -r hdfs://localhost:9000/user/**[current user]**/job  
> hdfs dfs -rm -r hdfs://localhost:9000/user/**[current user]**/kaspa  
> hdfs dfs -rm -r hdfs://localhost:9000/user/**[current user]**/kafka-checkpoint  
> hdfs dfs -rm -r hdfs://localhost:9000/user/**[current user]**/kaspa-checkpoint  
> hdfs dfs -rm -r hdfs://localhost:9000/user/**[current user]**/schema/raw_kaspa  
> 
>#Reconstruct directries  
> hdfs dfs -mkdir -p hdfs://localhost:9000/user/**[current user]**/job  
> hdfs dfs -mkdir -p hdfs://localhost:9000/user/**[current user]**/kaspa  
> hdfs dfs -mkdir -p hdfs://localhost:9000/user/**[current user]**/kafka-checkpoint  
> hdfs dfs -mkdir -p hdfs://localhost:9000/user/**[current user]**/kaspa-checkpoint  
> hdfs dfs -mkdir -p hdfs://localhost:9000/user/**[current user]**/schema/raw_kaspa


### 3. Start Kafka
```
cd ~/MataElang-Confluent
sudo docker-compose up -d

sudo docker-compose start connect-add
```

### 4. Submit the Spark Application

```
cd ~/KaspaCoreSystem
nohup spark-submit --master spark://SPARK_MASTER_HOST:SPARK_MASTER_PORT --class me.mamotis.kaspacore.jobs.DataStream --total-executor-cores 4 --conf spark.submit.deployMode=client --conf spark.executor.cores=1 --conf spark.executor.memory=2g file:///usr/local/spark/jars/KaspaCore-assembly-0.1.jar &
```

> ***NOTE** : Notice that the CPU core to be used is set to `--total-executor-cores 4`. For example, if you have 4 cores, set `--total-executor-cores 2` to pass 2 CPU cores to the other.* 

[>> Top of *Dealing with Errors*](#dealing-with-errors)
<br>

## Case 2 : Error to log in to Kaspa Dashboard
**ERROR :** The case that you are unable to log in to Kaspa Dashbord using your ID and password, even if you have previously logged in. 
#### Then, Execute the following commands to deal with the error:
----
### 1. Restart Kaspa Dashboard
```
cd ~/KaspaDashboard  
sudo docker-compose restart
```
- You need to restart Kaspa Dashboard. 
- Also, you will need this process while you got an error with the Cassandra, because Kaspa Dashboard will not recover automatically. 

### 2. Try again to login to Kaspa Dashboard
```
http://<Kaspa Dashboard (e.g. 172.16.2.100)>:8800/login
```
- Check again if you can login to Kaspa Dashboard with your ID and password.

[>> Top of *Dealing with Errors*](#dealing-with-errors)
<br>

## Cassandra

#### Installation Error: "the public key is not available"

> ERROR GPG error: http://www.apache.org 36x InRelease: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY A278B781FE4B2BDA

**- Cause**

You specified the wrong public key. However, this error is caused by Inadequate document.

**- Solution**

You need to run the command with the correct public key like the following.

```
sudo apt-key adv --keyserver pool.sks-keyservers.net --recv-key A278B781FE4B2BDA && sudo apt update
```

#### Spark-submit Error: "AccessControlException"

> FileFormatWriter: Aborting job 02fc1ecd-9b98-4e1f-bf76-74986997d126.
org.apache.spark.SparkException: Job aborted due to stage failure: Task 0 in stage 0.0 failed 4 times, most recent failure: Lost task 0.3 in stage 0.0 (TID 9, 153.127.38.167, executor 2): org.apache.hadoop.security.AccessControlException: Permission denied: user=root, access=WRITE, inode="/user/ubuntu/kaspa":ubuntu:supergroup:drwxr-xr-x

**- Cause**

The execution user of the command is wrong.

**- Solution**

According to the above error message, the execution user must be "ubuntu", not "root". You need to run the command as user "ubuntu".

## Case 4: Error for the Version Check of Apache Hadoop

**ERROR :** The Hadoop version didn’t find JAVA_HOME after executing the Hadoop version command
#### Then, Check whether java is installed or not.
----
#### 1. Make sure that the java in use is java version 8.
#### 2. Set the environmental variable "JAVA_HOME"
```
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
```

[>> Top of *Dealing with Errors*](#dealing-with-errors)

<br>


## Case 5: Error for using JAVA_HOME while Starting Hadoop dfs
**ERROR** When an error happened while starting Hadoop dfs because JAVA_HOME not set or not found.
#### Then, edit the hadoop.env file in $HADOOP_HOME/etc/hadoop/ directory. And set the JAVA_HOME with the installed java directory. 
```
JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
```

## Case 6: Notes on Changing the Port of Hadoop
**NOTE :** If you have a Portainer installed on port 9000 change the Hadoop port to other than 9000 or change the Portainer port. Don't forget to change the KaspaCoreSystem application.conf too

<br>

[>> Top of *Dealing with Errors*](#dealing-with-errors)
<br>

## Case 7: Error for the Kafka connector
**ERROR :** Kafka connector doesn't connect
#### Then, please restart the connect-add service using these commands and then try checking again:
```
docker-compose start connect-add
```

[>> Top of *Dealing with Errors*](#dealing-with-errors)
<br>

## Case 8: Error for Cassandra
> **ERROR :** Connection error: ('Unable to connect to any servers', {'127.0.0.1': TypeError ('ref () does not take keyword arguments',)})
----
### Execute the following commands to deal with the error:
```
sudo apt install python-pip
pip install cassandra-driver
export CQLSH_NO_BUNDLED=true
```

[>> Top of *Dealing with Errors*](#dealing-with-errors)
