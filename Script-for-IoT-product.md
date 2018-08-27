## 1. Install Telegraf and Influxdb

1. create debian environment
1. apt update && apt upgrade -y
1. apt install curl apt-transport-https -y
1. curl -sL https://repos.influxdata.com/influxdb.key | apt-key add -
1. echo "deb https://repos.influxdata.com/debian stretch stable" | tee /etc/apt/sources.list.d/influxdb.list
1. apt update
1. apt install telegraf influxdb

## 2. Create DB and username in Influxdb

1. Inside influx, create the database iot and the user / password provided by BP user:

> CREATE DATABASE iot

> CREATE USER username WITH PASSWORD 'password'

> GRANT [READ,WRITE,ALL] ON iot TO username

## 3. Mosquitto

1. Install mosquitto:

> apt install mosquitto mosquitto-clients

2. Create password for "iot" username

> mosquitto_passwd -c /etc/mosquitto/passwd iot

> printf "allow_anonymous false\npassword_file /etc/mosquitto/passwd\n" | tee /etc/mosquitto/conf.d/default.conf

> systemctl restart mosquitto

## 4. Configuring Telegraf

1. Back up original config file and create a new sample one:

> mv /etc/telegraf/telegraf.conf /etc/telegraf/telegraf.conf.orig

> telegraf -sample-config -input-filter mqtt_consumer -output-filter influxdb > /etc/telegraf/telegraf.conf

2. Edit /etc/telegraf/telegraf.conf 

2.1. Configure Telegraf's MQTT input plugin. Uncomment/edit the variables below. We'll be using a topic called "iot":

    [[inputs.mqtt_consumer]]
    servers = [“localhost:1883”]
    ## MQTT QoS, must be 0, 1, or 2
    qos = 0

    ## Topics to subscribe to
    topics = [
    “iot/#”,
    ]

And further below:

    data_format = "value"
    data_type = "float"

2.2. Configure Telegraf's influxdb output plugin. Under outputs.influxdb, add:

    "urls = ["http://localhost:8086"]"

Then uncomment and edit the database name:

    database = "iot"

And uncomment the lines below:

    retention_policy = ""

    write_consistency = "any"

    timeout = "5s"

2.4. uncomment and edit the HTTP auth section, providing the username and password defined by the user



Then under the section "outputs.influxdb", uncomment/edit:

    urls = ["http://127.0.0.1:8086"]

I'm using the default database name, "telegraf".

    database = "telegraf"


## HTTP Basic Auth
username = "username"
password = "password"

3. systemctl enable telegraf
4. systemctl enable influxdb
