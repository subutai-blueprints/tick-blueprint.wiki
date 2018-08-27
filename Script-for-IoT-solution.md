## 1. Install Telegraf and Influxdb

1. create debian environment
1. apt update && apt upgrade -y
1. apt install curl apt-transport-https -y
1. curl -sL https://repos.influxdata.com/influxdb.key | apt-key add -
1. echo "deb https://repos.influxdata.com/debian stretch stable" | tee /etc/apt/sources.list.d/influxdb.list
1. apt update
1. apt install telegraf influxdb

## 2. Configure Telegraf and Influxdb

1. Inside influx, create the database iot and the user / password provided by BP user:

> CREATE DATABASE iot

> CREATE USER <username> WITH PASSWORD '<password>'

> GRANT [READ,WRITE,ALL] ON iot TO <username>

2. Edit /etc/telegraf/telegraf.conf.
2.1. under outputs.influxdb, add:

>"urls = ["http://localhost:8086"]"

2.2. uncomment and edit the database name:

database = "iot"

2.3. uncomment the lines below:

> retention_policy = ""
> write_consistency = "any"
> timeout = "5s"



2. systemctl enable telegraf
3. systemctl enable influxdb

## 3. Mosquitto

1. Install mosquitto:

> apt install mosquitto mosquitto-clients

2. Create password for "iot

> mosquitto_passwd -c /etc/mosquitto/passwd iot
> printf "allow_anonymous false\npassword_file /etc/mosquitto/passwd\n" | tee /etc/mosquitto/conf.d/default.conf
> systemctl restart mosquitto

## 4. Configure Telegraf

1. telegraf -sample-config -input-filter mqtt_consumer -output-filter influxdb > telegraf.conf
