---
title: Raspberry Pi RTC Module SKU: DFR0386
permalink: /Raspberry_Pi_RTC_Module_SKU:_DFR0386/
---

Introduction
------------

The RTC module is specifically designed for Raspberry Pi. It communicated with Raspberry Pi through I2C bus. There is a Maxim DS1307 and CR1220 button cell on the board to keep the real time for a long time after the Raspberry Pi has it's powerdown. Set a serial port, TTL convenient way online debugging.

Specification
-------------

=

-   RTC module: DS1307
-   Battery model: CR1220 button cell
-   Opearting Voltage: 5V
-   I2C address: 0x68
-   Clock precision: ±2ppm (0~40°C)
-   Unit information: Second, Minute, Date, Week, Month and Year
-   Two calendar clock
-   Operating temperature: -10°C至+85°C
-   Compatible with Raspberry Pi B/A+/B+/2B
-   Interface: 2\*5p 2.54mm

Dimension
---------

![center](image/DFR0386_dimension.png "wikilink")

HOW TO USE
----------

### Connection

-   Connect the module to your Pi

![center](image/DFR0386_connection_1.png "wikilink")
![center](image/DFR0386_connection_2.jpg "wikilink")
\*The module leads to the TX&RX pins, you could set the information via this port. ![center](image/DFR0386_connection_3.png "wikilink")
![center](image/DFR0386_connection_4.png "wikilink")

|                                                                                                                   |
|-------------------------------------------------------------------------------------------------------------------|
| **NOTE**: DO NOT power it again if the Raspberry Pi has been powered, or it will damage the module and Raspberry. |

### Test

-   1. Input "sudo raspi-config" to Open Raspberry Pi I2C interface

![center](image/DFR0386_tutorial_1.png "wikilink")

-   2. Select "Advanced Options"

![center](image/DFR0386_tutorial_2.png "wikilink")

-   3. Select "I2C"

![center](image/DFR0386_tutorial_3.png "wikilink")

-   4. Select "YES"

![center](image/DFR0386_tutorial_4.png "wikilink")

-   5. Input "sudo vim.tiny /etc/modules" to add the module

![center](image/DFR0386_tutorial_5.png "wikilink")

-   6. Add "i2c-dev" device

![center](image/DFR0386_tutorial_6.png "wikilink")

-   7. Install I2C tools, input "sudo apt-get install i2c-tools"

![center](image/DFR0386_tutorial_7.png "wikilink")

-   8. Input "sudo reboot" to reboot Raspberry Pi; Input "sudo i2cdetect-y1" after a reboot. If everything goes well, the module will be detected normally.

![center](image/DFR0386_tutorial_8.png "wikilink")

-   9. Input "sudo su--" to get "root"; input "modprobe i2c-dev" to load I2C device.

![center](image/DFR0386_tutorial_9.png "wikilink")

-   10. Input "echo "ds1307 0x68" &gt;/sys/class/i2c-adapter/i2c-1/new_device" to load to Raspberry Pi system I2C device.

![center](image/DFR0386_tutorial_10.png "wikilink")

-   11. Now you can use "hwclock" command to use this module, refer to "man hwclock" for more details.

"hwclock -r" Get RTC module time
"hwclock -w" Set system time ![center](image/DFR0386_tutorial_11.png "wikilink")

More
----

![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Get it from \[StoreLink **DFRobot Store**\] or [**DFRobot Distributor**](http://www.dfrobot.com/index.php?route=information/distributorslogo).

