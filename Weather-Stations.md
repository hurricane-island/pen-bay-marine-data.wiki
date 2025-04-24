
## Weather Stations

We are using Davis weather stations connected to Raspberry Pi and other linux computers running WeeWx to collect weather data. This open source software provides many hardware interfaces already, and is extensible. 

In cases where we have internet connectivity we use an [Influx plugin](https://github.com/matthewwall/weewx-influx) or MQTT plugin to send to InfluxDB. The preferred approach is to send all data through LoRaWAN to TTN so there is only one pipeline to maintain.

We are developing an open source extension for WeeWx that will operate like the MQTT plugin, sending out Loop/Archive messages on LoRaWAN instead of MQTT. This should use the Serial AT methods for portability.

```mermaid
graph LR
    Sensors -- 915Mhz --> Console
    Console -- USB --> WeeWx
    WeeWx -- UART2 --> Transceiver
    Transceiver -- 915 Mhz --> Gateway
    Gateway -- Ethernet or WiFi --> TTN[The Things Network]
    TTN -- HTTP or MQTT --> Telegraf
    Telegraf --> InfluxDB
```