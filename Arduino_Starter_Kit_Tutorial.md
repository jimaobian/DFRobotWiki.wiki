---
title: Arduino Starter Kit Tutorial
permalink: /Arduino_Starter_Kit_Tutorial/
---


Introduction
------------

**What is Arduino Starter Kit?**
The Arduino Starter Kit is a tool specially designed for beginners. It will lead you into the fascinating world in which you will experience the power of electronic technology. No soldering work is required in all experiments. Users just need take advantage of the bread board offered, and this significantly boosts the learning process. Additionally, ten experiment courses are provided in this manual. These ten courses are sorted according to their difficulties and complexities. By reading the explanations, sample connections and sample codes, users can get a better understanding of Arduino. Each experiment also leaves much space for users to utilize their creativity and imagination to expand the experiment. To sum up, the Arduino Starter Kit is an efficient tool for starters to learn Arduino.
**What is Arduino ?**
Arduino is an open-source electronics prototyping platform based on flexible, easy-to-use hardware and software. It's intended for artists, designers, hobbyists, and anyone interested in creating interactive objects or environments. Arduino can sense the environment by receiving input from a variety of sensors and can affect its surroundings by controlling lights, motors, and other actuators. Users can take advantage of the LEDs, buzzer, press button, photo resistor, and other components provided in the starter kit on Arduino platform.
**Arduino's Feature**
\# Open-source circuit design, free download

1.  Easy to download softwares
2.  Easy to be connected to sensors and different electronic components(Such as: LED, buzzer, press button, photo resistor, etc)
3.  High-speed microprocessor (ATMEGA328)
4.  Simple developing environment and easy to start

**Performance Description**
\# Digital Input/Output 0 ~13

1.  Analog Input/Output 0 ~13
2.  Support ISP download
3.  Input voltage :USB power supply, or 5V ~ 9V DC power supply
4.  Output voltage: 5V / 3.3V DC
5.  High-speed Atmel Atmega328 microprocessor
6.  Size : width 70mm × height 54mm

**Arduino C programming language**
The Arduino programming language is based on C/C++. However, starters are only required to have some basic knowledge of C. The Arduino C simplifies the parameters so that users do not need to learn the basic layer of AVR microprocessor. The following are some simple Arduino C language.
**Key word:**

1.  If
2.  If....Else
3.  For
4.  Switch Case
5.  while
6.  do....while
7.  break
8.  continue
9.  return
10.  goto

**Syntax:**
\# ; (semiconlon)

1.  {} (curly braces)
2.  // (single line comment)
3.  /\*\*/ (multi-line comment)
4.  1.  define

5.  1.  include

**Arismetic Operators:**
\# = (assignment operator)

1.  + (addition)
2.  - (subtraction)
3.  -   (multiplication)

4.  / (division)
5.  % (modulo)

**Comparison Operators:**
\# == (equal to)

1.  != (not equal to)
2.  &lt; (less than)
3.  &gt; (greater than)
4.  &lt;= (less than or equal to)
5.  &gt;= (greater than or equal to)

**Boolean Operators:**
\# && (and)

1.  || (or)
2.  ! (not)

**Compund Operators:**
\# ++ (increment)

1.  -- (decrement)
2.  += (compound addition)
3.  -= (compound subtraction)
4.  -   = (compound multiplication)

5.  /= (compound division)

**Data Type:**
\# void

1.  boolean
2.  char
3.  unsigned char
4.  byte
5.  int
6.  unsigned int
7.  word
8.  long
9.  unsigned long
10.  float
11.  double
12.  string
13.  array

**Constants:**
\# HIGH | LOW ( Digital I/O level, HIGH for 1, LOW for 0)

1.  INPUT | OUTPUT (Digital I/O direction)
2.  true | false (true for 1, false for 0)

Above are the basic key word and syntax for Arduino C language. After some reading, users are supposed to be qualified for the simple programming on Arduino platform.
**Structure:**
\# void setup() (Initialize variables, Digital I/O, libraries, etc)

1.  void loop() (execute loop)

**Digital I/O:**
\# pinMode(pin, mode) (Digital I/O input/output mode define function. pin:0 ~ 13, mode : INPUT, OUTPUT)

1.  digitalWrite(pin, value) (Digital I/O output value define function. pin: 0 ~ 13, value: HIGH or LOW)
2.  int digitalRead(pin) (Digital I/O input read function. pin: 0 ~ 13)

**Analog I/O:**
\# int analogRead(pin) (Analog I/O input read function. pin: 0 ~ 5, 0 ~ 1023 stands for 0 ~ 5V)

1.  analogWrite(pin, value) - PWM

**Time:**
\# delay(ms) (delay function, unit: ms)

1.  delayMicroseconds(us) (delay functions, unit: us)

**Math:**
\# min(x, y) (return minimum value of x and y)

1.  max(x, y) (return maximum value of x and y)
2.  abs(x) (return absolute value of x)
3.  constrain(x, a, b) (return only if x is between lower bound a and upper bound b)
4.  map(value, fromLow, fromHigh, toLow, toHigh) (return only if value is between fromLow to fromHigh, or toLow to toHigh)
5.  pow(base, exponent) (return the exponent of base)
6.  sqrt(x) (return square root of x)

**Component List**
\# Arduino 328 × 1