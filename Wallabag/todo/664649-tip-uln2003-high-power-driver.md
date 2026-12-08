---
title: "Tip - ULN2003 High Power Driver"
url: "http://digital-diy.com/general-electronics/101-tip-uln2003-high-power-driver.html"
domain: "digital-diy.com"
created_at: "2017-05-23T02:18:27+0200"
updated_at: "2017-05-23T02:18:27+0200"
language: ""
reading_time: 1
wallabag_id: 664649
status: unread
tags: []
---

# Tip - ULN2003 High Power Driver

Source : [digital-diy.com](http://digital-diy.com/general-electronics/101-tip-uln2003-high-power-driver.html)

Details  
Published: Saturday, 04 April 2009

Written by Digital DIY

Why use another chip to control outputs? Well the answer to that is that the PIC micro-controller can only source or sink up-to **25mA** for each output. While this might be fine for logic level shifting, and even small devices like LED's, you can't drive a relay, motor, piezo siren etc with a PIC.

The ULN2003 is a very cost effective chip that acts like a switch. The easiest way to explain its operation: It simply switches an earth to/from an external circuit, and can withstand a continual **500mA** current drain and a maximum **50V**. All this for \$0.47 AUD.

![uln2003 ic pinout](https://framabag.org/camo/6d3be6b676f01025c6fdd40fbfdfcddda4f0f45e/687474703a2f2f7777772e6469676974616c6469792e696f2f6469676974616c2d6469792e6e65742f48616e6479253230546970732f5265736f75726365732f554c4e32303033253230696e7465726e616c253230706963747572652e504e47/)

The picture on the right is what the ULN2003 looks like internally.

Pins 1:7 are inputs, while pins 10:16 are high current sink drivers. Between the I/Os is an independent **Darlington pair** (the 'Darlington pair' behaves like a single transistor with a high current gain). When an input is driven high, the corresponding output will basically become an earth. Alternately, when the input pin is low, the output pin adopts a high impedance.

This allows external high-current circuits to be driven by small micro-controllers. There are seven channels ready to be used, and as mentioned earlier, the ULN2003 can sink up-to 500mA between all the channels.

 

There is only **one power connection**, a common ground (Pin 8). Here's an example of driving a high power LED with logic voltages via the ULN2003 (note the LED is being driven by a 12 volt source, but controlled by the logic voltage);

![ULN GIF](https://framabag.org/camo/4f0820d69126da983cfe670e0db719f90b845054/687474703a2f2f7777772e6469676974616c6469792e696f2f6469676974616c2d6469792e6e65742f48616e6479253230546970732f5265736f75726365732f554c4e323030332e676966/)

For **inductive loads**, such as motors and relays, **Pin 9** is connected to the loads **+V** to shunt **counter-electromotive force** (EMF, also known as CEMF) safely. That is, if the motor was connected to +12V and then **pin 16** of the ULN, then **pin 9** would be connected to the same +12V source as the motor.

The ULN2003 has become my primary choice to controlling external components - its cheap, effective, and requires no operating voltages other than the **common ground**. Keep in mind that you will have a voltage drop of about **0.9v-1.0v** over the UL2003 when in circuit.

## Related Articles/Posts
