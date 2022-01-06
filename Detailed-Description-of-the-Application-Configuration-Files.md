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
| auto [NIC] |  (e.g. eth1)  |  インターフェイス名  |
| iface  [NIC] inet static  |  (e.g. eth1)  |  インターフェイスの定義  静的IPに設定|
| up | - | インターフェース起動後に実行されるコマンド。  |
| down | - |  インターフェース停止前に実行されるコマンド  |
|ip link set [NIC] promisc on| (e.g. eth1) | em1 のプロミスキャスモードを有効にする (ip command)|

# 4. Apache Cassandra
## /etc/cassandra/cassandra.yaml
|  Configuration |  value  |  Description  |
| ---- | ---- | ---- |
| authenticator | PasswordAuthenticator | DSE Advanced Securityにおいて認証のバックエンド。|
| rpc_address | 0.0.0.0 | クライアント接続用のリッスン・アドレス。すべての構成済みインターフェイスをリッスンします。|
| broadcast_rpc_address | localhost | ドライバーやその他のノードにブロードキャストするRPCアドレス。rpc_addressまたはrpc_interfaceが0.0.0.0に設定されている場合、このプロパティを設定する必要があります|

# 5. MongoDB
## /etc/mongod.conf
|  Configuration |  value  |  Description  |
| ---- | ---- | ---- |
| net: | - | net section / 外部からmongoDBへアクセスできるようにネットワークを設定する |
| port: [port number] | 27017 | 27017 for mongod (if not a shard member or a config server member) or mongos instance |
| bindIp: [IP address] | 0.0.0.0 | 全てのIPアドレスをリッスンする　|
| replication: | - | レプリカセットを作成するための設定 |
| replSetName: [replica set name] | rs0 | The name of the replica set that the mongod is part of. All hosts in the replica set must have the same set name. |
| security: | - | セキュリティの設定 |
| authorization: [enabled/disabled] | enabled | A user can access only the database resources and actions for which they have been granted privileges. |

*Reference : https://docs.mongodb.com/manual/reference/configuration-options/#configuration-file*

# 8. Apache Spark
## usr/local/spark/conf/spark-env.sh
|  Configuration |  value  |  Description  |
| ---- | ---- | ---- |


## ~/Work_Spark/KaspaCoreSystem/src/main/resources/application.conf 
## ~/Work_Spark/KaspaCoreSystem/src/main/scala/me/mamotis/kaspacore/jobs/DataStream.scala
# 9. Kaspa Dashboard
## ~/dashboard/docker-compose.yml
## ~/dashboard/KaspaServices/kaspaservices.env
# 10. Stevia
## ~/stevia/resources/values.js