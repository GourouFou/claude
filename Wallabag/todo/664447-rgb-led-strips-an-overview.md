---
title: "RGB LED strips: an overview"
url: "http://nut-bolt.nl/2012/rgb-led-strips/"
domain: "nut-bolt.nl"
created_at: "2017-05-23T02:18:07+0200"
updated_at: "2017-05-23T02:18:07+0200"
language: ""
reading_time: 3
wallabag_id: 664447
status: unread
tags: []
---

# RGB LED strips: an overview

Source : [nut-bolt.nl](http://nut-bolt.nl/2012/rgb-led-strips/)

An addressable RGB LED strip is like a one pixel high color screen. You can do awesome things with them: crazy lighting effects, information displays and even low resolution video. There are many different types of RGB LED strips on the market. Here is an overview of addressable led strips I evaluated for [Stripe](http://nut-bolt.nl/2012/stripe). I’ll tell you a bit about different controller chips, electrical specifications and software libraries to help you make a choice.

[![LPD8806 RGB LED strip hooked up to Arduino](https://framabag.org/camo/44081a1a79b70547a42abc9c81afee6703124a9b/687474703a2f2f6e75742d626f6c742e6e6c2f6173736574732f6c7064383830362d61726475696e6f2d3630302e6a7067/ "lpd8806-arduino-600")](http://nut-bolt.nl/2012/rgb-led-strip/)LPD8806 addressable RGB LED strip hooked up to an Arduino

#### What is an addressable RGB LED strip?

An addressable RGB LED strip is a long flexible strand of LEDs each of which can be individually set to a certain color (hence: addressable). By varying the level of red, green and blue (RGB) per LED many color combinations can be made. The chips between the LEDs listen to commands from a controller. This can be an Arduino or other microcontroller or a controller specifically designed for LED strips.

The strips come in various configurations. Some run on 12V, others on 5V. Some are splittable every two LEDs, others every three. There are different levels of waterproofing (for outdoor or underwater use) and a varying number of LEDs per meter. The list below is grouped by controller chip.

#### HL1606

Most addressable LED strips you find in stores will be based on the HL-1606 chip. They are cheap and ubiquitous. Every HL1606 chip controls two RGB LEDs, so most of these strips will run on 5V and be splittable every 2 LEDs. Good news so far.

\[embedded content\]

  
HL1606 demo by [majorgray3](http://www.youtube.com/user/majorgray3). Nice colors, but no smooth fading or transitions.

For the bad news I only have to quote two fellow bloggers: “I swear the HL in hl1606 stands for hell” ([waitingforbigo.com](http://waitingforbigo.com/2010/09/29/staggering-spi-performance-part-ii-hl1606-hell/)) and “My experiences with the HL1606 are awful” (Marcus from [Interactive Matter](http://interactive-matter.eu)). Although an [Arduino library for the HL1606](http://code.google.com/p/ledstrip/) is available it is a pain to use. Hooking it up requires four lines. The chip is very simple: it offers only two brightness levels. If you want fading or color mixing, you will have to do it in software.

##### Pros

- Easily available: you can probably buy HL1606 LED strips in a store near you
- The HL1606 chip has low power consumption

##### Cons

- ‘Dumb’ hardware: you’ll have to program some smart software to get the strip to do what you want

#### WS2801

The WS2801 is a “3-Channel Constant Current LED Driver With Programmable PWM Outputs”. It allows you to adjust the brightness of every LED in 256 steps using PWM. A WS2801 chip controls three channels, so you need one chip for every RGB LED. Theoretically this means the WS2801 strips can be cut next to every LED, but I haven’t seen any strips where this is the case. The chip runs on 3.3-5.5V.

Strips based on the WS2801 are available at [SparkFun](http://www.sparkfun.com/products/10312) where they cost \$45 for a meter at the time of writing.

##### Pros

- Smart controller with easy control scheme
- 8 bits, 256 levels per channel, 16.7 million colors total
- English datasheet available

##### Cons

#### LPD8806

The LPD8806 is a lot like the WS2801 with the following differences: it works from 2.7V up and has six channels allowing it to control two RGB LEDs. The downside is that it only does 7 bit PWM, making 127 brightness levels per LED for up to 21 bit color (2 million colors). There are no English datasheets available and the protocol description is not open. Luckily the folks at [Adafruit](http://www.adafruit.com) reverse engineered the protocol and released a [LPD8806 Arduino library](https://github.com/adafruit/LPD8806).

![LPD8806 set to white](https://framabag.org/camo/6749cbb0b050cfc76e03cf234f9abdd94adbaed9/687474703a2f2f6e75742d626f6c742e6e6c2f6173736574732f6c7064383830362d77686974652d3630302e6a7067/ "lpd8806-white-600")

It costs [\$35 per meter at Adafruit](http://www.adafruit.com/products/306).

##### Pros

- Easy to interface: one data and one clock line
- Only a tiny bit more expensive than HL1606 strips

##### Cons

- No English datasheet available
- No protocol specification available: the code library has been reverse engineered so the implementation is probably not optimal

#### Others

The three LED strip controllers listed above are the ones you will most easily find. In the future we might see LED strips using controllers from [Texas Instruments](http://www.ti.com), [NXP](http://www.nxp.com) or [Macroblock](http://www.mblock.com.tw/) providing more brightness levels, lower power consumption and other features. For now, I’ve chosen to use the LPD8806 strips for [Stripe](http://nut-bolt.nl/2012/stripe) as they provide a nice balance between features and cost.

Liked this post? Follow [@studiomenting](http://twitter.com/#!/studiomenting) on Twitter.
