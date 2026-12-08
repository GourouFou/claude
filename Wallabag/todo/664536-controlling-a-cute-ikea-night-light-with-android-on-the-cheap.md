---
title: "Controlling a cute Ikea night light with Android on the cheap"
url: "http://hackaday.com/2012/01/19/controlling-a-cute-ikea-night-light-with-android-on-the-cheap/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29"
domain: "hackaday.com"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 0
wallabag_id: 664536
status: unread
tags: []
---

# Controlling a cute Ikea night light with Android on the cheap

Source : [hackaday.com](http://hackaday.com/2012/01/19/controlling-a-cute-ikea-night-light-with-android-on-the-cheap/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29)

![](https://framabag.org/camo/283a33fcca0ed705c6a4816318e41e5cbc004b14/687474703a2f2f6861636b61646179636f6d2e66696c65732e776f726470726573732e636f6d2f323031322f30312f6c6564312e6a70673f773d383030/ "LED")

When \[trandi\]’s wife saw a cute night light at Ikea, she had to have it. She actually bought several of these for when her husband would inevitably crack one open and start tinkering with the microcontroller inside. The [inevitable hack](http://trandi.wordpress.com/2012/01/13/spoka-night-light-controlled-from-and-android-phone/) is pretty cool, and also gives us some ideas for interfacing with Android on the cheap.

The build started as an Ikea [Spoka](http://www.ikea.com/gb/en/catalog/products/40150993/) night light, an adorable anthropomorphized night light with a squishy silicone skin. Inside the Spoka are a dozen tri-color LEDs that \[trandi\] can cycle through with the push of a button. After deciding to control the lights inside the Spoka with an Android phone he reached for an [IOIO](http://www.sparkfun.com/products/10748) Android breakout board. Fate intervened and \[trandi\] ended up with a [ridiculously cheap Bluetooth modules](http://www.goodluckbuy.com/serial-bluetooth-rf-transceiver-module-rs232.html) that provides a simple serial connection to other Bluetooth devices.

The build reuses the blue, red, orange LEDs in the night light but replaces the no-name 8-pin micro with an ATtiny2313. \[Trandi\] wrote a small Android app to control the color over a Bluetooth serial connection. Check out his demo after the break.

\[embedded content\]
