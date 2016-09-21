---
title: High Accuracy Dual Axis Inclinometer Sensor (Arduino Gadgeteer Compatible) (SKU:TOY0048)
permalink: /High_Accuracy_Dual_Axis_Inclinometer_Sensor_(Arduino_Gadgeteer_Compatible)_(SKU:TOY0048)/
---

![ Dual Axis Inclinometer Sensor](image/TOY0048pic.jpg "wikilink")

Introduction
------------

This gradienter module is based on the SCA100T-D2 chip, which provides instrumentation grade performance for leveling applications.The measuring axis of the sensing elements are parallel to the mounting plane and orthogonal to each other. Benefiting from its low temperature dependency, high resolution and low noise, together a with robust sensing element design, the SCA100T the ideal choice for leveling instruments.
Specification
------------


-   Microcontroller: ATmega8
-   Power Supply: 5V
-   .NET Gadgeteer Compatible
-   Dual axis inclination measurement (X and Y)
-   Measuring ranges:± 90°
-   resolution: 0.0035°(10 Hz BW, analog output)
-   Ratiometric analog voltage outputs
-   Digital SPI inclination and temperature output
-   High stability over temperature and time
-   Comprehensive failure detection features
-   True self test by deflecting the sensing elements’ proof mass by electrostatic force.
-   Continuous sensing element interconnection failure check.
-   Continuous memory parity check.
-   Size: 42\*42mm

User Guide
----------

### Arduino Connection Diagram

![ Arduino connection Diagram](image/TOY0048connection.png "wikilink")

### Pin Number

1 DTR
2 TX——RX(Arduino)
3 RX——TX(Arduino)
4 VCC(5V)——VCC(Arduino)
5 NC
6 GND——GND(Arduino)

### Tutorial

-   1 When it begins to work, all Led will be turned on.
-   2 The moving direction will be opposite to the tilt direction, when you tilt the module.
-   3 The serial port communication testing command formal.

### Command A（Output the processed value）

Command：（Hexadecimal）

|        |         |           |
|:------:|:-------:|:---------:|
| Header | Command | Check sum |
|  55 AA |    01   |     FE    |

Return：（hexadecimal）

|        |                                     |                |                 |                                     |                |                 |             |           |
|:------:|:-----------------------------------:|:--------------:|:---------------:|:-----------------------------------:|:--------------:|:---------------:|:-----------:|:---------:|
|  55 AA |                  FF                 |       01       |        19       |                  00                 |       00       |        2D       |      21     |     14    |
| Hearer | X sign bit positive 00，negative FF | First interger | Second decimals | Y sign bit positive 00，negative FF | First interger | Second decimals | Temperature | Check sum |

### Command B（Output original value ）

Command：（Hexadecimal）

|        |         |           |
|:------:|:-------:|:---------:|
| Header | Command | Check sum |
|  55 AA |    02   |     FD    |

Return：（Hexadecimal）

|        |               |              |               |              |             |           |
|:------:|:-------------:|:------------:|:-------------:|:------------:|:-----------:|:---------:|
|  55 AA |       04      |      02      |       04      |      09      |      A4     |     50    |
| Header | X high 8 bits | X low 8 bits | Y high 8 bits | Y low 8 bits | Temperature | Check sum |

Related Documents
-----------------

[Schematic](http://www.dfrobot.com.cn/images/upload/File/20131230162656t5yj5i.pdf)

[Arduino Sample code](http://www.dfrobot.com.cn/images/upload/File/20131230162716y9kt1i.rar)

[sca100t D02 datasheet](http://www.dfrobot.com.cn/images/upload/File/201312301627301858vh.pdf)

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [High Accuracy Dual Axis Inclinometer Sensor (SKU:TOY0048)](http://www.dfrobot.com/index.php?route=product/product&filter_name=toy0048&product_id=1079#.Uv2NPPlyDFI)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Module](/category:_Module "wikilink")

[category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")