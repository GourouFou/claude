---
title: "Custom OBD II Gauge in With OEM Look"
url: "http://www.instructables.com/id/Custom-OBD-II-Gauge-in-With-OEM-Look/?ALLSTEPS"
domain: "www.instructables.com"
created_at: "2017-05-23T02:17:46+0200"
updated_at: "2017-05-23T02:17:46+0200"
language: ""
reading_time: 1
wallabag_id: 664352
status: unread
tags: []
---

# Custom OBD II Gauge in With OEM Look

Source : [www.instructables.com](http://www.instructables.com/id/Custom-OBD-II-Gauge-in-With-OEM-Look/?ALLSTEPS)

**Parts (generic/specific):**

-An Arduino or Arduino clone – I specifically use the adafruit pro-trinket for its small form factor and 5v logic.<https://www.adafruit.com/products/2000>

-STN1110/ELM327 board. I chose the Sparkfun one because it is stable, uses UART for communication and doesn't cost and arm and a leg. https://www.sparkfun.com/products/9555

-Assorted hookup wire

-128x32 SPI monochrome OLED display. I used the adafruit one. The ebay ones may work just as well, but I haven't tested them.

-Your OEM clock. I used the OEM clock from a Scion FRS that I got on ebay.

-Some resistors (for the button setup)

-Optional – sensors (autometer oil temp, autometer oil pressure, acceleromter, pressure, temperature). I have some arduino code that will let you plug analog sensors into a system like this. I'll make one of the “steps” pages about this.

**Tools:**

-Soldering Iron

-Wire stripers

-Wire crimpers

-Helping hands

-scissors

-dremel tool

**Code libraries used:**

-Arduino ELM327 library: <https://www.clusterfsck.io/blog/2014/05/23/arduino-elm327-library/> . I thrashed around with the UART comms to the OBD II board for a long time. (you can see it in my crummy code for the 1.8” TFT version of this). This saved my project and my sanity.

-The Adafruit libraries for the OLED screen and tutorials: https://learn.adafruit.com/monochrome-oled-breakouts I love supporting this vendor as they always provide a lot of extras when you buy from them (support, working code (emphasis on working), tutorials, etc.)

**Software:**

Sublime Text2 Stino plugin (because real syntax highlighting is refreshing) - http://robot-will.github.io/Stino/

the dot factory – for making monochrome bitmaps into arrays so you can display them on the screen (That's how I got my icons)

windows paint – for drawing icons and splash screens
