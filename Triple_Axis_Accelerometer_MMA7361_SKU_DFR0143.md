---
title: Triple Axis Accelerometer MMA7361 SKU:DFR0143
permalink: /Triple_Axis_Accelerometer_MMA7361_SKU:DFR0143/
---

![Triple Axis Accelerometer MMA7361](image/DFR0413_pic.JPG "wikilink")

Introduction
------------

The MMA7361 from Freescale is a very nice sensor with easy analog interface. The MMA7361 is a 3.3V part and outputs an analog voltage for each of the three outputs. This voltage is in ratio to the measured acceleration and to the supply voltage (ratiometric). It has selectable sensitivity by dip switch. You will need some extra hardware to convert this analog signal to a usable digital one. The Arduino is really good option for it. This break board is especially designed for Arduino which has 3 JST connector that can be easily plug into our [IO/Sensor expansion board](http://www.dfrobot.com/index.php?route=product/product&filter_name=IO%20EXPANSION&product_id=1009#.UoGrdfmVNU1).
Applications
------------


-   Measure the acceleration information for your robot or other devices
-   Using for slope alarm or other kinds of alarm such as shock

And we have collected some useful 3-axis data processing methods: [How to Use a Three-Axis Accelerometer for Tilt Sensing.](https://www.dfrobot.com/wiki/index.php?title=How_to_Use_a_Three-Axis_Accelerometer_for_Tilt_Sensing#Introduction)

Specification
-------------

-   Voltage:3.3-8V
-   Selectable sensitivity:±1．5g/6g
-   Low power:500μA @ measurement mode，3μA @standby ；
-   High sensivity: 800 mV/g @ 1.5g；
-   Interface:Analog Output
-   Low pass filter
-   Size:37x26mm

Connection Diagram
------------
 ![Triple Axis Accelerometer MMA7361 diagram](image/DFR0143_V2.png "wikilink")
Sample Code
------------


``` cpp

// # Editor    :Holiday from DFRobot
// # Data      09.10.2013

// # Product name:Triple Axis Accelerometer MMA7361
// # Product SKU:SEN0143
// # Version :  2.0

// # Description:
// # This sample shows how to measure the angle value using two axis value


#include<math.h>
#include<stdio.h>

#define A_X  5
#define A_Y  4
#define A_Z  3

int val_x,val_y,val_z;
double b;
void setup()
{
  pinMode(A_X,INPUT);
  pinMode(A_Y,INPUT);
  pinMode(A_Z,INPUT);
  Serial.begin(9600);
}
void loop()
{
  float a;
   for (int i=0;i<10;i++)
  {
    val_x+=analogRead(A_X);delay(2);
    val_y+=analogRead(A_Y);delay(2);
    val_z+=analogRead(A_Z);delay(2);
  }
   val_x=val_x/10;
   val_y=val_y/10;
   val_z=val_z/10;
   delay(300);
   Serial.print(" X_Axis: ");
   Serial.print(val_x);
   Serial.print(" Z_Axis: ");
   Serial.print(val_z);
   Serial.print("      ");
   b=(double) (abs(val_x-320))/(abs(val_z-320));
   Serial.print(" B: ");
   Serial.print(b);
   Serial.print("      ");
   a=atan(b);
   Serial.print(" A: ");
   Serial.println(a/3.14*180);              //the value of Angle
   val_x=0;
   val_y=0;
   val_z=0;

}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Triple Axis Accelerometer MMA7361_DFR0143](http://www.dfrobot.com/index.php?route=product/product&product_id=507#.UoGqefmVNU1)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Module](/category:_Module "wikilink")

[category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")