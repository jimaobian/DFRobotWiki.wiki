---
title: DFRobot Ambient Light Sensor SKU:DFR0026
permalink: /DFRobot_Ambient_Light_Sensor_SKU:DFR0026/
---

![Ambient Light Sensor V2 SKU:DFR0026](image/DFR0026.JPG "wikilink")

Introduction
------------

Here comes DFRobot's new Analog Ambient Light Sensor. Brand new design and much more convenient to use.This module help you to detect the light density and reflect the analog voltage signal back to Arduino controller. You can set the threshold of voltage level to trig other unit on Arduino project.

Specification
-------------

-   Supply Voltage: 3.3V to 5V
-   Illumination range : 1 Lux to 6000 Lux
-   Responsive time : 15us
-   Interface: Analog
-   Size:22x30mm

Application
-----------

-   Automatic screen brightness control

PinOut
------

![center](image/DFR0026_Diagram.png "wikilink")

|           |         |
|:---------:|:-------:|
| **Color** | **Pin** |
|   GREEN   |    S    |
|    RED    |   VCC   |
|   BLACK   |   GND   |
||

Tutorial
--------

### Connection Diagram

![Ambient Light Sensor Diagram](image/DFR0026_Diagram_new.png "wikilink")
{|border="1" |- |align="center"|**Arduino** |align="center"|**Sensor** |- |align="center"| A0 |align="center"| GREEN |- |align="center"| 5V |align="center"| RED |- |align="center"| GND |align="center"| GRAY |- |}

### Sample Code

``` cpp
void setup()
{
  Serial.begin(9600); // open serial port, set the baud rate to 9600 bps
}
void loop()
{
      int val;
      val=analogRead(0);   //connect grayscale sensor to Analog 0
      Serial.println(val,DEC);//print the value to serial
      delay(100);
}
```

### Result

Open the serial port monitor, set the baud rate according to the program for 9600.The light intensity around the sensor is different, the received data is also different.The more light, the bigger the data.

FAQ
---

|                                                                        |
|------------------------------------------------------------------------|
| '''Q1. '''Some general Arduino Problems/ FAQ/ Tips, very good to know. |


'''A1. '''Click [the topic link](http://www.dfrobot.com/forum/viewtopic.php?f=8&t=1869&p=8624#p8624) on DFRobot Forum.

|                                                                                      |
|--------------------------------------------------------------------------------------|
| '''Q2. '''The unit of the output from these sensors is? How can I convert it to LUX? |


'''A2. '''Well, it is only a simple analog sensor that could show you the relationship of the light intensity (within its detect range) and voltage (0-5V). If you want to transfer the voltage to unit in LUX, then well, it requires that you have a commercial Light Intensity Meter [like this](http://www.ebay.com/itm/Light-Intensity-Meter-30-000-Lux-Range-2788-0-Foot-Candle-Parameter-Digital-LCD-/231475450367?hash=item35e50311ff:g:VlIAAOxy7MtRvCDj) that can display LUX info, then you can match the readings to the sensor's analog reading, then you could a map to describe the relationship of voltage and ambient light density.

:{|style="background-color:\#FCF8E3;color:\#8A6D3B;000;" |style="padding: 10px;"| For any question/advice/cool idea to share, please visit [**DFRobot Forum**](http://www.dfrobot.com/forum/). |}

More
----

-   [Library installation](https://www.arduino.cc/en/Guide/Libraries#.UxU8mdzF9H0)

![image:nextredirectltr.png](image/nextredirectltr.png "wikilink")[Click to buy on DFRobot Store](http://www.dfrobot.com/index.php?route=product/product&product_id=1004#.Uh7KRunpfQ)
![image:nextredirectltr.png](image/nextredirectltr.png "wikilink") [DFRobot Distributor List](http://www.dfrobot.com/index.php?route=information/distributorslogo) [category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink")

[category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")