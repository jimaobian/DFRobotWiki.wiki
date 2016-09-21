---
title: Arduino Shield
permalink: /Arduino_Shield/
---

==Arduino  I/O Expansion Shield==
### Introduction
The Arduino I/O Expansion Shield provides an easy way to connect sensors, servos and RS485 device to Arduino board.  It expands Arduino’s Digital I/O and Analog Input Pins with Power and GND.  It also provides separate PWM Pins which are compatible with standard servo connector. Another unique feature is that the I/O shield has a build-in RS485 converter which allows Arduino communicating with RS485 devices.  The communication socket provides an extremely easy way to plug a wireless module such as APC220 RF module and DF-Bluetooth module.  It has an individual power input for Servos. A servo power jumper allows user to select using external power or internal power to drive the Servos.
### Diagram
[[/image:Arduino_Shield1.png|thumb|600px|center|Arduino I/O Expansion Shield]]

### Sample Code
Not available
<br>
[[/image:nextredirectltr.png|image:nextredirectltr.png]]Go Shopping [Arduino  I/O Expansion Shield(SKU: DFR0014)]

==Arduino Motor Shield (L293)==
​                               
### Introduction
This motor shield allows Arduino to drive two channel DC motors. It uses a L293B chip which deliveries output current up to 1A (2A for L298P version) each channel.  The speed control is achieved through conventional PWM which can be obtained from Arduino’s PWM output Pin 5 and 6. The enable/disable function of the motor control is signalled by Arduino Digital Pin 4 and 7.
Roboduino Motor Shield uses PWM output Pin 6 and 9 and Digital Pin 7 and 8.

The Motor shield is powered directly from Arduino. It is strongly advised that use external power supply to power the Arduino instead of the USB power supply.
​                                                                        
### Diagram
[[/image:Arduino_Shield2.png|thumb|600px|center| Motor Shield]]
​                                                                        
### Pin Allocation
{|border="1"
!style="background:#7dc2f5"|Pin
!style="background:#7dc2f5"|Function
|-
|align="center"|Digital 4
|align="center"|Motor 2 Direction control
|-
|align="center"|Digital 5
|align="center"|Motor 2 PWM control
|-
|align="center"|Digital 6
|align="center"|Motor 1 PWM control
|-
|align="center"|Digital 7
|align="center"|Motor 1 Direction control
|}

### Sample Code
<source lang="cpp">
//This motor shield use Pin 6,5,7,4 to control the motor
// Simply connect your motors to M1+,M1-,M2+,M2-
// Upload the code to Arduino/Roboduino
// Through serial monitor, type 'a','s', 'w','d','x' to control the motor
// www.dfrobot.com
// Last modified on 24/12/2009

int EN1 = 6;  
int EN2 = 5;  //Roboduino Motor shield uses Pin 9
int IN1 = 7;
int IN2 = 4; //Latest version use pin 4 instead of pin 8



void Motor1(int pwm, boolean reverse)
        {
          analogWrite(EN1,pwm); //set pwm control, 0 for stop, and 255 for maximum speed
         if(reverse)
         {
          digitalWrite(IN1,HIGH);    
         }
        else
        {
          digitalWrite(IN1,LOW);    
         }
        }  

void Motor2(int pwm, boolean reverse)
        {
          analogWrite(EN2,pwm);
         if(reverse)
         {
          digitalWrite(IN2,HIGH);    
         }
        else
        {
          digitalWrite(IN2,LOW);    
         }
        }  

void setup()
{
    int i;
   // for(i=6;i<=9;i++) //For Roboduino Motor Shield
   // pinMode(i, OUTPUT);  //set pin 6,7,8,9 to output mode

    for(i=5;i<=8;i++)  //For Arduino Motor Shield
    pinMode(i, OUTPUT);  //set pin 4,5,6,7 to output mode

    Serial.begin(9600);   
}


