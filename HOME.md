# Installation Guide ‐ Mata Elang Platform

## Overview
Mata Elang is the evolution of the Mata Garuda Internet Monitoring Project for Indonesia. This project was initialized as a private repository in 2018 by  LabJarkomC307 - Politeknik Elektronika Negeri Surabaya. Currently, Mata Elang becomes one of collaboration research between PENS, Universitas Indonesia and BRIN (Badan Riset dan Inovasi Nasional).

This project is based on the article :
Saputra, F.A.; Salman, M.; Hasim, J.A.N.; Nadhori, I.U.; Ramli, K. The Next-Generation NIDS Platform: Cloud-Based Snort NIDS Using Containers and Big Data. Big Data Cogn. Comput. 2022, 6, 19. https://doi.org/10.3390/bdcc6010019

![Mata Elang](https://user-images.githubusercontent.com/11935643/156874133-a4cc472b-75ce-4cce-ba4a-d849cc547296.png)

## Installation

Here, as an example, we will show you how to set up the Mata Elang Platform.

#### All Servers

1. [Time Zone and NTP](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/time-zone-and-ntp) 

#### Defense Center

2. [Mosquitto](https://github.com/mata-elang-stable/mataelang-platform/wiki/mosquitto)

#### Sensor

3. [Snort](https://github.com/mata-elang-stable/mataelang-platform/wiki/snort)

#### Defense Center

4. [Cassandra](https://github.com/mata-elang-stable/mataelang-platform/wiki/cassandra)
5. [Hadoop](https://github.com/mata-elang-stable/mataelang-platform/wiki/hadoop)
6. [Kafka](https://github.com/mata-elang-stable/mataelang-platform/wiki/kafka)
7. [Spark & KaspaCore](https://github.com/mata-elang-stable/mataelang-platform/wiki/spark-&-kaspacore)
8. [ELK Dashboard](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/8.-Dashboard)
9. [Zabbix Service Monitoring System](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/9.-Zabbix-:-Service-Monitoring-System)

## Configurations

- [Configurations](https://github.com/mata-elang-stable/mataelang-platform/wiki/configurations)

## Others

- [Operation Procedures](https://github.com/mata-elang-stable/mataelang-platform/wiki/operation-procedures)
- [Communication Test](https://github.com/mata-elang-stable/mataelang-platform/wiki/Communication-Test)
- [Errors and Solutions](https://github.com/mata-elang-stable/mataelang-platform/wiki/errors-and-solutions)

## IP Addresses assignments in this wiki

| Service | IP Address     |
| ------- | -------------- |
| MQ      | 172.16.2.30/24 |
| Kafka   | 172.16.2.40/24 |
| Spark<br />Hadoop | 172.16.2.50/24 |
| Cassandra | 172.16.2.70/24 |
| Kaspa   | 172.16.2.100/24 |
| ELK  | 172.16.2.110/24 |
| Zabbix | 172.16.2.110/24 |
| Snort | 172.16.2.24/24 <br> 0.0.0.0/0 as promiscuous mode |
