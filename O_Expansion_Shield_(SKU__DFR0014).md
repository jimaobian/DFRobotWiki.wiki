
***DISCONTINUED***
------------------

REPLACED BY: [IO Expansion Shield For Arduino(V5) (SKU: DFR0088)](IO_Expansion_Shield_For_Arduino(V5)_(SKU__DFR0088) "wikilink")

### Introduction

![Arduino I/O Expansion Shield (SKU: DFR0014)](image/arduino_io_expansion_shield.jpg "wikilink") the *arduino i/o expansion shield* provides an easy way to connect sensors, servos and rs485 device to arduino board. it expands arduino’s digital i/o and analog input pins with power and gnd. it also provides separate pwm pins which are compatible with standard servo connector. another unique feature is that the i/o shield has a build-in rs485 converter which allows arduino communicating with rs485 devices. the communication socket provides an extremely easy way to plug a wireless module such as [apc220 radio data module(sku:tel0005)](apc220_radio_data_module(sku_tel0005) "wikilink") and [df-bluetoothv3 bluetooth module (sku:tel0026)](df-bluetoothv3_bluetooth_module_(sku_tel0026) "wikilink"). it has an individual power input for servos. a servo power jumper allows user to select using external power or internal power to drive the Servos.

*It was replaced by* [IO Expansion Shield For Arduino(V5) (SKU: DFR0088)](IO_Expansion_Shield_For_Arduino(V5)_(SKU__DFR0088) "wikilink")

Diagram
-------

![Arduino I/O Expansion Shield](image/arduino_shield1.png "wikilink")

RS485
-----

It uses an SP485CN chip to handle comms.

The screw terminals (assuming that the three jumpers are set to '485') marked 'A' and 'B' go directly to the IC 'A' and 'B' pins (6 & 7 respectively).

The screw terminal marked VCC goes to the IC VCC pin (8), and also to the board's +5V line (i.e. the Arduino's +5V rail).

The screw terminal marked GND goes to the IC GND pin (5), and also to the board's GND line (i.e. the Arduino's 0V rail).

The chip's DI (Data Input?) pin (4) is connected to the Arduino's Digital Pin 1 (TX).

The chip's RO (Data Output?) pin (1) is connected to the Arduino's Digital Pin 0 (RX), with a resistor pull-up to the +5V rail.

Arduino Digital Pin 2 = Rx/Tx 'Enable'; High to Transmit, Low to Receive

Pin out:

Arduino Digital Pin 0 = RS485 Chip Data Output (Rx) with pull-up to 5V

Arduino Digital Pin 1 = RS485 Chip Data Input (Tx)

Arduino Digital Pin 2 = Rx/Tx 'Enable'; High to Transmit, Low to Receive

Sample Code
-----------

RS485 Transmit Data

``` cpp
int EN = 2; //RS485 has a enable/disable pin to transmit or receive data. Arduino Digital Pin 2 = Rx/Tx 'Enable'; High to Transmit, Low to Receive

void setup()
{
  pinMode(EN, OUTPUT);
  Serial.begin(19200);
}

void loop()
{
// send data
  digitalWrite(EN, HIGH);//Enable data transmit
  Serial.print('A');
  delay(1000);
}
```

RS485 Receiving Data

``` cpp
int ledPin = 13;
int EN = 2;
int val;

void setup()
{
  pinMode(ledPin, OUTPUT);
  pinMode(EN, OUTPUT);
  Serial.begin(19200);
}

void loop()
{
  // receive data
 digitalWrite(EN, LOW);//Enable Receiving Data
 val = Serial.read();
  if (-1 != val) {
    if ('A' == val) {
      digitalWrite(ledPin, HIGH);
      delay(500);
      digitalWrite(ledPin, LOW);
      delay(500);
    }
 }
}
```

### Compatibility

-   Arduino UNO
-   Arduino Duemilanov
-   Arduino Mega 1280/2560

Document
--------

-   [Arduino IO Expansion V4 Schematics](http://www.dfrobot.com/wiki/images/d/db/Arduino_IO_Expansion_V4_SCH.png)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Shields](/category:_Shields "wikilink") [category: Source](/category:_Source "wikilink") [category: Discontinued](/category:_Discontinued "wikilink")