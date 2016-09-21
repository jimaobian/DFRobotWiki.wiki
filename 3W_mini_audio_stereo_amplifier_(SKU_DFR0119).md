---
title: 3W mini audio stereo amplifier (SKU:DFR0119)
permalink: /3W_mini_audio_stereo_amplifier_(SKU:DFR0119)/
---

![](image/DFR0119new.JPG "wikilink")

Introduction
------------

This is a mini stereo amplifier. It is a fully functional, two-channel audio amplifier, comes with electric switcher.

Specifications
--------------

-   Power Supply: DC 3.6-5.5V (DO NOT apply over 5.5V, it damage the chip presently)
-   Output power: 3w+3w (4 ohms)
-   Efficiency: &gt;90%
-   Size: 15.5\*24mm
-   Weight: 7g

Connection Diagram
------------------

![](image/DFR0119Connection.PNG "wikilink")

Sleep Mode:
When the "SW" PIN is low(0V), it will turn off the amplifier's bias circuitry. and enter the sleeping mode.
When the "SW" value is high(5V), it will enter the working mode.

By default (without anything connected to this PIN) it will be HIGH / powered on and in normal operation. If you don't need to turn it off manually, you can leave this pin disconnected like in the wiring diagram picture. This feature is optional and will allow you by software to turn it off, to avoid noise or save power. Note, the picture has a battery for power input, but you can use other power supply at 5V.

Documents
---------

[PAM8403 Datasheet](http://www.dfrobot.com/image/data/DFR0119/pam8403.pdf)

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [3W mini audio stereo amplifier](http://www.dfrobot.com/index.php?route=product/product&filter_name=3W%20mini%20audio%20stereo%20amplifier&product_id=423#.U6EXgPlyDFJ)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Modules](/category:_Modules "wikilink")