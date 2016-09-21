
![Editing Mini Touch kit](image/imgp5175.jpg "wikilink")

Introduction
------------

This is a cool touch sensor from dfrobot. You can hook it up to the IO Expansion shield (for arduino) directly. It includes a metallic tape with a sticky side. This make it possible for you to place your sensors anywhere you want. So, if you get sick of the typical push buttons, try this invisible button for your projects! This touch sensor works on a variety of surfaces; Metal, glass, plastic, rubber. It does not work on cardboard or wood.
NOTE:This sensor requires some basic soldering.

Specification
-------------

Power supply: 3.3-5v
Pin definition:
Digital output(Green wire)
Power(Red wire)
GND(Black wire)

Shipping List
-------------

ITA-Touch module with Digital sensor cable(1 unit)
3x3cm copper with the sticky part(1 unit)
15cm wire(1 unit)

Assembly instructions
---------------------

|                                                                   |                                                                           |
|-------------------------------------------------------------------|---------------------------------------------------------------------------|
| ![Close up of PCB](image/imgp5181.jpg "wikilink") | ![close up of sensor pad](image/imgp5184.jpg "wikilink") |

------------------------------------------------------------------------

Assembly video
--------------

<videoflash>Ft8PaVUn8G4</videoflash>

------------------------------------------------------------------------

### Sample Code

``` cpp

void setup(){

  Serial.begin(57600);
  Serial.println("Start");
  pinMode(13,OUTPUT);
  pinMode(3,INPUT);

}

void loop(){

  int val = digitalRead(3);
  digitalWrite(13,val);
  Serial.println(val,BIN);
  delay(20);


}
```

Video of sensor in use
----------------------

<videoflash>HIFz47Wvbr4</videoflash>

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") shopping [mini touch kit (sku:sen0104)](http://www.dfrobot.com/index.php?route=product/product&path=48&product_id=594)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: SEN Series](/category:_SEN_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink")