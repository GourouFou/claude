---
title: "Arduino RGB led managed by remote control"
url: "http://arduino-cool.blogspot.com.es/2012/09/arduino-rgb-led-managed-by-remote.html"
domain: "arduino-cool.blogspot.com.es"
created_at: "2017-05-23T02:18:34+0200"
updated_at: "2017-05-23T02:18:35+0200"
language: ""
reading_time: 3
wallabag_id: 664708
status: unread
tags: []
---

# Arduino RGB led managed by remote control

Source : [arduino-cool.blogspot.com.es](http://arduino-cool.blogspot.com.es/2012/09/arduino-rgb-led-managed-by-remote.html)

Taking advantage of the previous post, we are going to add an IR receiver to the circuit so that we can vary the color and brightness of the led with a remote control of *Dealextreme*, which is perfect for the project. The controller in question is the [SKU: 47019](http://dx.com/p/24-key-wireless-infrared-ir-remote-controller-for-rgb-led-light-bulb-1-cr2025-47019?item=2), a very cheap remote control that comes with battery included:

[![RGB IR Remote control](https://framabag.org/camo/3842e68be1f97c50898b03550f7fe826f1c3976f/687474703a2f2f322e62702e626c6f6773706f742e636f6d2f2d6b6b676d6f527a345f35302f55454d565a356d675764492f41414141414141414359672f39674b32493454753831382f733332302f736b755f34373031395f312e6a7067/ "RGB IR Remote control")](http://2.bp.blogspot.com/-kkgmoRz4_50/UEMVZ5mgWdI/AAAAAAAACYg/9gK2I4Tu818/s1600/sku_47019_1.jpg)

  
To get the *Arduino* detected it, will use a [TSOP 1738](http://www.datasheetcatalog.org/datasheets/208/301092_DS.pdf) or similar type infrared receiver (in my case I have a 1736 and works equally although command uses a 38KHz carrier).  

The 5W RGB Led (DealExtreme)

[![The 5W RGB Led (DealExtreme)](https://framabag.org/camo/5a5eb6f67622b2a0d159cce1d5c7c7c40d1de112/687474703a2f2f332e62702e626c6f6773706f742e636f6d2f2d596556534a5a684d5979732f56484773466378655049492f41414141414141414159302f694f436e737a61696e39382f73313630302f6c65642d35772e6a7067/ "The 5W RGB Led (DealExtreme)")](https://framabag.org/camo/5a5eb6f67622b2a0d159cce1d5c7c7c40d1de112/687474703a2f2f332e62702e626c6f6773706f742e636f6d2f2d596556534a5a684d5979732f56484773466378655049492f41414141414141414159302f694f436e737a61696e39382f73313630302f6c65642d35772e6a7067/)

This is the scheme:  

[![RGB led controlled by IR Remote with Arduino](https://framabag.org/camo/076b27dcd37d5acb50c3196e4879f6fecd2aa0e7/687474703a2f2f312e62702e626c6f6773706f742e636f6d2f2d546c4b62734c332d3155632f55454d566646362d736c492f41414141414141414359772f6136585670702d487066552f733430302f49522b52656d6f74655f65737175656d612e706e67/ "RGB led controlled by IR Remote with Arduino")](http://1.bp.blogspot.com/-TlKbsL3-1Uc/UEMVfF6-slI/AAAAAAAACYw/a6XVpp-HpfU/s1600/IR+Remote_esquema.png)

And this the assembly :  

[![RGB led controlled by IR Remote with Arduino](https://framabag.org/camo/4e72304bd1888c5d98463ed8d8e2ea9bc6119538/687474703a2f2f322e62702e626c6f6773706f742e636f6d2f2d67424434733658366f30492f55454d566433537a6b67492f414141414141414143596f2f4a4f6f6e636642522d55382f733430302f49522b52656d6f74652e706e67/ "RGB led controlled by IR Remote with Arduino")](http://2.bp.blogspot.com/-gBD4s6X6o0I/UEMVd3SzkgI/AAAAAAAACYo/JOoncfBR-U8/s1600/IR+Remote.png)

  
Now we need the [IRRemote](http://files.arcfn.com/files/IRremote.zip) library, that allows to read multitude of remote control codes. In particular it works perfectly with our remote control (which uses the NEC Protocol).

We must download the library and [install it](http://arduino.cc/en/Reference/Libraries) in our *Arduino* environment.

The code for example would be as follows (to copy the code, double click on it):

``` brush:
/*
*  Control remoto de LED RGB 
*  Ejemplo de como hacer variar el color y el brillo con un led RGB  
*  con un mando a distancia.
*  Se utiliza un receptor de infrarrojos del tipo TSOP1738 
*  Autor: Jose Daniel Herrera
*  Fecha: 28/08/2012
*  http://arduino-guay.blogspot.com.es
*/

#include 

int RECV_PIN = 8;
int R_PIN = 9;
int G_PIN = 6;
int B_PIN = 10;

#define ON                0XFFE01F
#define OFF               0xFF609F
#define BRIGHTNESS_UP     0xFFA05F
#define BRIGHTNESS_DOWN   0xFF20DF
#define FLASH             0xFFF00F
#define STROBE            0xFFE817
#define FADE              0xFFD827
#define SMOOTH            0xFFC837

#define RED               0xFF906F
#define GREEN             0XFF10EF
#define BLUE              0xFF50AF
#define WHITE             0xFFD02F

#define ORANGE            0xFFB04F
#define YELLOW_DARK       0xFFA857
#define YELLOW_MEDIUM     0xFF9867
#define YELLOW_LIGHT      0xFF8877

#define GREEN_LIGHT       0XFF30CF
#define GREEN_BLUE1       0XFF28D7
#define GREEN_BLUE2       0XFF18E7
#define GREEN_BLUE3       0XFF08F7

#define BLUE_RED          0XFF708F
#define PURPLE_DARK       0XFF6897
#define PURPLE_LIGHT      0XFF58A7
#define PINK              0XFF48B7

#define INCREMENTO 10

unsigned long rgb = 0;
byte r,g,b;

IRrecv irrecv(RECV_PIN);

decode_results results;


void setup()
{
  irrecv.enableIRIn(); // Inicializamos el receptor
  Serial.begin(9600);
  pinMode(R_PIN, OUTPUT);   
  pinMode(G_PIN, OUTPUT);   
  pinMode(B_PIN, OUTPUT);   
}


void variar (byte* color, char valor) {
    if (valor > 0) {
        if ( *color + valor <= 255) {
            *color += valor;
        } else {
            *color = 255;
        }
    } else { 
        if (*color + valor >= 0) {
            *color += valor;
        } else {
            *color = 0;
        }
  }
}

void RGB(unsigned long valor) {
   r = valor >> 16; 
   g = (valor >> 8) & 0xFF; 
   b = valor & 0xFF; 
}

void loop() {
  if (irrecv.decode(&results)) {
    if ( results.value != 0xFFFFFFFF) {
      switch (results.value) {
           case BRIGHTNESS_UP : 
               variar (&r, INCREMENTO);
               variar (&g, INCREMENTO);
               variar (&b, INCREMENTO);
               break; 
           case BRIGHTNESS_DOWN : 
               variar (&r, -INCREMENTO);
               variar (&g, -INCREMENTO);
               variar (&b, -INCREMENTO);
               break; 
           case OFF :
               r = g = b = 0;
               break;    
           case RED           : RGB(0x00FF0000); break;
           case GREEN         : RGB(0x0000FF00); break;
           case BLUE          : RGB(0x000000FF); break;
           case WHITE         : RGB(0x00FFFFFF); break;
           case ORANGE        : RGB(0x00FF7F00); break;
           case YELLOW_DARK   : RGB(0x00FFAA00); break;
           case YELLOW_MEDIUM : RGB(0x00FFD400); break;
           case YELLOW_LIGHT  : RGB(0x00FFFF00); break;
           case GREEN_LIGHT   : RGB(0x0000FFAA); break;
           case GREEN_BLUE1   : RGB(0x0000FFFF); break;
           case GREEN_BLUE2   : RGB(0x0000AAFF); break;
           case GREEN_BLUE3   : RGB(0x000055FF); break;
           case BLUE_RED      : RGB(0x00000080); break;
           case PURPLE_DARK   : RGB(0x003F0080); break;
           case PURPLE_LIGHT  : RGB(0x007A00BF); break;
           case PINK          : RGB(0x00FF00FF); break;
      }
      Serial.println(results.value, HEX);
      Serial.println(r,DEC);
      Serial.println(g, DEC);
      Serial.println(b, DEC);
      analogWrite(R_PIN,r);
      analogWrite(G_PIN,g);
      analogWrite(B_PIN,b);
    }
    irrecv.resume(); // Receive the next value
  }
}
```

> Caution!: The IRremote library internally use the TIMER2 of *Arduino*. This causes outputs 11 and 3 do not work as PWM ( therefore I changed the Green led to output 6). On the other hand there is a newer version of the library [IRremote](https://github.com/shirriff/Arduino-IRremote), which recognizes many protocols of IR codes, but apparently after several pulses, the obtained codes seem random...??.Can serve you to support other remote controls or for other projects.

For obtain the constants I used the example that comes with the 'IRrecvDemo' library, which allows display on the console the codes sent by every button on the remote. Same is true if you want to use another different remote control.

A video demo:  

  

> If you liked it, remember to share it on your favorite social network. Thanks
