---
title: Arduino Nano IO Shield (SKU: DFR0012)
permalink: /Arduino_Nano_IO_Shield_(SKU:_DFR0012)/
---

![DFRduino Nano IO Shield (SKU: DFR0012)](image/DFR0012_Arduino_Nano_IO_Shield.jpg "wikilink")
Introduction
------------


The Arduino Nano I/O Shield acts as a expansion board for the Arduino Nano and DFRduino Nano microcontrollers. There are several different options for power input. The form factor of the Nano I/O Shield board is the same as the Arduino UNO/Leonardo. In addition, each pinout includes 5V and GND pins for easy connection to sensors or servos. This unit comes fully assembled. The board also has a space specifically for the DFRobot [bluetooth module](http://www.dfrobot.com/index.php?route=product/product&product_id=360&search=bluetooth&description=true) and [ACP220 module](http://www.dfrobot.com/index.php?route=product/product&product_id=57&search=apc220&description=true). Several I2C pins are also exposed.

Diagram
-------

![DFRduino Nano IO Shield V1.1](image/DFR0012_DFRduino_nano_shield_pinout.jpg "wikilink")

1.  APC/Bluetooth module serial jumper caps: When you make a program with Nano which is using Atmega328 chip, please remove the wireless device, or remove "TX" and "RX" jumper caps
2.  Nano Switch: The Nano shield is compatible with our Nano V3 and Nano V4. Since the difference the IIC interface, we add a switch on the shield, you could select the right board with the right IIC pins

<!-- -->

    NOTE:
    There are three jumper caps on the shield (APC/Bluetooth module serial jumper caps).
    When you want to power the shield with usb cable, please move 'GND' jumper cap to Servo power selection port.
    When you want to use external servo power, please move the jumper cap back.
    Or it will damage your microcontroller

Compatible List
---------------

-   Arduino Nano
-   [DFRduino Nano V3](http://www.dfrobot.com/index.php?route=product/product&product_id=67&search=arduino+nano&description=true&category_id=48&page=2)
-   [DFRduino Nano V4](http://www.dfrobot.com/index.php?route=product/product&product_id=786&search=arduino+nano&description=true&category_id=48&page=5)
-   [Bluno Nano](http://www.dfrobot.com/index.php?route=product/product&product_id=1122&search=nano&description=true)
-   Any Nano microcontroller which have the same pinout as Arduino Nano

Document
--------

-   [Arduino Nano I/O Shield V1.1 Schematic](https://github.com/Arduinolibrary/DFRobot_Nano_shield/raw/master/Nano%20Expansion%20V1.1.pdf)

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Arduino Nano IO Shield (SKU: DFR0012)](http://www.dfrobot.com/index.php?route=product/product&keyword=DFR0012&category_id=0&description=1&model=1&product_id=68)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Shields](/category:_Shields "wikilink")