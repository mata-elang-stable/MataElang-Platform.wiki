[Back to HOME](https://github.com/Mata-Elang-Stable/MataElang-Platform/wiki/0.-HOME-_1.1)

- [Time Zone and NTP](#time-zone-and-ntp)
- [Snort](#snort)
- [Cassandra](#cassandra)
- [Hadoop](#hadoop)
- [Kafka](#kafka)
- [Spark](#spark)
- [KaspaCore](#kaspacore)
- [ELK Dashboard](#elk-dashboard)
- [Zabbix](#zabbix)

---

## Time Zone and NTP

### /etc/ntp.conf

| Configuration | Value| Description |
| :--- | :--- | :--- | 
| restrict [network address] mask [netmask] [options]| restrict <u>172.20.1.0</u> mask <u>255.255.255.0</u> notrap nomodify | Allows the specified network to access NTP server.<br>- notrap: denies control message trap service.<br>- nomodify: responds to time queries, but ignores requests to change the time. |
| server [NTP server] prefer | server 127.127.1.0 prefer | Specifies the preferred NTP server.<br>127.127.1.0 is a pseudo IP address to refer myself used in NTP. |
| fudge [clock server] stratum 10 | fudge 127.127.1.0 stratum 10 | Reads the hardware clock of the specified host (usually itself), with stratum set to the 10th lowest priority.<br>If you want to refer to an external NTP server, you can comment it out. |

*Reference : http://manpages.ubuntu.com/manpages/bionic/man5/ntp.conf.5.html*

### /etc/systemd/timesyncd.conf

| Configuration | Value | Description |
| :--- | :--- | :--- | 
| NTP | 0.id.pool.ntp.org (for Internet available network) <br>or<br><u>172.20.1.188</u> (for closed network) | Specifies the NTP server. |

*Reference : http://manpages.ubuntu.com/manpages/bionic/man5/timesyncd.conf.5.html*

---

## Snort

### Setup

| Item| Value |
| --- | :---: |
| Protected network address                | 172.16.0.0/16 |
| Monitored network interface              | eth1          |
| Sensor IP address of monitored side      | 0.0.0.0       |
| Defence center network interface         | eth2          |
| Sensor IP address of defense center side | 172.16.2.10   |
| Mosquitto IP address                     | 172.16.2.30   |
| Sensor ID                                | (Any ID for sensor) |
| Oinkcode                                 | (Code obtained from Snort webpage) | 

### ~/sensor/docker-compose.yaml

<details><summary>Configuration</summary>

```
version: "3.8"
name: "mataelang-sensor"

volumes:
  snort_data:

services:
  snort:
    build: 
      context: snort/
    network_mode: host
    restart: always
    environment:
      - NETWORK_INTERFACE=enp2s0
    volumes:
      - ./snort/snort.lua:/usr/local/etc/snort/snort.lua:ro
      - snort_data:/var/log/snort:rw
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 512M
        reservations:
          cpus: '0.7'
          memory: 256M

###########################
#         Note            #
###########################
# String/text `<machine-id>` will be replaced with content from /etc/machine-id
# String/text `<sensor-id>` will be replaced with content from SENSOR_ID env var
#

  snort-parser:
    image: mataelang/snort3-parser:1.1
    depends_on:
      - snort
    restart: always
    environment:
      - MQTT_HOST=192.168.1.1
      - MQTT_PORT=1883
      # - MQTT_USERNAME=username
      # - MQTT_PASSWORD=password
      - MAX_PCAP_FILES=5
      - SENSOR_ID=<machine-id>
      - MQTT_TOPIC=mataelang/sensor/v3/<sensor-id>
      - SNORT_ALERT_FILE_PATH=/var/log/snort/alert_json.txt
    volumes:
      - /etc/machine-id:/etc/machine-id:ro
      - snort_data:/var/log/snort:rw
    deploy:
      resources:
        limits:
          cpus: '0.25'
          memory: 25M
        reservations:
          cpus: '0.15'
          memory: 15M
```

*Reference : https://docs.confluent.io/platform/current/installation/docker/config-reference.html*

</details>

### ~/sensor/snort/snort.lua

<details><summary>Configuration</summary>

```
---------------------------------------------------------------------------
-- Snort++ configuration
---------------------------------------------------------------------------

-- there are over 200 modules available to tune your policy.
-- many can be used with defaults w/o any explicit configuration.
-- use this conf as a template for your specific configuration.

-- 1. configure defaults
-- 2. configure inspection
-- 3. configure bindings
-- 4. configure performance
-- 5. configure detection
-- 6. configure filters
-- 7. configure outputs
-- 8. configure tweaks

---------------------------------------------------------------------------
-- 1. configure defaults
---------------------------------------------------------------------------

-- HOME_NET and EXTERNAL_NET must be set now
-- setup the network addresses you are protecting
HOME_NET = 'any'

-- set up the external network addresses.
-- (leave as "any" in most situations)
EXTERNAL_NET = 'any'

include 'snort_defaults.lua'

---------------------------------------------------------------------------
-- 2. configure inspection
---------------------------------------------------------------------------

-- mod = { } uses internal defaults
-- you can see them with snort --help-module mod

-- mod = default_mod uses external defaults
-- you can see them in snort_defaults.lua

-- the following are quite capable with defaults:

stream = { }
stream_ip = { }
stream_icmp = { }
stream_tcp = { }
stream_udp = { }
stream_user = { }
stream_file = { }

arp_spoof = { }
back_orifice = { }
dns = { }
imap = { }
netflow = {}
normalizer = { }
pop = { }
rpc_decode = { }
sip = { }
ssh = { }
ssl = { }
telnet = { }

cip = { }
dnp3 = { }
iec104 = { }
mms = { }
modbus = { }
s7commplus = { }

dce_smb = { }
dce_tcp = { }
dce_udp = { }
dce_http_proxy = { }
dce_http_server = { }

-- see snort_defaults.lua for default_*
gtp_inspect = default_gtp
port_scan = default_med_port_scan
smtp = default_smtp

ftp_server = default_ftp_server
ftp_client = { }
ftp_data = { }

http_inspect = { }
http2_inspect = { }

-- see file_magic.rules for file id rules
file_id = { rules_file = 'file_magic.rules' }
file_policy = { }

js_norm = default_js_norm

-- the following require additional configuration to be fully effective:

appid =
{
    -- appid requires this to use appids in rules
    --app_detector_dir = 'directory to load appid detectors from'
}

--[[
reputation =
{
    -- configure one or both of these, then uncomment reputation
    -- (see also related path vars at the top of snort_defaults.lua)

    --blacklist = 'blacklist file name with ip lists'
    --whitelist = 'whitelist file name with ip lists'
}
--]]

---------------------------------------------------------------------------
-- 3. configure bindings
---------------------------------------------------------------------------

wizard = default_wizard

binder =
{
    -- port bindings required for protocols without wizard support
    { when = { proto = 'udp', ports = '53', role='server' },  use = { type = 'dns' } },
    { when = { proto = 'tcp', ports = '53', role='server' },  use = { type = 'dns' } },
    { when = { proto = 'tcp', ports = '111', role='server' }, use = { type = 'rpc_decode' } },
    { when = { proto = 'tcp', ports = '502', role='server' }, use = { type = 'modbus' } },
    { when = { proto = 'tcp', ports = '2123 2152 3386', role='server' }, use = { type = 'gtp_inspect' } },
    { when = { proto = 'tcp', ports = '2404', role='server' }, use = { type = 'iec104' } },
    { when = { proto = 'udp', ports = '22222', role = 'server' }, use = { type = 'cip' } },
    { when = { proto = 'tcp', ports = '44818', role = 'server' }, use = { type = 'cip' } },

    { when = { proto = 'tcp', service = 'dcerpc' },  use = { type = 'dce_tcp' } },
    { when = { proto = 'udp', service = 'dcerpc' },  use = { type = 'dce_udp' } },
    { when = { proto = 'udp', service = 'netflow' }, use = { type = 'netflow' } },

    { when = { service = 'netbios-ssn' },      use = { type = 'dce_smb' } },
    { when = { service = 'dce_http_server' },  use = { type = 'dce_http_server' } },
    { when = { service = 'dce_http_proxy' },   use = { type = 'dce_http_proxy' } },

    { when = { service = 'cip' },              use = { type = 'cip' } },
    { when = { service = 'dnp3' },             use = { type = 'dnp3' } },
    { when = { service = 'dns' },              use = { type = 'dns' } },
    { when = { service = 'ftp' },              use = { type = 'ftp_server' } },
    { when = { service = 'ftp-data' },         use = { type = 'ftp_data' } },
    { when = { service = 'gtp' },              use = { type = 'gtp_inspect' } },
    { when = { service = 'imap' },             use = { type = 'imap' } },
    { when = { service = 'http' },             use = { type = 'http_inspect' } },
    { when = { service = 'http2' },            use = { type = 'http2_inspect' } },
    { when = { service = 'iec104' },           use = { type = 'iec104' } },
    { when = { service = 'mms' },              use = { type = 'mms' } },
    { when = { service = 'modbus' },           use = { type = 'modbus' } },
    { when = { service = 'pop3' },             use = { type = 'pop' } },
    { when = { service = 'ssh' },              use = { type = 'ssh' } },
    { when = { service = 'sip' },              use = { type = 'sip' } },
    { when = { service = 'smtp' },             use = { type = 'smtp' } },
    { when = { service = 'ssl' },              use = { type = 'ssl' } },
    { when = { service = 'sunrpc' },           use = { type = 'rpc_decode' } },
    { when = { service = 's7commplus' },       use = { type = 's7commplus' } },
    { when = { service = 'telnet' },           use = { type = 'telnet' } },

    { use = { type = 'wizard' } }
}

---------------------------------------------------------------------------
-- 4. configure performance
---------------------------------------------------------------------------

-- use latency to monitor / enforce packet and rule thresholds
--latency = { }

-- use these to capture perf data for analysis and tuning
--profiler = { }
--perf_monitor = { }

---------------------------------------------------------------------------
-- 5. configure detection
---------------------------------------------------------------------------

references = default_references
classifications = default_classifications

ips =
{
    -- use this to enable decoder and inspector alerts
    enable_builtin_rules = true,

    -- use include for rules files; be sure to set your path
    -- note that rules files can include other rules files
    -- (see also related path vars at the top of snort_defaults.lua)
    include = RULE_PATH .."/pulledpork.rules",

    variables = default_variables
}

-- use these to configure additional rule actions
-- react = { }
-- reject = { }

-- use this to enable payload injection utility
-- payload_injector = { }

---------------------------------------------------------------------------
-- 6. configure filters
---------------------------------------------------------------------------

-- below are examples of filters
-- each table is a list of records

--[[
suppress =
{
    -- don't want to any of see these
    { gid = 1, sid = 1 },

    -- don't want to see anything for a given host
    { track = 'by_dst', ip = '1.2.3.4' }

    -- don't want to see these for a given host
    { gid = 1, sid = 2, track = 'by_dst', ip = '1.2.3.4' },
}
--]]

--[[
event_filter =
{
    -- reduce the number of events logged for some rules
    { gid = 1, sid = 1, type = 'limit', track = 'by_src', count = 2, seconds = 10 },
    { gid = 1, sid = 2, type = 'both',  track = 'by_dst', count = 5, seconds = 60 },
}
--]]

--[[
rate_filter =
{
    -- alert on connection attempts from clients in SOME_NET
    { gid = 135, sid = 1, track = 'by_src', count = 5, seconds = 1,
      new_action = 'alert', timeout = 4, apply_to = '[$SOME_NET]' },

    -- alert on connections to servers over threshold
    { gid = 135, sid = 2, track = 'by_dst', count = 29, seconds = 3,
      new_action = 'alert', timeout = 1 },
}
--]]

---------------------------------------------------------------------------
-- 7. configure outputs
---------------------------------------------------------------------------

-- event logging
-- you can enable with defaults from the command line with -A <alert_type>
-- uncomment below to set non-default configs
--alert_csv = { }
--alert_fast = { }
--alert_full = { }
--alert_sfsocket = { }
--alert_syslog = { }
--unified2 = { }

-- packet logging
-- you can enable with defaults from the command line with -L <log_type>
--log_codecs = { }
--log_hext = { }
--log_pcap = { }

-- additional logs
--packet_capture = { }
--file_log = { }

alert_json = {
    file = true,
    limit = 100,
    fields = 'action b64_data class client_bytes client_pkts dir dst_addr dst_ap dst_port eth_dst eth_len eth_src eth_type flowstart_time geneve_vni gid icmp_code icmp_id icmp_seq icmp_type iface ip_id ip_len mpls msg pkt_gen pkt_len pkt_num priority proto rev rule seconds server_bytes server_pkts service sgt sid src_addr src_ap src_port target tcp_ack tcp_flags tcp_len tcp_seq tcp_win timestamp tos ttl udp_len vlan'
}

log_pcap = {
    limit = 100, -- in MBytes
}

---------------------------------------------------------------------------
-- 8. configure tweaks
---------------------------------------------------------------------------

if ( tweaks ~= nil ) then
    include(tweaks .. '.lua')
end
```

</details>

### ~/sensor/snort/pulledpork.conf

<details><summary>Configuration</summary>

```
# Which Snort/Talos rulesets do you want to download (recomended: choose only one)
community_ruleset = false
registered_ruleset = true
LightSPD_ruleset = false

# Your Snort oinkcode is required for snort/talos Subscription, Light_SPD, and Registered rulesets
oinkcode = <your-oinkcode>


# which blocklists to download
snort_blocklist = true
et_blocklist = true

# additional blocklists to download from a URL, comma-separated
#blocklist_urls = http://a.b.com/list.list

# Where to write the blocklist file (single file containing all blocklists downloaded)
blocklist_path = /usr/local/etc/lists/default.blocklist


# PulledPork needs to know which version of Snort you are running in most instances.
# you can do this by giving an explict snort_version or by providing the path (snort_path)
# to the snort binary.  If you don't do either of these, PulledPork will try to determine
# the version of snort by searching for the the binary on your system path.
# This is used to know which registere ruleset to download, the correct files from the LightSPD
# ruleset, and will be used to compile .so rules if you don't provide the distro.

# Where is the Snort Executable located (if not on the system path)
snort_path = /usr/local/bin/snort

# Which version of snort are you running (optional, not usually needed.). This version will over-rule snort_path
#snort_version = 3.1.39.0
snort_version = 3.1.47.0

# Where is the PID file for your running snort process/daemon (required to tell snort to reload the
# new rules after rules are modified) This is optional, but recomended.
# the pid file is written by snort in Daemon mode or if you run snort with the --create-pidfile flag.
# the pid file is named snort.pid and is saved in the logging directory (-l flag)
# (no windows support at this time for this feature)
#pid_path=/var/log/snort/snort.pid


# Enable / Disable rules based on the level of functionality/security you want.
# must be one of: connectivity, balanced, security, max-detect, none
# default is connectivity. Will not work with community ruleset.
# https://www.snort.org/faq/why-are-rules-commented-out-by-default
ips_policy = balanced

# Rule Output mode:
# simple (just a single .rules file, with any rule that's not commented out enabled)
# policy (rules file with all rules enabled, using a policy file to enable/disable rules)
rule_mode = simple

# policy path is reqiured if you are using rule_mode = policy
#policy_path = c:\snort\rules\pulledpork.states

# where to save our single combined rule file (This is required, and needs to be an absolute path):
rule_path = /usr/local/etc/rules/pulledpork.rules

# Local Rules files
# Specify local rules files, comma-separated
#local_rules = /usr/local/etc/rules/local.rules, /another/path/to/more/rules
local_rules = /usr/local/etc/rules/local.rules

# Rules files to ignore
# includes.rules and snort3-deleted.rules are recommended to always be ignored
#  NOTE: the old "ignore" setting name (from Perl PulledPork) is also accepted here
#        if both are used, the values are combined and de-duped
ignored_files = includes.rules, snort3-deleted.rules

# do you want rules that are disabled to be included when writing rules to rule_path?
# defaults to false. This is ignored if rule_mode = policy, since the policy determines which 
# rules are written
include_disabled_rules = false

# where should so rules be saved
# so rules will only be processed if this is uncommented
#sorule_path = /usr/local/etc/so_rules/

# What Distro are you running?  This must match one of the supported distros:
# centos-x64, debian-x64, fc-x64, opensuse-x64, ubuntu-x64
# disable this entry to compile rules manually (not yet supported)
distro = debian-x64

# do you want all the different policys files written to a local directory (for advanced users)
#policies_path = /usr/local/etc/rules/

# WARNING: RULE MODIFICATION WITH THESE FILES IS PARTIALLY IMPMEMENTED
#   The code for this functionality is experimental, and does not handle GID:SID Ranges
#   or CATEGORIES yet (VRT- or ET- or Custom-)
#   you can use PulledPork2 compatable files / formatting for these files 
#
# Here you can specify what rule modification files to run automatically.
# simply uncomment and specify the apt path.
# enablesid=/usr/local/etc/snort/enablesid.conf
# dropsid=/usr/local/etc/snort/dropsid.conf
# disablesid=/usr/local/etc/snort/disablesid.conf
# WARNING: RULE MODIFICATION with modifysid IS NOT IMPLEMENTED YET
# modifysid=/usr/local/etc/snort/modifysid.conf

# WARNING: RULE MODIFICATION IS NOT IMPLEMENTED YET
# The following option, state_order, allows you to more finely control the order
# that pulledpork performs the modify operations, specifically the enablesid
# disablesid and dropsid functions.  An example use case here would be to
# disable an entire category and later enable only a rule or two out of it.
# the valid values are disable, drop, and enable.
# state_order=disable,drop,enable

# PulledPork will use the system default temporary working directory, unless you specify a different one below.
# (this is not common).  PulledPork will create a working folder named PulledPork-YYYY.MM.DD-HH.MM.SS in the
# temp location. This is useful during troubleshooting PulledPork3 with the -k (keep temp directory) flag
#temp_path = /tmp

# Pulledpork3 configuration version variable: may be used in future
CONFIGURATION_NUMBER = 3.0.0.3
```

</details>

### /etc/network/interfaces

<details><summary>Configuration</summary>

```
source-directory /etc/network/interfaces.d

auto eth1
iface eth1 inet manual
  address 0.0.0.0/0
  up ip link set eth1 promisc on
  down ip link set eth1 promisc off

auto eth2
iface eth2 inet static
  address <YOUR_CIDR_IP_ADDRESS (e.g. 172.16.2.10/24)>
```

</details>

*Reference : http://manpages.ubuntu.com/manpages/trusty/man5/interfaces.5.html*

---

## Mosquitto

### ~/mosquitto/docker-compose.yaml

<details><summary>Configuration</summary>

```
version: '3'

volumes:
  mosquitto_data:

services:
  mosquitto:
    image: eclipse-mosquitto:2.0.15
    volumes:
      - ./mosquitto.conf:/mosquitto/config/mosquitto.conf:ro
      - ./mosquitto_passwd:/mosquitto/config/password_file:ro
      - mosquitto_data:/mosquitto/data
    ports:
      - 1883:1883
    deploy:
      mode: replicated
      replicas: 1
      restart_policy:
        condition: on-failure
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 128M
```

*Reference : https://docs.confluent.io/platform/current/installation/docker/config-reference.html*

</details>

### ~/mosquitto/mosquitto.conf

<details><summary>Configuration</summary>

```
listener 1883
allow_anonymous false
persistence true
persistence_location /mosquitto/data/
autosave_interval 60
queue_qos0_messages true
store_clean_interval 20
max_queued_messages 100000
max_inflight_messages 10000

connection_messages true
log_dest stdout

persistent_client_expiration 1h

password_file /mosquitto/config/password_file
```

</details>

---

## Hadoop

### Setup

| Item| Value |
| --- | :---: |
| Hadoop IP address (network interface) | 172.16.2.50 |
| Hadoop IP address (docker0 interface) | 172.17.0.1  |
| Hadoop user                           | ubuntu      |

### ~/.bashrc

<details><summary>Configuration</summary>

```
### Append to the end of the file.
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export HADOOP_HOME=/usr/local/hadoop
export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin
```

</details>

### /usr/local/hadoop/etc/hadoop/hadoop-env.sh

<details><summary>Configuration</summary>

```
### Line 55: Change JAVA_HOME.
# export JAVA_HOME=
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
```

</details>

### /usr/local/hadoop/etc/hadoop/core-site.xml

<details><summary>Configuration</summary>

```
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
  <property>
    <name>fs.defaultFS</name>
    <value>hdfs://172.17.0.1:9000</value>
  </property>
</configuration>
```

*Reference: https://hadoop.apache.org/docs/r3.1.4/hadoop-project-dist/hadoop-common/ClusterSetup.html*

*Reference: https://hadoop.apache.org/docs/r3.1.4/hadoop-project-dist/hadoop-common/core-default.xml*

</details>

### /usr/local/hadoop/etc/hadoop/hdfs-site.xml

<details><summary>Configuration</summary>

```
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
  <property>
    <name>dfs.namenode.name.dir</name>
    <value>/home/ubuntu/hadoop/dfs/name</value>
  </property>
  <property>
    <name>dfs.datanode.data.dir</name>
    <value>/home/ubuntu/hadoop/dfs/data</value>
  </property>
  <property>
    <name>dfs.replication</name>
    <value>1</value>
  </property>
  <property>
    <name>dfs.namenode.rpc-bind-host</name>
    <value>0.0.0.0</value>
  </property>
</configuration>
```

*Reference: https://hadoop.apache.org/docs/r3.1.4/hadoop-project-dist/hadoop-common/ClusterSetup.html*

*Reference: https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/hdfs-default.xml*

</details>

---

## Kafka

### Setup

| Item| Value |
| --- | :---: |
| Mosquitto IP address                     | 172.16.2.30   |
| Kafka IP address                         | 172.16.2.40   |
| MQTT_USERNAME                            | (Username defined on Mosquitto) |
| MQTT_PASSWORD                            | (Password defined on Mosquitto) |

### ~/kafka/docker-compose.yaml

<details><summary>Configuration</summary>

```
version: '3'

volumes:
  zookeeper_data:
  zookeeper_log:
  kafka_data:

services:
  mqtt-source:
    image: mataelang/kafka-mqtt-source:1.1
    container_name: mqtt-source
    environment:
      MQTT_HOST: 172.17.0.1
      MQTT_PORT: 1883
      MQTT_USERNAME:
      MQTT_PASSWORD:
      MQTT_TOPIC: mataelang/sensor/v3/+
      KAFKA_BOOSTRAP_SERVERS: kafka:9092
      KAFKA_PRODUCE_TOPIC: sensor_events
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 64M
        reservations:
          cpus: '0.25'
          memory: 32M

  zookeeper:
    image: confluentinc/cp-zookeeper:7.3.0
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
    volumes:
      - zookeeper_data:/var/lib/zookeeper/data
      - zookeeper_log:/var/lib/zookeeper/log
    deploy:
      mode: replicated
      replicas: 1
      restart_policy:
        condition: on-failure
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M

  kafka:
    image: confluentinc/cp-kafka:7.3.0
    depends_on:
      - zookeeper
    ports:
      - target: 9093
        published: 9093
        protocol: tcp
        mode: host
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,EXTERNAL:PLAINTEXT
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092,EXTERNAL://172.17.0.1:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
    volumes:
      - kafka_data:/var/lib/kafka/data
    deploy:
      mode: replicated
      replicas: 1
      resources:
        limits:
          cpus: '0.5'
          memory: 2G
        reservations:
          cpus: '0.25'
          memory: 1G

  control-center:
    image: provectuslabs/kafka-ui
    container_name: control-center
    depends_on:
      - zookeeper
      - kafka
      - mqtt-source
    ports:
      - "9021:8080"
    environment:
      KAFKA_CLUSTERS_0_NAME: MataElangKafkaCluster
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:9092
      KAFKA_CLUSTERS_0_ZOOKEEPER: zookeeper:2181
    deploy:
      resources:
        limits:
          cpus: '0.50'
          memory: 768M
        reservations:
          cpus: '0.25'
          memory: 384M
```

*Reference : https://docs.confluent.io/platform/current/installation/docker/config-reference.html*

</details>

---

## Spark

### Setup

```
| Item| Value |
| --- | :---: |
| Spark IP address                      | 172.16.2.50  |
| Hadoop IP address (docker0 interface) | 172.17.0.1 |
| Kafka IP address                      | 172.16.2.40  |
| Hadoop user                           | ubuntu       |
```

### ~/spark/.env

<details><summary>Configuration</summary>

```
HADOOP_USER_NAME=ubuntu
SPARK_EVENTLOG_DIR=hdfs://172.17.0.1:9000/user/ubuntu/spark/spark-events
SPARK_APP_JAR_PATH=hdfs://172.17.0.1:9000/user/ubuntu/kaspacore/files/kaspacore.jar
SPARK_HISTORY_OPTS="-Dspark.history.fs.logDirectory=hdfs://172.17.0.1:9000/user/ubuntu/spark/spark-events"
```

*Reference : https://spark.apache.org/docs/latest/spark-standalone.html*

</details>

### ~/spark/conf/app.properties

<details><summary>Configuration</summary>

```
SPARK_MASTER=spark://spark-master:7077
SPARK_CHECKPOINT_PATH=hdfs://172.17.0.1:9000/user/ubuntu/kafka-checkpoint
TIMEZONE=UTC

KAFKA_BOOTSTRAP_SERVERS=172.17.0.1:9093
KAFKA_INPUT_STARTING_OFFSETS=latest

SENSOR_STREAM_INPUT_TOPIC=sensor_events
SENSOR_STREAM_OUTPUT_TOPIC=sensor_events_with_geoip

MAXMIND_DB_PATH=hdfs://172.17.0.1:9000/user/ubuntu/kaspacore/files/GeoLite2-City.mmdb
MAXMIND_DB_FILENAME=GeoLite2-City.mmdb
```

</details>

### ~/spark/conf/spark-defaults.conf

<details><summary>Configuration</summary>

```
# Worker
spark.worker.cleanup.enabled=true
spark.worker.cleanup.interval=1800
spark.worker.cleanup.appDataTtl=14400

# History Server
spark.history.ui.port=18080
spark.history.retainedApplications=10
spark.history.fs.update.interval=10s
spark.history.fs.cleaner.enabled=true
spark.history.fs.cleaner.interval=1d
spark.history.fs.cleaner.maxAge=7d

# App Configuration
spark.master=spark://spark-master:7077
spark.eventLog.enabled=true
```

</details>

### ~/spark/conf/log4j.properties

<details><summary>Configuration</summary>

```
log4j.rootLogger=ERROR, console

# set the log level for these components
log4j.logger.com.test=DEBUG
log4j.logger.org=ERROR
log4j.logger.org.apache.spark=ERROR
log4j.logger.org.spark-project=ERROR
log4j.logger.org.apache.hadoop=ERROR
log4j.logger.io.netty=ERROR
log4j.logger.org.apache.zookeeper=ERROR

# add a ConsoleAppender to the logger stdout to write to the console
log4j.appender.console=org.apache.log4j.ConsoleAppender
log4j.appender.console.layout=org.apache.log4j.PatternLayout
# use a simple message format
log4j.appender.console.layout.ConversionPattern=%d{yyyy-MM-dd HH:mm:ss} %-5p %c{1}:%L - %m%n
```

</details>

---

## KaspaCore

### KaspaCoreSystem/src/main/resources/application.conf 

| Configuration | Value | Description | 
| :--- | :--- | :--- | 
| KAFKA_BROKER_URL | "<u>172.16.2.40</u>:9092" | The connection URL for Kafka broker (Consumer) |
| SCHEMA_REGISTRY_URL | "http://<u>172.16.2.40</u>:8081" | The connection URL for schema registry |
| KAFKA_INPUT_TOPIC | "snoqttv5" | The name of Kafka topic to consume |
| KAFKA_STARTING_OFFSET | "latest" | Kafka consumption starts at the latest offset |
| KAFKA_BROKER_URL_OUTPUT | "<u>172.16.2.40</u>:9092" | The connection URL for Kafka broker (Producer) |
| KAFKA_EVENT1S_OUTPUT_TOPIC | "event_1s" | The name of Kafka topic to write the 1s interval data |
| SPARK_MASTER | "spark://<u>localhost</u>:7077" | The connection URL of Spark master |
| SPARK_APP_NAME | "Kaspa Core System Ultimate" | The name of Spark application |
| SPARK_APP_ID | "KaspaCoreUltimate" | The ID of Spark application |
| SPARK_CASSANDRA_CONNECTION_HOST | "<u>172.16.2.70</u>" | The address of Cassandra server |
| GEOIP_PATH | "hdfs://localhost:9000/user/<u>ubuntu</u><br>/file/maxmind/GeoLite2-City.mmdb" | The connection URL of GeoIP |
| GEOIP_FILENAME | "GeoLite2-City.mmdb" | The file name of GeoIP |
| HADOOP_EVENT_FILE_PATH | "hdfs://localhost:9000/user/<u>ubuntu</u><br>/kaspa/" | The folder path of HDFS event |
| HADOOP_SCHEMA_FILE_PATH | "hdfs://localhost:9000/user/<u>ubuntu</u><br>/schema/raw_kaspa/schema.json"　| The file path of schema.json |
| CHECKPOINT_LOCATION | "hdfs://localhost:9000/user/<u>ubuntu</u><br>/kaspa-checkpoint/" | The folder path of Kaspa checkpoint |
| KAFKA_CHECKPOINT_LOCATION | "hdfs://localhost:9000/user/<u>ubuntu</u><br>/kafka-checkpoint/" | The folder path of Kafka checkpoint |
| CASSANDRA_USERNAME | "<u>user</u>" | The username of Cassandra account |
| CASSANDRA_PASSWORD | "<u>password</u>" | The password of Cassandra account |
| CASSANDRA_KEYSPACE | "kaspa" | Cassandra keyspace for Kaspa |

### spark-submit

| Configuration | Value | Description | 
| :--- | :--- | :--- | 
| --master | spark://localhost:7077 | Spark master URL | 
| --class | me.mamotis.kaspacore.jobs.DataStream | The entry point for the application | 
| --total-executor-cores | 4 | Total cores for all executors | 
| --conf | \<key\>=\<value\> | Configurations. See below for a list of possible keys. | 

--conf  supports the following keys:

| Key | Value | Description | 
| :--- | :--- | :--- | 
| spark.submit.deployMode | cluster | The deploy mode, "client" means to launch the driver program locally, "cluster" means to launch the driver program as cluster | 
| spark.executor.cores | 1 | The number of cores to use on each executor | 
| spark.executor.memory | 2g | The amount of memory to use per executor process |

*Reference : https://spark.apache.org/docs/latest/submitting-applications.html*

*Reference : https://spark.apache.org/docs/latest/configuration.html*

---

## ELK Dashboard

### ~/Dashboard/docker-compose.yml

```
elasticsearch:
  ---
  environment:
    ES_JAVA_OPTS: -Xmx2g -Xms2g    # Java VM Heap Size
  ---
```

### ~/Dashboard/logstash/pipeline/logstash.conf

```
input {
  kafka {
    bootstrap_servers => "<KAFKA_SERVER_IP_OR_NAME>:9092"    # IP or Name of Kafka 
    topics => "event_1s"
  }
}
  ---
output {
  elasticsearch {
    hosts => "elasticsearch:9200"
    user => "elastic"
    password => "<NEW PASSWORD HERE>"                         # Password of elastic user
  }
}
```

### ~/Dashboard/kibana/config/kibana.yml

```
server.name: kibana
server.host: 0.0.0.0
server.publicBaseUrl: http://<PUBLIC_SERVER_IP_OR_NAME>:5601    # Public IP or Name of Kibana Server
  ---
elasticsearch.username: kibana_system
elasticsearch.password: <NEW PASSWORD HERE>                     # Password of kibana_system user
```

### ~/Dashboard/.env

```
ELASTIC_PASSWORD='changeme'              # Password of elastic user

LOGSTASH_INTERNAL_PASSWORD='changeme'    # Password of logstash user

KIBANA_SYSTEM_PASSWORD='changeme'        # Password of kibana_system user
```

## Zabbix

### /etc/zabbix/zabbix_server.conf

```
# DBPassword=
DBPassword=<YOUR_PASSWORD>    # Password of Zabbix DB user
```

### /etc/zabbix/apache.conf

```
# php_value date.timezone Europe/Riga
php_value date.timezone Asia/Jakarta     # Timezone
```

### /etc/zabbix/zabbix_agentd.conf

```
#Server=127.0.0.1
Server=<ZABBIX_SERVER_IP_OR_NAME>    # IP or Name of Zabbix Server

#Hostname=Zabbix server
Hostname=<HOSTNAME_OF_AGENT>         # Name of Monitored Host
```
