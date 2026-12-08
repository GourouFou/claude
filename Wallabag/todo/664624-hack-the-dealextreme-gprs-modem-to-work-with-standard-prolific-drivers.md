---
title: "Hack the DealExtreme GPRS modem to work with standard Prolific drivers"
url: "http://www.brodyradford.com/2011/01/hacking-the-dealextreme-gprs-modem/"
domain: "www.brodyradford.com"
created_at: "2017-05-23T02:18:26+0200"
updated_at: "2017-05-23T02:18:26+0200"
language: ""
reading_time: 2
wallabag_id: 664624
status: unread
tags: []
---

# Hack the DealExtreme GPRS modem to work with standard Prolific drivers

Source : [www.brodyradford.com](http://www.brodyradford.com/2011/01/hacking-the-dealextreme-gprs-modem/)

## Hack the DealExtreme GPRS modem to work with standard Prolific drivers

DealExtreme sells a [USB GPRS modem](http://www.dealextreme.com/p/usb-tri-band-gprs-modem-cell-phone-radio-gsm-900-1800-1900mhz-12057 "USB Tri-band GPRS Modem / Cell Phone Radio (GSM 900/1800/1900Mhz)") for \$25.35… good value. I bought one for my UAV project. It uses the [BenQ M32 GPRS module](http://www.sure-electronics.net/rf,audio/GP-GC006-pdf.pdf) (pdf) and Prolific [PL-2303 USB-TTL UART bridge](http://www.brodyradford.com/wp-content/uploads/2011/01/pl-2303.pdf) (pdf).

Too bad the device’s PL-2303 USB\<-\>UART bridge has a custom PID (0609, instead of the factory-default 2303; the VID 067B is unchanged), and the supplied software and documentation that work with it aren’t much use. To be useful I need direct access to the device.

I tried [modifying the driver,](http://sites.google.com/site/klaasdc/modify-pl2303-pid-vid) but Windows (7, x86) returned an error to the effect that it wasn’t going to work on my system. But there’s always another way, so… out with the toolkit. The device has an EEPROM which stores custom settings for the PL-2303, so disconnecting it would solve my problem, with the added benefit that if I reinstall Windows or plug the device into another machine it will work with standard drivers.

**Hacking the GPRS modem**

**Time:** 5 minutes  
**Tools:**

- Small Philips screwdriver
- Soldering iron
- Solder
- A sharp pick or tweezers
- Optional: solder wick to remove any stubborn solder

1.  Toss out the supplied user guide and CD.
2.  Open the case (three small Philips screws).
3.  Locate the PL-2303’s external 24C02 EEPROM:  
    [![24C02 lives here](https://framabag.org/camo/d5f2b0be3ae3b662df49e04e3a3b51ad10bc0de9/687474703a2f2f7777772e62726f6479726164666f72642e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031312f30312f494d475f333432322d322e6a7067/ "24C02 lives here")](https://framabag.org/camo/d5f2b0be3ae3b662df49e04e3a3b51ad10bc0de9/687474703a2f2f7777772e62726f6479726164666f72642e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031312f30312f494d475f333432322d322e6a7067/)
4.  De-solder pin 5, shown below. I added a little solder for heat transfer, and pulled the leg up with tweezers.  
    [![Lift this pin on the 24C02](https://framabag.org/camo/53d049f01390e5c071b6f0bca0d85826142d9f6d/687474703a2f2f7777772e62726f6479726164666f72642e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031312f30312f494d475f33343138312d31303234783539352e6a7067/ "Lift this pin on the 24C02")](http://www.brodyradford.com/wp-content/uploads/2011/01/IMG_34181.jpg)
5.  Download and install the PL-2303 driver from [Prolific](http://www.prolific.com.tw/eng/downloads.asp?id=31 "Prolific").
6.  Plug in the device, wait for drivers to install.
7.  Open a terminal program with the new COM port (check device manager mangler if your terminal doesn’t detect it) at 115200bps (Update: supposedly the module has autobaud rate detection from 1200 — 115200bps, so others may also work… I can’t remember a specific reason for using 115200, so just try what suits) with other settings left to their defaults.
8.  Start typing AT commands to send SMS messages etc. Look [here](http://www.portech.com.tw/data/BenQ%20M23%20AT.pdf) (PDF) for the command set.

**Connecting to a microcontroller**

To do this you’ll need to isolate/disable the PL-2303. Here are some ideas:

- Remove the chip and solder to the TX and RX pads. Careful not to tear up the pads (flood each side with solder and lift, mop up with wick). This is the easiest in terms of soldering, but you can’t go back to USB so easily.
- Lift the TXD pin (1) and solder wire to the pad. Solder directly to the RX pin.
- Solder to the TX and RX pins and tie RESET_N to GND to tri-state the TX pin.

Tips

- Don’t forget to connect GND between the two systems!
- The M32 module TX & RX pins appear to be 3.3V logic, and may or may not be 5V tolerant… Be careful! If your microcontroller has 5V I/O, you’ll need to run it at 3.3V or convert logic levels.

VID 067B and VID 067B and PID 2303PID 2303
