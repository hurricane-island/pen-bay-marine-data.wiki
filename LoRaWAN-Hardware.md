This page describes how we setup Raspberry Pi computers as a LoRaWAN gateways.

We have two methods of doing this. Either with an interface board connected directly to the computer, or through the USB interface using a Rak WisGate development base. Both versions use the same RAK2287 mPCIe LoRa concentrator. We also have an equivalent board made by Seeed. These are all based on the SX1302 chip from SemTech.

The default Packet Forwarder program described in quick start materials should not be used. It is not meant for production use, and has security and performance issues. Instead we use the LoRaWAN Basic Station software. Basic Station does not rely on having a real-time clock like the packet forwarder, and is actively maintained by SemTech, Rak, and community members.

We use Raspberry Pi 3 and 3B+ because we have many available already. The 3B+ and later have pins for Power over Ethernet, which makes integrating them into networks easier. To support the receiver and demultiplexer hardware, the RPi must have power supply rated for >2.5A.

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