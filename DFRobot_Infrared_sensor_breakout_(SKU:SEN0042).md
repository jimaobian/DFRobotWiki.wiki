---
title: DFRobot Infrared sensor breakout (SKU:SEN0042)
permalink: /DFRobot_Infrared_sensor_breakout_(SKU:SEN0042)/
---


Introduction
------------

![DFRobot Infrared sensor breakout (SKU:SEN0042)](image/SEN0042.jpg "wikilink") This is an edge detection sensor from DFRobot. It will help your robot detect the edge of a precipice, preventing it from falling off a table or down the stairs to it's certain demise! This IR distance sensor is connected to an arduino digital pin.

### Applications

Edge detection sensor
Intelligent Mobile Robotics Platforms
Home Cleaning Robots

### Specification

Supply Voltage: 2.7~6.2v
Current: &lt; 10mA
Range distance: 1~10cm
Interface:1 digital pin
Signal Voltage: Vcc-0.6v(High) 0.6v(Low)
Size: 35x10x15mm
Weight: &lt; 5g

### Connection Diagram

![Infrared Sensor Connection Diagram](image/Connect_SEN0042_IR_Sensor.png "wikilink")

### Sample Code

``` cpp
void setup(){

 Serial.begin(57600);

}


void loop(){

  Serial.print("Digital Signal:");
  Serial.println(digitalRead(3),BIN);
  delay(50);

}
```

### Documents

[sensor Datasheet](http://www.dfrobot.com/image/data/SEN0042/gp2y0d810z_e.pdf)
[code.rar Sample code](http://www.dfrobot.com/image/data/SEN0042/sample)

`   `
![`image:nextredirectltr.pngGo`](image/nextredirectltr.png "wikilink")` Shopping `[`DFRobot` `Infrared` `sensor`](http://www.dfrobot.com/index.php?route=product/category&path=36_55)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: SEN Series](/category:_SEN_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")