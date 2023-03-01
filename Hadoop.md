[Back to HOME](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/0.-HOME-_1.1)

- [Prerequisite](#prerequisite)
- [Install Java](#install-java)
- [Build SSH Connection](#build-ssh-connection)
- [Setup Hadoop](#setup-hadoop)
- [Setup Kaspacore & GeoLite Components](#setup-kaspacore--geolite-components)
- [Admin Web UI](#admin-web-ui)
- [Useful Commands](#useful-commands)

![hadoop](https://user-images.githubusercontent.com/11935643/213184637-7fceae20-dfd3-41b4-8d10-9d8652779f87.png)

### Example Environment

| Item| Value |
| --- | :---: |
| Hadoop IP address (network interface) | 172.16.2.50 |
| Hadoop IP address (docker0 interface) | 172.17.0.1  |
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


## Install Java

▶️ Install Java JDK 11.

```
sudo apt -y install openjdk-11-jdk
```


## Build SSH Connection

▶️ Generate a key pair.

```
ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
```

▶️ Generate a public key from a key pair.

```
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
```
```
chmod 0600 ~/.ssh/authorized_keys
```

▶️ Test SSH passwordless connection.

```
ssh localhost
```

<details open><summary>Result</summary>
<p>

```
The authenticity of host 'localhost (127.0.0.1)' can't be established.
ECDSA key fingerprint is SHA256:4KS9....CeIY.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'localhost' (ECDSA) to the list of known hosts.
Welcome to Ubuntu 20.04.5 LTS (GNU/Linux 5.15.0-1026-aws x86_64)
```

</p>
</details>

❗ Don't forget to log out after successful login.

```
exit
```


## Setup Hadoop

### 1. Install Hadoop.

▶️ Download Hadoop 3.3.

```
wget -P ~/ https://archive.apache.org/dist/hadoop/common/hadoop-3.3.3/hadoop-3.3.3.tar.gz
```

▶️ Extract the tar file to the specified directory.

```
tar -xzf ~/hadoop-3.3.3.tar.gz -C ~/
```
```
sudo mv ~/hadoop-3.3.3 /usr/local/hadoop
```

### 2.　Configure Hadoop 

▶️ Edit `.bashrc` to set user environment variables.

```
nano ~/.bashrc
```

<details open><summary>Configuration</summary>
<p>

```
### Append to the end of the file.
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export HADOOP_HOME=/usr/local/hadoop
export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin
```

</p>
</details>

▶️ Load the new environment.

```
source ~/.bashrc
```

▶️ Edit `hadoop-env.sh` to set system environment variables.

```
nano /usr/local/hadoop/etc/hadoop/hadoop-env.sh
```

<details open><summary>Configuration</summary>
<p>

```
### Line 55: Change JAVA_HOME.
# export JAVA_HOME=
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
```

</p>
</details>

▶️ Edit `core-site.xml` to specify the defaultFS URI.

```
nano /usr/local/hadoop/etc/hadoop/core-site.xml
```

<details open><summary>Configuration</summary>
<p>

🔑 It is generally recommended to set the docker0 interface `172.17.0.1`.

🔑 Alternatively, you can also use the actual IP address of your Hadoop server.

🚫 The loopback address 127.0.0.1 doesn't work.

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

</p>
</details>

▶️ Edit `hdfs-site.xml` to specify your environment.

```
nano /usr/local/hadoop/etc/hadoop/hdfs-site.xml
```

<details open><summary>Configuration</summary>
<p>

🔑 Change `ubuntu` of "/home/ubuntu" of `dfs.namenode.name.dir` and `dfs.datanode.data.dir` according to your user account if necessary. (e.g. `/home/hadoop`)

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

</p>
</details>

▶️ Format a namenode.

```
hdfs namenode -format
```

### 3. Start Hadoop

▶️ Start Hadoop service.

```
start-dfs.sh
```

▶️ Create Hadoop-HDFS directories.

🔑 Change `ubuntu` of "/user/ubuntu" to your user account if necessary. (e.g. `/user/hadoop`)

```
hdfs dfs -mkdir -p hdfs://localhost:9000/user/ubuntu/kafka-checkpoint
hdfs dfs -mkdir -p hdfs://localhost:9000/user/ubuntu/kaspacore/files
```


## Setup Kaspacore & GeoLite Components

### 1. Download Kaspacore

▶️ Download Kaspacore module.

```
wget -P ~/ https://github.com/mata-elang-stable/kaspacore-java/releases/download/20230213/kaspacore.jar
```

### 2. Download GeoLite2

- [What is GeoLite2 database?](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data?lang=en)

▶️ Download GeoLite2 database and upload it to your server via PC.

<details><summary>Click to check how to get the original database of GeoLite2</summary>
<p>

▶️ If you don't have an account, go to the URL below and "sign up" to create a new account.

- URL: [https://www.maxmind.com/en/geolite2/signup?lang=en](https://www.maxmind.com/en/geolite2/signup?lang=en)

<details><summary>Click to view screen image</summary>
<p>

![GeoLite2 Sign Up](https://user-images.githubusercontent.com/11935643/206616444-2a71ac84-7bf0-4045-b18e-7ae722dbde15.png)

</p>
</details>

▶️ Open the following URL and "Login" to download the database.

- URL: [https://www.maxmind.com/en/accounts/current/geoip/downloads](https://www.maxmind.com/en/accounts/current/geoip/downloads)
- The edition ID of the database is `GeoLite2-City`. The target link is named 'Download GZIP'.
- After downloading, send the file from your PC to your home directory on the server via SSH SCP.

<details><summary>Click to view screen image</summary>
<p>

![Download GeoIP Databases](https://user-images.githubusercontent.com/11935643/206616514-3bd83e42-e5e9-47ce-8913-f7e6e7d79380.png)

</p>
</details>

</p>
</details>

▶️ Extract it to your home directory.

🔑 Change `<YYYYMMDD>` to match the downloaded file.

```
tar -xzf ~/GeoLite2-City_<YYYYMMDD>.tar.gz -C ~/
```

### 3. Upload Components

▶️ Put the kaspacore file and GeoLite2 database in the Hadoop-HDFS directory.

🔑 Change `ubuntu` of "/user/ubuntu" according to your user account if necessary.

🔑 Change `<YYYYMMDD>` to match the downloaded file.

```
hdfs dfs -put ~/kaspacore.jar hdfs://localhost:9000/user/ubuntu/kaspacore/files
```
```
hdfs dfs -put ~/GeoLite2-City_<YYYYMMDD>/GeoLite2-City.mmdb hdfs://localhost:9000/user/ubuntu/kaspacore/files
```


## Admin Web UI

▶️ Open the following URL to see the Hadoop Admin UI.

- URL: `http://<HADOOP_SERVER_IP_OR_NAME (e.g. 172.16.2.50)>:9870/`

<details><summary>Click to view screen image</summary>
<p>

![hadoop](https://user-images.githubusercontent.com/63783758/210922669-90813c37-6dda-4bc2-ae00-a0056c07f5e8.png)

</p>
</details>

💡 You can access the DataNode Web UI and SecondaryNameNode Web UI by entering the following URLs. The address part must be entered manually.

- URL: `http://<HADOOP_SERVER_IP_OR_NAME (e.g. 172.16.2.50)>:9864/` for DataNode Web UI.
- URL: `http://<HADOOP_SERVER_IP_OR_NAME (e.g. 172.16.2.50)>:9868/` for SecondaryNameNode Web UI.


## Useful Commands

<details><summary>Click to show commands</summary>
<p>

### Service Commands

✅ Show service status

```
jps
```

<details open><summary>Result</summary>
<p>

```
1130359 SecondaryNameNode
1129894 NameNode
1130534 Jps
1130075 DataNode
```

</p>
</details>

✅ Start service

```
start-dfs.sh
```

✅ Stop service

```
stop-dfs.sh
```

### Maintenance Commands

🔑 Change `ubuntu` of "/user/ubuntu" to your user account if necessary. (e.g. `/user/hadoop`)

✅ Delete the kaspacore file from Hadoop.

```
hdfs dfs -rm  hdfs://localhost:9000/user/ubuntu/kaspacore/files/kaspacore.jar
```

✅ Put the kaspacore file on Hadoop.

```
hdfs dfs -put ~/kaspacore.jar hdfs://localhost:9000/user/ubuntu/kaspacore/files/
```

✅ Replace GeoLite2 database

- Download the latest GeoLite2 database and upload it to your server via PC.

```
# Replace GeoLite2 database in the Hadoop-HDFS directory.
hdfs dfs -rm hdfs://localhost:9000/user/ubuntu/kaspacore/files/GeoLite2-City.mmdb
hdfs dfs -put ~/GeoLite2-City_<YYYYMMDD>/GeoLite2-City.mmdb hdfs://localhost:9000/user/ubuntu/kaspacore/files

# Rebuild and start Spark Docker containers.
sudo docker-compose -f ~/spark/docker-compose.yaml down
sudo docker-compose -f ~/spark/docker-compose.yaml up -d
```

### Version Commands

✅ Show Hadoop version

```
hadoop version
```

✅ Show Java version

```
java --version
```

✅ Show Docker version

```
sudo docker version
```

✅ Show OS version

```
cat /etc/os-release
```

</p>
</details>

##

[Next Step >>](https://github.com/mata-elang-stable/mataelang-platform/wiki/5.-kafka-_1.1)
