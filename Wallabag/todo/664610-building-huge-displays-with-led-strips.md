---
title: "Building huge displays with LED strips"
url: "http://hackaday.com/2013/02/25/building-huge-displays-with-led-strips/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29"
domain: "hackaday.com"
created_at: "2017-05-23T02:18:26+0200"
updated_at: "2017-05-23T02:18:26+0200"
language: ""
reading_time: 1
wallabag_id: 664610
status: unread
tags: []
---

# Building huge displays with LED strips

Source : [hackaday.com](http://hackaday.com/2013/02/25/building-huge-displays-with-led-strips/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29)

Building RGB LED displays is one of the most interesting programming and engineering challenges we see here on Hackaday. Not only do the creators of large displays and LED cubes have to deal with the power requirements of driving a whole bunch of LEDs, but there’s also the issue of getting the frame rate high enough to display video. It’s a non-trivial task, but \[Paul Stoffregen\] has an interesting solution. [He wrote an LED strip library](http://www.pjrc.com/teensy/td_libs_OctoWS2811.html) that can control eight meter-long LED strips that can also be used on daisy chained Teensy 3.0 microcontrollers for really large displays.

\[Paul\]’s LED library works with LED strips based on the WS2811 LED controller IC. These chips are the most common controller chips for the individually controllable LED strips you can find [at Adafruit](http://www.adafruit.com/products/1138) or hundreds of Chinese resellers. The library requires DMA transfer to display images, so if you’re looking to build a ginormous RGB LED display, you might want to pick up a few of [\[Paul\]’s Teensy 3.0 boards](http://www.pjrc.com/store/teensy3.html)

\[Paul\] also created a Processing app that takes a video file and turns it into serial data for his LED strip library. You can check out a video of this app, library, and a 60×32 RGB LED display after the break.

\[embedded content\]
