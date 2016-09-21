
![IO expansion board for Edison](image/dfr0338.jpg "wikilink")

Introduction
------------

IO expansion board for Edison is a multi-purpose, all-in-one development platform based on Intel Edison and Arduino SoC. IO expansion board for Edison is compatible with Arduino open source platform and Linux, and supports Java and C development environment. It can also be used as a standalone communication platform for software like flash, processing, Max/MSP and VVVV.

Application
-----------

-   Digital I/O pins :D0-D13
-   PWM Output interface :4 (Digital pins D3, D5, D6 and D9)
-   Support USB power and external power supply switch
-   Support 1 x I2C interface
-   Support Broadcom 43340 802.11 a/b/g/n dual band (2.4G and 5GHz) WiFi
-   Support Bluetooth 4.0

Pinout Diagram
--------------

![IO expansion board for Edison Controller](image/dfr0338_pinout.png "wikilink")

Tutorial
------------


### IO expansion board for Edison Quick Start

#### The Construction of the Hardware Environment

Part List:

-   IO expansion board x1
-   Edison module x1
-   micro USB x1
-   Computer x1

##### Hardware Connection Diagram

![Hardware Connection Diagram](image/dfr0338_pc_connection1.jpg "wikilink")

#### The Construction of the Software Environment

##### Software Environment

##### Operating System

**Windows 8.1**

##### Compile Environment

**A.Edison Arduion IDE**
Download [Edison Arduion IDE(winwos version)](https://communities.intel.com/docs/DOC-23242)
Extract to your local folder.

    NOTE: There is a bug with Edison Arduion IDE, you have to change your PC location to U.S to avoid IDE FC.

Control Panel--&gt;Change data, time or number formats--&gt;Format--&gt;English(United States) ![center](image/dfr0331_postition.png "wikilink")

Open Edison Arduion IDE
**B.Install Driver**
Download [FTDI drivers](http://www.ftdichip.com/Drivers/CDM/CDM%20v2.10.00%20WHQL%20Certified.exe)
Install CDM v2.10.00 WHQL Certified.exe ![center](image/dfr0331_driver1.png "wikilink")
![center](image/dfr0331_driver2.png "wikilink")

Download [Intel Edison Drivers](https://communities.intel.com/docs/DOC-23242) ![center](image/dfr0331_edison_driver.png "wikilink")

Install Edison Driver

![center](image/dfr0331_edison_driver1.png "wikilink")
![center](image/dfr0331_edison_driver2.png "wikilink")
![center](image/dfr0331_edison_driver3.png "wikilink")
Open the Device Manager, and check Device Driver ![center](image/dfr0331_edison_device_manager.png "wikilink")
**C.Quick test with the module**
Open Edison Arduino IDE and open a sample code "Blink"
![center](image/dfr0331_edison_quicktest_blink.png "wikilink")
Select Tools--&gt;Board--&gt;Intel Edison
Select Tools--&gt;Serial Port--&gt;COM xx
![center](image/dfr0331_edison_quicktest_board.png "wikilink")
When the uploading has been finished, the LED will be flashing once a second.

![center](image/dfr0338_io_expansion_shield_for_edison_quicktest_board_blink.jpg "wikilink")
More
------------


![link=<http://www.dfrobot.com/>](image/dfshopping_car1.png "wikilink") get it from [**dfrobot store**](http://www.dfrobot.com/index.php?route=product/product&product_id=1244&search=dfr0338&description=true#.vqx6prwf6uk) or [**dfrobot distributor**](http://www.dfrobot.com/index.php?route=information/distributorslogo).

