---
title: FIT0441 Brushless DC Motor with Encoder 12V 159RPM
permalink: /FIT0441_Brushless_DC_Motor_with_Encoder_12V_159RPM/
---

![Product Name](image/FIT0441.jpg "wikilink")

Introduction
------------

This is a new brushless DC motor with the added bonus of a built-in motor driver - this means it doesn't need any external motor drivers and you can connect it to an Arduino directly!

The motor comes with direction control, PWM rotational speed control and frequency feedback output. It is suitable for miniature-sized mobile robotic platforms. With the motor speed feedback signal, it is useful in cyclic control systems.

Specification
-------------

-   Operating Voltage: 12V
-   Motor Rated Speed: 7100-7300rpm
-   Torque: 2.4kg\*cm
-   Speed: 159 rpm/min approx.
-   Reduction ratio: 45:1
-   Signal cycle pulse number: 45\*6 (Each cycle outputs 6 pulse)
-   Control mode:
    -   PWM speed control
    -   Direction control
    -   Feedback pulse output

![](image/FIT0441-SIZE.jpg "wikilink")

Pins
----

|                                                        |
|:------------------------------------------------------:|
| ![right](image/FIT0441-PIN.png "wikilink") |

<table>
<tbody>
<tr class="odd">
<td><p><strong>Label</strong></p></td>
<td><p><strong>Name</strong></p></td>
<td><p><strong>Description</strong></p></td>
</tr>
<tr class="even">
<td><p>1</p></td>
<td><p>black</p></td>
<td><p>POWER- (GND)</p></td>
</tr>
<tr class="odd">
<td><p>2</p></td>
<td><p>red</p></td>
<td><p>POWER+ (12V)</p></td>
</tr>
<tr class="even">
<td><p>3</p></td>
<td><p>yellow</p></td>
<td><p>FG frequency feedback output</p></td>
</tr>
<tr class="odd">
<td><p>4</p></td>
<td><p>white</p></td>
<td><p>PWM Control, 0-5V</p></td>
</tr>
<tr class="even">
<td><p>5</p></td>
<td><p>blue</p></td>
<td><p>Direction Pin:<br />
+5V or dangling, motor moves forward;<br />
GND or cathode, motor moves backward.</p></td>
</tr>
</tbody>
</table>

|}

Tutorial
--------

Here is a example how to use this motor, Just follow the guide, and you will get it work.

|                  |
|------------------|
| ### Requirements |

First, prepare the following hardware and software.

-   **Hardware**
    -   UNO x1
    -   Motor x1

<!-- -->

-   **Software**
    -   Arduino IDE V1.6.5 [Click to Download Arduino IDE](https://www.arduino.cc/en/Main/Software)

|                        |
|------------------------|
| ### Connection Diagram |

After the hardware, the module is connected with the UNO in the following diagram.

![500px](image/FIT0441-CONNECT.png "wikilink")

{|style="width: 100%;background-color:\#F9E3B8;" |

### Sample Code

|}

1.  Open the Arduino IDE and copy the following code to the IDE. Select your board's serial port and the board type (e.g. Arduino UNO) and upload the sample code.
2.  Open the Serial monitor.
3.  Enter a number **between 0 and 255** to set the motor's speed. (0: Maxmum speed; 255: Stop)
    -   The code will alternates its rotation direction every 5 seconds.

``` cpp
int i = 0;
unsigned long time = 0;
bool flag = HIGH;

void setup() {
  // put your setup code here, to run once:
  Serial.begin(115200);
  pinMode(10, OUTPUT); //PWM PIN 10  with white line
  pinMode(11, OUTPUT);//direction control PIN 11 with blue line
}

void loop() {
  // put your main code here, to run repeatedly:
  if (millis() - time > 5000)  {
    flag = !flag;
    digitalWrite(11, flag);
    time = millis();
  }
  if (Serial.available())  {
    analogWrite(10, Serial.parseInt());  //input speed (must be int)
    delay(200);
  }
  for(int j = 0;j<8;j++)  {
    i += pulseIn(9, HIGH, 500000); //SIGNAL OUTPUT PIN 9 with  white line,cycle = 2*i,1s = 1000000us，Signal cycle pulse number：27*2
  }
  i = i >> 3;
  Serial.print(111111 / i); //speed   r/min  (60*1000000/(45*6*2*i))
  Serial.println("  r/min");
  i = 0;
}

```

![400px](image/FIT0441-serial.png "wikilink")

More
----

|                                                                                                                       |
|-----------------------------------------------------------------------------------------------------------------------|
| If you have any questions or cool ideas to share, please visit the [**DFRobot Forum**](http://www.dfrobot.com/forum/) |

![link=<http://www.dfrobot.com/>](image/shopping_car.png "wikilink") BUY from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&product_id=1364&search=FIT0441&description=true#.VsK3iPmF6Uk) or [**DFRobot Distributor** List](http://www.dfrobot.com/index.php?route=information/distributorslogo)

