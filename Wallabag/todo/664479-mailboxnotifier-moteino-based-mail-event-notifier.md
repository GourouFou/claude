---
title: "MailboxNotifier – Moteino based mail event notifier"
url: "http://lowpowerlab.com/blog/2013/03/01/mailboxnotifier-moteino-based-mail-event-notifier/"
domain: "lowpowerlab.com"
created_at: "2017-05-23T02:18:22+0200"
updated_at: "2017-05-23T02:18:23+0200"
language: ""
reading_time: 2
wallabag_id: 664479
status: unread
tags: []
---

# MailboxNotifier – Moteino based mail event notifier

Source : [lowpowerlab.com](http://lowpowerlab.com/blog/2013/03/01/mailboxnotifier-moteino-based-mail-event-notifier/)

For a few weeks I kept tweaking and playing around with my new mailbox event notifier, based on [Moteino](http://lowpowerlab.com/blog/2012/12/20/moteino-the-wireless-low-power-low-cost-arduino-clone/). It all started as a joke, then when I saw it actually works, I decided to beef it up and do a writeup and a video:  

\[embedded content\]

***UPDATED hardware for this project: ***I modified the circuit and added an enclosure and battery voltage readings. Also a standalone LCD receiver. [More details here](http://lowpowerlab.com/blog/2013/08/27/mailbox-notifier-project-upgrade/). The rest of this post is for reference only, you should follow the details in the new post.

***UPDATED Schematic:*** For stability you should add a **10K pull-up resistor between the OUTPUT and POWER** pins of the hall effect sensor. I omitted that in the video and added that later. Also a battery POWER switch is very helpful. ***You should always disconnect POWER from the battery when you try to load the program to Moteino using your FTDI adapter!***  

The details are simple. A hall effect sensor detects a magnetic field from an earth magnet. The earth magnet is placed inside the mailbox, while the Moteino/sensor/battery pack sits on the door. When the door is opened, the magnetic field is interrupted, the sensor flips state and the Moteino sends a “DOOR OPEN” message, or “DOOR CLOSED” when it’s closed.

The hall sensor uses ~2.5mA of power which is a lot for low power battery operation. So I added a 2N3904 NPN transistor (driven from a digital pin through a 2K resistor) to switch the sensor off when it’s not being used. When I need to read the hall sensor, I just turn on the transistor, read the sensor value, then turn it back off. That brings the total power consumption down to to an average of about 60uA, so the 9V battery should last a long time. To save power overall, the Moteino “sleeps” most of the time and only checks for events every 250ms using an interrupt timer. Every ~5s it reports when the mailbox door was last opened and last closed. This way I can distinguish between these 2 events and tell if the door was left open , or if someone else is messing with my mailbox.

The receiver simply runs my RFM12B receiver sketch. It passes incomming messages through to the serial output. I can capture that on a PC or a RaspberryPi, running a python script which sends me an email or SMS message when a DOOR-OPEN message is received. This works great. To send an SMS, I simply send an email to my cell carrier sms  mailbox, in my case that is number@txt.att.net

The python code to send an email/sms from python, and the arduino sketches that run on the sensor side and receiver are in my [GitHub repository](https://github.com/LowPowerLab/MailboxNotifier).

[![10 \_ updated\_](https://framabag.org/camo/b84a5ec851c362ef05a5781da9a6721fcaa3559a/687474703a2f2f6c6f77706f7765726c61622e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30332f31302d5f2d757064617465645f2d333030783235352e6a7067/)](http://lowpowerlab.com/wp-content/uploads/2013/03/10-_-updated_.jpg)

[![](https://framabag.org/camo/20c81e3d532fce363263d3ae4933bd1736cf87da/687474703a2f2f6c6f77706f7765726c61622e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30332f6d6f7465696e6f2d667464692d72656365697665725f772d333030783232382e6a7067/)](http://lowpowerlab.com/wp-content/uploads/2013/03/moteino-ftdi-receiver_w.jpg)[![](https://framabag.org/camo/b19a4f5f793b1b5c7b0819e11a168a63d5b0fb82/687474703a2f2f6c6f77706f7765726c61622e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30332f6d61696c626f785f6d6573736f6677697265735f772d333030783237382e6a7067/)](http://lowpowerlab.com/wp-content/uploads/2013/03/mailbox_messofwires_w.jpg) [![](https://framabag.org/camo/4ef4d07091fe92572859658de66206f26c547390/687474703a2f2f6c6f77706f7765726c61622e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30332f6d61696c626f785f345f772d333030783232352e6a7067/)](http://lowpowerlab.com/wp-content/uploads/2013/03/mailbox_4_w.jpg)
