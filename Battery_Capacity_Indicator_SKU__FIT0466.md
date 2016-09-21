---
title: Battery Capacity Indicator SKU: FIT0466
permalink: /Battery_Capacity_Indicator_SKU:_FIT0466/
---

![right](image/FIT0466.jpg "wikilink")

Introduction
------------

Sometimes battery information is not readily available or is hard to understand at a glance. Our Battery Capacity Indicator is a user friendly indicator interface that you can use in your projects.

Specification
-------------

-   Working voltage: 3.3V - 5.5V
-   8 levels of brightness
-   Size: 42mm x 24mm x 8mm

Board Overview
--------------

|                                                       |                                                             |
|-------------------------------------------------------|-------------------------------------------------------------|
| |                                                   |
 |---------------------------------------------------|
 | ![right](image/FIT0466-LINE.png "wikilink") |  | |                                                         |
                                                         |---------------------------------------------------------|
                                                         | |                                                     |
                                                          |-----------------------------------------------------|
                                                          | |           |          |                          |
                                                           |-----------|----------|--------------------------|
                                                           | **LABEL** | **NAME** | **FUNCTION**             |
                                                           | 1         | CLK      | CLOCK                    |
                                                           | 2         | DIO      | DATA                     |
                                                           | 3         | VCC      | Power Input +(3.3V-5.5V) |
                                                           | 4         | GND      | GND                      |  |  |  |

Tutorial
--------

This tutorial will demonstrate how to use the Battery Capacity Indicator.

|                  |
|------------------|
| ### Requirements |

-   **Hardware**
    -   UNO x1
    -   Battery Capacity Indicator x1
-   **Software**
    -   Arduino IDE V1.6.9 [Click to Download Arduino IDE from Arduino®](https://www.arduino.cc/en/Main/Software)
    -   [Battery Capacity Indicator libraries](https://raw.githubusercontent.com/nxcosa/Battery_Capacity_Indicator/master/FIT0466-Libraries.zip) [About Library installation.](https://www.arduino.cc/en/Guide/Libraries#.UxU8mdzF9H0)

|                        |
|------------------------|
| ### Connection Diagram |

![center](image/FIT0466-CONNET.png "wikilink")

{|style="width: 95%;background-color:\#FFEFCF;" |

### Sample Code

|} [Battery Capacity Indicator libraries](https://raw.githubusercontent.com/nxcosa/Battery_Capacity_Indicator/master/FIT0466-Libraries.zip) [About Library installation.](https://www.arduino.cc/en/Guide/Libraries#.UxU8mdzF9H0)

``` cpp
#include "TM1651.h"
#define CLK 3//pins definitions for TM1651 and can be changed to other ports
#define DIO 2
TM1651 batteryDisplay(CLK,DIO);
void setup()
{
  batteryDisplay.init();
  batteryDisplay.set(5);//0 ~ 7 mean to different brightness;
  batteryDisplay.frame(FRAME_ON);//light the frame of the battery display or FRAME_OFF to turn off the frame of the battery display
}
void loop()
{
  charging();
}

void charging()
{
  for(uint8_t level = 0; level < 6; level ++)
  {
    batteryDisplay.displayLevel(level);
    delay(500);
  }
}
```

FAQ
---

There are no questions about this product yet. If you have any problems or suggestions, you are welcome to email us or post on the DFRobot forum!

{|style="background-color:\#FCF8E3;color:\#8A6D3B;000;" |style="padding: 10px;"| For any questions/advice/cool ideas to share, please visit the [**DFRobot Forum**](http://www.dfrobot.com/forum/) or email techsupport@dfrobot.com |}

More Documents
--------------

[Battery_Capacity_Indicator GITHUB](https://github.com/nxcosa/Battery_Capacity_Indicator)
[Battery_Capacity_Indicator Schematic.PDF](https://raw.githubusercontent.com/nxcosa/Battery_Capacity_Indicator/master/Battery%20Display%20v1.0%20Schematic.pdf)
![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Get it from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&product_id=1499&search=FIT0466&description=true#.V7a05PmqqAw)

