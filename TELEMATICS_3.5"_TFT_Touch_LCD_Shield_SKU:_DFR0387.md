---
title: TELEMATICS 3.5" TFT Touch LCD Shield SKU: DFR0387
permalink: /TELEMATICS_3.5"_TFT_Touch_LCD_Shield_SKU:_DFR0387/
---

![TELEMATICS 3.5" TFT Touch LCD Shield](image/Name_DFR0387.jpg "wikilink")

Introduction
------------

For beginners to Arduino it can be daunting and risky to wire LCD driver circuits - one wrong connection and your component can be damaged. This LCD expansion board removes all the complications and risks.
The TELEMATICS 3.5" TFT Touch LCD Shield is an Arduino compatible display designed by DFRobot, with a resolution of 320x480, three serial ports and one IIC interface. It is perfectly compatible with Arduino DUE, Mega1280/2560, and Bluno Mega1280/2560. There is an on-board voltage switch which supports changing the output voltage between 3.3V and 5V to ensure that it won't damage your DUE. In addition, the LCD shield comes with a MicroSD card slot on the back that can be used for data storage up to a maximum of 32GB. We also offer a variety of driver packages to help you implement different features.

:{|style="background-color:\#F2DEDE; color:\#B84442; padding:10px;" |-style="vertical-align:top;" |![center](image/warning_yellow.png "wikilink") | Note: Since the operating voltage of DUE and MEGA are different, the backlight brightness will change if you replace your Arduino platform. Please adjust the D8 PWM signal to control the brightness of the backlight |}

Specification
-------------

-   Screen Size: 3.5"
-   Resolution Ratio： 320x480
-   Power Supply: 5V
-   Output Voltage: 3.3/5V
-   Backlight Control Mode: D8 PWM signal
-   Supports MicroSD card (Up to 32GB)
-   Serial Ports: 3
-   IIC interface: 1
-   Compatible with Arduino Compatible DUE/Mega 1280/2560
-   Compatible with the Bluno Mega 1280/2560
-   Supports Touch Functionality
-   Dimensions: 100x57mm/3.93x2.24 inches
-   Weight: 70g

Board Overview
--------------

<table>
<tbody>
<tr class="odd">
<td><p><a href="/image:Lcd.png" title="wikilink">center|thumb|800px</a></p></td>
<td><p>:{|style=&quot;width:60%; height:300px; &quot;</p></td>
</tr>
<tr class="even">
<td><p><strong>Interface</strong></p></td>
<td><p><strong>Description</strong></p></td>
</tr>
<tr class="odd">
<td><p>IIC Interface</p></td>
<td><p>IIC (SDA: 20; SCL: 21)</p></td>
</tr>
<tr class="even">
<td><p>Serial1</p></td>
<td><p>Serial1</p></td>
</tr>
<tr class="odd">
<td><p>Serial2</p></td>
<td><p>Serial2</p></td>
</tr>
<tr class="even">
<td><p>Serial3</p></td>
<td><p>Serial3</p></td>
</tr>
<tr class="odd">
<td><p>SD Driving Pins</p></td>
<td><p>D52-&gt;DATA0<br />
D50-&gt;CMD<br />
D52-&gt;CLK<br />
D53-&gt;CD/DATA3<br />
</p></td>
</tr>
</tbody>
</table>

:{|style="width:55%;background-color:\#78CDF8;color:\#000000;" |style="padding: 5px;"|


**Note**:

-   **LCD Driving Pins**: D2, D3, D4, D5, D6, D8, D22~D41, D50~D53

|} |}

Tutorial
--------

### Requirements

-   **Hardware**
    -   Bluno Mega 2560 x 1
    -   TELEMATICS 3.5" TFT Touch LCD Shield x 1
-   **Software**
    -   Arduino IDE (Latest) [Click to Download Arduino IDE from Arduino®](https://www.arduino.cc/en/Main/Software)
    -   [Download related Libraries.](https://github.com/Arduinolibrary/DFRobot_TELEMATICS_3.5-_TFT_Touch_LCD_Shield/raw/master/Arduino%20Libraries.zip) [How to install libraries](https://www.arduino.cc/en/Guide/Libraries#.UxU8mdzF9H0)

### Sample Code 1

In this section, we'll explain how to initialize the LCD screen. You can use **"setFontSize"** and **"setColor"** function to change the font and the color of the characters

``` cpp
/*
This code will demonstrate how to make the LCD display string with the library
If you need to set the font size, you can call this function "setFontSize()",and you can set the parameters:
    FONT_SIZE_SMALL
    FONT_SIZE_MEDIUM
    FONT_SIZE_LARGE
    FONT_SIZE_XLARGE

If you want to set the font color, you can call this function "setColor()" with the parameters:
    RGB16_RED-------->RED
    RGB16_GREEN------>GREEN
    RGB16_BLUE------->BLUE
    RGB16_YELLOW----->YELLOW
    RGB16_CYAN------->CYAN
    RGB16_PINK------->PINK
    RGB16_WHITE------>WHITE



 Created 2016-4-8
 By Andy zhou <Andy.zhou@dfrobot.com>
 version:V1.0
*/
#include <Arduino.h>
#include <SPI.h>
#include <MultiLCD.h>

LCD_R61581 lcd;

void setup(){
  lcd.begin();
  lcd.setFontSize(FONT_SIZE_MEDIUM);  //set font size
  lcd.setColor(RGB16_RED);  //set strings color
  lcd.println();
  lcd.println();
  lcd.println("DFRobot!!!");
  lcd.println("TELEMATICS LCD SHIELD V1.0");
  lcd.println();
  lcd.setColor(RGB16_WHITE);
}

void loop(){
}
```

### Sample Code 2

In this section, we'll explain how to use the SD card with LCD screen.

``` cpp
/*
/*
This code is to teach you how to use SD library.

 Created 2016-4-8
 By Andy zhou <Andy.zhou@dfrobot.com>
 version:V1.0
*/
#include <Arduino.h>
#include <SPI.h>
#include <MultiLCD.h>
#include <SD.h>
#include "datalogger.h"

#define STATE_SD_READY 0x1
#define STATE_OBD_READY 0x2
#define STATE_GPS_CONNECTED 0x4
#define STATE_GPS_READY 0x8
#define STATE_MEMS_READY 0x10
#define STATE_GUI_ON 0x20

LCD_R61581 lcd;
CDataLogger logger;

byte state = 0;

bool checkSD()
{
    Sd2Card card;
    SdVolume volume;
    state &= ~STATE_SD_READY;
    pinMode(SS, OUTPUT);

    lcd.setFontSize(FONT_SIZE_MEDIUM);
    if (card.init(SPI_HALF_SPEED, SD_CS_PIN)) {
        const char* type;
        switch(card.type()) {
        case SD_CARD_TYPE_SD1:
            type = "SD1";
            break;
        case SD_CARD_TYPE_SD2:
            type = "SD2";
            break;
        case SD_CARD_TYPE_SDHC:
            type = "SDHC";
            break;
        default:
            type = "SDx";
        }

        lcd.print(type);
        lcd.write(' ');
        if (!volume.init(card)) {
            lcd.print("No FAT!");
            return false;
        }

        uint32_t volumesize = volume.blocksPerCluster();
        volumesize >>= 1; // 512 bytes per block
        volumesize *= volume.clusterCount();
        volumesize >>= 10;

        lcd.print((int)volumesize);
        lcd.print("MB");
    } else {
        lcd.println("No SD Card");
        return false;
    }

    if (!SD.begin(SD_CS_PIN)) {
        lcd.println("Bad SD");
        return false;
    }

    state |= STATE_SD_READY;
    return true;
}

void setup(){
  lcd.begin();
  lcd.setFontSize(FONT_SIZE_MEDIUM);  //set font size
  lcd.setColor(RGB16_RED);  //set strings color
  lcd.println();
  lcd.println();
  lcd.println("DFRobot!!!");
  lcd.println("TELEMATICS LCD SHIELD V1.0");
  lcd.println();
  lcd.setColor(RGB16_WHITE);
  if (checkSD()) {
        uint16_t index = logger.openFile();
        lcd.println();
        if (index > 0) {
            lcd.print("File ID:");
            lcd.println(index);
        } else {
            lcd.print("No File");
        }
    }
}

void loop(){
}
```

### Sample Code 3

In this section, we'll explain how to use the touch function

``` cpp
#include <Arduino.h>
#include <SPI.h>
#include <MultiLCD.h>
#include "touch.h"

LCD_R61581 lcd;

void setup(){
  lcd.begin();
  lcd.setFontSize(FONT_SIZE_MEDIUM);  //set font size
  lcd.setColor(RGB16_YELLOW);  //set strings color
  lcd.println("DFRobot");
  lcd.println("TELEMATICS LCD SHIELD V1.0");
  lcd.println();
  lcd.setColor(RGB16_WHITE);

  touch.init();
}

void loop(){
  lcd.setCursor(0, 8);
  int x, y;
  if ( touch.read(x, y) ){
    lcd.print("X:");
    lcd.print(x);
    lcd.print(" Y:");
    lcd.print(y);
    lcd.print("  ");
  } else {
    lcd.print("           ");
  }
}
```

FAQ
---

:{|style="background-color:\#FCF8E3;color:\#8A6D3B;000;" |style="padding: 10px;"| For any questions/advice/cool ideas to share, please visit [**DFRobot Forum**](http://www.dfrobot.com/forum/). |}

More
----

[Github Repository](https://github.com/Arduinolibrary/DFRobot_TELEMATICS_3.5-_TFT_Touch_LCD_Shield)
[Arduino libraries](https://github.com/Arduinolibrary/DFRobot_TELEMATICS_3.5-_TFT_Touch_LCD_Shield/raw/master/Arduino%20Libraries.zip)
[Schematic](https://github.com/Arduinolibrary/DFRobot_TELEMATICS_3.5-_TFT_Touch_LCD_Shield/raw/master/DFR0387%20%20OBD-II%20LCD%20Shield(V1.0).pdf)
![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Shopping from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&product_id=1500&search=DFR0387&description=true#.V7azQ_mqqAw) or [**DFRobot Distributor**.](http://www.dfrobot.com/index.php?route=information/distributorslogo)

