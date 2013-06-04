This is an outdoor node measuring external temperature, humidity and daylight. It is desirable to have low power usage.

## Constraints

* Very low power usage
* Work at 3.3V
* The minimum amount of 1.2V batteries
* Small and easy to put into a case
* The case should be easy to open to replace the battery
* Use the [DS18B20](http://datasheets.maximintegrated.com/en/ds/DS18B20.pdf) temperature sensor ???
* Use the DHT11 or DHT22 humidity and temperature sensor
* Cheap microcontroller, any of
  - [ATtiny84](http://www.atmel.com/Images/8006S.pdf)
  - [ATtiny84A](http://www.atmel.com/Images/8183S.pdf)
  - [ATmega168](http://www.atmel.com/Images/2545S.pdf)
  - [ATmega328](http://www.atmel.com/Images/Atmel-8271-8-bit-AVR-Microcontroller-ATmega48A-48PA-88A-88PA-168A-168PA-328-328P_datasheet_Summary.pdf)
* Light resistor attached to an ADC pin is enough to measure daylight ??? 

## Shopping links

* **DS18B20**: [DealeXtreme](http://dx.com/es/p/ds18b20-temperature-sensor-black-silver-143929)
* **Arduino Pro Mini 3.3V**: [DealeXtreme](http://dx.com/es/p/pro-mini-atmega328-3-3v-8m-microcontroller-board-for-arduino-blue-156957)
* **DHT11**: [1](http://dx.com/p/digital-temperature-and-humidity-sensor-module-blue-3-3v-5v-193260), [2](http://dx.com/es/p/meeeno-dht11-electronic-bricks-temperature-humidity-sensor-module-orange-214232), [3](http://dx.com/p/dht11-temperature-humidity-sensor-module-blue-152481)
* **DHT22**: [1](http://dx.com/es/p/dht22-2302-digital-temperature-and-humidity-sensor-module-184847), [2](http://dx.com/p/arduino-dht11-digital-temperature-humidity-sensor-138531)
* [150mA Low-Noise LDO Regulator](http://www.micrel.com/_PDF/mic5205.pdf): [farnell](http://es.farnell.com/micrel-semiconductor/mic5205-3-3ym5-tr/ic-ldo-150ma-3-3v-ln-sot23-5/dp/1663083)
* **TODO**: Put links to Farnell or any other cheap site with low shipping costs for: humidity sensors, light resistor, microcontrollers, case

## SWAP Registers

* Battery voltage [R]
* Temperature and humidity [R]
* Memory size for measurements [R]
* Measurement interval time (seconds) [R/W]
* Last N measurements (N will depend on the memory of the micro and the measurement interval time) [R]