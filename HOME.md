# Installation Guide ‐ Mata Elang Platform v1.0

## Overview
Mata Elang is the evolution of the Mata Garuda Internet Monitoring Project for Indonesia. This project was initialized as a private repository in 2018 by  LabJarkomC307 - Politeknik Elektronika Negeri Surabaya. Currently, Mata Elang becomes one of collaboration research between PENS, Universitas Indonesia and BPPT.

![R D](https://user-images.githubusercontent.com/11935643/147902302-3ad2dc36-861f-4a9a-b841-c268e48f578a.png)

## Installation Process

Here, as an example, we will show you how to set up the Mata Elang Platform.

#### All Servers

1. [Time Zone and NTP](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/1.-time-zone-and-ntp) 

#### Sensor

2. [Snort](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/2.-snort)

#### Defense Center

3. [Mosquitto](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/3.-mosquitto)
4. [Cassandra](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/4.-cassandra)
5. [MongoDB](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/5.-mongodb)
6. [Hadoop](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/6.-hadoop)
7. [Kafka](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/7.-kafka)
8. [Spark & KaspaCore](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/8.-spark-&-kaspacore)
9. [Kaspa Dashboard](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/9.-kaspa-dashboard)
10. [Stevia](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/10.-stevia)

## Others

・ If you want to change the configuration of the server, see [Configuration Guides](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/Configuration-Guides)

・ [Description of the Application Configuration Files](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/Detailed-Description-of-the-Application-Configuration-Files)

[・ Operation Guides of Mata Elang](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/Operation-Guides-of-Mata-Elang)

[・ Dealing with Errors](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/Dealing-with-Errors)
## Assumed IP Address Assignment

| Service | IP Address     |
| ------- | -------------- |
| MQ      | 172.16.2.30/24 |
| Kafka   | 172.16.2.40/24 |
| Spark<br />Hadoop | 172.16.2.50/24 |
| (n/a) | 172.16.2.60/24 |
| Cassandra | 172.16.2.70/24 |
| MongoDB  | 172.16.2.80/24 |
| Kaspa   | 172.16.2.100/24 |
| Stevia  | 172.16.2.105/24 |
| ELK  | 172.16.2.110/24 |
| Snort | 172.16.1.8/24 <br> 172.16.2.24/24 |
