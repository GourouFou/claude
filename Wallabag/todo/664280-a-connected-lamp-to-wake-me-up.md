---
title: "A Connected Lamp to Wake Me Up"
url: "http://www.limpkin.fr/index.php?post/2015/08/30/A-Connected-Clock-to-Wake-Me-Up"
domain: "www.limpkin.fr"
created_at: "2017-05-23T02:17:34+0200"
updated_at: "2017-05-23T02:17:34+0200"
language: ""
reading_time: 2
wallabag_id: 664280
status: unread
tags: []
---

# A Connected Lamp to Wake Me Up

Source : [www.limpkin.fr](http://www.limpkin.fr/index.php?post/2015/08/30/A-Connected-Clock-to-Wake-Me-Up)

I've always wanted to play with these 10W RGB LEDs!  

![assembly_4.JPG](https://framabag.org/camo/9469ec53b9dcf36b797101854bd67930ea5cda59/687474703a2f2f7777772e6c696d706b696e2e66722f7075626c69632f6c616d702f2e617373656d626c795f345f6d2e6a7067/ "assembly_4.JPG, août 2015")  

## The Idea

[![lamp.JPG](https://framabag.org/camo/b6dae9f19572688beda9a408427765a01cc76109/687474703a2f2f7777772e6c696d706b696e2e66722f7075626c69632f6c616d702f2e6c616d705f6d2e6a7067/ "lamp.JPG, août 2015")](http://www.limpkin.fr/public/lamp/lamp.JPG "lamp.JPG")  
So for some reason I bought 2 IKEA lamps at a flea market. As IKEA furniture has a long history of being hacker-friendly, I figured they shouldn't be an exception to the rule.  
My plan? Fit a few **10W RGB LEDs** in there together with an **ESP8266** to use the final result as an **alarm clock**.

## The Schematics

[![schem.png](https://framabag.org/camo/fe75d30da5ceaa5fcff876b7a218f05f43060eff/687474703a2f2f7777772e6c696d706b696e2e66722f7075626c69632f6c616d702f2e736368656d5f6d2e6a7067/ "schem.png, août 2015")](http://www.limpkin.fr/public/lamp/schem.png "schem.png")  
When you are dealing with a LED consuming that much current, you can't simply use a series resistor as the latter would need to **dissipate R\*I² in heat**. I'm therefore using a dedicated LED driver that automatically **adjusts the LED voltage** to match a given current. As you can guess, it isn't much different than a standard step-down and just uses a shunt resistor to measure the current flowing through the LED.  
The **A6211** has an adjustable switching frequency set using R2/R3/R4 (to 700KHz in our case) and an EN input meant to be connected to a **PWM signal**. Its datasheet is well made so you can easily find all the information needed to select your passive components values. C13/C14/C15 are here to decrease the current ripple.  
The complete board is 12V powered through P1. A DC/DC is placed on the board (I was lazy) to provide the 5V needed by my [ESP8266 dev board](https://www.tindie.com/products/limpkin/esp8266-wifi-module-breakout/ "ESP8266 Dev Board"). The P3 connector therefore serves as an interface beween the latter and our main PCB.  
P4 is meant as an expansion connector to which will be connected an **accelerometer**. The goal is to hopefully **measure REM sleep cycles** to gradually increase the light at optimal times.  
The great thing in this project is that the **ESP8266 has all the required IOs** for my purpose (PWM outputs, I2C, std IOs).

## The Realization

[![lamp_inside.JPG](https://framabag.org/camo/cb8a8df2b0467c6cea5fe3e52ccece870aa005c2/687474703a2f2f7777772e6c696d706b696e2e66722f7075626c69632f6c616d702f2e6c616d705f696e736964655f6d2e6a7067/ "lamp_inside.JPG, août 2015")](http://www.limpkin.fr/public/lamp/lamp_inside.JPG "lamp_inside.JPG")  
The inside of the lamp is fairly simple, I just needed to remove the socket to make room for my PCB:  

[![PCBA.JPG](https://framabag.org/camo/2641f9af056818a6fc96381ad820c05d517d9c41/687474703a2f2f7777772e6c696d706b696e2e66722f7075626c69632f6c616d702f2e504342415f6d2e6a7067/ "PCBA.JPG, août 2015")](http://www.limpkin.fr/public/lamp/PCBA.JPG "PCBA.JPG")  
That was a fun PCB to design!  
As you can see its outline is made at the right diameter and has slots in which will fit the RGB LEDs. The ESP8266 board will nicely fit in the middle. Keeping in mind that 10W LEDs don't have a 100% efficiency, I machined an **aluminum plate** that will be used for **heat dissipation**:  

[![al_ring.JPG](https://framabag.org/camo/4092f62ebbdad402b1d7f0fc40e79e96be4e7172/687474703a2f2f7777772e6c696d706b696e2e66722f7075626c69632f6c616d702f2e616c5f72696e675f6d2e6a7067/ "al_ring.JPG, août 2015")](http://www.limpkin.fr/public/lamp/al_ring.JPG "al_ring.JPG")  
In this picture you can get an idea of the stackup:  

[![assembly.JPG](https://framabag.org/camo/18bb128e2dde0bb51d375bd75a7eb592c0f91e63/687474703a2f2f7777772e6c696d706b696e2e66722f7075626c69632f6c616d702f2e617373656d626c795f6d2e6a7067/ "assembly.JPG, août 2015")](http://www.limpkin.fr/public/lamp/assembly.JPG "assembly.JPG")  
After applying some heat paste and soldering the LEDs:  

[![assembly_2.JPG](https://framabag.org/camo/b2152a7a7bdf0c2234898e2032382de01e09ebc1/687474703a2f2f7777772e6c696d706b696e2e66722f7075626c69632f6c616d702f2e617373656d626c795f325f6d2e6a7067/ "assembly_2.JPG, août 2015")](http://www.limpkin.fr/public/lamp/assembly_2.JPG "assembly_2.JPG")  
And this is what it looks like from below:  

[![assembly_3.JPG](https://framabag.org/camo/31122028f4dba695a8ae9a755b0fe5dad9e806df/687474703a2f2f7777772e6c696d706b696e2e66722f7075626c69632f6c616d702f2e617373656d626c795f335f6d2e6a7067/ "assembly_3.JPG, août 2015")](http://www.limpkin.fr/public/lamp/assembly_3.JPG "assembly_3.JPG")  
You can notice the M2x6mm brass standoff spacers and the power supply/expansion connector.  
Here is the final result:  

[![assembly_4.JPG](https://framabag.org/camo/9469ec53b9dcf36b797101854bd67930ea5cda59/687474703a2f2f7777772e6c696d706b696e2e66722f7075626c69632f6c616d702f2e617373656d626c795f345f6d2e6a7067/ "assembly_4.JPG, août 2015")](http://www.limpkin.fr/public/lamp/assembly_4.JPG "assembly_4.JPG")  
Obviously the USB port won't be used ![;-)](https://framabag.org/camo/c1d5761973c03590da136049bf616d169b9fe503/687474703a2f2f7777772e6c696d706b696e2e66722f7468656d65732f64656661756c742f736d696c6965732f77696e6b2e706e67/) .

## No Video Yet, but Already Some Source Files!

[![lamp_on.JPG](https://framabag.org/camo/0329d9a213df331c34ac96af89cd26a677d298d2/687474703a2f2f7777772e6c696d706b696e2e66722f7075626c69632f6c616d702f2e6c616d705f6f6e5f6d2e6a7067/ "lamp_on.JPG, août 2015")](http://www.limpkin.fr/public/lamp/lamp_on.JPG "lamp_on.JPG")  
The hardware is tested (I've been blinded a few times!) but the software is still **a work in progress**.  
You may find all my files in [this repository](https://github.com/limpkin/espalarm "espalarm repository") (HW part is CERN licensed).  
As you will see, all of the code is based on the awesome websockets code from [cnlohr](https://github.com/cnlohr "cnlohr").  
At the time of writing, the firmware can fetch the time from the internet using sntp and display it on the paltform web page.  
I'm currently encountering a bug where [a call to pwm_init resets my platform](http://www.esp8266.com/viewtopic.php?p=26692 "esp8266 restart at pwm_init call"), so any help is appreciated!
