---
title: "Transforming your AVR Microcontroller to the I2C or TWI Slave I/O Expander Project"
url: "http://www.ermicro.com/blog/?p=1239"
domain: "www.ermicro.com"
created_at: "2017-05-23T02:17:51+0200"
updated_at: "2017-05-23T02:17:51+0200"
language: "en"
reading_time: 22
wallabag_id: 664387
status: unread
tags: []
---

# Transforming your AVR Microcontroller to the I2C or TWI Slave I/O Expander Project

Source : [www.ermicro.com](http://www.ermicro.com/blog/?p=1239)

#### September 27, 2009 by [rwb](http://www.ermicro.com/blog/?author=2 "Posts by rwb"), under [Microcontroller](http://www.ermicro.com/blog/?cat=4).

The I2C bus (read as I squared C) is one of the most important embedded system serial bus interface first introduced by Philips in 1980; using just two lines called SCL (serial clock) and SDA (serial data) respectively make the I2C bus is a perfect choice to provide additional I/O capabilities to your microcontroller project without changing your microcontroller type and design in order to increase the I/O port pins.

[![Transforming your AVR Microcontroller to the I2C (TWI) Slave I/O Expander Devices Project (1)](https://framabag.org/camo/549dd09b27efe781eeb08de13ac13f2d75bee2f2/687474703a2f2f6661726d332e7374617469632e666c69636b722e636f6d2f323439342f333935373433313834355f386538366434366464352e6a7067/)](http://www.flickr.com/photos/33738505@N05/3957431845/ "Transforming your AVR Microcontroller to the I2C (TWI) Slave I/O Expander Devices Project (1) by ermicroinfo, on Flickr")

Today there are plenty choices of I2C slave I/O port expander devices available on the market such as Philips PCF8574 and Microchip MCP23008 for addressable 8-bit general I/O ports which capable of handling I2C standard bus speed of 100Khz or fast speed mode of 400Khz; the Microchip MCP23008 even can handle up to 1.7Mhz bus speed. You could read more information about using I2C interface on my previous posted blog [How to use I2C-bus on the Atmel AVR Microcontroller](http://www.ermicro.com/blog/?p=744 "How to use I2C-bus on the Atmel AVR Microcontroller").

The usage of I2C slave devices is not merely for the I/O expander but it also use to expand your microcontroller capabilities as well as it’s functionalities such as the I2C real time clock from Maxim DS1307 ([Using Maxim DS1307 Real Time Clock with Atmel AVR Microcontroller](http://www.ermicro.com/blog/?p=950 "Using Maxim DS1307 Real Time Clock with Atmel AVR Microcontroller")), Microchip TC1321 10-bit digital to analog converter (DAC), Microchip MCP2331 12-bit analog to digital converter (ADC), Microchip MCP9801 high accuracy temperature sensor and Microchip 24AA128 16KB EEPROM.

Although there are many types of sophisticated I2C slave devices available on the market, sometimes we need the I2C slave device which has the capabilities beyond that, something more powerful, more flexible and yet easy to be configured; the answer to this requirement is to use the microcontroller it self as the I2C slave device, that is why most of the midrange class microcontrollers have the I2C slave peripheral feature build inside it. This is what we are going to learn on this tutorial, where the principal we learn here could be applied to other microcontroller type as well.

[![Transforming your AVR Microcontroller to the I2C (TWI) Slave I/O Expander Devices Project (2)](https://framabag.org/camo/8d24d0993379fb6b54a6014b84bb5a7dc3a0e050/687474703a2f2f6661726d342e7374617469632e666c69636b722e636f6d2f333532372f333935373433313030335f366133663639313064662e6a7067/)](http://www.flickr.com/photos/33738505@N05/3957431003/ "Transforming your AVR Microcontroller to the I2C (TWI) Slave I/O Expander Devices Project (2) by ermicroinfo, on Flickr")

The following is the list of hardware and software used in this tutorial:

- AVRJazz Mega328 board from [ermicro](http://www.ermicro.com "Microcontroller and Electronics e-Shop") as the I2C master controller which base on the AVR ATmega328P microcontroller ([board schema](http://www.ermicro.com/blog/?p=1 " AVRJazz Mega168 Learning and Development Board")).
- JazzMate MCP23008 board from [ermicro](http://www.ermicro.com "Microcontroller and Electronics e-Shop") which base on the Microchip MCP23008 8-bit I2C I/O expander.
- AVRJazz Mega168 board from [ermicro](http://www.ermicro.com "Microcontroller and Electronics e-Shop") as the I2C slave device which base on the AVR ATmega168 microcontroller ([board schema](http://www.ermicro.com/blog/?p=1 " AVRJazz Mega168 Learning and Development Board")).
- WinAVR for the GNU’s C compiler
- Atmel AVR Studio 4 for the coding and debugging environment.
- STK500 programmer from AVR Studio 4, using the AVRJazz Mega328 and AVRJazz Mega168 boards STK500 v2.0 bootloader facility.

**The MCP23008 8-bit I/O Expander I2C slave**

The Microchip MCP23008 will be a perfect model for our I2C slave device as it has the 3-bit configurable address (000 to 111) which provides up to 7 devices that could be attached to the I2C bus which give total of 56 ports. MCP23008 also come with 11 internal register to control its operation

[![](https://framabag.org/camo/de8516fe5c7a4d97fc59a76148839bddbd460692/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f30372e6a7067/ "avr_i2c_07")](https://framabag.org/camo/de8516fe5c7a4d97fc59a76148839bddbd460692/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f30372e6a7067/)

[![](https://framabag.org/camo/dac1e35efe6f28ab8bb1f4d25db576a6b851aeb3/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f31382e6a7067/ "avr_i2c_18")](https://framabag.org/camo/dac1e35efe6f28ab8bb1f4d25db576a6b851aeb3/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f31382e6a7067/)

As the I2C slave device, mean the MCP23008 will be the passive device that depends on the I2C master device to initiate the communication. On this tutorial I will use the AVRJazz Mega328 learning board as the I2C master controller; the following is the C code for the I2C master controller.

    //***************************************************************************
    //  File Name    : i2cmaster.c
    //  Version      : 1.0
    //  Description  : AVR I2C Bus Master
    //  Author       : RWB
    //  Target       : AVRJazz Mega328 Board
    //  Compiler     : AVR-GCC 4.3.0; avr-libc 1.6.2 (WinAVR 20090313)
    //  IDE          : Atmel AVR Studio 4.17
    //  Programmer   : AVRJazz Mega328 STK500 v2.0 Bootloader
    //               : AVR Visual Studio 4.17, STK500 programmer
    //  Last Updated : 12 September 2009
    //***************************************************************************
    #include <avr/io.h>
    #include <util/delay.h>
    #include <compat/twi.h>

    #define MAX_TRIES 50

    #define MCP23008_ID    0x40  // MCP23008 Device Identifier
    #define MCP23008_ADDR  0x0E  // MCP23008 Device Address
    #define IODIR 0x00           // MCP23008 I/O Direction Register
    #define GPIO  0x09           // MCP23008 General Purpose I/O Register
    #define OLAT  0x0A           // MCP23008 Output Latch Register

    #define I2C_START 0
    #define I2C_DATA 1
    #define I2C_DATA_ACK 2
    #define I2C_STOP 3
    #define ACK 1
    #define NACK 0

    #define DATASIZE 32

    /* START I2C Routine */
    unsigned char i2c_transmit(unsigned char type) {
      switch(type) {
         case I2C_START:    // Send Start Condition
           TWCR = (1 << TWINT) | (1 << TWSTA) | (1 << TWEN);
           break;
         case I2C_DATA:     // Send Data with No-Acknowledge
           TWCR = (1 << TWINT) | (1 << TWEN);
           break;
         case I2C_DATA_ACK: // Send Data with Acknowledge
           TWCR = (1 << TWEA) | (1 << TWINT) | (1 << TWEN);
           break;
         case I2C_STOP:     // Send Stop Condition
            TWCR = (1 << TWINT) | (1 << TWEN) | (1 << TWSTO);
            return 0;
      }

      // Wait for TWINT flag set on Register TWCR
      while (!(TWCR & (1 << TWINT)));

      // Return TWI Status Register, mask the prescaler bits (TWPS1,TWPS0)
      return (TWSR & 0xF8);
    }

    char i2c_start(unsigned int dev_id, unsigned int dev_addr, unsigned char rw_type)
    {
      unsigned char n = 0;
      unsigned char twi_status;
      char r_val = -1;

    i2c_retry:
      if (n++ >= MAX_TRIES) return r_val;

      // Transmit Start Condition
      twi_status=i2c_transmit(I2C_START);
      // Check the TWI Status
      if (twi_status == TW_MT_ARB_LOST) goto i2c_retry;
      if ((twi_status != TW_START) && (twi_status != TW_REP_START)) goto i2c_quit;

      // Send slave address (SLA_W)
      TWDR = (dev_id & 0xF0) | (dev_addr & 0x0E) | rw_type;

      // Transmit I2C Data
      twi_status=i2c_transmit(I2C_DATA);

      // Check the TWSR status
      if ((twi_status == TW_MT_SLA_NACK) || (twi_status == TW_MT_ARB_LOST)) goto i2c_retry;
      if (twi_status != TW_MT_SLA_ACK) goto i2c_quit;

      r_val=0;

    i2c_quit:
      return r_val;
    }

    void i2c_stop(void)
    {
      unsigned char twi_status;

      // Transmit I2C Data
      twi_status=i2c_transmit(I2C_STOP);
    }

    char i2c_write(char data)
    {
      unsigned char twi_status;
      char r_val = -1;

      // Send the Data to I2C Bus
      TWDR = data;

      // Transmit I2C Data
      twi_status=i2c_transmit(I2C_DATA);

      // Check the TWSR status
      if (twi_status != TW_MT_DATA_ACK) goto i2c_quit;

      r_val=0;

    i2c_quit:
      return r_val;
    }

    char i2c_read(char *data,char ack_type)
    {
      unsigned char twi_status;
      char r_val = -1;               
      if (ack_type) {
        // Read I2C Data and Send Acknowledge
        twi_status=i2c_transmit(I2C_DATA_ACK);

        if (twi_status != TW_MR_DATA_ACK) goto i2c_quit;
      } else {
        // Read I2C Data and Send No Acknowledge
        twi_status=i2c_transmit(I2C_DATA);

        if (twi_status != TW_MR_DATA_NACK) goto i2c_quit;
      }

      // Get the Data
      *data=TWDR;
      r_val=0;

    i2c_quit:
      return r_val;
    }

    void Write_MCP23008(unsigned char reg_addr,unsigned char data)
    {
       // Start the I2C Write Transmission
       i2c_start(MCP23008_ID,MCP23008_ADDR,TW_WRITE);

       // Sending the Register Address
       i2c_write(reg_addr);

       // Write data to MCP23008 Register
       i2c_write(data);

       // Stop I2C Transmission
       i2c_stop();
    }

    unsigned char Read_MCP23008(unsigned char reg_addr)
    {
       char data;

       // Start the I2C Write Transmission
       i2c_start(MCP23008_ID,MCP23008_ADDR,TW_WRITE);

       // Read data from MCP23008 Register Address
       i2c_write(reg_addr);

       // Stop I2C Transmission
       i2c_stop();
       // Re-Start the I2C Read Transmission
       i2c_start(MCP23008_ID,MCP23008_ADDR,TW_READ);

       i2c_read(&data,NACK);
       // Stop I2C Transmission
       i2c_stop();
       return data;
    }

    void i2c_init(void)
    {
      // Initial ATMega328P TWI/I2C Peripheral
      TWSR = 0x00;         // Select Prescaler of 1

      // SCL frequency = 11059200 / (16 + 2 * 48 * 1) = 98.743 kHz
      TWBR = 0x30;        // 48 Decimal
    }

    int main(void)
    {
      unsigned char ptr,data;
      unsigned int iDelay;            
      char led_pattern[DATASIZE]=
                            {0b00000001,
                             0b00000011,
                             0b00000110,
                             0b00001100,
                             0b00011001,
                             0b00110011,
                             0b01100110,
                             0b11001100,
                             0b10011000,
                             0b00110000,
                             0b01100000,
                             0b11000000,
                             0b10000000,
                             0b00000000,
                             0b00000000,
                             0b00000000,
                             0b10000000,
                             0b11000000,
                             0b01100000,
                             0b00110000,
                             0b10011000,
                             0b11001100,
                             0b01100110,
                             0b00110011,
                             0b00011001,
                             0b00001100,
                             0b00000110,
                             0b00000011,
                             0b00000001,
                             0b00000000,
                             0b00000000,
                             0b00000000
                            };                                                               
      DDRD=0xFF;          // Set PORTD as Output
      PORTD=0x00;         // Set All PORTD to Low

       // Set ADCSRA Register on ATMega328
      ADCSRA = (1<<ADEN) | (1<<ADPS2) | (1<<ADPS1);

      // Set ADMUX Register on ATMega328
      ADMUX = 0x00;       // Use Left Justified, Select Channel 0

      // Initial Master I2C
      i2c_init();

      // Initial the MCP23008 GP0 to GP7 as Output
      Write_MCP23008(IODIR,0b00000000);
      Write_MCP23008(GPIO,0b00000000);    // Reset all the Output Port                
      // Loop Forever
      for (;;) {
        for(ptr=0;ptr < DATASIZE;ptr++) {
          // Start conversion by setting ADSC on ADCSRA Register
          ADCSRA |= (1<<ADSC);
          // wait until conversion complete ADSC=0 -> Complete
          while (ADCSRA & (1<<ADSC));

          // Get ADC the Result
          iDelay = ADCW;

          // Write to MCP23008 GPIO Register
          Write_MCP23008(GPIO,led_pattern[ptr]);
          // Read MCP23008 OLAT Register
          data=Read_MCP23008(OLAT);

          PORTD=data;                     // Write data to the ATMega328 Port-D
          _delay_ms(iDelay);                  // Give some delay here
        }
      } 
      return 0;
    }

    /* EOF: i2cmaster.c */

**Sending Data to the I2C Slave Device**

In order to communicate with MCP23008 I2C slave device, the I2C master controller first has to send the START condition to take control of the I2C bus and continue with the I2C slave device 7-bit target address which consists of 4-bit MCP23008 I2C slave identification ID (**0100**) and 3-bit configurable address (**000** to **111**) follow by 1-bit of the read (**TW_READ**, logical “**1**“) or write (**TW_WRITE**, logical “**0**“) operation. After receiving its own 7-bit address then the I2C slave device will response to the I2C master controller by sending the acknowledge (ACK) signal.

[![](https://framabag.org/camo/2617d5b291f54f98f714e38375bffb75d160f2e2/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f30382e6a7067/ "avr_i2c_08")](https://framabag.org/camo/2617d5b291f54f98f714e38375bffb75d160f2e2/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f30382e6a7067/)

[![](https://framabag.org/camo/7d35e356c0c260280240ad2d2d9126009a851271/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f31332e6a7067/ "avr_i2c_13")](https://framabag.org/camo/7d35e356c0c260280240ad2d2d9126009a851271/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f31332e6a7067/)

Once the I2C master controller receive the I2C slave address acknowledge (ACK) signal, then it will start to send the requested register address to the I2C slave device. The I2C master controller then will continue to send the data to this register (**GPIO**) after the acknowledge (ACK) signal from I2C slave. Next the I2C master controller will close the communication by sending the STOP signal to the I2C slave.

[![](https://framabag.org/camo/dc83d0d9e7cb9147826ed4918ad8dea05964edec/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f30392e6a7067/ "avr_i2c_09")](https://framabag.org/camo/dc83d0d9e7cb9147826ed4918ad8dea05964edec/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f30392e6a7067/)

The write operation to the MCP23008 is implemented in the C function **Write_MCP23008()** which accept two argument, register address and the data respectively:

    void Write_MCP23008(unsigned char reg_addr,unsigned char data)
    {
       // Start the I2C Write Transmission
       i2c_start(MCP23008_ID,MCP23008_ADDR,TW_WRITE);

       // Sending the Register Address
       i2c_write(reg_addr);

       // Write data to MCP23008 Register
       i2c_write(data);

       // Stop I2C Transmission
       i2c_stop();
    }

**Reading Data from the I2C Slave Device**

Reading data from the MCP23008 I2C slave device required two phase, the first one is to tell the I2C slave device which register that we want to read; this required the write operation and then send the stop signal to the I2C slave device. The second phase is the actual read process; the I2C master than resend the START signal or known as restart signal again followed by I2C slave 7-bit address with read operation and it wait for acknowledge (ACK) signal to be replied by the I2C slave device. Once the I2C slave response with acknowledge (ACK) signal then the I2C master will enter the master receive mode and the I2C slave will continue to send the requested register data to the I2C master. Once the I2C master receive the data it will reply the no acknowledge (NACK) signal to the I2C slave device which tell the I2C slave that the read operation is finish and then the I2C master close the connection by sending the STOP signal.

[![](https://framabag.org/camo/6ee00964768287b7da7055407a7d01439f0ef79d/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f31302e6a7067/ "avr_i2c_10")](https://framabag.org/camo/6ee00964768287b7da7055407a7d01439f0ef79d/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f31302e6a7067/)

The read operation from the MCP23008 is implemented in the C function **Read_MCP23008()** which accept the register address as its argument:

    unsigned char Read_MCP23008(unsigned char reg_addr)
    {
       char data;

       // Start the I2C Write Transmission
       i2c_start(MCP23008_ID,MCP23008_ADDR,TW_WRITE);

       // Read data from MCP23008 Register Address
       i2c_write(reg_addr);

       // Stop I2C Transmission
       i2c_stop();
       // Re-Start the I2C Read Transmission
       i2c_start(MCP23008_ID,MCP23008_ADDR,TW_READ);

       i2c_read(&data,NACK);
       // Stop I2C Transmission
       i2c_stop();
       return data;
    }

**Inside the I2C Master C Program**

The I2C master program start with I/O port initialization and continue with the ADC initialization; we use the ATMega328P ADC peripheral to control the LED display delay. The delay value will be read from the user trimport on the AVRJazz Mega328 board attached to the **PC0** (**ADC0**) port of the ATMega328P microcontroller. By adjusting this trimport we could adjust the LED display speed; for more information about using the ADC peripheral you could read my previous posted blog [Analog to Digital Converter AVR C Programming](http://www.ermicro.com/blog/?p=121 "Analog to Digital Converter AVR C Programming")

After initiate the TWI (Two Wire Interface) peripheral (Atmel’s implementation of the Philips I2C trademark interface) by calling the **i2c_init()** function, then we initiate the MCP23008 general I/O (**GPIO**) port for output. This could be done by assigning the 8-bit I/O direction register (**IODIR**) to **0x00**. You could read more about using the Microchip MCP23008 as the I2C I/O expander in my previous posted blog [Build Your Microcontroller Based PID Control Line Follower Robot](http://www.ermicro.com/blog/?p=1163 "Build Your Microcontroller Based PID Control Line Follower Robot").

    // Initial the MCP23008 GP0 to GP7 as Output
    Write_MCP23008(IODIR,0b00000000);
    Write_MCP23008(GPIO,0b00000000);    // Reset all the Output Port

Inside the infinite for loop, we simply read the ADC result from the user trimport; then we write the LED pattern (**led_pattern\[\]**) to the MCP23008 **GPIO** register and then read the **OLAT** (Output Latch) register which represent the last value on the **GPIO** register; this give us an example of read operation from the MCP23008 I2C slave device. The 8-bit data read from **OLAT** register simply act as the output feedback data and we pass this data back to the ATMega328P **PORTD**.

    for(ptr=0;ptr < DATASIZE;ptr++) {
      // Start conversion by setting ADSC on ADCSRA Register
      ADCSRA |= (1<<ADSC);
      // wait until conversion complete ADSC=0 -> Complete
      while (ADCSRA & (1<<ADSC));

      // Get ADC the Result
      iDelay = ADCW;

      // Write to MCP23008 GPIO Register
      Write_MCP23008(GPIO,led_pattern[ptr]);
      // Read MCP23008 OLAT Register
      data=Read_MCP23008(OLAT);

      PORTD=data;                    // Write data to the ATMega328P Port-D
      _delay_ms(iDelay);              // Give some delay here
    }

**Compile and Download the I2C Master Code to the AVRJazz Mega328 board**

Before compiling the code, we have to make sure the AVR Studio 4 configuration is set properly by selecting menu **project** -\> **Configuration Option**, the Configuration windows will appear as follow:

[![](https://framabag.org/camo/4ad77bab6ecbf4b84eb4b589dbcd754075949889/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f31312e6a7067/ "avr_i2c_11")](https://framabag.org/camo/4ad77bab6ecbf4b84eb4b589dbcd754075949889/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f31312e6a7067/)

Make sure the Device selected is **atmega328p** and the Frequency use is **11059200** Hz.

After compiling and simulating our code we are ready to down load the code using the AVRJazz Mega328 bootloader facility. The bootloader program is activated by pressing the user switch and reset switch at the same time; after releasing both switches, the 8 blue LED indicator will show that the bootloader program is activate and ready to received command from Atmel AVR Studio 4 STK500 program.

[![](https://framabag.org/camo/e939612b6b1af097eccd0ccc1302cd707246a1d4/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f30322e6a7067/ "avr_i2c_02")](https://framabag.org/camo/e939612b6b1af097eccd0ccc1302cd707246a1d4/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f30322e6a7067/)

[![](https://framabag.org/camo/56f12e1f2773835f5df41e7f8ccbc59ea04daf83/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f30312e6a7067/ "avr_i2c_01")](https://framabag.org/camo/56f12e1f2773835f5df41e7f8ccbc59ea04daf83/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f30312e6a7067/)

We choose the HEX file and press the Program Button to down load the code into the AVRJazz Mega328 board.  

**AVR ATMega168 microcontroller as the I2C Slave Device**

On this last AVR I2C Slave tutorial we will transform the AVR ATMega168 to the I2C slave I/O device; as mention above we will use the MCP23008 I2C I/O expander as our I2C slave model. By emulating the MCP23008 chip using the AVR ATMega168 microcontroller we will have a good example of how to utilize the AVR ATMega168 TWI (I2C) slave peripheral feature and at the same time it will serve as a learning tools of how to program the microcontroller’s base I2C slave device.

[![](https://framabag.org/camo/54db976a6ca84d2ae9947cdf6c16c68b05620ff8/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f31342e6a7067/ "avr_i2c_14")](https://framabag.org/camo/54db976a6ca84d2ae9947cdf6c16c68b05620ff8/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f31342e6a7067/)

[![](https://framabag.org/camo/d5810cf8d803661d0da3182c85a3f34a74539462/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f31352e6a7067/ "avr_i2c_15")](https://framabag.org/camo/d5810cf8d803661d0da3182c85a3f34a74539462/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f31352e6a7067/)

The following is the AVR Mega168 microcontroller C code partial emulation of the MCP23008 I2C I/O Expander:

    //***************************************************************************
    //  File Name    : i2cslave.c
    //  Version      : 1.0
    //  Description  : I2C Slave AVR Microcontroller Interface
    //                 MCP23008 Emulation GPIO = PORTD
    //  Author       : RWB
    //  Target       : AVRJazz Mega168 Learning Board
    //  Compiler     : AVR-GCC 4.3.2; avr-libc 1.6.2 (WinAVR 20090313)
    //  IDE          : Atmel AVR Studio 4.17
    //  Programmer   : AVRJazz Mega168 STK500 v2.0 Bootloader
    //               : AVR Visual Studio 4.17, STK500 programmer
    //  Last Updated : 12 September 2009
    //***************************************************************************
    #include <avr/io.h>
    #include <util/delay.h>
    #include <compat/twi.h>
    #include <avr/interrupt.h>

    // MCP23008 8 Bit I/O Extention Simulation Address and Register Address
    #define MCP23008_ADDR 0x4E
    #define IODIR 0x00
    #define GPIO 0x09
    #define OLAT 0x0A

    unsigned char regaddr;    // Store the MCP23008 Requested Register Address
    unsigned char regdata;    // Store the MCP23008 Register Address Data
    unsigned char olat_reg;   // Simulate MCP23008 OLAT Register

    // Simulated OLAT alternative return pattern
    #define MAX_PATTERN 7
    unsigned char led_pattern[MAX_PATTERN]=
      {0b11110000,0b01111000,0b00111110,0b00011111,0b00111110,0b01111000,0b11110000};

    // Simulated OLAT Return Mode: 0-Same as GPIO, 1-Use an alternative LED pattern above
    volatile unsigned char olat_mode;  
    void i2c_slave_action(unsigned char rw_status)
    {
       static unsigned char iled=0;

       // rw_status: 0-Read, 1-Write
       switch(regaddr) {
         case IODIR:
           if (rw_status) {
             DDRD=~regdata;  // Write to IODIR - DDRD
           } else {
             regdata=DDRD;   // Read from IODIR - DDRD
           }          
           break;
         case GPIO:
           if (rw_status) {
             PORTD=regdata;  // Write to GPIO - PORTD
             olat_reg=regdata;
           } else {
             regdata=PIND;   // Read from GPIO - PORTD
           }

           break;
         case OLAT:
           if (rw_status == 0) {
             // Read from Simulated OLAT Register
             if (olat_mode) {
               regdata=led_pattern[iled++];
               if (iled >= MAX_PATTERN)
                 iled = 0;
             } else {
               regdata=olat_reg;
             }
           }
       }
    }

    ISR(TWI_vect)
    {
       static unsigned char i2c_state;
       unsigned char twi_status;

       // Disable Global Interrupt
       cli();

       // Get TWI Status Register, mask the prescaler bits (TWPS1,TWPS0)
       twi_status=TWSR & 0xF8;     
       switch(twi_status) {
         case TW_SR_SLA_ACK:      // 0x60: SLA+W received, ACK returned
           i2c_state=0;           // Start I2C State for Register Address required   
           TWCR |= (1<<TWINT);    // Clear TWINT Flag
           break;

         case TW_SR_DATA_ACK:     // 0x80: data received, ACK returned
           if (i2c_state == 0) {
             regaddr = TWDR;      // Save data to the register address
             i2c_state = 1;
           } else {
             regdata = TWDR;      // Save to the register data
             i2c_state = 2;
           }
           TWCR |= (1<<TWINT);    // Clear TWINT Flag
           break;

         case TW_SR_STOP:         // 0xA0: stop or repeated start condition received while selected
           if (i2c_state == 2) {
             i2c_slave_action(1); // Call Write I2C Action (rw_status = 1)
             i2c_state = 0;       // Reset I2C State
           }           
           TWCR |= (1<<TWINT);    // Clear TWINT Flag
           break;
         case TW_ST_SLA_ACK:      // 0xA8: SLA+R received, ACK returned
         case TW_ST_DATA_ACK:     // 0xB8: data transmitted, ACK received
           if (i2c_state == 1) {
             i2c_slave_action(0); // Call Read I2C Action (rw_status = 0)

        TWDR = regdata;      // Store data in TWDR register
             i2c_state = 0;       // Reset I2C State
           }                  
           TWCR |= (1<<TWINT);    // Clear TWINT Flag
           break;

         case TW_ST_DATA_NACK:    // 0xC0: data transmitted, NACK received
         case TW_ST_LAST_DATA:    // 0xC8: last data byte transmitted, ACK received
         case TW_BUS_ERROR:       // 0x00: illegal start or stop condition
         default:
           TWCR |= (1<<TWINT);    // Clear TWINT Flag
           i2c_state = 0;         // Back to the Begining State
       }

       // Enable Global Interrupt
       sei();
    }

    int main(void)
    {
      unsigned char press_tm;

      DDRB = 0xFE;      // Set PORTB: PB0=Input, Others as Output
      PORTB = 0x00;
      DDRD = 0xFF;      // Set PORTD to Output
      PORTD = 0x00;     // Set All PORTD to Low

      // Initial I2C Slave
      TWAR = MCP23008_ADDR & 0xFE; // Set I2C Address, Ignore I2C General Address 0x00
      TWDR = 0x00;                 // Default Initial Value

      // Start Slave Listening: Clear TWINT Flag, Enable ACK, Enable TWI, TWI Interrupt Enable
      TWCR = (1<<TWINT) | (1<<TWEA) | (1<<TWEN) | (1<<TWIE);

      // Enable Global Interrupt
      sei();
      // Initial Variable Used
      olat_reg=0;
      regaddr=0;
      regdata=0;
      olat_mode=0;
      press_tm=0;      
      for(;;) {
        if (bit_is_clear(PINB, PB0)) {          // if button is pressed
          _delay_us(100);                       // Wait for debouching
          if (bit_is_clear(PINB, PB0)) {
            press_tm++;
            if (press_tm > 100)
              olat_mode ^= 1;                       // Toggle the olat_mode
          }
        }
      }
      return 0;
    }

    /* EOF: i2cslave.c */

**AVR ATMega168 I2C Slave**

The AVR ATMega168 has build in I2C (TWI) peripheral both as master or slave, most of the AVR microcontroller families have these features and some of them (tiny families) shared the TWI pins (SCL and SDA) with other serial peripheral pins such as SPI (Serial Peripheral Interface) which usually called as the Universal Serial Interface (USI) (e.g. ATTiny2313, ATTiny24, ATTiny861).

As you’ve learned from the MCP23008 I2C I/O expander above, that every I2C slave device must have the 7-bit address for its identification, the ATMega168 microcontroller implement this I2C slave address identification  in the **TWAR** (TWI Address) register (for more information please refer to the ATMega168 microcontroller datasheet).

[![](https://framabag.org/camo/e1335164531bc2ad85cd2200d54f07dd8f7b5193/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f31362e6a7067/ "avr_i2c_16")](https://framabag.org/camo/e1335164531bc2ad85cd2200d54f07dd8f7b5193/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f31362e6a7067/)

By simply set the **TWAR** register to the MCP23008 identification address the I2C master controller will recognize the ATMega168 microcontroller as the MCP23008 chip, remember we will use the same I2C master program which drive the MCP23008 chip in this ATMega168 microcontroller I2C slave mode. The following is the C code that initiates this register:

    // MCP23008 8 Bit I/O Extension Simulation Address and Register Address
    #define MCP23008_ADDR 0x4E
    #define IODIR 0x00
    #define GPIO 0x09
    #define OLAT 0x0A
    ...
    ...
    // Initial I2C Slave
    TWAR = MCP23008_ADDR & 0xFE; // Set I2C Address, Ignore I2C General Address 0x00
    TWDR = 0x00;                 // Default Initial Value

Of course if you want to attach more ATMega168 microcontroller as the I2C slave on the same bus, you have to differentiate the address for each of them, theoretical you could attached up to 128 I2C devices on the same I2C bus. The 8-bit **TWDR** (TWI Data Register) register is responsible to receive and send the data to or from the ATMega168 microcontroller I2C slave peripheral. Therefore by simply reading this register or writing to this register we could receive or sending the data through the I2C bus.

The last two important register for the ATMega168 microcontroller I2C slave peripheral operation are **TWCR** (TWI Control Register) and **TWSR** (TWI Status Register).

[![](https://framabag.org/camo/ec29d549c1cee951405517ebfac2b0d4d1f94af1/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f31372e6a7067/ "avr_i2c_17")](https://framabag.org/camo/ec29d549c1cee951405517ebfac2b0d4d1f94af1/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f31372e6a7067/)

To operate the ATMega168 microcontroller in I2C slave mode, first we have to enable the TWI peripheral by setting the **TWEN** (TWI Enable) bit of the **TWCR** register to logical “**1**” and to enable the acknowledge signal for the I2C master/slave handshake we set the **TWEA** (TWI Enable Acknowledge) bit of the **TWCR** register to logical “**1**“.

For the efficient reason on this tutorial I implement the interrupt service routine for the I2C slave operation, this could be done by setting the **TWIE** (TWI Enable Interrupt) bit of **TWCR** register to logical “**1**” and enable the global interrupt bit (**I**) on the **SREG** register by calling the **sei()** macro definition, the AVR-GCC implementation of the AVR “**sei**” assembly command. The following C code shows how to set this **TWCR** register:

    ...
    // Start Slave Listening: Clear TWINT Flag, Enable ACK, Enable TWI, TWI Interrupt Enable
    TWCR = (1<<TWINT) | (1<<TWEA) | (1<<TWEN) | (1<<TWIE);

    // Enable Global Interrupt
    sei();

Every time the I2C master communicate with the I2C slave, the **TWSR** register will be updated with valid status code and set the **TWINT** (TWI Interrupt) flag to logical “**0**“, the valid status read from the **TWSR** register will be used by software implementation to decide the action required to complete the I2C master/slave communication. The **TWINT** flag bit has to be reset by software before we start to the next I2C master/slave handshake. The **ISR(TWI_vect)** and **i2c_slave_action()** are the C code that implement the AVR ATMega168 microcontroller I2C slave peripheral.

Actually there is one more register left for the AVR ATMega168 microcontroller I2C slave peripheral operation named **TWAMR** (TWI Address Mask Register) which is use to disable the corresponding bit in the **TWAR** register when set to logical “**1**“. This could be used to change the I2C slave address identification without changing the **TWAR** register content.

To make the program more interesting and at the same time demonstrating of how we could implement more advance application to the microcontroller’s based I2C slave device; I decided to use the AVRJazz Mega168 user switch attached to the ATMega168 **PB0** to manipulate the simulated MCP23008 **OLAT** register data in the **i2c_slave_action()** function.

    ...
    ...
    // Simulated OLAT alternative return pattern
    #define MAX_PATTERN 7
    unsigned char led_pattern[MAX_PATTERN]=
      {0b11110000,0b01111000,0b00111110,0b00011111,0b00111110,0b01111000,0b11110000};

    // Simulated OLAT Return Mode: 0-Same as GPIO, 1-Use an alternative LED pattern above
    volatile unsigned char olat_mode;
    ...
    ...
     case GPIO:
       if (rw_status) {
         PORTD=regdata;  // Write to GPIO - PORTD
         olat_reg=regdata;
       } else {
         regdata=PIND;   // Read from GPIO - PORTD
       }
       break;

      case OLAT:
        if (rw_status == 0) {
          // Read from Simulated OLAT Register
          if (olat_mode) {
             regdata=led_pattern[iled++];
            if (iled >= MAX_PATTERN)
              iled = 0;
          } else {
             regdata=olat_reg;
          }
        }
    ...

As you notice from the C code above if the **olat_mode** variable **equal to 1**, then the MCP23008 simulated **OLAT** register will return different LED pattern that is taken from the **led_pattern\[\]** variables. The **olat_mode** variable is controlled by pressing the AVRJazz Mega168 board user switch read from the ATMega168 **PB0** port status inside the infinite for loop.

    if (bit_is_clear(PINB, PB0)) {          // if button is pressed
      _delay_us(100);                       // Wait for debouching
      if (bit_is_clear(PINB, PB0)) {
        press_tm++;
        if (press_tm > 100)
          olat_mode ^= 1;                    // Toggle the olat_mode
      }
    }

**Compile and Download the I2C Master Code to the AVRJazz Mega168 board**

Before compiling the code, we have to make sure the AVR Studio 4 configuration is set properly by selecting menu **project** -\> **Configuration Option**, the Configuration windows will appear as follow:

[![](https://framabag.org/camo/78b4f0c0bf9c4c06dff21e09aaf1636d22513813/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f31322e6a7067/ "avr_i2c_12")](https://framabag.org/camo/78b4f0c0bf9c4c06dff21e09aaf1636d22513813/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f31322e6a7067/)

Make sure the Device selected is **atmega168** and the Frequency use is **11059200** Hz.

After compiling and simulating our code we are ready to down load the code using the AVRJazz Mega168 bootloader facility. The bootloader program is activated by pressing the user switch and reset switch at the same time; after releasing both switches, the 8 blue LED indicator will show that the bootloader program is activate and ready to received command from Atmel AVR Studio 4 STK500 program.

[![](https://framabag.org/camo/8d7b588116790affa2a80b28424bd8165af9a319/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f30332e6a7067/ "avr_i2c_03")](https://framabag.org/camo/8d7b588116790affa2a80b28424bd8165af9a319/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f30332e6a7067/)

[![](https://framabag.org/camo/6d2b7707ce8abf47aebf8dabab3e18712e73d11c/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f30342e6a7067/ "avr_i2c_04")](https://framabag.org/camo/6d2b7707ce8abf47aebf8dabab3e18712e73d11c/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323030392f30392f6176725f6932635f30342e6a7067/)

We choose the HEX file and press the Program Button to down load the code into the AVRJazz Mega168 board. Now you could enjoy the following video showing all the experiments we’ve done in this I2C slave tutorial:

**The Final Though**

The usage of microcontroller’s based I2C slave device opening the enormous chances to build more advance embedded system application, where you could attached multiple microcontroller and freeing your master microcontroller (I2C master) to perform the main logic for your application, while the co-microcontroller (I2C slave) could be programmed to do just a specific task such as advanced PWM motor controller, multiple servo controller (robotics arm and leg), LCD controller (driving LCD display through I2C), smart sensors and many more.

Last what I like the most is, you could mix and match the microcontroller brand and type such as Atmel AVR families and Microchip PIC families, where you could take advantage of the features and strength of both microcontrollers to support your embedded system application.

### Bookmarks and Share

  
[![bookmark](https://framabag.org/camo/27f52fef1dd8f32e221d7a5c94f56bf5f4f84167/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f706c7567696e732f626f6f6b6d61726b2d6d652f696d616765732f746563686e6f726174692e706e67/)](http://www.technorati.com/faves?add=http%3A%2F%2Fwww.ermicro.com%2Fblog%2F%3Fp%3D1239 "technorati.com") [![bookmark](https://framabag.org/camo/6c97476965782c576b13f078ef844986c5b7b711/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f706c7567696e732f626f6f6b6d61726b2d6d652f696d616765732f64656c6963696f75732e706e67/)](http://del.icio.us/post?url=http%3A%2F%2Fwww.ermicro.com%2Fblog%2F%3Fp%3D1239&title=Transforming+your+AVR+Microcontroller+to+the+I2C+or+TWI+Slave+I%2FO+Expander+Project "del.icio.us") [![bookmark](https://framabag.org/camo/289f95d30348cf91e5fe638ee5a8fe4ab58c4aee/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f706c7567696e732f626f6f6b6d61726b2d6d652f696d616765732f7374756d626c6575706f6e2e706e67/)](http://www.stumbleupon.com/submit?url=http%3A%2F%2Fwww.ermicro.com%2Fblog%2F%3Fp%3D1239&title=Transforming+your+AVR+Microcontroller+to+the+I2C+or+TWI+Slave+I%2FO+Expander+Project "stumbleupon.com") [![bookmark](https://framabag.org/camo/b171ada1bfedd845d758381a22d956b6a71e61b0/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f706c7567696e732f626f6f6b6d61726b2d6d652f696d616765732f646967672e706e67/)](http://digg.com/submit?url=http%3A%2F%2Fwww.ermicro.com%2Fblog%2F%3Fp%3D1239&title=Transforming+your+AVR+Microcontroller+to+the+I2C+or+TWI+Slave+I%2FO+Expander+Project "digg.com") [![bookmark](https://framabag.org/camo/1121d6b09a9feecae3af068cf3f7e9d69fd19073/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f706c7567696e732f626f6f6b6d61726b2d6d652f696d616765732f66616365626f6f6b2e706e67/)](http://www.facebook.com/share.php?u=http%3A%2F%2Fwww.ermicro.com%2Fblog%2F%3Fp%3D1239&t=Transforming+your+AVR+Microcontroller+to+the+I2C+or+TWI+Slave+I%2FO+Expander+Project "www.facebook.com") [![bookmark](https://framabag.org/camo/29acc726c346ed0490874156c5460a9edd7bb2d2/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f706c7567696e732f626f6f6b6d61726b2d6d652f696d616765732f7961686f6f2e706e67/)](http://bookmarks.yahoo.com/toolbar/savebm?opener=tb&u=http%3A%2F%2Fwww.ermicro.com%2Fblog%2F%3Fp%3D1239 "bookmarks.yahoo.com") [![bookmark](https://framabag.org/camo/a4ce6630f279ea0d6db3dae24a20af0d0c398249/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f706c7567696e732f626f6f6b6d61726b2d6d652f696d616765732f676f6f676c652e706e67/)](http://www.google.com/bookmarks/mark?op=edit&output=popup&bkmk=http%3A%2F%2Fwww.ermicro.com%2Fblog%2F%3Fp%3D1239&title=Transforming+your+AVR+Microcontroller+to+the+I2C+or+TWI+Slave+I%2FO+Expander+Project "www.google.com") [![bookmark](https://framabag.org/camo/fc0ecff3ac36416b094a7805ddb0240abffcceca/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f706c7567696e732f626f6f6b6d61726b2d6d652f696d616765732f6675726c2e706e67/)](http://www.furl.net/storeIt.jsp?u=http%3A%2F%2Fwww.ermicro.com%2Fblog%2F%3Fp%3D1239&t=Transforming+your+AVR+Microcontroller+to+the+I2C+or+TWI+Slave+I%2FO+Expander+Project "furl.com") [![bookmark](https://framabag.org/camo/5d180c3d39f12461f22b5c3369aea3e18c0ce8e2/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f706c7567696e732f626f6f6b6d61726b2d6d652f696d616765732f7265646469742e706e67/)](http://reddit.com/submit?url=http%3A%2F%2Fwww.ermicro.com%2Fblog%2F%3Fp%3D1239&title=Transforming+your+AVR+Microcontroller+to+the+I2C+or+TWI+Slave+I%2FO+Expander+Project "reddit.com") [![bookmark](https://framabag.org/camo/4e458f20b7ca572b3a4283d957d0a3fa4f55b17e/687474703a2f2f7777772e65726d6963726f2e636f6d2f626c6f672f77702d636f6e74656e742f706c7567696e732f626f6f6b6d61726b2d6d652f696d616765732f77696e646f77736c6976652e706e67/)](https://favorites.live.com/quickadd.aspx?mkt=en-us&url=http%3A%2F%2Fwww.ermicro.com%2Fblog%2F%3Fp%3D1239 "windowslive.com")

### Related Posts
