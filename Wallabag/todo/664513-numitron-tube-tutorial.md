---
title: "Numitron tube tutorial"
url: "http://hackaday.com/2011/12/21/numitron-tube-tutorial/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29"
domain: "hackaday.com"
created_at: "2017-05-23T02:18:24+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 0
wallabag_id: 664513
status: unread
tags: []
---

# Numitron tube tutorial

Source : [hackaday.com](http://hackaday.com/2011/12/21/numitron-tube-tutorial/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29)

[![](https://framabag.org/camo/c145dcab57922ebdbbb25cdacb2767cff4a0dbe2/687474703a2f2f6861636b61646179636f6d2e66696c65732e776f726470726573732e636f6d2f323031312f31322f6e756d6974726f6e2e6a70673f773d383030/ "numitron")](http://hackadaycom.files.wordpress.com/2011/12/numitron.jpg)

Nixies and VFDs are great displays, but when using them you’ve got to deal with some fairly high voltages, at least for the micro projects we see on Hack a Day. Luckily, there’s another ancient technology that can be driven at tiny voltages. \[Kenneth\] put up a great tutorial on N[umitron tubes](http://kennethfinnegan.blogspot.com/2011/12/numitron-display-tube-tutorial.html) to show the Internet how to get these guys working.

Numitron tubes are like Nixies, but instead of the ten number-shaped filaments in each Nixie, Numitrons are old-school seven-segment displays. \[Kenneth\] picked up a few on ebay and the seller was kind enough to include a Russian data sheet. Each filament in his IV-9 Numitrons required about 20mA to light up, perfect for the constant current LED drivers \[Kenneth\] picked up

The test circuit consisted of an ATtiny2313 and an A6278 LED driver. The code on the ATtiny cycles the digits 0 through 9. This is sent through the LED driver and lights up the tiny filaments inside the tube. Check out the video after the break to see the Numitron in action

\[embedded content\]
