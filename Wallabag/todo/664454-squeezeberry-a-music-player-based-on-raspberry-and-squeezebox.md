---
title: "SqueezeBerry : a Music Player based on Raspberry and Squeezebox"
url: "http://www.emmaanuel.com/SqueezeBerry-a-Music-Player-based"
domain: "www.emmaanuel.com"
created_at: "2017-05-23T02:18:08+0200"
updated_at: "2017-05-23T02:18:09+0200"
language: ""
reading_time: 2
wallabag_id: 664454
status: unread
tags: []
---

# SqueezeBerry : a Music Player based on Raspberry and Squeezebox

Source : [www.emmaanuel.com](http://www.emmaanuel.com/SqueezeBerry-a-Music-Player-based)

Today I wanted to share my first Raspberry Pi project.  
It’s a music player based on raspberry pi and squeezebox system.  
This is the result :

[![JPEG - 2.3 Mo](https://framabag.org/camo/27893e8c49a76c747ee5ab2de0ee35a78ffaded4/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f6c6f63616c2f63616368652d7669676e65747465732f4c36343078483432362f5f647363363936352d36383466302e6a7067/)](http://www.emmaanuel.com/IMG/jpg/_dsc6965.jpg "JPEG - 2.3 Mo")

\[embedded content\]

![](http://ir-fr.amazon-adsystem.com/e/ir?t=wwwemmaanuelc-21&l=as2&o=8&a=B003MTTJOY)![](http://ir-fr.amazon-adsystem.com/e/ir?t=wwwemmaanuelc-21&l=as2&o=8&a=B00DR734AQ)![](http://ir-fr.amazon-adsystem.com/e/ir?t=wwwemmaanuelc-21&l=as2&o=8&a=B009SMWSQA)

The SqueezeBerry hardware is composed by :  
![-](https://framabag.org/camo/2a059c03e1457b5298f2a909e403ec7ed2e9c89b/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f737175656c65747465732d646973742f707563652e676966/) [a Raspberry PI (model A or B)](http://www.amazon.fr/gp/product/B009SMWSQA/ref=as_li_tf_tl?ie=UTF8&camp=1642&creative=6746&creativeASIN=B009SMWSQA&linkCode=as2&tag=wwwemmaanuelc-21)  
![-](https://framabag.org/camo/2a059c03e1457b5298f2a909e403ec7ed2e9c89b/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f737175656c65747465732d646973742f707563652e676966/) [a wifi usb dongle](http://www.amazon.fr/gp/product/B003MTTJOY/ref=as_li_qf_sp_asin_tl?ie=UTF8&camp=1642&creative=6746&creativeASIN=B003MTTJOY&linkCode=as2&tag=wwwemmaanuelc-21)  
![-](https://framabag.org/camo/2a059c03e1457b5298f2a909e403ec7ed2e9c89b/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f737175656c65747465732d646973742f707563652e676966/) speakers from a old PC speaker  
![-](https://framabag.org/camo/2a059c03e1457b5298f2a909e403ec7ed2e9c89b/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f737175656c65747465732d646973742f707563652e676966/) a [LCD blue screen 16x2](http://www.amazon.fr/gp/product/B00DR734AQ/ref=as_li_tf_tl?ie=UTF8&camp=1642&creative=6746&creativeASIN=B00DR734AQ&linkCode=as2&tag=wwwemmaanuelc-21) based on HD44780  
![-](https://framabag.org/camo/2a059c03e1457b5298f2a909e403ec7ed2e9c89b/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f737175656c65747465732d646973742f707563652e676966/) a wood case  
![-](https://framabag.org/camo/2a059c03e1457b5298f2a909e403ec7ed2e9c89b/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f737175656c65747465732d646973742f707563652e676966/) a push button  
![-](https://framabag.org/camo/2a059c03e1457b5298f2a909e403ec7ed2e9c89b/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f737175656c65747465732d646973742f707563652e676966/) a [rotary encoder switch](http://www.ebay.fr/itm/10pcs-12mm-Rotary-Encoder-Switch-W-Keyswitch-HQ-New-/130545810600)  
![-](https://framabag.org/camo/2a059c03e1457b5298f2a909e403ec7ed2e9c89b/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f737175656c65747465732d646973742f707563652e676966/) a potentiometer

The SqueezeBerry works with a [Logitech Media Server](http://www.mysqueezebox.com/download) (alias Squeezebox Server)

The SqueezeBerry software is composed by :  
![-](https://framabag.org/camo/2a059c03e1457b5298f2a909e403ec7ed2e9c89b/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f737175656c65747465732d646973742f707563652e676966/) [Raspbian](http://www.raspberrypi.org/downloads) (Raspberry OS)  
![-](https://framabag.org/camo/2a059c03e1457b5298f2a909e403ec7ed2e9c89b/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f737175656c65747465732d646973742f707563652e676966/) [squeezelite](http://code.google.com/p/squeezelite/) : a squeezebox emulator for linux  
![-](https://framabag.org/camo/2a059c03e1457b5298f2a909e403ec7ed2e9c89b/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f737175656c65747465732d646973742f707563652e676966/) the user interface program

### the electronic side

I’m a newbie in electronic, so please don’t blame me for this scheme (click to enlarge) :

[![PNG - 404 ko](https://framabag.org/camo/3e65b099c719d9932c148ab6871dffa5a34005ee/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f6c6f63616c2f63616368652d7669676e65747465732f4c35303278483634302f726164696f5f73717565657a65626f78325f62622d65626466372e706e67/)](http://www.emmaanuel.com/IMG/png/radio_squeezebox2_bb.png "PNG - 404 ko")

Here you have the source file for fritizing :

[![Zip - 37.8 ko](https://framabag.org/camo/4b807ee0b498af07324150d4813b064ae232731a/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f706c7567696e732d646973742f6d65646961732f70726976652f7669676e65747465732f7a69702e706e67/)](http://www.emmaanuel.com/IMG/zip/squeezeberry.fzz.zip "Zip - 37.8 ko")

As you can see, all the buttons are not on the breadboard, the reason why is because in the final project the breadboard will become a [pcb board](http://cgi.ebay.fr/ws/eBayISAPI.dll?ViewItem&item=140866283940), and the buttons will be wire connected to this board.

[![JPEG - 2.8 Mo](https://framabag.org/camo/1e74ab9b1ec655c44d55668a2367a1b4f8b6d558/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f6c6f63616c2f63616368652d7669676e65747465732f4c36343078483438312f696d675f303631372d30626366392e6a7067/)](http://www.emmaanuel.com/IMG/jpg/img_0617.jpg "JPEG - 2.8 Mo")

### the Software side

First of all, you have to update Raspian

`sudo apt-get update`  
`sudo apt-get upgrade`

Then, install squeezelite

`sudo apt-get install libflac-dev`  
`sudo apt-get install libfaad2`  
`sudo apt-get install libmad0`  
`wget http://squeezelite.googlecode.com/files/squeezelite-armv6`  
`chmod u+x squeezelite-armv6`  
`squeezelite-armv6 -l`

You should see something like this :

`pi@raspberrypi ~/squeezelite $ ./squeezelite-armv6 -l`  
`Output devices:`  
` null                                 - Discard all samples (playback) or generate zero samples (capture)`  
` pulse                              - Playback/recording through the PulseAudio sound server`  
` sysdefault:CARD=ALSA   - bcm2835 ALSA, bcm2835 ALSA - Default Audio Device`

Now, launch squeezelite, replacing 192.168.0.10 by your squeezebox server private IP adress :  
`./squeezelite-armv6 -o sysdefault:CARD=ALSA -a 5000:4 192.168.0.10`

Ok, now you have a squeezebox on your raspberry. Let’s control it.  
For the LCD screen I have modify [this HD44780 class](http://www.rpiblog.com/2012/11/interfacing-16x2-lcd-with-raspberry-pi.html)  
For the rotary encoder I have use the [Gaugette Library](http://guy.carpenter.id.au/gaugette/blog/2013/01/14/rotary-encoder-library-for-the-raspberry-pi/)

The full UI code can be downloaded [here](https://github.com/emmaanuel/squeezeberry/raw/master/squeezeberry.py).

Before the UI can run, you have to setup your squeezebox server IP adresse and your raspberry Mac address. Alter the line 236 of squeezeberryUI_v1.py

`self.sbs = SqueezeBoxServer(host="192.168.0.10",port=9000, player_id="ab:1f:cb:82:cc:50")`

And now launch it :  
`sudo python squeezeberryUI_v1.py`

### The Wood Case

For the case I’ve used some pieces of wood founded in my garage.  
First I made a box :

[![JPEG - 2.1 Mo](https://framabag.org/camo/aa1666399879e49b7d3f78146c956282b9bcd815/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f6c6f63616c2f63616368652d7669676e65747465732f4c34383178483634302f696d675f303630382d62633933642e6a7067/)](http://www.emmaanuel.com/IMG/jpg/img_0608.jpg "JPEG - 2.1 Mo")

[![JPEG - 2.5 Mo](https://framabag.org/camo/c7d11ec700c1f082930df6fbefa0c66189c28cea/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f6c6f63616c2f63616368652d7669676e65747465732f4c36343078483438312f696d675f303630392d63306531612e6a7067/)](http://www.emmaanuel.com/IMG/jpg/img_0609.jpg "JPEG - 2.5 Mo")

do some apertures :

[![JPEG - 1.5 Mo](https://framabag.org/camo/0da66a548409de6a69335c1617c00e9b457b0b98/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f6c6f63616c2f63616368652d7669676e65747465732f4c36343078483438312f696d675f303632302d39623034362e6a7067/)](http://www.emmaanuel.com/IMG/jpg/img_0620.jpg "JPEG - 1.5 Mo")

painting :

[![JPEG - 1.8 Mo](https://framabag.org/camo/66f2679d034ac79fb1f17a309b81209d7d446dc4/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f6c6f63616c2f63616368652d7669676e65747465732f4c36343078483438312f696d675f303632312d32623033372e6a7067/)](http://www.emmaanuel.com/IMG/jpg/img_0621.jpg "JPEG - 1.8 Mo")

[![JPEG - 2.5 Mo](https://framabag.org/camo/01262b7b245398d5e1ada45d7fe413f78dce42b4/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f6c6f63616c2f63616368652d7669676e65747465732f4c36343078483432362f5f647363363936372d30663864662e6a7067/)](http://www.emmaanuel.com/IMG/jpg/_dsc6967.jpg "JPEG - 2.5 Mo")

put it all together :

[![JPEG - 2.1 Mo](https://framabag.org/camo/4864802be51e1a3db3f8daa37626abb05142a50c/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f6c6f63616c2f63616368652d7669676e65747465732f4c36343078483432362f5f647363363937332d62376566652e6a7067/)](http://www.emmaanuel.com/IMG/jpg/_dsc6973.jpg "JPEG - 2.1 Mo")

[![JPEG - 2.5 Mo](https://framabag.org/camo/d19b69a5883934a37f65cc3c186ed81b2ceeef4b/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f6c6f63616c2f63616368652d7669676e65747465732f4c36343078483432362f5f647363363937342d64333934322e6a7067/)](http://www.emmaanuel.com/IMG/jpg/_dsc6974.jpg "JPEG - 2.5 Mo")

[![JPEG - 2.3 Mo](https://framabag.org/camo/3cd8cf8af7184803bc49125df23af6b416e501cb/687474703a2f2f7777772e656d6d61616e75656c2e636f6d2f6c6f63616c2f63616368652d7669676e65747465732f4c36343078483432362f5f647363363937372d64396635612e6a7067/)](http://www.emmaanuel.com/IMG/jpg/_dsc6977.jpg "JPEG - 2.3 Mo")
