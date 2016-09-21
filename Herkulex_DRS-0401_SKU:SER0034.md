---
title: Herkulex DRS-0401 SKU:SER0034
permalink: /Herkulex_DRS-0401_SKU:SER0034/
---

![Herkulex DRS-0401_SER0034](image/SER0034.JPG "wikilink")

Introduction
------------

Herkulex DRS-0401 is state of the art modular smart servos incorporating motor, gear reducer, control circutry and communications capability in one single package. Through Premium FAULHABER Coreless DC, this servo can provide the stall torque up to 5.1 N.m at 14.8V, which is really amazing.

Equipped with serial adapting pieces including Horn, Horn Bolt(M 3\*6), Bracket Assembly Bolt(M 2.6\*4), Wire Harness(200mm) and with it's amazing structure, DRS-0401 is extremely easy to assemble. Two connectors attached to each servo allows serial connection as well as parallel connection if required.

It carries different Control Algorithms like PID, Feedforward, Trapezoidal Velocity Profile so on and so forth, which makes the movement smoothly and precisely. By Using UART Serial communications ,we can lightly change the speed, position, LED, operational compliance, stop and operational status of up to 254 servos simultaneoulsy at once. Meanwhile we can get the feedback such as internal temperature, position, and overload sensors.

Servos are capable of diagnosing seven different types of errors which are then indicated by the LED. And we can directly control the RGB of the LED for diagnostics and decorative purposes. It's especially suitable to mechanical arms, robots, joints and etc.

Application
-----------

-   Education
-   Robot Arm
-   Humanoid Robot
-   Hexapod Robot
-   Any other servo driven application

Mechanical specification
------------


-   Premium FAULHABER Coreless DC Motor
-   Rotation angle range: 320° Continuous Rotation (Velocity Control)
-   Resolution: Approximately 0.163° (2048 steps)
-   Stall torque: 5.1 N∙m （14.8v）
-   Maximum Speed: 0.162s/60° (14.8v)
-   Gear: 1:202, Super Reinforced Metal
-   Size: 56mm(W) x 35.0mm(D) x 38mm(H)
-   Weight: 123g

Electrical specification
------------------------

-   Working Voltage: 9.5-14.8VDC(Optimized 12V)
-   Rated Current: 30mA @ 14.8V
-   Communication Link: Full Duplex Asynchronous Serial(TTL Level), Binary Packet, Multi Drop
-   Multi control through Servo ID: 0 ~ 253, 254(Broadcast only)
-   Maximum Baud Rate: 1Mbps
-   Feedback: 4 Position, Speed, Temperature, Load, Voltage, Real Time Tick etc.
-   Various Control Algorithm: PID, Feedforward, Trapezoidal Velocity Profile, Velocity Override, Velocity Control Torque Saturator & Offset, Overload Protection, Neutral Calibration, Dead Zone

Connection Diagram
------------------

![HerkuleX on UNO](image/HerkuleX_0401_UNO.jpg "wikilink") '''Tips: There is only one Hardware Serial port on UNO, so that Software Serial has to be used. However, the default baud rate of HerkuleX is up to 115200, which may be unstable when using the Software Serial. Thus it's recommended to change the baud rate of HerkuleX to 57600 first. '''

### Servo Motor Pinout

Black :GND

Red :VDD(12V)

Blue :TXD

Yellow :RXD
![HerkuleX on Mega](image/HerkuleX_0401_Mega.jpg "wikilink")

Tips: There is no such problem as above with Mega as it has several Hardware Serial port.

### Servo Motor Pinout

Black :GND

Red :VDD(12V)

Blue :TXD

Yellow :RXD

Sample Code for UNO
-------------------

``` cpp
#include <Herkulex.h>

int n=0xfd; //motor ID - verify your ID !!!!

void setup()
{
  delay(2000);  //a delay to have time for serial monitor opening
  Serial.begin(115200);    // Open serial communications
  Serial.println("Begin");
  Herkulex.begin(115200,10,11); //open serial with rx=10 and tx=11
  Herkulex.reboot(n); //reboot first motor
  delay(500);
  Herkulex.initialize(); //initialize motors
  delay(200);
}

void loop(){
  Serial.println("Move Angle: -100 degrees");
  Herkulex.moveOneAngle(n, -100, 1000, LED_BLUE); //move motor with 300 speed
  delay(1200);
  Serial.print("Get servo Angle:");
  Serial.println(Herkulex.getAngle(n));
  Serial.println("Move Angle: 100 degrees");
  Herkulex.moveOneAngle(n, 100, 1000, LED_BLUE); //move motor with 300 speed
  delay(1200);
  Serial.print("Get servo Angle:");
  Serial.println(Herkulex.getAngle(n));
}
```

Sample Code for Mega
--------------------

``` cpp
#include <Herkulex.h>
int n=0xfd; //motor ID - verify your ID !!!!

void setup()
{
  delay(2000);  //a delay to have time for serial monitor opening
  Serial.begin(115200);    // Open serial communications
  Serial.println("Begin");
  Herkulex.beginSerial1(115200); //open serial port 1
  Herkulex.reboot(n); //reboot first motor
  delay(500);
  Herkulex.initialize(); //initialize motors
  delay(200);
}

void loop(){
  Serial.println("Move Angle: -100 degrees");
  Herkulex.moveOneAngle(n, -100, 1000, LED_BLUE); //move motor with 300 speed
  delay(1200);
  Serial.print("Get servo Angle:");
  Serial.println(Herkulex.getAngle(n));
  Serial.println("Move Angle: 100 degrees");
  Herkulex.moveOneAngle(n, 100, 1000, LED_BLUE); //move motor with 300 speed
  delay(1200);
  Serial.print("Get servo Angle:");
  Serial.println(Herkulex.getAngle(n));

}
```

Documents
---------

-   [Arduino library](http://www.dfrobot.com.cn/download/Herkulex_library.zip)
-   [Arduino library Manual](http://robottini.altervista.org/dongbu-herkulex-arduino-library-2)
-   [Datasheet](http://www.dfrobot.com.cn/download/%5BEng%5DHerkuleX0401manual_130411.pdf)

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Herkulex DRS-0401_SKU:SER0034](http://www.dfrobot.com/index.php?route=product/product&path=48&product_id=967#.UniKdpH7k8M)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: SER Series](/category:_SER_Series "wikilink") [category: Motors-Servos](/category:_Motors-Servos "wikilink") [category: source](/category:_source "wikilink")

[category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")