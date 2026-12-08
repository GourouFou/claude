---
title: " Raspberry PI ~ 17 : Un mini écran pour 22€"
url: "http://blog.idleman.fr/?p=2247"
domain: "blog.idleman.fr"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:26+0200"
language: ""
reading_time: 6
wallabag_id: 664604
status: unread
tags: []
---

#  Raspberry PI ~ 17 : Un mini écran pour 22€

Source : [blog.idleman.fr](http://blog.idleman.fr/?p=2247)

Ce post est le dix septième d’une liste de tutoriels sur le raspberry PI, [cliquez ici](http://blog.idleman.fr/?page_id=2166) pour accéder au sommaire ! ![:D](https://framabag.org/camo/4a93b88a0cd94181247c993aadadd83d14be5b09/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f7468656d65732f7477656e74797477656c76652f736d696c652f69636f6e5f6c6f6c2e706e67/)

En attendant la création de la sonde de température (qui ne saurait tarder, j’ai juste la flemme de rédiger mon pavé ![Tire la langue](https://framabag.org/camo/f87066870bdafb30eedc39bfeca6e703bdb6de8e/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30332f776c456d6f7469636f6e2d736d696c6577697468746f6e6775656f75742e706e67/)), voila un ptit tuyau à vous mettre sous la dent pour ce début de week end !\!

Il peux être utile d’avoir un mini écran LCD couleur branché au rpi histoire d’avoir constamment un visuel de la console, d’afficher un plan domotique ou si vous souhaitez tout simplement faire du rpi un mini ordinateur ![Sourire](https://framabag.org/camo/49b4545a90722e5980f45f64fe963300a0fc7d24/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30332f776c456d6f7469636f6e2d736d696c652e706e67/).

Seulement voila, les mini écran pas cher, qui consomme peu et adaptable au raspberry PI, ça ne court pas les rues ![:)](https://framabag.org/camo/8b8a5d7f8c00af2281e3f24733a7180983b34066/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f7468656d65732f7477656e74797477656c76652f736d696c652f69636f6e5f6269676772696e2e706e67/) ! Une liseuse ? Trop cher ! Un écran classique ? Un peu encombrant et reste un peu cher ! Un cadre photo numérique ? Idéal mais peut être chiant à plugguer ! Lire dans les entrailles d’un poulet ? Sympa pour épater les amis mais il vous faut un poulet frais à chaque reboot…

L’astuce ? Prendre un écran de caméra de recul pour les voitures (oui oui, l’écran que vous n’aurez jamais dans votre R5 de prolo mais je vous assure qu’il y a des voitures qui ont ce genre de gadgets !! ![Rire](https://framabag.org/camo/4bfc14a4fadcca1a71bf7ca974b3164871df787d/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30332f776c456d6f7469636f6e2d6f70656e6d6f7574686564736d696c652e706e67/)).

[![2013-03-01 20.44.10](https://framabag.org/camo/48baae144f0becec47b08dd4a168ffa01ba5f001/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30332f323031332d30332d30312d32302e34342e31305f7468756d622e6a7067/ "2013-03-01 20.44.10")](http://blog.idleman.fr/wp-content/uploads/2013/03/2013-03-01-20.44.10.jpg)

L’avantage de l’écran ? On peux en trouver à partir de 20€, ca consomme que quick, ça prends pas de place et comble du bonheur : il dispose d’une entrée vidéo RCA (ça tombe bien, on à une  sortie vidéo RCA sur le raspberry PI !! Le ptit cube jaune sur la photo ci dessus)

[![2013-03-01 20.43.29](https://framabag.org/camo/3f5c9ae52a9b013f96ab16b12a446938ec11ffde/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30332f323031332d30332d30312d32302e34332e32395f7468756d622e6a7067/ "2013-03-01 20.43.29")](http://blog.idleman.fr/wp-content/uploads/2013/03/2013-03-01-20.43.29.jpg)

Évidemment il faudra de bons yeux, et un peu de jugeote pour couper et dénuder quelques fils mais vraiment des broutilles pour adapter ce genre d’écran au raspberry PI.

Moi j’ai commandé [un écran comme celui ci](http://www.amazon.fr/dp/B00AMXLF9A/ref=pe_205631_30430471_3p_dp_1)

[![image](https://framabag.org/camo/9993a8794b29b1b35fa0a9477d69ef9b3e63deed/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30332f696d6167655f7468756d622e706e67/ "image")](http://blog.idleman.fr/wp-content/uploads/2013/03/image.png)

mais il semble être en rupture de stock à l’heure ou je vous parle, je vous conseille donc de faire votre choix dans [les multiples autres marques/formats qui existent](http://www.amazon.fr/s/ref=nb_sb_noss/280-3366177-8223605?__mk_fr_FR=%C3%85M%C3%85Z%C3%95%C3%91&url=search-alias%3Delectronics&field-keywords=LCD+Rear+view+Monitor+for+car+backup+camera), en terme de branchement et de prix il se valent à peu près tous ![Sourire](https://framabag.org/camo/49b4545a90722e5980f45f64fe963300a0fc7d24/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30332f776c456d6f7469636f6e2d736d696c652e706e67/)

Donc pour ce qui est de l’adaptation du bininous ça ne m’a pas pris 2 minutes de comprendre le fonctionnement tellement c’est simple et bien fait !!

3 sorties sur l’écran :

**Une blanche :** C’est une des entrées vidéo RCA de l’écran  
**Une jaune :** C’est une des entrées vidéo RCA de l’écran au même titre que l’entrée blanche  
**Une rouge :** C’est l’a qu’on alimente l’écran, normalement c’est branché directement à la camera de recul qui s’occupe d’alimenter le tout

On notera les points suivants :

Si l’écran possède deux entrées vidéos, l’une semble être à l’endroit et l’autre refléter l’image à l’envers, regardez bien la datasheet de votre écran pour savoir lequel prendre entre le blanc et le jaune ![Sourire](https://framabag.org/camo/49b4545a90722e5980f45f64fe963300a0fc7d24/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30332f776c456d6f7469636f6e2d736d696c652e706e67/)

Aucun des ports n’est réellement adapté au rpi, il nous faudra couper le port rouge pour le relier à du 12V, et placer un adaptateur RCA entre l’entrée jaune(ou blanche) de l’écran et la sortie RCA du rpi, moi j’ai récupéré un vieux câble RCA, et j’ai tout coupé pour faire mon adaptateur maison

Bien que la datasheet vous conseillera du 12V continue pour alimenter l’écran (les batteries de voitures étant en 12v), l’écran n’a pas besoin d’autant, vous pourrez l’alimenter dans la plupart des cas avec beaucoup moins (dans mon cas une pile 9V à suffit)

**Les branchements :**

Coupez la partie rouge et dénudez le fil restant pour voir apparaitre deux fils à l’intérieur :  un noir (masse) et un rouge (alimentation positive) Il vous faudra donc relier le rouge et le noir à une alim/batterie 12V (ou 9V voir moins en fonction de votre écran).

l’entrée blanche (ou jaune de l’écran en fonction de comment vous voulez votre image ![Rire](https://framabag.org/camo/4bfc14a4fadcca1a71bf7ca974b3164871df787d/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30332f776c456d6f7469636f6e2d6f70656e6d6f7574686564736d696c652e706e67/)) doit être reliée à un adaptateur permettant de le brancher direct au rpi !

Et c’est tout !! ![Rire](https://framabag.org/camo/4bfc14a4fadcca1a71bf7ca974b3164871df787d/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30332f776c456d6f7469636f6e2d6f70656e6d6f7574686564736d696c652e706e67/) Notez bien que pour que votre écran s’allume il faut bien qu’il soit alimenté avec la batterie ET relié au port RCA d’un rapsberry allumé, sans quoi vous n’aurez aucune réaction de l’objet, ce qui peut être déstabilisant.

**Un petit décalage isn’t it?**

Vous noterez certainement que l’écran bouffe un peu la console par endroit, ceci est du à la très petite résolution de l’écran, cependant vous pouvez régler le problème en allant modifier le fichier /boot/config.txt de votre rpi (nb : il faut être logué en tant qu’administrateur ou faire un sudo pour modifier ce fichier).

Remplacez alors la partie avec les “overscans” commentés, par un overscan générale à 40 :

[![image](https://framabag.org/camo/083fe00ba365417841203dcb11a52457f7c4cc98/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30332f696d6167655f7468756d62312e706e67/ "image")](http://blog.idleman.fr/wp-content/uploads/2013/03/image1.png)

Puis redémarrez ! Ca devrait être mieux, cela dit 40 fonctionne bien avec mon écran mais si vous avez encore des soucis avec le votre, il vous faudra changer les valeurs jusqu’a ce que ça se cale correctement ![Sourire](https://framabag.org/camo/49b4545a90722e5980f45f64fe963300a0fc7d24/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30332f776c456d6f7469636f6e2d736d696c652e706e67/).

Notez bien que selon les pro du linux, c’est vraiment une technique de goret albinos et ce n’est pas du tout conseillé de modifier ce fichier, mais je n’ai pas trouvé de meilleure solution, si quelqu’un à mieux sous la main qu’il se manifeste ![Sourire](https://framabag.org/camo/49b4545a90722e5980f45f64fe963300a0fc7d24/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30332f776c456d6f7469636f6e2d736d696c652e706e67/)

**Et merde, pas d’adaptateur !**

Si vous n’avez pas d’adaptateur sous la main mais un câble rca compatible(branchable) avec votre rpi qui traine et que vous ne voulez pas lâcher 1 euros sur ebay, vous pouvez faire comme moi et couper la grosse partie avant les ports de manière a n’avoir plus que des fils

[![2013-03-01 20.12.32](https://framabag.org/camo/71350e328404ac4820364ecc9280f8cd7a18afe4/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30332f323031332d30332d30312d32302e31322e33325f7468756d622e6a7067/ "2013-03-01 20.12.32")](http://blog.idleman.fr/wp-content/uploads/2013/03/2013-03-01-20.12.32.jpg)

Vous chopez ensuite votre vieux câble

[![2013-03-01 19.50.40](https://framabag.org/camo/daa53bbe8da008932db71b571cbf9db78b709d2c/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30332f323031332d30332d30312d31392e35302e34305f7468756d622e6a7067/ "2013-03-01 19.50.40")](http://blog.idleman.fr/wp-content/uploads/2013/03/2013-03-01-19.50.40.jpg)

Vous reliez le fil de couleur rouge (ou jaune)du vieux câble, au fil de couleur jaune (ou blanche en fonction de l’image que vous souhaitez) de l’écran et la masse de l’écran (fil noir) à la masse de votre vieux câble (fil noir ou complètement dénudé en fonction de votre câble)

Puis vous reliez la masse de l’écran (fil noir) et la borne positive de l’écran (fil rouge) à votre batterie/alimentation 12V/9V.

Si il vous reste un fil(jaune ou blanc en fonction de celui que vous avez choisis) qui pendouille de l’écran dans le vide, c’est normal, vous pouvez le couper.

**Pour gagner de la place :**

Notez que si vous voulez en faire un appareil nomade ou revoir le design de l’ensemble, il peut être utile de réduire un peu la matière, vous pouvez facilement démonter l’écran (généralement quelques vices) histoire de le rendre le plus plat possible pour l’incorporer à une structure ou autre

[![2013-03-01 19.30.15](https://framabag.org/camo/ed34239c50b066ce563cea5e3e5f9bef800cf4db/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30332f323031332d30332d30312d31392e33302e31355f7468756d622e6a7067/ "2013-03-01 19.30.15")](http://blog.idleman.fr/wp-content/uploads/2013/03/2013-03-01-19.30.15.jpg)

Et si vous êtes un goret sans foi ni loi comme moi vous pouvez aussi dessouder la sortie RCA du rpi pour y souder directement les fils de votre écran (j’entends déjà les fans de la framboise me hurler au vente “héréttttiiiquuueeeuuuh””).

Voila les branchements à faire si comme moi vous avez dessoudé l’entrée RCA sans aucun remord (notez que c’est très chiant à dessouder, et encore plus à ressouder)

[![2013-03-01 19.32.20](https://framabag.org/camo/e933a5a19bee931457f474fe275f06742cd5d3ac/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30332f323031332d30332d30312d31392e33322e32305f7468756d622e6a7067/ "2013-03-01 19.32.20")](http://blog.idleman.fr/wp-content/uploads/2013/03/2013-03-01-19.32.20.jpg)

L’essentiel étant que la masse soit bien sur le gros trou du milieu, l’autre peut être indistinctement d’un coté ou de l’autre.

**Et sinon ?**

Notez que vous pouvez facilement à partir de la en faire un mini pc portable par exemple en achetant un [mini clavier + touchpad usb](http://www.ebay.fr/itm/Multi-media-Keyboard-Fly-Mouse-touchpad-presenter-for-PC-Black-/350610040910?pt=FR_JG_Informatique_Peripheriques_Claviers&hash=item51a1fca84e) ou pourquoi pas même une tablette en y ajoutant une dalle résistive ? (bon ok la c’est peut être un challenge un peu plus gros ![:)](https://framabag.org/camo/8b8a5d7f8c00af2281e3f24733a7180983b34066/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f7468656d65732f7477656e74797477656c76652f736d696c652f69636f6e5f6269676772696e2e706e67/) )

Bien à vous et bon appétit !

Idle
