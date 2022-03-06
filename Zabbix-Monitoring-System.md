[Back to HOME](https://github.com/mata-elang-stable/mataelang-platform/wiki)

We use Zabbix as a monitoring system for Mata Elang. 

## Prerequisite

- [x] Ubuntu 18.04.6 LTS installed and updated by `sudo apt update && sudo apt -y upgrade` command.
- [x] [Time Zone and NTP](https://github.com/mata-elang-stable/mataelang-platform/wiki/time-zone-and-ntp) already set.

## Installing Zabbix's server

We install Zabbix's server and Zabbix's agent installation based on Zabbix'documentation :
https://www.zabbix.com/download?zabbix=6.0&os_distribution=ubuntu&os_version=18.04_bionic

**1. Install MariaDB 10.6.**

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
```
sudo apt -y install mariadb-server
```

**2. Configure MariaDB.**

```
sudo mysql_secure_installation
```
```
systemctl status mariadb
```
```
mysql -u root -p
```
```
MariaDB > CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
MariaDB > CREATE USER zabbix@localhost IDENTIFIED BY '<YOUR PASSWORD>';
MariaDB > GRANT ALL PRIVILEGES ON zabbix.* TO zabbix@localhost;
MariaDB > FLUSH PRIVILEGES;
MariaDB > exit;
```

**1. Install the repository**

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

```
sudo apt -y install zabbix-agent zabbix-server-mysql php-mysql zabbix-frontend-php zabbix-sql-scripts zabbix-apache-conf
```
```
sudo zcat /usr/share/doc/zabbix-sql-scripts/mysql/server.sql.gz | mysql -u zabbix -p'<YOUR PASSWORD>' zabbix
```

```
sudo nano /etc/zabbix/zabbix_server.conf
```
- Configurations: Set **"your password"**.
```
# DBPassword=
DBPassword=<YOUR PASSWORD>
```

```
sudo nano /etc/zabbix/apache.conf
```
- Configurations: Set **"your timezone"**.
```
# php_value date.timezone Europe/Riga
php_value date.timezone Asia/Jakarta
```

```
sudo systemctl enable zabbix-server zabbix-agent apache2
```
```
sudo systemctl restart zabbix-server
```
```
systemctl status zabbix-server
```


**2. Install the server**

```
**TRY:** sudo apt install -y mariadb-server
sudo apt -y install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent
```
or
```
**TRY:**sudo apt -y install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent mysql-server
```

```
systemctl status mysql
```

**2. Set your new password**
```
sudo mysql_secure_installation
```

```
Securing the MySQL server deployment.
Connecting to MySQL using a blank password.
The 'validate_password' plugin is installed on the server.
The subsequent steps will run with the existing configuration
of the plugin.
```

| Question | value |
|:--:|:--:|
|Please set the password for root here.| [New password] |
|Re-enter new password:| [New password] |
|Estimated strength of the password: 25 <br> Do you wish to continue with the password provided?<br> (Press y/Y for Yes, any other key for No)|  y |
|By default, a MySQL installation has an anonymous user, allowing anyone to log into MySQL without having to have a user account created for them. This is intended only for testing, and to make the installation go a bit smoother. You should remove them before moving into a production environment. Remove anonymous users? (Press y/Y for Yes, any other key for No) | y |
| Success. Normally, root should only be allowed to connect from 'localhost'. This ensures that someone cannot guess at the root password from the network. Disallow root login remotely? (Press y/Y for Yes, any other key for No) | y |
| Success. By default, MySQL comes with a database named 'test' that anyone can access. This is also intended only for testing, and should be removed before moving into a production environment. Remove test database and access to it? (Press y/Y for Yes, any other key for No) | y |
| Dropping test database... Success. Removing privileges on test database... Success. Reloading the privilege tables will ensure that all changes made so far will take effect immediately. Reload privilege tables now? (Press y/Y for Yes, any other key for No)| y |

```
Success.
All done!
```

**4. Login with your password**
```
sudo mysql -uroot -p
mysql> create database zabbix character set utf8mb4 collate utf8mb4_bin;
mysql> create user zabbix@localhost identified by 'password';
mysql> grant all privileges on zabbix.* to zabbix@localhost;
mysql> quit;
```

**5. Set user 'zabbix' with your new password**
```
 zcat /usr/share/doc/zabbix-sql-scripts/mysql/server.sql.gz | mysql -uzabbix -p zabbix
```

```
mysql -uzabbix -p
mysql> use zabbix
mysql> show tables;
mysql> quit
```
**6. Edit file /etc/zabbix/zabbix_server.conf**
```
DBPassword=[password of user 'zabbix']
```

**7.Start Zabbix server and agent processes and make it start at system boot.**
```
sudo systemctl restart zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent apache2
```

**8.Configure Zabbix frontend**
Connect to your newly installed Zabbix frontend
```
 http://server_ip_or_name/zabbix 
```

After installing Zabbix's Server, you may check your installation by logging in to your Zabbix at https://IP_Address_of_ Zabbix_Server.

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
