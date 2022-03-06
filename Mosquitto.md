[Back to HOME](https://github.com/mata-elang-stable/mataelang-platform/wiki)

- [Prerequisite](#prerequisite)
- [Install Mosquitto](#install-mosquitto)
- [Start Mosquitto](#start-mosquitto)
- [Useful Commands](#useful-commands)

![mqtt](https://user-images.githubusercontent.com/11935643/147902118-1b4afc7f-5961-44f3-96a2-c50d9ade2eac.png)

## Prerequisite

- [x] Ubuntu 18.04.6 LTS installed and updated by `sudo apt update && sudo apt -y upgrade` command.
- [x] [Time Zone and NTP](https://github.com/mata-elang-stable/mataelang-platform/wiki/time-zone-and-ntp) already set.

## Install Mosquitto

*Referense : https://mosquitto.org/download/*

**1. Install Mosquitto.**

```
sudo apt -y install mosquitto mosquitto-clients
```

## Start Mosquitto

**2. Enable auto-startup of Mosquitto service.**

```
sudo systemctl enable mosquitto
```

**3. Start Mosquitto service and confirm the service is active.**

```
sudo systemctl start mosquitto
```
```
systemctl status mosquitto
```

**4. (optional) You can check received messages by "mosquitto_sub" command if MQTT broker can get messages.**

```
mosquitto_sub -h localhost -t snoqttv5 -v
```

## Useful Commands

- Show version: `mosquitto -h`

## 

[Next Step >>](https://github.com/mata-elang-stable/mataelang-platform/wiki/snort)
