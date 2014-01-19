Currently I am in a stage in which I have implemented the microcontroller software that measures power and communicates with a PC through the USB serial port. I have also developed some Python code that interfaces it and shows graphical information on the screen as you can see in [this post](http://aloneinthehack.blogspot.com.es/2013/04/first-power-measurements.html). The interface with the voltage and intensity signals is based on [OpenEnergyMonitor](http://openenergymonitor.org/) ideas ([AC](http://openenergymonitor.org/emon/buildingblocks/measuring-voltage-with-an-acac-power-adapter) and [CT](http://openenergymonitor.org/emon/buildingblocks/ct-sensors-interface)) but with an important modification. I will transform the signals to the range 0-1.1V instead of the 0-3.3V or 0-5V. The reason is simple. The intensity transceiver that I am going to use, the [SCT-013-030](http://arduino.cc/documents/datasheets/E000020_Non-invasiveAC%20currentSensor30A.pdf), has a burden resistor already included and the output is in the range of 0-1V. As I want to get the maximum resolution I will select the microcontroller internal voltage reference that gives a voltage of 1.1V.

The following steps will be to design the schematics and the PCB and implement the microcontroller software for interfacing the RF transceiver and the communications protocol (ideally just adapting the SWAP source code).

## Shopping links
* [ATmega128-AU](http://www.atmel.com/dyn/resources/prod_documents/doc2545.pdf): [farnell](http://es.farnell.com/atmel/atmega168-20au/ic-mcu-flash-8-bits-16k-tqfp32/dp/9171193)
* [ATmega128A-AU](http://www.farnell.com/datasheets/1693866.pdf): [farnell](http://es.farnell.com/atmel/atmega168a-au/mcu-8bit-avr-16k-flash-32tqfp/dp/1841603)
* [ATmega328-AU](http://www.farnell.com/datasheets/1693866.pdf): [farnell](http://es.farnell.com/atmel/atmega328-au/mcu-8bit-avr-32-k-flash-32tqfp/dp/1972086)
* [Non-invasive AC current sensor (30A max)](http://arduino.cc/documents/datasheets/E000020_Non-invasiveAC%20currentSensor30A.pdf): [arduino store](http://store.arduino.cc/eu/index.php?main_page=product_info&cPath=6_22&products_id=257)
* [1A Low-Dropout Positive
Fixed Voltage Regulators](http://www.onsemi.com/pub_link/Collateral/NCP1117-D.PDF): [farnell](http://es.farnell.com/jsp/search/productdetail.jsp?sku=2112617)
* [MIC5205 150mA Low-Noise LDO Regulator](http://www.micrel.com/_PDF/mic5205.pdf): [farnell](http://es.farnell.com/micrel-semiconductor/mic5205-3-3ym5-tr/ic-ldo-150ma-3-3v-ln-sot23-5/dp/1663083)
* [SMD Switch](http://www.farnell.com/datasheets/578646.pdf): [farnell](http://es.farnell.com/panasonic/evqq2201w/switch-smd-6-5x6x2mm-3-5n/dp/1821259)

## Alternative

As told [here](http://www.panstamp.com/announcements/metergatewayanewapproachforenergymonitoring) the alternative would be to use commercial meters with modbus/RS485 connection from [here](http://www.aliexpress.com/store/910878/search?SearchText=modbus&minPrice=&maxPrice=&filterAllSearch=false&freeShipCountry=)