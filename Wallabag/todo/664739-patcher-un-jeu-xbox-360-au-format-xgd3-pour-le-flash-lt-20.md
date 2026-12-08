---
title: "Patcher un jeu Xbox 360 au format XGD3 pour le flash LT 2.0 !"
url: "http://tuto4you.fr/patch-lt3-to-lt2-flash-xbox-lyon/"
domain: "tuto4you.fr"
created_at: "2017-05-23T02:18:37+0200"
updated_at: "2017-05-23T02:18:38+0200"
language: ""
reading_time: 1
wallabag_id: 664739
status: unread
tags: []
---

# Patcher un jeu Xbox 360 au format XGD3 pour le flash LT 2.0 !

Source : [tuto4you.fr](http://tuto4you.fr/patch-lt3-to-lt2-flash-xbox-lyon/)

![](https://framabag.org/camo/6bf9b39927f9996faccb574bf6d1a54b74996d58/687474703a2f2f7475746f34796f752e66722f77702d636f6e74656e742f75706c6f6164732f323031322f30322f6c742d332d746f2d6c742d6d69642e706e67/ "lt 3 to lt mid")

Bonsoir,

Voici un tutoriel qui peut paraitre « en retard », mais il n’en n’est rien…. Vous n’êtes pas sans savoir que les nouveaux jeux xbox 360 contiennent une nouvelle protection nommée XGD3 qui implique un reflash (en LT 3.0) du lecteur dvd si vous désirez jouer avec des jeux copiés. Re-flash tout naturellement payant chez un technicien (qui lui n’y est pour rien, il doit refaire le même travail!). Cependant, une alternative existe pour économiser vos deniers, un patch pour flash LT2.0 est a appliquer sur chaque image de jeu avant gravure. Voici la méthode :

**/!\\ Ne Pas jouer en étant connecté au xbox live, sous peine de bannissement (éventuel ) /!\\**

**Requis :**  
\_Une [xbox 360 Flashée](http://www.flashreparation-lyon.com/reparation-modification-360/11-flash-lecteur-xbox-360-fat.html) kernel 13604 max  
**\_ Ne pas avoir connecté la xbox au XB-live depuis la mise a jour 13599** ( = avoir fait la mise a jour depuis une clé usb)  
\_Un backup xbox 360 au format XGD3  
\_Le logiciel [Xbox Backup Creator (v2.9)](http://www.jheberg.net/download-87D0B381E404-xbox-backup-creator.html)  
\_Le patch de [topologie pour LT 2.0](http://www.jheberg.net/download-ABD445A144A9-topo.html)

**Méthode :**

**1.** Téléchargez, puis exécutez Xbox Backup Creator.

**2.** Rendez vous dans l’onglet « image tools » et sélectionnez « inject » :

[![](https://framabag.org/camo/fc8fea65c14ce849ab0f92bd94c657803fd02da0/687474703a2f2f7475746f34796f752e66722f77702d636f6e74656e742f75706c6f6164732f323031322f30322f6c742d332d746f2d6c742d322e6a7067/ "lt 3 to lt 2")](https://framabag.org/camo/fc8fea65c14ce849ab0f92bd94c657803fd02da0/687474703a2f2f7475746f34796f752e66722f77702d636f6e74656e742f75706c6f6164732f323031322f30322f6c742d332d746f2d6c742d322e6a7067/ "lt 3 to lt 2")

**3.** Cliquez ensuite sur le bouton « AP25 sector », une fenêtre s’ouvre. Sélectionnez alors l’image du jeu au format iso que vous désirez patcher pour le LT 2.0 :

[![](https://framabag.org/camo/f3471cf5d39f2cd3da50bbafc420ccebec7859bc/687474703a2f2f7475746f34796f752e66722f77702d636f6e74656e742f75706c6f6164732f323031322f30322f6c742d332d746f2d6c742d322d31302e6a7067/ "lt 3 to lt 2-10")](https://framabag.org/camo/f3471cf5d39f2cd3da50bbafc420ccebec7859bc/687474703a2f2f7475746f34796f752e66722f77702d636f6e74656e742f75706c6f6164732f323031322f30322f6c742d332d746f2d6c742d322d31302e6a7067/ "lt 3 to lt 2-10")

**4.** Après avoir sélectionné votre ISO, la même fenêtre pop-up se ré-ouvre. Choisissez donc le Patch de topologie LT 2.0 que vous avez téléchargé en haut de page :

[![](https://framabag.org/camo/08930e6dd4918b9cbbb146178300fd5af396f419/687474703a2f2f7475746f34796f752e66722f77702d636f6e74656e742f75706c6f6164732f323031322f30322f6c742d332d746f2d6c742d322d31312d353632783335312d637573746f6d2e6a7067/ "lt 3 to lt 2-11")](http://tuto4you.fr/wp-content/uploads/2012/02/lt-3-to-lt-2-11.jpg "lt 3 to lt 2-11")

**5.** Patientez quelques courts instants, puis constatez la présence de ces deux lignes dans la partie LOG du soft :  
*Xbox Format Version = Xbox360 XGD3*  
*AP25 Sector file injected at LBA sector 16608*

[![](https://framabag.org/camo/46f46dd303745afbffb9f23ec6ae28635d0809c6/687474703a2f2f7475746f34796f752e66722f77702d636f6e74656e742f75706c6f6164732f323031322f30322f6c742d332d746f2d6c742d322d31322e6a7067/ "lt 3 to lt 2-12")](https://framabag.org/camo/46f46dd303745afbffb9f23ec6ae28635d0809c6/687474703a2f2f7475746f34796f752e66722f77702d636f6e74656e742f75706c6f6164732f323031322f30322f6c742d332d746f2d6c742d322d31322e6a7067/ "lt 3 to lt 2-12")

Votre iso est donc correctement patché pour être lu sur un lecteur en LT 2.0, Vous pouvez donc graver le disque !

**Info :** Cette image fraichement modifiée ne dois pas être ré-analysée par ABGX, sinon les données LT2.0 seront écrasées, et le disque sera non fonctionnel.

\_

Patcher un jeu Xbox 360 au format XGD3 pour le flash LT 2.0 ! 4.33/5 (86.67%) 3 votes
