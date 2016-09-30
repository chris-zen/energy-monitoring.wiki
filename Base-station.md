At the time of this writing I have been living in several houses since the initial vision. Given how few spare time I have for this project, and that I don't have an stable house, I have decided to use hardware from other vendors, as well as the open source/hardware project [OpenEnergyMonitor](https://openenergymonitor.org):

- For the temperature and pulse readings from my electricity meter I will use the [emonTH](https://shop.openenergymonitor.com/emonth-433mhz-temperature-humidity-node/)
- The base station will contain software and configuration from the [emonBase](https://shop.openenergymonitor.com/emonbase-web-connected-base-station/) to receive data from the emonTH and publish it through MQTT.
- For the per appliance power metering and switching I will use Z-Wave devices, right now evaluating [this one](https://www.amazon.es/gp/product/B00F9X7NLC/ref=pd_sim_60_8?ie=UTF8&psc=1&refRID=KDR3HKJ5YCXRSF84REQK).
- And [Home Assistant](https://home-assistant.io/) will monitor and control the whole thing.

# Overview

The base station consists of a RaspberryPi with a [RF extension module](https://store-98a75.mybigcommerce.com/rfm69pi-433mhz-raspberry-pi-base-station-receiver-board/) and a [Z-Wave USB](https://www.amazon.es/gp/product/B00QJEY6OC/ref=pd_cp_147_2?ie=UTF8&psc=1&refRID=MR9AGVA6CT4W59DNC40K).

Given how many stuff that I don't use is included in the default SD image provided by the official OpenEnergyMonitor project, and how much outdated the base Raspbian image is for it, I have decided to create my own SD image with the bare minimum requirements:

- [Raspbian OS](https://www.raspberrypi.org/downloads/raspbian/)
- [emonHub](https://github.com/emonhub/emonhub) configured for MQTT.
- [Home Assistant](https://home-assistant.io/)
- [Z-Wave support for Home Assistant](https://home-assistant.io/getting-started/z-wave/)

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

### emonpi packages

```sh
cd /home/pi
mkdir data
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

This changes the cmdline.txt file:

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

## Memory Setup

Append `gpu_mem=16` to `/boot/config.txt` this caps the RAM available to the GPU. Since we are running headless this will give us more RAM at the expense of the GPU

## Raspberry Pi 3 Compatibility 

The emonPi communicates with the RasPi via GPIO 14/15 which on the Model B,B+ and Pi2 is mapped to UART0. However on the Pi3 these pins are mapped to UART1 since UART0 is now used for the bluetooth module. However UART1 is software UART and baud rate is dependant to clock speed which can change with the CPU load, undervoltage and temperature; therefore not stable enough. One hack is to force the CPU to a lower speed ( add `core_freq=250` to `/boot/cmdline.txt`)which cripples the Pi3 performace. A better solution for the emonPi is to disable BT and map UART1 back to UART0 (ttyAMA0) so we can talk to the emomPi in the same way as before.  

Update to pull in latest firmware and device tree (DT) 
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get dist-upgrade
sudo rpi-update
```

To disable Pi3 Bluetooth and restore UART0/ttyAMA0 over GPIOs 14 & 15 modify:

```sh
sudo nano /boot/config.txt
```
	
Add to the end of the file

```sh
dtoverlay=pi3-disable-bt
```

We also need to run to stop BT modem trying to use UART

```sh
sudo systemctl disable hciuart
```

See [RasPi device tree commit](https://github.com/raspberrypi/firmware/commit/845eb064cb52af00f2ea33c0c9c54136f664a3e4) for `pi3-disable-bt` and [forum thread discussion](https://www.raspberrypi.org/forums/viewtopic.php?f=107&t=138223)	

Reboot then test serial comms with:

```sh
sudo minicom -D /dev/ttyAMA0 -b38400
```
	
You should see data from emonPi ATmega328, sending serial `v` should result in emonPi returning it's firmware version and config settings. 

To fix SSHD bug (when using the on board WiFi adapter and NO ethernet). [Forum thread](https://openenergymonitor.org/emon/node/12566). Edit `/etc/ssh/sshd_config` and append:

```
IPQoS cs0 cs0
```

## Install mosquitto MQTT

```sh
wget -qO - http://repo.mosquitto.org/debian/mosquitto-repo.gpg.key | sudo apt-key add -
wget -qO - http://repo.mosquitto.org/debian/mosquitto-jessie.list | sudo tee /etc/apt/sources.list.d/mosquitto-jessie.list
sudo apt-get update
sudo apt-get install mosquitto mosquitto-clients libmosquitto-dev -y
```

Turn off Mosquitto persistence and enable authentication:

```sh
sudo nano /etc/mosquitto/mosquitto.conf
```

Set `persistence false` and add the lines:

```
allow_anonymous false
password_file /etc/mosquitto/passwd
```

Create a password file for MQTT user `emonpi` with:

```sh
sudo mosquitto_passwd -c /etc/mosquitto/passwd emonpi
```

Enter password `emonpimqtt2016` (default)

```sh
sudo chmod 640 /etc/mosquitto/passwd
```

**Test MQTT**

Open *another shell window* to subscribe to a test topic:

```sh
mosquitto_sub -v -u 'emonpi' -P 'emonpimqtt2016' -t 'test/topic'
```

Publish to the test topic :

```sh
mosquitto_pub -u 'emonpi' -P 'emonpimqtt2016' -t 'test/topic' -m 'helloWorld'
```
	
If all is working we should see `helloWord`

## Install emonHub

Install dependencies:

```sh
sudo apt-get install -y python-pip python-serial python-configobj
sudo pip install paho-mqtt pydispatcher
```

Install emonHub:

```sh
git clone https://github.com/openenergymonitor/emonhub.git && emonhub/install
```

```sh
sudo mv ~/data/emonhub.conf ~/emonhub/conf/emonpi.default.emonhub.conf
sudo ln -s ~/emonhub/conf/emonpi.default.emonhub.conf ~/data/emonhub.conf
sudo service emonhub start
```

Check log file:

```sh
tail /var/log/emonhub/emonhub.log
```

We can check data is being posted to MQTT by subscribing to the base topic `emon/#` if new node variable MQTT topic structure is used or `emonhub/#` if old MQTT CSV topic structure is used

```sh
mosquitto_sub -v -u 'emonpi' -P 'emonpimqtt2016' -t 'emon/#'
```

## Home Assistant

From [here](https://home-assistant.io/getting-started/installation-raspberry-pi/)

Install dependencies:

```sh
sudo apt-get install -y python3 python3-venv python3-pip libyaml-dev
```

Create user:

```sh
sudo useradd -rm hass
```

Create installation folder:

```sh
cd /srv
sudo mkdir hass
sudo chown hass:hass hass
```

Create virtual environment:

```sh
sudo su -s /bin/bash hass
cd /srv/hass
python3 -m venv virtualenv
source /srv/hass/virtualenv/bin/activate
```

Install Home Assistant:

```sh
pip3 install homeassistant
```

Create start script:

```sh
su -c 'cat <<EOF >> /etc/systemd/system/home-assistant@hass.service
[Unit]
Description=Home Assistant
After=network.target

[Service]
Type=simple
User=%i
ExecStart=/srv/hass/virtualenv/bin/hass --runner
SendSIGKILL=no
RestartForceExitStatus=100

[Install]
WantedBy=multi-user.target
EOF'
```

Reload systemd:

```sh
sudo systemctl --system daemon-reload
sudo systemctl enable home-assistant@hass
sudo systemctl start home-assistant@hass
```

To check the status:

```sh
sudo systemctl status home-assistant@hass -l
```

To see the logs, the user needs to belong to the group systemd-journal:

```sh
sudo usermod -a -G systemd-journal pi
```

And run the following command:

```sh
journalctl -f -u home-assistant@hass
```

## Z-Wave support for Home Assistant

Based on the tutorial at https://home-assistant.io/getting-started/z-wave/

Install requirements:

```sh
sudo apt-get install cython3 libudev-dev python3-sphinx python3-setuptools checkinstall
```

Activate the virtualenv for Home Assistant with the user `hass`:

```sh
sudo su hass
cd /srv/hass/
source /srv/hass/virtualenv/bin/activate
```

Upgrade cython (this will take some time):

```sh
sudo pip3 install --upgrade cython
```

Install OpenZWave:

```sh
git clone https://github.com/OpenZWave/python-openzwave.git
cd python-openzwave
git checkout python3
PYTHON_EXEC=$(which python3) make build
sudo PYTHON_EXEC=$(which python3) make install
```

Setup udev alias for the USB stick:

Get the vendor, product and serial for your device with the following commands:

```sh
lsusb
Bus 001 Device 008: ID 0658:0200 Sigma Designs, Inc.
...

udevadm info -a -n /dev/ttyACM0 | grep '{serial}' | head -n1
    ATTRS{serial}=="3f980000.usb"
```

Add a rule so the serial port for the Z-Wave USB can be accessed through `/dev/zwave`:

```sh
sudo sh -c 'echo SUBSYSTEM==\"tty\", ATTRS{idVendor}==\"0658\", ATTRS{idProduct}==\"0200\", SYMLINK+=\"zwave\" >/etc/udev/rules.d/90-zwave.rules'
```

Adding security devices:

Edit your `./openzwave/config/options.xml` file:

```
  <!-- <Option name="NetworkKey" value="0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08, 0x09, 0x0A, 0x0B, 0x0C, 0x0D, 0x0E, 0x0F 0x10" /> -->
```

Uncomment the line:

```
   <Option name="NetworkKey" value="0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08, 0x09, 0x0A, 0x0B, 0x0C, 0x0D, 0x0E, 0x0F, 0x10" />
```

You can replace these values with your own 16 byte network key. For more information on this process see the Open-Zwave wiki article [Adding Security Devices to OZW](https://github.com/OpenZWave/open-zwave/wiki/Adding-Security-Devices-to-OZW).
