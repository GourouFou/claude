---
title: "LES R�GULATEURS INT�GR�S"
url: "http://www.d-fie.com/fichiers_dfie/pages_techniques/regulateurs.htm"
domain: "www.d-fie.com"
created_at: "2017-05-23T02:18:34+0200"
updated_at: "2017-05-23T02:18:35+0200"
language: ""
reading_time: 11
wallabag_id: 664709
status: unread
tags: []
---

# LES R�GULATEURS INT�GR�S

Source : [www.d-fie.com](http://www.d-fie.com/fichiers_dfie/pages_techniques/regulateurs.htm)

**LES R�GULATEURS INT�GR�S**

 

|                                                                                                                                                                                                                                     |                                                                                                                                                                                                                    |                                                                                                                                                                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![regul001.gif](https://framabag.org/camo/ced6e5bdf9bf496aeda5f3bfee89c53cf8c6e63f/687474703a2f2f7777772e642d6669652e636f6d2f66696368696572735f646669652f70616765735f746563686e69717565732f696d616765732f726567756c3030312e676966/) | Pourquoi "int�gr�"? Parce que ces composants sont en fait constitu�s de tout un circuit electronique int�gr� dans un seul et m�me bo�tier. Ces r�gulateurs sont donc en fait des circuits int�gr�s � part enti�re. | ![regul002.gif](https://framabag.org/camo/ee1fc01b67a57163594be55d63d5712c297f09b2/687474703a2f2f7777772e642d6669652e636f6d2f66696368696572735f646669652f70616765735f746563686e69717565732f696d616765732f726567756c3030322e676966/) |

Que r�gulent ces r�gulateurs? Ils r�gule la tension entre la broche de sortie S et leurs broche de "r�f�rence" M.  
Ces r�gulateurs ressemblent beaucoup � des transistors... Mais ne vous trompez pas.  

------------------------------------------------------------------------

**Comment est fait un r�gulateur int�gr�?**

  
![regul004.gif](https://framabag.org/camo/f142301b57b45002414a1f41b320aad9c1a049d5/687474703a2f2f7777772e642d6669652e636f6d2f66696368696572735f646669652f70616765735f746563686e69717565732f696d616765732f726567756c3030342e676966/) Voici le sch�ma fonctionnel d'un r�gulateur.  
Le principe est simple: Us agit sur E1. En effet, E1 et Us ne sont li� que par la relation du **pont diviseur de tension.** Par exemple: Si on veut Us=5V. On va mettre, par exemple, R1=R2=1M�gohm (grosse valeur pour �viter de perdre trop de courant). On � donc:  
E1 = Us . \[R2 / (R2 + R1)\]   
Donc, E1 = Us . \[1MW / (1MW + 1MW)\]   
On a donc: E1 = (1/2)Us. Donc, dans le cas id�al (lorsque Us correspond � la tension voulue, c'est � dire, 5V), on a E1=2,5V.  
**Ref.** fournit une tension fixe de r�f�rence. Ici donc, 2,5V.  
Ensuite, l'amplificateur diff�rentiel (aussi appel� "amplification d'erreur") va amplifier ma diff�rence de tension enter la tension de r�f�rence E0 et la tension E1. Cet amplificateur commande ensuite un transistor dit "transistor ballast"  
**B** est le fameux transistor ballast. Il agit sur Us en fonction de la commande re�ue en provenance de l'amplificateur d'erreur.  
Maintenant, on branche une r�sistance entre la sortie de ce r�gulateur et la masse. On aura donc Us=5V (si c'est un r�gulateur 5V).  
On diminue cette r�sistance. Que se passe-t-il? Dans un premier temps, Us va diminuer. Ce qui aura pour effet de faire diminuer E1. On a donc E1\<E0. L'amplificateur d'erreur -qui compare E0 et E1- va d�tecter cette chute et envoyer du courant dans la base du transistor-ballast. Le transistor qui est alors plus solliciter va augmenter le courant qui le traverse (entre le collecteur et l'�metteur) Le courant de sortie du r�gulateur va donc augmenter: Courant plus fort sur une r�sistance plus faible: on retombe sur nos pieds (puisque Us=R.Is, si R diminue mais que Is augmente, tout se compense).  
Et maintenant, on remet la r�sistance d'origine. Alors, dans un premier temps, Us augmente. Ce qui a pour effet d'augmenter E1. On a E1\>E0, l'amplificateur d'erreur va donc "freiner" le ballast. Celui-ci va donc envoyer moins de courant. Et moins de courant pour une r�sistance plus �lev�e... On retrouve donc toujours Us stable (sauf au moment du "changement" de la r�sistance de sortie... Et c'est l� le d�faut d'un r�gulateur. Mais on peut att�nuer ce d�faut).  
Bon, je sais, vous allez me dire "Mais E0 -La tension de r�f�rence- est d�j� une tension stabilis�e... Pourquoi ne pas l'utiliser directement?" Vous allez comprendre...

![regul005.gif](https://framabag.org/camo/bd541a214af5b67192fd8aec7914670caf264006/687474703a2f2f7777772e642d6669652e636f6d2f66696368696572735f646669652f70616765735f746563686e69717565732f696d616765732f726567756c3030352e676966/)

Pour cr�er la tension de r�f�rence, on utilise une **diode zener** (DZ1). Utiliser E0 directement (Ici E0 est donc Us). Probl�me: DZ consomme du courant en quantit� non n�gligeable: le montage consomme (par DZ1) sans pour autant �tre efficace (il ne reste plus grand chose pour R2). La solution pour �viter une trop grande consommation est d'augmenter la valeur de la r�sistance de protection R1. Dans ce cas, le montage consomme certes moins de courant, mais il n'y a pas plus de courant pour R2...  
Que faire alors?  
En fait, on utilise tout simplement ce montage:  
![regul006.gif](https://framabag.org/camo/38c538379563cda1cc20e0eded47d134b33e62d8/687474703a2f2f7777772e642d6669652e636f6d2f66696368696572735f646669652f70616765735f746563686e69717565732f696d616765732f726567756c3030362e676966/) Ici, on peut mettre R3 � une valeur �lev�e: Cela �vitera donc la consommation trop importante de courant. Le courant disponible pour l'AO est alors certes faible, mais l'AO � un avantage tr�s int�ressant: Il n'a pas besoin de beaucoup de courant en entr�e... On consid�re m�me que le courant d'entr�e de l'AO est nul (car il est tellement faible qu'il est n�gligeable). On peut donc avoir R3 � une valeur tr�s �lev�e sans probl�me. De m�me, le pont R1-R2 peut lui aussi �tre constitu� de r�sistances �lev�es (d'o� la valeur de 1 m�gohm que j'ai choisis plus haut).  
On reprend donc l'explication plus haut: Si on fixe R1=R2, on a E1=0,5.Us. Si le r�gulateur est pr�vu pour r�guler en 5V, on choisira D1 (une diode zener) d'une valeur de 2,5V (donc, E0=2,5V). Comme E1=0,5.Us, en temps normal, on a Us=5V =\> E1 = 2,5V.  
On a donc E0=E1. La diff�rence entre les deux est nulle et l'AO commande le transistor de telle mani�re que celui-ci sorte un courant I2 qui permet d'avoir Us=5V.  
En augmentant la r�sistance de charge (non repr�sent� ici. Cette r�sistance est en fait tout le montage derri�re -je parle d'augmenter la r�sistance, mais cela revient au fait que le montage qui est derri�re consomme moins de courant...-), on aura donc Us qui va augmenter (ben oui: Us=I2.R. Si R augmente alors que I2 ne bouge pas, Us augmente). E1 va alors augmenter et l'AO va commander au transistor d'envoyer moins de courant.  
Si le transistor envois moins de courant; alors, Us va diminuer (Us=I2.R. Si I2 diminue, Us diminue...) et va donc faire diminuer E1 jusqu'� avoir E1=E0=2,5V (donc, Us=5V).  
On a donc un pic de tension sur Us lorsque la r�sistance � augment�e (ou lorsque le montage qui est derri�re s'est mis � moins consommer).  
On peut am�liorer ce syst�me gr�ce � un condensateur derri�re qui va "absorber" le pic.  
A l'inverse, si le montage demande plus de courant, Us va diminuer (puis se re-stabiliser). On aura donc l� aussi un "pic" (mais "a l'envers": on l'appelle "pic n�gatif" m�me si la tension reste positive). Avec un condensateur derri�re, �a va permettre de diminuer ce pic (car le condensateur va se d�charger afin de fournir provisoirement le courant manquant).  
Tout ce syst�me (Diode zener + r�sistances + AO + transistor) est int�gr� dans un seul bo�tier (qui ressemble fort � un transistor). Souvent, le syst�me int�gre �galement une protection contre les court-circuits (c'est fous tout ce qu'on peut mettre dans une petite boite :-) et encore, le sch�ma est simplifi�... Il peut y avoir 18 transistors, 22 r�sistances et 3 diode zener! (r�gulateur de type 79Lxx) Tout �a dans un truc pas plus grand que l'ongle...).

------------------------------------------------------------------------

**Utilisation d'un r�gulateur**

**Augmenter la tension de sortie**

Un r�gulateur r�gule (sans blague...). Plus pr�cis�ment, il stabilise la tension qui se trouve ENTRE LA BROCHE DE SORTIE "S" ET LA BROCHE DE R�F�RENCE "M".  
C'est � dire que si vous prenez un r�gulateur 12V, et que vous mettez sa broche M � 1V, vous avez une tension r�gul�e de 13V (� gauche).

|                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![regul007.gif](https://framabag.org/camo/3c2bcd5433b1f1cbe7048e733034fe042503601d/687474703a2f2f7777772e642d6669652e636f6d2f66696368696572735f646669652f70616765735f746563686e69717565732f696d616765732f726567756c3030372e676966/) | ![regul008.gif](https://framabag.org/camo/4d8e3665540c320c9304999c1625a1f813be8af0/687474703a2f2f7777772e642d6669652e636f6d2f66696368696572735f646669652f70616765735f746563686e69717565732f696d616765732f726567756c3030382e676966/) |

  
Concr�tement, vous pouvez mettre une diode entre la broche M et la masse. Si vous utilisez un r�gulateur 8V, vous aurez ainsi environ 8,6V en sortie (� droite).  
Et vous pouvez aussi mettre 2 diodes. Ainsi, avec un r�gulateur 8V, vous aurez en sortie 8+0,6+0,6=9,2V... Et ainsi de suite... vous pouvez mettre 3,4 ou 5 diodes...  
Bon, �videmment, vous ne pourrez aller que de 0,6V en 0,7V. On peut mieux faire.  
L'id�al, �a serait d'envoyer sur M une tension fixe (comme ci-dessus, on a fix� � 1V la patte M). Comment faire pour obtenir cette tension fixe? Tout simplement, on va utiliser la sortie du r�gulateur et abaisser cette tension gr�ce � un pont diviseur. ![regul009.gif](https://framabag.org/camo/b67e020cc5b7fa945b1f7cf6c4bf344c00af5ea3/687474703a2f2f7777772e642d6669652e636f6d2f66696368696572735f646669652f70616765735f746563686e69717565732f696d616765732f726567756c3030392e676966/) Et comment calculer R1 et R2? En effet, la tension de sortie Us d�pend de la tensions sur M (la tension aux bornes de R2), qui elle-m�me d�pend de R1, R2 et...de la tension Us... Alors, c'est un petit casse-t�te. Heureusement, je vais vous livrer les formules sur un plateau:  
En fait, Us = Vreg . \[(R2 / R1) + 1\].  
Vreg est la tension du r�gulateur (celle que fournit le r�gulateur entre S et M; par exemple, un r�gulateur 7805 fournit une tension de 5V, donc, Vreg=5V). On peut donc trouver:  
R1 = Vreg / 0,025  
R2 = (Us - Vreg) / 0,025  
*(0,025 est la valeur du courant (en amp�re =\> donc 25mA) qui passera dans R1, R2 et sur la patte M du r�gulateur)*  
Il est ainsi possible de r�aliser une alimentation variable en rempla�ant R2 par un potentiom�tre:  
![regul010.gif](https://framabag.org/camo/52b724c73ac0ae4bb3698190adf6b36a9c5fab59/687474703a2f2f7777772e642d6669652e636f6d2f66696368696572735f646669652f70616765735f746563686e69717565732f696d616765732f726567756c3031302e676966/)

Dans ce cas, on a R = Vreg / 0,025  
Et P = (Usmax-Vreg) / 0,025  
(Ou Usmax est la valeur maximale que l'on veut pour Us. Us pourra donc varier entre Vreg et Usmax).

**Les condensateurs d'entr�e et de sortie**

![regul011.gif](https://framabag.org/camo/226ebe3807e66ca6b42f971228202e83f58d9f11/687474703a2f2f7777772e642d6669652e636f6d2f66696368696572735f646669652f70616765735f746563686e69717565732f696d616765732f726567756c3031312e676966/) Alors, Ce se calcule de la mani�re suivante:  
Cemin = (0,02 . Is) / Ue  
Is est la tension maxi que peut d�biter le r�gulateur et Ue est la valeur de la tension d'entr�e...  
Avec Ue en volts et Is en amp�res, on � Cemin en Farads (Oui, Cemin: si l'on ne trouve pas la valeur calcul�e, on choisira un condensateur ayant une valeur **sup�rieure** � celle calcul�e)  
A partir de l�, on peut trouver Cs dont la valeur doit �tre 10 fois inf�rieures � celle de Ce.  
Exemple: Le r�gulateur peut d�biter 1A. On applique une tension de 15V sur l'entr�e.  
On a alors Cemin = (0,02 .1) / 15 = 0,02 / 15 = 0,0013 F, soit 1333�F  
Comme 1333�F n'est pas une valeur normalis�e, vous pourrez prendre 2200�F (1333�F est la valeur **minimale** (il s'agit de Ce**min**) du condensateur, on prend donc une valeur sup�rieure � celle calcul�e).  
On prendra donc Cs = 220�F. (2200/10=220...)  
Quant aux condensateurs C, on prend g�n�ralement 100nF comme valeur. Il est pr�f�rable de mettre ces condensateurs (�limination des parasites et tous ces trucs sympas)  
PR�CISION: Si Ce et Cs se branchent entre les pattes du r�gulateur et la masse, les condensateurs C se branchent entre les pattes du r�gulateur (E et S) et la patte M...  
Lorsque M est � la masse, il n'y a pas de diff�rence, mais il y en a une si M n'est pas directement � la masse (quand on veut augmenter la tension de sortie par exemple, comme les sch�mas ci-dessus). Donc, **Ce et Cs � la masse, et C � la patte M.**

------------------------------------------------------------------------

**Les diff�rents types de r�gulateurs**

Un r�gulateur se reconna�t gr�ce � son num�ro.  
Les deux premiers chiffres indiquent le type de r�gulateur: positif ou n�gatif (c'est � dire s'il va sortir une tension positive entre S et M (V_(S)\>V_(M)) ou s'il va sortir une tension n�gative entre S et M (V_(S)\<V_(M)). Les r�gulateurs "78" sont des r�gulateurs positifs. Les "79" sont des r�gulateurs n�gatifs.  
Les deux derniers chiffres indiquent la tension de sortie: 05, 08, 12, 15,18 ou 24 volts.  
Ainsi, le r�gulateur 7805 � une tension de sortie de +5V entre S et M (U_(SM) = +5V)  
En revanche, le r�gulateur 7912 nous donne une tension U_(SM) = -12V  
Entre les deux premiers et les deux derniers chiffres, on peut parfois trouver un L (comme "Low"). Ce L indique que le courant que peut d�biter le r�gulateur est dix fois moindre que les r�gulateurs sans le L. (un r�gulateur faible courant est limit� � 0,1A contre 1A pour les autres).  
Ainsi, le r�gulateur 7824 peut sortir du 24V/1A (U_(SM) = 24 V et Ismax = 1A) alors que le 79L08 peut sortir du -8V/0,1A (U_(SM) = -8V et Ismax = 0,1A)  
On trouve donc les r�gulateurs suivants:

|       |        |       |       |        |       |         |
|-------|--------|-------|-------|--------|-------|---------|
| Type  | U_(SM) | Ismax | type  | U_(SM) | Ismax | Boitier |
| 78L05 | +5V    | 100mA | 79L05 | -5V    | 100mA | 1       |
| 78L08 | +8V    | 100mA | 79L08 | -8V    | 100mA | 1       |
| 78L09 | +9V    | 100mA | 79L09 | -9V    | 100mA | 1       |
| 78L10 | +10V   | 100mA | 79L10 | -10V   | 100mA | 1       |
| 78L12 | +12V   | 100mA | 79L12 | -12V   | 100mA | 1       |
| 78L15 | +15V   | 100mA | 79L15 | -15V   | 100mA | 1       |
| 78L18 | +18V   | 100mA | 79L18 | -18V   | 100mA | 1       |
| 78L24 | +24V   | 100mA | 79L24 | -24V   | 100mA | 1       |
| 78M05 | +5V    | 500mA | 79M05 | -5V    | 500mA | 2       |
| 78M08 | +8V    | 500mA | 79M08 | -8V    | 500mA | 2       |
| 78M09 | +9V    | 500mA | 79M09 | -9V    | 500mA | 2       |
| 78M10 | +10V   | 500mA | 79M10 | -10V   | 500mA | 2       |
| 78M12 | +12V   | 500mA | 79M12 | -12V   | 500mA | 2       |
| 78M15 | +15V   | 500mA | 79M15 | -15V   | 500mA | 2       |
| 78M18 | +18V   | 500mA | 79M18 | -18V   | 500mA | 2       |
| 78M24 | +24V   | 500mA | 79M24 | -24V   | 500mA | 2       |
| 7805  | +5V    | 1A    | 7905  | -5V    | 1A    | 2       |
| 7808  | +8V    | 1A    | 7908  | -8V    | 1A    | 2       |
| 7809  | +9V    | 1A    | 7909  | -9V    | 1A    | 2       |
| 7810  | +10V   | 1A    | 7910  | -10V   | 1A    | 2       |
| 7812  | +12V   | 1A    | 7912  | -12V   | 1A    | 2       |
| 7815  | +15V   | 1A    | 7915  | -15V   | 1A    | 2       |
| 7818  | +18V   | 1A    | 7918  | -18V   | 1A    | 2       |
| 7824  | +24V   | 1A    | 7924  | -24V   | 1A    | 2       |
| 78S05 | +5V    | 2A    | 79S05 | -5V    | 2A    | 2       |
| 78S08 | +8V    | 2A    | 79S08 | -8V    | 2A    | 2       |
| 78S09 | +9V    | 2A    | 79S09 | -9V    | 2A    | 2       |
| 78S10 | +10V   | 2A    | 79S10 | -10V   | 2A    | 2       |
| 78S12 | +12V   | 2A    | 79S12 | -12V   | 2A    | 2       |
| 78S15 | +15V   | 2A    | 79S15 | -15V   | 2A    | 2       |
| 78S18 | +18V   | 2A    | 79S18 | -18V   | 2A    | 2       |
| 78S24 | +24V   | 2A    | 79S24 | -24V   | 2A    | 2       |
| 78T05 | +5V    | 3A    | 79T05 | -5V    | 3A    | 2       |
| 78T08 | +8V    | 3A    | 79T08 | -8V    | 3A    | 2       |
| 78T09 | +9V    | 3A    | 79T09 | -9V    | 3A    | 2       |
| 78T10 | +10V   | 3A    | 79T10 | -10V   | 3A    | 2       |
| 78T12 | +12V   | 3A    | 79T12 | -12V   | 3A    | 2       |
| 78T15 | +15V   | 3A    | 79T15 | -15V   | 3A    | 2       |
| 78T18 | +18V   | 3A    | 79T18 | -18V   | 3A    | 2       |
| 78T24 | +24V   | 3A    | 79T24 | -24V   | 3A    | 2       |
| 78H05 | +5V    | 5A    |       |        |       | 3       |
| 78H12 | +12V   | 5A    |       |        |       | 3       |
| 78H15 | +15V   | 5A    |       |        |       | 3       |
| 78H24 | +24V   | 5A    |       |        |       | 3       |
| 78P05 | +5V    | 10A   |       |        |       | 3       |
| 78P12 | +12V   | 10A   |       |        |       | 3       |
| 78P15 | +15V   | 10A   |       |        |       | 3       |
| 78P24 | +24V   | 10A   |       |        |       | 3       |

Enfin, voici le brochage des diff�rents r�gulateurs:

[TABLE]
