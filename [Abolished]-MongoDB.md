[Back to HOME](https://github.com/mata-elang-stable/mataelang-platform/wiki)

- [Prerequisite](#prerequisite)
- [Install MongoDB](#install-mongodb)
- [Start MongoDB](#start-mongodb)
- [Configure MongoDB](#configure-mongodb)
- [Prepare New User Account](#prepare-new-user-account)
- [Useful Commands](#useful-commands)

![MongoDB](https://user-images.githubusercontent.com/11935643/147570693-5a4e1a7c-6eba-4ab6-aa48-bfc3e84073f8.png)

## Prerequisite

- [x] Ubuntu 18.04.6 LTS installed and updated by `sudo apt update && sudo apt -y upgrade` command.
- [x] [Time Zone and NTP](https://github.com/mata-elang-stable/mataelang-platform/wiki/1.-time-zone-and-ntp) already set.

## Install MongoDB

*Reference: [Install MongoDB Community Edition on Ubuntu](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/)*

**1. Prepare the package database for installation.**

```
wget -qO - https://www.mongodb.org/static/pgp/server-4.2.asc | sudo apt-key add -
```
```
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.2.list
```
```
sudo apt update
```

**2. Install MongoDB.**

```
sudo apt -y install mongodb-org
```

**3. To prevent unintended upgrades, pin the package at the currently installed version as below.**

```
echo "mongodb-org hold" | sudo dpkg --set-selections
echo "mongodb-org-server hold" | sudo dpkg --set-selections
echo "mongodb-org-shell hold" | sudo dpkg --set-selections
echo "mongodb-org-mongos hold" | sudo dpkg --set-selections
echo "mongodb-org-tools hold" | sudo dpkg --set-selections
```

- If you want to see the list of hole packages, use `dpkg --get-selections | grep hold` command.

## Start MongoDB

**4. Enable auto-startup of Mongo service.**

```
sudo systemctl enable mongod
```

**5. Start Mongo service and confirm that the service is active.**

```
sudo systemctl start mongod
```
```
systemctl status mongod
```

**6. Check version.**

```
mongo -version
```
- Result
```
MongoDB shell version v4.2.17
```

## Configure MongoDB

**7. Edit "mongod.conf" to configure IP binding and replication.**

```
sudo nano /etc/mongod.conf
```
- Configuration
```
# network interfaces
net:
  port: 27017
  bindIp: 0.0.0.0

#replication:
replication:
  replSetName: rs0
```

**8. Restart service and confirm that the service is active again.**

```
sudo systemctl restart mongod
```
```
systemctl status mongod
```

## Prepare New User Account

**9. Create a user account using the following command.**

```
mongo
```
- Commands
```
> rs.initiate()
> use admin
> db.createUser({user: "<user>", pwd: "<password>", roles: ["root"]})
> db.getUsers()
> exit
```

**10. Edit "mongod.conf" to enable authentication.**

```
sudo nano /etc/mongod.conf
```
- Configuration
```
#security:
security:
  authorization: enabled
```

**11. Restart service and confirm that the service is active again.**

```
sudo systemctl restart mongod
```
```
systemctl status mongod
```

**12. Check user authentication.**

```
mongo -u <user> -p <password>
```
- Result
```
MongoDB shell version v4.2.17
connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("6ebd89f0-fad7-4a45-b378-19c0aa4b61b7") }
MongoDB server version: 4.2.17
```

## Useful Commands

- Show version: `mongo -version`

## 
