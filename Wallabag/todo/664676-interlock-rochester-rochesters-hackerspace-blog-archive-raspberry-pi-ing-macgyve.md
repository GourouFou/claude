---
title: "Interlock Rochester | Rochester's Hackerspace » Blog Archive » Raspberry Pi-ing, MacGyver Style"
url: "http://interlockroc.org/2012/12/06/raspberry-pi-macgyver/"
domain: "interlockroc.org"
created_at: "2017-05-23T02:18:32+0200"
updated_at: "2017-05-23T02:18:32+0200"
language: ""
reading_time: 5
wallabag_id: 664676
status: unread
tags: []
---

# Interlock Rochester | Rochester's Hackerspace » Blog Archive » Raspberry Pi-ing, MacGyver Style

Source : [interlockroc.org](http://interlockroc.org/2012/12/06/raspberry-pi-macgyver/)

Ok, so there’s no duct tape, toothpicks, or bubble gum involved, but I thought it’d be helpful to document a handy way to tinker with your [Raspberry Pi](http://www.raspberrypi.org/), even when you’re almost completely lacking in the required external paraphernalia.

[![Raspberry Pi Workshop](https://framabag.org/camo/a943b134c0f1845a014014a379304e11d507f83d/687474703a2f2f6661726d392e737461746963666c69636b722e636f6d2f383438332f383232373538393330325f356637633938663531375f7a2e6a7067/)](http://www.flickr.com/photos/bert_m_b/8227589302/ "Raspberry Pi Workshop by bert_m_b, on Flickr")

We recently had [Rob Bishop](https://twitter.com/Rob_Bishop) from the Raspberry Pi foundation stop by Interlock and give a workshop for a couple of hours, and as we scrambled to prepare — attempting to pull together 20 hdmi monitors, 20 usb keyboards, 20 power supplies, et cetera — I kept thinking that it’d be nice to be able to play around with a Pi even if you’ve arrived unprepared for such an event. So what follows is “how to fiddle with the Pi GUI with just your laptop, an ethernet cable, and a micro USB cable”. We’re going to start with a freshly imaged SD card, hook it up to a Mac or Ubuntu laptop through their internet sharing capabilities, and use VNC to share the GUI over the network.

[![IMG_4611.jpg](https://framabag.org/camo/728b963cd67172186e18af1ee852c46a530b96d3/687474703a2f2f6661726d392e737461746963666c69636b722e636f6d2f383230392f383234383639383537325f326630636163323731635f7a2e6a7067/)](http://www.flickr.com/photos/bert_m_b/8248698572/ "IMG_4611.jpg by bert_m_b, on Flickr")

### Getting Started

The first step we’ll gloss over is copying a fresh Raspbian image onto an SD card. This is covered in great detail at [the embedded Linux wiki](http://elinux.org/RPi_Easy_SD_Card_Setup), where they have plenty of information on setting up the Raspberry Pi. Go there, follow along, and insert your newly imaged card into your Pi.

### Internet Sharing

Next, we’re going to prep our laptop to share its internet connection with the Pi. I know nothing about Windows, but on Ubuntu and Mac OSX, there are easy ways to share your wifi connection with any computers that are hooked up to your ethernet port. We’ll take these one OS at a time:

[![Screen shot 2012-12-05 at 4.25.15 PM](https://framabag.org/camo/47554eb7a97d07d16c030a2f1672cbfeb5127f8d/687474703a2f2f6661726d392e737461746963666c69636b722e636f6d2f383437382f383234373437313339355f373735323231666562615f7a2e6a7067/)](http://www.flickr.com/photos/bert_m_b/8247471395/ "Screen shot 2012-12-05 at 4.25.15 PM by bert_m_b, on Flickr")

Assuming your Mac is connected to a wireless access point, open up the “Sharing” control panel in System Preferences. Click on the “Internet Sharing” option, which is probably grayed out at this point. Choose “Ethernet” as the port you’ll share your internet connection out of, and then turn on Internet Sharing by clicking its checkbox, which should now be clickable. Done.

[![Screenshot - 12052012 - 07:15:23 PM](https://framabag.org/camo/4ee62fa475076c3d92ae1b815656a9731ae700a2/687474703a2f2f6661726d392e737461746963666c69636b722e636f6d2f383139372f383234383832323936365f316561653062316134385f6f2e706e67/)](http://www.flickr.com/photos/bert_m_b/8248822966/ "Screenshot - 12052012 - 07:15:23 PM by bert_m_b, on Flickr")

This step is equally easy on Ubuntu (and its variants… I use Xubuntu). Open up the “Network Connections” system preferences. You’ll see something like the above screenshot. Click the big “+ Add” button.

[![Screenshot - 12052012 - 07:16:31 PM](https://framabag.org/camo/5402e2401a2bc7dc529458529d021aceedccef80/687474703a2f2f6661726d392e737461746963666c69636b722e636f6d2f383333392f383234383832323933325f386437326339653630385f6f2e706e67/)](http://www.flickr.com/photos/bert_m_b/8248822932/ "Screenshot - 12052012 - 07:16:31 PM by bert_m_b, on Flickr")

You’ll be confronted with something like the above. Name this new connection something logical. “Connection Sharing” works for my brain. Click over to the “IPv4” tab and select “Shared to other computers” from the “method” dropdown. Some people have reported problems with IPv6 at this point, so click over to that tab and select “Ignore” in the same dropdown. Save the connection. Carry on.

### Plugging In

Now we should be back on the same page for both OSes. Find the shortest ethernet cable you can and plug your Pi into your laptop’s ethernet port. Nothing should happen. Plug the USB cable into your laptop, and then into the micro USB port on the Pi. Before doing so, reflect upon the fact that **the Pi foundation does not recommend you power your Pi off of a computer’s USB port**. Your computer might not be able to supply enough power, and/or might burst into flames. I’ve not had any such problems, but if your Pi is acting flaky, or if you’re planning on plugging any USB peripherals into the Pi, you may want to sacrifice MacGyver points and portability in favor of a wall outlet.

### Sleuthing IPs

Ok. We’re plugged in with internet tubes and power. Your Pi should be booting up and making happy blinkies on its status LEDs. After a short while, it’s safe to assume that it has fully booted and grabbed an IP address from your laptop. Hooray! Open up a terminal and perform the following incantations to find out what address it was assigned.

[![Screen shot 2012-12-05 at 6.12.15 PM](https://framabag.org/camo/ebe4ebc3b53a8d1eff0a36ffd3aef0d5f7b25582/687474703a2f2f6661726d392e737461746963666c69636b722e636f6d2f383334392f383234373630393332375f323266373861333337355f6f2e706e67/)](http://www.flickr.com/photos/bert_m_b/8247609327/ "Screen shot 2012-12-05 at 6.12.15 PM by bert_m_b, on Flickr")

On the Mac, `cat /private/var/db/dhcpd_leases` should pop up a block of text with the desired info. Above, we got an address of 192.168.2.2. That’s probably pretty standard.

[![Screenshot - 12052012 - 07:23:02 PM](https://framabag.org/camo/29e4218bd27886a545fe1c7607ac53858d82682c/687474703a2f2f6661726d392e737461746963666c69636b722e636f6d2f383036392f383234373735353630335f633533616663383536315f6f2e706e67/)](http://www.flickr.com/photos/bert_m_b/8247755603/ "Screenshot - 12052012 - 07:23:02 PM by bert_m_b, on Flickr")

On Ubuntu Linux, `cat /var/lib/misc/dnsmasq.leases` will get you the same info. In this case, our IP is 10.42.0.26.

### SSH, and Setting Up a VNC Server

Just a few more steps. We need to SSH into the Pi. That is, we need to connect to a command shell on the Pi so we can install a few things to get our display up and running.

`ssh pi@x.x.x.x`

Substitute the IP you found previously for all the x.x.x.x mayhem at the end there. It should connect and ask you for the default password, which is “raspberry”. Now install the vnc server. This is what will transmit the desktop environment to your laptop:

`apt-get install tightvncserver`

Run the VNC server once, and it will ask you to set a password:

`vncserver`

Set and remember a password when it prompts you. I just used “raspberry” again. I’m creative like that. Now we’ll run the VNC server for real:

`vncserver :1`

The “:1” is the display number. This is necessary because you could serve multiple virtual displays off of one computer. But lets not get ahead of ourselves.

### Installing a VNC Client

We’re now ready to install the VNC client on our laptop and connect to the Pi’s GUI. [Chicken of the VNC](http://sourceforge.net/projects/cotvnc/) is a popular Mac client. Download and install that as per normal. On Ubuntu, [Vinagre](http://projects.gnome.org/vinagre/) is probably the most popular client. `apt-get install vinagre` should get it installed without a problem.

[![Screen shot 2012-12-05 at 4.52.36 PM](https://framabag.org/camo/e11bc16142691aeda7de018ad4489ee16c42e98e/687474703a2f2f6661726d392e737461746963666c69636b722e636f6d2f383036352f383234383533393736305f333363396231363432625f6f2e706e67/)](http://www.flickr.com/photos/bert_m_b/8248539760/ "Screen shot 2012-12-05 at 4.52.36 PM by bert_m_b, on Flickr")

Almost there. Above is the Chicken of the VNC connection dialog. Fill in the IP address you found previously, and the “1” display number and password. Click connect and you should be up and running! On Ubuntu, the command `vinagre x.x.x.x:1` will do the same thing. Yay! You’re done. Celebrate your hard work and dedication while admiring your glorious accomplishment:

[![IMG_4617.jpg](https://framabag.org/camo/1555ff9baa563ba7b2cfc6a8dcd35edd002450c8/687474703a2f2f6661726d392e737461746963666c69636b722e636f6d2f383230382f383234383730313133385f303738653538613062655f7a2e6a7067/)](http://www.flickr.com/photos/bert_m_b/8248701138/ "IMG_4617.jpg by bert_m_b, on Flickr")

### Extra Credit

Fellow Interlock member [BleuLlama](http://geodesicsphere.blogspot.com) suggested a way to make this process a bit easier the second time around. Rather than hunting down the Pi’s IP address (which is admittedly not very difficult to do), we can use Apple’s Bonjour protocol (aka ZeroConf) to have the Pi announce itself to the network. I found a good writeup on how to do this, plus how to get the VNC server to start automatically on boot. Check it out [at Pat Galea’s blog](http://4dc5.com/2012/06/12/setting-up-vnc-on-raspberry-pi-for-mac-access/). You can ignore the part about installing Netatalk unless you care about Mac file sharing.

When you’re done with your extra credit, you’ll have a Pi that you can plug into your ethernet and USB ports, wait a minute or two, and it’ll pop up automatically in Chicken of the VNC or Vinagre (or any Bonjour enabled VNC client, of course).

from [interlockroc](http://www.interlockroc.org/author/interlockroc/ "Posts by interlockroc") on December 6th, 2012![Comments](https://framabag.org/camo/880c8548d514d933bd1495da0745b7042788880e/687474703a2f2f7777772e696e7465726c6f636b726f632e6f72672f77702d636f6e74656e742f75706c6f6164732f323031302f31302f636f6d6d656e742e676966/)[20 Comments](http://www.interlockroc.org/2012/12/06/raspberry-pi-macgyver/#comments)
