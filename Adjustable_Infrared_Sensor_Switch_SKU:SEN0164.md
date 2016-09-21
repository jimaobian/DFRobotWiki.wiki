---
title: Adjustable Infrared Sensor Switch SKU:SEN0164
permalink: /Adjustable_Infrared_Sensor_Switch_SKU:SEN0164/
---

![Adjustable Infrared Sensor Switch](image/Sen0164.JPG "wikilink")

Introduction
------------

This adjustable infrared sensor features a high-sensitivity photoreflector to perform distance detection function,ranging from 3cm to 50cm. When the infrared light emitted by the emitter gets reflected on a surface that blocked it, the phototransistor can pick up the signal for distance calculation. Also a potentiometer for adjustment is arranged for easy and clear use. Compared with regular infrared sensor switch,it has advantages in distance, low interference by visible light, affordable, easy to assemble, easy to use, and can be widely used in robot obstacle avoidance, assembly lines and many other occasions.

The obstacle detection distance can be adjusted with a potentiometer in copper screw, once done adjusting(e.g. max 60cm), the sensor will output low flat within the effective distance (e.g. obstructions at 40cm & 10cm ) to the microcontroller.

Specification
-------------

-   Power supply: 5V
-   Control Outout：100mA when supply 5V
-   Circuit consume： &lt;25mA
-   Response time: &lt;2ms
-   Direction: ≤15°
-   Range: 3~50cm adjustable for opacity and transparent objects
-   Shell marterial:plastic
-   A low voltage output will be given when a object is in its detecting scope
-   When connect to MCU pins, you need to add an 1~10K Ohm resistor for pull-up
-   Sharp： 30mm(length) x 20mm(wide) x 13mm(thickness) with a 45cm lead wire

Connecting Diagram
------------------

![Adjustable Infrared Sensor Switch Dia](image/Sen0164.png "wikilink")
\*RED---&gt;VCC

-   YELLOW--&gt;Signal
-   WHITE--&gt;GND

**Notice:** For making the sensor working more stable with your arduino processor, we use an external resistor(range from 1K to 10K) for pull-up!

However, it's also available to connect the signal pin directly to the Arduino digital pin for testing. Just take care of the pin mode initialization in your Arduino software. Set the "INPUT_PULLUP" mode for the digital detection. For more details, please check the [official PinMode function description](http://arduino.cc/en/Reference/PinMode).

Application Sample code
-----------------------

``` cpp
void setup()
{
 pinMode(3,INPUT);
 Serial.begin(9600);
}
void loop()
{
  int val=digitalRead(3);
  Serial.println(val);
  delay(500);
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Adjustable Infrared Sensor Switch (50cm) (SKU:SEN0164)](http://www.dfrobot.com/index.php?route=product/product&product_id=1011#.UkKSlYZi1GY)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: SEN Series](/category:_SEN_Series "wikilink") [category: Module](/category:_Module "wikilink")

[category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")