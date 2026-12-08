---
title: "BerryBoot – Du multiboot facile sur le Raspberry Pi «"
url: "http://korben.info/berryboot-du-multiboot-facile-sur-le-raspberry-pi.html?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+KorbensBlog-UpgradeYourMind+%28Korben%27s+Blog+-+Upgrade+Your+Mind%29"
domain: "korben.info"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 1
wallabag_id: 664589
status: unread
tags: []
---

# BerryBoot – Du multiboot facile sur le Raspberry Pi «

Source : [korben.info](http://korben.info/berryboot-du-multiboot-facile-sur-le-raspberry-pi.html?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+KorbensBlog-UpgradeYourMind+%28Korben%27s+Blog+-+Upgrade+Your+Mind%29)

J'aime beaucoup mon [**Raspberry Pi**](http://korben.info/wp-content/uploads/2012/09/RaspberryPi.jpg) même si pour le moment, je n'en fais pas grand-chose (mais je vous prépare un article là dessus).

L'une des limites de ce petit ordinateur, c'est qu'on stocke l'OS dans une [carte SD](http://www.amazon.fr/s/ref=as_li_ss_tl?_encoding=UTF8&camp=1642&creative=19458&field-keywords=carte%20m%C3%A9moire&linkCode=ur2&tag=amazon03abc-21&url=search-alias%3Daps). C'est cool, un poil artisanal (c'est ça qui est rigolo) mais si vous avez une petite carte SD, vous pouvez vite vous retrouver assez limité niveau distribs.

Autre chose aussi, c'est le multiboot... Pas simple en terme de paramétrage et de stockage, de caler, disons 3, 4 ou 5 OS sur le même [RaspBerry](http://www.kubii.fr/?idaff=1) Pi .

Et pourtant, c'est possible grâce à **Berryboot**, un soft/bootloader qui vous permettra de mettre plusieurs OS sur la même carte SD ou de les installer sur un disque externe ou une [clé USB](http://www.amazon.fr/s/ref=as_li_ss_tl?_encoding=UTF8&camp=1642&creative=19458&field-keywords=cl%C3%A9%20usb&linkCode=ur2&rh=i%3Aaps%2Ck%3Acl%C3%A9%20usb&tag=amazon03abc-21&url=search-alias%3Daps), histoire de continuer à utiliser votre petite carte SD.

Pour installer Berryboot, téléchargez [la dernière version ici](http://www.berryterminal.com/doku.php/berryboot), dézippez-le, puis placez son contenu sur une carte SD (formatée en FAT). Démarrez votre Raspberry avec cette carte SD. Berryboot reformatera alors la carte et vous proposera une sélection d'OS à télécharger et installer directement depuis le Net.

[![0447810dc570793a3e38dfca1d61c338.media.798x471](https://framabag.org/camo/7d4ef726e5ef402af92578c95e86d4870570dcb4/687474703a2f2f6b6f7262656e2e696e666f2f77702d636f6e74656e742f75706c6f6164732f323031332f30312f30343437383130646335373037393361336533386466636131643631633333382e6d656469615f2e373938783437312e706e67/)](https://framabag.org/camo/7d4ef726e5ef402af92578c95e86d4870570dcb4/687474703a2f2f6b6f7262656e2e696e666f2f77702d636f6e74656e742f75706c6f6164732f323031332f30312f30343437383130646335373037393361336533386466636131643631633333382e6d656469615f2e373938783437312e706e67/)

De quoi largement vous simplifier la vie

Notez que vous pourrez, bien évidemment, y ajouter manuellement l'OS de votre choix.
