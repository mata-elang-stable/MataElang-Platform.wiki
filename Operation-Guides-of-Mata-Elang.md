
To Update Snort Rules use these command :

  ```
  $ sudo ./update-rule.sh
  ```

◆再起動 手順　<br>

◆疎通確認 手順

## ◆ Restart of MataElang
## 1. Stop Procedure

### 1. Snort
```
sudo systemctl stop mataelang-snort
```
### 2. Mosquitto
```
sudo systemctl stop mosquitto
```
### 3. Kafka
```
cd ~/MataElang-Confluent <br>
sudo docker-compose down
```

### 4. Spark & KaspaCore
```
stop-slave.sh && stop-master.sh
```

### 5. Hadoop
```
stop-dfs.sh
```

### 6. Cassadra
```
sudo systemctl stop cassandra
```

### 7. MongoDB
```
systemctl stop mongod
```

### 8. Kaspa Dashboard
```
cd ~/KaspaDashboard <br>
sudo docker-compose down
```

### 9. Stevia
```
ps -afe | grep node
kill [PID of node]
```

<br>

## 2. Start Procedure
### 1. Snort
```
sudo systemctl start mataelang-snort
```

> ***NOTE** : You don't need to use the above command at reboot. The `systemd` starts the service automatically due to the 'enable' command.*
<br>

### 2. Mosquitto
```
sudo systemctl start mosquitto
```

> ***NOTE** : You don't need to use the above command at reboot. The `systemd` starts the service automatically due to the 'enable' command.*
<br>

### 3. Cassadra
```
sudo systemctl start cassandra
```

> ***NOTE** : You don't need to use the above command at reboot. The `systemd` starts the service automatically due to the 'enable' command.*
<br>

### 4. MongoDB
```
systemctl start mongod
```

> ***NOTE** : You don't need to use the above command at reboot. The `systemd` starts the service automatically due to the 'enable' command.*
<br>

### 5. Hadoop
```
start-dfs.sh
```

### 6. Kafka
```
cd ~/MataElang-Confluent
sudo docker-compose up -d
sudo docker-compose ps
sudo docker-compose start connect-add
sudo docker-compose ps
```

<br>
Attack to the sensor server

### 7. Spark & KaspaCore
```
start-master.sh && start-slave.sh spark://localhost:7077
cd ~/KaspaCoreSystem
```

```
nohup spark-submit --master spark://SPARK_MASTER_HOST:SPARK_MASTER_PORT --class me.mamotis.kaspacore.jobs.DataStream --total-executor-cores 4 --conf spark.submit.deployMode=client --conf spark.executor.cores=1 --conf spark.executor.memory=2g file:///usr/local/spark/jars/KaspaCore-assembly-0.1.jar &
```

> ***NOTE** : Notice that the CPU core to be used is set to `--total-executor-cores 4`. For example, if you have 4 cores, set `--total-executor-cores 2` to pass 2 CPU cores to the other.*
<br>

> - When you got the error to submit the spark application： <br>
> *→　エラーが出たときはKafkaを止めて、Hadoopのshファイル実行をする <br>
> →　再びKafkaを起動して、Spark submitする* 

### 8. Kaspa Dashboard
```
cd ~/KaspaDashboard
sudo docker-compose up -d
sudo docker-compose ps
```

### 9. Stevia
```
cd ~/stevia
nohup npm start &
```