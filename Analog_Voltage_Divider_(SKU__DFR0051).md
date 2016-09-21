
Introduction
------------

![Analog Voltage Divider (SKU: DFR0051)](image/analog_voltage_divider_dfr0051.jpg "wikilink") the *voltage divider* can detect the supply voltage upto 25v. the dfrobot voltage divider module is based on resistor divider principle. the voltage detection module allows the input voltage to reduce 5 times. as the Arduino analog input voltage is up to 5V, so voltage detection module's input voltage can not be greater than the 5Vx5 = 25V.

Specification
-------------

-   Type: Analog
-   Input voltage (DC): Maximum 25V, Minimum 0.0245V
-   Detects the supply voltage upto 25V
-   3 Pins JST interface module

Pin Definition
--------------

![400px](image/voltage_divider.jpg "wikilink")

Connection Diagram
------------------

![Analog sensor connection diagram](image/connect_dfr0051.png "wikilink")

Sample Code
-----------

``` cpp
void setup()
{
  Serial.begin(9600);
}
void loop()
{
      int val;
      float temp;
      val=analogRead(0);//This divider module will divide the measured voltage by 5, the maximum voltage it can measure is 25V.
      temp=val/4.092; //
      val=(int)temp;//
      Serial.println(val);
      delay(100);
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") shopping [analog voltage divider (sku: dfr0051)](http://www.dfrobot.com/index.php?route=product/product&keyword=dfr0051&category_id=0&description=1&model=1&product_id=90)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Modules](/category:_Modules "wikilink") [category: source](/category:_source "wikilink") [category: Diagram](/category:_Diagram "wikilink")