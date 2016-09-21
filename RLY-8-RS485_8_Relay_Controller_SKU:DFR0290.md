---
title: RLY-8-RS485 8 Relay Controller SKU:DFR0290
permalink: /RLY-8-RS485_8_Relay_Controller_SKU:DFR0290/
---

![RLY-8-RS485 8 Relay Controller](image/DFR0290.jpg "wikilink")

Introduction
------------

The RLY-8 is a network relay controller with open source communication protocol. It integrates 8 channel relays and each relay could stand 277VAC-10A or 125VAC-12A power. Meanwhile most of the household appliances are under 250VAC, it means you could use it almost everywhere.
The RLY-8 is using STM32 microcontroller. It supports 2 types of power supply: Wall adapter or PoE ([Power over Ethernet](https://en.wikipedia.org/wiki/Power_over_Ethernet)) power supply. You could reduce its connection cable via PoE power supply. In addition, you also could control it via RS485 port or TCP/IP protocol. And RS485 and JSON protocol has been opened on the website.
This Ethernet relays are really great for IoT projects - with 8 relays, you have plenty of scope to try different things. Like a remote control light, a autoflowering greenhouse. With the open source protocol, you could add it in plenty of things you can do with this besides, just use your imagination!

Specification
-------------

-   Operating Voltage: DC:7-23V
-   Relay number: 8
-   Data Communication: Ethernet/RS485
-   Network Configuration: Supports DHCP and Static IP
-   Power Consumption: Max 3.5W
-   Maximum Control: 277VAC-10A/125VAC-12A
-   Control Mode: Ethernet/RS485
-   Factory Settings: IP: 192.168.1.10 (port: 2000)
-   Working Temperature: -30~85℃
-   Weight: 530g
-   Size: 145mm \* 90mm \* 40mm (5.7in \* 3.5in \* 1.6in)

Tutorial
--------

### Requirements

-   **Hardware**
    -   POE relay x1
    -   PC X1
    -   USB to RS485 transfer line or ethernet cable
    -   POE Ethernet switch or ordinary Ethernet switch

<!-- -->

-   **Software**
    -   PC Software (Windows) [Click to Download](https://github.com/nxcosa/RLY-8-Relay-Controller)

### Connection Diagram

RLY-8-PoE-RS485 supports 2 types of control mode: **Ethernet** and **RS485**
In this section, we will introduce some typical connection:

-   **Ethernet**

![800px](image/DFR0290-CON1.png "wikilink")

|                                                                                                                                                                                                                                      |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **NOTE**: If you directly connect to the computer, you will need to set a static IP. Going by RLY factory settings, you can set your computer IP to 192.168.1.x(x is 0~254 except 10), Subnetmask 255.255.255.0, gateway 192.168.1.1 |

-   RS485 BUS

![800px](image/DFR0290-CON2.png "wikilink")

### PC Control of POE Relay

#### Open the Software

![500px](image/DFR0290-EXE1.png "wikilink")

#### Select the network, and then select the network Control button, enter the network control interface

![500px](image/DFR0290-EXE2.png "wikilink")

|                                                                                                                         |
|-------------------------------------------------------------------------------------------------------------------------|
| **NOTE**: It may take some time when the RLY-8 has just been powered on, please be patient waiting for the network list |

#### Network Control of POE Relay

![700px](image/DFR0290-EXE3.png "wikilink")

|                                                                                                                           |
|---------------------------------------------------------------------------------------------------------------------------|
| **NOTE**: It is recommended to click the "Get Status" button to get the current state when you want to control the relay. |

#### Control the POE relay with RS485 BUS

![500px](image/DFR0290-EXE5.png "wikilink")
![500px](image/DFR0290-EXE4.png "wikilink")
### Reset and Restore Factory Settings
 To reset the factory default settings, hold the reset button until the lights begin to flash.
![600px](image/DFR0290-RESTART.png "wikilink")

## Control


![600px](image/RLY-8-reasult.png "wikilink")
![600px](image/RLY-8-reasult1.jpg "wikilink")

FAQ
---

|                                                                        |
|------------------------------------------------------------------------|
| '''Q1. '''Some general Arduino Problems/ FAQ/ Tips, very good to know. |


'''A. '''Clike [the topic link](http://www.dfrobot.com/forum/viewtopic.php?f=8&t=1869&p=8624#p8624) on DFRobot Forum.

|                                                                                                                                                                                        |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| '''Q2. '''The RELY-8-POE-EN.pdf document (below) describes using JSON messages to set and get relay states. I am trying to get this to work but I am unsure how. Is there sample code? |


'''A. '''This open source protocal is for advanced JSON users, if you know JSON well, you could use the JSON command by connecting the Relay Controller to TCP port2000. If not, here is an [official introduce about JSON](http://json.org/), and you could google more tutorial about JSON if you want to develope your own software to use this relay controller. BTW, we have passed test on Telnet (PuTTY) and TCP/IP Net Assistant, [clike to download TCP/IP Net Assistant](http://www.cmsoft.cn/getware.php?id=205&id2=361).

{|style="background-color:\#FCF8E3;color:\#8A6D3B;000;" |style="padding: 10px;"| For any questions/advice/cool ideas to share, please visit [**DFRobot Forum**](http://www.dfrobot.com/forum/). |}

More
----

-   [PC Software](https://github.com/nxcosa/RLY-8-Relay-Controller/raw/master/RLY-8%20software.rar)
-   [USB/RS485 and JSON Communication protocol](https://github.com/nxcosa/RLY-8-Relay-Controller/raw/master/RELY-8-POE-EN.pdf)
-   [Relay-8 Github](https://github.com/nxcosa/RLY-8-Relay-Controller)

![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Shop online at the [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&product_id=1388&search=DFR0290&description=true#.VsK4VPmF6Uk) or [**DFRobot Distributor**](http://www.dfrobot.com/index.php?route=information/distributorslogo).

