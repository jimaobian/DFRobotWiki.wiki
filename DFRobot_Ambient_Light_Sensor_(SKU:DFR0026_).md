---
title: DFRobot Ambient Light Sensor (SKU:DFR0026 )
permalink: /DFRobot_Ambient_Light_Sensor_(SKU:DFR0026_)/
---

Introduction
------------

![DFRobot Ambient Light Sensor](image/sensors_for_arduino3.png "wikilink") The *DFRobot Ambient Light Sensor* works with Cds Photoresistor and allows you to have a DC Voltage output depending on the brightness of lights. Dark has a low value. The sensor can be used to detect the intensity of ambient light.

Specification
-------------

-   Detects ambient light density
-   Works with Cds Photoresistor
-   Analog voltage output: 0 to 5 Vdc
-   Suitable supply voltage: +3 to 5Vdc
-   Interface with microcontrollers and logic circuits
-   Standard 3-pin PCB connector
-   Analog sensors
-   Uses PH 2.0 socket
-   Special sensor with Arduino expansion boards

Pin Definition
--------------

The definition of ambient light sensor pin is

1.  Signal Output
2.  GND
3.  Power

![Analog Sensor Pin Definition](image/DFRobot_Ambient_Light_Sensor.png "wikilink")

Connection Diagram
------------------

![Analog sensor connection diagram](image/DFRobot_Ambient_Light_Sensor_Connection_Diagram.png "wikilink")

Sample Code
-----------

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

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [DFRobot Ambient Light Sensor (SKU:DFR0026 )](http://www.dfrobot.com/index.php?route=product/product&keyword=DFRobotAmbientLightSensor&category_id=0&product_id=74)

[category: Product_Manual](/category:_Product_Manual "wikilink") [category: DFR_Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")