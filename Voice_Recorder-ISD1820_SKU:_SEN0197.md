---
title: Voice Recorder-ISD1820 SKU: SEN0197
permalink: /Voice_Recorder-ISD1820_SKU:_SEN0197/
---

![Voice Recorder-ISD1820](image/Name_SEN0197.jpg "wikilink")

Introduction
------------

This is the latest ISD1820 voice recorder module with integrated record and play functions. Easily record your voice by pressing the record button, speaking and then releasing the button when finished. The module is able to playback 10 seconds in total. Connect an 8Ω 3W speaker or an external active speaker for voice output. The module also has a 3 pin digital interface so you can connect it to an Arduino compatible microcontroller as a playback trigger.

Specification
-------------

-   Operating voltage: 5V
-   Recording time: 10 seconds
-   Sampling frequency: 6.4KHz
-   Repeatable recording times: 100,000
-   Dimensions: 37\*35 mm/ 1.46\*1.38 inches

Board Overview
------------


|                                                           |                                                              |
|-----------------------------------------------------------|--------------------------------------------------------------|
| ![center](image/SEN0197_board.jpg "wikilink") | |          |                                               |
                                                             |----------|-----------------------------------------------|
                                                             | **Name** | **Features**                                  |
                                                             | SPK1     | Speaker (Supports 8Ω@3W speaker)              |
                                                             | SPK2     | Active Speaker                                |
                                                             | PLAY     | Play Audio                                    |
                                                             | REC      | Record (Release the button to stop recording) |
                                                             ||                                                            |

Manual Control
--------------

1.  Press the record button to record; release the button to stop recording. The module supports 10s of recording and the red LED on the board will flash when the buffer is full.
2.  Press the play button to play the recording, adjusting the potentiometers on the board to adjust the speaker volume. At the end of playback, the red LED on the board will flash once.
3.  This module can control playback with an Arduino compatible microcontroller. See below for details.

Arduino Control
---------------

### Requirements

-   **Hardware**
    -   DFRduino UNO x1
    -   IO expansion shield V7 x1
-   **Software**
    -   Arduino IDE V1.6.5 [Click to Download Arduino IDE from Arduino®](https://www.arduino.cc/en/Main/Software)

### Connection Diagram

![center](image/SEN0197_Voice_Record_connection.png "wikilink")

### Sample Code

``` cpp
int Play_pin = 2;
void setup() {
  pinMode(Play_pin,OUTPUT);
  digitalWrite(Play_pin,LOW);
}

void loop() {
  digitalWrite(Play_pin,HIGH);
  delay(1000);
}
```

FAQ
---

|                                                                                                                    |
|--------------------------------------------------------------------------------------------------------------------|
| For any questions, advice or cool ideas to share, please visit [**DFRobot Forum**](http://www.dfrobot.com/forum/). |

More Documents
--------------

[Schematic](https://github.com/Arduinolibrary/DFRobot_Voice_Record_ISD1820/raw/master/Voice%20Recorder-ISD1820.pdf)
[SVG files](https://github.com/Arduinolibrary/DFRobot_Voice_Record_ISD1820/raw/master/Voice_Recorder.svg)
![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Shopping from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&product_id=1507&search=SEN0197&description=true#.V62YDvmqqAx) or [**DFRobot Distributor**.](http://www.dfrobot.com/index.php?route=information/distributorslogo)

