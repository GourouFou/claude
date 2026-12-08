---
title: "QArt codes, the better way to put picture in a QR code"
url: "http://hackaday.com/2012/04/13/qart-codes-the-better-way-to-put-picture-in-a-qr-code/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29"
domain: "hackaday.com"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 1
wallabag_id: 664567
status: unread
tags: []
---

# QArt codes, the better way to put picture in a QR code

Source : [hackaday.com](http://hackaday.com/2012/04/13/qart-codes-the-better-way-to-put-picture-in-a-qr-code/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29)

[![](https://framabag.org/camo/27ab85f7ffe7d88cb2e7090afa0d9da9d4506241/687474703a2f2f6861636b61646179636f6d2e66696c65732e776f726470726573732e636f6d2f323031322f30342f7172322e706e673f773d383030/ "QR2")](http://hackadaycom.files.wordpress.com/2012/04/qr2.png)

\[Russ Cox\], current Googler and formerly of Bell Labs, posted an awesome guide to [putting images in a QR code](http://research.swtch.com/qart). Unlike this [terrible attempt](http://hackaday.com/2011/08/11/how-to-put-your-logo-in-a-qr-code/) I wrote last August, \[Russ\]’s method does much more than simply paste an image into a QR code and hope the error correction passes. This new method generates a unique URL to be encoded for each QR code. In other words, the embedded image is actually part of the QR code and not just a copy and paste attempt.

The basis of \[Russ\]’ hack is the ability to change the message contained in a QR code to be made of either ASCII/UTF-8 or decimal numbers coded as binary. By appending an anchor tag (i.e. [`http://swtch.com/pjw/#123456789`](http://swtch.com/pjw/#123456789)`...`) to the URL that will be encoded, \[Russ\] can change a whole bunch of pixels in a QR code to make just about any image.

With a few tricks like building new Reed-Solomon encoded blocks, \[Russ\] can change where in the pixels required by the QR code are placed. This allows for the full-width image of [PJW’s binary likeness](http://spinroot.com/pico/pjw.html#123456789) to be displayed in the QR code.

\[Russ\] put up a [QArt coder](http://research.swtch.com/qr/draw) that allows anyone to put a pixelated image in any QR code. \[Luke Shumaker\] (thanks for sending this in, \[Luke\]) took this tool and put the ‘ol skull ‘n wrenches [inside a QR code](http://research.swtch.com/qr/show/4a7dfbf91f347da2) pointing to hackaday.com. Very nice work from \[Russ\], and puts my work to shame. I’ll go cry in a corner now.
