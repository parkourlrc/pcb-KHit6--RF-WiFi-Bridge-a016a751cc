

# This project aims to design a simple RF-Wifi-Bridge mainly to receive RF (433 MHz) sensor data from inexpensive battery supplied sensors. 

Nevertheless, it offers a RF transmitter,too. 

Also it should be a replacement for Sonoff's RF-Bridge. RF-Bridge mostly must be hardware modified and lacks an easy way to directly install a custom firmware. Shortly, it is complicated in use.

My main goal was to receive sensor data from low cost TFA (or LaCrosse) 433 Mhz temperature and humidity sensors to use the data with [ESPHOME](https://esphome.io/) and [Home Assistant](https://www.home-assistant.io/). The companion repository [tfagateway](https://github.com/KHit6/tfagateway) provides the open source code base to receive data from such sensors. 

## The main features of RF-Wifi-Bridge

  * Build in 433 MHz Antennas.
  * More processing power than RF-Bridge. You can either use an inexpensive **ESP32-C3 supermini**  or use Seeed Studio Xiao modules. It was tested with a **Xiao ESP32-S3**  module.
  * Option to assemble alternative RF receiver modules, either **RXB6** or **RXB12** or a small **SYN480R based module** . Some people claimed to get the best results with RXB6 modules, but I prefer the small SYN480R based module.
  * Option to assemble a **SYN115 based module** for transmission.
  * Low-noise power supply for the RF modules using an analog low-dropout regulator.
  * Feed-through for mounting the external antenna used with Xiao modules on the bottom of the case.
  * Designed for a standard off-the-shelf housing from BOX4u.

## Resources

  * PIN 1 (GPIO05 with the ESP32-C3 supermini) transmits bit stream data to the SYN115 module
  * PIN 6 of the module (GPIO10 with the ESP32-C3 supermini) brightens a LED when the pin is pulled to low. 
  * PIN 13 (GPIO04 with the ESP32-C3 supermini) receives bit stream data from one of the RF receive modules.
  * Power supplied from USB via the used ESP32 module.

## Emphasis

This project wouldn't be possible without [KiCad](https://www.kicad.org/) . KiCad is a great tool.


## Possible Modules to use

![RXB6 module](docs/RXB6-Module.jpg)

### RXB6 Module


![RXB12 module](docs/RXB12-Module.jpg)

### RXB12 Module


![SYN480R module](docs/SYN480R-Module.jpg)

### SNY480R Module


![SYN115 module](docs/SYN115-Module.jpg)

### SYN115 Module for transmission


## The intended case

![Box4ucase](docs/box4u.png)

### Designed for a Box4u case



(c) 2026 KHit6

