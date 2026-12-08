---
title: "[DIY] Dock micro USB OTG"
url: "https://skyduino.wordpress.com/2013/02/15/diy-dock-micro-usb-otg/"
domain: "skyduino.wordpress.com"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 5
wallabag_id: 664599
status: unread
tags: []
---

# [DIY] Dock micro USB OTG

Source : [skyduino.wordpress.com](https://skyduino.wordpress.com/2013/02/15/diy-dock-micro-usb-otg/)

Bonjour tout le monde !

Pour notre projet tutoré à l’IUT nous avions besoin d’un dock micro usb OTG (je ne rentre pas dans les détails du projet en lui même ce serait trop long à expliquer).  
On trouve plein de câble micro usb OTG dans le commerce, souvent en import direct de chine, le tout pour moins de 10\$ voir moins.

Un câble « du commerce » c’est bien mais le problème c’est que ça prend de la place, qu’il soit coudé à 90° ou non !  
Pour notre projet nous avions plutôt besoin d’un dock « low profil » avec un connecteur micro usb câblé en OTG qu’un simple câble coudé.  
Après des heures de recherche sur ebay, dealExtreme & co le constat est sans appel, ça n’existe pas en « tout fait » …

Du coup, ni une ni deux, une commande de connecteur chez farnell, un petit typon sous Ares et voila ce que cela donne en image ;)

—

**Le connecteur :**

