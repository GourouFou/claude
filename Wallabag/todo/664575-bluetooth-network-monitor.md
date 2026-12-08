---
title: "Bluetooth Network Monitor"
url: "http://hackaday.com/2013/01/11/bluetooth-network-monitor/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29"
domain: "hackaday.com"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 0
wallabag_id: 664575
status: unread
tags: []
---

# Bluetooth Network Monitor

Source : [hackaday.com](http://hackaday.com/2013/01/11/bluetooth-network-monitor/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29)

[![Bluetooth Network Monitor](http://hackadaycom.files.wordpress.com/2013/01/netmonitor.jpg?w=800&h=600)](http://hackaday.com/?attachment_id=92890)

\[Zak\] wanted to keep tabs on his network connection without needing to log into his router. Since his router was a PC running Debian Linux, he rigged up a [Bluetooth Network Monitor](http://blog.zakkemble.co.uk/bluetooth-net-monitor/ "Bluetooth Network Monitor") to display the information.

The monitor is based on a ATMega328P that reads data from a Bluetooth serial connection and displays it on the TFT screen. It uses a low cost Bluetooth module to receive data from a router. A shell script fetches the data and formats it into a string that can be sent over the Bluetooth link.

A USB connection with a desktop computer is used to power the device, but \[Zak\] also added USB support using [V-USB](http://www.obdev.at/products/vusb/index.html "V-USB"). He plans to use it to get data from the desktop. For example, he could display CPU load and temperature data.

Overall, this is a nice project for fetching data wirelessly and displaying it on your desk. \[Zak\] has provided the code and Eagle files with his write up for anyone interested in building their own.
