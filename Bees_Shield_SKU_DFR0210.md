---
title: Bees Shield SKU:DFR0210
permalink: /Bees_Shield_SKU:DFR0210/
---

![Product Name](image/DFR0210.jpg "wikilink")

Introduction
------------

Have you ever been in a situation where you need two communication methods for your project? How about when a serial port is occupied by another serial device, and you still need to setup wireless communication?
The DFRobot Bees shield can solve these problems. The Bees shield is compatible with Arduino boards such as UNO R3 and Leonardo it has a large prototyping shield giving you plenty of space to experiment and add extra components to your project.
Thanks to its uniform interface, there are a huge number of devices compatible with the xBee socket: xBee, WiFi xBee, Bluetooth Bee, zigBee, etc.
The Bees shield is also stackable giving you more flexibility with your projects. Although it is an old design, it is still very practical!

Specification
-------------

-   Operating Voltage: 3.3V~5V
-   xBee slots: 2
-   Serial port: Hardware Serial port and Software Serial port
-   Arduino compatible
-   DIP prototyping area
-   Dimension: 92 mm \* 56 mm/ 3.62 inches \* 2.2 inches

Board Overview
--------------

<table>
<tbody>
<tr class="odd">
<td><p><a href="/image:DFR0210-LINE.jpg" title="wikilink">600px|center</a></p></td>
<td><table>
<tbody>
<tr class="odd">
<td><p><strong>Num</strong></p></td>
<td><p><strong>Label</strong></p></td>
<td><p><strong>Description</strong></p></td>
</tr>
<tr class="even">
<td><p>1</p></td>
<td><p>LED</p></td>
<td><p>Bee1 Indicator LED</p></td>
</tr>
<tr class="odd">
<td><p>2</p></td>
<td><p>LED</p></td>
<td><p>Bee2 Indicator LED</p></td>
</tr>
<tr class="even">
<td><p>3</p></td>
<td><p>RUN/PROG Switch</p></td>
<td><p>Programming Switch</p></td>
</tr>
<tr class="odd">
<td><p>4</p></td>
<td><p>EN</p></td>
<td><p>Hardware Serial Port Enable Pin for Bee1 and Bee2</p></td>
</tr>
<tr class="even">
<td><p>5</p></td>
<td><p>xBee TX &amp; RX</p></td>
<td><p>xBee_TX and xBee_RX pins</p></td>
</tr>
<tr class="odd">
</tr>
<tr class="even">
<td><p>6</p></td>
<td><p>Bee1 Hardware/Software Serial Port Switch</p></td>
<td><p>&quot;A&quot; → Hardware Serial Port<br />
&quot;S&quot; → Software Serial Port</p></td>
</tr>
<tr class="odd">
<td><p>7</p></td>
<td><p>Bee2 Hardware/Software Serial Port Switch</p></td>
<td><p>&quot;A&quot; → Hardware Serial Port<br />
&quot;S&quot; → Software Serial Port</p></td>
</tr>
<tr class="even">
</tr>
<tr class="odd">
<td><p>8</p></td>
<td><p>Reset</p></td>
<td><p>Arduino Reset</p></td>
</tr>
<tr class="even">
<td><p>9</p></td>
<td><p>Wireless Programming</p></td>
<td><p>Short DTR when you need the wireless programming function</p></td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

{|style="background-color:\#F2DEDE; color:\#B84442; padding:10px;" |-style="vertical-align:top;" |![center](image/warning_yellow.png "wikilink") |style="float:left; margin-left: 10px;"| Note:
\***3. Programmable Switch**:
Set the switch to "PROG" when you upload a program
Set the switch to "RUN", when you use the hardware serial port

-   **5. xBee TX & RX**: The silk-screen shows the xBee RX & TX pins, which connect to the Arduino TX & RX ones. It means if you define D2 as Arduino_RX in the code, you should connect to D2 to xBee_TX on the shield. The same goes for Arduino_TX.

|}

Tutorial
--------

