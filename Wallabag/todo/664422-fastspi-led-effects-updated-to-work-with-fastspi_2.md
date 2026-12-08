---
title: "FastSPI LED Effects [UPDATED TO WORK WITH FastSPI_2]"
url: "http://funkboxing.com/wordpress/?p=1366"
domain: "funkboxing.com"
created_at: "2017-05-23T02:17:52+0200"
updated_at: "2017-05-23T02:17:54+0200"
language: ""
reading_time: 1
wallabag_id: 664422
status: unread
tags: []
---

# FastSPI LED Effects [UPDATED TO WORK WITH FastSPI_2]

Source : [funkboxing.com](http://funkboxing.com/wordpress/?p=1366)

**\[EDIT\]** Please check out the [newest version of the FX Code (v0.51)](http://funkboxing.com/wordpress/?p=2154) with Android Bluetooth Control App and Chrome Control Extension.

This code has been revised and I made a new post about it – please see [updated post HERE](http://funkboxing.com/wordpress/?p=2073)

\[EDIT\] If you end up using this code for a project please send me a link/pics/video! I love seeing what people do with this! If you like I’ll post a link to your project on the [FastSPI FX – User Coolness](http://funkboxing.com/wordpress/?p=2198 "FastSPI2 LED FX Demo Code – User Coolness") post. Also make sure to thank Daniel Garcia (the genius dev of the FastSPI library) on the [G+ FastSPI Community](https://plus.google.com/communities/109127054924227823508).

\[EDIT\] If you have any requests for certain types of effects I’d be happy to look into it. Just let me know what you’re looking to do and I’ll take a swing.

If you find this code very useful please consider donating a little via paypal. I’m having some ‘financial instabilities’ right now and any little bit would help. And if you need a certain effect coded, a donation would certainly obligate me to get that working for you! Sorry for this, it sort of feels like panhandling and the real credit should go to the library creator, but we do what we have to… Thanks for understanding.

I’m also grateful for bitcoin donations to: 1K5Yy77ejes2FZrHBG5fns3QAicnwZcduq

[![fastspijpg](https://framabag.org/camo/e11c9bbc08e7f2b29912a0f0dc501eb2f53f9e64/687474703a2f2f66756e6b626f78696e672e636f6d2f776f726470726573732f77702d636f6e74656e742f75706c6f6164732f323031322f31302f666173747370696a70672d323838783330302e706e67/)](http://funkboxing.com/wordpress/wp-content/uploads/2012/10/fastspijpg.png)

Some LED effects I’ve written for Arduino and FastSPI library.

Mostly written for a circle of LEDs but plenty useful for any configuration.  
Code available here… [the code](http://funkboxing.com/wordpress/wp-content/_postfiles/sk_qLEDFX_POST.ino "LED Code")

\*\*\*Here is an update to the FastSPI_2_RC1 – [the code](http://funkboxing.com/wordpress/wp-content/_postfiles/sk_FastSPI2_FX_000.ino)

Used WS2811 strip, but have also tested with WS2801.

I’ve only tested this on the duemilanove and nano boards. It’s looking like this does not work on the UNO and I’m not sure about the Leonardo or the new Due.

Several people have indicated problems finding the SerialCommand library – so here’s the version I’m using [SerialCommand](http://www.funkboxing.com/wordpress/wp-content/_postfiles/SerialCommand.zip)

Here’s where I found it. Thanks to this guy for the library- Steven Cogswell  
[http://husks.wordpress.com/2011/05/23/a-minimal-arduino-library-for-processing-serial- commands/](http://husks.wordpress.com/2011/05/23/a-minimal-arduino-library-for-processing-serial-%20commands/)

\[embedded content\]

   

### Like this:

Like Loading…
