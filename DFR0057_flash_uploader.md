---
title: DFR0057 flash uploader
permalink: /DFR0057_flash_uploader/
---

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

![right](image/sdb_v2.2_4.png "wikilink") To power the SDB boards, simply connect the ground wire from your supply to the screw terminal labeled “GND”, and then connect the positive wire from your supply to the screw terminal labeled “+12V”. *NOTE: DO NOT apply voltage over 15V DC.*

### Serial hardware configuration

![RS232/TTL Selection Jumpers](image/sdb_v2.2_5.png "wikilink") The SDB board supports RS232/TTL interface. The RS232/TTL output mode is selected by jumpers. The Flash loader tool should be configured with Parity EVEN, Echo Disabled and Timeout 5. Your COM port and the baud rate 115200 (check jumper selection is right )

Tutorial
--------

![<File:mainConfig.png>](image/mainConfig.png "wikilink") After you have connected Serial, applied power and configured the board you should be able to click next ![<File:targetReady.png>](image/targetReady.png "wikilink") proceed and open the new window to select the new firmware version. ![<File:hexSelect.png>](image/hexSelect.png "wikilink") ![<File:targetList.png>](image/targetList.png "wikilink") ![<File:successUpload.png>](image/successUpload.png "wikilink")

Trouble Shooting
----------------

Other resources
---------------

-   [STM flash tool](http://www.dfrobot.com/image/data/DFR0057/Flash%20Loader%20Demo.rar)
-   [Firmware V2.3 Hex File](http://www.dfrobot.com/image/data/DFR0057/SDB-V23-RS485-19200.zip)

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Sensor/Motor Drive Board - Version 2.3 (SKU:DFR0057)](http://www.dfrobot.com/index.php?route=product/product&keyword=dfr0057&category_id=0&description=1&model=1&product_id=99)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Motor Controllers](/category:_Motor_Controllers "wikilink")