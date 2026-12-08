---
title: "LED Matrix Link: Prototype"
url: "http://www.mobilewill.us/2013/03/led-matrix-link-prototype.html"
domain: "www.mobilewill.us"
created_at: "2017-05-23T02:18:10+0200"
updated_at: "2017-05-23T02:18:23+0200"
language: ""
reading_time: 2
wallabag_id: 664475
status: unread
tags: []
---

# LED Matrix Link: Prototype

Source : [www.mobilewill.us](http://www.mobilewill.us/2013/03/led-matrix-link-prototype.html)

**Update:** I have listed the LED Matrix Link on Tindie as a fundraiser to get this started. You can support it here: <https://www.tindie.com/shops/FriedCircuits/led-matrix-link/>

This prototype stems from another project\product to be that I haven't posted about except for this sneak peak: [Project Sneak Peak](http://www.mobilewill.us/2012/10/new-project-sneak-peek.html). I noticed that most LED Matrix drivers on the market use shift registers to give a microcontroller the ability to control more LEDs than would be possible. Last year I came across the [MAX7219](http://www.maximintegrated.com/datasheet/index.mvp/id/1339) from Maxim Integrated. This cool little IC does all the work for you to drive a LED Matrix or LED Segment display. It uses a variation of the SPI protocol and can be daisy chained.  The other cool feature is you only need 1 resistor to set the max current and therefore the brightness. The best part is there is an Arduino library already.

|                                                                                                                                                                                                                                                                                                                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [![MAX7218CWG.jpg](https://framabag.org/camo/3a197cbc335c4db6e556a8227aee14588426db5c/687474703a2f2f322e62702e626c6f6773706f742e636f6d2f2d364f777943784e664172512f55555937396f73695936492f4141414141414141506f632f4d6f413333716d2d7334672f733430302f4d4158373231384357472e6a7067/)](http://2.bp.blogspot.com/-6OwyCxNfArQ/UUY79osiY6I/AAAAAAAAPoc/MoA33qm-s4g/s1600/MAX7218CWG.jpg) |
| MAX7219 LED Driver from Maxim Integrated                                                                                                                                                                                                                                                                                                                                            |

  
  
Since I have been playing with this IC and getting to know it I decided to make a carrier board that fits on the back of a 3mm (each LED size) LED Matrix. As seen below, the left is the input side and the right is the output side. The Arduino library lets you daisy chain 8 of these together. If you want more, then you just use a separate set of pins and another instance of the library. I think there is a way to get more than 8 in a row but you might need a buffer or something.

|                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [![LEDMatrixLink_Unsoldered.jpg](https://framabag.org/camo/7ee93a7b69a80e43dd1e8f1ea6a7e6deedc8a2c6/687474703a2f2f312e62702e626c6f6773706f742e636f6d2f2d75494672326a47647753632f55555939745f35614155492f4141414141414141506f6b2f5a7841496d464143506d732f733634302f4c45444d61747269784c696e6b5f556e736f6c64657265642e6a7067/)](http://1.bp.blogspot.com/-uIFr2jGdwSc/UUY9t_5aAUI/AAAAAAAAPok/ZxAImFACPms/s1600/LEDMatrixLink_Unsoldered.jpg) |
| LED Matrix Link unassembled                                                                                                                                                                                                                                                                                                                                                                                                                 |

  
I have a few things to tweak in the design, but I plan on listing these on Tindie if anyone would like to buy them. Depending on the price I can get on the MAX7219 will determine if I need to do a fundraiser or not. They are rather a pricey IC but I would like to get them as cheap as possible as most people will need more than 1.

|                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [![LEDMatrixLink_TwoAssembled.jpg](https://framabag.org/camo/a13b6b7ab899157375d50b5eb3c40efb5125f375/687474703a2f2f332e62702e626c6f6773706f742e636f6d2f2d435a4650462d7643376e342f55555a47776a72527349492f4141414141414141506f732f36483974506f6546374e732f733634302f4c45444d61747269784c696e6b5f54776f417373656d626c65642e6a7067/)](http://3.bp.blogspot.com/-CZFPF-vC7n4/UUZGwjrRsII/AAAAAAAAPos/6H9tPoeF7Ns/s1600/LEDMatrixLink_TwoAssembled.jpg) |
| Two LED Matrix Link together                                                                                                                                                                                                                                                                                                                                                                                                                        |

|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [![LEDMatrixLink_TwoAssembled_Breadboard.jp](https://framabag.org/camo/4861768dc95876cc7dd4a0b59d2d8fa5e1a2bc15/687474703a2f2f312e62702e626c6f6773706f742e636f6d2f2d437a4862654b48546676772f55555a4a56465654506b492f4141414141414141506f302f523376387632446a7245382f733634302f4c45444d61747269784c696e6b5f54776f417373656d626c65645f4272656164626f6172642e6a7067/)](http://1.bp.blogspot.com/-CzHbeKHTfvw/UUZJVFVTPkI/AAAAAAAAPo0/R3v8v2DjrE8/s1600/LEDMatrixLink_TwoAssembled_Breadboard.jpg) |
| LED Link Matrix Breadboard                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

  
With the EXT_DIN right angle header (included) you can use this on a breadboard if needed. Otherwise I am working on a microcontroller link.  It is the same size and has a Atmega328p. All you have to do  is attach it to the EXT_DIN connector. This is great for permanent installation and you don't have to tie up your UNO or other microcontroller. It makes a nice fit for ease of use with the pre-programmed sample sketch.

One of my uses for this is I want to setup 8 of them to display messages during the reception for my upcoming May wedding. Maybe give the ability for guests to send messages to it!
