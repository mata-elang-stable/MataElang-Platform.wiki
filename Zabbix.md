[Back to HOME](https://github.com/mata-elang-stable/mataelang-platform/wiki)

We use Zabbix as a monitoring system for Mata Elang. 

We install Zabbix's server and agent based on Zabbix's documentation:
https://www.zabbix.com/download?zabbix=6.0&os_distribution=ubuntu&os_version=18.04_bionic

## Prerequisite

- [x] Ubuntu 18.04.6 LTS installed and updated by `sudo apt update && sudo apt -y upgrade` command.
- [x] [Time Zone and NTP](https://github.com/mata-elang-stable/mataelang-platform/wiki/time-zone-and-ntp) already set.

## Installation Procedure of Each Components

- [A. Zabbix Server](#a-zabbix-server)
  - [Install MariaDB for Zabbix Server](#install-mariadb-for-zabbix-server)
  - [Setup MariaDB](#setup-mariadb)
  - [Install Zabbix Server](#install-zabbix-server)
  - [Setup Zabbix Server](#setup-zabbix-server)
- [b. Zabbix Agent](#b-zabbix-agent)
  - [Install Zabbix Agent](#install-zabbix-agent)
  - [Configure Zabbix Agent](#configure-zabbix-agent)

## A. Zabbix Server

## Install MariaDB for Zabbix Server

**A-1. Prepare the package database for MariaDB 10.6 Installation.**

```
sudo apt -y install software-properties-common dirmngr apt-transport-https
```
```
sudo apt-key adv --fetch-keys 'https://mariadb.org/mariadb_release_signing_key.asc'
```
```
sudo add-apt-repository 'deb [arch=amd64,arm64,ppc64el] https://mirror.poliwangi.ac.id/mariadb/repo/10.6/ubuntu bionic main'
```
```
sudo apt update
```

**A-2. Install MariaDB.**

```
sudo apt -y install mariadb-server
```

## Setup MariaDB

**A-3. Setup MariaDB.**

```
sudo mysql_secure_installation
```
- Configuration
```
Enter current password for root (enter for none): 

Switch to unix_socket authentication [Y/n] Y

Change the root password? [Y/n] Y

New password: <NEW_PASSWORD>

Re-enter new password: <NEW_PASSWORD>

Remove anonymous users? [Y/n] Y

Disallow root login remotely? [Y/n] Y

Remove test database and access to it? [Y/n] Y

Reload privilege tables now? [Y/n] Y

All done!
```

**A-4. Confirm MariaDB is active.**

```
systemctl status mariadb
```

**A-5. Create a database and an account for Zabbix.**

```
mysql -u root -p
```
- Commands
```
MariaDB > CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
MariaDB > CREATE USER zabbix@localhost IDENTIFIED BY '<YOUR_PASSWORD>';
MariaDB > GRANT ALL PRIVILEGES ON zabbix.* TO zabbix@localhost;
MariaDB > FLUSH PRIVILEGES;
MariaDB > exit;
```

## Install Zabbix Server

**A-6. Prepare the package database for Zabbix 6.0 Installation.**

```
mkdir ~/zabbix
```
```
cd ~/zabbix
```
```
wget https://repo.zabbix.com/zabbix/6.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_6.0-1+ubuntu18.04_all.deb
```
```
sudo dpkg -i zabbix-release_6.0-1+ubuntu18.04_all.deb
```
```
sudo apt update
```

**A-7. Install Zabbix Server.**

```
sudo apt -y install zabbix-agent zabbix-server-mysql php-mysql zabbix-frontend-php zabbix-sql-scripts zabbix-apache-conf
```

## Setup Zabbix Server

**A-8. Create tables.**

```
sudo zcat /usr/share/doc/zabbix-sql-scripts/mysql/server.sql.gz | mysql -u zabbix -p'<YOUR_PASSWORD>' zabbix
```

**A-9. Configure "zabbix_server.conf" to set "DB Password".**

```
sudo nano /etc/zabbix/zabbix_server.conf
```
- Configuration
```
# DBPassword=
DBPassword=<YOUR_PASSWORD>
```

**A-10. Configure "apache.conf" to set "timezone".**

```
sudo nano /etc/zabbix/apache.conf
```
- Configuration: Set **"your timezone"**.
```
# php_value date.timezone Europe/Riga
php_value date.timezone Asia/Jakarta
```

**A-11. Start Zabbix Server and check the services are active.**

```
sudo systemctl enable zabbix-server zabbix-agent apache2
```
```
sudo systemctl restart zabbix-server zabbix-agent apache2
```
```
systemctl status zabbix-server zabbix-agent apache2
```

**A-12. Open the following URL in your browser to see Zabbix dashboard.**

- URL: `http://<ZABBIX_SERVER_IP_OR_NAME>/zabbix/`

![Zabbix](https://user-images.githubusercontent.com/11935643/156909972-5ec27eed-4ba9-4b0d-8cc0-4c2e5b029947.png)

**A-13. Continue setup of the following parameters and finish the configuration.**

- Setup Configure DB connection
- Settings

**A-14. Login to Zabbix dashboard.**

- Default login account is "Admin" and its password is "zabbix".
- **DO NOT** forget to change Admin password after the first login.

![Zabbix](https://user-images.githubusercontent.com/11935643/156909904-fc13ea7c-7601-47b3-b90d-4573573ec178.png)


## B. Zabbix Agent

## Install Zabbix Agent

**B-1. Prepare the package database for Zabbix 6.0 Installation.**

```
mkdir ~/zabbix
```
```
cd ~/zabbix
```
```
wget https://repo.zabbix.com/zabbix/6.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_6.0-1+ubuntu18.04_all.deb
```
```
sudo dpkg -i zabbix-release_6.0-1+ubuntu18.04_all.deb
```
```
sudo apt update
```

**B-2. Install Zabbix Agent.**

```
sudo apt -y install zabbix-agent
```

## Configure Zabbix Agent

**B-3. Configure "zabbix_agentd.conf" to specify Zabbix server and agent.**

```
sudo nano /etc/zabbix/zabbix_agentd.conf
```
- Configuration
```
#Server=127.0.0.1
Server=<ZABBIX_SERVER_IP_OR_NAME>

#Hostname=Zabbix server
Hostname=<HOSTNAME_OF_AGENT>
```

**B-4. Start Zabbix Agent and check the service is active.**

```
sudo systemctl enable zabbix-agent
```
```
sudo systemctl restart zabbix-agent
```
```
systemctl status zabbix-agent
```
























## Installing Zabbix's agent
**1. Install the repository**
```
cd ~
mkdir zabbix
```

````
cd ~/zabbix
wget https://repo.zabbix.com/zabbix/6.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_6.0-1+ubuntu18.04_all.deb
sudo dpkg -i zabbix-release_6.0-1+ubuntu18.04_all.deb
sudo apt update
````

**2. Install the agent**
````
sudo apt install Zabbix-agent
````
**3. Change the agent's configuration file and restart the service**
````
nano /etc/zabbix/zabbix_agentd.conf
````
Change the parameters :
| Parameters | Value     |
| ------- | -------------- |
| Server  | IP Address of Zabbix's Server |
| Hostname   | Monitored hostname |

Save the file and restart the agent service.

````
systemctl restart zabbix-agent.service
````

**3. Check the agent's service**
````
systemctl status zabbix-agent.service
````
If everything is OK, you can see the agent's service is running well. 
- Result
````
● zabbix-agent.service - Zabbix Agent
   Loaded: loaded (/lib/systemd/system/zabbix-agent.service; disabled; vendor preset: enabled)
   Active: active (running) since Wed 2022-03-02 20:58:12 WIB; 59s ago
  Process: 32461 ExecStop=/bin/sh -c [ -n "$1" ] && kill -s TERM "$1" -- $MAINPID (code=exited, status=0/SUCCESS)
  Process: 32466 ExecStart=/usr/sbin/zabbix_agentd -c $CONFFILE (code=exited, status=0/SUCCESS)
 Main PID: 32475 (zabbix_agentd)
    Tasks: 6 (limit: 4915)
   CGroup: /system.slice/zabbix-agent.service
           ├─32475 /usr/sbin/zabbix_agentd -c /etc/zabbix/zabbix_agentd.conf
           ├─32476 /usr/sbin/zabbix_agentd: collector [idle 1 sec]
           ├─32477 /usr/sbin/zabbix_agentd: listener #1 [waiting for connection]
           ├─32478 /usr/sbin/zabbix_agentd: listener #2 [waiting for connection]
           ├─32479 /usr/sbin/zabbix_agentd: listener #3 [waiting for connection]
           └─32480 /usr/sbin/zabbix_agentd: active checks #1 [idle 1 sec]

Mar 02 20:58:12 ubuntu04 systemd[1]: Stopped Zabbix Agent.
Mar 02 20:58:12 ubuntu04 systemd[1]: Starting Zabbix Agent...
Mar 02 20:58:12 ubuntu04 systemd[1]: zabbix-agent.service: Supervising process 32475 which is not our child. We'll most likely not notice when it exits.
Mar 02 20:58:12 ubuntu04 systemd[1]: Started Zabbix Agent.

````
## Adding a host to Zabbix
**1. Creating host**

In the left menu, select **Monitoring** --> **Hosts**. Then, in the top right click **Create Host**.

Input the parameters :
| Parameters | Value     |
| ------- | -------------- |
| Hostname   | Monitored hostname |
| Template | **Hosts Group** --> Templates/Operating systems** --> Linux by Zabbix agent |
| Groups  |  **Hosts Group**--> Linux servers|
| Interface | **Add** --> IP address of Monitored host |

And then save your configuration. Wait until Zabbix Server identifies your monitored host. If your configuration is correct, the availability sign will turn green.
