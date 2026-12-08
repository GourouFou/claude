---
title: "AVR math optimization"
url: "http://www.engblaze.com/avr-math-optimization/"
domain: "www.engblaze.com"
created_at: "2017-05-23T02:18:26+0200"
updated_at: "2017-05-23T02:18:26+0200"
language: ""
reading_time: 0
wallabag_id: 664614
status: unread
tags: []
---

# AVR math optimization

Source : [www.engblaze.com](http://www.engblaze.com/avr-math-optimization/)

[![](https://framabag.org/camo/b46c0f9b64f3087cca63c61e66c5885add613075/687474703a2f2f7777772e656e67626c617a652e636f6d2f77702f77702d636f6e74656e742f75706c6f6164732f46756c6c73637265656e2d636170747572652d373136323031322d3131323135312d504d2e6a7067/ "Fullscreen capture 7162012 112151 PM")](https://framabag.org/camo/b46c0f9b64f3087cca63c61e66c5885add613075/687474703a2f2f7777772e656e67626c617a652e636f6d2f77702f77702d636f6e74656e742f75706c6f6164732f46756c6c73637265656e2d636170747572652d373136323031322d3131323135312d504d2e6a7067/)

Following up on our previous post on understanding [floating point math and speed of operations](http://www.engblaze.com/faster-code-fridays-understand-division-and-speed-of-operations/ "Faster code Fridays: Understand division and speed of operations") on 8-bit AVRs, we ran across an excellent article today on [Arduino math optimization](http://bleaklow.com/2012/06/20/sensor_smoothing_and_optimised_maths_on_the_arduino.html "Sensor smoothing and optimised maths on the Arduino"). Alan walks through his implementation of an exponential moving average algorithm. An exponential moving average normally requires floating point arithmetic, but due to the lack of native support on 8-bit AVRs, Alan worked out a way to do it with fixed point math.

After some experimentation, he was able to get his version running quite a bit faster than the floating point version, and offers a detailed writeup and tips along the way. Just as we found in our brief testing, the easiest AVR math optimization is to avoid division, since these processors don’t have a native divide instruction. If you’re looking to squeeze every last drop of performance out of your 8-bit chip and can’t (or won’t) upgrade to something more powerful, check this out for some good ideas.

*Link: [Sensor smoothing and optimised maths on the arduino](http://bleaklow.com/2012/06/20/sensor_smoothing_and_optimised_maths_on_the_arduino.html "Sensor smoothing and optimised maths on the Arduino")*

*Original source: [Hackaday](http://hackaday.com/2012/07/15/a-detailed-explanation-on-speeding-up-avr-division/ "Hackaday - Speeding up AVR division")*
