---
title: "USB mail notifier - final hardware and software revision"
url: "http://eeegadgets.blogspot.be/2009/07/usb-mail-notifier-final-revision.html"
domain: "eeegadgets.blogspot.be"
created_at: "2017-05-23T02:18:36+0200"
updated_at: "2017-05-23T02:18:36+0200"
language: ""
reading_time: 4
wallabag_id: 664728
status: unread
tags: []
---

# USB mail notifier - final hardware and software revision

Source : [eeegadgets.blogspot.be](http://eeegadgets.blogspot.be/2009/07/usb-mail-notifier-final-revision.html)

Over the past few weeks I've refined the design of my LED message notifier device that has been the topic of my last few articles. For those of you who aren't familiar with how it works or what is meant: the notifier device inquestion is capable of lighting up a multi-color LED in the corresponding color when/if messages are received. It indicates several types of messages: instant messages received via Pidgin (green LED/purple LED), emails and RSS/Atom feeds received via Mozilla Thunderbird (red LED), and it also informs about new tweets on my Twitter account (turquoise LED).

Thanks to the help of forum.eeeuser.com member justblair (from [justblair.co.uk](http://www.justblair.co.uk/) / [ayetea.com](http://www.ayetea.com/)) who was kind enough to donate all necessary parts for making a prototype, I am now using a USB notifier dongle based on the ATtiny45 microcontroller, running firmware written by Dave Hillier (from Linden Labs / [Dave's Blog](http://davehillier.wordpress.com/2009/06/29/mail-notifier-clones/)) - who built a notifier too (Dave in turn says he got his idea from the blog [www.j4mie.org](http://www.j4mie.org/2008/02/15/how-to-make-a-physical-gmail-notifier/), so its fair to say that this is really a kind of some pass-on open-source project).  
In fact this firmware from Dave implements a free virtual hardware USB driver for AVR microcontrollers called [V-USB](http://www.obdev.at/products/vusb/index-de.html) (based on libusb which is available for all major operating systems incl. Win32 and MacOS and, of course, linux too) and works by emulating some sort of generic "Human Interface Device", which is controlled by a small command line tool called "set-led", written in C (also courtesy of Dave Hillier!), which in turn is called by my "dBird Notifier" scripts as appropriately - which is when new messages do arrive.

For this purpose I've rewritten the scripts to support the new USB hardware and have released a new version "dBird-notify-usb-1.5" which can be found [here at its sourceforge page](http://sourceforge.net/projects/dbirdnotifier/) for download. To install it, just extract the .tar.gz archive into your home folder, navigate to the newly created subfolder /LEDnotifier", run "sudo ./install.sh" and edit the file "config.conf" to fit your needs (more instructions can be found in the file HowTo.txt).  

  
So far for the software part...

The hardware has been further developed too and has become significantly smaller thanks to omitting the now useless USB-\>serial adapter circuit, through consequent use of the Attiny45 in SOIC package and all SMD 0805 parts, and by etching an own PCB for the purpose. Only thing that is still the same compared to my initial design of a serial device are the 5mm common cathode rgb LED, and the USB plug.

I've found a very nice light diffuser in form of a tiny keychain lavalamp (filled with viscous liquid and some glitter stuff) which I managed to fit to my notifier and which, although just "a little bit" flashy, looks mighty cool (in my opinion at least).

The final PCB layout Blair and I designed:  
[![](https://framabag.org/camo/b44dc3faaeee01cf3ebf4a6195bc51443484945a/687474703a2f2f342e62702e626c6f6773706f742e636f6d2f5f496b38504f536f47444e592f536c696433584630686f492f4141414141414141414a552f69776643566758336641412f733230302f626c616972504342322e6a7067/)](http://4.bp.blogspot.com/_Ik8POSoGDNY/Slid3XF0hoI/AAAAAAAAAJU/iwfCVgX3fAA/s1600-h/blairPCB2.jpg)

A few pics of the hardware building process (from left to right: partially assembled unit, etched PCB, cardboard prototype made using through-hole parts):  
[![](https://framabag.org/camo/668013e131d66fe016363daf2e54fddaf99e5102/687474703a2f2f332e62702e626c6f6773706f742e636f6d2f5f496b38504f536f47444e592f536c6962785167485a30492f4141414141414141414a4d2f4f695547352d59476433382f733230302f494d475f323237352e4a5047/)](http://3.bp.blogspot.com/_Ik8POSoGDNY/SlibxQgHZ0I/AAAAAAAAAJM/OiUG5-YGd38/s1600-h/IMG_2275.JPG)  
[![](https://framabag.org/camo/faca0edc5aa438cca865802ddd3b42c1dbf1d4dd/687474703a2f2f322e62702e626c6f6773706f742e636f6d2f5f496b38504f536f47444e592f536c6962777867387257492f4141414141414141414a452f494733637a374c624832342f733230302f494d475f323237362e4a5047/)](http://2.bp.blogspot.com/_Ik8POSoGDNY/Slibwxg8rWI/AAAAAAAAAJE/IG3cz7LbH24/s1600-h/IMG_2276.JPG)  
[![](https://framabag.org/camo/a016d055d99ce7dce9248c5437a1885ec8b40764/687474703a2f2f342e62702e626c6f6773706f742e636f6d2f5f496b38504f536f47444e592f536c69627776456e6f45492f41414141414141414149382f546c4f6a753156756f32732f733230302f494d475f323235352e4a5047/)](http://4.bp.blogspot.com/_Ik8POSoGDNY/SlibwvEnoEI/AAAAAAAAAI8/TlOju1Vuo2s/s1600-h/IMG_2255.JPG)

Here you can see how the final external USB notifier (and attached lava lamp) look like:  
[![](https://framabag.org/camo/0ca12bcf421055679a803c8ed31f18464b725323/687474703a2f2f312e62702e626c6f6773706f742e636f6d2f5f496b38504f536f47444e592f536b734a48434d7a3641492f41414141414141414149302f65563274395156714e37382f733332302f494d475f323237332e4a5047/)](http://1.bp.blogspot.com/_Ik8POSoGDNY/SksJHCMz6AI/AAAAAAAAAI0/eV2t9QVqN78/s1600-h/IMG_2273.JPG)

If you want someting like this but feel not skilled enough with the soldering iron, or simply don't have the time for building one yourself, you can contact me for a pre-assembled board (fully functional), or if you like to solder things yourself you can contact me for a DIY kit consisting of a PCB with pre-soldered and programmed microcontroller, and solder the SMD resistors and diodes, LED and usb plug by yourself - I've still got a few PCBs and attinys left over... ;)

By the way: firmware and source-code of Dave Hillier's AVR-USB-LED software as well as the PCB layout and wiring schematic can be found in the subfolders "/AVR-USB-LED" and "/hardware" of dBird-notify-usb-1.5.tar.gz, which can be downloaded from my sourceforge project page  
[http://sourceforge.net/projects/dbirdnotifier/files](http://sourceforge.net/projects/dbirdnotifier/).  
[![Support the dBird notifier Project over at Sourceforge.net - donate now!](https://framabag.org/camo/17a09ccf0f75107fe8c37b5a7b10eef7f15ab54f/687474703a2f2f696d616765732e736f75726365666f7267652e6e65742f696d616765732f70726f6a6563742d737570706f72742e6a7067/)](http://sourceforge.net/donate/index.php?group_id=264156)  
Support the dBird notifier Project over at Sourceforge.net -  
donate now by clicking the button above.  

EDIT:  
As it turns out people do like this gadget! In the meantime Dave Hillier has obviously been impressed with the lavalamp I added, and has written a [short report](http://davehillier.wordpress.com/2009/06/29/mail-notifier-clones/) about it on his blog, as well as JustBlair from justblair.co.uk - who has [built a notifier device too](http://www.justblair.co.uk/the-attiny45-usb-led-e-mail-twitter-and-pidgin-notifier.html) - and JustBlair even managed to fit it inside his eeePC 901, despite him using the through-hole DIP variety of the attiny45! To accomplish this he omitted the PCB alltogether, and decided to wire up the chip and resistors "dead bug" style, which enabled him to hide the circuit in the base of his netbook, while the LED itself sits on the top left corner of his LCD bezel, where it is apparently very visible - even from across the room. He admits he has already become addicted to reading email as soon as it arrives, due to his new "netbook-notifier". :)
