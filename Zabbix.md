[Back to HOME](/mata-elang-stable/mataelang-platform/wiki/home)

**We use Zabbix as a monitoring system for Mata Elang.**

- [Prerequisite](#prerequisite)
- [Setup Zabbix Server](#setup-zabbix-server)
- [Setup Zabbix Agent](#setup-zabbix-agent)
- [Dashboard Web UI](#dashboard-web-ui)
- [Useful Commands](#useful-commands)

![zabbix](https://user-images.githubusercontent.com/11935643/212240776-b1176d5c-6ae5-40e6-af71-3be8b97ed70a.png)


### Example Environment

| Item | Value |
| --- | :---: |
| Zabbix server                | 172.16.2.110 |
| Zabbix agent                 | (Installed on all sensors and servers) |
| Zabbix user / password       | Admin (default password is zabbix) |
| MySQL root user / password   | root (password will be set below) |
| MySQL zabbix user / password | zabbix (password will be set below) |


## Prerequisite

✅ Ubuntu 20.04 LTS installed and updated with the following command.

```console
sudo apt update && sudo apt -y upgrade
```

✅ [Time Zone and NTP](/mata-elang-stable/mataelang-platform/wiki/time-zone-and-ntp) already set.

✅ Docker 20.10 or later installed with the following command.

```console
sudo apt -y install docker.io
```

✅ Docker Compose 2.13 or later installed with the following command.

```console
sudo curl -L "https://github.com/docker/compose/releases/download/v2.13.0/docker-compose-$(uname -s)-$(uname -m)"\
 -o /usr/bin/docker-compose && sudo chmod +x /usr/bin/docker-compose
```


## Setup Zabbix Server

### 1. Download zabbix-asset.

▶️ Clone [Mata-Elang-Stable/zabbix-asset](https://github.com/mata-elang-stable/zabbix-asset.git) from GitHub to your server.

```console
git clone https://github.com/mata-elang-stable/zabbix-asset.git ~/zabbix
```

### 2. Configure Zabbix server.

▶️ Edit `.MYSQL_ROOT_PASSWORD` to change the MySQL root password before initial setup.

```console
nano ~/zabbix/env_vars/.MYSQL_ROOT_PASSWORD
```

▶️ Edit `.MYSQL_PASSWORD` to change the MySQL zabbix password before initial setup.

```console
nano ~/zabbix/env_vars/.MYSQL_PASSWORD
```

### 3. Start Zabbix server.

▶️ Start the Zabbix Server.

```console
sudo docker-compose -f ~/zabbix/docker-compose.yaml up -d
```

✅ Confirm the containers are running.

```console
sudo docker-compose -f ~/zabbix/docker-compose.yaml ps -a
```

<details open><summary>Result</summary>
<p>

```
NAME                              COMMAND                  SERVICE                  STATUS              PORTS
zabbix-db_data_mysql-1            "sh"                     db_data_mysql            exited (0)
zabbix-mysql-server-1             "docker-entrypoint.s…"   mysql-server             running
zabbix-zabbix-server-1            "/usr/bin/tini -- /u…"   zabbix-server            running             0.0.0.0:10051->10051/tcp, :::10051->10051/tcp
zabbix-zabbix-web-nginx-mysql-1   "docker-entrypoint.sh"   zabbix-web-nginx-mysql   running (healthy)   0.0.0.0:80->8080/tcp, :::80->8080/tcp, 0.0.0.0:443->8443/tcp, :::443->8443/tcp
```

</p>
</details>


## Setup Zabbix Agent

### 1. Install Zabbix agent.

▶️ Download the package.

```console
wget -P ~/zabbix https://repo.zabbix.com/zabbix/6.2/ubuntu/pool/main/z/zabbix-release/zabbix-release_6.2-4%2Bubuntu20.04_all.deb
```

▶️ Install the agent service.

```console
sudo dpkg -i ~/zabbix/zabbix-release_6.2-4+ubuntu20.04_all.deb
```

```console
sudo apt update && sudo apt -y install zabbix-agent
```

### 2. Configure Zabbix agent.

▶️ Edit `zabbix_agentd.conf` to configure the agent.

```console
sudo nano /etc/zabbix/zabbix_agentd.conf
```

<details open><summary>Configuration</summary>
<p>

🔑 Set the IP address of the Zabbix servers to `ZABBIX_SERVER_IP_OR_NAME`.

❗ The additional value `172.16.238.0/24`, which was set on `docker-compose.yaml`, is required when the Zabbix server and agent run on the same host.

🔑 Set a hostname you like for the Zabbix agent to `HOSTNAME_OF_AGENT`. It's recommended to name differently for each agent to identify easily.

```config:zabbix_agentd.conf
### Line 117: Set the IP or DNS names of the Zabbix server
#Server=127.0.0.1
Server=<ZABBIX_SERVER_IP_OR_NAME (e.g. 172.16.2.110)>,172.16.238.0/24

### Line 182: Set the hostname of the Zabbix agent.
#Hostname=Zabbix server
Hostname=<HOSTNAME_OF_AGENT (e.g. zabbix)>
```

</p>
</details>

### 3. Start Zabbix agent.

▶️ Enable service auto-start.

```console
sudo systemctl enable zabbix-agent
```

▶️ Restart the agent service.

```console
sudo systemctl restart zabbix-agent
```

✅ Confirm the agent service is active.

```console
systemctl status zabbix-agent
```

<details><summary>Click here to see the result.</summary>
<p>

```
● zabbix-agent.service - Zabbix Agent
     Loaded: loaded (/lib/systemd/system/zabbix-agent.service; enabled; vendor preset: enabled)
     Active: active (running) since Sun 2023-01-01 00:17:15 WIB; 39s ago
```

</p>
</details>


## Dashboard Web UI

▶️ Open the following URL to see the Zabbix Dashboard.

- URL: `http://<ZABBIX_SERVER_IP_OR_NAME (e.g. 172.16.2.110)>/`

🔑 The followings are what you should do for monitoring servers.

1. Change Admin password.
2. Change the time zone of the Admin user.
3. Change the interface (IP address) of the host named "Zabbix server" from 127.0.0.1 to the actual address.
4. Create hosts in configuration menu, as many as you need to monitor. (name, template, group, interface type, and IP address)
5. Configure notifications. (media types, users, and actions)

<details><summary>How to change Admin password and time zone.</summary>
<p>

▶️ Go to [Administartion] -> [Users] -> Select "Admin" -> Change "Password" and "Time zone" -> [Update].

![admin](https://user-images.githubusercontent.com/11935643/212294844-187a0c51-7e10-47c8-bf25-4159e0117bad.png)

</p>
</details>

<details><summary>How to create a host.</summary>
<p>

▶️ Go to [Configuration] -> [Hosts] -> [Create Host].

| Item | Value |
| --- | --- |
| Host name  | Monitored hostname |
| Templates  | [Select] -> `Templates/Operating systems` -> `Linux by Zabbix agent` |
| Groups     |  [Select] -> `Linux servers` |
| Interfaces | [Add] -> `Agent` -> IP address of Monitored host |

- And then save your configuration.
- Wait until Zabbix Server identifies your monitored host.
- If your configuration is correct, the availability sign will turn green.

</p>
</details>


<details><summary>How to add an email notification.</summary>
<p>

▶️ Go to [Administration] -> [Media types] and select `Email`.

  1. Configure `Email` settings.
  2. Test the settings.

▶️ Go to [Administration] -> [Users] and select `Admin`.

  1. Attach [Media (Email)] to `Admin`.
  2. Set an email address to [Send to].

▶️ Go to [Configuration] -> [Actions] -> [Trigger actions] -> [Create action].

  1. Attach `Admin (Zabbix Administrator)` to [Send to users].

</p>
</details>


<details><summary>Click to view screen image</summary>
<p>

![Zabbix](https://user-images.githubusercontent.com/11935643/210158207-fde7067f-a945-465b-8e85-87b3b5177eb4.png)

</p>
</details>


## Useful Commands

<details><summary>Click to show commands</summary>
<p>

### Service Commands

✅ Show service status

```console
sudo docker-compose -f ~/zabbix/docker-compose.yaml ps -a
```

<details open><summary>Result</summary>
<p>

```
NAME                              COMMAND                  SERVICE                  STATUS              PORTS
zabbix-db_data_mysql-1            "sh"                     db_data_mysql            exited (0)
zabbix-mysql-server-1             "docker-entrypoint.s…"   mysql-server             running
zabbix-zabbix-server-1            "/usr/bin/tini -- /u…"   zabbix-server            running             0.0.0.0:10051->10051/tcp, :::10051->10051/tcp
zabbix-zabbix-web-nginx-mysql-1   "docker-entrypoint.sh"   zabbix-web-nginx-mysql   running (healthy)   0.0.0.0:80->8080/tcp, :::80->8080/tcp, 0.0.0.0:443->8443/tcp, :::443->8443/tcp
```

</p>
</details>

✅ Start services

```console
sudo docker-compose -f ~/zabbix/docker-compose.yaml up -d
```

✅ Stop services (and remove containers)

```console
sudo docker-compose -f ~/zabbix/docker-compose.yaml down
```

✅ Stop services (and keep containers)

```console
sudo docker-compose -f ~/zabbix/docker-compose.yaml stop
```

✅ Restart services

```console
sudo docker-compose -f ~/zabbix/docker-compose.yaml restart
```

### Agent Commands

✅ Show agent status

```console
systemctl status zabbix-agent
```

<details open><summary>Result</summary>
<p>

```
● zabbix-agent.service - Zabbix Agent
     Loaded: loaded (/lib/systemd/system/zabbix-agent.service; enabled; vendor preset: enabled)
     Active: active (running) since Sun 2023-01-01 00:17:15 WIB; 39s ago
```

</p>
</details>

✅ Start agent

```console
sudo systemctl start zabbix-agent
```

✅ Stop agent

```console
sudo systemctl stop zabbix-agent
```

✅ Restart agent

```console
sudo systemctl restart zabbix-agent
```

### Maintenance Commands

✅ Login to MySQL

```console
sudo docker-compose -f ~/zabbix/docker-compose.yaml exec mysql-server mysql -u zabbix -p
```
```console
sudo docker-compose -f ~/zabbix/docker-compose.yaml exec mysql-server mysql -u root -p
```

✅ Clean up the Zabbix server installation including MySQL database.

```console
sudo docker ps -a
sudo docker images -a
sudo docker network ls
sudo docker volume ls
sudo docker system prune -a
sudo docker volume prune
sudo rm -rf ~/zabbix/zbx_env
```

### Configuration Commands

✅ Show environment variables

```console
sudo docker inspect --format='{{range .Config.Env}}{{println .}}{{end}}' zabbix-zabbix-server-1
```
```console
sudo docker inspect --format='{{range .Config.Env}}{{println .}}{{end}}' zabbix-zabbix-web-nginx-mysql-1
```
```console
sudo docker inspect --format='{{range .Config.Env}}{{println .}}{{end}}' zabbix-mysql-server-1
```

### Log Commands

✅ Show Zabbix Server log

```console
sudo docker-compose -f ~/zabbix/docker-compose.yaml logs zabbix-server
```
```console
sudo docker-compose -f ~/zabbix/docker-compose.yaml logs zabbix-web-nginx-mysql
```
```console
sudo docker-compose -f ~/zabbix/docker-compose.yaml logs mysql-server
```

✅ Show Zabbix Agent log

```console
cat /var/log/zabbix/zabbix_agentd.log
```

### Version Commands

✅ Show Zabbix Server version

```console
sudo docker-compose -f ~/zabbix/docker-compose.yaml exec zabbix-server zabbix_server -V
```

✅ Show nginx version

```console
sudo docker-compose -f ~/zabbix/docker-compose.yaml exec zabbix-web-nginx-mysql nginx -v
```

✅ Show MySQL version

```console
sudo docker-compose -f ~/zabbix/docker-compose.yaml exec mysql-server mysql --version
```

✅ Show Zabbix Agent version

```console
zabbix_agentd --version
```

✅ Show Docker version

```console
sudo docker version
```

✅ Show Docker Compose version

```console
docker-compose version
```

✅ Show OS version

```console
cat /etc/os-release
```

</p>
</details>

## 

[Back to HOME](/mata-elang-stable/mataelang-platform/wiki/home)
