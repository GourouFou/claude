---
title: "USB controlled SPÖKA night light"
url: "http://hackaday.com/2012/03/14/usb-controlled-spoka-night-light/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29"
domain: "hackaday.com"
created_at: "2017-05-23T02:18:24+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 1
wallabag_id: 664524
status: unread
tags: []
---

# USB controlled SPÖKA night light

Source : [hackaday.com](http://hackaday.com/2012/03/14/usb-controlled-spoka-night-light/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29)

![usb-controlled-spoka-nightlight](https://framabag.org/camo/cb54c4c0d64203d71114bdc2043e23d02af56d94/687474703a2f2f6861636b61646179636f6d2e66696c65732e776f726470726573732e636f6d2f323031322f30332f7573622d636f6e74726f6c6c65642d73706f6b612d6e696768746c696768742e6a70673f773d383030/ "usb-controlled-spoka-nightlight")

\[wejp\] picked up [an IKEA SPÖKA night light](http://wejp.k.vu/hacks/usb_controlled_spoka_night_light), but he wasn’t entirely impressed with its functionality. Pressing the top of the ghost’s head causes it to cycle through a few colors, and pressing it a second time locks it into displaying the current color until its tapped again. Inspired by [this SPÖKA hack](http://hackaday.com/2012/01/19/controlling-a-cute-ikea-night-light-with-android-on-the-cheap/) which used a different version of the night light, he tore his down to see what he could do with it.

Upon stripping off the outer cover, he found that the internals were considerably different than those found in its glowing brethren, though they were perfect for what \[wejp\] had in mind. He removed the rechargeable battery pack as well as the controller board, which sits on a PCB separate from the LEDs. He replaced the stock micro with an ATtiny25, which he uses to give himself a bit more control over the light display.

He couldn’t quite cram all the functionality he desired into the ATtiny, but he planned on powering the light using his computer anyhow, so he installed a small USB port in the back. When connected to his PC, the SPÖKA can be controlled more precisely than when it operates alone.

Unfortunately there’s no video available of the SPÖKA light in action, but there are plenty of images available on his site.
