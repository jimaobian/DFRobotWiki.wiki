---
title: Romeo for Edison Controller SKU: DFR0350
permalink: /Romeo_for_Edison_Controller_SKU:_DFR0350/
---

![Romeo for Edison Controller](image/DFR0331.JPG "wikilink")

Introduction
------------

Romeo for Intel Edison is a multi-purpose, all-in-one development platform based on Intel Edison and Arduino SoC. It is especially designed to be useful for robotics applications. Romeo for Intel Edison is compatible with Arduino open source platform and Linux, and supports Java and C development environment. Users are able to extend this platform with thousands of existing shields and modules such as switches, sensors, LEDs, servos, motors easily with Romeo for Intel Edison. It can also be used as a standalone communication platform for software like flash, processing, Max/MSP and VVVV. The integrated 2 way DC motor driver and wireless capability allows you to start your project immediately without the need of any additional motor driver or wireless shield. The Romeo for Intel Edison inherits all functions of the Romeo all-in-one controller by integrating powerful functions the Intel Edison board possesses. You can describe it as a control board specially designed for robotics applications, carrying the powerful gene of Intel Edison and being compatible with Arduino.

|                                                                                                                                                                                                                                              |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **NOTE**: According to the Arduino IDE version update and Intel update, the wiki might be out of date, you could visit [FAQ](https://www.dfrobot.com/wiki/index.php?title=Romeo_for_Edison_Controller_SKU:_DFR0350#FAQ) for proper solution. |

Specification
-------------

|                                   |                                                                                                  |
|-----------------------------------|--------------------------------------------------------------------------------------------------|
| -   Microprocessor                |
                                     Intel Edison (dual-core processor, 500MHz Intel Atom CPU and 100MHz Intel Quark microcontroller)  |
| -   Operating Voltage             |
                                     5V                                                                                                |
| -   Output Voltage                |
                                     5V/3.3V                                                                                           |
| -   Input Voltage(limits)         |
                                     6-20V                                                                                             |
| -   Digital I/O pins              |
                                     14                                                                                                |
| -   Analog I/O pins               |
                                     6                                                                                                 |
| -   DC Current per I/O Pin        |
                                     10mA                                                                                              |
| -   Motor Driver Constant Current |
                                     2 x 2A                                                                                            |
| -   Size                          |
                                     100x88x15mm                                                                                       |

Application
-----------

-   Digital I/O pins :D0-D13, A0-A5
-   PWM Output interface :4 (Digital pins D3, D5, D6 and D9)
-   Support USB power and external power supply switch
-   Support SPI program port
-   Support 1 x I2C interface
-   Support 2 way motor drive (Peak Current: 2A)
-   Support Broadcom 43340 802.11 a/b/g/n dual band (2.4G and 5GHz) WiFi
-   Support Bluetooth 4.0

Pinout Diagram
--------------

![Romeo for Edison Controller](image/DFR0331_pinout.png "wikilink")

Tutorial
------------


### Romeo for Edison Controller Quick Start

#### A.The Construction of the Hardware Environment

Part List:

-   Romeo for Edison x1
-   Edison module x1
-   micro USB x1
-   Computer x1

![Part List](image/DFR0331_Part_List1.png "wikilink")

##### Hardware Connection Diagram

![Hardware Connection Diagram](image/DFR0331_PC_connection1.png "wikilink")

#### B.The Construction of the Software Environment

##### Operating System

**Windows 8.1**

##### Compile Environment

**A.Edison Arduion IDE**
Download [Edison Arduion IDE(winwos version)](https://communities.intel.com/docs/DOC-23242)
Extract to your local folder.

    NOTE: There is a bug with Edison Arduion IDE, you have to change your PC location to U.S to avoid IDE FC.

Control Panel--&gt;Change data, time or number formats--&gt;Format--&gt;English(United States) ![center](image/DFR0331_Postition.png "wikilink")

Open Edison Arduion IDE
**B.Install Driver**
Download [FTDI drivers](http://www.ftdichip.com/Drivers/CDM/CDM%20v2.10.00%20WHQL%20Certified.exe)
Install CDM v2.10.00 WHQL Certified.exe ![center](image/DFR0331_driver1.png "wikilink")
![center](image/DFR0331_driver2.png "wikilink")

Download [Intel Edison Drivers](https://communities.intel.com/docs/DOC-23242) ![center](image/DFR0331_Edison_driver.png "wikilink")

Install Edison Driver

![center](image/DFR0331_Edison_driver1.png "wikilink")
![center](image/DFR0331_Edison_driver2.png "wikilink")
![center](image/DFR0331_Edison_driver3.png "wikilink")
Open the Device Manager, and check Device Driver ![center](image/DFR0331_Edison_Device_Manager.png "wikilink")
**C.Quick test with the module**
Open Edison Arduino IDE and open a sample code "Blink"
![center](image/DFR0331_Edison_Quicktest_Blink.png "wikilink")
Select Tools--&gt;Board--&gt;Intel Edison
Select Tools--&gt;Serial Port--&gt;COM xx
![center](image/DFR0331_Edison_Quicktest_Board.png "wikilink")
When the uploading has been finished, the LED will be flashing once a second.

![center](image/DFR0331_Edison_Quicktest_Board_Blink.png "wikilink")

### Romeo for Edison Controller Typical Applications

#### Digital Application

##### A.LED Blink

Part List and Hardware Connection:

-   Micro USB cable x1
-   Romeo for Edison Controller x1
-   Intel® Edison x1
-   [Digital Piranha LED light module](https://www.dfrobot.com/index.php?route=product/product&product_id=632&search=led&description=true&page=5) x1

![center](image/DFR0331_Led_Blink.png "wikilink")

Sample code: Open Arduino IDE, Select Boards --&gt;Intel Edison and COM port

``` cpp
int led = 13;

// the setup routine runs once when you press reset:
void setup() {
// initialize the digital pin as an output.
  pinMode(led, OUTPUT);
}

// the loop routine runs over and over again forever:
void loop() {
  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);               // wait for a second
}
```

##### B.Button Test

Part List and Hardware Connection:

-   Micro USB cable x1
-   Romeo for Edison Controller x1
-   Intel® Edison x1
-   [Digital Piranha LED light module](https://www.dfrobot.com/index.php?route=product/product&product_id=632&search=led&description=true&page=5) x1
-   [Digital Push Button](https://www.dfrobot.com/index.php?route=product/product&product_id=1095&search=DFR0029&description=true) x1

![center](image/DFR0331_Button_Test.png "wikilink")

Sample code: Open Arduino IDE, Select Boards --&gt;Intel Edison and COM port

``` cpp

int buttonPin = 2;     // Define Button Pin D2
int ledPin =  13;      // Define LED Pin D13

int buttonState = 0;

void setup() {
  pinMode(ledPin, OUTPUT);     // Define D13 Output Mode
  pinMode(buttonPin, INPUT);   // Define D2 Input Mode
}

void loop(){
  buttonState = digitalRead(buttonPin);  //Read D2 Status

  if (buttonState == HIGH) {
    digitalWrite(ledPin, HIGH);   //Turn On LED
  }
  else {
    digitalWrite(ledPin, LOW);    //Turn Off LED
  }
}
```

##### C.Servo Control

Part List and Hardware Connection:

-   Micro USB cable x1
-   Romeo for Edison Controller x1
-   Intel® Edison x1
-   [Micro Servo](https://www.dfrobot.com/index.php?route=product/product&product_id=255&search=servo&description=true&category_id=48) x1

![center](image/DFR0331_Servo_Control.png "wikilink")

Sample code: Open Arduino IDE, Select Boards --&gt;Intel Edison and COM port

``` cpp
#include <Servo.h>

Servo myservo;  // create servo object to control a servo
                // a maximum of eight servo objects can be created

int pos = 0;    // variable to store the servo position

void setup()
{
  myservo.attach(9);  // attaches the servo on pin 9 to the servo object
}


void loop()
{
  for(pos = 0; pos < 180; pos += 1)  // goes from 0 degrees to 180 degrees
  {                                  // in steps of 1 degree
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
  for(pos = 180; pos>=1; pos-=1)     // goes from 180 degrees to 0 degrees
  {
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
}
```

    NOTE: Only PWM interface could control the Servo.

##### D.Motor Control

Part List and Hardware Connection:

-   Micro USB cable x1
-   Romeo for Edison Controller x1
-   Intel® Edison x1
-   [Micro Metal Gear Motor](https://www.dfrobot.com/index.php?route=product/product&product_id=874&search=FIT0302&description=true) x1

![center](image/DFR0331_Motor_Control.png "wikilink")

Sample code: Open Arduino IDE, Select Boards --&gt;Intel Edison and COM port
In this section, please down load the [DFRobot_Edison library V1.1](https://github.com/Arduinolibrary/DFRobot_Intel_Edison/raw/master/DFRobotEdison%20V1.1.zip) first.

    NOTE: The liberaries are still improving;in the event of any divergence between the wiki code and the example in the liberaries ,the liberaries version shall prevail.

``` cpp
#include <DFRobot.h>
#include <IIC1.h>

DFrobotEdison Motor;

void setup() {
  Motor.begin(M1); /*Initializes the motor drive*/

}

void loop() {
  Motor.move(); /*Start Motor*/

  delay(3000);
  Motor.setDirection(CLOCKWISE); /*Motor clockwise rotation*/
  Motor.setSpeed(100); /*Motor speed*/

  delay(3000);
  Motor.setDirection(ANTICLOCKWISE); /*Motor anticlockwise rotation*/
  Motor.setSpeed(200); /*Motor speed*/

  delay(3000);

  Motor.stop(); /*Stop*/

  delay(3000);
}
```

#### Analog Application

##### A.Analog Read

Part List and Hardware Connection:

-   Micro USB cable x1
-   Romeo for Edison Controller x1
-   Intel® Edison x1

<!-- -->

    NOTE: As Romeo for Edison is using Atmel mega 8 as Analog pins driver. Please download the IIC libary first.
    The library is keeping update, so some sample code and picture will be different to the old one.

Sample code: Open Arduino IDE, Select Boards --&gt;Intel Edison and COM port
In this section, please down load the [DFRobot_Edison library V1.1](https://github.com/Arduinolibrary/DFRobot_Intel_Edison/raw/master/DFRobotEdison%20V1.1.zip) first.

``` cpp
#include <DFRobot.h>
#include <IIC1.h>

unsigned int value = 0;

void setup() {
 Serial.begin(9600);
}

void loop() {

  value = analogRead(A0);

  Serial.println((int)value);

  delay(2000);
}
```

![center](image/DFR0331_Analog_value.png "wikilink")

Atmega8 Firmware Upgrade
------------------------

Tools: [FTDI programmer](http://www.dfrobot.com/index.php?route=product/product&product_id=147&search=ftdi&description=true) x1
Download the [Atmega8 firmware V1.2](https://github.com/Arduinolibrary/DFRobot_Intel_Edison/raw/master/NG%20V1.2.zip) (The newest firmware V1.1+ fixed IIC communication bug) ![center](image/DFR0331_Atmega8_firmware.png "wikilink")

FAQ
---

|                                                                                                                                                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| '''Q1. ''' No Arduino for Edison IDE download link could be found from the link you give, i.e.[Intel ... Downloads](https://software.intel.com/en-us/iot/hardware/edison/downloads), and after I finished installing all software, I got newest Arduino IDE 1.6, and there is no place for me to choose Intel to upload Blink.ino, what should I do? |


'''A. '''Welcome！ You can go to **Tools &gt; Board &gt; Boards Manager...**, and find **Intel i686 Edison**, click **Install** to make it. After you install the needed files, you could see Intel choice.

image:DFR0350 install edison in arduino 1.6 1.png| Q1. 1 Open Boards Manager image:DFR0350 install edison in arduino 1.6 2.png| Q1. 2 Install i686 Edison image:DFR0350 install edison in arduino 1.6 3.png| Q1. 3 Waiting to install finished image:DFR0350 install edison in arduino 1.6 4.png| Q1. 4 Choose the target board, Intel® Edison

|                                              |
|----------------------------------------------|
| '''Q2. ''' Win XP/ Win 7 incompatible issue. |


'''A. '''Interl Edison has a compatible issue on Win 7/Win XP, please upgrade your Operating System to Win 8/10.

|                                                                                           |
|-------------------------------------------------------------------------------------------|
| '''Q3. ''' My motors lose control/ Analog reading error/ TWI(IIC) communication not good. |


'''A. ''' It is for the TWI(IIC) issue, please upgrade Atmega8 firmware to the newest version, and use the corresponding newest library.

|                                                            |
|------------------------------------------------------------|
| '''Q4. ''' I can't debug via COM port without OTG plugged. |


'''A. ''' Internal Edison will detect the value of "VBUS" pin, and it doesn't permit debugging while "VBUS" is LOW. It means you need connect a OTG cable to OTG port.(It doesn't need to connect anything to OTG cable), when you want to debug Edison via the COM port.

|                                                                                                                        |
|------------------------------------------------------------------------------------------------------------------------|
| For any question/ advice/ cool idea to share with us, please visit [**DFRobot Forum**](http://www.dfrobot.com/forum/). |

Development Tools
-----------------

-   [Romeo for Edison Schematic](https://github.com/Arduinolibrary/DFRobot_Intel_Edison/blob/master/Romeo%20for%20Edison%20Controller%20Schematic.pdf?raw=true)
-   [Romeo for Edison library V1.1](https://github.com/Arduinolibrary/DFRobot_Intel_Edison/raw/master/DFRobotEdison%20V1.1.zip)
-   [Atmel mega8 firmware V1.2](https://github.com/Arduinolibrary/DFRobot_Intel_Edison/raw/master/NG%20V1.2.zip)
-   [Intel Edison Getting Started Tutorial](https://communities.intel.com/docs/DOC-23147)
-   [Edison Related Software Download](https://communities.intel.com/docs/DOC-23242)
-   [Edison Firmware Update Tutorial](https://communities.intel.com/docs/DOC-23192)
-   [Build your Own Edison System Image Tutorial](https://communities.intel.com/docs/DOC-23159)
-   [Intel Edison Introduction](https://communities.intel.com/docs/DOC-23139)
-   [Edison Module Introduction Webpage](http://www.intel.com/content/www/us/en/do-it-yourself/edison.html)
-   [Edison Development Forum](https://communities.intel.com/community/makers/edison/getting-started?_ga=1.101445057.1901666174.1406084086)

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Romeo for Edison Controller(SKU:DFR0350)](https://www.dfrobot.com/index.php?route=product/product&product_id=1238&search=DFR0350&description=true)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink")

[category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")