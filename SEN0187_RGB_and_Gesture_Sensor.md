---
title: SEN0187 RGB and Gesture Sensor
permalink: /SEN0187_RGB_and_Gesture_Sensor/
---

![](image/SEN0187.jpg "wikilink")

Introduction
------------

The sensor module uses the APDS-9960 chip, this is a single 8 pin package digital RGB, ambient light, short and gesture sensor device. The device is compatible with I2C interface, with an interruput pin. And short-range and gestures are measured with infrared LED. RGB and environmental light perception measurement function could work under a variety of light conditions, such as covering by a variety of damping materials including a piece of dark glass. In addition, the integrated UV-IR shading filter can realize ambient light and color temperature detecting.

Specification
-------------

-   Operating Voltage: 3.3-5V
-   Interface:
    -   I2C interface x1
    -   Interrupt pin x1
-   Detecting range: 100mm
-   Module size: 18.3x16.4mm

Layout
------

|                                                                                                 |                                                                                               |
|:-----------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------:|
| ![RGB and Gesture Sensor OPSITIVE](image/SEN0187-PIN_Positive.png "wikilink") | ![RGB and Gesture Sensor REVERSE](image/SEN0187-PIN_reverse.png "wikilink") |

|          |                  |
|----------|------------------|
| **名称** | **功能描述**     |
| SDA      | I2C DATA PORT    |
| SCL      | I2C CLOCK PORT   |
| GND      | GND              |
| VCC      | VCC              |
| INT      | Interrupt Output |
||

Tutorial
--------

We will use a simple example to teach you how to use the gesture Sensor. Our goal is to make the sensor to detect gestures up and down around the waving.

|                  |
|------------------|
| ### Requirements |

-   **Hardware**
    -   UNO x1
    -   RGB and Gesture Sensor x1
-   **Software**
    -   Arduino IDE V1.6.5 [Click to Download Arduino IDE](https://www.arduino.cc/en/Main/Software)

|                        |
|------------------------|
| ### Connection Diagram |

![center](image/SEN0187-CONNECT.png "wikilink")

{|border="1" |- |align="center" |**Sensor Pin** |align="center" |**UNO Pin** |- |align="center"| VCC |align="center"| 5V |- |align="center"| GND |align="center"| GND |- |align="center"| SCL |align="center"| SCL |- |align="center"| SDA |align="center"| SDA |- |align="center"| INT |align="center"| 2 |- |}

{|style="width: 100%;background-color:\#F9E3B8;" |

### How to use

|} In this section, we will use a simple experiment to teach you how to use our gesture sensor. Our goal is to get the sensor detect the gesture UP, DOWN, left and right. Here we begin.

#### Codes download

-   Download and install the RGB and Gesture Sensor Library:

[Click to download library files](https://github.com/Arduinolibrary/DFRobot_RGB_and_gesture_sensor/raw/master/SparkFun_APDS9960.zip)
[Arduino Library Installation Tutorial](https://www.arduino.cc/en/Guide/Libraries#.UxU8mdzF9H0)
Next, we need to open the ARDUINO IDE, and copy the following simple code to the IDE window. Then select the right serial port and board (Arduino UNO). Wave your hand in front of the sensor, see what happen on the serial port.
{|style="width: 100%;background-color:\#F9E3B8;" |

#### Sample Code

|}

``` cpp
#include <Wire.h>
#include <APDS9960.h>

// Pins
#define APDS9960_INT    2 // Needs to be an interrupt pin

APDS9960 apds = APDS9960();
int isr_flag = 0;

void setup() {

  // Initialize Serial port
  Serial.begin(9600);
  Serial.println();
  Serial.println(F("--------------------------------"));
  Serial.println(F("APDS-9960 - GestureTest"));
  Serial.println(F("--------------------------------"));

  // Initialize interrupt service routine
  attachInterrupt(0, interruptRoutine, FALLING);

  // Initialize APDS-9960 (configure I2C and initial values)
  if ( apds.init() ) {
    Serial.println(F("APDS-9960 initialization complete"));
  } else {
    Serial.println(F("Something went wrong during APDS-9960 init!"));
  }

  // Start running the APDS-9960 gesture sensor engine
  if ( apds.enableGestureSensor(true) ) {
    Serial.println(F("Gesture sensor is now running"));
  } else {
    Serial.println(F("Something went wrong during gesture sensor init!"));
  }
}

void loop() {
  if( isr_flag == 1 ) {
    handleGesture();
      if(digitalRead(APDS9960_INT) == 0){
      apds.init();
      apds.enableGestureSensor(true);
    }

    isr_flag = 0;
  }
}

void interruptRoutine() {
  isr_flag = 1;
}

void handleGesture() {
    if ( apds.isGestureAvailable() ) {
    switch ( apds.readGesture() ) {
      case DIR_UP:
        Serial.println("UP");
        break;
      case DIR_DOWN:
        Serial.println("DOWN");
        break;
      case DIR_LEFT:
        Serial.println("LEFT");
        break;
      case DIR_RIGHT:
        Serial.println("RIGHT");
        break;
      case DIR_NEAR:
        Serial.println("NEAR");
        break;
      case DIR_FAR:
        Serial.println("FAR");
        break;
      default:
        Serial.println("NONE");
    }
  }
}
```

{|style="width: 100%;background-color:\#F9E3B8;" |

### Other functions

|}

This sensor not only support gesture recognition, but also the range, ambient light and RGB color detecting. The specific examples can be found in the library **EXAMPLES** folder. so you can also develop other application according to your requirement.

Protocol/Library Explanation
----------------------------

[I2C Protocol](https://en.wikipedia.org/wiki/I%C2%B2C)

Trouble Shooting
----------------

{|style="background-color:\#78CDF8;color:\#000000;" |style="padding: 10px;"|Any question and more cool ideas to share, please visit [**DFRobot Forum**](http://www.dfrobot.com/forum/) |}

More
----

[Schematic](https://github.com/CainZ/RGB-and--Gesture-Sensor/blob/master/RGB%20and%20Gesture%20Sensor.pdf)
[APDS9960 DataSheet](https://github.com/CainZ/RGB-and--Gesture-Sensor/blob/master/apds9960%20datasheet.pdf)
[Arduino library](https://github.com/Arduinolibrary/DFRobot_RGB_and_gesture_sensor/)
![link=<http://www.dfrobot.com/index.php?route=product/product&product_id=1361&search=sen0187&description=true#.VkAPzvmqqAw>](image/shopping_car.png "wikilink") BUY from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&product_id=1361&search=sen0187&description=true#.VkAPzvmqqAw) or [**DFRobot Distributor** List](http://www.dfrobot.com/index.php?route=information/distributorslogo)

