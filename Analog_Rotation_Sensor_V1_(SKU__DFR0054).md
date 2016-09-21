---
title: Analog Rotation Sensor V1 (SKU: DFR0054)
permalink: /Analog_Rotation_Sensor_V1_(SKU:_DFR0054)/
---

Introduction
------------

![Analog Rotation Sensor V1 (SKU: DFR0054)](image/Analog_Rotation_Sensor_V1.jpg "wikilink") The *DFRobot Rotation Sensor V1* is arduino compatible and can be rotated upto 300-degree. It is based on the potentiometer. With the Arduino sensor expansion board, in combination, it can be very easy to achieve position-dependent interaction with the rotating effect or produce MIDI instrument.

Specification
-------------

-   Interface type: Analog
-   300 degree rotation sensor

Pin Definition
--------------

The definition of gas sensor pin is

1.  Signal Output
2.  GND
3.  Power

![Analog Sensor Pin Definition](image/Analog_Rotation_Sensor_V1.png "wikilink")

Connection Diagram
------------------

![Analog sensor connection diagram](image/Analog_Rotation_Sensor_V1_Connection_Diagram.png "wikilink")

Sample Code
-----------

``` cpp

// # Editor     : Lauren from DFRobot
// # Date       : 30.12.2011

// #
// # Editor     : Lauren from DFRobot
// # Date       : 17.01.2012

// # Product name: Rotation Sensor v1/v2 or Analog Slide Position Sensor
// # Product SKU : DFR0054/DFR0058/DFR0053
// # Version     : 1.0

// # Description:
// # the sample to drive some analog sensors

// # Connection:
// #        Signal output pin  -> Analog pin 0
// #


void setup()
{
  Serial.begin(9600);     //Set serial baud rate to 9600 bps
}
void loop()
{
  int val;
  val=analogRead(0);      //Read slider value from analog 0
  Serial.println(val,DEC);//Print the value to serial port
  delay(100);
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Analog Rotation Sensor V1 (SKU: DFR0054)](http://www.dfrobot.com/index.php?route=product/product&keyword=dfr0054&category_id=0&description=1&model=1&product_id=87)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category: Source](/category:_Source "wikilink") [category: Diagram](/category:_Diagram "wikilink")