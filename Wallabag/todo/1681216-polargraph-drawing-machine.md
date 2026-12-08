---
title: "Polargraph Drawing Machine"
url: "http://www.instructables.com/id/Polargraph-Drawing-Machine/"
domain: "www.instructables.com"
created_at: "2018-06-28T16:49:16+0200"
updated_at: "2018-06-28T16:49:16+0200"
language: "en"
reading_time: 33
wallabag_id: 1681216
status: unread
tags: []
---

# Polargraph Drawing Machine

Source : [www.instructables.com](http://www.instructables.com/id/Polargraph-Drawing-Machine/)

## Step 1: History

Well there have been lots of new drawing machines doing the rounds lately, there's a real thirst to see devices that leap out of the virtual into the  
physical. For me, it's all too easy to produce digital things which are interesting - programming or mash-ups or virtual experiments are devalued because they are intangible, you can run a hundred, a thousand, a million variations in a day - it's the proverbial roomful of monkeys with typewriters. The output becomes disposable, it get's hard to see the value, the craft.

So 3D printers and other desktop manufacturing tools and technologies (laser cutters etc) have got more and more popular, it's hard to overestimate how much hunger there is for a tangible, physical, touchable, smellable product of all this clever-clever digital work.

So this isn't wholly original, check out this prior art for more inspiration:

[Hektor](http://hektor.ch/) - the daddy of all hanging drawing machines  
[Der Kritzler](http://tinkerlog.com/2011/09/02/der-kritzler/) - the smartest one yet  
[AS220 Drawbot](http://www.as220.org/labs/blog/drawbot/) - the basis for mine  
[SADBot](https://www.instructables.com/id/SADbot-the-Seasonally-Affected-Drawing-robot/) - Instructable for an automatic drawing machine on the same pattern by Dustyn Roberts  

But this is the original Polargraph! The term is a portmanteau word invented for this instructable, and it has caught on. People who don't know their drawbot history often use the word to describe any hanging-v plotter, but it is actually means something very specific: A machine that runs the Polargraph software.

Mostly based on the success of this instructable, I started a little workshop making Polargraph parts, and the next-generation Polargraph gear (PolargraphSD). Couple of links below:

  
[Polargraph website](http://www.polargraph.co.uk/)  
[Polargraph wiki and code](https://github.com/euphy/polargraph/wiki)  
[Flickr stuff](http://www.flickr.com/photos/euphy/sets/72157626497662024)  

## Step 2: Parts

There's a hundred different ways of making a machine like this, but I'm going to show you how I make mine, as a jumping off point. I hope you'll see some places it can be improved. 

**Electronics.**

- Microcontroller - Arduino Uno or compatible. I've used a [Seeeduino](http://www.seeedstudio.com/depot/seeeduino-v221-atmega-328p-p-669.html) here. (from [coolcomponents](http://www.coolcomponents.co.uk/catalog/product_info.php?cPath=50_77&products_id=498)). Be aware that some "arduino compatible" boards that use FTDI chips are only really Arduino Duemilanove compatible - they have very slightly less memory, so the Polargraph code no longer fits on it.
- Motor drivers - [Adafruit's Motoshield v1.](http://www.adafruit.com/products/81) A modern classic. It can drive two stepper motors each drawing up to 600mA and has pinouts for a servo too, so is perfect for this project. This is now discontinued by Adafruit, but boards like them are widely available on ebay (search for "L293D motor shield arduino"). Adafruit \_do\_ make a new motorshield that is even better, but I haven't got one to test one.
- Motors - Look for motors with a current rating of around 600mA (0.6A).  Mine were 400 steps per revolution (0.9 degree per step), NEMA 16 stepper motors, with a 5mm diameter shaft off ebay, but something like this [NEMA-17 with a 0.4A current rating](http://www.zappautomation.co.uk/en/nema-17-stepper-motors/368-sy42sth33-0406a-high-torque-hybrid-stepper-motors.html) would do nicely, as would [this one from Adafruit](http://www.adafruit.com/products/324).
- Power supply. 1 amp (1000mA) Variable voltage AC/DC power supply. Set the voltage as high as you dare. If things start getting hot, just turn it down a bit. 9v will be fine, 12 may be pushing it, but it depends on your motors really. At peak, the machine might be drawing 1.2 amps (2x 600mA), so you might benefit from a beefier-than-average power supply. That said, it ran for months on a 600mA supply before I did something silly and it stopped. ([expro](http://www.exprodirect.com/product.php?productid=38949&cat=7610&page=1).)

  
**Gondola.**This is the pen holder. I am from the "heavy and stable" school of thought. I think it makes for a more definitive impression, and a cleaner line.

- 3x 6003Z deep groove bearings. ([simplybearings.co.uk](http://simplybearings.co.uk/shop/p170062/6003ZZ+Budget+Metal+Shielded+Deep+Groove+Ball+Bearing+17x35x10mm/product_info.html))
- 50mm length of K&S stock \#144 brass tubing (21/32", 16.66mm dia). ([hobbies](http://www.alwayshobbies.com/Tools-$4-Materials/K$4S-Metals/K$4S-Brass-Tube.ice))
- Laser cut acrylic parts.  The original is made of corrugated cardboard and a blank CD, just glued on, so this is by no means necessary. ([Ponoko](http://www.ponoko.com/design-your-own/products/polargraph-gondola-parts-3mm-material-6701))

  
**Running gear.**

- Beaded cord.  This is used in roller blinds.  (ebay - [a shade better](http://www.ebay.co.uk/itm/ROLLER-BLIND-BEADED-PULL-CHAIN-CORD-WHITE-VERY-STRONG-/310234077634)).  You could use metal ball chain if it matches the pitch.
- Sprockets. Don't seem to exist off-the-shelf, so I made these 3D printed ones ([shapeways](http://www.shapeways.com/model/330572/2x_wide_polargraph_sprockets_5mm_axle.html)).
- Counterweights.  I used a bolt with a stack of washers hung on it.

  
**Hardware.**

- Surface - big flat surface to base your machine on.  Discussed in the next step.
- Brackets - laser cut plywood to allow the motors to be fastened to a flat wall.  If you are mounting on a board, you might be able to just simply stick the motors directly on the top edge of the board. ([Ponoko](http://www.ponoko.com/design-your-own/products/polargraph-nema-17-stepper-motor-mount-3mm-material-6702))

  

## Step 3: Sprocket Up!

I couldn't find a source for these beaded cord sprockets.  Roller blind mechanisms have them in, but not in an easily usable form.  I made my own and had them printed through [Shapeways](http://www.shapeways.com/model/330572/2x_wide_polargraph_sprockets_5mm_axle.html).  John Abella has made a [parametric sprocket](http://www.thingiverse.com/thing:12403) suitable for other bead spacings that can be 3d printed at home if you have access to something like a makerbot or a reprap.

Push-fit a sprocket onto the 5mm shaft of the motor.

#### Attachments

## Step 4: Prepare Your Motors

Strip the ends of the motor wires and tin them. Unless you have very long wires already on them, you'll be extending them, and use whatever is to hand to do it - in my case, I used plain screw terminals.  Make sure you label your extension cable too.

## Step 5: The Drawing Surface

Find a big board or something to use as your surface.  Your board should be at least 150mm bigger on each side than the largest sheet of paper you want to draw on.

You can use a wall if you have some motor mounting brackets, but I was always terrified about it going wrong and scrawling marker pen over my wall.  My landlady would be unimpressed, I feel.

Using a board means you can tilt it slightly too just by leaning it against the wall, and that's a good thing because the weight of the gondola presses the pen to the page.  When the surface is perfectly vertical, it's hard to get any pressure against the page - the lines tend to come out a pretty woolly.

I went down the local DIY shed and scavenged in the offcuts bin for the biggest bit of chipboard I could fit in my little car, but I've also had good success with building a machine based on the biggest IKEA Ribba picture frame.  This has the added feature that you can use it as a picture frame afterwards, amazingly.  A whiteboard is a good alternative too, because you can test quickly, but any kind of flat surface will do.  My first one was only big enough for A3, and worked fine, so don't feel it has to be massive.    

## Step 6: Mount Your Motors - Edge Style

Your motors should be mounted so that the sprockets are as close as possible to the drawing surface.  If you have a thick surface, you can get away with just sticking your motors to the top edge of the board with double-sided foam tape.  This is actually a nice way of doing it because it cushions the vibration too.  The motors do tend to twist a bit, because their little foam rafts have some stretch in them, but on mine it wasn't really a problem unless I left the gondola hanging for days.

This arrangement is much neater when it comes to cabling and things too.  It all hangs down the back.

If you have access to a 3d printer, there is a neat stepper motor mount available at http://softsolder.com/2011/08/23/nema-17-stepper-motor-mount/.

## Step 7: Mount Your Motors - Front Style

This is way I've come to mount the motors, and it looks a bit untidy, but it is less dependant on the type of your drawing surface - it can be stuck onto anything basically, including walls and other enormous surfaces.

I have attached plans for a motor mount to be lasercut from 3mm thick plywood, but there's nothing clever about it except that it only slots together, so the motory bits can be removed easily, leaving the main mount plates in place.  I have got it on a Ponoko P1 sized piece of board, and you will need two of these cut.

The plans for [Der Kritzler](http://tinkerlog.com/2011/09/02/der-kritzler/) include window-mountable servo holders that use suction cups.  That bracket is probably stronger than mine too, but it needs more parts to build it.

Fasten the big plates onto your surface in the top corners.  They should be exactly level.  I use double sided sticky foam tape for more or less everything, but make sure you use plenty because they are fairly heavy, and there is some vibration.

#### Attachments

## Step 8: Electronics - Arduino

You need an Arduino UNO board, I used a Seeeduino v2.21 here - it did the job very nicely back in the day, but a couple of new features have been added to the code and so it doesn't fit on anymore. Genuine UNOs have very slightly more space for programs.

**Upload the source code to the arduino.** Seriously. Actually do this. Nothing will work until you do this. Do it.

Look at this fine guide courtesy of [Adafruit](http://www.ladyada.net/learn/arduino/lesson0.html) for help. Or anywhere on Instructables, or one of the hundreds of Arduino tutorials on the web.

Because it changes regularly, I have not attached a copy of the code itself to this step, but the very most recent version can be downloaded [in a bundle from the polargraph code repository](https://github.com/euphy/polargraphcontroller/releases/latest). Download the file called Polargraph.\_\_\_.zip.

Unzip the bundle. Inside it is a folder called arduino-source which contains (you guessed it), the source code for the arduino part of the project.

Inside arduino-source there is a folder called libraries. It contains the libraries you need (

[Adafruit's AFMotor](http://www.adafruit.com/products/81) and [Mike McCauley's Accelstepper](http://www.open.com.au/mikem/arduino/AccelStepper/))

It also contains a folder called polargraph_server_a1. This is the polargraph firmware source code.

Copy the contents of **arduino-source/libraries** into your **Arduino/libraries/** folder.

Copy **arduino-source/polargraph_server_a1** into your **Arduino/** folder.

You should have created three new folders on your disk:

- Arduino/polargraph_server_a1/
- Arduino/libraries/Accelstepper/
- Arduino/libraries/AFMotor/

Start Arduino IDE.

Go to File-\>Sketchbook-\>polargraph_server_a1

Fourteen files will open up and be displayed as tabs in the IDE. This is the source code of the firmware.

Press the "verify" button in the toolbar to try and compile it.

If it compiles, press the "upload" button in the toolbar to upload it.

  
Of course the source code is also available in the code repository - [https://github.com/euphy/polargraph_server_a1](https://github.com/euphy/polargraph_server_a1) - should you want the very most recent version, but you'll have to figure that one out yourself.

Once you do that, you should confirm that it is working properly - use the serial monitor on the board, set to 57600 baud to make sure that it is issuing "READY" every couple of seconds (see the last image).

## Step 9: Electronics - Motorshield

The motorshield is usually supplied as a kit, it's easy to solder up, follow the instructions on the [Adafruit](http://www.ladyada.net/make/mshield/make.html) site. It's brilliant. I am an Adafruit fanboy, so sue me. Not much more to say about it. Adafruit discontinued the v1 motorshield in 2013. Lots of people are still selling clones of the v1 design on ebay, just search for "L293D arduino motor shield".

(The firmware can be compiled to use the Adafruit Motorshield v2, but it's not as good. There are instructions in the source code that show you what you need to change.)

The motorshield has two stepper motor ports, one on either side. It takes it's power from the host arduino, but has a separate connector that you can use to connect an external power supply. If you have a power supply that has bare leads, you can screw them in here (make sure you get the polarity right) use this and remove the power jumper from beside it. I'm going to stress that the power connector is wires up properly - +V on the left hand wire, GND on the right. There is no reverse polarity protection on this board, so if you do it wrong it's likely you'll damage the board, and maybe your arduino too.

If you don't use it, you should plug your external power supply directly into your arduino, and leave the power jumper ON. I am wiring directly, because it's better practice to have entirely separate supplies for motor and logic.

I also added little heat sinks to the driver chips (L293Ds) on the motorshield. They get hot, and you can use a fan to cool them if you have one spare, and really, I don't know if they every really get dangerous, but with heatsinks on I feel a more comfortable letting them run for hours and hours.  

## Step 10: Electronics - Wiring

Each motor has two circuits, or coils in it, and a bipolar stepper has four wires coming out of it, two for each circuit. Most steppers will have a datasheet that will let you know which colour wires lead to which coil. Find out, either using your datasheet, or a multimeter (a bit more about steppers, and how to figure them out on [adafruit](http://www.adafruit.com/products/81) and [this article](http://ryanschenk.com/2010/03/driving-a-040-stepper-with-arduino/) helped me figure it all out.).

Mine have the red and the blue wire attached to one coil, and the white and the yellow wire on the other coil.

The two motors should be wired up with their coloured wires matching left and right. So on the left hand side, you should have wire pair 1 (red/blue) in the top two terminals, and wire pair 2 (yellow/white) in the bottom two terminals. And on the right, it'll be exactly the same: pair 1 in the top, pair 2 in the bottom.

I stuck my arduino to a bit of foamcore board stuck on the back of my drawing surface. Just makes it a bit easier to deal with.

Push the motorshield into the arduino, and fire it up!  

## Step 11: Controller Software - Install

The setup is ready to test! The software you use to control it is a little application written in Processing. You can run this from the source code, but it's probably easier to use one of the pre-compiled binaries that I've made. The [most recent code bundle](https://github.com/euphy/polargraphcontroller/releases/latest) has the latest versions for Mac, Windows or linux. Download the file called Polargraph.\*.zip (rather than the "source code" files).

(That bundle also includes all the source for the controller, and the firmware, and all the Processing and Arduino libraries you need to run from source.)

Download it, unzip it, and run the executable in the **controller** folder. It'll open up very small, but maximise the window to see more. It will automatically create a default configuration file in the same folder as it runs in, and you should then click "save properties" in the top-left corner to save the new window size as the default.

**Compile from source**

If you're curious about Processing, you're right to be: It's ace. There are useful tutorials on [processing.org](http://processing.org/learning/), and of course here on Instructables too. It's basically java, but optimised to run little stand alone programs with graphics. If you're interested in keeping on the leading edge of the controller development, you might like to check out the code directly from the repository and compile it yourself. Another reason: The precompiled binaries that I distribute are a little idiosyncratic, and sometimes refuse to work on some people's machines. If you compile from source, then it'll work at least.

Couple of notes - The controller is getting a bit long-in-the-tooth now, and I haven't updated it to use Processing 3 yet. So in the meantime, it will only compile in Processing 2.x. Additionally, the libraries have also since moved on since it was written, and it'll only work with the versions in the zip file (referred to above). I'm working on an update, but it's not ready yet.

1.  **Install Processing 2.2.1** (From [https://processing.org/download/?processing](http://processing.org))
2.  **Run Processing**, find where your sketchbook folder is: (File-\>Preferences, sketchbook location).
3.  **Install libaries:** Unzip the [code bundle](https://github.com/euphy/polargraphcontroller/releases/latest), and copy the contents of the ***processing-source/Processing** libraries* into ***sketchbook**/libraries***.
4.  **Install project:** In the code bundle, copy the whole ***processing-source/polargraphcontroller*** folder into your **sketchbook** folder.
5.  **Restart Processing,** and open the controller with File-\>Sketchbook-\>polargraphcontroller.
6.  **Run:** When some files have opened up and you can see some code, hit the **play** button in the toolbar (or use Ctrl-R) and you should see the controller spring into live.

  
It'll only be a small window, so go ahead and stretch it so you can see everything. If it worked, then well done. NEXT!

## Step 12: Controller Software - Primer

Ok, in the controller window there are three main elements.

1.  The control panel with all the buttons down the far-left,
2.  The grey rectangle in the middle that represents the machine itself,
3.  The command queue down the right-hand side of the machine.

Some of the controls are just to do with the controller (like **load image**), but some (like **set home** or **render pixel**) send commands to the machine itself. Some of the controls are number spinners, click and drag up and down on them to change their value.

Move the mouse over the machine and you'll see some lines overlaid that represent the hanging cords. You can zoom in and out from the machine using the mouse scroll wheel, and "grab" it and move it around using the middle mouse button drag.

If a command is issued to the machine, it's held in a queue until the machine signals to say it's ready to do something. The command queue is shown on the far right of the app window. When you first start it up, it's in paused mode, and is pre-loaded with a couple of default settings. You can start it and stop it by clicking on the queue header (where it says **COMMAND QUEUE: Paused - click to start**). The queue can be emptied with the **reset queue** button. While the queue is paused, individual commands can be removed from it by clicking on them.

The interface is separated into three tabs, switch between them using the labels at the very top. Each tab has a different set of buttons in it's panel.

1.  **Input**. Used for loading images, moving, resizing, selecting an area to draw, as well as issuing the drawing commands. Click on **load image** and browse to an image, (png or jpg), then **move image** and **resize image** to place it on the page.
2.  **Setup**. Used for defining the machine hardware. Change the machine size, the page size and position and the home point position. Also change the motor speeds and pen size. Once you've changed the machine on-screen to reflect the real size of your own machine, press **upload machine spec** to send it to the machine.
3.  **Queue**. Used for exporting and importing the queue to and from a text file. They are in plain text, so it's easy enough to hack them.

Next let's connect it up.

## Step 13: Controller Software - Introduce It to Your Hardware

To get the controller to talk to the machine, change to the **setup** tab and then click on the **serial** button. This will pop up a little window with a list of the available serial ports in it. If you know which one to try, click it. If not, just go through them, waiting for a couple of seconds between each one until you see the top line of the main window turn green and show **Polargraph READY!**

The hardware broadcasts that it's ready every couple of seconds, which is why you might need to wait. If you don't want to connect it (because you haven't got a machine yet) just choose **no serial connection**.

Job done! Close the serial port window and then click **save properties** in the control panel, so the controller remembers it for next time.

## Step 14: Controller Software - Make It Move!

Confirm you have set the right serial port, and that it's communicating with the arduino by looking for a **Polargraph READY!** at the top of the window. This line will be red if it's not connected. If you connect the machine after starting the controller, then you'll probably need to close and restart the controller too.

If you're running from Processing, then you should also be seeing **incoming: READY** in the Processing console every couple of seconds, in the background.

That's great! Unpause the command queue, and you'll see the first couple of commands get gobbled up by the machine, one after another. Click **Set home.** You'll see a command appear in the the command queue, and then it'll get sent to the machine right away. You will see the big purple dot that signals the location of the pen will move to the be in the middle of the top edge of the machine on-screen. The motors themselves will also give a little wriggle, and you'll find they're locked - they're now under power!

Ok, now click the **Move pen to point** button, which is as close to a manual move command as you have, and click somewhere right down at the bottom of the machine. With luck, you will hear and see the motors whirr into life, accelerate and then decelerate back down again.

The purple spot will move too. This is where the machine thinks the pen is.

Try this again, and make sure the sprockets are moving in the right direction. When the machine is moving the pen down the page, the left-hand motor will be spinning clockwise, and the right-hand motor will be spinning anti-clockwise. When the machine is moving up the page, it'll be the other way around.

If one, or both of your motors are going in the wrong direction, you might have got your datasheet wrong, or made an error when labelling them up or something. You just need to swap your two pairs of wires around. To be honest, trial and error is as good a way of working out the correct circuits as anything else, but it's hard to do until you're absolutely sure all the rest of it is working right.

Good work! I recommend a cup of tea! There's no part of a project quite so rewarding as that first moment when it moves, or makes a noise, or electrocutes you, I think you'll agree.

## Step 15: Assemble the Gondola

The gondola is the pen holder. There's a few alternative designs out there for them, including this [3D printable one](http://www.thingiverse.com/thing:12557) that seems to do the business nicely. My design is much heavier, and has a hollow centre so that the pen can always be in the exact point where the cords converge. In practice, I'm unclear about how much difference this makes, but it makes me feel good.

I made the first one from corrugated cardboard, and a blank CD, stuck to some ball bearings (see the last picture on this step). Later I graduated onto some fancy-dan laser cut parts ([available through ponoko](http://www.ponoko.com/design-your-own/products/polargraph-gondola-parts-3mm-material-6701), or you can grab the [source from the github repo](https://github.com/euphy/polargraph_models/blob/master/gondola%20parts%20branded%20p1%202013.03.09.svg)), but the principle is the same. I've attached the design in an EPS on a ponoko P1 sized board.

The parts just slide together, and then onto a length of brass tube (see parts list). The laser cut parts have nodes in them that will need a little filing to get them on. Just be careful because the acrylic is pretty brittle. It should all push-fit together, but if it gets too loose, a few dabs of glue will keep it together. I usually put a bead of glue around the hole in the stabiliser, and then another couple of dots around the hole in the final spacer ring.

The sequence is, from bottom to top:

1.  Big stabiliser
2.  Empty bearing
3.  Spacer ring
4.  Bearing with straight cord hanger arm
5.  Spacer ring
6.  Bearing with offset cord hanger arm
7.  Spacer ring (this is the one I glue)
8.  And a plywood ring as a decorative touch

#### Attachments

## Step 16: Add Cord and Counterweights

The length of the cord will obviously dictate the size of your drawing. Make your cords long enough to stretch at least from your sprocket to the opposite corner of your biggest drawing paper sheet, when it's mounted. Don't forget to leave a couple of inches to tie/clip your counterweights on with. Just push one end into the clips on the gondola.

I use some bolts with washers on them as counterweights, but you can use anything - bags of change are a good alternative. The exact weight isn't critical at all - this is not a finely balanced machine. The object is to have the gondola hang naturally in the upper-middle of the machine's drawing area. My weights are around 150 grams each.

After this, you may even wear your gondola with beaded cord as if it is a steampunk arc reactor medallion. I often do, and feel very powerful at it. POW! TAKE THAT, BAD GUYS!

Ahem... Or you can just put it on the machine, draping the cords over the sprockets. You'll need to figure out a neat way of avoiding the cables if you have front-mounted motors like me.

## Step 17: Back to the Drawing Board

Ok, the last bits of configuration then:

1.  **Measure your machine size**
2.  **Find your home point**

Use the diagram attached to this step, and draw lines on your drawing surface in the places marked.

It's important that the lines are all square and parallel, and your measurements are accurate. You can't hope to get good results if you don't have it marked out properly. As they say: **Proper Preparation Prevents Poor Polargraphs**. Don't they?

Ok, so measure your machine width, in mm. This is the distance between the closest points of your sprockets. Measure from the teeth rather than from the rim. It should really be from the point where the cord hangs, but that changes all the time, so this'll do.

Now draw a line for the top edge of your machine. It should run exactly in between your sprockets, between the two motor shafts.

Draw another horizontal line, exactly 120mm lower than your top edge you just drew. This is where you'll put the top edge of your page. You can't expect to draw much higher than this.

Draw a vertical line down the exact centre of your machine. Where this vertical line crosses your top edge of page line is your **home point.** The machine knows where it is, you know where it is. You both agree, and it's where everything starts from.

## Step 18: Finish Configuring Your Controller

Start the controller again, and change to the setup tab.

Set:  
**machine width  
machine height**

entering the values you just measured, in millimetres. Height isn't actually that important since it doesn't affect the geometry, but it does affect how big it appears on your screen, so make it accurate if you can. You will be able to see the machine changing size on screen as you adjust these values.

You can also change the page width here, and the page position. Unless you have a much wider machine than this, leave **page pos y** as 120 though.

Other than that, page size and position is a purely visual aid to let you size your drawing properly. You can centre the page horizontally with the **centre page** button.

The home point has a default position that is where you marked it on your board in the last step, that is, halfway across the top edge of your machine. Click **centre homepoint** to reset if it goes astray, and you can set it to anywhere you like if you don't want it there (for whatever reason).

Now **save properties** again so you don't have to enter this again!

**Advanced editing**  
If you are using different motors, or different sprockets, change:

- **stepsPerRev**: This is how many steps your motors have per revolution. Well, it's actually \_double\_ that, because I'm using an interleaved step style in the software - it creates kind of intermediate steps. My stepper motors have 400 steps per rev, so I enter **800**. Yours are probably 200, so you should enter 400.
- **mmPerRev**: This is how much cord is extended per revolution. It is essentially the circumference of the sprockets, though with these beaded cords, it's actually the length of 8 bead sections.
- **step multiplier**: (not shown on the pic...) This is how many microsteps the machine can make between your big steps. For this machine, set to **1**.

If you are changing these settings, you are best off restarting the app afterwards. There's a lot of other calculations based on these figures, so a fresh start is safer.

## Step 19: Upload Your Measurements to the Machine

So now you should see the size has changed on-screen so the controller knows what the real size of your machine is. But the machine itself doesn't!

You need to upload it by going on the **setup** tab, you might already be there, and clickking **Upload machine spec**. This saves the new size into EEPROM on the arduino, so it'll stay there even when the power is lost. Unless you change the sizes, this is the only time you have to do that. Page size isn't relevant here, only machine size.

If you're curious (and why wouldn't you be?) **Download machine spec** does the opposite - it set's the machine size in the controller to be whatever the hardware has saved. This might be useful if you delete your configuration file sizes and don't want to measure it all again.

But remember that the configuration file doesn't ever get updated until you click **save properties**. So remember that if you make changes you want to keep.

## Step 20: Now Really Make It Move!

\[embedded content\]

  
You need to calibrate the machine before each drawing session. This involves telling it where the pen is. You do this by clicking **Set home** on the **Input** tab and then physically moving the gondola so that it directly over the home point that you worked out earlier.

Clicking **Set home** locks the motors, it applies power, so they will hold the gondola there for as long as you want.

**AND THAT'S IT!**

Use **Move pen to point** to move the gondola around the drawing surface. The noise should be smooth, and the motion also. If you find your motors slip - most likely near the extremes of the the surface, or when you're moving fast - you'll need to recalibrate. As soon as the actual position of the gondola gets out of sync with where the machine thinks it is, then your geometry is all off and your drawings will be distorted.

The standard maximum speed is 600 steps per second, and the acceleration is 700 steps per second (per second). Change these values by using the number spinners on the **setup** tab, and then clicking **send speed.** These speed change commands also skip right to the front of the queue too - they're priority, you can see them in cyan in the queue.  

## Step 21: Work With Images

So that's the hard bit done - now load a drawing, select an area to draw, and choose a drawing style.  

- On **Input** tab, click **load image** and browse to an image to try. Some work better than others, but it's all to taste, so just experiment.
- If your image doesn't show up right away, it might be off the screen somewhere, or too small. Click **move image** and you should see a ghost version of your image hovering under your mouse. Click in the centre of your machine to place it there, and click **move image** again to move out of that mode.
- Drag **resize image** to control how big the image is.
- Click **Select Area** and drag a box around the area you want to draw.
- Once you've selected an area, the view will automatically switch to hiding the image, and showing the density preview. Use the smaller view buttons in the bottom of the control panel to show the image or hide the density preview.
- The density preview is designed to show what detail is being captured. The circles are not representative of the shapes that will be drawn, but are representative of their intended position, size and brightness.
- Drag the number spinner for **grid size** to change the size of the "pixels", bearing in mind that smaller ones take longer to draw (actually they are faster individually, but there are more of them).
- Drag the number spinner for **sample area** to change the contrast of your image. This is the size of the area that is sampled when choosing the density (pixel sample area). I find I get the best results with a sample area just bigger than my grid size.

Remember, that once you've found a setting you like, you can save it to the properties configuration file by clicking **save properties**. If you don't, it'll all disappear when you restart and you will burst into tears.

## Step 22: Choose a Pixel Style

Currently there are four pixel styles.

- **Shade Square wave** - the standard. Pixel density is translated into a square wave pattern. Darker pixel = more waves = more ink.
- **Shade Scaled square wave** - the half-tone effect. Instead of changing the number of waves, this one changes the size of the square that gets drawn. Darker pixel = big pixel = more ink.
- **Shade Solid** - used for multi-layer chroma keying effects. This shades every pixel at maximum density, no variation.
- **Shade scribble** - noisy effect. This is like a randomised pixel - a number of lines are drawn, but their direction and length are random (within the boundary of the pixel). Darker pixel = more lines = more ink.

## Step 23: Load It Up and Get Scribbling!

Load a pen in the gondola just by sticking it in with a bit of blu-tack, so the tip peeps out just a bit.

Stick a piece of paper onto the surface.

Home your gondola.

Click the "render" button for the kind of pixel you want.  Watch in amazement!

I've had best success with non-bleeding pens and paper.  I like using a very smooth paper like bristol board, along with hard-tipped fineliner pens.  Here in the UK I can buy these ZIG Millennium pens quite easily, and they're really good. Pigma MICRON seems to be a popular US pen in the same kind of vein.

For coarser drawings, a thicker tip is good, I've used regular sharpies regularly, and though they bleed badly, they are vibrant and solid.  

## Step 24: Pen Lift Servo

If you fasten a little servo motor to the gondola, you can use it to lift the pen off the page.  There are two servo connectors on the motorshield, if you connect up SER1, then this will respond to commands sent to the machine.  I just use the control horn to poke through the gondola and lever against the surface.

The commands can be issued manually by using **\#** or **~** to raise or lower the pen.  This is not very subtle, but it works well enough to prevent the pen from leaving a big bleedy mark at the end of the drawing. These commands are automatically added to the beginning and the end of the queue when you do a drawings.

## Step 25: Pen Thickness

The size of the pen tip controls how many waves the machine can fit into one pixel.  If you have a pixel that is 20mm square, and you have a 1mm pen tip, then you can only fit a maximum of 20 lines in before it's at it's maximum density.  Adding more ink then won't make it any darker.

If you then swap out the pen and put in one with a 0.5mm tip, 20 lines will no longer completely fill in the pixel, now it will require 40 lines to fill it.  The machine works out the maximum possible density based on what sized pen you tell it you've installed.

You can change the pen width on the **setup** tab, by changing the value of **pen tip size** and clicking **send pen tip size**.  The tip size is not saved in the machine, it needs to be resent every time the machine is restarted, which is why the value is pre-loaded in the queue when you restart the controller.

**Test pen widths**  
Rather than rely on manufacturers descriptions of pen tip width, there is a kind of calibration function to test pen widths too, this draws a sequence of pixels at maximum density, but it increments the pen width setting between each one, so you can try to narrow down what pen tip thickness gives you the deepest density you want.

There are three settings on that **setup** tab that control the size of the test swatch:

**Pen test start tip **- this is the tip size for the very first square and should be low.  
**Pen test end tip** - this is the biggest tip size the machine will try.  
**Pen test inc size** - this is the size of the increments that the machine will make to get from the start tip size to the end tip size.

If it was set to **start:0.6**, **end: 2.0** and **increment: 0.1**, the machine will draw the first pixel as if it has a 0.6mm sized pen, then draw more, each time incrementing by 0.1mm, until it is 2mm.

Once you've decided which square you want to be your darkest, set the pen tip width to the setting required and **save properties**.

## Step 26: Vector Graphics Drawing

With the new software (controller v1+ and server_a1), came vector drawing capabilities that make this machine even more useful.

**Using Inkscape**  
All the paths need to be separate in the SVG file.  Text needs to be converted into paths.  You can do this by selecting everything and going to Path-\>Object To Path (this will convert any shapes like letters into outlines), and then select them all again and do Path-\>Break Apart (this breaks up any letters that have more than one outline in them).  You might find it useful after that to change the fill colour to empty (click on the empty swatch at the bottom), and set the outline to be black (shift-click on the black swatch at the bottom).  Save it.

Click **load vector** from the **input** control panel, and choose your SVG file.  If you can't see your vector, click "move vector" and you should see it floating under your mouse as you move it.  Click again to place the SVG.  You can resize by dragging the "resize vector" number spinner.  Here 100 represents full size, that is 1px in inkscape equals 1mm on the machine.

Only lines that are entirely within the **page **area will be processed by the controller.

Now click **render vector** to convert the line art into polargraph commands and load them all into the command queue.  For vector work, the **move direct** command is used to tell the machine where to move, and it will always draw in a straight line on the board. The down side is that it's a lot slower because it basically chops the line into dozens of smaller lines, and has to do a lot more calculations continuously.

If you hide the vector lines (**show vector**) you can see the actual lines that are stored up in the command queue previewed (**show queue preview**).

## 37 People Made This Project!

- ![I used the Adafruit ...-MattO3](https://framabag.org/camo/758fc469052471dfc8c04564bc27bc3ade84590b/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4631362f393756462f49314b4a4d31374f2f4631363937564649314b4a4d31374f2e535155415245332e6a70673f6175746f3d77656270/)

  ### [MattO3](http://www.instructables.com/member/MattO3/) made it!

- ![Euphy, massive appre...-exzipit™](https://framabag.org/camo/85d9e7fa995be0a07b647ed1e0dab039df3813cd/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4654302f4a4a45462f4a455354304d324d2f4654304a4a45464a455354304d324d2e535155415245332e6a70673f6175746f3d77656270/)

  ### [exzipit™](http://www.instructables.com/member/exzipit™/) made it!

- ![I loved and enjoyed ...-WillLorien](https://framabag.org/camo/f7d513cd2ad2c842b565df66f8b01e3727121d23/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4656362f585a35452f4a484941334d44432f465636585a35454a484941334d44432e535155415245332e6a70673f6175746f3d77656270/)

  ### [WillLorien](http://www.instructables.com/member/WillLorien/) made it!

- ![Ty Euphy!! I found t...-MauroSpagnoli](https://framabag.org/camo/ae9c84eed36b30a6e8688e9afb33639b96cdad3d/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f46504a2f314939452f49584c4144484b552f46504a3149394549584c4144484b552e535155415245332e6a70673f6175746f3d77656270/)

  ### [MauroSpagnoli](http://www.instructables.com/member/MauroSpagnoli/) made it!

- ![thanks I followed yo...-Alfarouq](https://framabag.org/camo/e4261bd03b90b30047ebec1dbad6e2c6e63d8dd0/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4659552f3556574b2f4959334357574d532f4659553556574b4959334357574d532e535155415245332e6a70673f6175746f3d77656270/)

  ### [Alfarouq](http://www.instructables.com/member/Alfarouq/) made it!

- ![it seems now, i coul...-YujunM](https://framabag.org/camo/e0f85a53cce2040d9e72b0632d0787a47b1b5225/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4651352f525236352f4a385548333653572f465135525236354a385548333653572e535155415245332e6a70673f6175746f3d77656270/)

  ### [YujunM](http://www.instructables.com/member/YujunM/) made it!

- ![I made it! I like to...-Martin Balák](https://framabag.org/camo/bc37eeb6cf834b19e7bcd94a6d19a640b8ae54dc/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4630552f425758322f485848515a5a314e2f46305542575832485848515a5a314e2e535155415245332e6a70673f6175746f3d77656270/)

  ### [Martin Balák](http://www.instructables.com/member/Martin+Balák/) made it!

- ![I also keep getting ...-mjohn5](https://framabag.org/camo/e7972bf552e3f110ddae402f4d9ee142de651f39/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4654572f4a554a382f4a3241573930484c2f4654574a554a384a3241573930484c2e535155415245332e6a70673f6175746f3d77656270/)

  ### [mjohn5](http://www.instructables.com/member/mjohn5/) made it!

- ![hi-Artclonicc](https://framabag.org/camo/ef86ce5980f864a96e9e375b0d2c8a66c32d89f2/68747470733a2f2f7777772e696e73747275637461626c65732e636f6d2f7374617469632f64656661756c74494d472f64656661756c742e535155415245332e706e673f6175746f3d77656270/)

  ### [Artclonicc](http://www.instructables.com/member/Artclonicc/) made it!

- See 28 more that made it

## Recommendations

- [![Arduino GoPro Wifi Control](https://framabag.org/camo/ba00cac42a0f8eb28825c437a6231712d377024a/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4643442f4e37494c2f4a494f5541394a312f4643444e37494c4a494f5541394a312e52454354414e474c45312e6a70673f6175746f3d77656270/)](http://www.instructables.com/id/Arduino-GoPro-Wifi-Control/)
  ### [Arduino GoPro Wifi Control](http://www.instructables.com/id/Arduino-GoPro-Wifi-Control/)

  by [randofo](http://www.instructables.com/member/randofo/) in [Technology](http://www.instructables.com/technology/)
- [![Stained Glass Blue Suncatcher](https://framabag.org/camo/ef6eb30de67bbd36ee8e53a3fba6f8cdb0e7f18b/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4649552f594356342f4a49554a54564c372f464955594356344a49554a54564c372e52454354414e474c45312e6a70673f6175746f3d77656270/)](http://www.instructables.com/id/Stained-Glass-Blue-Suncatcher/)
  ### [Stained Glass Blue Suncatcher](http://www.instructables.com/id/Stained-Glass-Blue-Suncatcher/)

  by [Hamihon](http://www.instructables.com/member/Hamihon/) in [Art](http://www.instructables.com/craft/art/)
- [![D4E1 - Artmakers : Marble Painter 1.3](https://framabag.org/camo/fb3ecffdc5218a90a201e92d4a361e3fbc557c5c/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f46385a2f4750504b2f4a49345543335a462f46385a4750504b4a49345543335a462e52454354414e474c45312e6a70673f6175746f3d77656270/)](http://www.instructables.com/id/D4E1-Marble-Painter-13/)
  ### [D4E1 - Artmakers : Marble Painter 1.3](http://www.instructables.com/id/D4E1-Marble-Painter-13/)

  by [Babette_Hendryckx](http://www.instructables.com/member/Babette_Hendryckx/) in [Art](http://www.instructables.com/craft/art/)
- [![3D CAM and CNC Class](https://framabag.org/camo/1d0a74ff9a1560ddb760f6b3c98b26312f109bd8/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f464e522f5054384a2f4a4459555145434c2f464e525054384a4a4459555145434c2e52454354414e474c45312e6a70673f6175746f3d77656270/)](http://www.instructables.com/class/3D-CAM-and-CNC-Class/)
  ![3D CAM and CNC Class](https://framabag.org/camo/20bd82359a69a92a8aabb2a4e52c9ae069425d5e/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4659472f4c4854312f495630414b46524c2f4659474c485431495630414b46524c2e535155415245322e6a70673f6175746f3d77656270/)
  ### [3D CAM and CNC Class](http://www.instructables.com/id/3D-CAM-and-CNC-Class/)

  618 Enrolled

&nbsp;

- ### Clocks Contest

  [![Clocks Contest](https://framabag.org/camo/6a31b4e26e3bbdcd6de79b113acef9378ce2d699/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4631472f483454512f4a484b54553656362f463147483454514a484b54553656362e4d454449554d2e6a70673f6175746f3d77656270/)](http://www.instructables.com/contest/clocks2018/)

- ### Oil Contest

  [![Oil Contest](https://framabag.org/camo/582d3c5dbdb616962187fc1276a16ea151bcec2f/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4644432f4e4534392f4a484b54545555442f4644434e4534394a484b54545555442e4d454449554d2e6a70673f6175746f3d77656270/)](http://www.instructables.com/contest/oil/)

- ### Stick It! Contest

  [![Stick It! Contest](https://framabag.org/camo/748498f33d6530c2a17739c481e29e002d6b54d1/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4658592f4e5356542f4a484b54553337592f4658594e5356544a484b54553337592e4d454449554d2e6a70673f6175746f3d77656270/)](http://www.instructables.com/contest/stickit/)
