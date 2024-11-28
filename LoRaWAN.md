# Overview

## Gateways

This page describes how we setup Raspberry Pi computers as a [LoRaWAN gateways](https://news.rakwireless.com/things-to-consider-when-picking-a-lorawan-gateway/).

We have two methods of doing this. Either with an [interface board](https://store.rakwireless.com/products/rak2287-pi-hat) connected directly to the computer, or through the USB interface using a [Rak WisGate development base](https://store.rakwireless.com/products/wisgate-developer-base?srsltid=AfmBOopqWGWuBf5hJcLg38swpMo28YP1e4g9PlFtR7zfoX2Vrv7qgD0h&variant=39942858703046). Both versions use the same [RAK2287 mPCIe LoRa concentrator](https://www.rakwireless.com/en-us/products/lpwan-gateways-and-concentrators/rak2287-sx1302). We also have an equivalent board made by Seeed. These are all based on the [SX1302/3 chip from SemTech](https://www.semtech.com/products/wireless-rf/lora-core/sx1302). 1302 and 1303 are form and pin compatible. The SX1302 over SPI configuration is known as `Corecell`.

With 3 or more gateways deployed, [The Things Stack can triangulate geolocation to within about 50m](https://www.thethingsindustries.com/docs/integrations/lora-cloud/geolocation-services/).

The default Packet Forwarder program described in quick start materials should not be used. It is not meant for production use, and has security and performance issues. Instead we use the LoRaWAN Basic Station software. Basic Station does not rely on having a real-time clock like the packet forwarder, and is actively maintained by SemTech, Rak, and community members.

We use Raspberry Pi 3 and 3B+ because we have many available already. The 3B+ and later have pins for Power over Ethernet, which makes integrating them into networks easier. To support the receiver and demultiplexer hardware, the RPi must have power supply rated for >2.5A.

We run a containerized Basic Station version across all the devices using Balena Cloud. There is Rak [article about doing just that you can find here](https://news.rakwireless.com/basics-station-on-rak-wisgate-developer-gateways/). This built off the earlier work which is [discussed in the TTN forums](https://www.thethingsnetwork.org/forum/t/basics-station-lora-gateway-on-rpi-rak2245-and-balena/38806) and was later [published on the Balena blog](https://blog.balena.io/deploy-a-basics-station-lora-gateway-with-ttn-and-balena/).

Because the gateway software runs in a container, it is designed to accept most configuration as environment variables. These can either be baked into the Docker container, or managed across fleets and devices in Balena Cloud. Currently we are opting to do the later.

### Devices

| Device | Semtech Board | GPS| Qty |
|---|---|---|---|
| Rak2287 SPI | SX1302 | Y | 2 |
| Rak2287 USB | SX1302 | N | 1 |
| Seed WM1302 SPI | SX1302 | Y | 1 |

### Environment

| Variable | Fleet | Override |
|---|---|---|
| `DEVICE` | `AUTO` | n/a |
| `GATEWAY_EUI_SOURCE` | `wlan0` | n/a |
| `HAS_GPS` | `0` | `1` |
| `INTERFACE` | `USB` | `SPI` |
| `MODEL` | `SX1302` | n/a |
| `TC_KEY` | n/a | device specific |
| `TLS_SNI` | `true` | n/a |
| `TTS_REGION` | `nam1` | n/a |
| `TTS_TENANT` | `neracoos` | n/a |

 
## Transceviers & Relays

We chose transceiver boards that [support LoRaWAN Relay](https://info.semtech.com/lorawan-relay-white-paper). This is a relatively new standard, but as a LoRa Alliance member, [Rak is an early adopter](https://news.rakwireless.com/lora-alliance-introduces-relay-feature/).

We are developing on the [RAK3272-SIP board](https://store.rakwireless.com/products/wisduo-breakout-board-rak3272-sip), and using a [field tester](https://store.rakwireless.com/products/field-tester-for-lorawan-rak10701) to evaluate connectivity.

Other transceivers we have available include the [Dragino LA66](https://www.dragino.com/products/lora/item/232-la66-usb-lorawan-adapter.html) and SX1262 based boards from Waveshare. 

[Rak also has SX1262 based boards](https://store.rakwireless.com/products/wisduo-lpwan-module-rak11300).

| Board | v | Qty |
|---|---|---|
| LA66 | 1.0.3 | 2 |
| SX1262 USB | ? | 2 |
| SX1262 GPIO | ? | 2 | 
 
## Cloud

- [The Things Network API](https://www.thethingsindustries.com/docs/api/)

## Examples & Prior Art

- [Paper on LoRaWAN soil sensor development](https://www.mdpi.com/1424-8220/22/23/9100)
- [Arribada animal tracking program](https://arribada.org/about/)
- [Signal triangulation paper](https://ieeexplore.ieee.org/abstract/document/9452311)

# Technical Notes

## RTOS on Raspberry Pi

Basic Station does not require a real-time clock, but other pieces of software do, especially controllers for LoRa transceivers. There is some information out there about [forcing RPi into acting like an RTOS](https://www.socallinuxexpo.org/sites/default/files/presentations/Steven_Doran_SCALE_13x.pdf). One method is dedicating a core to a system service like [this display controller](https://floating.io/2023/04/raspberry-pi-in-real-time/). There is some heated discussion on the topic of [whether you should bother from RPi community](https://forums.raspberrypi.com/viewtopic.php?t=333329) and from [The Things Network](https://www.thethingsnetwork.org/forum/t/industrial-iot-raspberry-pi-as-lorawan-node/55506/44).

## Packet Forwarder (Caution)

Don't use this, leaving here for quick and dirty solution known to work...

Flash an SD card with a RaspiOS Headless Bookworm 64-bit version. Make sure to change the default credentials, and connect to a wired or wireless network. Install this in an RPi3B+ or later. You will need to enable the SPI and I2C interfaces from the configuration menu.

When selecting the concentrator model, use option #7 for the SPI Pi board, and #9 for the USB dev base. I hade problems trying to install over SSH through Putty, and had to connect a monitor and keyboard to the RPi and configure manually.

```bash
sudo gateway-config
```

Setup Channel Plan, selecting "Server is TTN", and use the US band that includes 915 MHz.

Then "Edit packet-forwarder config", and change the gateway_conf.server_address to match The Things Network URL you are sending to. Make sure to save settings, and then restart the packet forwarder.

```bash
sudo gateway-version
```
This will get you the gateway EUI to add to the TTN web interface.