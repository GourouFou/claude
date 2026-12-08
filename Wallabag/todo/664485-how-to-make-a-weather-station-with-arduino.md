---
title: "How to make a weather station with Arduino"
url: "http://www.open-electronics.org/how-to-make-a-weather-station-with-arduino/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+OpenElectronics+%28Open+Electronics%29"
domain: "www.open-electronics.org"
created_at: "2017-05-23T02:18:22+0200"
updated_at: "2017-05-23T02:18:23+0200"
language: ""
reading_time: 7
wallabag_id: 664485
status: unread
tags: []
---

# How to make a weather station with Arduino

Source : [www.open-electronics.org](http://www.open-electronics.org/how-to-make-a-weather-station-with-arduino/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+OpenElectronics+%28Open+Electronics%29)

There are many shields available almost for every application. Today we want to show you how to use your Arduino as a wheater station which can be improved, unlike commercial products that cannot be expanded or easily modified. [Our shield](http://store.open-electronics.org/Arduino/Shield/METEO_SHIELD "Store") uses three analog sensors in order to measure enviromental temperature, relative humidity and atmosferic pressure. As an extra feature we added a RTC, based on the famous [DS1307](http://datasheets.maxim-ic.com/en/%20ds/DS1307.pdf) ic made by Maxim.

[![8190-METEO_SHIELD_ARDUDISPL](https://framabag.org/camo/3467c1d212658f3da4cee757dc473a7eee809d5e/687474703a2f2f7777772e6f70656e2d656c656374726f6e6963732e6f72672f77702d636f6e74656e742f75706c6f6164732f323031332f30332f383139302d4d4554454f5f534849454c445f41524455444953504c2e6a7067/)](https://framabag.org/camo/3467c1d212658f3da4cee757dc473a7eee809d5e/687474703a2f2f7777772e6f70656e2d656c656374726f6e6963732e6f72672f77702d636f6e74656e742f75706c6f6164732f323031332f30332f383139302d4d4554454f5f534849454c445f41524455444953504c2e6a7067/)

The used sensors are:

 

-Microchip [MCP9700A](http://www.microchip.com/wwwproducts/Devices.aspx?dDocName=en027103) for the temperature;

–Honeywell [HIH-5030-001](http://sensing.honeywell.com/index.php/ci_id/49692/la_id/1/document/1/re_id/0) for the relative umidity;

-Freescale [MPXH6115A6U](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=MPXA6115A) for the absolute pressure.

 

**SCHEMATIC**

 [![Schema](https://framabag.org/camo/b2d4a9b330c490da95e58115d3adc7479ca1e213/687474703a2f2f7777772e6f70656e2d656c656374726f6e6963732e6f72672f77702d636f6e74656e742f75706c6f6164732f323031332f30332f536368656d612d343733783530302e6a7067/)](http://www.open-electronics.org/wp-content/uploads/2013/03/Schema.jpg)

The analog pins used are A0 (pressure), A1 (humidity) and A2 (temperature).

 

[![mcp](https://framabag.org/camo/167e283cf43711a50b6d0746174eb9d6df843004/687474703a2f2f7777772e6f70656e2d656c656374726f6e6963732e6f72672f77702d636f6e74656e742f75706c6f6164732f323031332f30332f6d63702e6a7067/)](https://framabag.org/camo/167e283cf43711a50b6d0746174eb9d6df843004/687474703a2f2f7777772e6f70656e2d656c656374726f6e6963732e6f72672f77702d636f6e74656e742f75706c6f6164732f323031332f30332f6d63702e6a7067/)**MCP9700A** should be used in the voltage range 2.3-5.5V, it has a linear transduction characteristic (10mV/°C) with an output of 500mV@0°C (see figure) not require any calibration: the manufacturer guarantees an accuracy of +/-2°C in the full operating range (-40÷125°C) and +/-1°C in the commercial temperature range (0÷70°C). We selected the TO92 package version and located the component near the PCB edge in order to have more flexibility in case somebody needs to measure the temperature of objects. C3 is the usual 100nF bypass ceramic capacitor; the 220Ω R2 resistor reduces the output noise.

[![hih](https://framabag.org/camo/52d0ec868f47dab5d6d81af7d1272316fc9cc3f8/687474703a2f2f7777772e6f70656e2d656c656374726f6e6963732e6f72672f77702d636f6e74656e742f75706c6f6164732f323031332f30332f6869682e6a7067/)](https://framabag.org/camo/52d0ec868f47dab5d6d81af7d1272316fc9cc3f8/687474703a2f2f7777772e6f70656e2d656c656374726f6e6963732e6f72672f77702d636f6e74656e742f75706c6f6164732f323031332f30332f6869682e6a7067/)

 

 

  
**HIH-5030-001** should work in the range 2.7-5.5V; the ouput is proportional to the umidity as reported by the following relation: VOUT=(VSUPPLY) \[0.00636 (sensor RH) + 0.1515 (typic value @25°C). The accuracy is +/-3% in the range 11-89%. The relation between Vout and RH is linear with a negligible histeresys (@25°C), as visbile in figure which shows also a narrow deviation of the transduction characteristic in the range 0-70°C. A 100KΩ resistor as been added to the output as required by the datasheet.

 

[![MPX](https://framabag.org/camo/17085a0c38407053e277fd57a7d571f47ffa8ca0/687474703a2f2f7777772e6f70656e2d656c656374726f6e6963732e6f72672f77702d636f6e74656e742f75706c6f6164732f323031332f30332f4d50582e6a7067/)](https://framabag.org/camo/17085a0c38407053e277fd57a7d571f47ffa8ca0/687474703a2f2f7777772e6f70656e2d656c656374726f6e6963732e6f72672f77702d636f6e74656e742f75706c6f6164732f323031332f30332f4d50582e6a7067/)**MPXH6115A6U** requires 5V to work; its accuracy is +/-1.5% of Full Scale Span (VFSS is defined as the algebraic difference between the output voltage at full rated pressure and the output voltage at the minimum rated pressure). As the previous components, the linearization has performed by the transducer itself and no offset correction or settings are required. There are pressure transducers which require 3.3V (e.g. MP3H6115A) therefore on the PCB there are two voltage selector jumpers (J3.3V and J5V) to select the appropriate voltage. For the temperature and humidity transducers we have chosen 3.3V as working voltage.

 

NOTE: FOR ARDUINO DUE MUST BE USED 3.3V SENSORS ONLY IN ORDER TO AVOID DAMAGES TO THE DUE.

 

The RTC schematic section is the one in the datasheet with the 32.768 Khz quartz and the two I2C 1K pull-up resistors R6 and R7. The auxiliary clock SQW output is available at A3 for future needs.

[![8190-METEO_SHIELD](https://framabag.org/camo/668ee2933dd44e4433d2ea0e92afd452bf9842db/687474703a2f2f7777772e6f70656e2d656c656374726f6e6963732e6f72672f77702d636f6e74656e742f75706c6f6164732f323031332f30332f383139302d4d4554454f5f534849454c442e6a7067/)](https://framabag.org/camo/668ee2933dd44e4433d2ea0e92afd452bf9842db/687474703a2f2f7777772e6f70656e2d656c656374726f6e6963732e6f72672f77702d636f6e74656e742f75706c6f6164732f323031332f30332f383139302d4d4554454f5f534849454c442e6a7067/)

 

 

**BOM**

\[code\]

R1: 51 kohm (0805)  
R2: 220 ohm (0805)  
R3: 100 kohm (0805)  
R4: 100 ohm (0805)  
R5: 1 kohm (0805)  
R6: 1 kohm (0805)  
R7: 1 kohm (0805)  
R8: 22 ohm (0805)

C1: 100 nF  
C2: 47 pF  
C3: 100 nF  
C4: 100 nF  
C5: 100 nF

IC1: MPXH6115A6U  
IC2: MCP9700A  
IC3: HIH-5030-001  
IC4: DS1307SO8

Q1: 32768 kHz

LCD: Display LCD 16×2

\[/code\]

**SKETCH**

 

The libraries necessary are three: 

–[Wire.h](http://arduino.cc/en/Reference/Wire) and [RTClib.h](http://www.futurashop.it/download/RTClib.zip "Download") are required by I2C and DS1307 data communication with Arduino;

–[LiquidCrystal.h](http://arduino.cc/en/Reference/LiquidCrystal?from=Tutorial.LCDLibrary) is required for data visualization on a 16X2 LCD display.

As usual “*LiquidCrystal lcd(7, 6, 5, 4, 3, 2);*” is necessary to tell to Arduino which are the phisical connection with the LCD; “*define TEMP 2*”, “*define UMID 1*”, “*define PRESS 0*” give information to the Arduino board about sensors and their connections to the ADC pins.

 

*“byte degree\[8\] = { //*

*B10111,*

*B01000,*

*B10000,*

*B10000,*

*B10000,*

*B01000,*

*B00111,*

*};”*

has been used to create the character “°C” togheter with “*lcd.createChar(0, degree);*“ and “*lcd.write((uint8_t)0);*” as detailed in the Arduino’s “[Reference](http://arduino.cc/en/Reference/Li%C2%ADquidCrystalCreateChar)” page.

 

NOTE:

“*lcd.write((uint8_t)0);*” is the code for IDE 1.X; for previous IDE version use “*lcd.createChar(0, degree);*”.

 

The other code lines are used to send RTC and sensors data to LCD and to the serial port; before the value is displayed, the average value of 100 samples is calculated for analog data coming from each sensor in order to reduce noise and fluctuations, working as a low pass filter.

The sensors used do not require any calibration or adjustment anyway it is possible to increase the accuracy by adding a correction value: “TCORR”, “RHCORR”, “PCORR”. If necessary, these values have to be defined by comparison with other sensors e.g. with a commercial weather station which have a higher accuracy.

The pressure measured by barometers is the relative atmospheric pressure but the one coming from our sensor is the absolute atmospheric pressure. Atmospheric pressure is related to the altitude and this relation is used by many commercial altimeters which are barometric instruments. Relative atmospheric pressure is measured at sea level. A easy way to have relative atmospheric pressure from absolute atmospheric pressure is to add a constant (DPR in our code) which is the difference between the value displayed by a commercial weather station and [our shield](http://store.open-electronics.org/Arduino/Shield/METEO_SHIELD "store").

[![METEO_SHIELD_ARDUDISPL](https://framabag.org/camo/a44f13f1f416030826a26f662bfb50b8c0343b9f/687474703a2f2f7777772e6f70656e2d656c656374726f6e6963732e6f72672f77702d636f6e74656e742f75706c6f6164732f323031332f30332f4d4554454f5f534849454c445f41524455444953504c2e6a7067/)](https://framabag.org/camo/a44f13f1f416030826a26f662bfb50b8c0343b9f/687474703a2f2f7777772e6f70656e2d656c656374726f6e6963732e6f72672f77702d636f6e74656e742f75706c6f6164732f323031332f30332f4d4554454f5f534849454c445f41524455444953504c2e6a7067/)

The combination of [our shield](http://store.open-electronics.org/Arduino/Shield/METEO_SHIELD "store") and the [solar shield](http://www.seeedstudio.com/depot/solar-charger-shield-v2-p-914.html) made by Seeedstudio is a complete stand alone weather station which can be used everywhere, requiring only a solar panel to recharge a lithium battery used to power the whole system.

 

``` brush:
//CODE WRITTEN BY HARDWARE MAKERS www.hwmakers.eu

// RTC LIBRAY AND RELATED CODE HAVE BEEN WRITTEN BY OPEN ELECTRONICS http://www.open-electronics.org/

// required libraries
#include <Wire.h>
#include "RTClib.h"
#include <LiquidCrystal.h>

LiquidCrystal lcd(7, 6, 5, 4, 3, 2);

RTC_DS1307 RTC;

// VARIABLES DEFINITION AND INITIALIZATION

#define TEMP 2      //TEMPERATURE ACQUISITION ON ANALOG PIN 2
#define UMID 1      //HUMIDITY ACQUISITION ON ANALOG PIN 1
#define PRESS 0     //PRESSURE ACQUISITION ON ANALOG PIN 0
float val = 0.0;
float T= 0.0;
double umidita = 0.0;
double RH = 0.0;
double RHout = 0.0;
double UM = 0.0;
double Pascal=0.0;
double PS=0.0;
double P=0.0;
float VADC= 5;
int DPR = 0;
int RHCORR = 0;
int PCORR = 0;
int TCORR= 0;
double STAMPA_T = 0;
double STAMPA_U = 0;
double STAMPA_P = 0 ;
byte degree[8] = { //  CHARACTER "°C" DEFINITION
  B10111,
  B01000,
  B10000,
  B10000,
  B10000,
  B01000,
  B00111,
};

void setup() {
  Serial.begin(9600);
  lcd.begin(16, 2);
  lcd.createChar(0, degree); // "°C" SYMBOL
  Wire.begin();
  RTC.begin();
  RTC.sqw(1);           //0 Led off - 1 Freq 1Hz - 2 Freq 4096kHz - 3 Freq 8192kHz - 4 Freq 32768kHz

  if (! RTC.isrunning()) {
    Serial.println("RTC is NOT running!");
    // following line sets the RTC to the date & time this sketch was compiled
    RTC.adjust(DateTime(__DATE__, __TIME__));
  }
}  

void loop() {

  // RTC LCD OUTPUT

  DateTime now = RTC.now();
  lcd.setCursor(0, 1);
  if (now.hour() < 10) {
    lcd.print("0");
  }
  lcd.print(now.hour(),DEC);    // HOUR
  lcd.print(":");
  if (now.minute() < 10) {      
    lcd.print("0");
  }
  lcd.print(now.minute(), DEC);// MINUTES

  lcd.setCursor(6, 1);
  if (now.day() < 10) {        
    lcd.print("0");
  }
  lcd.print(now.day(), DEC);  // DAY
  lcd.print('-');
  if (now.month ()<10) {       
    lcd.print("0");
  }
  lcd.print(now.month(), DEC);//MONTH
  lcd.print('-');
  lcd.print(now.year(), DEC);  //YEAR

  // SERIAL RTC OUPUT

  if (now.hour() < 10) {
    Serial.print("0");
  }
  Serial.print(now.hour(),DEC);    
  Serial.print(":");
  if (now.minute() < 10) {
    Serial.print("0");
  }
  Serial.print(now.minute(), DEC);
  Serial.print(":");
  if (now.second() < 10) {
    Serial.print("0");
  }
  Serial.print(now.second(), DEC);
  Serial.print("; ");

  if (now.day() < 10) {
    Serial.print("0");
  }
  Serial.print(now.day(), DEC);
  Serial.print('-');
  if (now.month ()<10) {
    Serial.print("0");
  }
  Serial.print(now.month(), DEC);
  Serial.print('-');
  Serial.println(now.year(), DEC);

  Serial.println();

  // SERIAL METEO OUTPUT

  STAMPA_T= (temp()); 
  STAMPA_U= (readUMID());
  STAMPA_P = (pressure());

  Serial.print("TEMPERATURA ");
  Serial.print(STAMPA_T);
  Serial.write(176);
  Serial.print("C; ");

  Serial.print("UMIDITA' ");
  Serial.print(STAMPA_U);
  Serial.print("%; ");

  Serial.print("PRESSIONE ");
  Serial.print(STAMPA_P);
  Serial.println("mbar");

  // LCD METEO OUTPUT

  lcd.setCursor(0, 0);   
  lcd.print(STAMPA_T,1); //SHOW ONLY THE FIRST DECIMAL
  lcd.write((uint8_t)0); //PRINT "°C" CHARACTER (IDE 1.0.1)
  delay(200);

  lcd.setCursor(6, 0);
  lcd.print(STAMPA_U,1);//SHOW ONLY THE FIRST DECIMAL
  lcd.setCursor(10,0);
  lcd.print("%");
  delay(200);

  lcd.setCursor(12, 0);
  lcd.print(STAMPA_P,0);//SHOW ONLY THE INTEGER PART
  delay(200);
}

float temp() {
  double nread = 100.0;          // NUMBER OF READINGS
  double somma = 0.0; 
  for (int i=0; i<nread; i++)
  {
    val = analogRead(TEMP);
    T = (((VADC/1024.0*val)-0.5)* 100)+TCORR;   //TEMPERATURE 
    somma += T;
  }
  delay(100);
  return (somma/nread);
}

double readUMID(){
  double nread = 100.0;          // NUMBER OF READINGS 
  double somma = 0.0; 
  for (int i=0; i<nread; i++)
  {
    UM = analogRead( UMID );              
    RHout=(((UM*VADC/1024.0/3.3)-0.1515)/0.00636)+RHCORR;    //HUMIDITY
    somma += RHout;       
  }
  delay(100);
  return  ( somma / nread );
}

float pressure(){
  double nread = 100.0;           // NUMBER OF READINGS 
  double somma = 0.0; 
  for (int i=0; i<nread; i++)
  {
    Pascal=analogRead(PRESS);
    P=(((Pascal*VADC/1024)/VADC+0.095)/0.009)*10+DPR+PCORR;  //PRESSURE TRANSFERT FUNCTION
    somma += P;
  }
  delay(100);
  return  ( somma / nread ); 
}
```
