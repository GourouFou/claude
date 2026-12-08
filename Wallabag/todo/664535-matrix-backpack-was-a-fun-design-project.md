---
title: "Matrix backpack was a fun design project"
url: "http://hackaday.com/2012/01/23/matrix-backpack-was-a-fun-design-project/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29"
domain: "hackaday.com"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 1
wallabag_id: 664535
status: unread
tags: []
---

# Matrix backpack was a fun design project

Source : [hackaday.com](http://hackaday.com/2012/01/23/matrix-backpack-was-a-fun-design-project/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29)

![](https://framabag.org/camo/2c83581909ff816c2280e0d271f6404e5b118d38/687474703a2f2f6861636b61646179636f6d2e66696c65732e776f726470726573732e636f6d2f323031322f30312f6c65642d6d61747269782d6261636b7061636b2e706e673f773d383030/ "led-matrix-backpack")

\[Greg\] is really working on a small scale with [his LED Matrix backpack PCB](http://blog.greg.so/2012/01/8bi8-overview.html). It’s a toy that he designed as an activity. He constrained himself to a board which would exactly match the outline of an 8×8 bicolor LED matrix package.

What you see here is the side of the PCB which will be facing the underside of the LED dot matrix module. Let’s call this the top of the board. The underside has a CR2032 battery holder which provides enough juice to run the display. Since the matrix is bi-color there’s a slew of pins to drive. \[Greg\] uses three shift registers for the high side, and sixteen N-channel MOSFETS for the low side. He’s chosen an MSP430G2201 microcontroller which has a nice sleep mode for power conservation. It has no problem driving tri-color animations as seen the clip after the break, but also has an unpopulated clock crystal footprint if you wanted to use it as a timepiece.

Despite the small footprints and cramped board \[Greg\] still hand soldered all of the components. He even posted a time-lapse of the process in the page linked at the top.

\[embedded content\]
