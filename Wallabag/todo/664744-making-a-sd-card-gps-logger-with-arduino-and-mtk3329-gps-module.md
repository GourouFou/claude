---
title: "Making a SD card GPS logger with Arduino and MTK3329 GPS module"
url: "http://www.arduinodev.com/mtk3329-10hz-gps-module-with-arduino/"
domain: "www.arduinodev.com"
created_at: "2017-05-23T02:18:37+0200"
updated_at: "2017-05-23T02:18:38+0200"
language: ""
reading_time: 4
wallabag_id: 664744
status: unread
tags: []
---

# Making a SD card GPS logger with Arduino and MTK3329 GPS module

Source : [www.arduinodev.com](http://www.arduinodev.com/mtk3329-10hz-gps-module-with-arduino/)

Finally I got the MTK3329 GPS module connected with Arduino. The module works in 1Hz mode by default. I referred to [Adafruit’s test sketch](https://github.com/adafruit/Adafruit-MTK3329-GPS-Module-Test-Sketch/blob/master/Adafruit_MTK3329_GPS_Test.pde) to switch the module to 10Hz mode and the update speed rocks!

[![](https://framabag.org/camo/28b8d57c25d75072c42002dcb60fd667fc79fda6/687474703a2f2f7777772e61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f494d475f303435382d333030783232362e6a7067/ "Test MTK3329 on Arduino Mega 1280")](http://www.arduinodev.com/wp-content/uploads/2012/04/IMG_0458.jpg) [![](https://framabag.org/camo/b324de84913ce62eb5937de7578a172158f2e2f5/687474703a2f2f7777772e61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f494d475f303435392d333030783231382e6a7067/ "Test MTK3329 on Arduino and TinyGPS")](http://www.arduinodev.com/wp-content/uploads/2012/04/IMG_0459.jpg)

  
The next day, I placed the Arduino and GPS module on my bike and ride to record some data.

[![](https://framabag.org/camo/8d0c759c7fc4b13c865029f1809bff92523c630b/687474703a2f2f7777772e61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f494d475f303436392d333030783233312e6a7067/ "Arduino and MTK3329 on my bike")](http://www.arduinodev.com/wp-content/uploads/2012/04/IMG_0469.jpg) [![](https://framabag.org/camo/7b3976e4b709054b85d6879b69faebd99df9f5b8/687474703a2f2f7777772e61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f494d475f303437352d323234783330302e6a7067/ "Riding with Arduino and MTK3329")](http://www.arduinodev.com/wp-content/uploads/2012/04/IMG_0475.jpg)

I converted the recorded NMEA data into KML with a utility called [NMEA2KML](http://homepage2.nifty.com/k8/gps/file/nmea2kmz.htm) and loaded it into Google Earth to inspect and found that though the module provides 10Hz update speed, the actual data is not 10Hz all the time. There are more positions recorded comparing to using 1Hz module anyway but not that much.

[![](https://framabag.org/camo/e6de317975c1c62da4ef02b3fcbf439e6f0b06d0/687474703a2f2f7777772e61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f6770735f6b6d7a5f6d61702d333030783238302e6a7067/ "Imported data recorded by Arduino and MTK3329")](http://www.arduinodev.com/wp-content/uploads/2012/04/gps_kmz_map.jpg)

My goal is to make a SD card GPS logger. So I put a SD shield in the middle of Arduino board and the LCD shield. Using the SD library provided bu Arduino 1.0, it’s so easy to manipulate files on a SD card. Later I switched to SD breakout board as I found it has better compatiblity with different types of SD cards (including SDHC).

[![](https://framabag.org/camo/835ee5cbc20a3e60c2cd7fde0041e26f853c432a/687474703a2f2f7777772e61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f494d475f303439372d333030783231362e6a7067/ "Same thing but with SD breakout board instead of SD shield")](http://www.arduinodev.com/wp-content/uploads/2012/04/IMG_0497.jpg)

After setting up the logger in my car and took it for a ride, I got more logged data.

[![](https://framabag.org/camo/09b4d88d070eaa6dd912fcd537770c8aa7ff0e1e/687474703a2f2f7777772e61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f494d475f303530302d333030783230322e6a7067/ "SD GPS logger set up in my car")](http://www.arduinodev.com/wp-content/uploads/2012/04/IMG_0500.jpg)

The logged data in high speed seems more precise.

[![](https://framabag.org/camo/80e81afc458b261562d6b2dff6bc07fefb7851cb/687474703a2f2f7777772e61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f6d746b333332395f6770735f747261636b312d333030783230382e6a7067/ "mtk3329_gps_track1")](http://www.arduinodev.com/wp-content/uploads/2012/04/mtk3329_gps_track1.jpg) [![](https://framabag.org/camo/5d9c577a046887f4535716c56982d4c9f277211c/687474703a2f2f7777772e61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f6d746b333332395f6770735f747261636b322d333030783230382e6a7067/ "mtk3329_gps_track2")](http://www.arduinodev.com/wp-content/uploads/2012/04/mtk3329_gps_track2.jpg)

Finally I connected a 3-axis accelerometer to Arduino’s port A1-A3 and display the acceleration value on the LCD. They are not yet recorded and I’m going to translate them into NMEA sentences so as to multiplex with GPS NMEA stream.

[![](https://framabag.org/camo/50d42883046b96cff6fa027a42462c592a90a0be/687474703a2f2f7777772e61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f4750532d616363656c65726f6d657465722d333030783232352e6a7067/ "GPS and accelerometer")](http://www.arduinodev.com/wp-content/uploads/2012/04/GPS-accelerometer.jpg)

More attempts are being made. Stay tuned!

**The sketch of my GPS logger:**

    /********************************************************************
    * SD card GPS logger
    * Distributed under GPL v2.0
    * Copyright (c) 2012 Stanley Huang All rights reserved.
    ********************************************************************/
    #include <SD.h>
    #include <TinyGPS.h>
    #include <LCD4884.h>

    #define PMTK_SET_NMEA_UPDATE_1HZ "$PMTK220,1000*1F"
    #define PMTK_SET_NMEA_UPDATE_5HZ "$PMTK220,200*2C"
    #define PMTK_SET_NMEA_UPDATE_10HZ "$PMTK220,100*2F"

    #define SD_CHIP_SELECT 10

    File sdfile;
    TinyGPS gps;

    static char filename[13];
    static bool fileOpened = false;

    bool openSDFile()
    {
        // open log file
        for (unsigned int index = 0; index < 65535; index++) {
            char filename[16];
            sprintf(filename, "GPS%05d.TXT", index);
            lcd.LCD_write_string(0, 2, filename, MENU_NORMAL);
            if (!SD.exists(filename)) {
                sdfile = SD.open(filename, FILE_WRITE);
                if (sdfile) {
                    lcd.LCD_write_string(0, 3, "OK", MENU_NORMAL);
                    return true;
                }
                lcd.LCD_write_string(0, 3, "Can't open", MENU_NORMAL);
                break;
            }
        }
        return false;
    }

    void setup()
    {
        // Setup timer2 -- Prescaler/256
        TCCR2A &= ~((1<<WGM21) | (1<<WGM20));
        TCCR2B &= ~(1<<WGM22);
        TCCR2B = (1<<CS22)|(1<<CS21);

        ASSR |=(0<<AS2);

        // Use normal mode
        TCCR2A =0;
        //Timer2 Overflow Interrupt Enable
        TIMSK2 |= (0<<OCIE2A);
        TCNT2=0x6;  // counting starts from 6;
        TIMSK2 = (1<<TOIE2);

        SREG|=1<<SREG_I;

        lcd.LCD_init();
        lcd.LCD_clear();
        lcd.LCD_write_string(0, 0, " WAITING GPS  ", MENU_HIGHLIGHT);

        Serial.begin(115200);

        // Set the update rate
        // 1 Hz update rate
        //Serial.println(PMTK_SET_NMEA_UPDATE_1HZ);
        // 5 Hz update rate
        Serial.println(PMTK_SET_NMEA_UPDATE_5HZ);
        // 10 Hz update rate
        //Serial.println(PMTK_SET_NMEA_UPDATE_10HZ);

        // initialize the digital pin as an output.
        // Pin 13 has an LED connected on most Arduino boards:

        // enable SD card
        pinMode(SD_CHIP_SELECT, OUTPUT);
        if (SD.begin(SD_CHIP_SELECT)) {
            fileOpened = openSDFile();
        }
        delay(3000);
    }

    void loop()
    {
        static int byteCount = 0;
        static unsigned long lastTime = 0;
        static unsigned int recDataKB = 0;

        if (!Serial.available()) return;

        char c = Serial.read();
        // dump NMEA to file on SD card
        if (fileOpened) {
            sdfile.write(c);
            if (++byteCount >= 1024) {
                // flush to file every 1KB
                sdfile.flush();
                byteCount = 0;
                recDataKB++;
            }
        }

        // push NMEA characters to TinyGPS
        if (!gps.encode(c)) {
            // parsed data not ready
            return;
        }

        if (!fileOpened) {
            fileOpened = openSDFile();
            if (!fileOpened) {
                lcd.LCD_write_string(0, 0, "SD CARD ERROR", MENU_HIGHLIGHT);
                delay(2000);
            }
        }

        // update screen every 250ms
        if (millis() - lastTime > 250) {
            char buf[16];
            unsigned long fix_age;
            unsigned long speed;
            unsigned long date, time;
            long lat, lon;

            gps.get_datetime(&date, &time, &fix_age);
            sprintf(buf, "%06ld %08ld", date, time);
            lcd.LCD_write_string(0, 0, buf, MENU_HIGHLIGHT);

            gps.get_position(&lat, &lon, &fix_age);
            sprintf(buf, "LAT:%d.%05ld",
                (int)(lat / 100000), lat % 100000);
            lcd.LCD_write_string(0, 1, buf, MENU_NORMAL);
            sprintf(buf, "LON:%d.%05ld",
                (int)(lon / 100000), lon % 100000);
            lcd.LCD_write_string(0, 2, buf, MENU_NORMAL);
            sprintf(buf, "ALT:%d SAT:%d",
                (int)(gps.altitude() / 100), gps.satellites());
            lcd.LCD_write_string(0, 3, buf, MENU_NORMAL);

            sprintf(buf, "%5dKB", recDataKB);
            lcd.LCD_write_string(7*6, 4, buf, MENU_NORMAL);

            speed = gps.speed();
            if (speed > 1000) speed = 0;
            // 1knot = 1.852km
            sprintf(buf, "%d km/h  ", (int)(speed * 1852 / 100000));
            lcd.LCD_write_string(0, 4, buf, MENU_NORMAL);

            // read accelerometer and display X/Y/Z acceleration
            int x,y,z;
            x = analogRead(1);
            y = analogRead(2);
            z = analogRead(3);
            sprintf(buf, "X%03d Y%03d Z%03d", x, y, z);
            lcd.LCD_write_string(0, 5, buf, MENU_NORMAL);

            lastTime = millis();
        }
    }

    // Timer2 interrupt routine -
    // 1/(160000000/256/(256-6)) = 4ms interval
    ISR(TIMER2_OVF_vect) {
      TCNT2  = 6;
    }

**Useful Links:**
