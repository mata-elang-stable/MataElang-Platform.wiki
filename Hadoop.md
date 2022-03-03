[Back to HOME](https://github.com/mata-elang-stable/mataelang-platform/wiki)

- [Prerequisite](#prerequisite)
- [Install Java](#install-java)
- [Build SSH Connection](#build-ssh-connection)
- [Install Hadoop](#install-hadoop)
- [Configure Hadoop](#configure-hadoop)
- [Start Hadoop](#start-hadoop)
- [Install GeoLite2](#install-geolite2)
- [Useful Commands](#useful-commands)

![Hadoop](https://user-images.githubusercontent.com/11935643/147687107-b1ae2859-4873-4279-a95f-818c7ccd33e7.png)

## Prerequisite

- [x] Ubuntu 18.04.6 LTS installed and updated by `sudo apt update && sudo apt -y upgrade` command.
- [x] [Time Zone and NTP](https://github.com/mata-elang-stable/mataelang-platform/wiki/1.-time-zone-and-ntp) already set.

## Install Java

**1. Install Java JDK and check its version.**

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

## Build SSH Connection

**2. Generate key pair.**

```
ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
```
- Result
```
Generating public/private rsa key pair.
Your identification has been saved in /home/ubuntu/.ssh/id_rsa.
Your public key has been saved in /home/ubuntu/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:/F90BaLKGhQsGfAHmqagxHSyrW0aM2pwJkENlzEA9EM ubuntu@ip-172-16-2-175
The key's randomart image is:
+---[RSA 2048]----+
|+B=E=+.     . .  |
|+ O*+...   . . . |
|o+++..o   .     .|
|++o .o o .      .|
|==oo  . S     . .|
|o+*    o .   . . |
|.o    .   .   .  |
|.          . .   |
|            .    |
+----[SHA256]-----+
```

**3. Generate a public key from key pair.**

```
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
```
```
chmod 0600 ~/.ssh/authorized_keys
```

**4. Test SSH passwordless connection.**

```
ssh localhost
```
- Result
```
Welcome to Ubuntu 18.04.6 LTS (GNU/Linux 5.4.0-1060-aws x86_64)
```

**5. Don't forget to logout after successfully login.**

```
exit
```

## Install Hadoop

**6. Download Hadoop and extract it to the specified directory.**

```
cd ~
```
```
wget https://www-eu.apache.org/dist/hadoop/common/hadoop-3.2.2/hadoop-3.2.2.tar.gz
```
```
tar -xzf hadoop-3.2.2.tar.gz
```
```
sudo mv hadoop-3.2.2 /usr/local/hadoop
```

## Configure Hadoop 

**7. Add the following statements at the end of ".bashrc".**

```
nano ~/.bashrc
```
- Configuration
```
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export HADOOP_HOME=/usr/local/hadoop
export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin
```

**8. Load the new environment.**

```
source ~/.bashrc
```

**9. Configure environment variables of Hadoop.**

```
nano /usr/local/hadoop/etc/hadoop/hadoop-env.sh
```
- Configuration
```
# export JAVA_HOME=
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
```

**10. Check version.**

```
hadoop version
```
- Result
```
Hadoop 3.2.2
```

**11. Edit "core-site.xml".**

```
nano /usr/local/hadoop/etc/hadoop/core-site.xml
```
- Configuration
```
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
  <property>
    <name>fs.defaultFS</name>
    <value>hdfs://localhost:9000</value>
  </property>
</configuration>
```

**12. Edit "hdfs-site.xml".**

```
nano /usr/local/hadoop/etc/hadoop/hdfs-site.xml
```
- Configuration
  - **DO NOT** forget to change \<username\>.
```
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
  <property>
    <name>dfs.namenode.name.dir</name>
    <value>/home/<username>/hadoop/dfs/name</value>
  </property>
  <property>
    <name>dfs.datanode.data.dir</name>
    <value>/home/<username>/hadoop/dfs/data</value>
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

**13. Format a namenode.**

```
hdfs namenode -format
```

## Start Hadoop

**14. Start Hadoop service.**

```
start-dfs.sh
```

**15. Create Hadoop-HDFS directories.**

- **DO NOT** forget to change \<username\>.
```
hdfs dfs -mkdir -p hdfs://localhost:9000/user/<username>/job
hdfs dfs -mkdir -p hdfs://localhost:9000/user/<username>/kaspa
hdfs dfs -mkdir -p hdfs://localhost:9000/user/<username>/kafka-checkpoint
hdfs dfs -mkdir -p hdfs://localhost:9000/user/<username>/kaspa-checkpoint
hdfs dfs -mkdir -p hdfs://localhost:9000/user/<username>/schema/raw_kaspa
hdfs dfs -mkdir -p hdfs://localhost:9000/user/<username>/file/maxmind
```

**16. Open the following URL in your browser to see Hadoop dashboard.**

- URL: `http://<Hadoop Server (e.g. 172.16.2.60)>:9870/`

![hadoop](https://user-images.githubusercontent.com/11935643/153708131-3b2fc4dd-9643-45b0-a47f-410163504674.png)

## Install GeoLite2

**17. Open the following URL in your browser and "Sign up" to create a new account.**

- URL: `https://www.maxmind.com/en/geolite2/signup?lang=en`

![GeoLite2 Sign Up](https://user-images.githubusercontent.com/11935643/153708255-227a8379-4d8f-425b-81c2-4f967c4807a8.png)

**18. Open the following URL in your browser and "Login" to download database.**

- URL: `https://www.maxmind.com/en/accounts/current/geoip/downloads`
- The edition ID of database is **'GeoLite2-City'**.
- After downloading, send the file from your PC to the home directory on the server via SSH SCP.

![Download GeoIP2](https://user-images.githubusercontent.com/11935643/153708444-edeaa306-2d08-47fd-b7af-90fc0c48c014.png)

**19. Extract it to the specified Hadoop-HDFS directory.**

```
cd ~
```
```
tar -xzf GeoLite2-City_<yyyymmdd>.tar.gz
```
```
hdfs dfs -put ~/GeoLite2-City_<yyyymmdd>/GeoLite2-City.mmdb /user/<username>/file/maxmind
```

**20. Confirm that the file exists in Hadoop-HDFS.**

```
hdfs dfs -ls /user/<username>/file/maxmind
```

## Useful Commands

- Start service: `start-dfs.sh`
- Stop service: `stop-dfs.sh`
- Show version: `hadoop version`

##

[Next Step >>](https://github.com/mata-elang-stable/mataelang-platform/wiki/kafka)
