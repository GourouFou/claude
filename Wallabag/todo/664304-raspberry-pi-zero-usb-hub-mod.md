---
title: "Raspberry Pi Zero – USB Hub Mod"
url: "http://frederickvandenbosch.be/?p=1343"
domain: "frederickvandenbosch.be"
created_at: "2017-05-23T02:17:34+0200"
updated_at: "2017-05-23T02:17:34+0200"
language: ""
reading_time: 1
wallabag_id: 664304
status: unread
tags: []
---

# Raspberry Pi Zero – USB Hub Mod

Source : [frederickvandenbosch.be](http://frederickvandenbosch.be/?p=1343)

\[embedded content\]

------------------------------------------------------------------------

The [Raspberry Pi Zero](https://www.raspberrypi.org/blog/raspberry-pi-zero/) was launched last week and I managed to get one early!

It’s really compact, but the adaptors and cables required to hook up USB devices or a display are a bit of a pity. To partially remedy this, and because I happened to notice one of my USB hubs (LogiLink UA0160) had the exact same form factor as the Pi Zero, I combined the two. A fun and low cost little project.

This is how I did it …

First thing I did was to make the connections to power the Pi Zero from the USB hub’s power supply.

Removing the hub from its casing was a piece of cake, and it exposed the necessary points to solder to. At the bottom side of the Pi Zero, pads are available. These are ideal for making connections with other components or boards such as the hub.

The connections are:

- Pi Zero PP1 to hub 5V (middle pin on the barrel jack connector)
- Pi Zero PP6 to hub GND (side pins on barrel jack connector)

Using the multimeter, I checked for shorts and made sure the connections were correct:

- the exterior of the USB connectors on Pi and hub made a connection
- the inside pin of the barrel jack connector and the 5V GPIO pin made a connection

[![IMG_0388](https://framabag.org/camo/b33460e887aaffa66e0abc61c90520856517fe1d/687474703a2f2f66726564657269636b76616e64656e626f7363682e62652f77702d636f6e74656e742f75706c6f6164732f323031352f31322f494d475f303338382d333030783232352e6a7067/)](http://frederickvandenbosch.be/wp-content/uploads/2015/12/IMG_0388.jpg) [![IMG_0396](https://framabag.org/camo/0285f4f30b83752c67a4370aac6e80f1cc8ed208/687474703a2f2f66726564657269636b76616e64656e626f7363682e62652f77702d636f6e74656e742f75706c6f6164732f323031352f31322f494d475f303339362d333030783232352e6a7067/)](http://frederickvandenbosch.be/wp-content/uploads/2015/12/IMG_0396.jpg)

The next step was to connect the USB OTG from the Pi to the USB port of the hub. Using some wire, I connected the data lines of the two boards:

- Pi Zero PP22 to hub D+ (on the mini USB connector)
- Pi Zero PP23 to hub D- (on the mini USB connector)

[![IMG_0398](https://framabag.org/camo/fe2375dc133ba0f609676b08f90b03127124ff50/687474703a2f2f66726564657269636b76616e64656e626f7363682e62652f77702d636f6e74656e742f75706c6f6164732f323031352f31322f494d475f303339382d333030783232352e6a7067/)](http://frederickvandenbosch.be/wp-content/uploads/2015/12/IMG_0398.jpg) [![IMG_0400](https://framabag.org/camo/b780acbad146a40f230f30939fdc7b623ee30eee/687474703a2f2f66726564657269636b76616e64656e626f7363682e62652f77702d636f6e74656e742f75706c6f6164732f323031352f31322f494d475f303430302d333030783232352e6a7067/)](http://frederickvandenbosch.be/wp-content/uploads/2015/12/IMG_0400.jpg)

As you can see from the pictures, I used dabs of hot glue for strain relief on the soldered connections.

Finally, I bundled everything together using a thin piece of foam to separate the two boards and avoid shorts, and two elastic bands to keep it together. Combined with small USB dongles, the result is still quite compact! I can now spend some time designing a case to 3D print and give the whole thing a finished look.

[![IMG_0399](https://framabag.org/camo/052742311938e379452647124911510a3b3b15c8/687474703a2f2f66726564657269636b76616e64656e626f7363682e62652f77702d636f6e74656e742f75706c6f6164732f323031352f31322f494d475f303339392d65313434393037383337323431322d333030783232352e6a7067/)](http://frederickvandenbosch.be/wp-content/uploads/2015/12/IMG_0399.jpg) [![IMG_0401](https://framabag.org/camo/f8bd56408dfc361ed8692f9d6febb06d142fbfa5/687474703a2f2f66726564657269636b76616e64656e626f7363682e62652f77702d636f6e74656e742f75706c6f6164732f323031352f31322f494d475f303430312d333030783232352e6a7067/)](http://frederickvandenbosch.be/wp-content/uploads/2015/12/IMG_0401.jpg)

[![IMG_0408](https://framabag.org/camo/d415d2d34caa19025dfd8e11efb2ac8c60bc63ce/687474703a2f2f66726564657269636b76616e64656e626f7363682e62652f77702d636f6e74656e742f75706c6f6164732f323031352f31322f494d475f303430382d333030783232352e6a7067/)](http://frederickvandenbosch.be/wp-content/uploads/2015/12/IMG_0408.jpg) [![IMG_0406](https://framabag.org/camo/5ca72de85e7662a38e946709aeaa631d89d91b1f/687474703a2f2f66726564657269636b76616e64656e626f7363682e62652f77702d636f6e74656e742f75706c6f6164732f323031352f31322f494d475f303430362d333030783232352e6a7067/)](http://frederickvandenbosch.be/wp-content/uploads/2015/12/IMG_0406.jpg)

Let me know your thoughts in the comments!