void loop()
{
  int x,delay_en;
  char val;
  while(1)
  {
    val = Serial.read();
    if(val!=-1)
       {
          switch(val)
           {
             case 'w'://Move ahead
                        Motor1(100,true);  //You can change the speed, such as Motor(50,true)
                        Motor2(100,true);

                         break;
             case 'x'://move back
                        Motor1(100,false);
                        Motor2(100,false);
                         break;
             case 'a'://turn left
                        Motor1(100,false);
                        Motor2(100,true);
                         break;       
             case 'd'://turn right
                        Motor1(100,true);
                        Motor2(100,false);
                        break;   
               case 's'://stop
                        Motor1(0,false);
                        Motor2(0,false);
                         break;

           }     

       }

  }                           
}
</source>

==Arduino Motor Shield  (L298N)==
### Introduction
This motor shield allows Arduino to drive two channel DC motors. It uses a L298N chip which deliveries output current up to 2A each channel.  The speed control is achieved through conventional PWM which can be obtained from Arduino’s PWM output Pin 5 and 6. The enable/disable function of the motor control is signalled by Arduino Digital Pin 4 and 7.

The Motor shield can be powered directly from Arduino or from external power source. It is strongly encouraged to use external power supply to power the motor shield.
* Logic Control Voltage：5V (From Arduino)
* Motor Driven Voltage：4.8～35V  (From Arduino or External Power Source)
* Logic supply current Iss：≤36mA
* Motor Driven current Io：≤2A
* Maximum power consumption：25W（T=75℃）
* PWM、PLL Speed control mode
* Control signal level:
      High：2.3V≤Vin≤5V   Low：-0.3V≤Vin≤1.5V

### Diagram
[[/image:Arduino_Shield3.png|thumb|600px|center|Motor Shield]]

'''Control Mode Selection Jumpers:'''
The shield supports PWM and PLL(Phased Locked Loop) control Modes.  The PWM mode uses E1 and E2 to generate PWM signal. The PLL mode uses M1 and M2 to generate phase control signal.  
[[/image:Arduino_Shield4.png|thumb|600px|center|Control Mode Selection Jumpers]]

'''Motor Terminal: '''
Two DC motors are connected to blue motor terminals. The male header behide the terminals are the same as the motor terminals.
[[/image:Arduino_Shield5.png|thumb|300px|center|Motor terminal]]
'''PWRIN：'''
The motors can be powered by external power supply when the motor current exceeds the limits provided from the Arduino.  The swith between external and Arduino power is implemented by two jumpers.
* PWRIN: External Power
* VIN: Arduino Power
  ::::[[/image:Arduino_Shield6.png|thumb|300px|left|The motors are powered by external power supply]]
  [[/image:Arduino_Shield7.png|thumb|300px|right|The motors are powered by external power supply]]
  <br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>
  ''NOTE: When the motor shield is powered by external power source, make sure the external power source  and  Arduino have the same GND. ''


'''Control Signal Truth Table：'''
{|border="1" cellspacing="0" cellpadding="5" width="400px"
!E1
!M1
!   
!E2
!M2
!   
|-
|L
|X
|Motor 1 Disabled
|L
|X
|Motor 2 Disabled
|-
|H
|H
|Motor 1 Backward
|H
|H
|Motor 2 Backward
|-
|PWM
|X
|PWM Speed control
|PWM
|X
|PWM Speed control
|}
''Note：H is High level ;L is Low level ;PWM is Pulse Width Modulation signal; X is any voltage level''

