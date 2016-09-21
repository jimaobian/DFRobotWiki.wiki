---
title: Arduino Ethernet Shield (SKU: DFR0084)
permalink: /Arduino_Ethernet_Shield_(SKU:_DFR0084)/
---

![Arduino Ethernet Shield (SKU: DFR0084)](image/Arduino_Ethernet_Shield.jpg "wikilink")

Introduction
------------

The Arduino Ethernet Shield allows an Arduino board to connect to the internet. It is based on the Wiznet W5100 ethernet chip. The Wiznet W5100 provides a network (IP) stack capable of both TCP and UDP. It supports up to four simultaneous socket connections. Use the Ethernet library to write sketches which connect to the internet using the shield.

Please note that the current design of the ethernet shield is not compatible with the Arduino Mega.

The ethernet shield connects to an Arduino board using long wire-wrap headers which extend through the shield. This keeps the pin layout intact and allows another shield to be stacked on top.

Arduino uses digital pins 10, 11, 12, and 13 (SPI) to communicate with the W5100 on the ethernet shield. These pins cannot be used for general i/o.

The shield provides a standard RJ45 ethernet jack.

The reset button on the shield resets both the W5100 and the Arduino board.

The shield contains a number of informational LEDs:

-   PWR: indicates that the board and shield are powered
-   LINK: indicates the presence of a network link and flashes when the shield transmits or receives data
-   FULLD: indicates that the network connection is full duplex
-   100M: indicates the presence of a 100 Mb/s network connection (as opposed to 10 Mb/s)
-   RX: flashes when the shield receives data
-   TX: flashes when the shield sends data
-   COLL: flashes when network collisions are detected

The solder jumper marked "INT" can be connected to allow the Arduino board to receive interrupt-driven notification of events from the W5100, but this is not supported by the Ethernet library. The jumper connects the INT pin of the W5100 to digital pin 2 of the Arduino.

The SD card slot on the shield is not supported by the Arduino software.

Documents
---------

-   [Ethernet Library Reference](http://arduino.cc/en/Reference/Ethernet)

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Arduino Ethernet Shield (SKU: DFR0084)](http://www.dfrobot.com/index.php?route=product/product&keyword=DFR0084&category_id=0&description=1&model=1&product_id=169)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Shields](/category:_Shields "wikilink")