---
title: "[Arduino] Light painting assisté par ordinateur (version 2)"
url: "https://skyduino.wordpress.com/2012/07/05/arduino-light-painting-assiste-par-ordinateur-version-2/"
domain: "skyduino.wordpress.com"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 6
wallabag_id: 664553
status: unread
tags: []
---

# [Arduino] Light painting assisté par ordinateur (version 2)

Source : [skyduino.wordpress.com](https://skyduino.wordpress.com/2012/07/05/arduino-light-painting-assiste-par-ordinateur-version-2/)

Bonjour tout le monde !

Aujourd’hui j’ai décidé de publier l’article sur mon systéme de light painting assisté par ordinateur.

J’avais prévu de le publier il y a déja plus de 6 mois (oui ça fait pas mal de temps) mais la météo était (et est toujours) contre moi …  
Du coup j’ai décidé de publier la partie hardware / software en attendant de pouvoir (un jour) faire les photos finales.

—

**Le principe :**

Avec un appareil photo en mode « exposition manuelle » il est possible de dessiner des images avec de la lumière, c’est le principe même du « light painting ».  
<http://fr.wikipedia.org/wiki/Light_painting>

Sauf que faire des dessins à la main ne donne pas des résultats trés propre et précis, à moins d’avoir un plan pré-dessiné et une exposition de longue durée.  
C’est pourquoi j’ai bricolé un systéme permettant de dessiner une image en light painting avec l’aide d’un ordinateur.

J’avais déjà fait un premier essai avec 32 led RGB capable d’afficher 8 couleurs différente (l’article est toujours sur le blog).

Dans cette nouvelle version j’utilise 64 led RGB sous la forme de rubans de led « commercial », ce qui me permet d’avoir 4096 couleurs différentes.  
De plus je passe d’un montage « maison » affichant des images de 30cm, à un montage affichant des images de 2m de haut !

—

**Le hardware :**

[![](https://skyduino.files.wordpress.com/2012/07/p1050262.jpg?w=750&h=199 "P1050262")](https://skyduino.files.wordpress.com/2012/07/p1050262.jpg)

Le hardware est constitué :  
`- un ruban de led RGB (adressable, vendu par adafruit) de 2m (soit 64 RGB led en tout)`  
`- une carte arduino pro mini 5v + module FTDI basic 5v (vendu par sparkfun)`  
`- une pile 5v rechargeable de 1.5A`  
`- une baguette en bois, des morceaux de fils de fer et des élastiques`  
`- des câbles et des borniers pour connecter tout le montage`

[![](https://skyduino.files.wordpress.com/2012/07/p1050265.jpg?w=750&h=135 "P1050265")](https://skyduino.files.wordpress.com/2012/07/p1050265.jpg)

[![](https://skyduino.files.wordpress.com/2012/07/p1050267.jpg?w=750&h=117 "P1050267")](https://skyduino.files.wordpress.com/2012/07/p1050267.jpg)

Afin de pouvoir tenir le ruban de led bien droit, celui est fixé sur une baguette en bois de 2m.  
Et est maintenu en place avec des morceaux de fils de fer et des élastiques (Mc Guyver inside).

[![](https://skyduino.files.wordpress.com/2012/07/p1050269.jpg?w=750&h=322 "P1050269")](https://skyduino.files.wordpress.com/2012/07/p1050269.jpg)

Pour éviter les problémes de condensation et d’humidité, les extrémités du ruban sont scellé de manière étanche avec de la colle chaude.

[![](https://skyduino.files.wordpress.com/2012/07/p1050270.jpg?w=750&h=239 "P1050270")](https://skyduino.files.wordpress.com/2012/07/p1050270.jpg)

Tout le systéme électronique est fixé autour de la baguette en bois afin de pouvoir transporter le tout en toute simplicité.

[![](https://skyduino.files.wordpress.com/2012/07/p1050272.jpg?w=750&h=389 "P1050272")](https://skyduino.files.wordpress.com/2012/07/p1050272.jpg)

[![](https://skyduino.files.wordpress.com/2012/07/p1050277.jpg?w=750&h=213 "P1050277")](https://skyduino.files.wordpress.com/2012/07/p1050277.jpg)

Pour l’alimentation (de puissance) j’utilise une batterie 1.5A rechargeable avec sortie USB (normalement conçu pour recharger des appareils USB pendant un voyage) avec un câble usb maison bricolé pour « piquer » le +5v et la masse en sortie de la batterie.

[![](https://skyduino.files.wordpress.com/2012/07/p1050274.jpg?w=750&h=463 "P1050274")](https://skyduino.files.wordpress.com/2012/07/p1050274.jpg)

La liaison ordinateur / ruban de led est réalisé par une carte arduino pro mini 5v de sparkfun et un module FTDI basic.  
Le tout est connecté à mon netbook (mini ordi portable) sur lequel tourne un script python transférant les données d’une image au ruban de led (voir plus bas).

[![](https://skyduino.files.wordpress.com/2012/07/p1050279.jpg?w=750&h=339 "P1050279")](https://skyduino.files.wordpress.com/2012/07/p1050279.jpg)

Pour ce qui est du câblage :  
`Arduino -> ruban`  
`VCC -> +5v`  
`GND -> GND`  
`D11 -> DI`  
`D13 -> CI`

`Alimentation :`  
`VCC = VCC (batterie usb) + VCC (ftdi basic) -> +5v (ruban led)`  
`GND = GND (batterie usb) + GND (ftdi basic) -> GND (ruban led)`

—

**Le software :**

Le software est composé de deux parties :  
– un code arduino, qui reçoit via le port série les pixels de l’image à afficher  
– un script python, qui lit puis transmet via le port série l’image dont on lui donne le nom en paramètre

Le protocole de communication est extrêmement simple :  
Au démarage de l’arduino : « RDY » + \n (pour annoncer au script python que l’arduino est prêt à recevoir les données)  
Pendant l’affichage : « FRM » + 64 séries de 3 octets (R, G, B) (soit une colonne de pixels)  
l’arduino répond ensuite « ACK » + \n pour confirmer la bonne réception des données.

Le code arduino :

``` brush:
/* Includes */
#include <SPI.h>

/* Nombre de led du ruban */
#define LED_STRIP_LEN 64

/* Macro calculant le nombre de "latch" du ruban en fonction du nombre de led */
#define LATCH_COUNT(n) (((n + 63) / 64) * 3)

/* Buffer d'affichage et itérateur */
uint8_t pixels[LED_STRIP_LEN * 3];
unsigned int i;

/* Envoi n "0" sur le port SPI */
void writeZero(uint16_t n) {
  while(n--)
    SPI.transfer(0);
}

/* Envoi le contenu du buffer d'affichage au ruban de led */
void showPixels(void) {
  for (i = 0; i < LED_STRIP_LEN * 3; i++ ) 
    SPI.transfer(pixels[i]);
  writeZero(LATCH_COUNT(LED_STRIP_LEN));
  delay(10);
}

/* Assigne une couleur RGB à un pixel spécifique */
void setPixelColor(uint16_t n, uint8_t r, uint8_t g, uint8_t b) {
  n = n * 3;
  pixels[n] = g | 0x80; // LPD8806 color order is GRB,
  pixels[n + 1] = r | 0x80;
  pixels[n + 2] = b | 0x80; 
}

/* setup() */
void setup() {

  /* Initialisation du port série */
  Serial.begin(115200);

  /* Par défaut le ruban de led est éteint (0x80) */
  memset(pixels, 0x80, LED_STRIP_LEN * 3);

  /* Initialisation du port SPI */
  SPI.begin();
  SPI.setBitOrder(MSBFIRST);
  SPI.setDataMode(SPI_MODE0);
  SPI.setClockDivider(SPI_CLOCK_DIV8);  // 2 MHz

  /* Initialisation du ruban de led */
  writeZero(LATCH_COUNT(LED_STRIP_LEN));
  showPixels();

  /* Message de boot */
  Serial.println("RDY");
}

/* loop() */
void loop() {

  /* Attend l'arrivé d'au moins 3 octets */
  while(Serial.available() < 3);

  /* Vérifie que les 3 octets reçu correspondent à l'entête de la commande d'affichage */
  if(Serial.read() == 'F') {
    if(Serial.read() == 'R') {
      if(Serial.read() == 'M') {

        /* Reçoit les valeurs RGB de chaque pixel */
        for(i = 0 ; i < LED_STRIP_LEN ; i++) {
          while(Serial.available() < 3);
          setPixelColor(i, Serial.read(), Serial.read(), Serial.read());
        }

        /* Affiche les pixels et confirme la réception des données */
        showPixels();
        Serial.println("ACK");
      }
    }
  }
}
```

Le script python :

``` brush:
#!/usr/bin/python

# Port série utilisait par l'arduino
SERIALPORT = "COM8"

# Vitesse du port série
SERIALSPEED = 115200

# Temps entre deux frame (en secondes, nombre à virgule)
WAITTIME = 0.05

# Nombre de led sur le ruban
NBPIXELS = 64

# Image source
IMGSRC = "nyancat.png"

# Temps avant lancement du streaming
STREAMDELAY = 2

# ---------------------------------------------------------------------

import Image, serial, time

def delay(t):
    for i in range(t, 0):
        print i,
        time.sleep(1)

print "~ Led Strip - Ligth Painting Assistant ~"
print "Created by SkyWodd"
print " "

print "Checking source image ... ",
try:
    im = Image.open(IMGSRC)
    im2 = im.rotate(270)
    data = list(im2.getdata())
    if len(data) < NBPIXELS or len(data[0]) != 3 :
        print "FAIL ! =("
        print "Source image must contain more than %d pixels in 24bits colors !" % NBPIXELS
        exit(-1)
except:
    print "FAILLED !"
    exit(-1)
print  "OK !"

print "Openning serial port ... ",
try:
    arduino = serial.Serial(SERIALPORT, SERIALSPEED, timeout=1)
except:
    print "FAILLED !"
    exit(-1)
print "OK !"

print "Booting up arduino ... ",
arduino.setDTR(level = True)
time.sleep(0.5)
arduino.setDTR(level = False)
ligne = arduino.readline()
while not "RDY" in ligne:
    ligne = arduino.readline()
print "Ok !"
delay(5)

print "Streaming system loaded !"
delay(STREAMDELAY)
print " "

nbFrames = len(data) / NBPIXELS
print "Number of frames to sent : %d" % nbFrames
tstart = time.time()

for frame in range(0, nbFrames):
    print "# %d / %d" % (frame, nbFrames - 1)
    arduino.write("FRM")
    offset = frame * NBPIXELS
    for i in range(offset, offset + NBPIXELS):
        arduino.write(chr(data[i][0]))
        arduino.write(chr(data[i][1]))
        arduino.write(chr(data[i][2]))
    ack = arduino.readline()
    if not "ACK" in ack:
        print "- COM ERROR -"
    time.sleep(WAITTIME)
    
print "Power off led ..."
arduino.write("FRM")
for i in range(0, NBPIXELS):
    arduino.write(chr(0))
    arduino.write(chr(0))
    arduino.write(chr(0))
ack = arduino.readline()
if not "ACK" in ack:
    print "- COM ERROR -"

print "End of stream !"
print "Streaming take %d seconds" % (time.time() - tstart)

print "Closing serial port ... ",
arduino.close()
print "OK !"

print "Bye bye !"
```

—

**Le résultat :**

(Il s’agit juste de photos de test pour le moment, puisse que je n’ai pas pu faire les « vrai » photo à cause la météo)

Original :

[![](https://framabag.org/camo/04dbe734bc6815e028f72109a6da7025a9d48834/68747470733a2f2f736b796475696e6f2e66696c65732e776f726470726573732e636f6d2f323031322f30372f61726475696e6f2e706e673f773d373530/ "arduino")](https://skyduino.files.wordpress.com/2012/07/arduino.png)

Light painting :

[![](https://skyduino.files.wordpress.com/2012/07/p1040372.jpg?w=750&h=622 "P1040372")](https://skyduino.files.wordpress.com/2012/07/p1040372.jpg)

Original :

[![](https://framabag.org/camo/f4d1d2e38ebc7f189fb71479ac101dcd1001591d/68747470733a2f2f736b796475696e6f2e66696c65732e776f726470726573732e636f6d2f323031322f30372f6b6f7262656e2e706e673f773d373530/ "korben")](https://skyduino.files.wordpress.com/2012/07/korben.png)

Light painting :

[![](https://skyduino.files.wordpress.com/2012/07/p1040380.jpg?w=750&h=582 "P1040380")](https://skyduino.files.wordpress.com/2012/07/p1040380.jpg)

Original :

[![](https://framabag.org/camo/0fb89bc015d49fbcac33d0dd3b9c53d321ca300e/68747470733a2f2f736b796475696e6f2e66696c65732e776f726470726573732e636f6d2f323031322f30372f64616e73746f6e636861742e706e673f773d373530/ "danstonchat")](https://skyduino.files.wordpress.com/2012/07/danstonchat.png)

Light painting (j’ai manqué de place pour faire l’image en entière) :

[![](https://skyduino.files.wordpress.com/2012/07/p1040794.jpg?w=750&h=304 "P1040794")](https://skyduino.files.wordpress.com/2012/07/p1040794.jpg)

Original :

[![](https://framabag.org/camo/54d0360a8ba8837a5007814d9c2854aad86f8cfd/68747470733a2f2f736b796475696e6f2e66696c65732e776f726470726573732e636f6d2f323031322f30372f6e79616e6361742e706e673f773d373530/ "nyancat")](https://skyduino.files.wordpress.com/2012/07/nyancat.png)

Light painting :

[![](https://skyduino.files.wordpress.com/2012/07/p1040799.jpg?w=750&h=341 "P1040799")](https://skyduino.files.wordpress.com/2012/07/p1040799.jpg)

—

J’espère pouvoir faire les photos en HD avant la fin des vacances.  
Pour le moment ça me semble bien mal parti vu la météo annoncé …

Enjoy :)

### Partager :

### *Sur le même thème*
