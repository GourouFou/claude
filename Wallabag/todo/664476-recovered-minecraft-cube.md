---
title: "Recovered – Minecraft Cube"
url: "http://www.aimlesswandering.uk/web/2013/03/minecraft-bluetooth-ore/"
domain: "www.aimlesswandering.uk"
created_at: "2017-05-23T02:18:11+0200"
updated_at: "2017-05-23T02:18:23+0200"
language: "en-US"
reading_time: 12
wallabag_id: 664476
status: unread
tags: []
---

# Recovered – Minecraft Cube

Source : [www.aimlesswandering.uk](http://www.aimlesswandering.uk/web/2013/03/minecraft-bluetooth-ore/)

Share the joy

A few years ago I made a bluetooth minecraft cube for a friends birthday. It got [featured on hackaday.com](http://hackaday.com/2013/03/27/android-controlled-minecraft-ores/) of which I was and still am an avid reader. This for me was a great achievement 🙂 Anyway somewhere along the line I actually managed to loose all of the information on the build! I was devastated. Long story short I think the traffic I got from HAD managed to get it archived by the [Internet Archive Wayback Machine.](http://www.ryandiver.com/wordpress/2013/03/26/minecraft-cube/) So Im putting here for reference rather than anything else. Having read it, it’s not that good, missed some key info and source code but was fun to do and I wanted to have it here to remember.

I posted it on the forum on [DangerousPrototypes.com](http://dangerousprototypes.com/forum/viewtopic.php?f=19&t=5225&p=51335#p51335) and got [featured on their blog](http://dangerousprototypes.com/blog/2013/03/27/minecraft-cube/) too.

After my flowers went down a treat on Valentines Day I decided that I needed another project. A friends birthday is in April, so I figured that would be enough time to build something. While reading my usual news stuff I came across this <http://imgur.com/a/Z2Uvu> and thought it looked cool. But I wanted to go one better, using RGB LEDs to change the color of the cube! Then I decided to attempt one better and make it android controllable. Below is the first part of my journey ![:)](https://framabag.org/camo/e9085192894fcf92045298d749d89d0155ea2ce5/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f69636f6e5f736d696c652e676966/) its broken into 2 sections as both the electronics and cube assembly were done in tandem. Everything can be found in this post ![:)](https://framabag.org/camo/e9085192894fcf92045298d749d89d0155ea2ce5/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f69636f6e5f736d696c652e676966/)

### Cube

![Different Ore Blocks](https://framabag.org/camo/8e7163f01b9b692c2801abe8be586fec4c1e703b/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f446966666572656e742d4f72652d426c6f636b732e706e67/)

I started with looking at the different blocks that were all the same (or at least similar) design. On the left are the 7 standard Minecraft Ore blocks. Chances are that the Coal Ore block is a no no.

The next thing was deciding how big I wanted my cube. 100x100x100mm was the chosen size. Just picked it out of thin air.

For the outside of the cube I had a few options:

1.  Paint the cube with 5 shades of grey. (You see what I did there?) – These small model paint pots are about £2 each and I would need about 4. I ruled this out alot because of the time! Would take ages.
2.  Use some form of stickers to cover the outside. – I decided to go down this route.
3.  Or instead have different cross hatch patterns for different shades. – Not really an option as not really familiar with options.

![minecraft block face](https://framabag.org/camo/1a91e473a1e835f8ee3480c3e026833f10dd5a81/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f6d696e6563726166742d626c6f636b2d666163652e6a7067/)

Having decided upon the sticker option I needed a PDF to send off to be printed. Due to the size of the cube it needed to be A3 in size. Initially I had a small image of the side of the cube shown on the right. 128×128 but I needed it to be converted to 100mm. I did this using GIMP but without using any filter. It simply makes it bigger, it didnt quite fit to 100mm so I think it ended up being 101.6mm. I then laid them out in a shape that would make a cube (without the base). This is shown below.

[![Cube Layout](https://framabag.org/camo/08ee09bff2eccc90e575486a6e3bd27bf638cea4/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f437562652d4c61796f75742d333030783136312e706e67/)](hhttp://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/Cube-Layout.png)

Once I had this image, I cheated and pasted it into M\$ Word at 100% and then used a free PDF printer to generate a PDF for the printing. To print it I turned to ebay (there really is nothing you cant find on here). I used [this guy](http://www.ebay.co.uk/itm/350689058040?var=620094562037&ssPageName=STRK:MEWNX:IT&_trksid=p3984.m1497.l2649) who printed my design onto A3 stickers for £2.50 each (+ £2 per order P+P). His packing left something to be desired and they came rolled up in bubble wrap but he wasnt that expensive and I ordered 4 to play with.

To let light out of the cube I decided on frosted perspex, Ive never really used it much before but seemed like the ideal solution to diffuse the LED light. Again I turned to my trusty ebay to order a sample. I ordered a 120x120mm square from [this guy](http://www.ebay.co.uk/itm/170641234068?ssPageName=STRK:MEWNX:IT&_trksid=p3984.m1497.l2649) for a steep cost of £1.90 with free P+P.

Once both had arrived, I cut out a single side of the sticker and stuck it to the sheet of perspex to see what the results were.

[![perspex_cutoutsticker](https://framabag.org/camo/30ff75ae25d3f9c97e7194e47ef77e8f79da36e0/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f706572737065785f6375746f7574737469636b65722d333030783231332e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/perspex_cutoutsticker.jpg) [![perspexsticker_othercube_300](https://framabag.org/camo/a3b5937b78bd67fda1bcd79abbe2332308b4c2d2/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f70657273706578737469636b65725f6f74686572637562655f3330302e6a7067/)](https://framabag.org/camo/a3b5937b78bd67fda1bcd79abbe2332308b4c2d2/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f70657273706578737469636b65725f6f74686572637562655f3330302e6a7067/)

Once I had this, I chopped up an amazon box to give me a back and side then put some red LEDs behind it and below is what it looked like. Not bad to start with. The LEDs were not diffused so you can see them shining (if you know what I mean). Click image for bigger one.

[![cube_perspex_red_led](https://framabag.org/camo/d6675ddecba92d42849aef1d3a730cf994bb98b2/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f637562655f706572737065785f7265645f6c65642d333030783234302e706e67/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/cube_perspex_red_led.png)

——————————————————————–

I decided that I wanted to use perspex windows. Being the lazy person that I am I didnt want to have to hack/coping saw out 50 pieces for the cube. So I started researching. Sadly we have nothing that can cut as small as I would like at work. After contacting an old university friend I decided that I really wanted to play with lasers!!!! ![:D](https://framabag.org/camo/62e848b0da25184ae0467d108051a16b8d60d1d8/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f69636f6e5f6269676772696e2e676966/)

A quick google pointed me to a place called Access Space, Sheffield which has what they call Refab Lab. I wandered down to meet James and John who work there. Really really helpful people and its nice to find people that are enthusiastic about generally making cool stuff!!!

So I set off making a cube to laser cut, and actually managed it. But once it was laser cut all the sides were the wrong way round and it was a little too small. It turned out like below.

![lasercutecube](https://framabag.org/camo/b117229db34accbd6bc9d9c8a67c0a05417ee7d6/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f6c6173657263757465637562652e6a7067/)

If you read part 1 you might remember for some idiotic reason the stickers were 101.25mm per side. And instead of making my own cube, I cheated the second time and used a cube maker. This site saved me about 4 hours on the last cube!!!!

[![boxmaker](https://framabag.org/camo/80fa23f5904012cc91a703977609f45f3e81e520/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f626f786d616b65722d333030783233342e706e67/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/boxmaker.png)

<http://boxmaker.rahulbotics.com/> Basically gives you a PDF of a template to what you want!!! ![:D](https://framabag.org/camo/62e848b0da25184ae0467d108051a16b8d60d1d8/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f69636f6e5f6269676772696e2e676966/)

[![boxmaker_pdf](https://framabag.org/camo/31808373c42b0748364d706e3f086f6a70e500af/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f626f786d616b65725f7064662d323235783330302e706e67/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/boxmaker_pdf.png)

This however was no good for me, I needed to be able to load it into my CAD software CATIA. So more googling and I came across another jem! <http://www.pdftodxf.com/> which does exactaly what is says on the tin!

The I imported to my CAD package and added the holes to my cube. I had originally set out to use foam board for the cube, but after finding out how much fun using a laser is and how cheap 3mm mdf is my choice was easy. Anyway I overlayed images on my cube and ended up with the following.

[![catia_cube](https://framabag.org/camo/ee95244f2698e95520cb4236aa5d1905ccc7bc4d/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f63617469615f637562652e706e67/)](https://framabag.org/camo/ee95244f2698e95520cb4236aa5d1905ccc7bc4d/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f63617469615f637562652e706e67/)

I moved the background images to the hidden layer, exported to dxf for the laser cutter and set off to AccessSpace Sheffield for round 2 ![:)](https://framabag.org/camo/e9085192894fcf92045298d749d89d0155ea2ce5/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f69636f6e5f736d696c652e676966/)

This time I took some photos of the process.

[![2013-03-12 18.05.10](https://framabag.org/camo/2487aadda494ff0a4260d26545ca7cecdfbabaf1/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d31322d31382e30352e31302d313530783135302e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-12-18.05.10.jpg) ![2013-03-12 17.19.18](https://framabag.org/camo/835fc8953e8921f7599c498c4f1f73b068adbd3a/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d31322d31372e31392e31382d313530783135302e6a7067/)[![2013-03-12 17.23.09](https://framabag.org/camo/0b2e2a141f8d1c79e902103239dadb336d5f777f/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d31322d31372e32332e30392d313530783135302e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-12-17.23.09.jpg) [![2013-03-12 17.27.29](https://framabag.org/camo/67a60447086b93bee264d9b4ff5f7ae54f6ce853/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d31322d31372e32372e32392d313530783135302e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-12-17.27.29.jpg) [![2013-03-12 17.28.23](https://framabag.org/camo/f47540900039ba0b53b62342419deef538929395/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d31322d31372e32382e32332d313530783135302e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-12-17.28.23.jpg) [![2013-03-12 17.31.37](https://framabag.org/camo/c41aae8823c408f2dfdb197c047e35bb5b1055e7/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d31322d31372e33312e33372d313530783135302e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-12-17.31.37.jpg)

[![2013-03-13 17.18.11](https://framabag.org/camo/fad0e667714cd9578fdf265b7e07bbae1a987538/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d31332d31372e31382e31312d31303234783736382e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-13-17.18.11.jpg)

My next step was the perspex windows, I needed a template to laser cut them from frosted perspex. I took some printed measurements from my stickers and then sized them up into my CAD package. I then created a dxf from the layout so I could get them laser cut. My final laser cut file look like this.

[![lasercut_perspex](https://framabag.org/camo/18939bb4e44b92648543ba778a29913851017230/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f6c617365726375745f706572737065782d333030783231312e706e67/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/lasercut_perspex.png)

My aim was to try and fit as much as possible on an A4 sheet of perspex. This was actually my second attempt, my first looked like this.

[![lasercut_perspex_old](https://framabag.org/camo/101236b98c9b150faf19cb28546d23707427e362/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f6c617365726375745f706572737065785f6f6c642d333030783231322e706e67/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/lasercut_perspex_old.png)

But after meeting with James and John at Access Space, I was pointed in the right direction.

It all laser cut the second time (I know I dont seem to get anything right first time!). The first time the laser actually moved the plastic mid run and ruined the first A4 sheet. As shown in the images below. The second was alot better. (John at Access Space helped me alot with this!)

[![wrong_laser_2](https://framabag.org/camo/d565e6cd9720284ad56d29d0029cb1b9ed97b339/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f77726f6e675f6c617365725f322d333030783231362e706e67/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/wrong_laser_2.png) [![wrong_laser_1](https://framabag.org/camo/569f1cc1f5a72cedcfa8f5bc514e7c15c1df8475/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f77726f6e675f6c617365725f312d333030783130302e706e67/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/wrong_laser_1.png)

So I ended up with the following pile of bits.

[![2013-03-08 14.41.38](https://framabag.org/camo/c8aed315131d9b9f3725763e80db9951f65b4548/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d30382d31342e34312e33382d333030783232352e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-08-14.41.38.jpg)

——————————————————————–

Now I have everything to make my cube. The wooden cube, the windows and the sticker for the outside. So I started building:

[![2013-03-13 17.35.15](https://framabag.org/camo/8d4f1d056b064611e45923d55c6d85f32dd774da/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d31332d31372e33352e31352d333030783232352e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-13-17.35.15.jpg)

The first thing was to cut out the windows on my stickers. Then an hour later I finally finished cutting it out.

[![2013-03-13 17.56.56](https://framabag.org/camo/1f63024014c3d680aaa408cf7ab115805675751c/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d31332d31372e35362e35362d333030783232352e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-13-17.56.56.jpg)

Then I folded the sticker around the cube, but first I scored the folds using a steel ruler to make it a little easier.

[![2013-03-13 18.01.30](https://framabag.org/camo/393a9ee675f0144cce003679db32950cf5e3d6b7/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d31332d31382e30312e33302d333030783232352e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-13-18.01.30.jpg)

[![2013-03-13 18.10.48](https://framabag.org/camo/e8e4137e26c5c8f2c6e89ae92fca6e15f164c54d/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d31332d31382e31302e34382d333030783232352e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-13-18.10.48.jpg)

Then I placed in the perspex windows. I dont think they need gluing as they are a very snug fit, and the sticker seems to keep them in place.

Finally I have something that looks pretty good if I do say so myself. The only issue I have with it is that the sticker has white tabs and a white line down each edge. It would have looked alot better I had made these the same colour as the cube.

[![2013-03-13 18.15.14](https://framabag.org/camo/2b4aad38e7ee8a6504e915ee8f8790b4936fc74f/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d31332d31382e31352e31342d333030783232352e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-13-18.15.14.jpg)

### Electronics

Now I have the cube I needed to think about the electronics. Ok ,well it didn’t actually happen in that order :p I did them both at the same time.

Anyway I wanted to use the PIC16F818 or 819 as I had recently done some work with them and decided that I liked a how simple it was to work with them. Yes its a bit overkill pin wise but all it needs is power and with the right configuration bits can use its internal oscillator. Easy peasy. I will post the code but im not really going to go into too much detail.

After posting my idea in the dangerous prototypes forum someone pointed me in the direction of <http://dangerousprototypes.com/2013/02/15/rgb-led-driver-board/> designed by Sjaak. It seemed a good place to start. So I stripped out everything I didnt need and rewrote it a little to work how I wanted. I wanted to be able to call a function such as set_colour(red, green, blue).

I used 3 pins on the PIC connected to transistors to switch the RGB on and off.

I then got the colours for the different minecraft blocks. Had to change them slightly due to the brightness of the blue overpowering the other colours.

For testing I just wrote a loop routing to cycle through the colours, eventually when my bluetooth modules arrive I will design an android app to control the cube. But so far this is what I have with my breadboarded circuit and built cube.

[![2013-03-13 18.46.54](https://framabag.org/camo/9e12719b235a6decbd50df759004cb9aa9681dba/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d31332d31382e34362e35342d31303234783736382e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-13-18.46.54.jpg)

[![2013-03-13 18.46.57](https://framabag.org/camo/244a8a9a858bac9ee59753a32ead145813433961/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d31332d31382e34362e35372d31303234783736382e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-13-18.46.57.jpg)

My bluetooth modules finally arrived. They were from [DealExtreme](http://dx.com/p/jy-mcu-arduino-bluetooth-wireless-serial-port-module-104299 "http://dx.com/p/jy-mcu-arduino-bluetooth-wireless-serial-port-module-104299") (along with some other loot) and were cheap and alot smaller than I was expecting. I took a photo next to a standard USB plug. ![:)](https://framabag.org/camo/e9085192894fcf92045298d749d89d0155ea2ce5/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f69636f6e5f736d696c652e676966/)

[![2013-03-15 14.29.51](https://framabag.org/camo/7206b32db244137bd55c6efeab1778daa51fdebb/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d31352d31342e32392e35312d31303234783736382e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-15-14.29.51.jpg)

[![2013-03-15 14.31.44](https://framabag.org/camo/7f8c7cfe7f23a89c6107f2fafc3fc0bd1775e7c5/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d31352d31342e33312e34342d333030783232352e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-15-14.31.44.jpg) [![2013-03-15 14.32.20](https://framabag.org/camo/71db6b0beac49aa40ca6ba953e91b2f0c2fa4dd4/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d31352d31342e33322e32302d333030783232352e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-15-14.32.20.jpg)

They work by connecting to the PIC using 2 standard pins, RX and TX. One massive balls on my part was that the PIC I used doesnt actually have any UART onboard. Oh well some digging around and I found some bit banging code I’ve used before. Really simple no frills bit banging.

Initially I couldnt get it to work. Very frustrating as I didnt have a usb to serial. I was pretty sure it was the fact the baud rate was too high. Anyway I ordered one off ebay for about 6 quid and once it arrived I connected it to the FTDI USB to serial. I then changed the baud to as low as possible (1200) and then the name etc. I found [this website](http://soulsoapz.wordpress.com/2012/11/16/wireless-serial-4-pin-bluetooth-rf-transceiver-module-backplane-rs232-v1-03/ "http://soulsoapz.wordpress.com/2012/11/16/wireless-serial-4-pin-bluetooth-rf-transceiver-module-backplane-rs232-v1-03/") very helpful for commands. However I didnt need to tie the STATE pin high to send AT commands. Secondly I used putty to send the commands on windows. But when I typed “AT+BAUD1″ I kept seeing the response “ATOK+BAUD1″. This was because putty sends on a character basis, so to send the entire command I had to copy it then paste it into the putty window.

The software was modified to take commands over the serial connection. I hit a problem with the microcontroller being distracted by the LED PWM. The only way I could think to solve this was once the RX pin receives the start bit then disable all interrupts and let the bit banging (serial comms) have all the resources, this worked a treat.

The video below shows me entering the characters ‘R’, ‘G’ and ‘B’ into a command on BlueTerm for Android changing the colour of the cube. I also tested it with screen on mac which I may at some point write a short post on here.

Amusingly the video is crap quality because I would normally record it with my phone, but I was using that so I had to settle for my laptop camera.

The next step was to proto board this mofo out. Took me bloody ages, each led has 4 resistors.  
The final result looked as follows. I then needed to power it, this was an easy one. USB ![:)](https://framabag.org/camo/e9085192894fcf92045298d749d89d0155ea2ce5/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f69636f6e5f736d696c652e676966/) I salvaged a connector from some random boards I got from John at AccessSpace, connected it to a switch and plugged it in. (Not really sure if I should have done some voltage regulation or not??) I did have to use a simple potential divider as the bluetooth module only took 3.3V on the input signals.

[![2013-03-22 14.24.25](https://framabag.org/camo/9e3ca78f1a3d2593d6afd2ae3c6deb4ee4da1e9d/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d32322d31342e32342e32352d333030783232352e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-22-14.24.25.jpg) [![2013-03-22 14.24.25](https://framabag.org/camo/9e3ca78f1a3d2593d6afd2ae3c6deb4ee4da1e9d/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d32322d31342e32342e32352d333030783232352e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-22-14.24.25.jpg)

I did have a little transistor problem (mainly a gap in knowledge than a problem) but as always the people at [dangerous prototypes helped me out](http://dangerousprototypes.com/forum/viewtopic.php?f=2&t=5319 "http://dangerousprototypes.com/forum/viewtopic.php?f=2&t=5319"). I assembled the cube and I was almost done. ![:)](https://framabag.org/camo/e9085192894fcf92045298d749d89d0155ea2ce5/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f69636f6e5f736d696c652e676966/)

Once I had everything pretty much sorted I wrote my Android app to control it. Now I had no prior Android experience but I have done alot of Java programming in the past. Basically what happened was I hacked together a few other peoples stuff till I had something like what I wanted. I wanted a splash screen. Its for a friend and we call him princess so it has a splash screen with the princess from mario kart ![:)](https://framabag.org/camo/e9085192894fcf92045298d749d89d0155ea2ce5/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f69636f6e5f736d696c652e676966/) then it is a simple swipe gallery (using viewpage) and a button. The button reads the image number and sends a command based on the number. The address of the bluetooth is hard coded. The source is at the bottom with all the files, it is really hacked together and isnt really great coding. Big thanks to the following people/sites:[  
](http://www.ryandiver.com/wordpress/collateral/bt_rgb_led_source_0.01.zip)

- <http://blog.sqisland.com/2012/09/android-swipe-image-viewer-with-viewpager.html> \<- Swipe pics
- <http://www.anddev.org/code-snippets-for-android-f33/serial-over-bluetooth-simple-test-client-t11106.html> \<- Bluetooth stuff.
- <http://myandroidsolutions.blogspot.co.uk/2012/06/android-simple-splash-screen.html> \<- Splash screen

Here is a photo and a couple of videos of the final thing. The sticker is a little battered and I will prob use another one over the top. Just not got round to it ![:)](https://framabag.org/camo/e9085192894fcf92045298d749d89d0155ea2ce5/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f69636f6e5f736d696c652e676966/)

[![OLYMPUS DIGITAL CAMERA](https://framabag.org/camo/53124ffe410b2bd5b536961fbd8a9bb140ece045/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f50333236303037312d31303234783736382e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/P3260071.jpg)

[![2013-03-26 20.30.39](https://framabag.org/camo/cb1101bf0a45084af907513646000d1be6d7e623/687474703a2f2f7777772e61696d6c65737377616e646572696e672e756b2f7765622f77702d636f6e74656e742f75706c6f6164732f323031372f6d696e6563726166742f323031332d30332d32362d32302e33302e33392d31303234783736382e6a7067/)](http://www.aimlesswandering.uk/web/wp-content/uploads/2017/minecraft/2013-03-26-20.30.39.jpg)

For some reason the videos are really dark and the colours on the Android app are slightly off.

Stuff I used:

If something is missing, you want more info or have any questions fire a comment.
