# 1. Time Zone and NTP
## /etc/ntp.conf
|  Configuration |  value  |  Description  |
| ---- | ---- | ---- |
|  restrict [your network address] mask [your netmask] |  (e.g. 172.20.1.0) / (e.g. 255.255.255.0) | NTP通信を許可するためのアクセスリスト |
|  nomodify  (option)  |  127.127.1.0  |  時刻問い合わせに応答するが、時刻の変更要求などは無視する  |
|  notrap (option)  |  127.127.1.0   |  ntpdc 制御メッセージプロトコルトラップを防ぐ  |
|  server [IP address of the server] prefer  |  127.127.1.0  |   時刻を同期する上位NTPサーバーを指定  |
|  fudge [IP address of the server] stratum 10  | 127.127.1.0 |  指定したホスト（たいていは自分自身）のハードウェア時計を読み込む。(外部の NTP サーバーを参照するなら、コメントアウトでも OK。） Strumが10番目と優先度は低く、最終手段としてハードウェアの時計を読み込む設定  |

## /etc/systemd/timesyncd.conf
|  Configuration |  value  |  Description  |
| ---- | ---- | ---- |
|  NTP=[NTP server] or [your own NTP Server]  | (e.g. 0.id.pool.ntp.org) / (e.g. 172.20.1.188) | 同期サーバを指定する  |

# 2. Sensor
## /etc/network/interfaces
|  Configuration |  value  |  Description  |
| ---- | ---- | ---- |
|  auto eth1/eth2 |  TD  |  TD  |
|  iface eth1/eth2 inet static  |  TD  |  TD  |
|   up ip link set eth1 promisc on |  TD  |  TD  |
|   down ip link set eth1 promisc off  |  TD  |  TD  |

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