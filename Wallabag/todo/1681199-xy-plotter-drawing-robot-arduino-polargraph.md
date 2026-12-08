---
title: "XY Plotter Drawing Robot | Arduino | Polargraph"
url: "http://www.instructables.com/id/XY-Plotter-Drawing-Robot-Arduino-Polargraph/"
domain: "www.instructables.com"
created_at: "2018-06-28T16:33:03+0200"
updated_at: "2018-06-28T16:33:03+0200"
language: "en"
reading_time: 5
wallabag_id: 1681199
status: unread
tags: []
---

# XY Plotter Drawing Robot | Arduino | Polargraph

Source : [www.instructables.com](http://www.instructables.com/id/XY-Plotter-Drawing-Robot-Arduino-Polargraph/)

## Step 1: Required Hardwares

Arduino Board -- [http://bit.ly/2xt9MVk](http://bit.ly/2xt9MVk)

L293D Motor Shield -- [http://bit.ly/2H7vmy9](http://bit.ly/2H7vmy9)

L293D Motor IC -- [http://bit.ly/2J4N3jD](http://bit.ly/2J4N3jD)

17 Stepper Motor -- [http://bit.ly/2J0xqhf](http://bit.ly/2J0xqhf)

Servo Motor -- [http://bit.ly/2JfGtuj](http://bit.ly/2JfGtuj)

GT2 Pulley 16 Teeth Set -- [http://bit.ly/2H9DoXq](http://bit.ly/2H9DoXq)

GT2 Rubber Belt (5M) -- [http://bit.ly/2Lfc0tJ](http://bit.ly/2Lfc0tJ)

DC Power Supply -- [http://bit.ly/2sotn4i](http://bit.ly/2sotn4i)

Adapter Power Supply -- [http://bit.ly/2syTLHA](http://bit.ly/2syTLHA)

Board Marker Pen -- [https://goo.gl/vP6jkm](https://goo.gl/hXXej5)

Jumper Wires -- [http://bit.ly/2J6de9E](http://bit.ly/2J6de9E)

Lead Weight -- [https://goo.gl/vP6jkm](https://goo.gl/ryGu9H)

Anet® A8 3D Printer -- [http://bit.ly/2J18Ahn](http://bit.ly/2J18Ahn)

**3D Printer not Available**

Stepper Mounting Bracket -- [https://goo.gl/EEjirC](https://goo.gl/EEjirC)

CD for Gondola

**Arduino Starter Kit and Supplies (Optional):**

Arduino Basic Learning Starter Kit \#01 -- [http://bit.ly/2sxyG0v](http://bit.ly/2sxyG0v)  
Arduino Basic Learning Starter Kit \#02 -- [http://bit.ly/2Lf5ToV](http://bit.ly/2Lf5ToV)

Arduino Basic Learning Starter Kit \#03 -- [https://amzn.to/2sqQ47X](https://amzn.to/2sqQ47X)

Mega 2560 Ultimate Starter Kit with Tutorial -- [https://amzn.to/2Jkdtl7](https://amzn.to/2Jkdtl7)

----------------------------------------------------------

Sensor Module Kit For Arduino \#01 -- [http://bit.ly/2JanxK7](http://bit.ly/2JanxK7)

Sensor Module Kit For Arduino \#02 -- [http://bit.ly/2J93QCg](http://bit.ly/2J93QCg)

----------------------------------------------------------

Arduino Board & SCM Supplies \#01 -- [http://bit.ly/2J2AFF7](http://bit.ly/2J2AFF7)

Arduino Board & SCM Supplies \#02 -- [http://bit.ly/2Hb1NvD](http://bit.ly/2Hb1NvD)

## Step 2: 3D Models - Plotter Gondola and Stepper Bracket

- You can find many models on the [Thingiverse](https://www.thingiverse.com/) platform.
- Links of the models used in this project as below.

Gondola 3D Model -- [https://goo.gl/cu7ry7](https://goo.gl/cu7ry7)

Stepper Mounting Bracket 3D Model -- [https://goo.gl/1yLiZh](https://goo.gl/1yLiZh)

- If a 3D printer is not available, you can use a CD for create the Gondola

## Step 3: Assembly of the Gondola, Stepper Motors and Servo

- Belts connect to the Gondola. (Adjust the length of the belts according to size of your board.)
- Servo motor connect to the Gondola
- Assembly the mounting brackets to the stepper motors.
- Attach a weight to the empty end of the belts (I used 4xAA batteries for weight.)

## Step 4: Assembly All Parts on the Board

- Fix the stepper motors to the upper right and upper left corner of the board.
- Fiz the servo motor and pen to the gondola.
- Connect enough weight to the empty en of the belts.
- Also use a weight to hang the gondola down. (This weight may be coins or batteries.)

## Step 5: Machine Dimensions

- Remember that your machine size is NOT the same as your surface siz.
- Your PAGE or drawing AREA size will be smaller.
- Machine Width:

This is the distance between two closest points on the sprockets (between two pulleys).

- Machine Height:

This is the distance from the sprocket axis to bottom of your drawing (board) area.

- Home Point:

This is a magic point marked on the centerline, exactly 120mm (12cm) down from the top edge of your machine.

- Keep the dimensions of your machine. We will use these values in the software section.

## Step 6: Connections

- We use a high-torque stepper motors with the L293D motor driver, so the L293D integration overheated.
- We should upgrade the L293D motor driver before connecting. You can watch the following tutorial for this.

Tutorial - [L293D Motor Shield Upgrade for the High-Torque Stepper Motor](https://youtu.be/r2uwmEsIuLA)

- After L293D upgrade, make connections according to the circuit diagram above.

## Step 7: Source Code and Polargraph

- Download and install Processing version 1.5.1 -- [https://processing.org/download/](https://processing.org/download/)

- Download and install Arduino IDE version 1.0.5 -- [https://www.arduino.cc/en/Main/OldSoftwareReleases](https://www.arduino.cc/en/Main/OldSoftwareReleases)

- Finally, download the following compressed file for Polargraph 1.2 and its libraries.

- Copy the libraries to be used for the Arduino source code. (Copy the libraries in the Polargraph libraries folder to the Arduino libraries folder.)

- Find the source code to use for the Arduino. (Open the cource code in the Polargraph/ arduino-source/ polargraph_server_a1 folder.)

- Upload the polargraph_server_a1.ino source code to the Arduino.

- Then open the Processing software. Find the SketchBook folder from file / preferences/ sketchbook/ location

- Find the Processing libraries in the Polargraph folder. Copy all the library folders in this folder into the libraries folder in the Processing Sketchbook folder.

- Move the Polargrapcontroller folder inside the Polargraph folder/ processing-source/ folder into the sketchbook folder.

**Define first settings - Machine dimensions**

- Open Processing. Then open polargraphcontroller (file -\> sketchbook -\> polargraphcontroller)
- Run the program by pressing the Run button.
- Enter the Setup section from the tool bar.
- Adjust the size between two pulleys on the Machine Width
- Adjust the Machine Height (height between the pulleyand the end of the panel)
- After machine dimensions, adjust the size the area you will draw. (If ou will draw on an A4 paper, set the A4 size.)
- Then, first clicthe Center Page and then set the Page Pos Y value 120.
- Secondly click Center Home Point and set Home Pos Y value 120.

**Stepper motor and pulley settings**

- Set the MM Per Rev value according to the pulley and belt you are using. For example, if the belt is GT2 the lue is 2mm. If the pulley has 16 teeth, 2x16 = 32mm. So, the belt will advance 2mm each turn.
- Adjust Steps Per Rev according to the stepper motor type. For example, if te step angle of the used stepper motor is 1.8 degrees the value is 200 steps. This value is adjust to 400 because dual motor is used.

**Servo motor (Pen) settings**

- Pen Up Position and Pen Down Position values are the operating angle of the servo motor.
- Click Serial Port and select Arduino's port from the list of connected devices.
- When the correct port is selected, the 'No Serial Connection' display will turn GREEN and the port number to which it is CONNECTED will be displayed.
- Click on 'Command Queue' and command transmission is activated.
- Click Upload Lift Range, then click Test Lift Range and test the servo motor angle.

**Last Settings - Upload vector image and start the print**

- Save your setting. Load your setting every time you turn on the program.
- Click the Input tab and switch to the main screen of the program.
- Then we will anually set the gondola for 'Set Home' manually. Move the gondola by manually and move it to the previously defined home point. The gondola must be adjusted this way before each drawing before clicking 'Set Home'.
- After this adjustment is done, Set Home and Set Pen Position are clicked.
- Click Set Area to specify your drawing are. Then click Set Frame to Area to make all necessary settings for drawing.

**Draw Vector**

- Find any vector drawing image. Convert image to the SVG format from any converter platform.
- After select Load Vector from program. Adjust image size with Resize Vector. Move the image to the desired area with Move Vector. Then adjust the area to be printed with Select Area and Set Frame to Area.
- Finally, click the Draw Vector command to start the machine.

#### Attachments

## 2 People Made This Project!

- ![I like your design. ...-JohnW539](https://framabag.org/camo/c8544e4e2957ebba774e295e8079213f0d95796c/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4654512f4c4853342f4a41494a473737432f4654514c4853344a41494a473737432e535155415245332e6a70673f6175746f3d77656270/)

  ### [JohnW539](http://www.instructables.com/member/JohnW539/) made it!

- ![Hello.I made this ma...-ubiube](https://framabag.org/camo/4f2d0e26716de101c05a1b63e5d68285776aef83/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f464d422f4a3638562f4a4434554e354c4d2f464d424a3638564a4434554e354c4d2e535155415245332e6a70673f6175746f3d77656270/)

  ### [ubiube](http://www.instructables.com/member/ubiube/) made it!

## Recommendations

- [![DIY Bluetooth Speaker With Powerbank](https://framabag.org/camo/a701501e87340ed926a1904bd4ab15f3fbc842c2/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4630362f49544a412f4a494b4a56495a312f46303649544a414a494b4a56495a312e52454354414e474c45312e6a70673f6175746f3d77656270/)](http://www.instructables.com/id/DIY-Bluetooth-Speaker-With-Powerbank/)
  ### [DIY Bluetooth Speaker With Powerbank](http://www.instructables.com/id/DIY-Bluetooth-Speaker-With-Powerbank/)

  by [Surajit Majumdar](http://www.instructables.com/member/Surajit%20Majumdar/) in [Technology](http://www.instructables.com/technology/)
- [![Arduino GoPro Wifi Control](https://framabag.org/camo/ba00cac42a0f8eb28825c437a6231712d377024a/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4643442f4e37494c2f4a494f5541394a312f4643444e37494c4a494f5541394a312e52454354414e474c45312e6a70673f6175746f3d77656270/)](http://www.instructables.com/id/Arduino-GoPro-Wifi-Control/)
  ### [Arduino GoPro Wifi Control](http://www.instructables.com/id/Arduino-GoPro-Wifi-Control/)

  by [randofo](http://www.instructables.com/member/randofo/) in [Arduino](http://www.instructables.com/technology/arduino/)
- [![Acoustic Radar Display](https://framabag.org/camo/27c9dde40c53631c5d891159e1eccb959aef9238/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4636392f4351504d2f4a4945553542354b2f4636394351504d4a4945553542354b2e52454354414e474c45312e6a70673f6175746f3d77656270/)](http://www.instructables.com/id/Acoustic-Radar-Display/)
  ### [Acoustic Radar Display](http://www.instructables.com/id/Acoustic-Radar-Display/)

  by [lingib](http://www.instructables.com/member/lingib/) in [Arduino](http://www.instructables.com/technology/arduino/)
- [![Arduino Class](https://framabag.org/camo/4954e4d9bb9009c4cdff2026ef3e82af6bdba2be/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4656522f483946562f4a31575732554f562f465652483946564a31575732554f562e52454354414e474c45312e6a70673f6175746f3d77656270/)](http://www.instructables.com/class/Arduino-Class/)
  ![Arduino Class](https://framabag.org/camo/89fe79e9d2e079595be38236288fab6429741aa2/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f464d4a2f464d47352f494d5a36354b39352f464d4a464d4735494d5a36354b39352e535155415245322e6a70673f6175746f3d77656270/)
  ### [Arduino Class](http://www.instructables.com/id/Arduino-Class/)

  70,070 Enrolled

&nbsp;

- ### Stick It! Contest

  [![Stick It! Contest](https://framabag.org/camo/748498f33d6530c2a17739c481e29e002d6b54d1/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4658592f4e5356542f4a484b54553337592f4658594e5356544a484b54553337592e4d454449554d2e6a70673f6175746f3d77656270/)](http://www.instructables.com/contest/stickit/)

- ### Oil Contest

  [![Oil Contest](https://framabag.org/camo/582d3c5dbdb616962187fc1276a16ea151bcec2f/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4644432f4e4534392f4a484b54545555442f4644434e4534394a484b54545555442e4d454449554d2e6a70673f6175746f3d77656270/)](http://www.instructables.com/contest/oil/)

- ### Clocks Contest

  [![Clocks Contest](https://framabag.org/camo/6a31b4e26e3bbdcd6de79b113acef9378ce2d699/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4631472f483454512f4a484b54553656362f463147483454514a484b54553656362e4d454449554d2e6a70673f6175746f3d77656270/)](http://www.instructables.com/contest/clocks2018/)
