
Introduction
------------

If you want to update a new version of the firmware here is what you need to do

Pin out diagram
---------------

![SDB Pin out Diagram](image/sdb_v2.2_2.png "wikilink")

Pin Definition
--------------

Select boot loader pins J13, position 1-2. It is not marked on the Diagram but its right on top of the micro controller.

### Applying Power

![right](image/sdb_v2.2_4.png "wikilink") to power the sdb boards, simply connect the ground wire from your supply to the screw terminal labeled “gnd”, and then connect the positive wire from your supply to the screw terminal labeled “+12v”. *nOTE: DO NOT apply voltage over 15V DC.*

### Serial hardware configuration

![RS232/TTL Selection Jumpers](image/sdb_v2.2_5.png "wikilink") the sdb board supports rs232/ttl interface. the rs232/ttl output mode is selected by jumpers. the flash loader tool should be configured with parity even, echo disabled and timeout 5. your COM port and the baud rate 115200 (check jumper selection is right )

Tutorial
--------

![<File:mainConfig.png>](image/mainconfig.png "wikilink") after you have connected serial, applied power and configured the board you should be able to click next ![<file:targetready.png>](image/targetready.png "wikilink") proceed and open the new window to select the new firmware version. ![<file:hexselect.png>](image/hexselect.png "wikilink") ![<file:targetlist.png>](image/targetlist.png "wikilink") ![<file:successupload.png>](image/successupload.png "wikilink")

Trouble Shooting
----------------

Other resources
---------------

-   [STM flash tool](http://www.dfrobot.com/image/data/DFR0057/Flash%20Loader%20Demo.rar)
-   [Firmware V2.3 Hex File](http://www.dfrobot.com/image/data/DFR0057/SDB-V23-RS485-19200.zip)

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") shopping [sensor/motor drive board - version 2.3 (sku:dfr0057)](http://www.dfrobot.com/index.php?route=product/product&keyword=dfr0057&category_id=0&description=1&model=1&product_id=99)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Motor Controllers](/category:_Motor_Controllers "wikilink")