This is an indoor node measuring ambient temperature. It is desirable to be very cheap and with low power usage as there could be many nodes spread across the home rooms.

## Constraints

* Very low power usage
* Work at 3.3V
* The minimum amount of 1.2V batteries
* Small and easy to put into a case
* The case should be easy to open to replace the battery
* Use the [DS18B20](http://datasheets.maximintegrated.com/en/ds/DS18B20.pdf) temperature sensor
* Cheap microcontroller, any of
  - [ATtiny84](http://www.atmel.com/Images/8006S.pdf)
  - [ATtiny84A](http://www.atmel.com/Images/8183S.pdf)
  - [ATmega168](http://www.atmel.com/Images/2545S.pdf)
  - [ATmega328](http://www.atmel.com/Images/Atmel-8271-8-bit-AVR-Microcontroller-ATmega48A-48PA-88A-88PA-168A-168PA-328-328P_datasheet_Summary.pdf)

Example of a battery low power device: http://www.panstamp.com/products/battery-board

## Shopping links

* **DS18B20**: [DealeXtreme](http://dx.com/es/p/ds18b20-temperature-sensor-black-silver-143929)
* **Arduino Pro Mini 3.3V**: [DealeXtreme](http://dx.com/es/p/pro-mini-atmega328-3-3v-8m-microcontroller-board-for-arduino-blue-156957)
* [150mA Low-Noise LDO Regulator](http://www.micrel.com/_PDF/mic5205.pdf): [farnell](http://es.farnell.com/micrel-semiconductor/mic5205-3-3ym5-tr/ic-ldo-150ma-3-3v-ln-sot23-5/dp/1663083)
* **TODO**: Put links to Farnell or any other cheap site with low shipping costs for: microcontrollers, case

## SWAP Registers

* Battery voltage [R]
* Temperature [R]
* Memory size for temperature measurements [R]
* Temperature interval time (seconds) [R/W]
* Last N temperature measurements (N will depend on the memory of the micro and the temperature interval time) [R]