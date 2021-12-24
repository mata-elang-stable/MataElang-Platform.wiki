# 1. Time Zone and NTP
## /etc/ntp.conf
|  Configuration |  value  |  Description  |
| ---- | ---- | ---- |
|  restrict [your network address (e.g. 172.20.1.0)] mask [your netmask (e.g. 255.255.255.0)] notrap nomodify  |  TD  |  TD  |
|  server  127.127.1.0 prefer  |  TD  |  TD  |
|  fudge   127.127.1.0 stratum 10  |  TD  |  TD  |

## /etc/systemd/timesyncd.conf
|  Configuration |  value  |  Description  |
| ---- | ---- | ---- |
|  NTP=[NTP server (e.g. 0.id.pool.ntp.org) or your own NTP Server (e.g. 172.20.1.188)]  |  TD  |  TD  |

# 2. Sensor
## /etc/network/interfaces
|  Configuration |  value  |  Description  |
| ---- | ---- | ---- |
|  address [IP address/netmask of eht1 (e.g. 172.16.1.8/24)]  |  TD  |  TD  |
|  address [IP address/netmask of eht1 (e.g. 172.16.1.8/24)]  |  TD  |  TD  |
|  address [IP address/netmask of eht1 (e.g. 172.16.1.8/24)]  |  TD  |  TD  |
|  address [IP address/netmask of eht1 (e.g. 172.16.1.8/24)]  |  TD  |  TD  |
|  address [IP address/netmask of eht1 (e.g. 172.16.1.8/24)]  |  TD  |  TD  |
# 3. Mosquitto
## /etc/snort/rules/local.rules
# 4. Apache Cassandra
## /etc/cassandra/cassandra.yaml
# 5. MongoDB
## /etc/mongod.conf
## /home/[USERNAME]/Work_Hadoop/etc/hadoop/hadoop-env.sh
## /home/[USERNAME]/hadoop/etc/hadoop/core-site.xml 
## /home/[USERNAME]/hadoop/etc/hadoop/hdfs-site.xml
## /home/[USERNAME]/hadoop/etc/hadoop/mapred-site.xml
## /home/[USERNAME]/hadoop/etc/hadoop/yarn-site.xml 
# 6. Apache Hadoop
## /home/[USERNAME]/.bashrc
# 7. Kafka
## ~/Work_Kafka/docker-compose.yml
## ~/Work_Kafka/connector.json
# 8. Apache Spark
## ~/.bashrc
## usr/local/spark/conf/spark-env.sh
## ~/Work_Spark/KaspaCoreSystem/src/main/resources/application.conf 
## ~/Work_Spark/KaspaCoreSystem/src/main/scala/me/mamotis/kaspacore/jobs/DataStream.scala
# 9. Kaspa Dashboard
## ~/dashboard/docker-compose.yml
## ~/dashboard/KaspaServices/kaspaservices.env
# 10. Stevia
## ~/stevia/resources/values.js