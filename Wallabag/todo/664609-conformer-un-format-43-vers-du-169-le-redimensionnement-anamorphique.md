---
title: "Conformer un format 4:3 vers du 16:9, le redimensionnement anamorphique."
url: "http://goprohacks.blogspot.fr/2013/02/conformer-un-format-43-vers-du-169-le.html"
domain: "goprohacks.blogspot.fr"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:26+0200"
language: ""
reading_time: 4
wallabag_id: 664609
status: unread
tags: []
---

# Conformer un format 4:3 vers du 16:9, le redimensionnement anamorphique.

Source : [goprohacks.blogspot.fr](http://goprohacks.blogspot.fr/2013/02/conformer-un-format-43-vers-du-169-le.html)

La GoPro dispose de différents modes de prises de vues. C'est à la fois un avantage (selon que l'on doive cadrer en hauteur ou en largeur), et un inconvénient (lorsque l'on veut monter ensemble des images prises dans des modes aux ratios différents).

Les téléviseurs HD sont généralement dotés d'un ratio (rapport longueur/hauteur) de 16:9. C'est donc logiquement le format que l'on retrouve dans une large proportion parmi les productions.

La gestion des rushs en 4:3 sur une production en 16:9 a aussi tout du casse-tête.

Passons en revue les possibilités existantes.

Tout d'abord, partons de l'image originale, en format 4:3.  
Cela peut être du 1920x1440 ou du 1280x960 qui ont le même ratio : 1920/1440=1280/960=4/3=1,33

Pour convertir en 16:9, il conviendra alors de choisir le format inférieur le plus proche, à savoir 1920x1080 pour le 1440p ou bien le 1280x720 pour le 960p.  
Agrandir la vidéo sur le format supérieur aurait pour incidence de pixeliser la vidéo, ce qui n'est pas souhaitable en terme de qualité.

Revenons à notre exemple :  

- voici une image en 4:3 :

[TABLE]

  

- Simulons maintenant l'affichage de cette image sur un écran au format 16:9. L'image prendra toute la hauteur de l'écran, mais pas toute la longueur ; on obtiendra donc les "fameuses" bandes noires qui dans notre cas seront sur les côtés.

  L'inverse, un format 16:9 sur un écran 4:3 donnerait les bandes noires horizontales qu'on retrouvait sur nos écrans cathodiques lors de la diffusion des films du dimanche soir. On appelle cela de manière générique un "**letter box**". La volonté ici est de respecter au mieux le cadrage original du film, au dépends de l'exploitation de l'écran.

  Ci-dessous, nous sommes donc dans un cas de "letter box" un peu particulier, appelé "reverse letter box" ou encore "**pillar box**", puisque les bandes noires sont verticales.

|                                                                                                                                                                                                                                                                                                                                                                                                             |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [![Sans-titre-1copy.JPG](https://framabag.org/camo/1f7349168bbbafc42a11bf25f66ef398000c756e/687474703a2f2f342e62702e626c6f6773706f742e636f6d2f2d446638756159375a5156632f555357554c7930756c69492f4141414141414141424c6f2f6551494e784a4534492d772f733634302f53616e732d74697472652d31636f70792e4a5047/)](http://4.bp.blogspot.com/-Df8uaY7ZQVc/USWULy0uliI/AAAAAAAABLo/eQINxJE4I-w/s1600/Sans-titre-1copy.JPG) |
| image 4:3 sur un écran 16:9 en "pillar box"                                                                                                                                                                                                                                                                                                                                                                 |

  

-  Bien. Nouvelle possibilité : celle de zoomer sur une partie de l'image afin de remplir l'écran.  
  Cette technique est appelée "**Pan & Scan**". Elle est loin de faire l'unanimité puisque le cadrage source n'est pas entièrement restitué et que l'agrandissement peut générer une détérioration de l'image visible.

|                                                                                                                                                                                                                                                                                                                                                                                                             |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [![Sans-titre-3copy.JPG](https://framabag.org/camo/19dc0922066c11a769aa618a8f073e63ee21f59e/687474703a2f2f342e62702e626c6f6773706f742e636f6d2f2d645861364f533879454f552f555357555a6a44544657492f4141414141414141424c772f5a4a5662335452384e63342f733634302f53616e732d74697472652d33636f70792e4a5047/)](http://4.bp.blogspot.com/-dXa6OS8yEOU/USWUZjDTFWI/AAAAAAAABLw/ZJVb3TR8Nc4/s1600/Sans-titre-3copy.JPG) |
| image 4:3 sur écran 16:9 en "pan & scan". Les zones hachurées sont perdues. Sur l'écran, la demoiselle aura les pieds coupés, le spectateur à perruque : la tête.                                                                                                                                                                                                                                           |

-  Une autre manière d'utiliser toute la surface utile de l'écran consiste à étirer l'image en longueur (format **Widescreen**).  
  Inconvénient, le ratio n'étant plus respecté, l'image apparait aplatie. Le résultat n'est pas très heureux, la déformation enlevant tout réalisme.

|                                                                                                                                                                                                                                                                                                                                                                                                             |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [![Sans-titre-2copy.JPG](https://framabag.org/camo/1edbf63f081c019101c492c242f6346ee3c5347d/687474703a2f2f332e62702e626c6f6773706f742e636f6d2f2d306b6e355a39387177416f2f555357556c6f72305972492f4141414141414141424c342f47456d364368473934744d2f733634302f53616e732d74697472652d32636f70792e4a5047/)](http://3.bp.blogspot.com/-0kn5Z98qwAo/USWUlor0YrI/AAAAAAAABL4/GEm6ChG94tM/s1600/Sans-titre-2copy.JPG) |
| image 4:3 en widescreen sur un écran 16:9. L'image est aplatie.                                                                                                                                                                                                                                                                                                                                             |

  
Alors, c'est tout ?  
Et bien non, il y a des petites astuces, qui sont dérivées d'une pratique ayant cours dans le milieu professionnel et que l'on appelle anamorphose.  
La problématique venait à l'origine des films utilisés en cinéma, dont le ratio ne correspondait pas à celui des écrans larges des salles de cinéma. Des lentilles anamorphiques ont donc été utilisées pour compresser en largeur sur les films trop étroit l'intégralité de la scène filmée. En salle, une autre lentille anamorphique apposée sur le projecteur permet alors de restituer la scène sans l'effet de compression.

Si cela parait abstrait, jetez un œil aux anamorphoses de [Julian Beever](http://www.julianbeever.net/index.php?option=com_phocagallery&view=category&id=2&Itemid=8). Les effets 3D ne sont perceptibles que sous un angle bien précis, au delà duquel l'image parait déformée.

L'idée maintenant est de simuler numériquement une anamorphose pour limiter la perception de la déformation.

Cette technique est réalisable sur certains logiciels de montage, par exemple sous Final Cut avec le plugin gratuit "[Andy's Elastic Aspect](http://www.finalcutters.com/products/andys-elastic-aspect)". L'idée est de faire une contre-déformation sur le centre de l'image, qui constitue le point important visuellement, et d'étirer les bords, là où la déformation se remarquera moins et correspondra plus ou moins à un aspect fisheye typique de la GoPro.

Le logiciel maison de chez GoPro offre également cette possibilité, de manière très simplifiée et sobrement intitulée "H.Dynamic".

Petit tuto vite fait :

1.  On commence par importer la vidéo qui est au format 4:3. Si besoin, on détermine les points d'entrée et sortie de la séquence exacte que l'on veut conformer à l'aide des boutons "IN" et "OUT". Ne prenez que la partie qui vous sera utile, vous économiserez à votre ordinateur du temps de calcul.
    [![1.png](https://framabag.org/camo/a5a255c138a22f088993f3e3cf2cd7c232ba3dab/687474703a2f2f322e62702e626c6f6773706f742e636f6d2f2d59745a716b7235793753772f55535762794f30505f51492f4141414141414141424d512f496237524231484544316b2f733634302f312e706e67/)](http://2.bp.blogspot.com/-YtZqkr5y7Sw/USWbyO0P_QI/AAAAAAAABMQ/Ib7RB1HED1k/s1600/1.png)
2.  On se rend dans les paramètres avancés.  
3.  Si la vidéo est une 1440p, on choisit le format 1080p, si elle est en 960, le format 720p.
    [![2.png](https://framabag.org/camo/69c8cc285181eedb650257a3d6dd185235b9fdd5/687474703a2f2f322e62702e626c6f6773706f742e636f6d2f2d666769385a3073786755632f55535765537859756339492f4141414141414141424d6f2f387238615a734570376e492f733634302f322e706e67/)](http://2.bp.blogspot.com/-fgi8Z0sxgUc/USWeSxYuc9I/AAAAAAAABMo/8r8aZsEp7nI/s1600/2.png)
4.  Si l'option est rendue disponible, on n'oublie pas de confirmer en cochant la case que l'on veut du 16:9
    [![3.png](https://framabag.org/camo/4447cb228fc9e201199ad14f26903712f7964d70/687474703a2f2f342e62702e626c6f6773706f742e636f6d2f2d794d6b386976316b35696b2f555357656f4359564374492f4141414141414141424d772f4f4347654c6759505732512f733634302f332e706e67/)](http://4.bp.blogspot.com/-yMk8iv1k5ik/USWeoCYVCtI/AAAAAAAABMw/OCGeLgYPW2Q/s1600/3.png)
5.  On valide les paramètres avancés
    [![4.png](https://framabag.org/camo/c12b04e02009c6f2b5986315eaa30f696a6daa1d/687474703a2f2f332e62702e626c6f6773706f742e636f6d2f2d65705254794e31645a64672f5553576535447a37796c492f4141414141414141424d342f46324c496b384c3667674d2f733634302f342e706e67/)](http://3.bp.blogspot.com/-epRTyN1dZdg/USWe5Dz7ylI/AAAAAAAABM4/F2LIk8L6ggM/s1600/4.png)
6.  On ajoute la séquence à la liste d'attente  
7.  On lance la conversion  
8.  Une fois la conversion terminée, on passe à l'étape d'édition. On se rend alors compte que l'image est bien en 16:9 widescreen. Le cercle "témoin" de notre exemple est devenu aplati. Beurk.
    [![aplati.png](https://framabag.org/camo/0d9a821bca963ac9eeb694c21420acb52d9b10f1/687474703a2f2f312e62702e626c6f6773706f742e636f6d2f2d71316176776b4a6f455f512f555357664b73376e6e58492f4141414141414141424e412f4a686758786a643073636b2f733634302f61706c6174692e706e67/)](http://1.bp.blogspot.com/-q1avwkJoE_Q/USWfKs7nnXI/AAAAAAAABNA/JhgXxjd0sck/s1600/aplati.png)
9.  on va corriger cela en utilisant le curseur H.DYNAMIC en le tirant vers la gauche.  
    Ici sur notre cas d'image simple, nous n'avons pas hésité à y aller franchement. Si la déformation sur les bords est trop importante, soyez plus subtils.
    [![5.png](https://framabag.org/camo/63e6fb183a1f00543d7ee0395249048c4effa1de/687474703a2f2f342e62702e626c6f6773706f742e636f6d2f2d545a4d6c307261612d31412f555357665a3244794446492f4141414141414141424e492f484e2d4b723037596c46342f733634302f352e706e67/)](http://4.bp.blogspot.com/-TZMl0raa-1A/USWfZ2DyDFI/AAAAAAAABNI/HN-Kr07YlF4/s1600/5.png)
10. Il ne reste plus qu'à exporter la séquence !

  
Le résultat avec notre image d'exemple de tout à l'heure :  

|                                                                                                                                                                                                                                                                                                                                                                         |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [![mixcopy.JPG](https://framabag.org/camo/20bb9f768a41c43e002b4f2ea9e9f4a8dd914620/687474703a2f2f332e62702e626c6f6773706f742e636f6d2f2d79337836386e68644b47732f555357662d5264735f58492f4141414141414141424e592f755853457278675f6d396f2f733634302f6d6978636f70792e4a5047/)](http://3.bp.blogspot.com/-y3x68nhdKGs/USWf-Rds_XI/AAAAAAAABNY/uXSErxg_m9o/s1600/mixcopy.JPG) |
| Cliquer pour voir l'image en grand.                                                                                                                                                                                                                                                                                                                                     |

A droite : l'image originale en 4:3  
En haut à gauche un format widescreen standard (image déformée)  
En bas à gauche, le résultat de la transformation anamorphique. Le résultat, au moins pour le centre de l'image, parait beaucoup plus naturel, et plus conforme aux images obtenues avec la GoPro.

.
