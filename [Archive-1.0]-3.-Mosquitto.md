[Back to HOME](/mata-elang-stable/mataelang-platform/wiki/%5barchive-1.0%5d-0.-home)

- [Prerequisite](#prerequisite)
- [Install Mosquitto](#install-mosquitto)
- [Start Mosquitto](#start-mosquitto)
- [Useful Commands](#useful-commands)

![mqtt](https://user-images.githubusercontent.com/11935643/147902118-1b4afc7f-5961-44f3-96a2-c50d9ade2eac.png)

## Prerequisite

- [x] Ubuntu 18.04.6 LTS installed and updated by `sudo apt update && sudo apt -y upgrade` command.
- [x] [Time Zone and NTP](/mata-elang-stable/mataelang-platform/wiki/%5barchive-1.0%5d-1.-time-zone-and-ntp) already set.

## Install Mosquitto

*Referense : https://mosquitto.org/download/*

**1. Install Mosquitto.**

```
sudo apt -y install mosquitto mosquitto-clients
```

## Start Mosquitto

**2. Start Mosquitto and confirm the service is active.**

```
sudo systemctl enable mosquitto
```
```
sudo systemctl start mosquitto
```
```
systemctl status mosquitto
```

**3. (optional) You can check received messages by "mosquitto_sub" command if MQTT broker can get messages.**

```
mosquitto_sub -h localhost -t snoqttv5 -v
```

## Useful Commands

- Show version: `mosquitto -h`

## 

[Next Step >>](/mata-elang-stable/mataelang-platform/wiki/%5barchive-1.0%5d-4.-cassandra)
