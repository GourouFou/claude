---
title: "Circadian Lighting UI Refresh "
url: "http://rasathus.blogspot.fr/2013/03/circadian-lighting-ui-refresh.html"
domain: "rasathus.blogspot.fr"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 2
wallabag_id: 664603
status: unread
tags: []
---

# Circadian Lighting UI Refresh 

Source : [rasathus.blogspot.fr](http://rasathus.blogspot.fr/2013/03/circadian-lighting-ui-refresh.html)

[![ui.png](https://framabag.org/camo/c24029adb7d616135d5afcd96356b30d1eaad9f8/687474703a2f2f322e62702e626c6f6773706f742e636f6d2f2d4d344e34567752766d65552f55535f73697239414259492f414141414141414141544d2f736d6c306c6935564a79672f733430302f75692e706e67/)](http://2.bp.blogspot.com/-M4N4VwRvmeU/US_sir9ABYI/AAAAAAAAATM/sml0li5VJyg/s1600/ui.png)

I've been having a bit of a tidy up, and hooking up some of the previously only partially implemented request handlers.  While I was at it, I thought I would add a few features, and address a few other issues I had come across.  Im supposed to be packing before heading off on holiday tomorrow, so here is a very quick run down of the new fixes and features ...

- **Removal of the second colour picker** - The javascript overhead of frequent on_change events and syncing of the colour pickers, tended to cause some lag on lower powered devices; so its gone.
- **Moved to [Twitter Bootstrap](http://twitter.github.com/bootstrap/)** - Im not one for front end development, but have rather fallen in love with [Twitter Bootstrap](http://twitter.github.com/bootstrap/).  Firstly it offers a great scaffold framework, allowing you to create pages which dynamically scale for different device screen sizes;  Making it an effortless way to add support for TVs, Tablets, Phones and the Desktop.  It's also got some great support for adding modal boxes and effects, which i'll make use of in future revisions.
- **Cycle Mode** - Cycle mode has been in the code for a while, but never got hooked up in to the front end.  With the removal of the second colour picker, we've got a bit of space to play with; and the first of its residents, are the new Cycle, and Auto mode buttons.  Cycle mode simply fades its way through the entire colour wheel over the course of about 70 seconds, and is quite nice as a bit of ambient lighting.
- **Current Colour Updates** - The browser now polls the server for current colour state, and updates the interface every 10 seconds.  This has two advantages; firstly if its used from multiple browsers they both stay in sync and display the correct colour state, regardless of which browser set the colour.  And secondly, if cycle mode is selected or the colour is being controlled by the autonomous mode, the user interface is kept up to date with the current state.
- **Init script** - I've also written a quick init script to allow you to launch the circadian lighting on system startup, and also make starting and stopping the service a bit easier.   
- **Logging** - Logging has now moved to a more appropriate location of /var/log/circadian.log
- **Experiments with event scheduling** - I've been doing a bit of work to put in place the foundations for scheduling of events to be entered via the UI.  Its quite a way from complete, but its now under way.

There are probably a few other things I've forgotten, but that should keep you busy for now.  As always, the new code can be found over on [GitHub](https://github.com/rasathus/circadianLighting), so give it a go.
