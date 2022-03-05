[Back to HOME](https://github.com/mata-elang-stable/mataelang-platform/wiki)

- [Prerequisite](#prerequisite)
- [Install Stevia](#install-stevia)
- [Configure Stevia](#configure-stevia)
- [Start Stevia](#start-stevia)

![Stevia](https://user-images.githubusercontent.com/11935643/147285166-cf92f1f3-c39b-4619-bd76-0a7ffdc62887.png)

## Prerequisite

- [x] Ubuntu 18.04.6 LTS installed and updated by `sudo apt update && sudo apt -y upgrade` command.
- [x] [Time Zone and NTP](https://github.com/mata-elang-stable/mataelang-platform/wiki/time-zone-and-ntp) already set.

## Install Stevia

**1. Make clone of [Mata-Elang-Stable/stevia](https://github.com/mata-elang-stable/stevia) from GitHub.**
```
cd ~
```
```
git clone https://github.com/mata-elang-stable/stevia.git
```

**2. Install node, npm and n.**

```
sudo apt -y install npm
```
```
sudo npm install -g n
```
```
sudo n stable
```
```
sudo npm update -g npm
```

**3. Fix vulnerabilities.**

```
cd ~/stevia
```
```
sudo npm audit fix
```

## Configure Stevia

**4. Edit "values.js" to specify the MongoDB server.**

```
nano ~/stevia/resources/values.js
```
- Configuration
```
const values = {
  ...
  mongoUrl: `mongodb://<MongoDB User>:<MongoDB Password>@<MongoDB Server (e.g. 172.16.2.80)>:27017/`,
  ...
};
```

## Start Stevia

**5. Start Stevia.**

```
cd ~/stevia
```
```
nohup npm start &
```

**6. Open the following URL in your browser and test the server.**

- URL: `http://<Stevia Server (e.g. 172.16.2.105)>:1228/`

![STEVIA](https://user-images.githubusercontent.com/11935643/153912207-bb1108fb-c051-4238-bdf8-79807055f053.png)

##

[Back to HOME](https://github.com/mata-elang-stable/mataelang-platform/wiki)
