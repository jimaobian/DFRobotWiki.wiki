---
title: Laser Photoelectric Switch (SKU: FIT0319)
permalink: /Laser_Photoelectric_Switch_(SKU:_FIT0319)/
---

![Laser Photoelectric Switch (SKU:FIT0319)](image/Laser_Photoelectric_Switch.jpg "wikilink")

Introduction
------------

The **laser photoelectric switch** is a photoelectric switch that is composed of emitter and receptor.The emitter consists of a laser diode,and the laser has the characteristics of high precision, good orientation etc.The receptor consists of a photoelectric element.When receiving the laser pulse, the built-in light conducting.The emitter and receptor can assemble a detector. It can be directly compatible with Arduino to develop related products .Of course,it is also very suitable for photoelectric counting, security, ultra-high vehicle overrun detection etc.

## Specifications


-   Model: GAB100M-AK
-   Output:NPN NO
-   Lasers safety class: 3R
-   Voltage: 5V DC
-   Power(Emitter): 30mW
-   Frequency: 300Hz
-   Pointing Angle: 3°
-   Corresponding Time: &lt; 5ms
-   Detection Range: 65m
-   Working temperature: -20- 80℃
-   Working relative humility: 35～95%, RH
-   Protection grade: IP66
-   Size: 65\*M18 (mm)
-   Length of cable: about 120cm

:{|style="background-color:\#F2DEDE; color:\#B84442; padding:5px;" |-style="vertical-align:top;" |![50px](image/warning_eyehazardous.png "wikilink") |style="float:left; margin-left: 10px;"|

Class 3R are usually up to 5 mW and involve a small risk of eye damage within the time of the blink reflex. Staring into such a beam for several seconds is likely to cause damage to a spot on the retina.

|}

Connection Diagram
------------------

![ Laser Photoelectric Switch](image/laser.png "wikilink")

The output pin of the laser photoelectric switch is connected to pin 10 of the Arduino board.The LED on 13 pin will reflect the state of the output pin.Try to block the laser and watch the effect.
<font color="#FF0000">**The Receptor will output high level when it detects laser signal.**</font>

Sample Code
-----------

``` cpp
// #
// # Editor     : YouYou from DFRobot
// # Date       : 17.05.2013

// # Product name: Laser Photoelectric Switch
// # Product SKU : FIT0319
// # Version     : 1.0

// # Description:
// # The LED on 13 pin will reflect the state of the output pin of the laser photoelectric switch.

// # Connection:
// #        output pin(black) -- Arduino digital pin 10
// #        VCC pin(brown) -- VCC(+5V)
// #        GND pin(blue) -- GND(0V)

int led = 13;
int laser_out = 10;
void setup()
{
   pinMode(led,OUTPUT);
   pinMode(laser_out,INPUT);
}
void loop()
{
   digitalWrite(led,digitalRead(laser_out));
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Laser Photoelectric Switch(SKU:FIT0319)](http://www.dfrobot.com/index.php?route=product/product&filter_name=FIT0319&product_id=934#.UYhlpSOS2M8)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: FIT Series](/category:_FIT_Series "wikilink") [category: Hardware-Mechanical](/category:_Hardware-Mechanical "wikilink")