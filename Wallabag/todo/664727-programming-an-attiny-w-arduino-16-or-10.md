---
title: "Programming an ATtiny w/ Arduino 1.6 (or 1.0)"
url: "http://hlt.media.mit.edu/?p=1695"
domain: "hlt.media.mit.edu"
created_at: "2017-05-23T02:18:36+0200"
updated_at: "2017-05-23T02:18:36+0200"
language: ""
reading_time: 6
wallabag_id: 664727
status: unread
tags: []
---

# Programming an ATtiny w/ Arduino 1.6 (or 1.0)

Source : [hlt.media.mit.edu](http://hlt.media.mit.edu/?p=1695)

![](https://framabag.org/camo/88d6be308f2b4f7c9fa23dc294ea948c8f11b3e4/687474703a2f2f686967686c6f77746563682e6f72672f77702d636f6e74656e742f75706c6f6164732f323031312f31302f415474696e792d426f6172642d4d656e75732e706e67/ "ATtiny Board Menus")

This tutorial shows you how to program an ATtiny45, ATtiny85, ATtiny44 or ATtiny84 microcontroller using the Arduino software. These are small, cheap (\$2-3) microcontrollers that are convenient for running simple programs. The ATtiny45 and ATtiny85 have eight legs and are almost identical, except that the ATtiny85 has twice the memory of the ATtiny45 and can therefore hold more complex programs. The ATtiny44 and ATtiny84 have 14-legs and more inputs and outputs. *Thanks to Mark Sproul for his work on making the Arduino core portable across processors.*

## ATtiny45/85 vs. an Arduino Board

The ATtiny45 or 85 is a great option for running simple Arduino programs: it’s small, cheap and relatively easy to use. It does, however, have some limitations relative to the ATmega328P on an Arduino Uno. There are fewer pins, meaning you can’t connect as many components. There’s less flash memory (4KB or 8KB instead of 32KB), meaning your programs can’t be as big. There’s less RAM (256 or 512 bytes instead of 2KB), meaning you can’t store as much data. And there’s no hardware serial port or I2C port (Wire library), making communication trickier. (There are workarounds, like the SoftwareSerial library or the TinyWire library, but they’re not as robust and flexible.)

In short, then, if your project requires only a few simple inputs and/or outputs, you’re probably fine using an ATtiny. If you’re trying to hook up more components or do more complex communication or data processing, though, you’re probably better off with something like the ATmega328P on an Arduino Uno. If you want something smaller and cheaper than a full Arduino board, you might try using an [ATmega328P on a breadboard](http://arduino.cc/en/Tutorial/ArduinoToBreadboard) instead.

## Materials and Tools

For this tutorial, you’ll need:

- An in-system programmer (ISP), a piece of hardware used to load programs onto the ATtiny. Options include:
- [ATtiny45](http://search.digikey.com/scripts/DkSearch/dksus.dll?Detail&name=ATTINY45-20PU-ND) or [ATtiny85](http://search.digikey.com/scripts/DkSearch/dksus.dll?Detail&name=ATTINY85-20PU-ND) (8-pin DIP package) or an ATtiny44 or ATtiny84.
- a solderless breadboard and jumper wires (unless you’re using the TinyProgrammer w/ the ATtiny45 or 85)

For more information, see our [list of materials and parts](http://highlowtech.org/wiki/pmwiki.php?n=Main.Links) and our [list of prototyping supplies](http://highlowtech.org/wiki/pmwiki.php?n=Main.PrototypingSupplies).

## Installing ATtiny support in Arduino 1.6.4

In Arduino 1.6.4, you can install the ATtiny support using the built-in boards manager.

## Installing ATtiny support in older versions of Arduino

If you’re using an older version of the Arduino software (prior to 1.6.4), you’ll need to download and install the ATtiny files manually. *The ATtiny’s work best with the newer, 1.6.x, versions of the Arduino software.* You can also use the older, 1.0.x, versions of the software, but there may be some bugs. (For example, there’s one that prevents the use of programs greater than 4 KB.)

- If you haven’t already, [download the Arduino software](http://arduino.cc/en/Main/Software), version 1.6. (The Arduino 1.0.x versions, like 1.0.6, will work too, just download the corresponding ATtiny zip file in the next step.) Install the Arduino software, following the instructions [for Windows](http://arduino.cc/en/Guide/Windows) or [for Mac OS X](http://arduino.cc/en/Guide/MacOSX).
- Download the ATtiny files:
- Unzip the attiny zip file. It should contain an “attiny-ide.1.6.x” or “attiny-ide.1.0.x” folder that contains an “attiny” folder.
- Locate your Arduino sketchbook folder (you can find its location in the preferences dialog in the Arduino software)
- Create a new sub-folder called “hardware” in the sketchbook folder, if it doesn’t exist already.
- Copy the “attiny” folder (not the containing attiny-ide-1.6.x or attiny-1.0.x folder) from the unzipped ATtiny.zip to the “hardware” folder. You should end up with folder structure like **Documents \> Arduino \> hardware \> attiny** \> **avr** that contains the file **boards.txt** and another folder called **variants**. (For Arduino 1.0.x, the boards.txt and other files will be directly in the attiny folder, with no avr sub-folder.)
- Restart the Arduino development environment.
- You should see an ATtiny entry in the Tools \> Board menu. When you select it, you should see additional Clock and Processor sub-menus in the Tools menu. These allow you to specify your ATtiny configuration. (In Arduino 1.0.x, you’ll see all the options in the main board menu instead.)

![ATtiny Arduino 1.6](https://framabag.org/camo/6f42c31913934724122526536d5677a2ab4732af/687474703a2f2f686967686c6f77746563682e6f72672f77702d636f6e74656e742f75706c6f6164732f323031312f31302f415474696e792d41726475696e6f2d312e362e706e67/)

*ATtiny board menu (Arduino 1.6.x)*

![](https://framabag.org/camo/7ec26ca84461d3e8cfa18a718e6c9a3cc6ab4128/687474703a2f2f686967686c6f77746563682e6f72672f77702d636f6e74656e742f75706c6f6164732f323031312f31302f415474696e792d426f617264732d4d656e75312e706e67/ "ATtiny Boards Menu")

*ATtiny board menu (Arduino 1.0.x)*

## Connecting the ATtiny

You’ll need to provide power to the ATtiny and connect it to your programmer. That is, connecting MISO, MOSI, SCK, RESET, VCC, and GND of the programmer to the corresponding pins on the ATtiny. (Or, if you’re using an circuit w/ an ATtiny, simply connect the programmer to the ISP header on the board – you may also need to power the board separately.)

Instructions and diagrams are available for:

## Programming the ATtiny

Next, we can use the ISP to upload a program to the ATtiny:

- Open the Blink sketch from the examples menu.
- Change the pin numbers from 13 to 0.
- Select “ATtiny” from the Tools \> Board menu and the particular ATtiny you’re using from the Tools \> Processor menu. (In Arduino 1.0.x, these options are combined in just the Tools \> Board menu.)
- Select the appropriate item from the Tools \> Programmer menu (e.g. “Arduino as ISP” if you’re using an Arduino board as the programmer, USBtinyISP for the USBtinyISP, FabISP, or TinyProgrammer, etc).
- Upload the sketch.

You should see “Done uploading.” in the Arduino software and no error messages. If you then connect an LED between pin 0 and ground, you should see it blink on and off. Note that you may need to disconnect the LED before uploading a new program.

## Configuring the ATtiny to run at 8 MHz (for SoftwareSerial support)

By default, the ATtiny’s run at 1 MHz. To use the SoftwareSerial library, you need to do an extra step and configure the microcontroller to run at 8 MHz. Once you have the microcontroller connected, select “8 MHz (Internal)” from the Tools \> Clock menu. (In Arduino 1.0.x, select the appropriate 8 MHz clock option from the main Tools \> Board menu.) **Warning: make sure you select “internal” not “external” or your microcontroller will stop working (until you connect an external clock to it).** Then, run the “Burn Bootloader” command from the Tools menu. This configures the fuse bits of the microcontroller so it runs at 8 MHz. Note that the fuse bits keep their value until you explicitly change them, so you’ll only need to do this step once for each microcontroller. (Note this doesn’t actually burn a bootloader onto the board; you’ll still need to upload new programs using an external programmer.)

## ATtiny Microcontroller Pin-Outs

![](https://framabag.org/camo/4882da4a3dd9e10334fd32d8c96f01b364b2273f/687474703a2f2f686967686c6f77746563682e6f72672f77702d636f6e74656e742f75706c6f6164732f323031312f31302f415474696e7934352d38352e706e67/ "ATtiny45-85")

![](https://framabag.org/camo/628fa68edea800a41c8f83d4baab5961f42102cd/687474703a2f2f686967686c6f77746563682e6f72672f77702d636f6e74656e742f75706c6f6164732f323031312f31302f415474696e7934342d38342e706e67/ "ATtiny44-84")

## Reference

The following Arduino commands should be supported:

## Suggestions and Bug Reports

To report problems or suggest changes to the ATtiny support, please use the [issues list on GitHub](https://github.com/damellis/attiny/issues).

## References

## Alternative: ATmega328P on a Breadboard

If the ATtiny isn’t quite powerful enough but you still want to use a bare microcontroller instead of a full Arduino board, see this tutorial on [using an ATmega328P on a breadboard](http://arduino.cc/en/Tutorial/ArduinoToBreadboard). It allows you to use all the same functions and libraries as the Arduino Uno, but with just a microcontroller and a few small components.
