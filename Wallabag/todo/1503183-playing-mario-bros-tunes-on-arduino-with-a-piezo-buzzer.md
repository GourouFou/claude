---
title: "Playing Mario Bros Tunes on Arduino with a Piezo Buzzer"
url: "http://www.linuxcircle.com/2013/03/31/playing-mario-bros-tune-with-arduino-and-piezo-buzzer/"
domain: "www.linuxcircle.com"
created_at: "2017-12-05T10:50:44+0100"
updated_at: "2017-12-05T10:50:44+0100"
language: "en-AU"
reading_time: 4
wallabag_id: 1503183
status: unread
tags: []
---

# Playing Mario Bros Tunes on Arduino with a Piezo Buzzer

Source : [www.linuxcircle.com](http://www.linuxcircle.com/2013/03/31/playing-mario-bros-tune-with-arduino-and-piezo-buzzer/)

Arduino Uno diagram

This is a very useful note on how to play tunes with your Arduino-compatible devices.

1\. Connect your Piezo Buzzer red cable (+) in Arduino digital pin \#3 and black cable (-) into ground pin.

[![](https://framabag.org/camo/0d1077823e1921fa937da674728460d93671d379/687474703a2f2f7777772e7072696e636574726f6e6963732e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031342f30362f62757a7a6572756e6f2e6a7067/)](http://www.princetronics.com/supermariothemesong/)

2\. Set the Led in pin \#13 to blink. This will blink when a note is played.

3\. The songs in this exercise are adapted from the Super Mario Bros. games back in the 80s when NES was still the king of consoles. Ported and translated from their [original soundtrack score sheets](http://www.mariopiano.com/mario-sheet-music-overworld-main-theme.html), there are two songs you can choose from: Main theme and Underworld theme. You can always add and modify the tunes (given written permission from their copyright owner ;). Please make sure that the notes match with their corresponding tempos.

4\. Download the pitches.h file from Arduino public domain: <http://arduino.cc/en/Tutorial/Tone>

5\. Use and upload the following codes on to your Arduino board.

    /*
      Arduino Mario Bros Tunes
      With Piezo Buzzer and PWM
      by: Dipto Pratyaksa
      last updated: 31/3/13
    */
    #include <pitches.h>
    #define melodyPin 3
    //Mario main theme melody
    int melody[] = {
      NOTE_E7, NOTE_E7, 0, NOTE_E7, 
      0, NOTE_C7, NOTE_E7, 0,
      NOTE_G7, 0, 0,  0,
      NOTE_G6, 0, 0, 0, 
      NOTE_C7, 0, 0, NOTE_G6, 
      0, 0, NOTE_E6, 0, 
      0, NOTE_A6, 0, NOTE_B6, 
      0, NOTE_AS6, NOTE_A6, 0, 
      NOTE_G6, NOTE_E7, NOTE_G7, 
      NOTE_A7, 0, NOTE_F7, NOTE_G7, 
      0, NOTE_E7, 0,NOTE_C7, 
      NOTE_D7, NOTE_B6, 0, 0,
      NOTE_C7, 0, 0, NOTE_G6, 
      0, 0, NOTE_E6, 0, 
      0, NOTE_A6, 0, NOTE_B6, 
      0, NOTE_AS6, NOTE_A6, 0, 
      NOTE_G6, NOTE_E7, NOTE_G7, 
      NOTE_A7, 0, NOTE_F7, NOTE_G7, 
      0, NOTE_E7, 0,NOTE_C7, 
      NOTE_D7, NOTE_B6, 0, 0
    };
    //Mario main them tempo
    int tempo[] = {
      12, 12, 12, 12, 
      12, 12, 12, 12,
      12, 12, 12, 12,
      12, 12, 12, 12, 
      12, 12, 12, 12,
      12, 12, 12, 12, 
      12, 12, 12, 12, 
      12, 12, 12, 12, 
      9, 9, 9,
      12, 12, 12, 12,
      12, 12, 12, 12,
      12, 12, 12, 12,
      12, 12, 12, 12,
      12, 12, 12, 12,
      12, 12, 12, 12,
      12, 12, 12, 12,
      9, 9, 9,
      12, 12, 12, 12,
      12, 12, 12, 12,
      12, 12, 12, 12,
    };
    //

    //Underworld melody
    int underworld_melody[] = {
      NOTE_C4, NOTE_C5, NOTE_A3, NOTE_A4, 
      NOTE_AS3, NOTE_AS4, 0,
      0,
      NOTE_C4, NOTE_C5, NOTE_A3, NOTE_A4, 
      NOTE_AS3, NOTE_AS4, 0,
      0,
      NOTE_F3, NOTE_F4, NOTE_D3, NOTE_D4,
      NOTE_DS3, NOTE_DS4, 0,
      0,
      NOTE_F3, NOTE_F4, NOTE_D3, NOTE_D4,
      NOTE_DS3, NOTE_DS4, 0,
      0, NOTE_DS4, NOTE_CS4, NOTE_D4,
      NOTE_CS4, NOTE_DS4, 
      NOTE_DS4, NOTE_GS3,
      NOTE_G3, NOTE_CS4,
      NOTE_C4, NOTE_FS4,NOTE_F4, NOTE_E3, NOTE_AS4, NOTE_A4,
      NOTE_GS4, NOTE_DS4, NOTE_B3,
      NOTE_AS3, NOTE_A3, NOTE_GS3,
      0, 0, 0
    };
    //Underwolrd tempo
    int underworld_tempo[] = {
      12, 12, 12, 12, 
      12, 12, 6,
      3,
      12, 12, 12, 12, 
      12, 12, 6,
      3,
      12, 12, 12, 12, 
      12, 12, 6,
      3,
      12, 12, 12, 12, 
      12, 12, 6,
      6, 18, 18, 18,
      6, 6,
      6, 6,
      6, 6,
      18, 18, 18,18, 18, 18,
      10, 10, 10,
      10, 10, 10,
      3, 3, 3
    };
    void setup(void)
    {
       pinMode(3, OUTPUT);//buzzer
       pinMode(13, OUTPUT);//led indicator when singing a note
    }
    void loop()
    {
    //sing the tunes
      sing(1);
      sing(1);
      sing(2);
    }
    int song = 0;
    void sing(int s){      
       // iterate over the notes of the melody:
       song = s;
       if(song==2){
         Serial.println(" 'Underworld Theme'");
         int size = sizeof(underworld_melody) / sizeof(int);
         for (int thisNote = 0; thisNote < size; thisNote++) {
           // to calculate the note duration, take one second
           // divided by the note type.
           //e.g. quarter note = 1000 / 4, eighth note = 1000/8, etc.
           int noteDuration = 1000/underworld_tempo[thisNote];
           buzz(melodyPin, underworld_melody[thisNote],noteDuration);
           // to distinguish the notes, set a minimum time between them.
           // the note's duration + 30% seems to work well:
           int pauseBetweenNotes = noteDuration * 1.30;
           delay(pauseBetweenNotes);
           // stop the tone playing:
           buzz(melodyPin, 0,noteDuration);
        }
       }else{
         Serial.println(" 'Mario Theme'");
         int size = sizeof(melody) / sizeof(int);
         for (int thisNote = 0; thisNote < size; thisNote++) {
           // to calculate the note duration, take one second
           // divided by the note type.
           //e.g. quarter note = 1000 / 4, eighth note = 1000/8, etc.
           int noteDuration = 1000/tempo[thisNote];
           buzz(melodyPin, melody[thisNote],noteDuration);
           // to distinguish the notes, set a minimum time between them.
           // the note's duration + 30% seems to work well:
           int pauseBetweenNotes = noteDuration * 1.30;
           delay(pauseBetweenNotes);
           // stop the tone playing:
           buzz(melodyPin, 0,noteDuration);
        }
      }
    }
    void buzz(int targetPin, long frequency, long length) {
      digitalWrite(13,HIGH);
      long delayValue = 1000000/frequency/2; // calculate the delay value between transitions
      //// 1 second's worth of microseconds, divided by the frequency, then split in half since
      //// there are two phases to each cycle
      long numCycles = frequency * length/ 1000; // calculate the number of cycles for proper timing
      //// multiply frequency, which is really cycles per second, by the number of seconds to 
      //// get the total number of cycles to produce
      for (long i=0; i < numCycles; i++){ // for the calculated length of time...
        digitalWrite(targetPin,HIGH); // write the buzzer pin high to push out the diaphram
        delayMicroseconds(delayValue); // wait for the calculated delay value
        digitalWrite(targetPin,LOW); // write the buzzer pin low to pull back the diaphram
        delayMicroseconds(delayValue); // wait again or the calculated delay value
      }
      digitalWrite(13,LOW);
    }

See it in action: <http://www.princetronics.com/supermariothemesong/>

Now we want to play stereo sound with [each speaker playing different tunes at the same time](http://www.linuxcircle.com/?p=437).

[Great article about harmonization on piezo speakers can be found here](http://www.linuxcircle.com/?p=437).  
*\[post_view\]*

(Visited 58,505 times, 79 visits today)
