At the time of this writing I have been living in several houses since the initial vision. Given how few spare time I have for this project, and that I don't have an stable house, I have decided to use the hardware from the [OpenEnergyMonitor](https://openenergymonitor.org) project, specifically the [emonBase](https://shop.openenergymonitor.com/emonbase-web-connected-base-station/) for the base station, and the [emonTH](https://shop.openenergymonitor.com/emonth-433mhz-temperature-humidity-node/) for remote nodes.

# Overview

The base station consists of a RaspberryPi with a [RF extension module](https://store-98a75.mybigcommerce.com/rfm69pi-433mhz-raspberry-pi-base-station-receiver-board/).

Given how many stuff that I don't use is included in the default SD image provided by the official project, and how much outdated the base Raspbian image is, I have decided to create my own SD image with the bare minimum requirements for me:

- [Raspbian OS](https://www.raspberrypi.org/downloads/raspbian/)
- [emonHub](https://github.com/emonhub/emonhub) configured for MQTT.
- [Home Assistant](https://home-assistant.io/)

# SD image

Follow the instructions to [download](https://www.raspberrypi.org/downloads/raspbian/) and [install](https://www.raspberrypi.org/documentation/installation/installing-images/) the last Raspbian image from the official site.

Then connect using ssh:

```sh
ssh pi@raspberrypi.local # using 'raspberry' as password
```

And run the following commands (based on the [official documentation](https://github.com/openenergymonitor/emonpi/blob/master/docs/SD-card-build.md)):

## Initial setup

### Locales

```
sudo dpkg-reconfigure locales
```

Select required languages from the list by pressing [Space], hit [Enter to install]

### Core packages

```sh
sudo apt-get update -y
sudo apt-get upgrade -y
sudo apt-get install git-core -y
```

### emon packages

```sh
cd /home/pi
git clone https://github.com/openenergymonitor/RFM2Pi
```

### Expand filesystem size

Raspbian minimal image is 2GB by default, expand to fill 4GB. Then reboot

```sh
sudo raspi-config
sudo reboot
```
