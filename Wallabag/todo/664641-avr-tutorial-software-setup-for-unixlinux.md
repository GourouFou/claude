---
title: "AVR Tutorial - Software setup for Unix/Linux"
url: "http://www.ladyada.net/learn/avr/setup-unix.html"
domain: "www.ladyada.net"
created_at: "2017-05-23T02:18:27+0200"
updated_at: "2017-05-23T02:18:27+0200"
language: ""
reading_time: 6
wallabag_id: 664641
status: unread
tags: []
---

# AVR Tutorial - Software setup for Unix/Linux

Source : [www.ladyada.net](http://www.ladyada.net/learn/avr/setup-unix.html)

Here is a 'generic' step-by-step to getting an AVR development platform going on your computer using the free AVR toolchain (avr-gcc, avr-libc and avrdude) Pretty much every project uses this toolset so its a good way to get going.

Every Linux/Unix distribution is slightly different. This particular example is for Ubuntu but should be easily adaptable to your OS.

I use the photos from the old Mac OS X setup but dont let that confuse you.

You can also [try this nifty python script](http://chip.dfci.harvard.edu/~ghall/avr/avr-toolchain.py), which does it all for you. However, I havent tried it and your mileage may vary.

**Please note! This is a very generic tutorial which will work on any Unix type OS. Its long and tedious and will get you the bleeding-edge development environment for advanced hackers. If you have a modern PC with, say, Ubuntu, you can probably get ready made packages for all this stuff! Check your distribution's package library for avr-gcc and avrdude!**

Comments? Suggestions? Post to the [forum](http://www.ladyada.net/forums/)!

99% of Unix distros have **/usr/local/bin** in the default \$PATH. But if it isn't then you can use this technique to add it.

Open up a **Terminal** or **xterm** program, you'll be using this to do most of this stuff. In Ubuntu its under "Applications"

In the new Terminal window, type in **echo \$SHELL** and press return

If the output is /bin/bash then type the following command:  
echo 'PATH=\$PATH:/usr/local/bin' \>\> ~/.bash_profile  
all on one line. Press return.

If the output is /bin/csh or /bin/tcsh then type the following command:  
echo 'set path = (\$path /usr/local/bin)' \>\> ~/.cshrc  
all on one line. Press return.

Close any **Terminal** windows and open up a new one. This makes sure the .bash_profile or .cshrc is reloaded. Now type in **echo \$PATH** (for bash) or **echo \$path** (for t/csh) you should get something like the following:

![echopath.gif](https://framabag.org/camo/3aa3b231a3ba4199543e7c09a79eea95a4d18ba3/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f6176727475746f7269616c2f6563686f706174682e676966/)

The important thing is that somewhere in the line of text you see **/usr/local/bin**

[These instructions are just a mirror of the ones here](http://avrwiki.com/wiki/index.php/Building_AVR_GCC)

**Step 1. Download and install the developer tools**

You'll need the following packages: **flex, byacc, bison, gcc, libusb** and **libusb-dev** (for USB avr programmers)

In Ubuntu, you can just use the package manager or use the command **apt-get install flex byacc bison gcc libusb libusb-dev**

gcc is probably already installed, but just in case, get the latest version. Libusb may be in a "universal" repository. If you're not using a usb programmer (such as a AVRISP mk ii or a usbtiny) then its ok if you dont have libusb installed. Otherwise you may have to modify your repository list to include the "universal" repositories. Check out your distro's documentation on how to do this.

For some unfathomable reason, Ubuntu does not include essential headers for libc development so also **apt-get install libc6-dev**

**Step 2. Download & install binutils (an essential utility for the C compiler)**

Download the current release of binutils from : <http://www.gnu.org/software/binutils/> (you can also go [straight to the download site here)](http://ftp.gnu.org/gnu/binutils/) For these examples, we'll be using **binutils-2.17.tar.gz** but you should use whatever is most recent. Save it into your home directory, not the desktop.

![dlbinutils.jpg](https://framabag.org/camo/40d8838e34d940ce1a31e3a9682f3be403ed4894/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f6d696e69706f76332f646c62696e7574696c732e6a7067/)

Decompress the downloaded file and double click on it to decompress it (Ubuntu has a decompressor built in). You should now have a folder called **binutils-2.17** which you should drag into your Home directory (or Desktop)

![binutilshome.jpg](https://framabag.org/camo/cfe8e291b743e53c93210366883f3068c6af6962/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f6d696e69706f76332f62696e7574696c73686f6d652e6a7067/)

Open up a **Terminal** window and navigate to the binutils directory. Type: **cd binutils-2.17** \<return\> (or whatever you downloaded) then type in **ls** to verify everythings there

![binutilsls.jpg](https://framabag.org/camo/fee0a7311267366cc280d7070c43fd3b32acde01/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f6d696e69706f76332f62696e7574696c736c732e6a7067/)

Configure binutils for AVR. type: **./configure --target=avr --program-prefix="avr-"** \<return\>  
this will start a long process that will spit out a lot of text.

***![binutilsconfig.jpg](https://framabag.org/camo/a5c96a908e201ec1cb3a9cb09be5d4f101f1d984/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f6d696e69706f76332f62696e7574696c73636f6e6669672e6a7067/)***

Once its done, compile binutils. type: **make** \<return\>  
this will start an even longer compilation process

![binutilsmake.jpg](https://framabag.org/camo/bec50f5923a9399f93fa83ab205954d342bed999/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f6d696e69706f76332f62696e7574696c736d616b652e6a7067/)

  
Once that's done, install binutils. type: **sudo make install**  
You will be prompted to enter your password. Only administrators can install software thats why the password is necessary.

![installbinutils.jpg](https://framabag.org/camo/ff76cb546f6aa8fe2986099e3aa8c4d9bc23b220/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f6d696e69706f76332f696e7374616c6c62696e7574696c732e6a7067/)

  
Step 3. Download & install gcc (the C compiler)  
First, download the current release of gcc from: <http://gcc.gnu.org/mirrors.html> currently thats gcc 4.2.0 (some people argue for the 3.4.x versions that seem to optimize the code to be smaller and faster. But really, whichever you want, just make it recent)

![dlgcc42.jpg](https://framabag.org/camo/a57df4bc81f573791e0965bb571dee5984617724/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f6d696e69706f76332f646c67636334322e6a7067/)

Decompress the downloaded file and put the decompressed folder in your home directory. Open up a new **Terminal** window in your home directory, type **cd gcc-4.2.0** and then **ls** to verify its all in there.

![gccls.jpg](https://framabag.org/camo/ba882cc363569ae35c5f34d5aca6d5776f761b42/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f6d696e69706f76332f6763636c732e6a7067/)

Next, c reate another directory to install gcc into.  
type: **cd ..** *\<return\>* to go back into the home directory, then  
type: **mkdir avrgcc-4.2** *\<return\>* (substituting your gcc version for the 4.2)  
Navigate to the folder you created.  
type: **cd avrgcc-4.2** *\<return\>*  (or whatever you named your folder)  
Configure gcc for AVR.  
Type: **../gcc-4.2.0/configure --target=avr --enable-languages=c --disable-libssp**  
   (substituting the name of the folder you decompressed for the gcc-4.2.0)  
   \*\*thanks to [Seth Raphael](http://web.media.mit.edu/~raphael) for the --disable-libssp tip

![gccconfig.jpg](https://framabag.org/camo/492bac71b6d2acb528d9421cac0ceae48123eb65/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f6d696e69706f76332f676363636f6e6669672e6a7067/)

Once the configuration is done, compile gcc.  
type: **make CC="cc --no-cpp-precomp"** *\<return\>*

*Note: It seems like the **--no-cpp-precomp** may not be a good idea, if you are having problems maybe leave it off?*

This will take a long time so go have a sandwich

**![gccmake.jpg](https://framabag.org/camo/1c870eefe9765246043a84a7fcd0764d2314ccec/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f6d696e69706f76332f6763636d616b652e6a7067/)**

When its done and you've washed your plate and silverware, install gcc. type: **sudo make install** *\<return\>*  
and enter your password when prompted

![gccinstall.jpg](https://framabag.org/camo/796ea32b85cb9cb742725f1f07cf081c3333bad5/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f6d696e69706f76332f676363696e7374616c6c2e6a7067/)

  
Step 4. Download and install avr-libc (an essential C library for AVR chips)

Download the current release of avr-libc from : [http://savannah.nongnu.org/projects/avr-libc/](http://download.savannah.gnu.org/releases/avr-libc/)

Decompress the downloaded file and put the decompressed folder in your home directory

In a new **Terminal** window, navigagte to the avr-libc directory. from your home directory  
type: **cd avr-libc-1.4.6** *\<return\>*  (or whatever you downloaded)

![avrlibcls.jpg](https://framabag.org/camo/9de204a5b9a06df7ca153509ca66585410f33b89/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f6d696e69706f76332f6176726c6962636c732e6a7067/)

Configure avr-libc. type: **./configure --host=avr** *\<return\>*

![avrlibcconfig.jpg](https://framabag.org/camo/148b9df755e7fc4f7b56578f1de2a7e05d8cbd16/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f6d696e69706f76332f6176726c696263636f6e6669672e6a7067/)

Compile avr-libc. type: **make**

![avrlibcmake.jpg](https://framabag.org/camo/05a3e14aec7beda8db33fa042e228b21f39da9d8/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f6d696e69706f76332f6176726c6962636d616b652e6a7067/)

Install avr-libc. type: **sudo make install**

![avrlibcinstall.jpg](https://framabag.org/camo/1c406ed8b75c5e4db10f8f3aa884d58ec6814d0e/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f6d696e69706f76332f6176726c696263696e7374616c6c2e6a7067/)

**Step 5. Download and install avrdude (the software that loads programs from your machine onto the chips)**

Download the current release of avrdude from (v5.5 or higher): <http://download.savannah.gnu.org/releases/avrdude/>

Uncompress the sources (this screenshot says "usbtiny" but just ignore that)

![untarusbtinyavrdude.png](https://framabag.org/camo/81bdd6070ada43caf2bb044792ab086fb87b6e54/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f75736274696e796973702f756e74617275736274696e79617672647564652e706e67/)

Make sure you have **libusb** and **libusb-dev** installed! Type in **sudo apt-get install libusb libusb-dev**

![installlibusbdev.png](https://framabag.org/camo/5d414a21041c87d5fe88d9f362359f78bf828fa6/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f75736274696e796973702f696e7374616c6c6c69627573626465762e706e67/)

Type in **./configure**

![configavrdude.png](https://framabag.org/camo/0ec3ea4030320f5e1a82b016357983950face2e7/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f75736274696e796973702f636f6e666967617672647564652e706e67/)

Look for this in the output **checking for usb_get_string_simple in -lusb... yes** if you don't see that (or it says **no**) check again, make sure **libusb** and **libusb-dev** are installed!

![usbstringsimple.png](https://framabag.org/camo/c6dfb55a2d9c64daee36bd11a8d18ae243a41e02/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f75736274696e796973702f757362737472696e6773696d706c652e706e67/)

OK now type in **make**

![avrdudemake.png](https://framabag.org/camo/23632e997eff72093a6f3708bbadbca1e61fd875/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f75736274696e796973702f617672647564656d616b652e706e67/)

Next, its time to install, type in **sudo make install**

![installavrdude.png](https://framabag.org/camo/2cd8a4c916549fac2a674890ba164b035c28b67c/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f75736274696e796973702f696e7374616c6c617672647564652e706e67/)

For some unknown reason, to talk to the USB devices, you must be **sudo**'d. Here is me testing a USB programmer (usbtinyisp) with it attached to a attiny2313 target board.

![sudoavrdude.png](https://framabag.org/camo/827ae7d1e25c751b7fcde24e7061ffede0d91e54/687474703a2f2f7777772e6c6164796164612e6e65742f696d616765732f75736274696e796973702f7375646f617672647564652e706e67/)

If you don't have a target attached you'll get **Initialization failed: rc = -1** which means that the **programmer is working** but it could not find a chip to program!

Yay all the software is installed!

Can't get it working? Dont worry, help is available in [the forums](http://www.ladyada.net/forums/)!
