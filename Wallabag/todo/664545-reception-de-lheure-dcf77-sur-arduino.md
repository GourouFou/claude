---
title: "Réception de l'heure DCF77 sur Arduino"
url: "http://www.idreammicro.com/post/dcf77-arduino"
domain: "www.idreammicro.com"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 4
wallabag_id: 664545
status: unread
tags: []
---

# Réception de l'heure DCF77 sur Arduino

Source : [www.idreammicro.com](http://www.idreammicro.com/post/dcf77-arduino)

[![P1010072_r800.jpg](https://framabag.org/camo/4c032576c19d7d188751746881b4576f2db6af9a/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f50313031303037325f723830302e6a7067/ "P1010072_r800.jpg, juin 2012")](https://framabag.org/camo/4c032576c19d7d188751746881b4576f2db6af9a/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f50313031303037325f723830302e6a7067/ "P1010072_r800.jpg")

DCF77 est un système de transmission de l'heure légale par ondes radio. Il a été mis en service le 1^(er) janvier 1959 par la [Physikalisch-Technische Bundesanstalt (PTB)](http://www.ptb.de/), sur une initiative du gouvernement allemand. Son émetteur est situé à [Mainflingen](https://maps.google.fr/maps?q=Mainflingen&hl=fr&sll=50.265112,8.765653&sspn=0.766371,2.113495&t=h&hnear=Mainflingen,+Allemagne&z=15) en Allemagne. Il possède une horloge atomique au césium et donne l'heure absolue, avec un écart théorique d'une seconde d'erreur pour un million d'années.

L'information est émise en grandes ondes par un émetteur de 30 kW dont la portée est de 1500 km. Elle est recevable sur plusieurs pays ouest-européens, dont la France métropolitaine, l'Allemagne ou l'Italie. De nombreux appareils du quotidien reçoivent l'heure DCF77 : stations météo, radio-réveils, etc...

Des modules de réception DCF77 sont disponibles pour le grand public, et notamment celui que cet article propose de mettre en œuvre avec [Arduino](/arduino.cc). Plutôt que de développer une nouvelle bibliothèque, on utilisera la bibliothèque Funkuhr développée par [Fiendie](http://fiendie.net).

## Module de réception DCF77

Le module de réception DCF77 utilisée dans cet article est commercialisé par [Conrad](http://www.conrad.fr/platine_de_reception_dcf_p_48674_49802_836661_213107_FAS) sous la référence 641138-62. Le schéma des connexions figure ci-dessous :

[![Platine.png](https://framabag.org/camo/dbd7acb8222495a8294532c365e302f9fd9663a9/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f2e506c6174696e655f6d2e6a7067/ "Platine.png, juin 2012")](http://www.idreammicro.com/public/posts/arduino-dcf77/Platine.png "Platine.png")

On constate que ce récepteur propose deux sorties : la première est normale et la seconde est inversée. Les sorties étant à [collecteur ouvert](http://fr.wikipedia.org/wiki/Collecteur_ouvert), il est nécessaire de placer une résistance de *pull-up* sur la sortie que l'on souhaite utiliser.

## Schéma de câblage

Le schéma de câblage du module de réception DCF77 à l'[Arduino Uno](http://arduino.cc/en/Main/ArduinoBoardUno) est le suivant :

[![Arduino_DCF77_bb.png](https://framabag.org/camo/cc2d829940065489c0ca6f19e2b447aee801541b/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f41726475696e6f5f44434637375f62622e706e67/ "Arduino_DCF77_bb.png, juin 2012")](https://framabag.org/camo/cc2d829940065489c0ca6f19e2b447aee801541b/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f41726475696e6f5f44434637375f62622e706e67/ "Arduino_DCF77_bb.png")

Les alimentations sont reliées comme il se doit. La résistance de *pull-up* est bien présente. La sortie de signal DCF77 du module de réception est connectée sur l'entrée numérique n°2, celle-ci étant également une entrée d'interruption.

\[[Télécharger le projet Fritzing](http://www.idreammicro.com/public/posts/arduino-dcf77/Arduino_DCF77.fzz)\]

## Bibliothèque fiendie/Funkuhr

La bibliothèque [Funkuhr](https://github.com/fiendie/Funkuhr) de [Fiendie](http://fiendie.net) permet de gérer un module de réception de l'heure DCF77. Les récepteurs DCF77 peuvent être classés en deux catégories en fonction de leur signal de sortie :

- les récepteurs à signal de sortie normal ;
- les récepteurs à signal de sortie inversé.

La bibliothèque Funkuhr ne gère que les premiers. Plutôt que de modifier la bibliothèque pour qu'elle gère les seconds, et que par conséquent elle ne puisse plus gérer les premiers, [iDreamMicro](http://www.idreammicro.com) préfère rendre la bibliothèque configurable.

La bibliothèque Funkuhr utilise deux broches d'entrée/sortie. La première sert à recevoir le signal fourni par le récepteur DCF77. La seconde sert à piloter une *LED* indiquant l'état de la réception. Malheureusement il n'est pas possible de modifier celles qui sont utilisées.

Pour remédier à ce manque de souplesse, [iDreamMicro](http://www.idreammicro.com) a donc créé un [*fork*](https://github.com/iDreamMicro/Funkuhr) disponible sur GitHub.

## *Fork* iDreamMicro/Funkuhr

### Configuration de la bibliothèque

Dans le fichier source [*Funkuhr.cpp*](https://github.com/iDreamMicro/Funkuhr/blob/master/Funkuhr.cpp), on ajoute les variables statiques *m_intNumber*, *m_dcf77Pin*, *m_blinkPin* et *m_invertedSignal* :

[![003\_-\_Funkuhr_cpp_static_members.png](https://framabag.org/camo/f68023cd426941ae67d937ea7c51b08f02f5bd06/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3030335f2d5f46756e6b7568725f6370705f7374617469635f6d656d626572732e706e67/ "003_-_Funkuhr_cpp_static_members.png, juin 2012")](https://framabag.org/camo/f68023cd426941ae67d937ea7c51b08f02f5bd06/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3030335f2d5f46756e6b7568725f6370705f7374617469635f6d656d626572732e706e67/ "003_-_Funkuhr_cpp_static_members.png")

La variable *m_invertedSignal* doit être accessible dans la routine d'interruption. Par conséquent elle doit être statique et ne peut pas être un membre de classe comme l'exigerait la programmation orientée objet. Dans un soucis d'homogénéité, les variables *m_intNumber*, *m_dcf77Pin* et *m_blinkPin* sont également statiques.

On renomme la routine d'interruption *int0handler* et on en modifie la définition afin de prendre en charge les différents types de récepteurs DCF77 :

[![004\_-\_Funkuhr_cpp_interrupt_handler.png](https://framabag.org/camo/133cc6515fa1036241f5929a174d494432af690e/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3030345f2d5f46756e6b7568725f6370705f696e746572727570745f68616e646c65722e706e67/ "004_-_Funkuhr_cpp_interrupt_handler.png, juin 2012")](https://framabag.org/camo/133cc6515fa1036241f5929a174d494432af690e/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3030345f2d5f46756e6b7568725f6370705f696e746572727570745f68616e646c65722e706e67/ "004_-_Funkuhr_cpp_interrupt_handler.png")

On modifie l'initialisation de l'interruption :

[![006\_-\_Funkuhr_cpp_init_int.png](https://framabag.org/camo/ac61684d6567190c693346f7290c1592bdb3a5d6/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3030365f2d5f46756e6b7568725f6370705f696e69745f696e742e706e67/ "006_-_Funkuhr_cpp_init_int.png, juin 2012")](https://framabag.org/camo/ac61684d6567190c693346f7290c1592bdb3a5d6/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3030365f2d5f46756e6b7568725f6370705f696e69745f696e742e706e67/ "006_-_Funkuhr_cpp_init_int.png")

On ajoute les arguments *intNumber*, *dcf77Pin*, *blinkPin* et *invertedSignal* au constructeur de l'objet *Funkuhr* :

[![001\_-\_Funkuhr_h.png](https://framabag.org/camo/77c8259dd574ae90723ff31091c851be59f24563/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3030315f2d5f46756e6b7568725f682e706e67/ "001_-_Funkuhr_h.png, juin 2012")](https://framabag.org/camo/77c8259dd574ae90723ff31091c851be59f24563/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3030315f2d5f46756e6b7568725f682e706e67/ "001_-_Funkuhr_h.png")

- dans le fichier source [*Funkuhr.cpp*](https://github.com/iDreamMicro/Funkuhr/blob/master/Funkuhr.cpp), sans oublier d'en modifier l'implémentation :

[![008\_-\_Funkuhr_cpp_constructor.png](https://framabag.org/camo/dcd72e6a2b461f5797c605a679a667d28ae3ee73/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3030385f2d5f46756e6b7568725f6370705f636f6e7374727563746f722e706e67/ "008_-_Funkuhr_cpp_constructor.png, juin 2012")](https://framabag.org/camo/dcd72e6a2b461f5797c605a679a667d28ae3ee73/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3030385f2d5f46756e6b7568725f6370705f636f6e7374727563746f722e706e67/ "008_-_Funkuhr_cpp_constructor.png")

On supprime les macros *DCF77PIN* et *BLINKPIN* respectivement remplacées par les variables *m_dcf77Pin* et *m_blinkPin* :

[![002\_-\_Funkuhr_cpp_macros.png](https://framabag.org/camo/d6b2c41b832887c8627ed2728a54fc89f3777522/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3030325f2d5f46756e6b7568725f6370705f6d6163726f732e706e67/ "002_-_Funkuhr_cpp_macros.png, juin 2012")](https://framabag.org/camo/d6b2c41b832887c8627ed2728a54fc89f3777522/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3030325f2d5f46756e6b7568725f6370705f6d6163726f732e706e67/ "002_-_Funkuhr_cpp_macros.png")

Et on modifie les différentes méthodes qui les utilisaient :

- méthode *init* :

[![007\_-\_Funkuhr_cpp_init_pin.png](https://framabag.org/camo/3dabbaf7e025a2ad1e9b275c8966c0898ed6c62c/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3030375f2d5f46756e6b7568725f6370705f696e69745f70696e2e706e67/ "007_-_Funkuhr_cpp_init_pin.png, juin 2012")](https://framabag.org/camo/3dabbaf7e025a2ad1e9b275c8966c0898ed6c62c/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3030375f2d5f46756e6b7568725f6370705f696e69745f70696e2e706e67/ "007_-_Funkuhr_cpp_init_pin.png")

- méthode *getTime* :

[![009\_-\_Funkuhr_cpp_getTime.png](https://framabag.org/camo/8f37df3914c836c182ea620d7fba96a44f07c100/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3030395f2d5f46756e6b7568725f6370705f67657454696d652e706e67/ "009_-_Funkuhr_cpp_getTime.png, juin 2012")](https://framabag.org/camo/8f37df3914c836c182ea620d7fba96a44f07c100/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3030395f2d5f46756e6b7568725f6370705f67657454696d652e706e67/ "009_-_Funkuhr_cpp_getTime.png")

### *Sketch* d'exemple

Le constructeur *Funkuhr* propose des valeurs par défaut à ses différents arguments. Bien qu'il ne soit pas obligatoire de lui les passer, il est néanmoins préférable de modifier le [*sketch* d'exemple](https://github.com/iDreamMicro/Funkuhr/blob/master/examples/Example/Example.pde) de la bibliothèque Funkuhr :

[![010\_-\_Example.png](https://framabag.org/camo/e4c03b8c58a1f7d577888162f615f693a21a0a8e/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3031305f2d5f4578616d706c652e706e67/ "010_-_Example.png, juin 2012")](https://framabag.org/camo/e4c03b8c58a1f7d577888162f615f693a21a0a8e/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3031305f2d5f4578616d706c652e706e67/ "010_-_Example.png")

Le *sketch* d'exemple livré avec la bibliothèque Funkuhr n'est pas vu par l'environnement de développement Arduino. En effet, le fichier *Example.pde* est situé à la racine du dossier *Funkuhr/examples* alors qu'il devrait être dans un sous dossier portant le même nom que le *sketch*. On déplace donc ce fichier dans le dossier *Funkuhr/examples/Example*.

### Coloration syntaxique

Bien qu'un fichier [*keywords.txt*](https://github.com/iDreamMicro/Funkuhr/blob/master/keywords.txt) accompagne la bibliothèque Funkuhr, la coloration syntaxique ne fonctionne pas. La [documentation](http://arduino.cc/en/Hacking/LibraryTutorial) Arduino indique :

> Each line has the name of the keyword, followed by a tab (not spaces), followed by the kind of keyword.

Hors ce sont justement des espaces qui séparent le nom des mots-clés de leur type. On remédie à cette erreur et on en profite pour ajouter le mot clé *Dcf77Time*, structure représentant l'heure DCF77 :

[![011\_-\_keywords.png](https://framabag.org/camo/069c7fe9e79a2925e7c029849c35bf1971c03b13/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3031315f2d5f6b6579776f7264732e706e67/ "011_-_keywords.png, juin 2012")](https://framabag.org/camo/069c7fe9e79a2925e7c029849c35bf1971c03b13/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f3031315f2d5f6b6579776f7264732e706e67/ "011_-_keywords.png")

\[[Télécharger la bibliothèque iDreamMicro/Funkuhr](https://github.com/iDreamMicro/Funkuhr/zipball/master)\]

## Mise en œuvre

On utilise le *sketch* [*Example.pde*](https://github.com/iDreamMicro/Funkuhr/blob/master/examples/Example/Example.pde) pour exploiter le module de réception DCF77.

``` brush:
/**
 * Example sketch for the Funkuhr Arduino library
 */
#include "Funkuhr.h"

Funkuhr dcf(0, 2, 13, false);
struct Dcf77Time dt = { 0 };

uint8_t curSec;


void dumpTime(void)
{   
    Serial.println("DCF77 Time");

    // Print date
    Serial.print(" ");

    if(dt.day 
```

Ce *sketch* récupère l'heure DCF77 puis la transmet par liaison série.

Le moniteur série de l'environnement de développement Arduino permet d'afficher l'heure DCF77 reçue par la carte de développement Arduino. L'heure s'incrémente relativement au démarrage de la carte (t = 0) tant que le module n'est pas synchronisé :

[![not_synchronized.png](https://framabag.org/camo/efd92f07899cac468a380a6cc49fdb9597392f54/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f6e6f745f73796e6368726f6e697a65642e706e67/ "not_synchronized.png, juin 2012")](https://framabag.org/camo/efd92f07899cac468a380a6cc49fdb9597392f54/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f6e6f745f73796e6368726f6e697a65642e706e67/ "not_synchronized.png")

Après une ou deux minutes, le module se synchronise sur un début de trame. L'heure DCF77 s'affiche alors dans le moniteur série :

[![synchronized.png](https://framabag.org/camo/da2e4caa77d2eab1aa860a709d53ed1171789d9e/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f73796e6368726f6e697a65642e706e67/ "synchronized.png, juin 2012")](https://framabag.org/camo/da2e4caa77d2eab1aa860a709d53ed1171789d9e/687474703a2f2f7777772e69647265616d6d6963726f2e636f6d2f7075626c69632f706f7374732f61726475696e6f2d64636637372f73796e6368726f6e697a65642e706e67/ "synchronized.png")

## Conclusion

Tout fonctionne, Arduino est à l'heure légale. On peut dès à présent envisager de nombreuses applications, et pourquoi pas une horloge temps réel qui serait automatiquement mise à jour à l'heure DCF77. La suite dans un prochain article...

Le logiciel libre, et à plus forte raison [Github](https://github.com/), encourage les contributions. [iDreamMicro](http://www.idreammicro.com) adhère à cet état d'esprit et propose tout naturellement à Fiendie d'intégrer ces modifications dans la version originale. [*Pull request sent!*](https://github.com/fiendie/Funkuhr/pull/2)

## Références
