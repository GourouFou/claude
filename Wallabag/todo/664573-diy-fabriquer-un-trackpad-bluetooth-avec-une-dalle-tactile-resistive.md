---
title: "DIY : Fabriquer un trackpad bluetooth avec une dalle tactile resistive"
url: "http://www.semageek.com/diy-fabriquer-un-trackpad-bluetooth-avec-une-dalle-tactile-resistive/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+semageek+%28www.semageek.com%29"
domain: "www.semageek.com"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 1
wallabag_id: 664573
status: unread
tags: []
---

# DIY : Fabriquer un trackpad bluetooth avec une dalle tactile resistive

Source : [www.semageek.com](http://www.semageek.com/diy-fabriquer-un-trackpad-bluetooth-avec-une-dalle-tactile-resistive/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+semageek+%28www.semageek.com%29)

Ce montage **DIY** va permettre de fabriquer un **trackball** **bluetooth** original à partir d’une **dalle tactile résistive**.

Pour réaliser ce montage, Vinod est partie d’une dalle résistive que l’on peut trouver dans la plupart des appareils électroniques en panne, comme GPS, une Nintendo DS ou encore un [téléphone](http://www.semageek.com/category/telephone-mobile/) portable.

Ce type de dalle tactile, résistive, est très simple à mettre en oeuvre car il facile de récupérer l’information d’appui en X et Y très simplement. Il suffit pour cela d’effectuer une simple **acquisition analogique** 2 voies avec un [micro](http://www.semageek.com/tag/micro/)-contrôleur pour exploiter les données.

[![diy-fabriquer-un-trackpad-bluetooth-avec-une-dalle-tactile-resistive-01](https://framabag.org/camo/67f2ca159e3b3dc0367887af64a4887d68bf5632/687474703a2f2f7777772e73656d616765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30312f6469792d6661627269717565722d756e2d747261636b7061642d626c7565746f6f74682d617665632d756e652d64616c6c652d74616374696c652d7265736973746976652d30312d65313335383235333337323638392e6a7067/)](http://www.semageek.com/wp-content/uploads/2013/01/diy-fabriquer-un-trackpad-bluetooth-avec-une-dalle-tactile-resistive-01.jpg)

Vinod a donc utilisé un micro-contrôleur Atmel **ATiny13** qui récupère les informations analogiques de la dalle tactile. Ces données sont ensuite converties en coordonnées numériques et transmise en série à un module bluetooth.

Coté PC, un **[script](http://www.semageek.com/tag/script/) en Python** permet d’acquérir les informations bluetooth, et interprète cela pour émuler le déplacement et le clic d’une [souris](http://www.semageek.com/tag/souris/).

Voici une vidéo de démonstration.

\[embedded content\]

Ce [petit](http://www.semageek.com/tag/petit/) montage est très pratique, car il peut permettre de réaliser d’autres fonctions.

Par exemple, si vous utilisez une application spécifique, il est possible de se créer des raccourcis personnalisés en plaçant simplement  une feuille de [papier](http://www.semageek.com/tag/papier/) sous la dalle correspondant au visuel des raccourcis .

Vous pouvez retrouver toute les informations de ce montage sur [blog.vinu.co.in](http://blog.vinu.co.in/2013/01/resistive-touch-screen-based-wireless.html "Resistive touch screen based wireless mouse")
