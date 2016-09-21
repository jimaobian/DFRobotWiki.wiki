---
title: WiFi Shield For Arduino (SKU:TEL0019)
permalink: /WiFi_Shield_For_Arduino_(SKU:TEL0019)/
---

![](image/TEL0019.jpg "wikilink")

Introduction
------------

This is an easy to use and powerful wifi shield for Arduino. It converts standard serial data to TCP stack.

Pin Allocation
--------------

| Pin       | Function |
|-----------|----------|
| Digital 0 | RX       |
| Digital 1 | TX       |
||

[Shield diagram](http://www.shieldlist.org/dfrobot/wifi)

Use instruction
---------------

For a step by step walkthrough with pictures and screenshots please see the [community tutorial](http://www.dfrobot.com/community/index.php/2011/07/tutorial-dfrobot-wifi-shield-sku-tel0019/)

The wifi shield is actually quite straight away. You can take it as a serial communication device. For arduino code, you only need the following code:

"Serial.print()".

However, before making it work, you need to configure the wifi as standard wifi device. Please take a look at the manual of how to set it up.

<http://www.dfrobot.com/image/data/TEL0019/WIZ610WI_User_Manual_Eng_V1.9.1.pdf>

The easiest way to set it up is using standard Ethernet cable.

1) Connect the wifi shield (plug on the Arduino and powered) to the HUB/Router or PC by using a network cable

2)Make sure your router IP address is something like 192.168.1.x. As the default IP address of WIFI is 192.168.1.254

The default IP address of WIZ610wi is “192.168.1.254”. Your PC’s IP address should start with these three sets of numbers “192.168.1.XXX”. WIZ610wi and PC can be connected through wireless network. Connect to WIZ610wi from PC by using default SSID “WLANAP”

3) Open a web browser on your PC and input “192.168.1.254”, the default IP address of WIZ610wi.

4) A pop up will request you to input your User ID and Password. Default User ID : admin Password : admin

5) And you can follow the instruction on the manual from page 35.

6) You need to set the wifi shield to Client Mode. In this mode, your device act as a client. If you configure PC or application device as DHCP client, Access Point will be the DCHP Server and WIZ610wi doesn’t act as DHCP Server.

7) Input all information that needed to connect to your wireless router such as SSID, password, etc.

8) Then configure your serial setting. Please refer page 37 of the manual. The configuration depends on your application.

9) Restart the wifi shield. And your arduino code can send or receive data as a serial port.

Known Issues
------------

-   The Wifi shield may be not compatible with few 802.11n router (DLink)
-   The wifi shield draws more current than a USB can supply. Supply the Arduino with external power which has at least 1A current.

[category: Product_Manual](/category:_Product_Manual "wikilink") [category: TEL_Series](/category:_TEL_Series "wikilink") [category: Wireless](/category:_Wireless "wikilink") [category: Shields](/category:_Shields "wikilink")