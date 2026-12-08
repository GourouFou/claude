---
title: "Control MIDI with an Android device"
url: "http://hackaday.com/2012/02/23/control-midi-with-an-android-device/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29"
domain: "hackaday.com"
created_at: "2017-05-23T02:18:24+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 1
wallabag_id: 664527
status: unread
tags: []
---

# Control MIDI with an Android device

Source : [hackaday.com](http://hackaday.com/2012/02/23/control-midi-with-an-android-device/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29)

![](https://framabag.org/camo/d34417226cb1e4f0d712fe8ee6eb856fc815eb6e/687474703a2f2f6861636b61646179636f6d2e66696c65732e776f726470726573732e636f6d2f323031322f30322f6d6964692e6a70673f773d383030/ "MIDI")

\[Lewis\] wanted to control MIDI devices with the huge touch screen that is his Android phone. After he couldn’t find a simple hardware implementation of MIDI out, he turned to an IOIO board to [send MIDI notes](http://l-baker.com/?p=9) to just about any imaginable musical hardware. It’s a clean build and fills a gap in the abilities of the Android platform.

Because of the [woeful support](http://blog.umito.nl/index.php/2010/05/07/midi-on-android/) of MIDI in Android, \[Lewis\] couldn’t find a good way to push MIDI notes from his phone to other devices. While there are a few high-overhead options like MIDI over wi-fi or a [Bluetooth connection](http://hackaday.com/2011/07/09/turn-any-bluetooth-device-into-a-midi-controller/), there wasn’t much in the way of a straight-up hardware connection to other MIDI devices. \[Lewis\] got around this limitation by using an [IOIO board](http://www.sparkfun.com/products/10748) and the right software to send MIDI notes though a DIN-5 connector.

Although the project works as intended, \[Lewis\]’ build could be made more permanent by building one of [these MIDI interfaces](http://www.stephenhobley.com/blog/2011/03/14/the-last-darned-midi-interface-ill-ever-build/) and wiring that to the IOIO. All the Android code is [up and available](https://bitbucket.org/LBNerdBard/android-midi-example/), along with a neat demo of \[Lewis\] controlling the delay time of an effects unit in his guitar rig. You can check that video out after the break.

\[embedded content\]
