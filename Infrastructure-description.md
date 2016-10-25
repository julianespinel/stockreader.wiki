# Infrastructure description

The infrastructure used by Stockreader is composed by two AWS EC2 instances: 

1. Stockreader
1. Ops

## 1. Stockreader

This instance is responsible for handling three services:

1.1. Stockreader API: http://54.166.202.203:5000/stockreader/admin/ping <br>
1.2. MongoDB<br>
1.3. InfluxDB: http://54.166.202.203:8083 <br>
1.4. Grafana: http://54.166.202.203:3000/dashboard/db/stockreader <br>

## 2. Ops

The responsibility of this instance is monitoring other systems.

Currently the Ops intance has one service deployed: 

1. Monit: http://54.166.230.172:2812 <br>