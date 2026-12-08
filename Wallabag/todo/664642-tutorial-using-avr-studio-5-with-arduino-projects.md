---
title: "Tutorial: Using AVR Studio 5 with Arduino projects"
url: "http://www.engblaze.com/tutorial-using-avr-studio-5-with-arduino-projects/"
domain: "www.engblaze.com"
created_at: "2017-05-23T02:18:27+0200"
updated_at: "2017-05-23T02:18:27+0200"
language: ""
reading_time: 15
wallabag_id: 664642
status: unread
tags: []
---

# Tutorial: Using AVR Studio 5 with Arduino projects

Source : [www.engblaze.com](http://www.engblaze.com/tutorial-using-avr-studio-5-with-arduino-projects/)

![AVR Studio Welcome Page](https://framabag.org/camo/0889f109a32cd63c9b0388561a5145ac4bf03d0d/687474703a2f2f7777772e656e67626c617a652e636f6d2f77702f77702d636f6e74656e742f75706c6f6164732f61767273747564696f2e6a7067/ "AVR Studio")

**Note:** This tutorial has been replaced with an [updated version](http://www.engblaze.com/tutorial-using-atmel-studio-6-with-arduino-projects/ "Tutorial: Using Atmel Studio 6 with Arduino projects") that covers the same topic with Atmel Studio 6. Studio 6 makes a lot of improvements over the prior version, so there’s really no reason not to upgrade unless you have a very specific need. We’ve also incorporated a lot of fixes, tips, and great user feedback. Check it out here:

This article explains, step-by-step, how to set up the [AVR Studio 5 IDE](http://www.atmel.com/microsite/avr_studio_5/ "Atmel AVR Studio 5") for use with Arduino projects.  It also includes some background on the pros and cons of working with AVR Studio, notes on general setup for working with Atmel devices, and a few other tips we’ve picked up along the way.  Feel free to skip around to the sections that interest you.  

## Introduction

My my, what a temperamental beast we are.  [AVR Studio 5](http://www.engblaze.com/tutorial-using-avr-studio-5-with-arduino-projects/www.atmel.com/microsite/avr_studio_5/default.asp "Atmel AVR Studio 5") is an Integrated Development Environment (IDE) fresh off the presses from Atmel in 2011.  On paper, it seems like a great value.  A single dev environment for all AVR’s, integrated avr-gcc toolchain, and much of the functionality of Microsoft Visual Studio, all for the low, low price of free.  The question: does it live up to all of these claims in reality?

The answer: well, partially.  The environment is quite well done, with a modern interface and some of the niceties you may be used to such as auto-complete and some nifty function and solution explorers.  However, it seems Atmel has taken a few steps backward since the release of AVR Studio 4.  Getting projects to build and link correctly can be quite the adventure, and the integrated toolchain caused more problems that it’s worth, at least in our testing.  Overall, it’s a nice upgrade from the relatively ancient AVR Studio 4, and a good alternative to Eclipse and other IDE’s available for AVR.  Just don’t expect it to run smoothly until you learn the ins and outs.

## Why should I switch?

A primary use case for AVR Studio has always been to serve users that have grown out of the integrated Arduino IDE.  The Arduino IDE does so much under the hood that it can actually be quite limiting for experienced programmers.  *All* compiler warnings are suppressed, without even the option to display them?  Really?  As much as we love Arduino, the EngBlaze team would like to meet the person who made that design decision and give them a stern talking to.  Beyond that, there are really no debugging capabilities whatsoever (Serial.println() after every statement doesn’t count), and not much flexibility in configuration or build options.

AVR Studio is a huge step up from those limitations, but for many, making the switch cold turkey is just that: a huge step.  If you have a big project, porting the entire thing to pure C can be a daunting task.  Plus, some of those Arduino libraries are just so darn *convenient*. Software serial, anyone?  Ethernet capability?  Aw yeah.

So why not have the best of both worlds?  Arduino is basically a wrapper on top of C/C++ anyway, so technically, it’s possible to combine any Arduino sketch or library with your own custom code.  The trick is in setting up your project properly.  Here are the steps to create a fully functional Arduino project in AVR Studio 5.  Once accomplished, you can keep access to the huge Arduino user-contributed code library, but enjoy all the features of advanced AVR and a real IDE.  

## Preparing AVR Studio and the Arduino core library

1.  First, a few preparation steps.  This tutorial assumes you have AVR Studio installed already.  To start, you need to install the C++ extension for AVR Studio.  You’ll find it under **“Tools”-\>”Extension Manager”-\>”Online Gallery”**.  Install, restart, and you’re good to go.
2.  Next, you’ll need to give AVR Studio access to the Arduino core library, which is hidden by the Arduino IDE by default.  Take the Arduino project you’re looking to convert (or any Arduino project) and compile it.  Then, starting in your Windows user folder, enter the AppData folder, then Local, then Temp.  AppData is hidden by default, so change this if needed in **Windows Explorer-\>”Folder and Search Options”-\>”View”- \>”Show hidden files and folders”**.  On Windows Vista or 7, the path should look like this:  **C:/Users/\<MyUser\>/AppData/Local/Temp/**
3.  Find a folder called “buildxxxxxxxx.tmp” where “xxxxxxxxx” is a long string of numbers.  This is where the Arduino IDE stores all of its compiled code before flashing it to your chip.  The file you’re looking for is called “core.a”; that’s the core Arduino library.  Copy it and paste it into your development folder or somewhere you’ll remember (for example: C:/arduino/).  Next, rename “core.a” to “libcore.a” so that AVR Studio recognizes it as a standard library.
4.  If you’re converting an existing project called \<project name\>, open the \<project_name.cpp\> file from the bldxxx.tmp directory in a text editor.  You can simply copy and paste this code into your AVR Studio project to speed things up in a minute.
5.  Sweet, we’re ready to switch environments.  Open AVR Studio and create a new AVR Studio C++ executable project.  Remember to name it in the wizard that pops up, because it’s a pain to rename a project later.
6.  Copy and paste the source code from the compiled .cpp file you opened earlier into the project’s main .cpp file.  You can also copy/paste the source from your Arduino .pde sketch.  The first option is easier because it includes necessary function prototypes that the Arduino IDE automatically generates, while in the latter case you must add them yourself.  In either case, you have to have these prototypes, or else the compiler will complain that every single function is “not declared in this scope” when you try to build your project.  This is one of those things that the Arduino IDE hides from you.  Adding your own prototypes is a no brainer once you’re used to it, and it can actually save headache because automatic generation can cause problems in more advanced projects.  You’ll also need to `#include "WProgram.h"` if it’s not there already, or `"Arduino.h"` instead if you’re using Arduino 1.0.

## Compiler and linker setup

![Project toolchain and build properties in AVR Studio](https://framabag.org/camo/a40cf1faabc2cec3db8c85418bcfbeb468f40074/687474703a2f2f7777772e656e67626c617a652e636f6d2f77702f77702d636f6e74656e742f75706c6f6164732f6176722d73747564696f2d70726f6a6563742d70726f706572746965732e6a7067/ "avr-studio-project-properties")

1.  Now we have to tackle proper compiler setup and linking.  Go to **“Project”-\>”\<ProjectName\> Properties”** (or press **Alt-F7**), then click on **“Toolchain”**.  We need to setup a bunch of compiler options here.  In the left-hand menu, under **“AVR/GNU C++ Compiler”**, click on **“Symbols”**.  You’ll need to define your CPU speed for the compiler, so add `"F_CPU=16000000L"` to **“Defined symbols”**, where the number is changed accordingly for your chip (e.g. F_CPU=8000000L for a 8Mhz chip, etc).  *Note: As CraigKC points out in the comments, you may also want to add  a symbol for your Arduino version, e.g. `"ARDUINO=100"`.  This may help with compatibility when using libraries from the recent Arduino 1.0 release, but it won’t hurt if you add it to a project using an older version.  You can then change it to match any future versions*.
2.  Next, click on **“Directories”** immediately under **“Symbols”**.  Add the directory for the Arduino hardware core source code, which will be in your Arduino install directory (for example: C:arduino-0022hardwarearduinocoresarduino).  Make sure all paths are non-relative.
3.  Add the folders for any Arduino libraries you want to include in your project (SoftwareSerial, Ethernet, etc.).
4.  Click on **“Optimization”** immediately under **“Directories”**.  Choose **“Optimize for size”** under **“Optimization Level**“.  Add `"-fdata-sections"` under “other optimization flags”, and check the box for “prepare functions for garbage collection”.  Next, click on **“Miscellaneous”** in the same list, and add “-fno-exceptions” to the **“Other flags”** field.  Keep in mind that the Arduino IDE keeps all other optimization flags off – feel free to leave the other default boxes in “Optimization” checked as they may improve program size, but if you’re having build problems, try turning them off.
5.  Still in Toolchain options, go to **“AVR/GNU C++ Linker”-\>”Libraries”-\>”Library Search Path”** and add the path to libcore.a that you renamed earlier.
6.  Click on ****“AVR/GNU C++ Linker”-\>**“Optimization”**, and check the box for  **“Garbage Collect unused sections (-Wl, –gc-sections)”**.  This ensures that the linker will leave out unused portions of the library, keeping your final code size down.  *(Thanks to CraigKC in the comments for the tip!)*
7.  Below the **“Optimization”** tab, click on **“Miscellaneous”**, and add “-Wl,-lcore  -Wl,-lm” to the **“Other linker flags”** field.  This tells the compiler to link libcore.a and also libm.a, the avr-gcc math library, which is needed by certain Arduino functions.
8.  We’re almost done!  Here’s where AVR Studio gets ornery.  Technically, we should be about ready to build our project.  At compile time, AVR Studio constructs a nicely formatted Makefile for us that tells the compiler what to do.  If you’ve ever messed with Makefiles before, you know how valuable this is – we’re talking depression-avoiding, marriage-saving, homicide-preventing valuable.  However, it doesn’t quite get things right.  Go ahead and try to compile by hitting **F7** to build your project, so that AVR Studio builds our Makefile.  You should get “undefined function” errors for every single Arduino function in your project; this is OK.  These errors are because AVR Studio puts the link to libcore.a in the wrong place, so the linker doesn’t find it when it needs it.
9.  To fix this, we need to click on the “Build” tab in our project options, and check **“Use external Makefile”**.  Browse to the Debug subdirectory in your AVR Studio project folder, and choose the “Makefile” there.  This is the same automatically generated Makefile as before, but by specifying it externally, AVR Studio won’t automatically edit it anymore.  Open that Makefile in an editor and find the lines below `"# AVR/GNU C/C++ Linker"`.  You’ll see a command to avr-g++.exe followed by a lot of flags, including the `"-Wl,-lcore  -Wl,-lm"` you specified earlier.  Cut `"-Wl,-lcore  -Wl,-lm"` and paste it to the end of that command line, normally just after the “\$(LIBS) variable.
10. Remember, if you change compiler or toolchain options, you’ll need to uncheck **“Use external Makefile”**, build your project so that AVR Studio generates a new Makefile, then repeat Step 9 to get your build working again.  This is a known bug in Studio 5 but the fix takes only a couple of seconds, so it’s not too bad.**  
    **
11. One last thing.  Now that our compiler is all set, we also need to add the .cpp source files for all of our linked libraries to the project.  We can do this by going to **“Project”-\>”Add Existing Item”**, and finding the Arduino hardware core .cpp files.  Select them, but instead of clicking “Add”, click the small arrow next to it, and click **“Add as link”**.  You’ll notice the file show up in your Solution Explorer with a small shortcut icon next to it.  At a minimum, you’ll need to do this for `Print.cpp`, `WString.cpp`, and `HardwareSerial.cpp` if you’re using them, and any other core libraries used by your project.  You’ll also have to link to any custom libraries you’re using.  I’m not sure why AVR Studio makes you include these headers, link to the files in the compiler, *and* link to them in the project, but it does.  If any readers know a better way to do this, let me know.

## Build your project

1.  At last… at this point, your environment should be completely set up.  Hit **F7** to build your solution and watch the output.  Is it successful?  If so, awesome.  If not, take a look at the errors to see if there’s a problem with the code or if it’s likely a problem with the linked files.  Also take a look at the beautiful new world of compiler warnings you’ve uncovered.  If your project is at all complex and you’ve only compiled using the Arduino IDE previously, you’ll likely have at least a few warnings.  These warnings won’t necessarily break your program, but they could.  Eliminating them usually means you’re following best practices.  There are a few warnings generated by the Arduino core libraries – if you’re feeling adventurous you can alter that code, but everything will work fine if you leave them alone.

## Configure AVRDude to flash your compiled code

1.  Once you have a successful build, you have to get it onto your device.  Luckily, you can do this with the exact same hardware that you use with the Arduino IDE.  Arduino uses the avrdude utility to flash via serial, and we’ll do the same.  We just have to tell AVR Studio what options to use.  Click on **“Tools”-\>”External Tools…”**, then click **“Add”** in the window that pops up.
2.  If you’re using a USB to Serial cable like most Arduino boards do, note which COM port it uses and make the title something like “Usb to Serial Programmer: COM10” as the Title.
3.  In the **“Command”** field, put the path to avrdude.exe in your Arduino installation.  For example: `"C:/arduino-0022/hardware/tools/avr/bin/avrdude.exe"` (quotes removed).
4.  In “Arguments”, paste this line: `-CC:/arduino-0022/hardware/tools/avr/etc/avrdude.conf -v -v -patmega328p -cstk500v1 -P\.COM10 -b57600 -D -Uflash:w:"$(ProjectDir)Debug$(ItemFileName).hex":i`   Edit the path to your Arduino installation and change the COM port, chip target, and baud rate if necessary (ATMega328’s need 57600 baud, older ATMega168’s flash at 19200).  The rest of the flags are the exact same as the Arduino IDE uses.  The “-v” flags control the level of verbosity – feel free to play with this parameter.  You can include up to four “-v”s (which logs every serial byte transmitted, woohoo!), but we’ve found that two flags provide enough information without being overwhelming.  Note: if you have any trouble with this step, go back to the Arduino IDE and flash a project in verbose mode by holding Shift while you press the “Upload” button.  This will display all of the command line output in the bottom status window, and you can see exactly what command your system is using to call avrdude.exe.  Edit accordingly for the AVR Studio options.  You may also want to check the **“Use Output window”** box so you can see the results of the flash; otherwise AVRDude will open a command window and close it the moment it’s done.

## Flash!

1.  Boo yah.  Go back to your project and click on the **“Tools**” menu; there should now be a new menu item for your **“USB to Serial Programmer”**.  Make sure your Arduino is connected to your computer, then click that item.  You should see AVRDude open up in your output window, then a whole bunch of serial data fly by as it transfers to your device.  Look for the “AVRDude is done.  Thank you!” message after a successful flash.

A lot of this prep work only needs to be done once.  You’ll need to set up the toolchain properly for each project you create, but now that you have the Arduino core library and some practice, things go much quicker the 2nd time.  The AVRDude setup is universal and can be reused for every project.

You’re done!  You now have an Arduino with a fully working project, and a huge amount of new development possibilities ahead of you.  Explore AVR Studio and everything it has to offer, you’ll be impressed.  The AVR Simulator and step-through debugging are absolutely priceless when you’re working on a complex project, and you can now mix Arduino and avr-libc code to your hearts content.  

## Final Notes:

1.  In some cases, your build may produce ‘cxa_pure_virtual()’ errors.  This is due to a missing error handling function for pure virtuals in C++, but we can provide it ourselves:  add

        extern "C" void __cxa_pure_virtual() { while (1); }

    to your main source file.  This function doesn’t do much, but from what we’ve read these errors can safely be ignored, so we just provide a dummy function to make the compiler happy.  You could also place this in a `"pure_virtual.cpp"` file and then include it in every new project.

2.  Atmel has released [AVR Studio 5.1 Beta](http://www.atmel.com/dyn/products/tools_card.asp?category_id=163&family_id=607&subfamily_id=1965&tool_id=17433 "Atmel - AVR Studio 5.1 Beta") as of December 2011.  They haven’t been very forthcoming about the update, but there is definitely a new avr-gcc toolchain and a new AVR Software Framework. Early reports suggest that debugging has been improved as well.  Beta software comes with the usual disclaimers, but 5.1 *may* fix some of the idiosyncrasies described in this tutorial.  We’ll provide an update once we have more experience with the changes.

3.  EngBlaze has had mixed results with the included AVR Studio toolchain.  If you have problems with it (in particular, we had strange errors related to “math.h”), you may want to try using the WinAVR toolchain instead, as it’s been around longer and has more testing under its belt.  You can download the latest version of WinAVR here: [WinAVR downloads](http://sourceforge.net/projects/winavr/files/WinAVR/ "WinAVR - Sourceforge downloads").  Install it.  In AVR Studio, go to **“Tools”-\>”Options”-\>”AVR Toolchain”-\>”GCC 8-bit”**, then change the C/C++ folder path to your WinAVR bin directory: for example: “C:WinAVR-20100110bin”.  Once we did this, we had no more difficulty.

4.  Are you looking for a cross platform solution?  You won’t find it here, as AVR Studio is Windows only.  If that’s alright with you, full steam ahead, but otherwise, you may want to look at [Eclipse](http://www.eclipse.org/ "Eclipse") as a full-featured, cross-platform IDE.  AVR Studio has some features that Eclipse doesn’t (the AVR Simulator is huge, among other things), but the latter is no slouch.  The Eclipse setup process is similar and is outlined in great detail on the [Arduino website](http://www.arduino.cc/playground/Code/Eclipse#AVR_GCC_toolchain "AVR/GCC toolchain setup with Eclipse for Arduino").

## Further reading

[Smiley’s Workshop](http://smileymicros.com/blog/ "Smiley's Workshop"), a site dedicated to AVR programming and projects, has a [comprehensive article](http://smileymicros.com/blog/2010/10/03/42/ "Smiley's Workshop - Moving beyond Arduino") on switching from the Arduino IDE to AVR Studio.  It’s a bit older and discusses AVR Studio 4 instead of 5, but is excellent background reading if you’re still trying to wrap your head around everything.
