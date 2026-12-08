---
title: "Overview | Eagle Tutorial - How to add a new package to a component"
url: "http://learn.adafruit.com/eagle-tutorial-how-to-add-a-new-package-to-a-component"
domain: "learn.adafruit.com"
created_at: "2017-05-23T02:18:23+0200"
updated_at: "2017-05-23T02:18:23+0200"
language: ""
reading_time: 0
wallabag_id: 664489
status: unread
tags: []
---

# Overview | Eagle Tutorial - How to add a new package to a component

Source : [learn.adafruit.com](http://learn.adafruit.com/eagle-tutorial-how-to-add-a-new-package-to-a-component)

There are thousands of devices in the 'default' library that comes with EagleCAD but whaddyaknow, the exact package/device you need isn't always going to be one of those thousands. However, instead of making a brand new device from scratch every time you can often 'merge' two existing devices, or at least reuse the SMD package. Not only will you save time, but it can minimize mistakes. (Note I say it *can* - be sure to always always triple check pinouts, package sizes, dimensions and more!)

This little tutorial will show you how to create a new package for an existing device. It's not a beginner tutorial so you'll have to learn how to use Eagle first, but its one of those skills that can save you tons of time.

The chip I'll be looking to add today is this fine quad 2-input NAND Schmitt trigger. Specifically, I want to add the TSSOP package
