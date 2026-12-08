---
title: "Cheap as chips Arduino Ethernet shield"
url: "http://hackaday.com/2012/07/10/cheap-as-chips-arduino-ethernet-shield/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29"
domain: "hackaday.com"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 0
wallabag_id: 664562
status: unread
tags: []
---

# Cheap as chips Arduino Ethernet shield

Source : [hackaday.com](http://hackaday.com/2012/07/10/cheap-as-chips-arduino-ethernet-shield/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29)

![](https://framabag.org/camo/9320d70b38aec02721695bcb05f8c7ec0a0d0afe/687474703a2f2f6861636b61646179636f6d2e66696c65732e776f726470726573732e636f6d2f323031322f30372f656e65742e6a70673f773d383030/ "enet")

It’s no secret that Ethernet shields for the Arduino are a little expensive. With the official Ethernet shield selling for about \$50 and other options not much cheaper, there’s a lot of room for improvement for Arduinofied Ethernet. \[Boris\] over at Open Electronics has a solution to this problem: [his Ethercard](http://www.open-electronics.org/low-cost-ethernet-shield-with-enc28j60/) powered by a \$3 Ethernet controller.

The Ethercard uses the [Microchip ENC28J60](http://www.microchip.com/wwwproducts/Devices.aspx?dDocName=en022889), a through-hole Ethernet controller. There isn’t much else on the board apart from an RJ45 jack, caps, resistors, and a cheap buffer chip. This board was designed to be easily produced, and we’re thinking it might be possible to etch this board at home.

There are a few drawbacks to this ENC28J60 Ethernet shield – the official Arduino Ethernet shield has a 10/100 Mbps connection where the Microchip-powered shield is limited to 10 Mbps. Given the reduced cost, ease of assembly, and the fact that it’s pretty hard to saturate a 100Mbps connection with an Arduino this flaw can be easily ignored.

Pretty neat, especially considering how much you can do with an Ethernet connection on your Arduino. Files and code [available in the git](https://github.com/jcw/ethercard).
