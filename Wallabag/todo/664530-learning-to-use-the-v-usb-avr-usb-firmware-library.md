---
title: "Learning to use the V-USB (AVR USB firmware) library"
url: "http://hackaday.com/2012/02/09/learning-to-use-the-v-usb-avr-usb-firmware-library/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29"
domain: "hackaday.com"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 1
wallabag_id: 664530
status: unread
tags: []
---

# Learning to use the V-USB (AVR USB firmware) library

Source : [hackaday.com](http://hackaday.com/2012/02/09/learning-to-use-the-v-usb-avr-usb-firmware-library/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29)

The V-USB library is a pretty handy piece of code that lets you add USB connectivity to ATtiny microcontrollers (it was previously named tinyUSB). But if you’ve ever looked into adding the library to your own projects you may have been stymied by the complexity of the code. There are many examples, but there’s a lack of a concise quick-start for the uninitiated. \[Joonas Pihlajamaa\] has been working to correct that shortfall with [his four-part V-USB tutorial series](http://codeandlife.com/2012/01/22/avr-attiny-usb-tutorial-part-1/). It’s not for the absolute newbie; you should already be comfortable working with AVR chips but that’s the only real prerequisite we can see.

He starts the series with a look into the hardware considerations. USB provides a 5V power rail but the data lines expect 3.3V logic so this must be accounted for. With the test rig built on a breadboard he moves on to pick apart the code, covering various user-defined variables that you’ll need to set based on your project’s needs. We’re going to keep this on the back burner and hopefully [the Troll Sniffing Rat](http://hackaday.com/2010/12/19/hackaday-unleashes-a-troll-sniffing-rat/) will get a makeover (although we must say comments have been a lot nicer as of late… keep it up!).

We’ve embedded links to all four tutorial parts after the break.
