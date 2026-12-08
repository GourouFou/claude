---
title: "Four Walled Cubicle - LUFA (Formerly MyUSB)"
url: "http://www.fourwalledcubicle.com/LUFA.php"
domain: "www.fourwalledcubicle.com"
created_at: "2017-05-23T02:18:26+0200"
updated_at: "2017-05-23T02:18:26+0200"
language: ""
reading_time: 2
wallabag_id: 664628
status: unread
tags: []
---

# Four Walled Cubicle - LUFA (Formerly MyUSB)

Source : [www.fourwalledcubicle.com](http://www.fourwalledcubicle.com/LUFA.php)

LUFA (Lightweight USB Framework for AVRs, formerly known as MyUSB) is my first foray into the world of USB. It is an open-source complete USB stack for the USB-enabled Atmel AVR8 and (some of the) AVR32 microcontroller series, released under the permissive MIT License (see documentation or project source for full license details). The complete line of Atmel USB AVRs and USB AVR boards are supported by the library, as are any custom user boards, via custom board hardware drivers supplied by the user.

![Official LUFA Logo](https://framabag.org/camo/814df79b8963d1105e9d382de17b9cf37b1311b2/687474703a2f2f7777772e666f757277616c6c656463756269636c652e636f6d2f696d672f4c5546412f4c5546412e706e67/)

The Official LUFA Project Logo, by [Studio Monsoon Photography](http://www.studiomonsoon.com "Studio Monsoon Photography Website")

The library is currently in a stable release, suitable for download and incorporation into user projects for both host and device modes. For information about the project progression, check out [my blog](http://www.fourwalledcubicle.com/blog).

LUFA is written specifically for the free AVR-GCC compiler, and uses several GCC-only extensions to make the library API more streamlined and robust. You can download AVR-GCC for free in a convenient windows package, from the the [Atmel website](http://www.atmel.com/tools/ATMELAVRTOOLCHAINFORWINDOWS.aspx).

Included with the library source are many demonstration applications showing off the use of the library. Currently the library includes the following demonstration applications (most in both Low Level API and Library USB Class Driver variants):

- Android Accessory Host
- Audio In Device
- Audio In Host
- Audio Out Device
- Audio Out Host
- Bulk Vendor Device
- Dual MIDI Device
- Dual Virtual Serial Device
- Generic HID Device
- Generic HID Host
- Joystick Device
- Joystick Host
- Keyboard Device
- Keyboard/Mouse Device
- Keyboard Host
- Keyboard Host/Device Dual Mode
- Mass Storage Device
- Mass Storage/Keyboard Device
- Mass Storage Host
- MIDI Device
- MIDI Host
- Mouse Device
- Mouse Host
- Printer Host
- RNDIS (CDC) Ethernet Device
- RNDIS (CDC) Ethernet Host
- Still Image Host
- Virtual Serial Device
- Virtual Serial Host
- Virtual Serial/Mass Storage Device
- Virtual Serial/Mouse Device

LUFA also contains USB bootloaders for the following USB classes:

- CDC Class, AVR109 protocol compatible ([AVRDude](http://www.nongnu.org/avrdude/))
- DFU Class, Atmel DFU protocol compatible ([Atmel FLIP](http://www.atmel.com/tools/FLIP.aspx), [dfu-programmer](http://dfu-programmer.sourceforge.net/))
- HID Class, with an included custom cross-platform loader application
- Printer Class, using the OS's native printer drivers
- Mass Storage Class, using the OS's native USB storage drivers

The following LUFA powered open source projects are also included in the LUFA package:

###### Downloads

- [LUFA 140928](http://www.github.com/abcminiuser/lufa/archive/LUFA-140928.zip) ( [Mirror](http://www.fourwalledcubicle.com/files/LUFA/LUFA-140928.zip), [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-140928-Documentation.zip), [Online Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/140928/html/), [Atmel Studio Extension](http://gallery.atmel.com/Products/Details/96acf4c2-4d70-471b-847b-136568300b8d) )
- [LUFA 140302](http://www.github.com/abcminiuser/lufa/archive/LUFA-140302.zip) ( [Mirror](http://www.fourwalledcubicle.com/files/LUFA/LUFA-140302.zip), [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-140302-Documentation.zip), [Online Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/140302/html/), [Atmel Studio Extension](http://gallery.atmel.com/Products/Details/47bba06f-75f4-4edf-a799-e5b8c4164cea) )
- [LUFA 130901](http://www.github.com/abcminiuser/lufa/archive/LUFA-130901.zip) ( [Mirror](http://www.fourwalledcubicle.com/files/LUFA/LUFA-130901.zip), [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-130901-Documentation.zip), [Online Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/130901/html/), [Atmel Studio Extension](http://gallery.atmel.com/Products/Details/d1057c19-3815-487e-baa7-0001985c6901) )
- [LUFA 130303](http://www.github.com/abcminiuser/lufa/archive/LUFA-130303.zip) ( [Mirror](http://www.fourwalledcubicle.com/files/LUFA/LUFA-130303.zip), [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-130303-Documentation.zip), [Online Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/130303/html/), [Atmel Studio Extension](http://gallery.atmel.com/Products/Details/d17b5661-f03d-497e-b718-04784d4b766a) )
- [LUFA 120730](http://www.github.com/abcminiuser/lufa/archive/LUFA-120730.zip) ( [Mirror](http://www.fourwalledcubicle.com/files/LUFA/LUFA-120730.zip), [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-120730-Documentation.zip), [Online Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/120730/html/) )
- [LUFA 120219](http://www.github.com/abcminiuser/lufa/archive/LUFA-120219.zip) ( [Mirror](http://www.fourwalledcubicle.com/files/LUFA/LUFA-120219.zip), [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-120219-Documentation.zip), [Online Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/120219/html/) )
- [LUFA 111009](http://www.github.com/abcminiuser/lufa/archive/LUFA-111009.zip) ( [Mirror](http://www.fourwalledcubicle.com/files/LUFA/LUFA-111009.zip), [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-111009-Documentation.zip) )
- [LUFA 110528](http://www.github.com/abcminiuser/lufa/archive/LUFA-110528.zip) ( [Mirror](http://www.fourwalledcubicle.com/files/LUFA/LUFA-110528.zip), [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-110528-Documentation.zip) )
- [LUFA 101122](http://www.fourwalledcubicle.com/files/LUFA/LUFA-101122.zip) ( [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-101122-Documentation.zip) )
- [LUFA 100807](http://www.fourwalledcubicle.com/files/LUFA/LUFA-100807.zip) ( [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-100807-Documentation.zip) )
- [LUFA 100513](http://www.fourwalledcubicle.com/files/LUFA/LUFA-100513.zip) ( [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-100513-Documentation.zip) )
- [LUFA 100219](http://www.fourwalledcubicle.com/files/LUFA/LUFA-100219.zip) ( [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-100219-Documentation.zip) )
- [LUFA 091223](http://www.fourwalledcubicle.com/files/LUFA/LUFA-091223.zip) ( [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-091223-Documentation.zip) )
- [LUFA 091122](http://www.fourwalledcubicle.com/files/LUFA/LUFA-091122.zip) ( [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-091122-Documentation.zip) )
- [LUFA 090924](http://www.fourwalledcubicle.com/files/LUFA/LUFA-090924.zip) ( [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-090924-Documentation.zip) )
- [LUFA 090810](http://www.fourwalledcubicle.com/files/LUFA/LUFA-090810.zip) ( [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-090810-Documentation.zip) )
- [LUFA 090605](http://www.fourwalledcubicle.com/files/LUFA/LUFA-090605.zip) ( [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-090605-Documentation.zip) )
- [LUFA 090510](http://www.fourwalledcubicle.com/files/LUFA/LUFA-090510.zip) ( [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-090510-Documentation.zip) )
- [LUFA 090401](http://www.fourwalledcubicle.com/files/LUFA/LUFA-090401.zip) ( [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-090401-Documentation.zip) )
- [LUFA 090209](http://www.fourwalledcubicle.com/files/LUFA/LUFA-090209.zip) ( [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-090209-Documentation.zip) )
- [LUFA 081217](http://www.fourwalledcubicle.com/files/LUFA/LUFA-081217.zip) ( [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/LUFA-081217-Documentation.zip) )
- [MyUSB 1.5.3](http://www.fourwalledcubicle.com/files/LUFA/MyUSB-1.5.3.zip) ( [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/MyUSB-1.5.3-Documentation.zip) )
- [MyUSB 1.5.2](http://www.fourwalledcubicle.com/files/LUFA/MyUSB-1.5.2.zip) ( [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/MyUSB-1.5.2-Documentation.zip) )
- [MyUSB 1.5.1](http://www.fourwalledcubicle.com/files/LUFA/MyUSB-1.5.1.zip) ( [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/MyUSB-1.5.1-Documentation.zip) )
- [MyUSB 1.5.0](http://www.fourwalledcubicle.com/files/LUFA/MyUSB-1.5.0.zip) ( [Prebuilt Docs](http://www.fourwalledcubicle.com/files/LUFA/Doc/MyUSB-1.5.0-Documentation.zip) )
- [MyUSB 1.4.1](http://www.fourwalledcubicle.com/files/LUFA/MyUSB-1.4.1.zip) ( )
- [MyUSB 1.4.0](http://www.fourwalledcubicle.com/files/LUFA/MyUSB-1.4.0.zip) ( )
- [MyUSB 1.3.2](http://www.fourwalledcubicle.com/files/LUFA/MyUSB-1.3.2.zip) ( )
- [MyUSB 1.3.1](http://www.fourwalledcubicle.com/files/LUFA/MyUSB-1.3.1.zip) ( )
- [MyUSB 1.3.0](http://www.fourwalledcubicle.com/files/LUFA/MyUSB-1.3.0.zip) ( )
- [MyUSB 1.3.0](http://www.fourwalledcubicle.com/files/LUFA/MyUSB-1.3.0.zip) ( )
- [MyUSB 1.2.0](http://www.fourwalledcubicle.com/files/LUFA/MyUSB-1.2.0.zip) ( )
- [MyUSB 1.1.0](http://www.fourwalledcubicle.com/files/LUFA/MyUSB-1.1.0.zip) ( )
- [MyUSB 1.0.2](http://www.fourwalledcubicle.com/files/LUFA/MyUSB-1.0.2.zip) ( )
