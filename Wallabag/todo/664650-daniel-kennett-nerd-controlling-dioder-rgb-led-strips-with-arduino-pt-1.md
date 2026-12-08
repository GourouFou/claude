---
title: "Daniel Kennett - Nerd++: Controlling Dioder RGB LED Strips with Arduino, Pt. 1"
url: "http://ikennd.ac/blog/2011/09/arduino-dioder-part-one/"
domain: "ikennd.ac"
created_at: "2017-05-23T02:18:27+0200"
updated_at: "2017-05-23T02:18:31+0200"
language: ""
reading_time: 5
wallabag_id: 664650
status: unread
tags: []
---

# Daniel Kennett - Nerd++: Controlling Dioder RGB LED Strips with Arduino, Pt. 1

Source : [ikennd.ac](http://ikennd.ac/blog/2011/09/arduino-dioder-part-one/)

![ArduinoHeader.jpg](https://framabag.org/camo/0a37d1d73ccbfa8798ca3e8cee5f49b9e87b2b65/687474703a2f2f696b656e6e642e61632f70696374757265732f666f725f706f7374732f323031312f30392f41726475696e6f4865616465722e6a7067/)

A few weeks ago, it came to my attention that IKEA do a set of colour-changeable LED strips. I’ve been looking for a decent way of providing some lighting behind my computer to reduce eye-strain for a long time, and these seemed perfect:

[![6144250241_e2bd439ac8_z.jpg](https://framabag.org/camo/297089ea5f277617da6cbee38d2671e380e284b3/687474703a2f2f6661726d372e7374617469632e666c69636b722e636f6d2f363036362f363134343235303234315f653262643433396163385f7a2e6a7067/)](http://www.flickr.com/photos/24169642@N06/6144250241)

I was very pleased with them, but no self-respecting nerd would stop here. *Especially* one who’s seen Philips’ Ambilight technology in action!

Over a series of blog posts, I’ll be explaining how I built a simple controller for IKEA Dioder lights using an [Arduino Mega2560 unit](http://arduino.cc/en/Main/ArduinoBoardMega2560), then moving on to explore various ways to utilise this control in software for fun and awesomeness.

In this post, I’ll be building an Arduino layout that controls the Dioder LED strips, programming it to listen to messages on its serial port and set the LED strips’ colours accordingly, then making a simple Cocoa application in Xcode that sends messages to the unit to match the strips to colour wells in a window on-screen.

**Note:** If you see a paragraph starting with **Tangent:**, you can skip it without losing information on how to build this project.

### I care not for your long and boring descriptions! Just give me the code and wiring diagrams!

You can grab the code over at the project’s home[on GitHub](http://www.github.com/iKenndac/Arduino-Dioder-Playground), which includes both Arduino sketches for uploading to the device and Xcode projects for controlling it. The Arduino sketches require the [Arduino software](http://arduino.cc/en/Main/Software) and the Xcode projects were written on Mac OS X 10.7.

You can download a PDF wiring diagram [here](http://ikennd.ac/pictures/ArduinoDioderWiring.pdf).

Enjoy!

[![6144802102_4c073bef12_z.jpg](https://framabag.org/camo/6ed7182098e690b4e5a792c9b70716262c64843d/687474703a2f2f6661726d372e7374617469632e666c69636b722e636f6d2f363039302f363134343830323130325f346330373362656631325f7a2e6a7067/)](http://www.flickr.com/photos/24169642@N06/6144253033)

### Part 1: Creating the Arduino-based hardware layout

IKEA sell Dioder lights in a number of configurations — I went with the set that includes four multicolour strips, a control box and a power adapter (Store links: [Sweden](http://www.ikea.com/se/sv/catalog/products/40192361)/[UK](http://www.ikea.com/gb/en/catalog/products/00202324)/[USA](http://www.ikea.com/us/en/catalog/products/50192365)). The control box and power adapter won’t be used once they’re connected to the Arduino, though.

The Dioder LED strips have 12VDC on a common anode, with three return paths for the red, green and blue channels.

Ingredients (links to Swedish stores):

- 1 x Arduino Mega2560 [Link](http://www.lawicel-shop.se/shop/custom/prod.aspx?productid=690919&groupid=63894&sortafter=0&sortafterchild=0&refcode=f)
- 1 x 12v AC-DC Adapter [Link](http://www.lawicel-shop.se/shop/custom/prod.aspx?productid=801708&groupid=0&sortafter=0&sortafterchild=0&refcode=p)
- 1 x A-B USB Cable [Link](http://www.lawicel-shop.se/shop/custom/prod.aspx?productid=47306&groupid=8852&sortafter=0&sortafterchild=0&refcode=f)
- ~40 x Male-Male Jump Cables (I got four packs of ten) [Link](http://www.lawicel-shop.se/shop/custom/prod.aspx?productid=564449&groupid=64668&sortafter=0&sortafterchild=0&refcode=f)
- 2 x ULN2003 DIP-profile chips [Link](http://www.electrokit.se/ic-linjara-uln2003a-dip-16-7-darlington-drivare_40350032)
- 1x Breadboard with at least 20 lanes [Link](http://www.lawicel-shop.se/shop/custom/prod.aspx?productid=610020&groupid=64668&sortafter=0&sortafterchild=0&refcode=f)

The layout here is fairly simple — power the Arduino with the 12V power adapter, then tap into that for the anode on each LED strip. [PWM](http://en.wikipedia.org/wiki/PWM) pins 2-13 (0 and 1 collide with serial communication, which we’ll be using on this project) on the Arduino are connected to the ULN2003 chips, which act as relays for the red, green and blue cathodes from the LED strips. Finally, the ground pins on the ULN2003s are connected to the Arduino’s ground to complete the circuit.

Below are photos of the completed unit as well as a diagram of the wiring. You may notice that the wiring in the photos isn’t quite the same as in the wiring diagrams — that’s because I miswired the project when I took photos of it. All code and future projects are based on the wiring diagram.

[![6144253033_1e41e7feb9_z.jpg](https://framabag.org/camo/9d0725c070eb75e33be3a0f29c6fde3266eb9be0/687474703a2f2f6661726d372e7374617469632e666c69636b722e636f6d2f363137362f363134343235333033335f316534316537666562395f7a2e6a7067/)](http://www.flickr.com/photos/24169642@N06/6144253033)

[![6144804622_28970d3dd4_z.jpg](https://framabag.org/camo/e2ba7e8b0da3d3a970a4daf197c600d993a66336/687474703a2f2f6661726d372e7374617469632e666c69636b722e636f6d2f363137322f363134343830343632325f323839373064336464345f7a2e6a7067/)](http://www.flickr.com/photos/24169642@N06/6144804622)

![ArduinoDioderWiring.png](https://framabag.org/camo/89a0d6d6a2e4ecd473ed69c2d289955fc16e58c6/687474703a2f2f696b656e6e642e61632f70696374757265732f666f725f706f7374732f323031312f30392f41726475696e6f44696f646572576972696e672e706e67/)

You can download a PDF of the diagram [here](http://ikennd.ac/pictures/ArduinoDioderWiring.pdf).

### Part 2: Programming the Arduino

Rather than stepping through the process of listening to the serial port and controlling the PWM pins, I’m going to jump straight to what I implemented for the Arduino to listen to messages on its serial port and set the PWM output values accordingly. However, if you haven’t programmed Arduino before, I strongly recommend visiting the [Arduino reference guides](http://arduino.cc/en/Reference/HomePage) and looking at the sample projects included with the Arduino software to learn how it all works — it’s a lot of fun!

The protocol I implemented is very simple — two constant header bytes, 12 “body” bytes (one for each red, green and blue pin over four separate LED strips) and a checksum byte (a bitwise XOR of all the body bytes).

![ArduinoDioderProtocol.png](https://framabag.org/camo/e87d61513c75e427af5a1d4f60d44f7cafe3bed6/687474703a2f2f696b656e6e642e61632f70696374757265732f666f725f706f7374732f323031312f30392f41726475696e6f44696f64657250726f746f636f6c2e706e67/)

*A message setting all connected LED strips to white/GBR(255,255,255)*

**Tangent:** Originally, I’d implemented the protocol without headers or checksums — the Arduino would listen to the serial port and push each 12 bytes it got to the PWM pins. However, this was such a dumb idea — if you accidentally sent the wrong length of data or some other app sent data to it (which happened more than once), you’d never be able to get it back in sync! You can find the Arduino sketch that listens for that “protocol” in the sample code repository linked below at *Arduino Projects/FourChannelRGBDumbListener/FourChannelRGBDumbListener.pde*. Don’t use it, though — it’s dumb!

You can grab the finished Arduino sketch over at the project’s [home on GitHub](http://www.github.com/iKenndac/Arduino-Dioder-Playground), at *Arduino Projects/FourChannelRGBSmartListener/FourChannelRGBSmartListener.pde*.

### Part 3: Creating a Cocoa application to send messages to the Arduino

By now, you should have an Arduino successfully controlling your Dioder LED strips. You can test this by connecting it all together (make sure you connect the 12V adapter to the Arduino or the LED strips won’t be powered) and switching on the Arduino — the Arduino sketch I wrote will switch all four strips to white until told otherwise over the serial port.

My Dioder LED strips are attached to the back of my iMac as shown in the photo at the start of this post, so I made this very simple application — choose the Arduino’s serial port from the menu, then change the colour of the colour wells — the corresponding LED strip will change colour to match!

![DioderColourWells.png](https://framabag.org/camo/5119ccff177e891933f634bdc2c5e9cbfcd1336f/687474703a2f2f696b656e6e642e61632f70696374757265732f666f725f706f7374732f323031312f30392f44696f646572436f6c6f757257656c6c732e706e67/)

The full Xcode project can be found over at the project’s [home on GitHub](http://www.github.com/iKenndac/Arduino-Dioder-Playground), at *Xcode Projects/Dioder Colour Wells/Dioder Colour Wells.xcodeproj*. Just to show how cool this looks in real life, I recorded a video to show it off:

\[embedded content\]

### Moving Forward

Hopefully you’ve got a few cool ideas on what to do next — let me know [on Twitter](http://twitter.com/iKenndac) if you’d like to share! In a week or two I’ll put up another post discussing some more advanced code to make the LED strips respond to system events and so on. A little bit further down the line, we’ll start to get to the juicy stuff like live image processing for having the LEDs react to what’s on screen.

I hope this is enough to get you started, though. Have fun!
