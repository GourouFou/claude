---
title: "AVR Timers - An Introduction."
url: "http://extremeelectronics.co.in/avr-tutorials/avr-timers-an-introduction/"
domain: "extremeelectronics.co.in"
created_at: "2017-05-23T02:18:37+0200"
updated_at: "2017-05-23T02:18:38+0200"
language: ""
reading_time: 4
wallabag_id: 664747
status: unread
tags: []
---

# AVR Timers - An Introduction.

Source : [extremeelectronics.co.in](http://extremeelectronics.co.in/avr-tutorials/avr-timers-an-introduction/)

Timers are standard features of almost every microcontroller. So it is very important to learn their use. Since an AVR microcontroller has very powerful and multifunctional timers, the topic of timer is somewhat “vast”. Moreover there are many different timers on chip. So this section on timers will be multipart. I will be giving basic introduction first.

## What is a timer ?

A timer in simplest term is a register. Timers generally have a resolution of 8 or 16 Bits. So a 8 bit timer is 8Bits wide so capable of holding value withing 0-255. But this register has a magical property ! Its value increases/decreases automatically at a predefined rate (supplied by user). This is the timer clock. And this operation does not need CPU’s intervention.

[TABLE]

Since Timer works independently of CPU it can be used to measure time accurately. Timer upon certain conditions take some action automatically or inform CPU. One of the basic condition is the situation when timer OVERFLOWS i.e. its counted upto its maximum value (255 for 8 BIT timers) and rolled back to 0. In this situation timer can issue an interrupt and you must write an Interrupt Service Routine (ISR) to handle the event.

[TABLE]

## Using The 8 BIT Timer (TIMER0)

The ATmega16 and ATmega32 has three different timers of which the simplest is TIMER0. Its resolution is 8 BIT i.e. it can count from 0 to 255. **Note:** Please read the [“Internal Peripherals of AVRs”](http://extremeelectronics.co.in/avr-tutorials/using-internal-peripherals-of-avr-mcus/) to have the basic knowledge of techniques used for using the OnChip peripherals(Like timer !) The Prescaler The Prescaler is a mechanism for generating clock for timer by the CPU clock. As you know that CPU has a clock source such as a external crystal of internal oscillator. Normally these have the frequency like 1 MHz,8 MHz, 12 MHz or 16MHz(MAX). The Prescaler is used to divide this clock frequency and produce a clock for TIMER. The Prescaler can be used to get the following clock for timer. No Clock (Timer Stop). No Prescaling (Clock = FCPU) FCPU/8 FCPU/64 FCPU/256 FCPU/1024 Timer can also be externally clocked but I am leaving it for now for simplicity.

## TIMER0 Registers.

As you may be knowing from the article “Internal Peripherals of AVRs” every peripheral is connected with CPU from a set of registers used to communicate with it. The registers of TIMERs are given below.

**TCCR0 – Timer Counter Control Register.** This will be used to configure the timer.

[TABLE]

As you can see there are 8 Bits in this register each used for certain purpose. For this tutorial I will only focus on the last three bits CS02 CS01 CS00 They are the CLOCK SELECT bits. They are used to set up the Prescaler for timer. ![](https://framabag.org/camo/6947a55b8992e40023742d3a242cfd902e799da5/687474703a2f2f7777772e65787472656d65656c656374726f6e6963732e636f2e696e2f6176727475746f7269616c732f696d616765732f436c6f636b53656c6563742e474946/)

**TCNT0 – Timer Counter 0**

[TABLE]

**Timer Interrup Mask Register TIMSK**

[TABLE]

This register is used to activate/deactivate interrupts related with timers. This register controls the interrupts of all the three timers. The last two bits (BIT 1 and BIT 0) Controls the interrupts of TIMER0. TIMER0 has two interrupts but in this article I will tell you only about one(second one for next tutorial). TOIE0 : This bit when set to “1” enables the OVERFLOW interrupt. Now time for some practical codes !!! We will set up timer to at a Prescaler of 1024 and our FCPU is 16MHz. We will increment a variable “count” at every interrupt(OVERFLOW) if count reaches 61 we will toggle PORTC0 which is connected to LED and reset “count= 0”. Clock input of TIMER0 = 16MHz/1024 = 15625 Hz Frequency of Overflow = 15625 /256 = 61.0352 Hz if we increment a variable “count” every Overflow when “count reach 61” approx one second has elapse.

## Setting Up the TIMER0

      // Prescaler = FCPU/1024
       TCCR0|=(1<<CS02)|(1<<CS00);

     //Enable Overflow Interrupt Enable
       TIMSK|=(1<<TOIE0);

     //Initialize Counter
       TCNT0=0;

Now the timer is set and firing Overflow interrupts at 61.0352 Hz

## The ISR

    ISR(TIMER0_OVF_vect)
    {
    //This is the interrupt service routine for TIMER0 OVERFLOW Interrupt.
    //CPU automatically call this when TIMER0 overflows.

    //Increment our variable
       
       count++;
       if(count==61)
       {
       PORTC=~PORTC; //Invert the Value of PORTC
       count=0;
       }
    }

## Demo Program (AVR GCC)

Blink LED @ 0.5 Hz on PORTC\[3,2,1,0\]


    #include <avr/io.h>
    #include <avr/interrupt.h>

    volatile uint8_t count;

    void main()
    {
       // Prescaler = FCPU/1024
       TCCR0|=(1<<CS02)|(1<<CS00);

       //Enable Overflow Interrupt Enable
       TIMSK|=(1<<TOIE0);

       //Initialize Counter
       TCNT0=0;

       //Initialize our varriable
       count=0;

       //Port C[3,2,1,0] as out put
       DDRC|=0x0F;

       //Enable Global Interrupts
       sei();

       //Infinite loop
       while(1);
    }

    ISR(TIMER0_OVF_vect)
    {
       //This is the interrupt service routine for TIMER0 OVERFLOW Interrupt.
       //CPU automatically call this when TIMER0 overflows.

       //Increment our variable
       count++;
       if(count==61)
       {
          PORTC=~PORTC; //Invert the Value of PORTC
          count=0;
       }
    }

## Downloads

## Hardware

ATmega8A running @ 16MHz. Connect LEDs using 330ohms resistors on PB1. ***Thats it for now meet in next tutorial. And please don’t forget to post a comment, I am waiting for them !***

## Move On …

[Download PDF version](http://www.extremeelectronics.co.in/avrtutorials/pdf/AVRTutorial-TIMER0.pdf) \| [Get Adobe Reader Free !!!](http://www.adobe.com/products/acrobat/readstep2.html)

![](http://0.gravatar.com/avatar/ae70ca7b94354b3545360b1a778fda84?s=100&d=http%3A%2F%2F0.gravatar.com%2Favatar%2Fad516503a11cd5ca435acc9bb6523536%3Fs%3D100&r=PG)

### [Avinash](http://extremeelectronics.co.in/author/Avinash/ "Avinash")

Avinash Gupta is solely focused on free and high quality tutorial to make learning embedded system fun !

[More Posts](http://extremeelectronics.co.in/author/Avinash/ "More posts by Avinash") - [Website](http://extremeelectronics.co.in "Avinash")

Follow Me:  
[![Facebook](https://framabag.org/camo/7fa0978fa3c05fa014c78767fcd3f524cca8e9f7/687474703a2f2f65787472656d65656c656374726f6e6963732e636f2e696e2f77702d636f6e74656e742f706c7567696e732f77702d61626f75742d617574686f722f696d616765732f66616365626f6f6b2e706e67/)](http://www.facebook.com/avinash.gupta.x)[![LinkedIn](https://framabag.org/camo/f52d17a0bc22494e739b0dbab3898575625f4fee/687474703a2f2f65787472656d65656c656374726f6e6963732e636f2e696e2f77702d636f6e74656e742f706c7567696e732f77702d61626f75742d617574686f722f696d616765732f6c696e6b6564696e2e706e67/)](http://www.linkedin.com/in/avinashgupta2)[![Google Plus](https://framabag.org/camo/b7a98f01ac4e7557be05f0539cf49046240cdf67/687474703a2f2f65787472656d65656c656374726f6e6963732e636f2e696e2f77702d636f6e74656e742f706c7567696e732f77702d61626f75742d617574686f722f696d616765732f676f6f676c65706c75732e706e67/)](https://plus.google.com/u/0/100307363249325396529)
