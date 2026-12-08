---
title: "Building an inexpensive Squeezebox client replacement"
url: "http://hackaday.com/2013/01/11/building-an-inexpensive-squeezebox-client-replacement/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29"
domain: "hackaday.com"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 0
wallabag_id: 664574
status: unread
tags: []
---

# Building an inexpensive Squeezebox client replacement

Source : [hackaday.com](http://hackaday.com/2013/01/11/building-an-inexpensive-squeezebox-client-replacement/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29)

![squeezebox-replacement-built-on-the-cheap](http://hackadaycom.files.wordpress.com/2013/01/squeezebox-replacement-built-on-the-cheap.png?w=800&h=509)

\[Andrew\] is a fan of the audio quality provided by the Squeezebox hardware. Like many he was unhappy to hear that the devices were being discontinued, but he figured out a way to [build a Squeezebox client clone for less than he could have bought an original](http://vortexbox.org/content/150-Building-the-VAMP).

He set several goals for the build. Most notably he wanted the system to be low-power, noiseless, and to support audio quality of at least 96 kHz at 24 bits. What he came up with is the Pogoplug seen in between the two speakers above. It can be acquired for under \$20 and it runs embedded Linux. Another member of the Squeezebox community had been working on a custom distro called [SqueezePlug](http://www.squeezeplug.de/) to turn these types of devices into Squeezebox clients. After flashing the distro and tweaking the settings \[Andrew\] has accomplished his goals. The one caveat is the lack of an audio out port. Above he’s using some cheap USB speakers, but higher-fidelity is possible by choosing a more expensive external USB device.

This will work nicely with [that Squeezebox server you built from a Raspberry Pi](http://hackaday.com/2012/12/26/raspberry-pi-used-as-a-squeezebox-server/).
