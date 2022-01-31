- [Case 1 : Error for the Submit of Spark Application](#case-1--error-for-the-submit-of-spark-application)
- [Case 2 : Error to Log in to Kaspa Dashboard](#case-2--error-to-log-in-to-kaspa-dashboard)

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

