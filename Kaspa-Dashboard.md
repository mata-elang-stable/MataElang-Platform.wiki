[Back to HOME](https://github.com/mata-elang-stable/mataelang-platform/wiki)

- [Prerequisite](#prerequisite)
- [Install Kaspa Dashboard](#install-kaspa-dashboard)
- [Configure Kaspa Dashboard](#configure-kaspa-dashboard)
- [Start Kaspa Dashboard](#start-kaspa-dashboard)
- [Registration of Sensor Data](#registration-of-sensor-data)

![Dashboard](https://user-images.githubusercontent.com/11935643/147280316-fff2c83b-3fea-449e-8a90-616779c6ff42.png)

## Prerequisite

- [x] Ubuntu 18.04.6 LTS installed and updated by `sudo apt update && sudo apt -y upgrade` command.
- [x] [Time Zone and NTP](https://github.com/mata-elang-stable/mataelang-platform/wiki/time-zone-and-ntp) already set.
- [x] [Docker 20.10.11 or later](https://docs.docker.com/engine/install/ubuntu/) installed and ready.
- [x] Docker Compose 1.17.1 or later installed by `sudo apt -y install docker-compose` command.

## Install Kaspa Dashboard

**1. Make clone of [Mata-Elang-Stable/KaspaDashboard](https://github.com/Mata-Elang-Stable/kaspadashboard.git) from GitHub.**

```
git clone --recursive https://github.com/Mata-Elang-Stable/KaspaDashboard.git
```

## Configure Kaspa Dashboard

**2. Edit "kaspaservices.env" file of KaspaServices.**

```
nano ~/KaspaDashboard/KaspaServices/kaspaservices.env
```
- Configuration
```
CASSANDRA_USERNAME=<Cassandra User>
CASSANDRA_PASSWORD=<Cassandra Password>
CASSANDRA_CLUSTER_HOST=<Cassandra Server (e.g. 172.16.2.70)>
```

## Start Kaspa Dashboard

**3. Start Kaspa Dashboard and confirm that the service is up.**

```
cd ~/KaspaDashboard
```
```
sudo docker-compose up -d
```
```
sudo docker-compose ps
```
- Result
```
    Name                Command           State                    Ports
------------------------------------------------------------------------------------------
kaspaclient     python kaspaclient.py     Up      0.0.0.0:8800->5000/tcp,:::8800->5000/tcp
kaspaservices   python kaspaservices.py   Up      5000/tcp
```

**4. Open the following URL in your browser, "Sign up" to create a new account and "Sign in" to see the dashboard.**

- URL: `http://<Kaspa Dashboard (e.g. 172.16.2.100)>:8800/login`
- The **"company"** on the user registration page must match the company when the sensor was installed.

![Kaspa](https://user-images.githubusercontent.com/11935643/153911353-f2801dcf-e7e7-4bfe-83b9-5f42f2b6e13d.png)

## Registration of Sensor Data

- **IMPORTANT: This operation is done on Cassandra server.**

**5. Add the sensor data to Cassandra using the following command.**

```
cqlsh -u <Cassandra User> -p <Cassandra Password>
```

- The **"company"** in the cqlsh command statement must match the company when the sensor was installed.
- The following statement is a sample. Please configure it according to your own environment.

```
cqlsh> use kaspa;
cqlsh> INSERT INTO sensor (company, device_id, device_name, hostname, ip_address, location, protected_subnet) VALUES ('kaspa', 'sensor_001', 'sensor_name', 'hostname', '172.16.1.101', 'location', '172.16.0.0/16');
cqlsh> exit
```

##

[Next Step >>](https://github.com/mata-elang-stable/mataelang-platform/wiki/stevia)
