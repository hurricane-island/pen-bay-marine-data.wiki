This page describes how to setup a Raspberry Pi as a LoRaWAN gateway using Rak Wireless devices.

We have two methods of doing this. Either with an interface board connected directly to the computer, or through the USB interface using a Rak WisGate development base. Both versions use the same LoRaWAN board, RAK2287 mPCIe LoRa concentrators.

While there are detailed tutorials that already exist, I found that there were several gotchas and questions that came up when trying to get things working, so I can documenting those pitfalls here.

These instructions are intended for use with Windows, because much of our project software is Windows dependent.

The Raspberry Pi must be a 3B+ or later for compatibility reasons, and ideally to allow support for power over ethernet. Use Balena etcher to flash an SD card with a RaspiOS. In this case I used the Headless Bookworm 64-bit version. Make sure to change the default credentials, and connect to a wired or wireless network. You will also need to enable the SPI and I2C interfaces from the configuration menu.

You will also need a LoRaWAN sensor module, to test that a connection has been established.

```bash
sudo apt update
sudo apt install -y git
git clone https://github.com/RAKWireless/rak_common_for_gateway.git
cd ~/rak_common_for_gateway
sudo dpkg --configure -a
sudo ./install.sh --chirpstack=not_install
```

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

GOTCHAS
- Must enable SPI
- Must be RPi 3B+
- Must have power supply rated for >2.5A