### Pin Allocation
{|{|border="1"
|+ "PWM Mode"
!style="background:#7dc2f5"|Pin
!style="background:#7dc2f5"|Function
|-
|align="center"|Digital 4
|align="center"|Motor 2 Direction control
|-
|align="center"|Digital 5
|align="center"|Motor 2 PWM control
|-
|align="center"|Digital 6
|align="center"|Motor 1 PWM control
|-
|align="center"|Digital 7
|align="center"|Motor 1 Direction control
|}
<br>
{|border="1"
|+ "PLL Mode"
!style="background:#7dc2f5"|Pin
!style="background:#7dc2f5"|Function
|-
|align="center"|Digital 4
|align="center"|Motor 2 Enable control
|-
|align="center"|Digital 5
|align="center"|Motor 2 Direction control
|-
|align="center"|Digital 6
|align="center"|Motor 1 Direction control
|-
|align="center"|Digital 7
|align="center"|Motor 1 Enable control
|}

### Sample Code
<source lang="cpp">
//Arduino PWM Speed Control：
int E1 = 6;   
int M1 = 7;
int E2 = 5;                         
int M2 = 4;                           

void setup()
{
    pinMode(M1, OUTPUT);   
    pinMode(M2, OUTPUT);
}

void loop()
{
  int value;
  for(value = 0 ; value <= 255; value+=5)
  {
    digitalWrite(M1,HIGH);   
    digitalWrite(M2, HIGH);       
    analogWrite(E1, value);   //PWM Speed Control
    analogWrite(E2, value);   //PWM Speed Control
    delay(30);
  }  
}

Arduino PLL Speed Control：
int E1 = 7;   
int M1 = 6;
int E2 = 4;                         
int M2 = 5;                           

void setup()
{
    pinMode(M1, OUTPUT);   
    pinMode(M2, OUTPUT);
}

void loop()
{
  int value;
  for(value = 0 ; value <= 255; value+=5)
  {
    digitalWrite(M1,HIGH);   
    digitalWrite(M2, HIGH);       
    analogWrite(E1, value);   //PLL Speed Control
    analogWrite(E2, value);   //PLL Speed Control
    delay(30);
  }  
}
</source>
==Arduino LCD&KeyPad Shield==
### Introduction
The LCD Keypad shield is developed for Arduino compatible boards, to provide a user-friendly interface that allows users to go through the menu, make selections etc. It consists of a 1602 white character blue backlight LCD. The keypad consists of 5 keys — select, up, right, down and left. To save the digital IO pins, the keypad interface uses only one ADC channel. The key value is read through a 5 stage voltage divider.
### Diagram
[[/image:Arduino_Shield8.png|thumb|600px|center|LCD&Keypad Shield Diagram]]
[[/image:Arduino_Shield9.png|thumb|600px|center|Pin Out Diagram]]
### Pin Allocation
{|border="1"
!style="background:#7dc2f5"|Pin
!style="background:#7dc2f5"|Function
|-
|align="center"|Analog 0
|align="center"|Button (select, up, right, down and left)
|-
|align="center"|Digital 4
|align="center"|DB4
|-
|align="center"|Digital 5
|align="center"|DB5
|-
|align="center"|Digital 6
|align="center"|DB6
|-
|align="center"|Digital 7
|align="center"|DB7
|-
|align="center"|Digital 8
|align="center"|RS (Data or Signal Display Selection)
|-
|align="center"|Digital 9
|align="center"|Enable
|-
|align="center"|Digital 10
|align="center"|Backlit Control
|}

### Sample Code
<source lang="cpp">
//example use of LCD4Bit_mod library
#include <LCD4Bit_mod.h>
//create object to control an LCD.  
//number of lines in display=1
LCD4Bit_mod lcd = LCD4Bit_mod(2);
//Key message
char msgs[5][15] = {"Right Key OK ",
                    "Up Key OK    ",
                    "Down Key OK  ",
                    "Left Key OK  ",
                    "Select Key OK" };
int  adc_key_val[5] ={30, 150, 360, 535, 760 };
int NUM_KEYS = 5;
int adc_key_in;
int key=-1;
int oldkey=-1;
void setup() {
  pinMode(13, OUTPUT);  //we'll use the debug LED to output a heartbeat

  lcd.init();
  //optionally, now set up our application-specific display settings, overriding whatever the lcd did in lcd.init()
  //lcd.commandWrite(0x0F);//cursor on, display on, blink on.  (nasty!)
   lcd.clear();
  lcd.printIn("KEYPAD testing... pressing");
}
void loop()
{
adc_key_in = analogRead(0);    // read the value from the sensor  
digitalWrite(13, HIGH);  
key = get_key(adc_key_in);    // convert into key press
	if (key != oldkey)	// if keypress is detected
	{
	delay(50);		// wait for debounce time
	adc_key_in = analogRead(0);    // read the value from the sensor  
	key = get_key(adc_key_in);    // convert into key press
	if (key != oldkey)				
	{			
	  oldkey = key;
	  if (key >=0){
	  lcd.cursorTo(2, 0);  //line=2, x=0
  	lcd.printIn(msgs[key]);
      }
    }
  }
  digitalWrite(13, LOW);
}
// Convert ADC value to key number
int get_key(unsigned int input)
{	int k;
	for (k = 0; k < NUM_KEYS; k++)
	{
		if (input < adc_key_val[k])
		{  return k;  }
	}
	if (k >= NUM_KEYS)
	    k = -1;     // No valid key pressed
	return k;
}
</source>
Arduino Input Shield
------------

### Introduction
The Arduino Input Shield includes a two axis mini joystick (with moment switch) as well as two colored push buttons. The reserved APC220 module interface is to facilitate the realization of wireless rocker button controller. The shield can be easily stacked on top of  your Arduino.
### Diagram
[[/image:Arduino_Shield10.png|thumb|600px|center|Arduino Input Shield]]

### Pin Allocation
{|border="1"
|+ "PWM Mode"
!style="background:#7dc2f5"|Pin
!style="background:#7dc2f5"|Function
|-
|align="center"|Digital 3
|align="center"|Button B
|-
|align="center"|Digital 4
|align="center"|Button C
|-
|align="center"|Digital 5
|align="center"|Button A
|-
|align="center"|Analog 0
|align="center"|Y axis
|-
|align="center"|Analog 1
|align="center"|X axis
|}

### Sample Code
<source lang="cpp">
//This input shield use Digital Pin 3,4,5 (3 buttons) and Analog Pin 0,1 (JS)
// // Upload the code to Arduino
// www.dfrobot.com
// Last modified on 24/12/2009

int x=1;
int y=0;
int button_A= 5;
int button_B= 3;
int button_C= 4;

void setup()
{
  int i;
  for(i=3;i<=5;i++)
  pinMode(i, INPUT);
  pinMode(LED,OUTPUT);
}

void loop()
{  
  int val;
  while(1)
  {
    val=analogRead(x); //Read Analog input
    if(val>1000||val<20) digitalWrite(LED, HIGH);
    else digitalWrite(LED,LOW);
    val=analogRead(y);
    if(val>1000||val<20) digitalWrite(LED, HIGH);
    else digitalWrite(LED,LOW);

    if(digitalRead(button_A)==0)    //Check Button A
     {
         digitalWrite(LED, HIGH);   // Set LED on
     }
    else digitalWrite(LED,LOW);
    if(digitalRead(button_B)==0)   //Check Button B
     {
         digitalWrite(LED, HIGH);    // Set LED Off
     }
    else digitalWrite(LED,LOW);     
    if(digitalRead(button_C)==0)   //Check Button C
     {
         digitalWrite(LED, HIGH);    // Set LED off
     }
    else digitalWrite(LED,LOW);
  }
}
</source>
Arduino Nano IO Shield
------------

### Introduction
The Nano IO Shield extends the Digital I/O with Power and GND Pins. A communication module socket provides an easy way to integrate APC220 RF module and DF-Bluetooth module which brings a wireless solution. A separate set of I2C pins make the I2C device connection.
### Diagram
[[/image:Arduino_Shield11.png|thumb|600px|center|Arduino Nano IO Shield]]

### Sample Code
Not available


Compatible Table
------------

{|border="1"
|+
!style="background:#ffffff"|   
!style="background:#7dc2f5"|Diecimila
!style="background:#7dc2f5"|Duemilanove
!style="background:#7dc2f5"|Mega
!style="background:#7dc2f5"|Nano
!style="background:#7dc2f5"|Romeo
|-
|align="center" style="background:#A9A9A9"|IO Shield
|align="center"|Yes
|align="center"|Yes
|align="center"|Yes
|align="center"|No
|align="center"|No
|-
|align="center" style="background:#A9A9A9"|Motor Shield
|align="center"|Yes
|align="center"|Yes
|align="center"|Yes
|align="center"|No
|align="center"|No
|-
|align="center" style="background:#A9A9A9"|Ethernet Shield
|align="center"|No
|align="center"|Yes
|align="center"|No
|align="center"|No
|align="center"|Yes
|-
|align="center" style="background:#A9A9A9"|LCD&Keypad Shield
|align="center"|Yes
|align="center"|Yes
|align="center"|Yes
|align="center"|No
|align="center"|No
|-
|align="center" style="background:#A9A9A9"|Input Shield
|align="center"|Yes
|align="center"|Yes
|align="center"|Yes
|align="center"|No
|align="center"|Yes
|-
|align="center" style="background:#A9A9A9"|XBee Shield
|align="center"|Yes
|align="center"|Yes
|align="center"|Yes
|align="center"|No
|align="center"|Yes
|-
|align="center" style="background:#A9A9A9"|Nano IO Shield
|align="center"|No
|align="center"|No
|align="center"|No
|align="center"|Yes
|align="center"|No
|}

Stackable Table
------------

{|border="1"
!style="background:#7dc2f5"|Shield Name
!style="background:#7dc2f5"|Stackable
|-
|align="center"|IO Shield
|align="center"|Yes
|-
|align="center"|Motor Shield
|align="center"|Yes
|-
|align="center"|Ethernet Shield
|align="center"|Yes
|-
|align="center"|LCD&Keypad Shield
|align="center"|No
|-
|align="center"|Input Shield
|align="center"|No
|-
|align="center"|XBee Shield
|align="center"|No
|-
|align="center"|Nano IO Shield
|align="center"|No
|}

Control Pin Table
------------

{|border="1"
!style="background:#7dc2f5"|Shield Name
!style="background:#7dc2f5"|Control Pin
|-
|align="center"|IO Shield
|align="center"|None
|-
|align="center"|Motor Shield
|align="center"|6,7,8(5),9(4)
|-
|align="center"|Ethernet Shield
|align="center"|10,11,12,13
|-
|align="center"|LCD&Keypad Shield
|align="center"|Digital Pin: 4,5,6,7,8,9,10
Analog Pin: 0
|-
|align="center"|Input Shield
|align="center"|Digital Pin:3,4,5
Analog Pin: 0,1
|-
|align="center"|XBee Shield
|align="center"|0,1
|-
|align="center"|Nano IO Shield
|align="center"|None
|}

==Where to buy ? ==
{|border="1"
!style="color:#FF4500"|Region
!style="color:#FF4500"|Shop
|-
|align="center"|USA/Canada
|align="center"|http://www.robotshop.ca
|-
|align="center"|UK
|align="center"|http://www.yerobot.com
|-
|align="center"|China
|align="center"|http://www.dfrobot.com
|-
|align="center"|Taiwan
|align="center"|http://www.aroboto.com/
|-
|align="center"|Thailand
|align="center"|http://www.micro4you.com/
|-
|align="center"|Australia
|align="center"|http://www.littlebirdelectronics.com/
|}

If you cannot find local shop? Please contact us at service@dfrobot.com.

if you are interesting  in to be one of our distributors, please contact us at distributor@dfrobot.com.


{|border="1"
!style="background:#EEE8AA"|Revision
!style="background:#EEE8AA"|Date
!style="background:#EEE8AA"|Comments
|-
|align="center"|1.0
|align="center"|20 August 2009
|align="center"|First Release
|-
|align="center"|1.1
|align="center"|2nd September 2009
|align="center"|Add LCD pin out Diagram
|-
|align="center"|1.2
|align="center"|14th November 2009
|align="center"|Modify Motor shield Pin allocation
|-
|align="center"|1.3
|align="center"|24th December 2009
|align="center"|Modify Motor shield code
|-
|align="center"|1.4
|align="center"|28th December 2009
|align="center"|Add Input Shield Code
|-
|align="center"|1.41
|align="center"|7th April 2010
|align="center"|Add motor power supply information
|-
|align="center"|1.5
|align="center"|25th May 2010
|align="center"|Add motor shield L298N
|}

[[/category:_Product_Manual|category: Product_Manual]]
[[/category:_DFR_Series|category: DFR_Series]]
[[/category:_Shields|category: Shields]]
[[/category:_source|category: source]]
[[/category:_Diagram|category: Diagram]]
