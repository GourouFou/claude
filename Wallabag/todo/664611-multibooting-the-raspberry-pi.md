---
title: "Multibooting the Raspberry Pi"
url: "http://hackaday.com/2013/02/24/multibooting-the-raspberry-pi/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29"
domain: "hackaday.com"
created_at: "2017-05-23T02:18:26+0200"
updated_at: "2017-05-23T02:18:26+0200"
language: ""
reading_time: 0
wallabag_id: 664611
status: unread
tags: []
---

# Multibooting the Raspberry Pi

Source : [hackaday.com](http://hackaday.com/2013/02/24/multibooting-the-raspberry-pi/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29)

![berryboot](https://framabag.org/camo/04df1a9f919ed7f9c5c3877da7923d6487f8dd3a/687474703a2f2f6861636b61646179636f6d2e66696c65732e776f726470726573732e636f6d2f323031332f30322f6265727279626f6f742e706e673f773d383030/)

Those of us have been dual booting Linux, Windows, and OS X operating systems for a while will be familiar with bootloaders such as GRUB and its ilk. Surprisingly, though, we haven’t seen a bootloader for the most popular computer of the last year – the Raspberry Pi. It makes sense to have a bootloader for the Raspberry Pi; with dozens of different distributions from Raspbian, Occidentalis, and a bunch of  more esoteric distros, we’re surprised we’re only [just now seeing a proper bootloader](http://www.berryterminal.com/doku.php/berryboot) for the Raspi.

Berryboot is extremely simple to install – just copy it onto a FAT formatted SD card and you can install multiple OSes on your Raspberry Pi. On booting, Berryboot shows a dialog box of all the installed operating systems, with new ones able to be installed over the internet from a Berryboot menu.

You can grab Berryboot [over on the gits](https://github.com/maxnet/berryboot). Berryboot also works with those [Allwinner A10 single board computers](http://www.allwinnertech.com/en/product/A10.html), but the Hackaday tip line hasn’t seen hide nor hair of those boards.
