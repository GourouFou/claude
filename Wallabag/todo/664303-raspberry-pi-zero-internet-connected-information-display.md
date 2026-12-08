---
title: "Raspberry Pi Zero Internet Connected Information Display"
url: "http://frederickvandenbosch.be/?p=1365"
domain: "frederickvandenbosch.be"
created_at: "2017-05-23T02:17:34+0200"
updated_at: "2017-05-23T02:17:34+0200"
language: ""
reading_time: 3
wallabag_id: 664303
status: unread
tags: []
---

# Raspberry Pi Zero Internet Connected Information Display

Source : [frederickvandenbosch.be](http://frederickvandenbosch.be/?p=1365)

\[embedded content\]

------------------------------------------------------------------------

After [last week’s Pi Zero mod](http://frederickvandenbosch.be/?p=1343), I thought I’d try a slightly more useful project. Using an Adafruit OLED display, two push buttons, a wifi dongle and a Pi Zero, I made an internet connected information display. The information could be anything: time and date, weather, social media status, etc … The two push buttons are used to cycle through the data and trigger certain actions.

The hardware consists of the following components:

The wiring of the OLED and buttons is rather straightforward, as is illustrated below:

[![Screen Shot 2015-12-11 at 09.41.55](https://framabag.org/camo/759bfabc2d6ca2f6d7b749dcf6f03fd17f0cf607/687474703a2f2f66726564657269636b76616e64656e626f7363682e62652f77702d636f6e74656e742f75706c6f6164732f323031352f31322f53637265656e2d53686f742d323031352d31322d31312d61742d30392e34312e35352d333030783231382e706e67/)](http://frederickvandenbosch.be/wp-content/uploads/2015/12/Screen-Shot-2015-12-11-at-09.41.55.png)

The wifi dongle is connected the same way as I did previously with the USB hub:

- Pi Zero PP1 to dongle 5V
- Pi Zero PP6 to dongle GND
- Pi Zero PP22 to dongle D+
- Pi Zero PP23 to dongle D-

Finally, to keep everything in place, I designed a simple enclosure just large enough to fit everything in. A back panel is screwed in place to keep all components inside, exposing the power input microUSB port on the side.

[![IMG_0479](https://framabag.org/camo/708dc432646697f12bf482d0909ac5ea933815b1/687474703a2f2f66726564657269636b76616e64656e626f7363682e62652f77702d636f6e74656e742f75706c6f6164732f323031352f31322f494d475f303437392d333030783232352e6a7067/)](http://frederickvandenbosch.be/wp-content/uploads/2015/12/IMG_0479.jpg) [![IMG_0480](https://framabag.org/camo/0be521dce6d82fad617a830d84b461e192fbd60f/687474703a2f2f66726564657269636b76616e64656e626f7363682e62652f77702d636f6e74656e742f75706c6f6164732f323031352f31322f494d475f303438302d333030783232352e6a7067/)](http://frederickvandenbosch.be/wp-content/uploads/2015/12/IMG_0480.jpg)

A bit of kapton tape prevents exposed contacts to touch each other and keeps the wiring in place. The wifi dongle is positioned at the top for better connectivity. Its bright blue LED shines through the enclosure, giving a clear indication on its status and activity.

The files for the 3D printable enclosure can be found on thingiverse: <http://www.thingiverse.com/thing:1193350>

For the software side of the project, I started off by creating the microSD card using the latest Raspbian Jessie image available. I booted it from the [Pi Zero/USB hub combo](http://frederickvandenbosch.be/?p=1343) with keyboard and wifi dongle connected. I’m using this approach because this project’s Pi Zero’s USB port has been hardwired to a wifi dongle and a keyboard can no longer be connected.

I configured the wifi by adding the correct SSID and passphrase in the */etc/network/interfaces* file. After testing the wifi connectivity, I put the microSD card back in the correct Pi. With network connectivity, it is possible to log in using SSH and work on the script to display the desired information.

Using the Adafruit OLED SSD1306 Python Library and some custom Python code, I programmed three different displays:

- Time & date
- Network settings
- Social media subscribers/followers

The left button cycles through the different screens, while the right button triggers a custom action per screen.

In the case of the time and date display, the button simply toggles between 12h and 24h representation. For the network settings, it forces the wifi to reconnect by bringing down the interface and forcing it up again. Finally, to avoid excessive traffic, social media information is only retrieved every five minutes, pressing the button forces the retrieval of information.

Of course, this is only a subset of what could be displayed. You could fetch weather information, email, latest tweets, etc … You could also have it cycle through the different screen without the need of pushing a button. Anything is possible.

The current code can be found below. It’s far from perfect, but gets the job done.

Finally, to get it to start automatically at boot time, create a launcher script (e.g. “launcher.sh”) containing the path to the script, like so:

``` wp-code-highlight
#!/bin/sh
cd /home/pi
sudo python info_display.py &
```

And lastly, add the cronjob using the “sudo crontab -e” command:

``` wp-code-highlight
@reboot sh /home/pi/launcher.sh
```

Every time the Pi is booted, the script will be launched.

View the code on [Gist](https://gist.github.com/fvdbosch/d8968325fa5d756045c3).

Did you like this project? You would like to see a specific project? Let me know in the comments!
