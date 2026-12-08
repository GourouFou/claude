---
title: "Chocolate &amp; Peanut Butter | atoms&amp;electrons"
url: "http://atomsandelectrons.com/blog/2011/05/chocolate-peanut-butter/"
domain: "atomsandelectrons.com"
created_at: "2017-05-23T02:18:36+0200"
updated_at: "2017-05-23T02:18:36+0200"
language: ""
reading_time: 2
wallabag_id: 664722
status: unread
tags: []
---

# Chocolate &amp; Peanut Butter | atoms&amp;electrons

Source : [atomsandelectrons.com](http://atomsandelectrons.com/blog/2011/05/chocolate-peanut-butter/)

## Chocolate & Peanut Butter

[![chocolatepb](https://framabag.org/camo/58470a9e751a508afa985708137a3137326a5aa0/687474703a2f2f7777772e61746f6d73616e64656c656374726f6e732e636f6d2f626c6f672f77702d636f6e74656e742f696d616765732f63686f636f6c61746570625f7468756d622e6a7067/ "chocolatepb")](http://www.atomsandelectrons.com/blog/wp-content/images/chocolatepb.jpg)In the opening day [Google I/O Keynote](http://www.google.com/events/io/2011/sessions/android-momentum-mobile-and-more-at-google-i-o.html), Android announced numerous cool new products. I had the pleasure of introducing our new [Movie Rental Service](https://market.android.com/movies) for Android Market, and we also talked about our new Music Beta service as well as the Accessory Development Kit for the first time. Combining devices with cloud services is a Chocolate & Peanut Butter experience – each benefits from the other to create a whole larger than the sum of their parts, so I wanted to try out the ADK and do a project that captures this. My buddy Joe hooked me up with an ADK board a week before I/O so I could play around with the ADK and I did a project that combines the coolness of devices and hardware with the awesome new [Music Beta](http://music.google.com/) service.

First a little background on the ADK. The board that Google was handing out at I/O is based on Arduino and has a built-in Circuits@Home USB Host shield. The details can be found at [the Android Open Accessory page](http://developer.android.com/guide/topics/usb/adk.html) at the Android Developer portal. A library is provided for the Arduino board that allows you to identify your device and very easily detect when an Android Device is connected to it and transfer data.

I already had a box of Sure Electronics LED matrices left over from Maker Faire last year. That plus some ShiftBrite RGB LEDs and the judicious application of a laser beam to build an acrylic enclosure was sufficient to get the basic sign up and running. It sported a two-line display (64×8 pixels each) driven by my [LED Matrix Library](http://www.atomsandelectrons.com/blog/post/Pushing-Pixels.aspx) and a Music Beta by Google logo backlit through a diffuser panel by 6 ShiftBrites.

Then I linked to the Android ADK library and it was literally just a few lines of code to detect a device connection and read some data. The other very cool feature of Android Open Accessory is you can provide a URL in your device description metadata. When a user plugs in their Android Phone, if there isn’t a compatible application for your device the user can follow the link to download the supporting application directly from Android Market. In my case, I needed a simple service application that listened to the Intents the Music App sends when it changes track metadata. Then, the app writes the metadata to the Arduino board. So the end-user experience is seamless – anyone can walk up to the sign and plug in their phone and be up and running in a few seconds.

[![nowplaying-sign](https://framabag.org/camo/209dab446b8de9a62be5075ba9f00ea8cc550210/687474703a2f2f7777772e61746f6d73616e64656c656374726f6e732e636f6d2f626c6f672f77702d636f6e74656e742f696d616765732f6e6f77706c6179696e672d7369676e5f7468756d622e6a7067/ "nowplaying-sign")](http://www.atomsandelectrons.com/blog/wp-content/images/nowplaying-sign.jpg)

Once I’ve decompressed from I/O a bit, I’ll publish the source code and CAD files so others can put one of these together. For now here’s a video of the Music Beta Now Playing accessory in action. The fun spectrum analyzer animation is just for effect – it’s not actually analyzing the audio, but maybe some clever person can make that part more real.

This entry was posted on Thursday, May 12th, 2011 at 8:47 am and is filed under [android](http://atomsandelectrons.com/blog/category/android/ "View all posts in android"), [atoms](http://atomsandelectrons.com/blog/category/5d116d2b-d109-4b87-a67b-172badd11ff3/ "View all posts in atoms"), [electrons](http://atomsandelectrons.com/blog/category/d243feca-b1c1-47c2-83b3-2ef5a1818d0a/ "View all posts in electrons"). You can follow any comments to this entry through the [RSS 2.0](http://atomsandelectrons.com/blog/2011/05/chocolate-peanut-butter/feed/) feed. You can [leave a comment](http://atomsandelectrons.com/blog/2011/05/chocolate-peanut-butter/#respond), or [trackback](http://atomsandelectrons.com/blog/2011/05/chocolate-peanut-butter/trackback/) from your own site.
