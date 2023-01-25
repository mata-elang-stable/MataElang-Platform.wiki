# Installation Guide ‐ Mata Elang Platform

## Overview
Mata Elang is the evolution of the Mata Garuda Internet Monitoring Project for Indonesia. This project was initialized as a private repository in 2018 by  LabJarkomC307 - Politeknik Elektronika Negeri Surabaya. Currently, Mata Elang becomes one of collaboration research between PENS, Universitas Indonesia and BRIN (Badan Riset dan Inovasi Nasional).

This project is based on the article :
Saputra, F.A.; Salman, M.; Hasim, J.A.N.; Nadhori, I.U.; Ramli, K. The Next-Generation NIDS Platform: Cloud-Based Snort NIDS Using Containers and Big Data. Big Data Cogn. Comput. 2022, 6, 19. https://doi.org/10.3390/bdcc6010019

![Mata Elang](https://user-images.githubusercontent.com/11935643/214498807-0b07f8a2-5cb8-406f-8e85-4bcb7a6e3d7f.png)


## Installation

Here, as an example, we will show you how to set up the Mata Elang Platform.

#### All Servers

1. [Time Zone and NTP 1.1](/mata-elang-stable/mataelang-platform/wiki/1.-Time-Zone-and-NTP-_1.1)

#### Sensor

2. [Snort 1.1](/mata-elang-stable/mataelang-platform/wiki/2.-snort-_1.1)

#### Defense Center

3. [Mosquitto 1.1](/mata-elang-stable/mataelang-platform/wiki/3.-mosquitto-_1.1)
4. [Hadoop 1.1](/mata-elang-stable/mataelang-platform/wiki/4.-hadoop-_1.1)
5. [Kafka 1.1](/mata-elang-stable/mataelang-platform/wiki/5.-kafka-_1.1)
6. [Spark 1.1](/mata-elang-stable/mataElang-platform/wiki/6.-Spark-&-Kaspacore-_1.1)
7. [OpenSearch 1.1](/mata-elang-stable/mataElang-platform/wiki/7.-OpenSearch-_1.1)
8. [Zabbix 1.1](/mata-elang-stable/mataelang-platform/wiki/8.-zabbix-_1.1)

## Configurations

- [Configurations 1.1](/mata-elang-stable/mataelang-platform/wiki/Configurations_1.1)

## Others

- [Operation Procedures 1.1](/mata-elang-stable/mataelang-platform/wiki/operation-procedures_1.1)
<!-- - [Troubleshooting](/mata-elang-stable/mataelang-platform/wiki/troubleshooting) -->

## IP Addresses assignments in this wiki

| Service | IP Address |
| --- | :---: |
| Snort             | 172.16.2.10 (Defense center side) <br /> 0.0.0.0 (Monitored network side) |
| Mosquitto         | 172.16.2.30  |
| Kafka             | 172.16.2.40  |
| Spark<br />Hadoop | 172.16.2.50  |
| OpenSearch        | 172.16.2.60  |
| Zabbix            | 172.16.2.110 |