In this Tutorial, we will use two [BLE Link](http://www.dfrobot.com/index.php?route=product/product&product_id=1073&search=usb+ble+link&description=true#.VnUcLfnvPIU) modules as wireless modules

|                  |
|------------------|
| ### Requirements |

-   **Hardware**
    -   UNO x1
    -   Bees Shield x1
    -   BLE LINK x2
    -   Android or iOS device x1

<!-- -->

-   **Software**
    -   Arduino IDE V1.6.5 [Click to Download Arduino IDE from Arduino®](https://www.arduino.cc/en/Main/Software)
    -   [Install the APK file](https://raw.githubusercontent.com/DFRobot/BlunoBasicDemo/master/Android/BlunoBasicDemo.apk) into your Android phone
    -   Compile the [source code](https://github.com/DFRobot/BlunoBasicDemo/tree/master/IOS/BlunoBasicDemo) into your Apple device

![center](image/DFR0210-BLELINK.jpg "wikilink")
{|style="width: 95%;background-color:\#FFEFCF;" |

=== Bee1 &lt;==&gt; Hardware Serial Port; Bee2 &lt;==&gt; Software Serial Port === |}

|                         |
|-------------------------|
| #### Connection Diagram |

If you need Bee1 working with the hardware serial port, and Bee2 working with the software serial port, you can change the jumpers and switches like so:
![center](image/DFR0210-CON1.png "wikilink")
{|style="width: 95%;background-color:\#FFEFCF;" |

#### Sample Code

|}

``` cpp
/*
 # This sample code is used to test the Bees shield.
 # Editor : Mickey
 # Ver    : 1.0
 # Product: Bees shield
 # SKU    : DFR0210
 # The circuit:
   software RX is digital pin 2 (connect to TX of Bee2 device)
   software TX is digital pin 3 (connect to RX of Bee2 device)
*/

#include <SoftwareSerial.h>

SoftwareSerial mySerial(2, 3); // UNO RX -- Bee TX, UNO TX -- Bee RX

void setup()
{
  Serial.begin(115200);
  mySerial.begin(115200);
  delay(50);

}
void loop()
{
  Serial.println("this is Bee1 hardware!");
  mySerial.println("this is Bee2 software!");
  delay(500);
}
```

{|style="width: 95%;background-color:\#FFEFCF;" |

#### Result

|}

`image:DFR0210-APP1.jpg`
`image:DFR0210-APP.jpg`

|                                                                                    |
|------------------------------------------------------------------------------------|
| === Bee2 &lt;==&gt; Hardware Serial Port; Bee1 &lt;==&gt; Software Serial Port === |

{|style="width: 95%;background-color:\#FFEFCF;" |

#### Connection Diagram

|} If you need Bee1 working with the software serial port, and Bee2 working with the hardware serial port, you can change the jumpers and switches like so:
![center](image/DFR0210-CON.png "wikilink")

|                  |
|------------------|
| #### Sample Code |

``` cpp
/*
 # This sample code is used to test the Bees shield.
 # Editor : Mickey
 # Ver    : 1.0
 # Product: Bees shield
 # SKU    : DFR0210
 # The circuit:
   software RX is digital pin 2 (connect to TX of Bee1 device)
   software TX is digital pin 3 (connect to RX of Bee1 device)
*/

#include <SoftwareSerial.h>

SoftwareSerial mySerial(2, 3); // UNO RX -- Bee TX, UNO TX -- Bee RX

void setup()
{
  Serial.begin(115200);
  mySerial.begin(115200);
  delay(50);

}
void loop()
{
  Serial.println("this is Bee2 hardware!");
  mySerial.println("this is Bee1 software!");
  delay(500);
}
```

{|style="width: 95%;background-color:\#FFEFCF;" |

#### Result

|}

`image:DFR0210-APP2.jpg`
`image:DFR0210-APP3.jpg`

|                                                                    |
|--------------------------------------------------------------------|
| === Bees &lt;==&gt; Using The Hardware Serial Port Alternately === |

{|style="width: 95%;background-color:\#FFEFCF;" |

#### Connection Diagram

|} If you need both BLE LINK modules working with the hardware serial port alternately, you can change the jumpers and switches like so:
(You can select a pin from digital 4-12 as the xBee Enable pin to make them work. The following example uses "D4".
![center](image/DFR0210-CON2.png "wikilink")
{|style="width: 95%;background-color:\#FFEFCF;" |

#### Sample Code

|}

``` cpp
/*
 # This sample code is used to test an Arduino hardware serial switch.
 # Editor : Mickey
 # Ver    : 1.0
 # Product: Bees shield
 # SKU    : DFR0210
*/

void setup()
{
  Serial.begin(115200);
  pinMode(4, OUTPUT);
  delay(500);
}
void loop()
{
  digitalWrite(4, LOW);
  Serial.println("this is Bee1 hardware!");
  Serial.println(" ");
  delay(500);

  digitalWrite(4, HIGH);
  Serial.println("this is Bee2 hardware!");
  Serial.println(" ");
  delay(500);
}
```

{|style="width: 95%;background-color:\#FFEFCF;" |

#### Result

|}

`image:DFR0210-APP1.jpg`
`image:DFR0210-APP3.jpg`

<table>
<tbody>
<tr class="odd">
<td><p><strong>NOTE</strong>: The Bees Shield only has three modes above. Currently it is not possible to make two Bees work with the software serial port at the same time.<br />
</p></td>
</tr>
</tbody>
</table>

FAQ
---

There are no questions about this product yet. If you have any problems or suggestions, you are welcome to email us or post on the DFRobot forum!

{|style="background-color:\#FCF8E3;color:\#8A6D3B;000;" |style="padding: 10px;"| For any questions/advice/cool ideas to share, please visit the [**DFRobot Forum**](http://www.dfrobot.com/forum/) or email techsupport@dfrobot.com |}

More
----

[schematic](https://github.com/Arduinolibrary/DFRobot_Bees_shield/raw/master/Bees%20shield%20V1.3%20sch.pdf)

![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Get it from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&product_id=1393&search=DFR0210&description=true#.VsK8gPmF6Uk) or [**DFRobot Distributor**](http://www.dfrobot.com/index.php?route=information/distributorslogo).

