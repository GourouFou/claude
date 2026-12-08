---
title: "splitflap"
url: "https://scottbez1.github.io/splitflap/"
domain: "scottbez1.github.io"
created_at: "2018-02-21T17:14:40+0100"
updated_at: "2018-02-21T17:14:40+0100"
language: ""
reading_time: 2
wallabag_id: 1570601
status: unread
tags: []
---

# splitflap

Source : [scottbez1.github.io](https://scottbez1.github.io/splitflap/)

This is a work in progress [split-flap display](https://en.wikipedia.org/wiki/Split-flap_display). Each module can flip between 40 unique characters: letters, numbers, and a few symbols. Multiple modules fit perfectly alongside each other to build bigger displays.

The primary design goal was to make something that's possible to fabricate at home in small or single quantities and can be customized and built by an intermediate hobbyist at a reasonable price. This meant using widely available materials and avoiding any tooling with a high upfront cost.

Following that philosophy, the design uses PVC ID badge cards for the flaps (rather than custom die-cut plastic), store-bought vinyl stickers for the letters, and is driven by an ubiquitous and cheap 28BYJ-48 stepper motor. Even the enclosure, spool, and gears, which are all made from laser-cut MDF, can be easily ordered online.

This design is currently at a *prototype* stage. The source code in the [git repo](https://github.com/scottbez1/splitflap) was able to produce a working prototype (with some manual modifications to correct for slight errors/omissions), but I wouldn't necessarily recommend building your own quite yet, until there are fewer bugs, better documentation, and an improved instruction guide.

\[embedded content\]

[![](https://framabag.org/camo/233f3408424339d8044d4667ba7be888b00c0215/68747470733a2f2f73636f747462657a312e6769746875622e696f2f73706c6974666c61702f61727469666163745f736e617073686f742f736368656d617469632e706e67/ "Driver schematic")](https://s3.amazonaws.com/splitflap-travis/branches/master/schematic.pdf)

All of the designs are [open source](https://github.com/scottbez1/splitflap/). The 3d model is built using OpenSCAD, the driver electronics board is designed in KiCad, and the driver firmware is written using Arduino.

Most of the supporting materials, like the [schematic](https://s3.amazonaws.com/splitflap-travis/branches/master/schematic.pdf), [bill of materials](https://s3.amazonaws.com/splitflap-travis/branches/master/bom.csv), [PCB gerbers](https://s3.amazonaws.com/splitflap-travis/branches/master/pcb_gerber.zip), and even the interactive 3D rendering seen above are [generated automatically](https://scottbezek.blogspot.com/2016/04/automated-kicad-openscad-rendering.html) as the design changes, using Travis CI. This way you can always see the latest designs, even without having to check out the git repo or install any software yourself.

[![](https://framabag.org/camo/6eebd02561b73f4aff27eea8ef2b981759dc23fa/68747470733a2f2f73636f747462657a312e6769746875622e696f2f73706c6974666c61702f61727469666163745f736e617073686f742f7063625f7261737465722e706e67/ "Driver PCB design")](https://s3.amazonaws.com/splitflap-travis/branches/master/pcb_raster.png)

I'd love to hear your thoughts and questions about this project, and happy to incorporate any feedback you might have into these designs! Please feel free (and encouraged) to [open GitHub issues](https://github.com/scottbez1/splitflap/issues/new), email me directly, [reach out on Twitter](https://twitter.com/scottbez1), and [get involved in the open source development](https://github.com/scottbez1/splitflap/pulls) and let's keep chatting and building together!

### License

The vast majority of this project is licensed under Apache v2 (see [LICENSE.txt](https://github.com/scottbez1/splitflap/blob/master/LICENSE.txt) for full details).

    Copyright 2015-2016 Scott Bezek and the splitflap contributors
    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at
        http://www.apache.org/licenses/LICENSE-2.0
    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
