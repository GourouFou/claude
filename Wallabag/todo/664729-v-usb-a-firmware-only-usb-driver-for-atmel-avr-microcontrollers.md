---
title: "V-USB - A Firmware-Only USB Driver for Atmel AVR Microcontrollers"
url: "http://www.obdev.at/products/vusb/index.html"
domain: "www.obdev.at"
created_at: "2017-05-23T02:18:36+0200"
updated_at: "2017-05-23T02:18:36+0200"
language: ""
reading_time: 0
wallabag_id: 664729
status: unread
tags: []
---

# V-USB - A Firmware-Only USB Driver for Atmel AVR Microcontrollers

Source : [www.obdev.at](http://www.obdev.at/products/vusb/index.html)

- Fully USB 1.1 compliant low-speed device, except handling of communication errors and electrical specifications.
- [Example projects](https://www.obdev.at/products/vusb/projects.html) demonstrate device and host driver implementations on Linux, Mac OS X and Windows.
- Supports multiple endpoints: one control endpoint, two interrupt/bulk-in endpoints and up to 7 interrupt/bulk-out endpoints. (Note that the USB specification forbids bulk endpoints for low speed devices, but V-USB supports them to some degree.)
- Transfer sizes up to 254 bytes by default, more as configuration option.
- Comes with freely usable USB identifiers (Vendor-ID and Product-ID pairs).

&nbsp;

- Runs on any AVR microcontroller with at least 2 kB of Flash memory, 128 bytes RAM and a clock rate of at least 12 MHz.
- No UART, timer, input capture unit or other special hardware is required (except one edge triggered interrupt).
- Can be clocked with 12 MHz, 15 MHz, 16 MHz 18 MHz or 20 MHz crystal or from a 12.8 MHz or 16.5 MHz internal RC oscillator.
- High level functionality is written in C and is well commented.
- Only about 1150 to 1400 bytes code size.
- You can choose the License: Open Source or commercial. Click [here](https://www.obdev.at/products/vusb/license.html) for details.
