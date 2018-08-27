## 0. Variables to be informed by user:

- environmentname
- containername
- influxusername
- influxpassword
- mqttusername
- mqttpassword
- domain name for mqtt (mapped to port 1883)
- domain name for grafana (mapped internally to port 3000; externally to port 80)
- if we want to allow users to send data directly via influxdb, we need a third domain mapped to port 8086

## 1. Install Telegraf and Influxdb

1. create debian environment
1. apt update && apt upgrade -y
1. apt install curl apt-transport-https -y
1. curl -sL https://repos.influxdata.com/influxdb.key | apt-key add -
1. echo "deb https://repos.influxdata.com/debian stretch stable" | tee /etc/apt/sources.list.d/influxdb.list
1. apt update
1. apt install telegraf influxdb

## 2. Create DB and username in Influxdb

1. Inside influx, create the database iot and the username / password provided by BP user:

- CREATE DATABASE iot
- CREATE USER influxusername WITH PASSWORD 'influxpassword'
- GRANT [READ,WRITE,ALL] ON iot TO influxusername

## 3. Mosquitto

1. Install mosquitto:

- apt install mosquitto mosquitto-clients

2. Create password for "mqttusername" username and "mqttpassword" password

- mosquitto_passwd -c /etc/mosquitto/passwd mqttusername

- mosquitto_passwd -b /etc/mosquitto/passwd mqttusername mqttpassword

- printf "allow_anonymous false\npassword_file /etc/mosquitto/passwd\n" | tee /etc/mosquitto/conf.d/default.conf

- systemctl restart mosquitto

## 4. Configuring Telegraf

1. Back up original config file and create a new sample one:

- mv /etc/telegraf/telegraf.conf /etc/telegraf/telegraf.conf.orig
- telegraf -sample-config -input-filter mqtt_consumer -output-filter influxdb > /etc/telegraf/telegraf.conf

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

Uncomment/edit mosquitto's password (the ones used above when configuring mosquitto - either the password or both are to be provided by the BP user)

  ## username and password to connect MQTT server.
  username = "mqttusername"
  password = "mqttpassword"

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

    ## HTTP Basic Auth
    username = "influxusername"
    password = "influxpassword"

3. Restart and enable influx and telegraf

- systemctl start influxdb
- systemctl enable influxdb
- systemctl start telegraf
- systemctl enable telegraf

## 5. Grafana

1. Install Grafana

- curl https://packagecloud.io/gpg.key | apt-key add -
- echo "deb https://packagecloud.io/grafana/stable/debian/ stretch main" | tee /etc/apt/sources.list.d/grafana.list
- apt update && apt install grafana -y

2. Provision with influxdb. Create file /etc/grafana/provisioning/datasources/influx.yaml with the contents below:

    `apiVersion: 1`

    `datasources:`

      `- name: InfluxDB`

    `type: influxdb`

    `access: proxy`

    `database: iot`

    `user: influxusername`

    `password: influxpassword`

    `url: http://localhost:8086`

3. Start and enable grafana:

- systemctl enable grafana-server.service
- systemctl start grafana-server