---
title: "Wireless communication between two Arduinos using inexpensive RF modules - Embedded Lab"
url: "http://embedded-lab.com/blog/wireless-communication-between-two-arduinos-using-low-cost-433mhz-ask-rf-modules/"
domain: "embedded-lab.com"
created_at: "2017-10-12T20:08:08+0200"
updated_at: "2017-10-12T20:08:08+0200"
language: "en-US"
reading_time: 5
wallabag_id: 1457712
status: unread
tags: []
---

# Wireless communication between two Arduinos using inexpensive RF modules - Embedded Lab

Source : [embedded-lab.com](http://embedded-lab.com/blog/wireless-communication-between-two-arduinos-using-low-cost-433mhz-ask-rf-modules/)

This article explores an easy wireless communication setup between two Arduinos using low-cost ASK RF transmitter and receiver modules that are readily available in the market. They are found in different shapes, but functionally they are all same. Both Tx and Rx modules contain a single data line for input and output and support a low-speed Amplitude Shift Keying modulation for data communication. You can get them with 315MHz or 433MHz carrier frequency. In this tutorial, I am using a **[433MHz Tx/Rx pair](https://www.tindie.com/products/rajbex/433mhz-ask-rf-transmitterreceiver-kit/)** with two Arduino boards to illustrate how to construct a low-range wireless temperature and humidity monitor.

[![sdsds](https://framabag.org/camo/f911a9863022dd46d22a9c17990621da1a0a7276/687474703a2f2f656d6265646465642d6c61622e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031362f30342f5469746c652d353830783239342e6a7067/)](http://embedded-lab.com/blog/wp-content/uploads/2016/04/Title.jpg)

Wireless communication between two Arduinos using ASK RF modules

##### ASK Tx/Rx modules

As I mentioned, you can buy varieties of ASK Tx/Rx modules from both domestic and international markets (specially China). Some of them come with spring antennas, and some don’t. With the ones without antennas, you can connect ~20cm wire to their antenna pin on circuit board. The figure below shows some of the ASK RF modules you can buy on eBay and Amazon.

[![Different types of ASK tx/rx modules](https://framabag.org/camo/8e6503eb9afc04096fff397726c192cbcc372853/687474703a2f2f656d6265646465642d6c61622e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031362f30322f747872782e706e67/)](https://framabag.org/camo/8e6503eb9afc04096fff397726c192cbcc372853/687474703a2f2f656d6265646465642d6c61622e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031362f30322f747872782e706e67/)

Different types of ASK tx/rx modules

The Tx/Rx RF modules I am using in this project are manufactured by **[NiceRF](http://www.nicerf.com/)**, a China-based company. You can also buy these modules directly from our **[Tindie store](https://www.tindie.com/products/rajbex/433mhz-ask-rf-transmitterreceiver-kit/)**. The nice things about these modules are they are very **compact**, **breadboard and PCB friendly**, **made of high-quality PCB**, **come with copper spring antennas** and **have a reasonably good coverage area**. With the spring antennas installed on both ends, I was able to achieve reliable communication between any two corners within my 2-story, 2000 sq. ft. house. Below is a picture of these Tx/Rx modules.

[![ASK RF modules from NiceRF](https://framabag.org/camo/4a83a069c06b4529cc4a21860b714ce3271cd702/687474703a2f2f656d6265646465642d6c61622e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031362f30342f41534b4d6f64756c65732e6a7067/)](https://framabag.org/camo/4a83a069c06b4529cc4a21860b714ce3271cd702/687474703a2f2f656d6265646465642d6c61622e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031362f30342f41534b4d6f64756c65732e6a7067/)

ASK RF modules from NiceRF

##### Things you will need

You will need the following items to build this project.

- [**ASK transmitter/receiver**](https://www.tindie.com/products/rajbex/433mhz-ask-rf-transmitterreceiver-kit/) pair
- Two **[Arduino boards](https://www.tindie.com/products/rajbex/arduino-development-board-with-on-board-sd-slot/)**. I am using an Arduino Nano on transmitting side and **[Arduino Uno](https://www.tindie.com/products/rajbex/arduino-development-board-with-on-board-sd-slot/)** on receiving end.
- One Nokia 5110 LCD for receiving side
- One DHT22 sensor for measuring temperature and humidity at the remote site
- Two LEDs and two 330Ω resistors
- Wires, breadboard, prototyping board, etc.

##### Circuit setup: Tx End

The ASK transmitter module has three pins: **VCC**, **Data**, and **Gnd**. They could be in different sequence depending upon the manufacturers. So, always read the pin labels carefully to identify the data and power supply pins on these modules. The **VCC** and **Gnd** pins are connected to **+5V** and **Gnd** pins of Arduino Nano, whereas the Data pin of the Tx module goes to digital I/O pin 12 of Arduino. An LED is also connected to I/O pin 11 along with a current limiting resistor in series. During data transmission, this LED is turned on.

[![Tx Circuit](https://framabag.org/camo/3797c114385a4f1c5d8e07da341242de1e4e86ad/687474703a2f2f656d6265646465642d6c61622e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031362f30322f547843697263756974312e6a7067/)](https://framabag.org/camo/3797c114385a4f1c5d8e07da341242de1e4e86ad/687474703a2f2f656d6265646465642d6c61622e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031362f30322f547843697263756974312e6a7067/)

Tx Circuit (resistor in series with the LED is 330 Ohm)

The above circuit is wired up on a breadboard as shown below.

[![ss](https://framabag.org/camo/64269f67a7cf99ed56bf53e0688a4cd832970f97/687474703a2f2f656d6265646465642d6c61622e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031362f30342f547853657475702d353830783431372e6a7067/)](http://embedded-lab.com/blog/wp-content/uploads/2016/04/TxSetup.jpg)

Transmitter circuit setup on a breadboard

##### Circuit setup: Rx End

The Rx module also consists of **VCC**, **Gnd**, and **Data** pins. Some modules may have more than one Data pin. In such case, you can use any one of them as they are all connected together. On the receiving side, the **Data** pin of the Rx module output and is read by an Arduino pin. In our case, it is connected to the D11 pin of Arduino. Similar to the Tx end, an LED connected to D3 pin is an indicator of receiving the data sent by the transmitter. A Nokia 5110 LCD is also connected to the receiving side Arduino to display the temperature and humidity at the remote station. For this experiment, I am using **[Crowduino Uno](https://www.tindie.com/products/rajbex/arduino-development-board-with-on-board-sd-slot/)** (Arduino Uno clone) on the receiving side.

Please note that Nokia 5110 LCD operates at 3.3V. I am running my Crowduino Uno board at 3.3V so it does not matter in this case. If your Arduino board operates at 5.0V, you would need a voltage shifter in between the Arduino and the LCD. The following diagram shows the connections at the receiving end in more detail.

[![Rx circuit](https://framabag.org/camo/83c04e1f0c706b511fd92f83ca37e1f70a6209a7/687474703a2f2f656d6265646465642d6c61622e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031362f30322f5278436972637569742e6a7067/)](https://framabag.org/camo/83c04e1f0c706b511fd92f83ca37e1f70a6209a7/687474703a2f2f656d6265646465642d6c61622e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031362f30322f5278436972637569742e6a7067/)

Rx circuit (resistor in series with the LED is 330 Ohm)

I used a general purpose Arduino proto-shield to build the above circuit. Following figure shows the assembled receiver circuit soldered on the Arduino proto-shield.

[![Receiving module](https://framabag.org/camo/7cb999e54469f8ec978008230d3d061365dd1d51/687474703a2f2f656d6265646465642d6c61622e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031362f30322f505f32303136303231355f3134303831322e6a7067/)](https://framabag.org/camo/7cb999e54469f8ec978008230d3d061365dd1d51/687474703a2f2f656d6265646465642d6c61622e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031362f30322f505f32303136303231355f3134303831322e6a7067/)

Receiving module soldered on a prototyping Arduino Uno shield

[![asas](https://framabag.org/camo/c07069c51f70381b96a335b3f2e3ee2a6ef5987f/687474703a2f2f656d6265646465642d6c61622e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031362f30342f527853657475702d353830783333342e6a7067/)](http://embedded-lab.com/blog/wp-content/uploads/2016/04/RxSetup.jpg)

Receiving module with ASK receiver plugged in

##### Software

This project uses the [VirtualWire library](http://www.airspayce.com/mikem/arduino/VirtualWire/index.html) for Arduino written by *Mike McCauley*. This library supports numerous low-cost RF transmitters and receivers available in the market and allows to send short messages through ASK modulation. In this project, the Arduino on Tx end reads temperature and humidity from the DHT22 sensor, combines the two readings into a character string, and send it over the RF link. On the receiving end, the Arduino extracts the two readings back from the received string and displays the data on the Nokia 5110 LCD. You can download the VirtualWire library and Arduino codes for Tx and Rx ends from the following links.

Download **[VirtualWire](http://embedded-lab.com/blog/wp-content/uploads/2016/02/VirtualWire.zip)** library

Download **[Arduino code for transmitting end](http://embedded-lab.com/blog/wp-content/uploads/2016/02/ASK_TX_DHT22.zip)**

Download **[Arduino code for receiving end](http://embedded-lab.com/blog/wp-content/uploads/2016/02/ASK_RX_DHT22.zip)**

##### Output

After uploading the firmware to two Arduino boards, the project is ready for testing. You can place the Tx module to the place where you would like to monitor the temperature and humidity remotely and place the Rx module within a 100ft range. You should see the measured values on the LCD screen as shown below:

[![sdsds](https://framabag.org/camo/ef68631db32265c71c999a2a42f6b2debfdb298f/687474703a2f2f656d6265646465642d6c61622e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031362f30342f4f7574707574312d333930783635302e6a7067/)](http://embedded-lab.com/blog/wp-content/uploads/2016/04/Output1.jpg)

Remote monitoring of temperature and humidity

[![](https://framabag.org/camo/367d0b413eedb2a3451b0331a83260aecf705e10/687474703a2f2f656d6265646465642d6c61622e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031362f30342f4f7574707574322d353830783431302e6a7067/)](http://embedded-lab.com/blog/wp-content/uploads/2016/04/Output2.jpg)

This project can be further expanded by adding a buzzer to the Rx end and programming the Arduino to alarm when the temperature and/or humidity falls outside preset limits.

We sell these Tx and Rx modules as a kit at our Tindie store. If you are interested to get one, click the following link:

**[Buy ASK RF kit for \$9.99](https://www.tindie.com/products/rajbex/433mhz-ask-rf-transmitterreceiver-kit/)**

[![433MHz ASK RF kit](https://framabag.org/camo/3525228f1fac712165cd0bb8a31e75aa4c124f95/687474703a2f2f656d6265646465642d6c61622e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031362f30342f6b69742d353830783339372e6a7067/)](http://embedded-lab.com/blog/wp-content/uploads/2016/04/kit.jpg)

433MHz ASK RF kit

[TABLE]

### Related Posts
