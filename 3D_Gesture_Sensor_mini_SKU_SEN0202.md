---
title: 3D Gesture Sensor mini SKU:SEN0202
permalink: /3D_Gesture_Sensor_mini_SKU:SEN0202/
---

![3D Gesture Sensor mini](image/3D_Gesture_Sensor_mini.jpg "wikilink")

Introduction
------------

The so-called 3D means three-dimensional， three dimensionalities, three coordinates, that is, there is length, width and height, simply say is stereoscopic. The sensor can realize gesture recognition in three-dimensional space. It uses electric near field sensing technology and we can put the sensor into the plastic box to realize gesture recognition and distance induction.

Specification
-------------

-   Working voltage: 3.3 to 5 v
-   Interface type: IIC
-   Gesture induction: 5 cm
-   Distance induction: 10 cm
-   Size: 72x54

Board Overview
--------------

|                       |                                                                       |                        |                                                      |
|-----------------------|-----------------------------------------------------------------------|------------------------|------------------------------------------------------|
| style="padding: 5px;" | ![3D Gesture Sensor mini](image/3D接口图.png "wikilink") | style="padding: 10px;" | |         |           |                            |
                                                                                                                          |---------|-----------|----------------------------|
                                                                                                                          | **Num** | **Label** | **Description**            |
                                                                                                                          | 1       | GND       | GND                        |
                                                                                                                          | 2       | VCC       | VCC(5V)                    |
                                                                                                                          | 3       | MCLR      | Sensor Reset(Low Level On) |
                                                                                                                          | 4       | SCL       | I2C clock signal           |
                                                                                                                          | 5       | SDA       | I2C data signal            |
                                                                                                                          | 6       | D         | Digital IO                 |
                                                                                                                          ||

                                                                                                                          Sensor address：0X42                                  |

 Tutorial
------------


### Requirements

-   **Hardware**
    -   DFRduino UNO x1
    -   3D Gesture Sensor mini x1
    -   Dupont

<!-- -->

-   **Software**
    -   Arduino IDE [Click to download Arduino IDE](https://www.arduino.cc/en/Main/Software)

### Connection Diagram

![3D Gesture Sensor mini](image/3D_Gesture_Sensor_mini.png "wikilink")

### Sample Code

Click to download the library[sample and library](http://pan.baidu.com/s/1sjTQxHV)。[how to intall library？](http://www.dfrobot.com.cn/community/forum.php?mod=viewthread&tid=1854&page=1&extra=#pid6955) Code function: to realize gesture recognition in the direction of the up and down or so and clockwise and counterclockwise circle with fingers.

``` cpp
#include <Gesture.h>
#include <Wire.h>

int testPin= 7;
unsigned char cmd;

Gesture myGesture;

void setup()
{
  Wire.begin();        // join i2c bus (address optional for master)
  Serial.begin(9600);  // start serial for output
 pinMode(testPin, INPUT);
 Serial.write("3D Gesture sensor is now running....\r\n");
}

void loop()
{
  if(digitalRead(testPin)==0)
  {
   myGesture.I2C1_MasterRead(md.buf,26,0x42); //The address is:0x42
   cmd = myGesture.mgcProcMsg();     //process the message
          if(cmd != GI_NOGESTURE )
            {
                switch(cmd)
                {
                    case GI_FLICK_R:
                      Serial.println("RIGHT");
                        break;
                    case GI_FLICK_L:
                        Serial.println("LEFT");
                        break;
                    case GI_FLICK_D:
                     Serial.println("DOWN");
                        break;
                    case GI_FLICK_U:
                       Serial.println("UP");
                        break;
                    case GI_AIRWHEEL_CW://Clockwise in circles
                     Serial.println("CW");
                        break;
                    case GI_AIRWHEEL_CCW://Counterclockwise circles
                       Serial.println("CCW");
                        break;

                    default: break;
                }
            }
  }
 else  {};
}
```

### Results

When using hand moving up and down or so and clockwise and counterclockwise circle, the serial port output the corresponding string.

FAQ
---

|                                                                                                                                         |
|-----------------------------------------------------------------------------------------------------------------------------------------|
| More questions or interesting projects, you can [**Visit the forum**](http://www.dfrobot.com/forum/viewforum.php?f=8) To check or post! |

More
----

\[Schematic\]
\[Layout\]
\[SVG files\]
![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Shopping from \[link **DFRobot Store**\] or [**DFRobot Distributor**.](http://www.dfrobot.com/index.php?route=information/distributorslogo)
