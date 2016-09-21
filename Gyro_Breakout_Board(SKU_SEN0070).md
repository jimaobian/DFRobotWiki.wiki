---
title: Gyro Breakout Board(SKU:SEN0070)
permalink: /Gyro_Breakout_Board(SKU:SEN0070)/
---

![Gyro Breakout Board -ADXRS610](image/SEN0070.jpg "wikilink")

Introduction
------------

The ADXRS MEMs gyroscope from Analog Devices is a great sensor. You can now use gyroscope rate sensing in your own projects with this miniature breakout board from DFRobot. Units come fully populated and tested with an empty 0.1" spaced footprint ready for a straight header(included in the pack), right angle header, or your own wires/umbilical cable.

### Applications

-   Vehicle chassis rollover sensing
-   Inertial measurement units
-   Platform stabilization

### Specifications

-   Voltage: 5V DC
-   Interface: Analog Outputs
-   Chip: ADXRS610
-   300 degrees/sec
-   Temperature sensor output
-   Self-test on digital command
-   Z-axis (yaw rate) response
-   Dimensions: 16mmx20mm
-   Weight: 1g without header

### Shipping list

-   Gyro Break Board-ADXRS610 x1
-   straight header x1

Wiring Diagram
--------------

![Connection diagram for Gyro breakout board](image/SEN0070_diagram.png "wikilink")

Sample Code
-----------

``` cpp
int z;

void setup()
{
  Serial.begin(9600);           // sets the serial port to 9600
}

void loop()
{
  z = analogRead(0);       // read analog input pin 0
  Serial.print("rotation rate in z: ");
  Serial.println(z, DEC);  // print the rotation rate in the Z axis
  delay(100);              // wait 100ms for next reading
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Gyro Breakout Board(SKU:SEN0070)](http://www.dfrobot.com/index.php?route=product/product&filter_name=sen0070&product_id=642)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: SEN Series](/category:_SEN_Series "wikilink") [category: Sensor](/category:_Sensor "wikilink") [category: Source](/category:_Source "wikilink") [category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")