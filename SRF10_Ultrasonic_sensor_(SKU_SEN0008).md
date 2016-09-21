---
title: SRF10 Ultrasonic sensor (SKU:SEN0008)
permalink: /SRF10_Ultrasonic_sensor_(SKU:SEN0008)/
---

![SRF10 Ultrasonic sensor (SKU:SEN0008)](image/SRF10_Ultrasonic_sensor_1.png "wikilink")

Overview
--------

Communication with the SRF10 ultrasonic rangefinder is via the I2C bus. This is available on popular controllers such as the OOPic and Stamp BS2p, as well as a wide variety of micro-controllers. To the programmer the SRF10 behaves in the same way as the ubiquitous 24xx series eeprom's, except that the I2C address is different. The default shipped address of the SRF10 is 0xE0. It can be changed by the user to any of 16 addresses E0, E2, E4, E6, E8, EA, EC, EE, F0, F2, F4, F6, F8, FA, FC or FE, therefore up to 16 sonar's can be used.

![500px](image/SRF10_Ultrasonic_sensor_2.png "wikilink")

Connections
-----------

The connections to the SRF10 are identical to the SRF08. The "Do Not Connect" pin should be left unconnected. It is actually the CPU MCLR line and is used once only in our workshop to program the PIC16F87 on-board after assembly, and has an internal pull-up resistor. The SCL and SDA lines should each have a pull-up resistor to +5v somewhere on the I2C bus. You only need one pair of resistors, not a pair for every module. They are normally located with the bus master rather than the slaves. The SRF10 is always a slave - never a bus master. If you need them, I recommend 1.8k resistors. Some modules such as the OOPic already have pull-up resistors and you do not need to add any more.

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [SRF10 Ultrasonic sensor (SKU:SEN0008)](http://www.dfrobot.com/index.php?route=product/product&filter_name=SEN0008&product_id=362)
Original Links: <http://www.robot-electronics.co.uk/htm/srf10tech.htm>

[category: Product Manual](/category:_Product_Manual "wikilink") [category: SEN Series](/category:_SEN_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink")