---
title: "PWM avec un ATTiny2313"
url: "http://pichonjulien.blogspot.be/2009/10/pwm-avec-un-attiny2313.html"
domain: "pichonjulien.blogspot.be"
created_at: "2017-05-23T02:18:34+0200"
updated_at: "2017-05-23T02:18:34+0200"
language: ""
reading_time: 4
wallabag_id: 664705
status: unread
tags: []
---

# PWM avec un ATTiny2313

Source : [pichonjulien.blogspot.be](http://pichonjulien.blogspot.be/2009/10/pwm-avec-un-attiny2313.html)

Salut à tous,

Ca se voit que c'est les vacances, je poste beaucoup :D. Ce billet décrit ce qu'est le PWM, à quoi il sert, son implémentation dans les AVR. Et enfin je finis par un montage qui illustre cette technique, avec l'éclairage progressif d'une LED.

Le PWM, qu'est-ce ?

Le Pulse Width Modulation est une technique de modulation comme son nom l'indique, qui permet de faire varier la durée d'une impulsion électrique. Ici on ne module pas la fréquence qui reste la même, mais plutôt la durée d'une impulsion.

Comme le microcontrôleur fait partie d'un monde numérique (digital), il ne peut fournir qu'une sortie haute (5V par exemple), ou basse (0V toujours par exemple :p). Le problème c'est que son environnement est analogique (ensemble infini de valeurs). Un moteur ne peut pas se contenter d'être allumé ou éteint, pareil pour une LED, il faut donc que le microcontrôleur puisse fournir une sortie analogique.

Certains AVR disposent d'un module ADC (Analog to Digital Converter), l'inverse de ce que l'on veut. On prend en entrée une valeur analogique, que l'on convertie par la suite au format numérique. Mais aucun ne contient de DAC. Il existe cependant un moyen d'obtenir cette fonctionnalité, vous l'aurez deviné: le PWM.

En mettant de façon répétitive une broche de l'AVR à une sortie haute, puis basse, le résultat produit est la moyenne du temps que la sortie est haute.

Pour une LED si nous prenons une échelle de temps très petite, on observe que le courant qui la traverse, possède un délai non nul. Lorsque l'on met une sortie haute sur une LED, puis que nous la mettons basse, il y a un temps de latence avant que la LED ne s'éteigne. Ainsi en mettant ON/OFF de façon répétitive, on obtient une puissance d'éclairage différente. Plus le temps la LED est à ON, plus l'éclairage paraîtra puissant.

  
Le FAST PWM chez les AVR

Le PWM dans les micro-contrôleurs d'Atmel repose sur l'utilisation des TIMERS. Pour se familiariser avec, voici un [tuto](http://extremeelectronics.co.in/avr-tutorials/avr-timers-an-introduction/), et [un autre](http://www.avrfreaks.net/index.php?name=PNphpBB2&file=viewtopic&t=50106) sur AVRFreaks. Pour résumer, sur AVR un timer est un composant hardware configurable qui va compter de 0 jusqu'à une valeur configurable, à une certaine fréquence elle aussi configurable. Ensuite on peut utiliser ce compteur de plusieurs façon:  
\* Déclencher une interruption lorsque la valeur max du compteur est atteinte.  
\* Comparer la valeur du compteur à une valeur que l'on désire, et déclencher une interruption lorsqu'elles sont égales (Match), ou "setter" un flag.  
...

Plein d'utilisation sont possibles avec les timers, dont le PWM. Il existe aussi plusieurs mode de PWM, ici je ne presente que le FAST PWM.

Le FAST PWM utilise un modèle en dents de scie:

[![](https://framabag.org/camo/975c1dc27e387bdde1b3e447ee5c81ebd5cdb2e1/687474703a2f2f342e62702e626c6f6773706f742e636f6d2f5f774e345f414e476439476b2f537577773258746f3771492f41414141414141414145732f447230385670474f6e4a492f733430302f736177746f6f7468/)](http://4.bp.blogspot.com/_wN4_ANGd9Gk/Suww2Xto7qI/AAAAAAAAAEs/Dr08VpGOnJI/s1600-h/sawtooth)

La courbe représente la valeur du compteur qui monte de BOTTOM à TOP. Subitement elle recommence à BOTTOM pour remonter à TOP etc ... Le seuil ("compare" sur le graphique) est une valeur qui lorsqu'elle est dépassée par le compteur change la valeur de la sortie. Le compteur part de BOTTOM, la sortie est basse, il dépasse le seuil, la valeur sortie et passe à haut, le compteur déborde et retombe à 0, la sortie redevient basse. En jouant sur le seuil, on joue sur le temps pendant lequel la sortie reste HAUTE. Un seuil à la moitié du compteur, représente une sortie haute 50% du temps. Un seuil égal à BOTTOM représente une sortie haute 100% du temps. Et inversement un seuil égal à TOP représente une sortie tout le temps basse.

Le montage

Le schéma du montage ressemble à celui de cet [article](http://pichonjulien.blogspot.com/2009/10/hello-world-avr.html), sauf que la LED est sur la broche OC0A:

[![](https://framabag.org/camo/e11bb7628f31ed5602385c2096129fb47d213a68/687474703a2f2f342e62702e626c6f6773706f742e636f6d2f5f774e345f414e476439476b2f5375774b593742656769492f41414141414141414145632f5a704e4a7161564d3565672f733430302f6d6f6e746167652e676966/)](http://4.bp.blogspot.com/_wN4_ANGd9Gk/SuwKY7BegiI/AAAAAAAAAEc/ZpNJqaVM5eg/s1600-h/montage.gif)  
Je me suis permis le même genre de folie que la dernière fois: un bouton pour laisser le montage branché sans qu'il soit tout le temps alimenté.

[![](https://framabag.org/camo/f89f3d329929d410ffd54ea2a5d24494dbad4752/687474703a2f2f312e62702e626c6f6773706f742e636f6d2f5f774e345f414e476439476b2f53757767385353565877492f414141414141414141456b2f3268736d6c496f4e4d33452f733430302f696d675f303030332e6a7067/)](http://1.bp.blogspot.com/_wN4_ANGd9Gk/Suwg8SSVXwI/AAAAAAAAAEk/2hsmlIoNM3E/s1600-h/img_0003.jpg)  
Le code:  

``` c6
#include <stdlib.h>
#include <stdio.h>
#include <stdint.h>
#include <avr/io.h>
```

`#define F_CPU 1000000UL`  
`#include <util/delay.h>`

`void init_timer()`  
`{`  
`/* Set Fast PWM mode. */`  
`TCCR0A |= (1<<WGM00) | (1<<WGM01);`

`/* Clear 0C0A on compare. */`  
`TCCR0A |= (1<<COM0A1);`

`/* Start timer, no prescaling. */`  
`TCCR0B |= (1<<CS00);`

`/* Duty cycle 0% */`  
`OCR0A = 0;`  
`}`

`void init_led()`  
`{`  
`DDRB |= (1<<PB2);`  
`}`

`int main(int argc, char *argv[])`  
`{`  
`int i;`

`init_led();`  
`init_timer();`

`while(1) {`  
`for(i=0; i < 255; i++) {`  
`OCR0A = i;`  
`_delay_ms(10);`  
`}`

`for(i=255; i > 0; i--) {`  
`OCR0A = i;`  
`_delay_ms(10);`  
`}`  
`}`

`return 0;`  
`}`  

  
Ci-dessus on commence par configurer la broche OC0A (PB2) en sortie. Ensuite le Timer0 de 8bits est mis en mode Fast PWM, et sort le résultat sur la broche OC0A.  
Ensuite dans la boucle infinie, le premier for se charge de modifier le "duty cycle" (% de temps pendant lequel la LED est allumée, autrement dit la puissance d'éclairage) en l'incrémentant. On modifie le duty cycle tout simplement en changeant la valeur dans OCR0A, i=0 représente 0% et i=255 (car nous sommes sur un timer 8bits) représente 100% de la puissance de la LED. Ensuite la deuxième boucle for diminue la puissance de la LED, en décrémentant le duty cycle.

Le code est flashé de la même façon que dans l'article "Hello World AVR":  

``` c6
avr-gcc -Os -g -Wall -mmcu=attiny2313 -o main.elf main.c
avr-objcopy -j .text -j .data -O ihex main.elf main.hex
sudo avrdude -c usbtiny -p t2313 -i 8 -U flash:w:main.hex
```

  
Enfin finissons par une vidéo réalisée sans trucage :)

![video](http://video.google.com/ThumbnailServer2?app=blogger&contentid=b820d2113aeea9e7&offsetms=5000&itag=w160&sigh=lRq8nokOAClERd8ug2Om3m9oFzs)
