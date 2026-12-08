---
title: "DIY : Comment envoyer des SMS avec un arduino sans se ruiner"
url: "http://www.semageek.com/diy-comment-envoyer-des-sms-avec-un-arduino-sans-se-ruiner/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+semageek+%28www.semageek.com%29"
domain: "www.semageek.com"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 1
wallabag_id: 664587
status: unread
tags: []
---

# DIY : Comment envoyer des SMS avec un arduino sans se ruiner

Source : [www.semageek.com](http://www.semageek.com/diy-comment-envoyer-des-sms-avec-un-arduino-sans-se-ruiner/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+semageek+%28www.semageek.com%29)

Dans beaucoup de vos projets DIY nomade, il est nécessaire de disposer d’une **connection téléphonique [mobile](http://www.semageek.com/tag/mobile/)** pour pouvoir transmettre des informations à [distance](http://www.semageek.com/tag/distance/). C’est le cas par exemple quand on réalise un **tracker GPS**.

Le principal souci avec ce type de connection et plateforme [arduino](http://boutique.semageek.com/fr/8-kits-arduino), c’est qu’il faut souvent utiliser un **[shield](http://boutique.semageek.com/fr/9-shields) GPRS** et ce n’est pas donné. Bien sûr le shield GPRS va nous permettre de disposer d’une connection **2G** ou **3G**, mais dans la plupart des applications, un simple **SMS** peut servir pour faire remonter une information.

[![diy-comment-envoyer-des-sms-avec-un-arduino-sans-se-ruiner-01](https://framabag.org/camo/a80483b4a506d7c2a0d7fee988349cb535f1053d/687474703a2f2f7777772e73656d616765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30322f6469792d636f6d6d656e742d656e766f7965722d6465732d736d732d617665632d756e2d61726475696e6f2d73616e732d73652d7275696e65722d30312d363030783535352e6a7067/)](http://www.semageek.com/wp-content/uploads/2013/02/diy-comment-envoyer-des-sms-avec-un-arduino-sans-se-ruiner-01.jpg)

Alex s’est donc documenté sur un technique alternative, l’utilisation du FBus sur les vieux mobile **Nokia**. A l’époque, le FBus et le MBus étaient très utilisés pour desimlocker les mobiles Nokia et on trouvait un connecteur dédié sous la batterie.

Le FBus n’est en fait rien de plus qu’une liaison série à 115200 Bauds avec un protocole dédié, mais qui n’a plus de secret aujourd’hui. Il est donc très facile de l’utiliser avec une [carte](http://www.semageek.com/tag/carte/) Arduino et d’envoyer un SMS avec.

[![diy-comment-envoyer-des-sms-avec-un-arduino-sans-se-ruiner-02](https://framabag.org/camo/506563266d6a81f87f6d6a1aa865d8336ce4aaa5/687474703a2f2f7777772e73656d616765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30322f6469792d636f6d6d656e742d656e766f7965722d6465732d736d732d617665632d756e2d61726475696e6f2d73616e732d73652d7275696e65722d30322e706e67/)](https://framabag.org/camo/506563266d6a81f87f6d6a1aa865d8336ce4aaa5/687474703a2f2f7777772e73656d616765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30322f6469792d636f6d6d656e742d656e766f7965722d6465732d736d732d617665632d756e2d61726475696e6f2d73616e732d73652d7275696e65722d30322e706e67/)

Cette information est donc essentiel pour vos [projet](http://www.semageek.com/tag/projet/) DIY nomade et les vieux Nokia ne valent presque plus rien maintenant.

Vous pourrez retrouver tous les détails pour l’expérimenter sur [insidegadgets.com](http://www.insidegadgets.com/2013/01/12/how-to-use-nokia-f-bus-to-send-an-sms-message/ "How to use Nokia F-bus to send an SMS message")
