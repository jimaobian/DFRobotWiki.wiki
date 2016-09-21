---
title: Triple Axis Accelerometer MMA7260 (SKU: DFR0068)
permalink: /Triple_Axis_Accelerometer_MMA7260_(SKU:_DFR0068)/
---


Introduction
------------

![Triple Axis Accelerometer MMA7260 (SKU: DFR0068)](image/Triple_Axis_Accelerometer_MMA7260.jpg "wikilink")

The MMA7260Q from Freescale is a very nice sensor with easy analog interface. The MMA7260QT is a 3.3V part and outputs an analog voltage for each of the three outputs. This voltage is in ratio to the measured acceleration and to the supply voltage (ratiometric). It has selectable sensitivity by dip switch. You will need some extra hardware to convert this analog signal to a usable digital one. The Arduino is really good option for it. This break board is especially designed for Arduino which has 3 JST connector that can be easily plug into our IO/Sensor expansion board.


Specification
-------------

-   Voltage:3.3-8V
-   Selectable sensitivity:±1．5g／2g／4g／6g
-   Low power:500μA @ measurement mode，3μA @standby ；
-   High sensivity: 800 mV／g @ 1.5g；
-   Low pass filter
-   Size:23x26mm
-   Weight: 5 gram


Wiring Diagram
--------------

![MMA7260 Connection Diagram](image/DFR0068_CD.jpg "wikilink")

The diagram consist of the following items:

-   [IO Expansion Shield For Arduino(V5) (SKU: DFR0088)](/IO_Expansion_Shield_For_Arduino(V5)_(SKU:_DFR0088) "wikilink")
-   [Analog Sensor Cable For Arduino (SKU:FIT0031)](/Analog_Sensor_Cable_For_Arduino_(SKU:FIT0031) "wikilink")


Sample Code
-----------

    //Arduino Sample Code
    //Developed by DFRobot.com
    //Last Modified 30/11/2011
    //Version 1.0
    void setup()
    {
      Serial.begin(19200); // 19200 bps
    }
    void loop()
    {
          int x,y,z;
          x=analogRead(0);
          y=analogRead(1);
          z=analogRead(2);
          Serial.print("x= ");
          Serial.print(x ,DEC);
          Serial.print(',');
          Serial.print("y= ");
          Serial.print(y ,DEC);
          Serial.print(',');
          Serial.print("z= ");
          Serial.println(z ,DEC);
          delay(100);
    }


Reference
---------

-   [Datasheet](http://www.dfrobot.com/image/data/DFR0068/MMA7260QT.pdf)
-   [Tom Igoe's online tutorial using the MMA7260Q](http://itp.nyu.edu/physcomp/sensors/Reports/MMA7260Q)

And we have collected some useful 3-axis data processing methods: [How to Use a Three-Axis Accelerometer for Tilt Sensing.](https://www.dfrobot.com/wiki/index.php?title=How_to_Use_a_Three-Axis_Accelerometer_for_Tilt_Sensing#Introduction)
![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Triple Axis Accelerometer MMA7260 (SKU: DFR0068)](http://www.dfrobot.com/index.php?route=product/product&filter_name=DFR0068&product_id=132)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink")