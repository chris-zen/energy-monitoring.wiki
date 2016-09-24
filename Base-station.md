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
git clone https://github.com/openenergymonitor/emonpi
git clone https://github.com/openenergymonitor/RFM2Pi
```

### Change hostname

From 'raspberry' to 'emonpi'

```sh
sudo nano /etc/hosts
sudo nano /etc/hostname
```

### Change Password

From 'raspberry' to 'emonpi2016'

```sh
sudo passwd
```

### Expand filesystem size

Raspbian minimal image is 2GB by default, expand to fill 4GB. Then reboot

```sh
sudo raspi-config
sudo reboot
```

## Serial port setup 

To allow the emonPi to communicate with the RasPi via serial we need to disconnect the terminal console from /tty/AMA0.

### Use custom cmdline.txt

```sh
sudo mv /boot/cmdline.txt /boot/original.cmdline.txt
sudo cp /home/pi/emonpi/cmdline.txt /boot/
```

This changes the  a custom cmdline.txt file:

From:

	dwc_otg.lpm_enable=0 console=ttyAMA0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait

To:

	wc_otg.lpm_enable=0 console=tty1 elevator=noop root=/dev/mmcblk0p2 rootfstype=ext4 fsck.repair=yes rootwait

Note changing `elevator=deadline` to `elevator=noop` disk scheduler. Noop that is best recommend for flash disks, this will result in a reduction in disk I/O performance

"Noop: Inserts all the incoming I/O requests to a First In First Out queue and implements request merging. Best used with storage devices that does not depend on mechanical movement to access data (yes, like our flash drives). Advantage here is that flash drives does not require reordering of multiple I/O requests unlike in normal hard drives" - [Full article](http://androidmodguide.blogspot.co.uk/p/io-schedulers.html). [Forum topic discussion](http://openenergymonitor.org/emon/node/11695).

### Disable serial console boot

```sh
 sudo systemctl stop serial-getty@ttyAMA0.service
 sudo systemctl disable serial-getty@ttyAMA0.service
```

### Enable serial uploads with avrdude and autoreset

```sh
git clone https://github.com/openenergymonitor/avrdude-rpi.git ~/avrdude-rpi && ~/avrdude-rpi/install
```