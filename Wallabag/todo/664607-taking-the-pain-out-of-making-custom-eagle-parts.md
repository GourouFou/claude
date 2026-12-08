---
title: "Taking the pain out of making custom Eagle parts"
url: "http://hackaday.com/2013/02/26/taking-the-pain-out-of-making-custom-eagle-parts/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29"
domain: "hackaday.com"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:26+0200"
language: ""
reading_time: 0
wallabag_id: 664607
status: unread
tags: []
---

# Taking the pain out of making custom Eagle parts

Source : [hackaday.com](http://hackaday.com/2013/02/26/taking-the-pain-out-of-making-custom-eagle-parts/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+hackaday%2FLgoM+%28Hack+a+Day%29)

![eagle](https://framabag.org/camo/3cb823c1da9ae96063fa497516871718280890aa/687474703a2f2f6861636b61646179636f6d2e66696c65732e776f726470726573732e636f6d2f323031332f30322f6561676c652e706e673f773d383030/)

Cadsoft’s Eagle is a great tool for the independent maker. It’s a relatively easy to use PCB layout program with a ton of part libraries available for just about any project. If you’re using a part this isn’t included in these libraries, though, creating them by hand is a pain. \[Dave\] sent in a project he’s been working on that [makes parts for Eagle with a Perl script](http://devbisme.webfactional.com/content/taking-ahg-out-making-parts-eagle), allowing for easy creation of custom parts that aren’t included in any library.

One thing that’s really convenient for custom Eagle parts is that most components are DIPs or some sort of leaded SMD component. \[Dave\]’s script takes the dimensional data from any chip’s datasheet and creates a custom outline for each part. The inputs and outputs can also be ripped directly from the datasheet and assigned to the footprint, making for a relatively automated process that creates custom parts in Eagle. Now for someone to use this script with a little OCR to make a ‘create Eagle part from PDF’ app…
