## Ubuntu 

```
cat /etc/os-release
```
```
NAME="Ubuntu"
VERSION="20.04.x LTS (Focal Fossa)"
```

## NTP Server (Optional)
```
ntpd --version
```
```
ntpd 4.2.8p12@1.3728-o (1)
```

- Download url:

```
http://www.eecis.udel.edu/~ntp/ntp_spool/ntp4/ntp-4.2/ntp-4.2.8p12.tar.gz
```

## Docker

<details><summary>Click here if you want to check your docker installation.</summary>

<br>

```
sudo docker run hello-world
```

<details open><summary>Result</summary>

```
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
2db2****123e: Pull complete
Digest: sha256:53f1*****f3f0
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.
```
</details>
</details>


## Snort

```
cat /etc/os-release
```
```
NAME="Ubuntu"
VERSION="20.04.x LTS (Focal Fossa)"
```

```
ip a
```
<details open><summary>Result</summary>

```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: eth1: <BROADCAST,MULTICAST,PROMISC,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 06:**:**:**:**:75 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::42b:****:****:de75/64 scope link
       valid_lft forever preferred_lft forever
3: eth2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 06:**:**:**:**:95 brd ff:ff:ff:ff:ff:ff
    inet 172.16.2.10/24 brd 172.16.2.255 scope global dynamic eth2
       valid_lft forever preferred_lft forever
    inet6 fe80::42b:****:****:4295/64 scope link
       valid_lft forever preferred_lft forever
```
</details>

```
sudo docker version
```
```
Server:
 Engine:
  Version:          20.10.12
```

```
sudo docker run hello-world
```
```
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
2db2****123e: Pull complete
Digest: sha256:53f1*****f3f0
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.
```

```
docker-compose -v
```
```
Docker Compose version v2.13.0
```

```
sudo docker-compose ps -a
```
```
NAME                    COMMAND                  SERVICE             STATUS              PORTS
sensor-snort-1          "/usr/local/bin/star…"   snort               running
sensor-snort-parser-1   "/app/me-snor3-parse…"   snort-parser        running
```
