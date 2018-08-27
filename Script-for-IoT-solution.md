## 1. Install Telegraf and Influxdb

1. create debian environment
1. apt update && apt upgrade -y
1. apt install curl apt-transport-https -y
1. curl -sL https://repos.influxdata.com/influxdb.key | apt-key add -
1. echo "deb https://repos.influxdata.com/debian stretch stable" | tee /etc/apt/sources.list.d/influxdb.list
1. apt update
1. apt install telegraf influxdb



## 2. Configure Telegraf and Influxdb

1. influx

'''
    CREATE DATABASE telegraf
'''

2. systemctl enable telegraf
3. systemctl enable influxdb