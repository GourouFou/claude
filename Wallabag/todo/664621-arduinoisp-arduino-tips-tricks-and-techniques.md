---
title: "ArduinoISP | Arduino Tips, Tricks, and Techniques"
url: "http://learn.adafruit.com/arduino-tips-tricks-and-techniques/arduinoisp"
domain: "learn.adafruit.com"
created_at: "2017-05-23T02:18:26+0200"
updated_at: "2017-05-23T02:18:26+0200"
language: ""
reading_time: 3
wallabag_id: 664621
status: unread
tags: []
---

# ArduinoISP | Arduino Tips, Tricks, and Techniques

Source : [learn.adafruit.com](http://learn.adafruit.com/arduino-tips-tricks-and-techniques/arduinoisp)

## [](https://learn.adafruit.com/arduino-tips-tricks-and-techniques/arduinoisp#introduction)Introduction

A lot of people start learning about microcontrollers with an Arduino but then want to build their own projects without having to sacrifice their dev board. Or maybe they want to make their own Arduino variant, that is compatible with the IDE. Either way, a common problem is how to burn the bootloader onto the fresh AVR chip. Since AVRs come blank, they need to be set up to be Arduino IDE compatible but to do that you need an AVR programmer (like the USBtinyISP).[The good news is that you can burn bootloader using your existing Arduino with only a little bit of work. There's even a minitutorial on the arduino.cc site](http://arduino.cc/en/Tutorial/ArduinoISP).

This tutorial is an extention of that tutorial. First we'll show how you can make a permanent bootloader-burner by soldering a [28-pin ZIF socket](https://www.adafruit.com/products/382) to a [proto shield](https://www.adafruit.com/products/51) and use the PWM output line of the Arduino to generate a clock. This will let you 'rescue' many chips that have been set to the wrong type of oscillator, or change ones that are set from external oscillator (most Arduino bootloaders) to internal (such as the lilypad).  

## [](https://learn.adafruit.com/arduino-tips-tricks-and-techniques/arduinoisp#parts)Parts

You will need… If you bought the kit from Adafruit, you'll have an extra few items such as a Piezo beeper, LEDs, buttons, etc. that you can use for the [Standalone version of this project](http://learn.adafruit.com/standalone-avr-chip-programmer "Link: http://learn.adafruit.com/standalone-avr-chip-programmer"), just ignore them for now!  

## [](https://learn.adafruit.com/arduino-tips-tricks-and-techniques/arduinoisp#assemble)Assemble

First up, place the ZIF socket on the proto shield like so:  

[![learn_arduino_zifplace.jpg](https://framabag.org/camo/e24f6b5dce556feb3eb0b45d560fbfb6e1d1cde3/68747470733a2f2f6c6561726e2e61646166727569742e636f6d2f73797374656d2f6173736574732f6173736574732f3030302f3030332f3534322f6d656469756d3830302f6c6561726e5f61726475696e6f5f7a6966706c6163652e6a70673f31333936373938313733/)](https://learn.adafruit.com/assets/3542)

Solder all 28 pins for a solid connection!

[![learn_arduino_zifsolder.jpg](https://framabag.org/camo/5bd3469ca682183b1d60570108723704fd420a8f/68747470733a2f2f6c6561726e2e61646166727569742e636f6d2f73797374656d2f6173736574732f6173736574732f3030302f3030332f3534332f6d656469756d3830302f6c6561726e5f61726475696e6f5f7a6966736f6c6465722e6a70673f31333936373938313830/)](https://learn.adafruit.com/assets/3543)

Solder the following wires to the ZIF socket  

- Pin 1 to digital 10 - Blue **Don't forget to bend the wire over underneath to connect to the ZIF socket pin when soldering!!!**
- Pin 7 to 5V - Red
- Pin 8 to Ground - Black
- Pin 9 to digital 9 - Gray
- Pin 17 to digital 11 - Brown
- Pin 18 to digital 12 - Orange
- Pin 19 to digital 13 - Yellow
- Pin 20 to +5V - Red
- Pin 22 to Ground - Black

[![learn_arduino_ispwiring.jpg](https://framabag.org/camo/668761a9a67267df51f19a3a153eaa561afa5212/68747470733a2f2f6c6561726e2e61646166727569742e636f6d2f73797374656d2f6173736574732f6173736574732f3030302f3030332f3534342f6d656469756d3830302f6c6561726e5f61726475696e6f5f697370776972696e672e6a70673f31333936373938313930/)](https://learn.adafruit.com/assets/3544)

Follow the protoshield tutorial to solder in the Red LED into **LED1** position, Green LED into **LED2** position. Also solder in the two 1.0K resistors next to the LEDs. We'll use the LEDs as indicators. Then solder a wire from the LED2 breakout (white) to analog 0 and a wire from LED1 breakout (white) to digital 8.

[![learn_arduino_extras.jpg](https://framabag.org/camo/933494e4315de0bbec00eb3106da1b6fd175f71b/68747470733a2f2f6c6561726e2e61646166727569742e636f6d2f73797374656d2f6173736574732f6173736574732f3030302f3030332f3534352f6d656469756d3830302f6c6561726e5f61726475696e6f5f6578747261732e6a70673f31333936373938323031/)](https://learn.adafruit.com/assets/3545)

Finally, you'll need to solder on the header to allow the shield to be placed on, break the 0.1" male header and place it into the Arduino sockets. Then place the shield above on top to solder it in place.

[![learn_arduino_diecheader.jpg](https://framabag.org/camo/67252d0f9ecc0f1638cdc41928033b80c5a46cc4/68747470733a2f2f6c6561726e2e61646166727569742e636f6d2f73797374656d2f6173736574732f6173736574732f3030302f3030332f3534362f6d656469756d3830302f6c6561726e5f61726475696e6f5f646965636865616465722e6a70673f31333936373938323038/)](https://learn.adafruit.com/assets/3546)

## [](https://learn.adafruit.com/arduino-tips-tricks-and-techniques/arduinoisp#load-the-code)Load the Code

Time to load the sketch! [Grab the code from our Github repository and paste it into a new sketch](https://raw.github.com/adafruit/ArduinoISP/master/ArduinoISP.ino). Then upload it to the Arduino.  

We have a report that this procedure does not work with Arduino 1.5.2. Use the latest mainstream Arduino release instead!

Plug the shield on top, lift the latch, pop in the chip and then lower the latch. Make sure the chip orientation is like so (so with the lever on the left side you can read the text):

[![learn_arduino_extras.jpg](https://framabag.org/camo/5d09fc6158c26f10826b61cfaac51aa45a69cbf3/68747470733a2f2f6c6561726e2e61646166727569742e636f6d2f73797374656d2f6173736574732f6173736574732f3030302f3030332f3534372f6d656469756d3830302f6c6561726e5f61726475696e6f5f6578747261732e6a70673f31333936373938323134/)](https://learn.adafruit.com/assets/3547)

With the USB cable still plugged in (and the same Serial port selected as before) Select **Tools→Burn Bootloader→w/Arduino as ISP**

[![learn_arduino_burnbootloader.gif](https://framabag.org/camo/1fe7ac9e061638eb3bb01613d1726e2ff791f7ab/68747470733a2f2f6c6561726e2e61646166727569742e636f6d2f73797374656d2f6173736574732f6173736574732f3030302f3030332f3534382f6d656469756d3830302f6c6561726e5f61726475696e6f5f6275726e626f6f746c6f616465722e6769663f31343438303539343438/)](https://learn.adafruit.com/assets/3548)

On newer versions of the Arduino IDE, select **Arduino as ISP** from the **Tools→Programmer** menu, then select **Burn Bootloader** from the Tools menu.

[![learn_arduino_Arduino_ISP_menu.png](https://framabag.org/camo/cfcfb086e7fbdc09cdcd2867624a189608655ed4/68747470733a2f2f6c6561726e2e61646166727569742e636f6d2f73797374656d2f6173736574732f6173736574732f3030302f3031302f3433302f6d656469756d3830302f6c6561726e5f61726475696e6f5f41726475696e6f5f4953505f6d656e752e706e673f31333936393035363237/)](https://learn.adafruit.com/assets/10430)

The Green LED will be on during the programming, when its done you'll see this message and the LED will turn off.

[![learn_arduino_done.gif](https://framabag.org/camo/77d9be9ab48778240f67407bade097cef88c661e/68747470733a2f2f6c6561726e2e61646166727569742e636f6d2f73797374656d2f6173736574732f6173736574732f3030302f3030332f3534392f6d656469756d3830302f6c6561726e5f61726475696e6f5f646f6e652e6769663f31343438303539343433/)](https://learn.adafruit.com/assets/3549)

Thats it! Don't forget, you can burn a few different **kinds** of bootloaders, such as Uno, Duemilanove, Lilypad so depending on your situation you may want to use one over the other.

## [](https://learn.adafruit.com/arduino-tips-tricks-and-techniques/arduinoisp#bonus-using-with-avrdude)Bonus! Using with AVRdude

You can use ArduinoISP from the command line very easily, with AVRdude which is the standard program used to program AVRs by running:  

``` code-text-only
avrdude -c arduino -p atmega328 -P COMPORT -b 19200 -U flash:w:filetoburn.hex
```

``` prettyprint
avrdude -c arduino -p atmega328 -P COMPORT -b 19200 -U flash:w:filetoburn.hex
```

Instead of **atmega328** you can also program **atmega8** **atmega88** **atmega48** **atmega168,** etc.

[ARDUINO HACKS](https://learn.adafruit.com/arduino-tips-tricks-and-techniques/arduino-hacks)

Last updated on 2015-11-20 at 05.44.10 PM Published on 2013-01-12 at 05.00.13 PM
