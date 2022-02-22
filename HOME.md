# Installation Guide ‐ Mata Elang Platform

## Overview
Mata Elang is the evolution of the Mata Garuda Internet Monitoring Project for Indonesia. This project was initialized as a private repository in 2018 by  LabJarkomC307 - Politeknik Elektronika Negeri Surabaya. Currently, Mata Elang becomes one of collaboration research between PENS, Universitas Indonesia and BRIN (Badan Riset dan Inovasi Nasional).

![R D](https://user-images.githubusercontent.com/89955708/151763682-5fbcc189-f2ff-4e2a-b1dc-127e90d30e18.png)

## Installation

Here, as an example, we will show you how to set up the Mata Elang Platform.

#### All Servers

1. [Time Zone and NTP](https://github.com/mata-elang-stable/mataelang-platform/wiki/1.-time-zone-and-ntp) 

#### Sensor

2. [Snort](https://github.com/mata-elang-stable/mataelang-platform/wiki/2.-snort)

#### Defense Center

3. [Mosquitto](https://github.com/mata-elang-stable/mataelang-platform/wiki/3.-mosquitto)
4. [Cassandra](https://github.com/mata-elang-stable/mataelang-platform/wiki/4.-cassandra)
5. [MongoDB](https://github.com/mata-elang-stable/mataelang-platform/wiki/5.-mongodb)
6. [Hadoop](https://github.com/mata-elang-stable/mataelang-platform/wiki/6.-hadoop)
7. [Kafka](https://github.com/mata-elang-stable/mataelang-platform/wiki/7.-kafka)
8. [Spark & KaspaCore](https://github.com/mata-elang-stable/mataelang-platform/wiki/8.-spark-&-kaspacore)
9. [Kaspa Dashboard](https://github.com/mata-elang-stable/mataelang-platform/wiki/9.-kaspa-dashboard)
10. [Stevia](https://github.com/mata-elang-stable/mataelang-platform/wiki/10.-stevia)

## Configurations

- [Configurations](https://github.com/mata-elang-stable/mataelang-platform/wiki/configurations)

## Others

- [Operation Procedures](https://github.com/mata-elang-stable/mataelang-platform/wiki/operation-procedures)
- [Communication Test](https://github.com/mata-elang-stable/mataelang-platform/wiki/Communication-Test)
- [Errors and Solutions](https://github.com/mata-elang-stable/mataelang-platform/wiki/errors-and-solutions)

## Assumed IP Address Assignment in this wiki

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
| Snort | 172.16.2.24/24 <br> 0.0.0.0/0 as promiscuous mode |
