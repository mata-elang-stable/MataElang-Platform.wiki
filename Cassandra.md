[Back to HOME](https://github.com/mata-elang-stable/mataelang-platform/wiki)

- [Prerequisite](#prerequisite)
- [Install Java](#install-java)
- [Install Cassandra](#install-cassandra)
- [Start Cassandra](#start-cassandra)
- [Configure Cassandra](#configure-cassandra)
- [Prepare New User Account](#prepare-new-user-account)
- [Prepare New Tables](#prepare-new-tables)
- [Useful Commands](#useful-commands)

![Cassandra](https://user-images.githubusercontent.com/11935643/147622311-74b7384b-c78c-44f7-8ca5-be65c6ce7cac.png)

## Prerequisite

- [x] Ubuntu 18.04.6 LTS installed and updated by `sudo apt update && sudo apt -y upgrade` command.
- [x] [Time Zone and NTP](https://github.com/mata-elang-stable/mataelang-platform/wiki/time-zone-and-ntp) already set.
- [x] GnuPG is installed by `sudo apt -y install gnupg` command.

## Install Java

**1. Install Java JDK and check its version.**

```
sudo apt -y install openjdk-8-jdk
```
```
java -version
```
- Result
```
openjdk version "1.8.0_312"
```

## Install Cassandra

*Reference: [Installing Cassandra](https://cassandra.apache.org/doc/latest/getting_started/installing.html)*

**2. Prepare the package database for installation.**

```
cd ~
git clone https://github.com/Mata-Elang-Stable/MataElang-Cassandra.git
cd MataElang-Cassandra
```

```
curl https://www.apache.org/dist/cassandra/KEYS | sudo apt-key add -
```
```
echo "deb http://downloads.apache.org/dist/cassandra/debian 311x main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list
```
```
sudo apt update
```

- If the error **"The following signatures couldn't be verified because the public key is not available: NO_PUBKEY 5E85B9AE0B84C041"** occurs, download the key in another way as below. Don't forget to set the same Key-ID as shown in the error message like 5E85B9AE0B84C041.
```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-key 5E85B9AE0B84C041
sudo apt update
```

**3. Install Cassandra.**

```
sudo apt -y install cassandra
```

## Start Cassandra

**4. Start Cassandra service and confirm that the service is active.**

```
sudo systemctl start cassandra
```
```
systemctl status cassandra
```

**5. Check version.**

```
nodetool version
```
- Result
```
ReleaseVersion: 3.11.12
```

**6. Check status.**

```
nodetool status
```
- Result
```
Datacenter: datacenter1
=======================
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address    Load       Tokens       Owns (effective)  Host ID                               Rack
UN  127.0.0.1  1.2 MiB    256          100.0%            d00990db-7cf4-448d-a739-5581005a8b3a  rack1
```

## Configure Cassandra

**7. Edit "cassandra.yaml" to configure authentication and IP binding.**

```
sudo nano /etc/cassandra/cassandra.yaml
```
- Configuration
```
#authenticator: AllowAllAuthenticator
authenticator: PasswordAuthenticator
...
#rpc_address: localhost
rpc_address: 0.0.0.0
...
#broadcast_rpc_address: 1.2.3.4
broadcast_rpc_address: localhost
```

**8. Restart service and confirm that the service is active again.**

```
sudo systemctl restart cassandra
```
```
systemctl status cassandra
```

## Prepare New User Account

**9. Create a new user account.**

```
cqlsh -u cassandra -p cassandra
```
- Commands
```
cqlsh> CREATE USER <user> WITH PASSWORD '<password>' SUPERUSER;
cqlsh> exit
```

**10. Check user authentication.**

```
cqlsh -u <user> -p <password>
```
- Result
```
Connected to Test Cluster at 127.0.0.1:9042.
[cqlsh 5.0.1 | Cassandra 3.11.11 | CQL spec 3.4.4 | Native protocol v4]
Use HELP for help.
```

## Prepare New Tables

**11. Download the file "cassandraQueryScript.cql".**

```
mkdir ~/cassandra
```
```
cd ~/cassandra
```
```
wget https://raw.githubusercontent.com/Mata-Elang-Stable/MataElang-Cassandra/main/cassandraQueryScript.cql
```

**12. Create tables and register Kaspa admin user.**

```
cqlsh -u <user> -p <password>
```

- Kaspa admin user will be set in kaspaclient.env of [Kaspa Dashboard](https://github.com/mata-elang-stable/mataelang-platform/wiki/9.-kaspa-dashboard). 
- Do not change the value of 'password_hash'

```
cqlsh> source 'cassandraQueryScript.cql'
cqlsh> use kaspa;
cqlsh> INSERT INTO user (username, company, email, first_name, group, last_name, password_hash, time_joined) VALUES ('admin', 'kaspa', 'admin@kaspa.com', 'firstname', 'group', 'lastname', '$6$rounds=656000$aS2RFKm/fkVcHWi1$QaltqzL92qlShWP9hG2vWIHZ1qCzRnIXApavcCBvaewGQGZArBNvQRazfMabJonZaXzmwMwuodGFYAV3h5Pzw0', toTimeStamp(now()));
cqlsh> exit
```

## Useful Commands

- Show version: `nodetool version`
- Show status: `nodetool status`

##

[Next Step >>](https://github.com/mata-elang-stable/mataelang-platform/wiki/hadoop)
