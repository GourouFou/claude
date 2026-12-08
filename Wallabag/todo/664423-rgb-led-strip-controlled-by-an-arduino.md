---
title: "RGB Led Strip controlled by an Arduino"
url: "http://www.jerome-bernard.com/blog/2013/01/12/rgb-led-strip-controlled-by-an-arduino/"
domain: "www.jerome-bernard.com"
created_at: "2017-05-23T02:17:52+0200"
updated_at: "2017-05-23T02:17:54+0200"
language: ""
reading_time: 1
wallabag_id: 664423
status: unread
tags: []
---

# RGB Led Strip controlled by an Arduino

Source : [www.jerome-bernard.com](http://www.jerome-bernard.com/blog/2013/01/12/rgb-led-strip-controlled-by-an-arduino/)

I bought a few weeks ago [some quite cheap 5 meters RGB LED strips (60 LEDs per meter) on eBay](http://cgi.ebay.fr/ws/eBayISAPI.dll?ViewItem&item=230877888457&ssPageName=STRK:MEWNX:IT&_trksid=p3984.m1497.l2649#ht_4965wt_1181). My intent is to drive them with a custom Arduino receiving commands over some XBees.

I was in need of MOSFETs in order to drive the 3 RGB channels, and again [found some cheap ones on eBay](http://cgi.ebay.fr/ws/eBayISAPI.dll?ViewItem&item=130722041465&ssPageName=STRK:MEWNX:IT&_trksid=p3984.m1439.l2649) I received a few days ago.

Today was a good opportunity for doing some basic tests. My first step was to control the color of the RGB LED Strip with the help of the MOSFETs and an Arduino.

Before your read the rest of this blog post, you should read [Adafruit tutorial on RGB LED Strips](http://learn.adafruit.com/rgb-led-strips) and [Bildr tutorial on MOSFETs](http://bildr.org/2012/03/rfp30n06le-arduino/).

I mostly did what Adafruit tutorial explains, except I added 10k&ohm; resistors, between each control/gate pins and ground (so 3 resistors for a RGB strip), in order to force the signal to `LOW` until the Arduino kicks in!

![Breadboard](https://framabag.org/camo/cff3464e313ccc469151642ffafe97337cb47b00/687474703a2f2f7777772e6a65726f6d652d6265726e6172642e636f6d2f696d616765732f7267622d6c65642d7374726970732d6d6f73666574732e706e67/)

Controlling the LEDs via RGB colors, like the Adafruit example, is nice, but when you want smoother color transitions [HSV or HSL](http://en.wikipedia.org/wiki/HSL_and_HSV) (hue, saturation and lightness) is a better way to do it. Usually you keep the same saturation and lightness and only change hue.

Here is an interesting example illustrating this:

## Controlling the light based on temperature

In my project, I actually want an Arduino to control the color based on the temperature of the room. In order to do so, I’m simply using 1-Wire DS18B20 sensors.

Here is the updated breadboard view:

![Breadboard](https://framabag.org/camo/b4223a56758a8e82e2b612294265e932dc70dd4f/687474703a2f2f7777772e6a65726f6d652d6265726e6172642e636f6d2f696d616765732f7267622d6c65642d7374726970732d6d6f73666574732d74656d70657261747572652e706e67/)

The idea is that *cold temperature* will tend to be blue, while a *hot temperature* will get a red color. If you have a look at the HSV wheel, the color will be between 240° when cold and 0° when hot, moving clock-wise (going through cyan, green and yellow).

*Cold* is in this case set to 18°C while *hot* is set to 30°C. Temperature under cold threshold will be considered as cold. Temperature above hot threshold will be considered as hot.

The final code is actually rather simple when you’ve got the HSV code already running:

Finally here is a demo of this sketch in action:

\[embedded content\]
