---
title: "PixelTimes"
url: "https://2dom.github.io/PixelTimes/"
domain: "2dom.github.io"
created_at: "2018-04-11T16:27:40+0200"
updated_at: "2018-04-11T16:27:53+0200"
language: ""
reading_time: 4
wallabag_id: 1611768
status: unread
tags: []
---

# PixelTimes

Source : [2dom.github.io](https://2dom.github.io/PixelTimes/)

![Drop](https://framabag.org/camo/bdc1aab4e547f006d798850c1cb0d86f98cdb21a/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f66726f6e745f616e696d322e676966/)

## Rationale

This project is the logical progression of [PixelTime](https://2dom.github.io/PixelTime) and attempts to reduce the amount of manual labor to an absolute minimum. This also minimizes the build time whilst removing the extra complexity of building your own case. With all components on the table, it took me about two hours to assemble the entire display.

In terms of functionality, I created a new display library [PxMatrix](https://github.com/2dom/PxMatrix) that is more capable than the original P10_Matrix library. In now supports 3bit color per RGB channel and can handle animations with minimal flicker. This opened up the possibility to create a nice little 32x16 picture frame for pixel animations.

## Tools

In order to create all the components for this display you will need (access to) the following tools:

- Laser cutter
- 3D printer with black filament
- A3 laser printer
- Metal file
- Wire stripper
- Soldering iron
- Screwdriver
- Scissors

Your local makerspace should have most of those tools, otherwise you may consider using online services.  

## Make the display

So let's get started! This image shows all the parts that you will make ... I will got through the necessary steps one-by-one. ![Drop](https://framabag.org/camo/372d1e27536a678edfb006d354e4736d27ed1d9d/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f616c6c5f70617274732e6a7067/)

### Front and back-plate

These are two identical laser-cut parts. I used 3mm acrylics with 50% gray. The corresponding file "led_clock2_cut" is available [here](https://github.com/2dom/PixelTimes).

### NodeMCU and panel mount

If your NodeMCU comes with pre-soldered pin-headers, cut them off above the spacers and use a file to grind them level. Next, 3D print my NodeMCU panel mount available [here](https://www.thingiverse.com/thing:2665294). The panel mount integrates the NodeMCU into the frame and lets you push the buttons from the outside. ![Drop](https://framabag.org/camo/69b84ca25aa3a1cf1884df7e9ed4f771fd8d5e34/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f6e6f64655f6d63755f6375742e6a7067/)

### Frame segments

The design files for the frame segments can be downloaded [here](https://www.thingiverse.com/thing:2854261). You will need to print 11 standard ones and one with a cutout for the NodeMCU panel mount. The segments form a series of chain-links that are sandwiched between the front- and back-plate. ![Drop](https://framabag.org/camo/9c88878d0f382363779edb862f841ff39cd6c32b/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f6672616d655f64657461696c312e6a7067/)![Drop](https://framabag.org/camo/1c866456da048ce8902fef44fa8b4bb9f467ae58/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f6672616d655f64657461696c322e6a7067/)

### Prepare the LED matrix

 Connect the display to the NodeMCU as described [here](https://github.com/2dom/PxMatrix). Also cut the frame of the display in the bottom left corner to make space for the NodeMCU. Then install the NodeMCU into the NodeMCU panel mount and screw it to the cut-out frame segment. ![Drop](https://framabag.org/camo/65f91860be8a8467e0378a0289650b6bd5bb15f5/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f6d61747269785f6261636b2e6a7067/)

### LED matrix separator grid

Print the 16x16 grid from [here](https://www.thingiverse.com/thing:2668845) two times and glue it together (super glue works fine) to form one 32x16 grid. ![Drop](https://framabag.org/camo/7bbaeb5f69dc41a96791d9205868ceff373c4476/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f736570617261746f722e6a7067/)

### Front and back paper-screen

(Modify) and print the “led_clock_back” and “led_clock_diff” from [here](https://github.com/2dom/PixelTimes) and cut them out. ![Drop](https://framabag.org/camo/21d44b1cf3c5c77a8ee1fda94b2049c46a8d609f/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f73637265656e5f6375742e6a7067/)![Drop](https://framabag.org/camo/99f87bf743452fb2e90bc998b098e7289e21590a/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f6261636b5f6375742e6a7067/)

## Assembly

We will start from the back and build the display up step-by-step.  
First, stick all screws through the first piece of acrylic and put it screw-heads down on the table.  
![Drop](https://framabag.org/camo/b2b885f83cd1346275740912f0fe0b0e68864773/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f73746570312e6a7067/) Then install the paper-screen (backside - “led_clock_back”) where the print side faces downwards.  
![Drop](https://framabag.org/camo/32625fc41d255c8e847917852051a04d2ba16fec/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f73746570322e6a7067/) Next, we install all the frame segments by placing them on the screws one-by-one. Make sure that you leave a gap at the bottom right where the NodeMCU panel mount will live. (Note that you will have to follow the correct up-down sequence of the segments so it will fit).  
![Drop](https://framabag.org/camo/b29f358a129cc9474ffe88912038cf97f7b561e7/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f73746570332e6a7067/) Now place the panel in the frame and install the NodeMCU panel mount.  
![Drop](https://framabag.org/camo/94182fbb8f3c7f668c8e58fa7aa900e00c30d093/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f73746570342e6a7067/) You can now place the separator grid on top and make sure everything fits ok.  
![Drop](https://framabag.org/camo/48bbb4fe7faffee995e3c959b7346a9dfe957fd2/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f73746570352e6a7067/) If it does, fix the separator grid to the matrix using 4 pieces of PVC tape around the corners.  
![Drop](https://framabag.org/camo/cd510952afd5cbbeb0abf8919bb1b8b17ddafab8/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f73746570362e6a7067/) In order to center the grid and matrix within the frame I wedged a few pieces of anti-static foam in between.  
![Drop](https://framabag.org/camo/05c2f0795b47e941c1588ef0b960743e8bd33e68/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f73746570382e6a7067/)![Drop](https://framabag.org/camo/02b380f29dae2b63cb724223a5e724ea6a457c2d/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f737061636572735f696e7374616c6c65642e6a7067/) Almost done now. Install the paper-screen (diffuser - “led_clock_diff”) with the print facing upward.  
![Drop](https://framabag.org/camo/f9fc09c5b86f99ad933878744854748b1b7b3692/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f73746570392e6a7067/) Finally place the 2nd piece of acrylics on top.  
![Drop](https://framabag.org/camo/67a8fafad12d4f9565da6128cb66da86b441624a/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f7374657031302e6a7067/) Fasten all screws with the corresponding nuts and voila … display done. It should look something like this:  
![Drop](https://framabag.org/camo/08c74037d242fa87673f05b9ea8caab6bf45e735/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f6261636b2e6a7067/)![Drop](https://framabag.org/camo/3feff3bf164aaa4c8b5acf4f802da100071c838b/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f6c6f676f2e6a7067/)![Drop](https://framabag.org/camo/d88948eb0ae7316ed01e026ddcbf7677644cc4d9/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f6c6f676f322e6a7067/)![Drop](https://framabag.org/camo/51b081c4afb026009fbf39c78f3284fe6661b8e2/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f636f6e6e6563746f722e6a7067/)

## Software

To get the display to work you will need to perform the following steps:

- Install [Arduino](https://www.arduino.cc/en/Main/Software)
- Install [ESP8266 core for Arduino](https://www.arduino.cc/en/Main/Software)
- Download the [PxMatrix](https://github.com/2dom/PxMatrix) library and move it to your libraries folder (connect your LED matrix as described on the library web-page).
- Connect your ESP8266/NodeMCU to your computer
- Compile PixelTimes.ino and flash it to ESP8266/NodeMCU

The stock PixelTimes firmware contains 3 initial animations: ![Drop](https://framabag.org/camo/9b0801a36e7043a3aa1756f7690629ba79258adf/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f6769726c2e676966/)![Drop](https://framabag.org/camo/0f1fcbe44cb74aa7444f974307d99524c6e699c3/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f736861726b2e676966/)![Drop](https://framabag.org/camo/1ad87fe84f023d605d13b3042ece5c69d081f1ed/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f6c616d702e676966/)[Eboy](http://eboy.com), the artists behind the girl on the beach and the shark animations, generously gave me permission to use them for PixelTimes. Their collections is simply awesome and goes far beyond 32x16 animations (see [Eboy db](https://db.eboy.com/pool/everything/1)) and they sell robots too!  
If your are interested in buying an animated picture-frame rather than making one yourself, Eboy are also responsible for all the cool animations that come with [GameFrame](https://ledseq.com/product/game-frame/).

## Create animations

If you would like to create your own animations, you can do so using any gif file as the source. Once you have a bunch gifs, download the following two [scripts](https://github.com/2dom/PixelTimes): image_to_array.sh and create_progmem.py and put them in the same directory. The former will convert and scale the .gif files to .rgb files containing raw 32x16 image data. The latter will then create convert all .rgb files to the anim_data.h required by PixelTimes.ino.  
So once you executed both scripts, simply copy the resulting anim_data.h in the folder with PixelTimes.ino. The final step is to compile the new firmware and flash it to the NodeMCU.

Congratulations! You made it all the way through - enjoy your PixelTimes!

## Merge with PixelTime

Since the weather information from [PixelTime](https://2dom.github.io/PixelTime/) is still somewhat useful I decided to retain that functionality. You can now switch between animations and weather display using the PRGM switch on the ESP8266/NodeMCU (e.g. exposed via the [NodeMCU panel mount](https://www.thingiverse.com/thing:2665294)).

## Bill of materials

- P10 LED Matrix (Aliexpress) – 15 EUR
- NodeMCU ESP8266 – 3 EUR
- A3 paper prints - free
- Acrylics – 20 EUR
- 3D prints – 3 EUR (plastics)
- 2A USB charger and 2m cable (ebay) – 8 EUR
- M4x35mm screws and nuts – 5 EUR
- **TOTAL: 54 EUR**

![Drop](https://framabag.org/camo/bdc1aab4e547f006d798850c1cb0d86f98cdb21a/68747470733a2f2f7261772e6769746875622e636f6d2f32646f6d2f506978656c54696d65732f6d61737465722f696d616765732f66726f6e745f616e696d322e676966/)
