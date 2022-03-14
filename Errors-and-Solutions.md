## Spark

### Spark-submit Error: "The offset was changed."

> MicroBatchExecution: Query [id = 4bc1...b55c, runId = 9645...a6f8] terminated with error java.lang.IllegalStateException: Partition snoqttv5-0's offset was changed from 59311 to 182, some data may have been missed. 

**- Cause**

Some data in Kafka was lost while the Spark application was stopped.

**- Solution**

You need to reset the offset of the Spark application stored in Hadoop.

Run the following scripts.

This command tool is stored in GitHub.

```  
# Delete directories
hdfs dfs -rm -r hdfs://localhost:9000/user/[USERNAME]/job  
hdfs dfs -rm -r hdfs://localhost:9000/user/[USERNAME]/kaspa  
hdfs dfs -rm -r hdfs://localhost:9000/user/[USERNAME]/kafka-checkpoint  
hdfs dfs -rm -r hdfs://localhost:9000/user/[USERNAME]/kaspa-checkpoint  
hdfs dfs -rm -r hdfs://localhost:9000/user/[USERNAME]/schema/raw_kaspa  
 
# Reconstruct directories
hdfs dfs -mkdir -p hdfs://localhost:9000/user/[USERNAME]/job  
hdfs dfs -mkdir -p hdfs://localhost:9000/user/[USERNAME]/kaspa  
hdfs dfs -mkdir -p hdfs://localhost:9000/user/[USERNAME]/kafka-checkpoint  
hdfs dfs -mkdir -p hdfs://localhost:9000/user/[USERNAME]/kaspa-checkpoint  
hdfs dfs -mkdir -p hdfs://localhost:9000/user/[USERNAME]/schema/raw_kaspa
```

After resetting Hadoop, submit the spark application again.

### Spark-submit Error: "AccessControlException"

> FileFormatWriter: Aborting job 02fc...d126.
org.apache.spark.SparkException: Job aborted due to stage failure: Task 0 in stage 0.0 failed 4 times, most recent failure: Lost task 0.3 in stage 0.0 (TID 9, xxx.xxx.xxx.xxx, executor 2): org.apache.hadoop.security.AccessControlException: Permission denied: user=root, access=WRITE, inode="/user/ubuntu/kaspa":ubuntu:supergroup:drwxr-xr-x

**- Cause**

The execution user of the command is wrong.

**- Solution**

According to the above error message, the execution user must be "ubuntu", not "root". You need to run the command as user "ubuntu".


---
## Cassandra

### Installation Error: "the public key is not available"

> ERROR GPG error: http://www.apache.org 36x InRelease: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY A278B781FE4B2BDA

**- Cause**

You specified the wrong public key. However, this error is caused by Inadequate document.

**- Solution**

You need to run the command with the correct public key like the following.

```
sudo apt-key adv --keyserver pool.sks-keyservers.net --recv-key A278B781FE4B2BDA && sudo apt update
```

### Installation Error: "Unable to connect to any servers"

> ERROR: Connection error: ('Unable to connect to any servers', {'127.0.0.1': TypeError ('ref () does not take keyword arguments',)})

**- Cause**

The required tools are not installed.

**- Solution**

Install the required tools and set the environment variable as follows:
```
sudo apt install python-pip
pip install cassandra-driver
export CQLSH_NO_BUNDLED=true
```


---
## Kaspa Dashboard

### I can not login to Kaspa Dashboard even though the password is correct.

**- Cause**

It is caused by the lost connection between Kaspa dashboard service and Cassandra.

**- Solution**

Restart Kaspa dashboard service and then login to the dashboard.
```
cd ~/KaspaDashboard  
sudo docker-compose restart
```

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
