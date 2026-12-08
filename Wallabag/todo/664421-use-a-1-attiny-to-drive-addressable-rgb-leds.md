---
title: "Use a $1 ATTiny to drive addressable RGB LEDs"
url: "http://www.instructables.com/id/Use-a-1-ATTiny-to-drive-addressable-RGB-LEDs/?ALLSTEPS"
domain: "www.instructables.com"
created_at: "2017-05-23T02:17:52+0200"
updated_at: "2017-05-23T02:17:52+0200"
language: ""
reading_time: 1
wallabag_id: 664421
status: unread
tags: []
---

# Use a $1 ATTiny to drive addressable RGB LEDs

Source : [www.instructables.com](http://www.instructables.com/id/Use-a-1-ATTiny-to-drive-addressable-RGB-LEDs/?ALLSTEPS)

After you've installed Arduino you'll need to add support for the ATTiny. You can do this with the ATTiny core for Arduino. Installing this is a lot like installing a software library, but instead of putting it in a /libraries/ folder you'll make a /hardware/ folder inside of your Sketchbook

[Download it here](https://code.google.com/p/arduino-tiny/)

**Make sure Arduino is not running and follow the instructions in the [ReadMe](https://code.google.com/p/arduino-tiny/source/browse/README):**

\* Ensure the "hardware" folder exists under the Arduino Sketch folder.  For  
  example, if the Arduino Sketch folder is...

      C:\Projects\Arduino\\

  Ensure this folder exists...

      C:\Projects\Arduino\hardware\\

\* Extract the contents of the archive into the "hardware" folder, so you have something like:

C:\Projects\Arduino\hardware\tiny\\

Create a new file in this folder called *boards.txt*.

Open the *Prospective Boards.txt* file that came with your ATTiny archive. We'll need to copy the configurations we want to use in Arduino. The ones we need are for ATTiny85, specifically *ATTiny85 @ 16 MHz (internal PLL; 4.3 V BOD)* but feel welcome to add others if you think they'll be useful.

Save the boards.txt file and try starting Arduino. If you don't see ATTinys as an option in the Tools -\> Board menu you may have to place the files in the Arduino program folder. I have some weird old machines and here are my workarounds:

*If placing ATTiny core inside /sketchbook/hardware doesn't work you can try the instructions below*

**On my very old Mac**

Browse to Applications -\> Arduino,  (right click), choose Show Package Contents. It should look like you're browsing a folder, navigate to Contents -\> Resources -\> Java -\> hardware

Copy the tiny folder, boards.txt here!

**On Ubuntu**

Put your tiny folder and boards.txt in /usr/share/arduino/hardware

sudo cp -R /path/to/your/tiny/folder /usr/share/arduino/hardware
