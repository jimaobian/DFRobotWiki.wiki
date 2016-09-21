---
title: Liquid Level Sensor-FS-IR02 SKU: SEN0205
permalink: /Liquid_Level_Sensor-FS-IR02_SKU:_SEN0205/
---

![Liquid Level Sensor-FS-IR02](image/Name_SEN0205.jpg "wikilink")

Introduction
------------

This is a photoelectric liquid level sensor that is operates using optical principles. The advantages of this are good sensitivity and no need for mechanical parts - meaning less calibration! The corrosion resistant probe is easily mounted and can handle high temperature and high pressure. The sensor is equipped with an interface adapter for compatibility with the DFRobot "Gravity" interface.

|                                                                                                              |
|--------------------------------------------------------------------------------------------------------------|
| **Note:** Avoid placing the sensor near bright lights or in direct sunlight as these can cause interference. |

Specification
-------------

-   Model: FS-IR02
-   Type: Photoelectric Liquid Level Sensor
-   Operating Voltage: 5V DC
-   Output Current: 12mA
-   Operating Temperature: - 25 ~ 105 ℃
-   Low Level Output: &lt; 0.1 V
-   High Level Output: &gt; 4.6 V
-   Liquid Level Detection Accuracy: ±0.5 mm
-   Material: Polycarbonate
-   Measuring Range: No limit
-   Life: 50,000 hours

Board Overview
--------------

|                                                                                                             |                                             |
|-------------------------------------------------------------------------------------------------------------|---------------------------------------------|
| ![Liquid Level Sensor-FS-IR02](image/SEN0205_probe.jpg "wikilink")                       | |            |          |                 |
                                                                                                               |------------|----------|-----------------|
                                                                                                               | **Num.**   | **Name** | **Description** |
                                                                                                               | 1 (Red)    | GND      | Probe_GND      |
                                                                                                               | 2 (Yellow) | GND      | Probe_GND      |
                                                                                                               | 3 (Blue)   | VCC      | Probe_VCC      |
                                                                                                               | 4 (Whitel) | OUT      | Signal Output   |  |
| ![Liquid Level Sensor-FS-IR02 convert board](image/SEN0205_convert_board.jpg "wikilink") | |          |          |                 |
                                                                                                               |----------|----------|-----------------|
                                                                                                               | **Num.** | **Name** | **Description** |
                                                                                                               | Left_1  | GND      | Probe_GND      |
                                                                                                               | Left_2  | GND      | Probe_GND      |
                                                                                                               | Left_3  | VCC      | Probe_VCC      |
                                                                                                               | Left_4  | IN       | Signal Input    |
                                                                                                               | Right_1 | OUT      | Signal Output   |
                                                                                                               | Right_2 | VCC      | VCC             |
                                                                                                               | Right_3 | GND      | GND             |    |

Tutorial
--------

### Installation

![1000px](image/SEN0205_Installation_1.jpg "wikilink") ![1000px](image/SEN0205_Installation_2.jpg "wikilink") ![600px](image/SEN0205_Arduino_connection.png "wikilink")
## Requirements


-   **Hardware**
    -   DFRduino UNO x1
    -   Liquid Level Sensor-FS-IR02 x1
-   **Software**
    -   Arduino IDE [Click to Download Arduino IDE from Arduino®](https://www.arduino.cc/en/Main/Software)

### Sample Code

``` cpp
/***************************************************
* Liquid Level Sensor-FS-IR02
* ****************************************************
* This example is to get liquid level

* @author jackli(Jack.li@dfrobot.com)
* @version  V1.0
* @date  2016-1-30

* GNU Lesser General Public License.
* See <http://www.gnu.org/licenses/> for details.
* All above must be included in any redistribution
* ****************************************************/
int Liquid_level=0;
void setup() {
 Serial.begin(9600);
 pinMode(5,INPUT);
}

void loop() {
Liquid_level=digitalRead(5);
Serial.print("Liquid_level= ");Serial.println(Liquid_level,DEC);
delay(500);
}
```

### Expected Results

When liquid comes in to contact with the sensor probe the microcontroller will output HIGH logic. When the liquid is not in contact with the probe the microcontroller will output LOW logic.

FAQ
---

|                                                                                                                    |
|--------------------------------------------------------------------------------------------------------------------|
| For any questions, advice or cool ideas to share, please visit [**DFRobot Forum**](http://www.dfrobot.com/forum/). |

More
----

[Schematic](https://github.com/Arduinolibrary/DFRobot_Liquid_Level_Sensor_FS_IR02/raw/master/SEN0205%20%20Liquid%20Level%20Sensor-FS-IR02.pdf)
[Layout](https://github.com/Arduinolibrary/DFRobot_Liquid_Level_Sensor_FS_IR02/raw/master/SEN0205__Liquid_Level_Sensor-FS-IR02.pdf)
[SVG file](https://github.com/Arduinolibrary/DFRobot_Liquid_Level_Sensor_FS_IR02/raw/master/SEN0205__Liquid_Level_Sensor-FS-IR02.svg)


![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Shopping from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&path=48&product_id=1470&sort=p.date_added&order=DESC#.V5G1uPmqqAw) or [**DFRobot Distributor**.](http://www.dfrobot.com/index.php?route=information/distributorslogo)

