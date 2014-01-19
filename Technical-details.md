## Overview

Here you will find details about the implementation. It is organized according to the general architecture exposed in [the vision page](The vision).

The main inspirations/references for the project come from other open-source projects such as:

* [OpenEnergyMonitor.org](http://OpenEnergyMonitor.org/)
* [Arduino platform](http://arduino.cc/)
* [panStamp](http://www.panstamp.com/)

As a general rule, the designs which require microcontrollers will be based on those of the Arduino project with slight modifications if required.

More interesting links:

* [Open Home Automation](http://www.openhomeautomation.net/blog/)

## Nodes

Nodes are small devices based on 8 bits Atmel microcontrollers interfacing sensors and managing communications through the RF transceiver. Most of them will work with batteries so low power is a must.

* [[Power meter]]
* [[Gas meter]]
* [Temperature (indoor)](Temperature Node)
* [Temperature/Humidity/Daylight (outdoor)](Outdoor Node)

## [[Base station]] (formerly central unit)

This is the responsible for controlling and gathering information from the remote nodes. Can be divided in two parts:

* Central unit (cpu + ethernet)
* RF link (microcontroller + transceiver)

This two parts has to be linked via serial port, USB, I2C or SPI (in this case the microcontroller wouldn't be necessary as SPI is the RF transceiver interface).

## Networks and Services

* [[Radio-Frequency network]]
* [[LAN services]]
* [[Internet of Things]]
