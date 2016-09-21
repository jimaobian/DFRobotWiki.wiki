---
title: Terminal sensor adapter V2.0 (SKU:DFR0055)
permalink: /Terminal_sensor_adapter_V2.0_(SKU:DFR0055)/
---

Introduction
------------

![right](image/Terminal_sensor_adapter_V2.0_pic.jpg "wikilink") This is a universal sensor adapter V2.0, it can be used together with digital input modules or analog input module. Compared with previous version, we add a 10K resistor between A & B, A & C respectively,so that you don't need to connect addition resistors as the sensor has build-in a pull-up or pull-down resistor. Why need a pull-up or pull down resistor, please refer to <http://blog.makezine.com/2009/03/05/understanding-pullup-and-pulldown-r/>.

Generally speaking, this terminal provides a much easier way to connect a switch or any modules that requires pull-up/down resistor to microcontroller.
Specification
------------


-   Voltage: +5 V
-   Current: &lt;1000mA
-   Weight: 25g

PinOut
------

![ Fig1: Adapter Pin Out](image/Instruction_DFR0055_Plugable_Terminal_Sensor_Adapter_new2.png "wikilink")

Application with DS18B20
------------------------

When using temperature [Waterproof DS18B20 Digital temperature sensor](http://www.dfrobot.com/index.php?route=product/product&filter_name=18b20&product_id=689),need to connect a pull-up resistor for it drived with Arduino microcontroller. The terminal sensor adapter will supply a simple and stable connection in case without soldering.

### Application Connection Diagram

![ Fig2: Application CD](image/CD_DFR0055_with_DFR0198_new1.png "wikilink")

### Application Sample code

Please [download](http://www.arduino.cc/playground/Learning/OneWire) the OneWire library and install it for your Arduino IDE first.

``` cpp
/***************************************************************/
 Insturciton:
 Connection:
 1.Plugable Terminal Sensor Adapter & Waterproof DS18B20 Digital Temperature Sensor
                 A   ---->     Blue(DATA SIGNAL)
                 B   ---->     RED   (VIN)
                 C   ---->     Black (GND)

 2.Waterproof DS18B20 Digital Temperature Sensor & Arduino board
              1(A)   ---->     Digital Pin2
              2(B)   ---->     5V/3.3V
              3(C)   ---->     GND

 Setting for the Pull-up Register/Pull-down Register Selection Jumpers
     When connect DS18B20 with the adapter,please choose to use the
     Pull-up Register Jumper
 ***************************************************************/
#include <OneWire.h>

int DS18S20_Pin = 2; //DS18S20 Signal pin on digital 2

//Temperature chip i/o
OneWire ds(DS18S20_Pin);  // on digital pin 2

void setup(void) {
  Serial.begin(9600);
}

void loop(void) {
  float temperature = getTemp();
  Serial.println(temperature);

  delay(2000); //just here to slow down the output so it is easier to read

}


float getTemp(){
  //returns the temperature from one DS18S20 in DEG Celsius

  byte data[12];
  byte addr[8];

  if ( !ds.search(addr)) {
      //no more sensors on chain, reset search
      Serial.println("no more sensors on chain, reset search!");
      ds.reset_search();
      return -1000;
  }

  if ( OneWire::crc8( addr, 7) != addr[7]) {
      Serial.println("CRC is not valid!");
      return -1000;
  }

  if ( addr[0] != 0x10 && addr[0] != 0x28) {
      Serial.print("Device is not recognized");
      return -1000;
  }

  ds.reset();
  ds.select(addr);
  ds.write(0x44,1); // start conversion, with parasite power on at the end

  byte present = ds.reset();
  ds.select(addr);
  ds.write(0xBE); // Read Scratchpad


  for (int i = 0; i < 9; i++) { // we need 9 bytes
    data[i] = ds.read();
  }

  ds.reset_search();

  byte MSB = data[1];
  byte LSB = data[0];

  float tempRead = ((MSB << 8) | LSB); //using two's compliment
  float TemperatureSum = tempRead / 16;

  return TemperatureSum;

}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Terminal sensor adapter V2.0](http://www.dfrobot.com/index.php?route=product/product&filter_name=dfr0055&product_id=203#.USWmCaWeP5l)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Source](/category:_Source "wikilink") [category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink") [category: Modules](/category:_Modules "wikilink")
