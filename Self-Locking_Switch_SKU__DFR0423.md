---
title: Self-Locking Switch SKU: DFR0423
permalink: /Self-Locking_Switch_SKU:_DFR0423/
---

![Self-Locking Switch](image/Name_DFR0423.jpg "wikilink")

Introduction
------------

This module is a self locking switch. Press the button to turn it to the "on" state. Press it again to turn it to the "off" state. The board has immersion gold plating and is compatible with the "gravity" 3 pin interface, making it easy to connect to an Arduino I/O expansion shield.

Specification
-------------

-   Operating Voltage: +3.3-5V
-   Output Type: Digital
-   Interface Mode: PH2.0-3P
-   Dimension: 30\*22mm/1.18\*0.86 inches

Pinouts
-------

![center](image/DFRXXXXXX.png "wikilink")

Tutorial
--------

This is a simple test code that will test if the button is pressed or not.
## Requirements


-   **Hardware**
    -   UNO x1
    -   Self-Locking Switch x1
    -   Jumper Wires
-   **Software**
    -   Arduino IDE V1.6.8 [Click to Download Arduino IDE from Arduino®](https://www.arduino.cc/en/Main/Software)

## Wiring Diagram


![连线图](image/Self-Locking_Switch连线图.png "wikilink")

### Sample Code:

``` cpp

/***************************************************
* Self-Locking Switch
* ****************************************************
* This example lights the LED when the button is pressed

* @author linfeng(490289303@qq.com)
* @version  V1.0
* @date  2016-1-25

* GNU Lesser General Public License.
* See <http://www.gnu.org/licenses/> for details.
* All above must be included in any redistribution
* ****************************************************/


int ledPin = 13;
int inputPin = 4;

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(inputPin, INPUT);
}

void loop(){
  int val = digitalRead(inputPin);
  if (val == HIGH) {
    digitalWrite(ledPin, HIGH);
  } else {
    digitalWrite(ledPin, LOW);
  }
}
```

### Results

When you press the button, the LED connected to pin 13 of the micro controller will turn on; press the button again and the LED will turn off.

FAQ
---

There are no questions about this product yet. If you have any problems or suggestions, you are welcome to post on the DFRobot forum.

{|style="background-color:\#FCF8E3;color:\#8A6D3B;000;" |style="padding: 10px;"| For any questions/advice/cool ideas to share, please visit [**DFRobot Forum**](http://www.dfrobot.com/forum/). |}

More
----

[Schematic](https://github.com/Arduinolibrary/DFRobot_Digital_Self_Locking_Switch/raw/master/Self-Locking%20Switch%20schematic.pdf)
[layout](https://github.com/Arduinolibrary/DFRobot_Digital_Self_Locking_Switch/raw/master/Self-Locking_Switch%20layout.pdf)
[SVG file](https://github.com/Arduinolibrary/DFRobot_Digital_Self_Locking_Switch/raw/master/Self-Locking_Switch.svg)

:![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Shopping from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&path=48&product_id=1456&sort=p.date_added&order=DESC#.V5G2I_mqqAw) or [**DFRobot Distributor**.](http://www.dfrobot.com/index.php?route=information/distributorslogo)