[![P1060128](https://skyduino.files.wordpress.com/2013/02/p1060128.jpg?w=750&h=624)](https://skyduino.files.wordpress.com/2013/02/p1060128.jpg)

J’ai choisi d’utiliser des connecteurs micro usb traversant miniature SANS « bouclier » de métal autour du connecteur afin d’éviter que le dock ne soit trop dur à brancher / débrancher.  
Pour ceux qui veulent la référence ce sont des ZX20-B-5S disponibles chez farnell pour un prix dérisoire.

[![P1060133](https://skyduino.files.wordpress.com/2013/02/p1060133.jpg?w=750&h=539)](https://skyduino.files.wordpress.com/2013/02/p1060133.jpg)

Aussi par miniature, j’entends « vraiment » miniature, le bout de pince que vous pouvez apercevoir sur la photo fait en réalité 2mm, ça vous donne une idée de la taille globale du connecteur.

—

**Mon « environnement de travail » :**

[![P1060136](https://skyduino.files.wordpress.com/2013/02/p1060136.jpg?w=750&h=615)](https://skyduino.files.wordpress.com/2013/02/p1060136.jpg)

Bon j’avoue c’est pas très « pro » comme environnement de travail ;)

—

**1er étape : le pré-câblage du connecteur :**

[![P1060137](https://skyduino.files.wordpress.com/2013/02/p1060137.jpg?w=750&h=1227)](https://skyduino.files.wordpress.com/2013/02/p1060137.jpg)

Comme les broches du connecteur ne font qu’un millimètre de long je ne pouvais pas les souder directement sur un morceau de pcb.  
L’astuce des câbles OTG « du commerce » utilisant ce genre de connecteur est d’insérer un pcb très fin entre les deux rangées de broches et de souder le connecteur directement dessus.

Le problème c’est qu’ils nous faillaient un dock, soit un connecteur perpendiculaire au câble.  
J’ai résolu le problème en soudant des fils de cuivre émaillés très fin à chaque broche du connecteur, fils qui seront soudés par la suite sur le pcb.

[![P1060140](https://skyduino.files.wordpress.com/2013/02/p1060140.jpg?w=750&h=926)](https://skyduino.files.wordpress.com/2013/02/p1060140.jpg)

Gros plan sur les soudures, ça m’a pris une bonne demi-heure pour tout souder et vérifier que les soudures étaient bonnes.

—

**2iéme étape : le pcb :**

[![P1060147](https://skyduino.files.wordpress.com/2013/02/p1060147.jpg?w=750&h=565)](https://skyduino.files.wordpress.com/2013/02/p1060147.jpg)

Ce que vous voyez là c’est ma cuisine … on a vu mieux comme atelier gravure …

Le typon a été réalisé sous Ares, puis transféré sur la plaque de cuivre au moyen d’une imprimante laser et de la célèbre méthode du « transfert de toner ».  
Pour la gravure en elle même je suis resté sur la solution « classique » du perchlorure de fer.

[![P1060148](https://skyduino.files.wordpress.com/2013/02/p1060148.jpg?w=750&h=520)](https://skyduino.files.wordpress.com/2013/02/p1060148.jpg)

Le pcb âpres 8 minutes de gravure à ~38°C, à ce stade il est prêt à être rincé.

[![P1060152](https://skyduino.files.wordpress.com/2013/02/p1060152.jpg?w=750&h=599)](https://skyduino.files.wordpress.com/2013/02/p1060152.jpg)

Le pcb rincé avec le toner encore présent sur les pistes de cuivre.

—

**3iéme étape : l’assemblage :**

[![P1060153](https://skyduino.files.wordpress.com/2013/02/p1060153.jpg?w=750&h=457)](https://skyduino.files.wordpress.com/2013/02/p1060153.jpg)

Vous remarquerez le magnifique effet miroir … c’est pas grave pour ce typon mais la prochaine fois je ferais plus attention.

[![P1060145](https://skyduino.files.wordpress.com/2013/02/p1060145.jpg?w=750&h=461)](https://skyduino.files.wordpress.com/2013/02/p1060145.jpg)

Petite particularité de mon câble USB OTG, celui ci est destiné à être « pluggé » dans une carte arduino !  
Les cartes arduino possédant un connecteur USB-B mâle (ou femelle je me rappelle jamais …) j’ai donc massacré deux câbles usb-a / usb-b pour faire mon câblage.

[![P1060156](https://skyduino.files.wordpress.com/2013/02/p1060156.jpg?w=750&h=488)](https://skyduino.files.wordpress.com/2013/02/p1060156.jpg)

Voila ce que ça donne une fois le câble (la partie usb-b) soudé sur le pcb, avec en plus un petit strap pour tenir le câble solidement en place.

—

**Les câbles OTG, trucs et astuces :**

Quand j’ai voulu tester mon câble OTG pour la première fois rien ne c’est passé … rien de chez rien, quedal, niét, nada !

[![P1060157](https://skyduino.files.wordpress.com/2013/02/p1060157.jpg?w=750&h=847)](https://skyduino.files.wordpress.com/2013/02/p1060157.jpg)

J’avais pourtant fait le test avec une clef usb (formaté en FAT) et l’application « usb otg helper » pour android, censée fonctionner parfaitement … mais sans succès.

L’astuce est vraiment conne, mais une fois qu’on la connait tout marche tout de suite beaucoup mieux !

[![difference_circuit_271738111300](https://framabag.org/camo/eebbac2a436bbcd056d1396ad29cd1fb66bfab3e/68747470733a2f2f736b796475696e6f2e66696c65732e776f726470726573732e636f6d2f323031332f30322f646966666572656e63655f636972637569745f3237313733383131313330302e6a70673f773d373530/)](https://skyduino.files.wordpress.com/2013/02/difference_circuit_271738111300.jpg)

Vous voyez la broche « sense » (aussi appelait « ID ») ?  
Si elle est flottante c’est un câble normal, si elle est reliée à GND c’est un câble OTG.

La différence est mince mais le résultat totalement différent !

[![P1060159](https://skyduino.files.wordpress.com/2013/02/p1060159.jpg?w=750&h=330)](https://skyduino.files.wordpress.com/2013/02/p1060159.jpg)

On voit clairement les deux fils GND et ID reliés ensemble sur cette photo.

Et bien sûr une fois les deux broches reliées tout marche parfaitement :

[![P1060162](https://skyduino.files.wordpress.com/2013/02/p1060162.jpg?w=750&h=750)](https://skyduino.files.wordpress.com/2013/02/p1060162.jpg)

Pour les curieux ceci est ma clef usb « d’installation linux », avec mon wallpaper, mon script d’installation apt-get, un log u-boot (qui sort de je ne sais où) et une image openWRT que je garde de côté pour mon eeepc.

À noter aussi que le galaxy S3 n’est pas à moi mais à l’IUT … je n’ai pas le budget pour m’acheter un téléphone à +450€ (j’ai un HTC HD2 flashé sous android 4.1 ça me suffit largement :)).

—

**Fabrication du dock :**

[![P1060164](https://skyduino.files.wordpress.com/2013/02/p1060164.jpg?w=750&h=701)](https://skyduino.files.wordpress.com/2013/02/p1060164.jpg)

Histoire de faire un truc « solide » j’ai collé le connecteur avec de la résine epoxy (tube avec deux composants à mélanger).  
Mes essais avec de la colle cyanoacrylate n’ont pas été concluant, c’était trop cassant.

[![P1060167](https://skyduino.files.wordpress.com/2013/02/p1060167.jpg?w=750&h=1127)](https://skyduino.files.wordpress.com/2013/02/p1060167.jpg)

Vous remarquerez le fait que le strap qui maintient le câble usb est volontairement fondu sur la gaine du câble pour éviter que celui ci ne bouge dans le futur.

—

**4iéme étape : soudure des fils :**

Tous d’abord les fils ont été coupés à la bonne longueur :

[![P1060168](https://skyduino.files.wordpress.com/2013/02/p1060168.jpg?w=750&h=1296)](https://skyduino.files.wordpress.com/2013/02/p1060168.jpg)

Puis avec une bonne « lampe loupe » et un fer à souder bien chaud ça donne ça :

[![P1060170](https://skyduino.files.wordpress.com/2013/02/p1060170.jpg?w=750&h=1098)](https://skyduino.files.wordpress.com/2013/02/p1060170.jpg)

Remarque : oui j’ai complétement raté le centrage de mon perçage sur la 1er plaque …  
Remarque 2 : les fils sont émaillés donc aucun risque de court-circuit ;)

—

**Fignolages :**

La colle chaude c’est la vie ! Je le répéterai jamais assez : bénis soit l’inventeur de la colle chaude !

[![P1060172](https://skyduino.files.wordpress.com/2013/02/p1060172.jpg?w=750&h=581)](https://skyduino.files.wordpress.com/2013/02/p1060172.jpg)

[![P1060175](https://skyduino.files.wordpress.com/2013/02/p1060175.jpg?w=750&h=445)](https://skyduino.files.wordpress.com/2013/02/p1060175.jpg)

—

**Résultat final :**

[![P1060176](https://skyduino.files.wordpress.com/2013/02/p1060176.jpg?w=750&h=566)](https://skyduino.files.wordpress.com/2013/02/p1060176.jpg)

(le deuxième câble est identique au premier ;))

Je peux vous garantir que vous trouverez jamais un connecteur micro USB OTG aussi DIY que celui là :)  
Le cout total s’élève à 3.5€ (pcb et colle exclut) par dock, soit pas grand chose au final.

Bon bidouillage et bon WE à tous ;)

### Partager :

### *Sur le même thème*
