This page describes how to setup a Raspberry Pi as a LoRaWAN gateway using Rak Wireless devices.

We have two methods of doing this. Either with an interface board connected directly to the computer, or through the USB interface using a Rak WisGate development base. Both versions use the same LoRaWAN board, RAK2287 mPCIe LoRa concentrators.

While there are detailed tutorials that already exist, I found that there were several gotchas and questions that came up when trying to get things working, so I can documenting those pitfalls here.

These instructions are intended for use with Windows, because much of our project software is Windows dependent.

The Raspberry Pi must be a 3B+ or later for compatibility reasons, and ideally to allow support for power over ethernet.

```
sudo apt update
sudo apt install -y git
git clone https://github.com/RAKWireless/rak_common_for_gateway.git
cd ~/rak_common_for_gateway
sudo ./install.sh
```

When selecting the concentrator model, use option #7 for the SPI Pi board, and #9 for the USB dev base.

