---
title: "Programming an ATtiny85 Microcontroller with the AVRISP mkII"
url: "http://yetanotherhackersblog.wordpress.com/2011/04/08/programming-an-attiny85-with-the-avrisp-mkii/"
domain: "yetanotherhackersblog.wordpress.com"
created_at: "2017-05-23T02:18:36+0200"
updated_at: "2017-05-23T02:18:36+0200"
language: ""
reading_time: 2
wallabag_id: 664720
status: unread
tags: []
---

# Programming an ATtiny85 Microcontroller with the AVRISP mkII

Source : [yetanotherhackersblog.wordpress.com](http://yetanotherhackersblog.wordpress.com/2011/04/08/programming-an-attiny85-with-the-avrisp-mkii/)

The [ATtiny85](http://www.atmel.com/dyn/resources/prod_documents/doc2586.pdf) is an 8 pin microcontroller, complete with 8KB of flash, and 512 bytes of EEPROM and SRAM. It also has some hardware support for I2C (otherwise known as TWI), which makes it ideal for my current project. Here it is hooked up to Atmel’s [AVRISP mkII programmer](http://www.atmel.com/dyn/resources/prod_documents/AVRISPmkII_UG.pdf) (the blue box on the top left):

[![](https://yetanotherhackersblog.files.wordpress.com/2011/04/avrisp-overview.jpg?w=640&h=434 "avrisp overview")](https://yetanotherhackersblog.files.wordpress.com/2011/04/avrisp-overview.jpg)

The rest of the post details the steps required to get it up and running with a simple program (mostly for my benefit, as no doubt I’ll forget in a few months). Here’s what I did:

1.  **Install AVR Studio 4**  
    Download AVR Studio 4, the latest service pack, and the AVR Toolchain Installer from Atmel: <http://www.atmel.com/dyn/products/tools_card.asp?tool_id=2725>. Make sure that you don’t install it under c:\Program Files (x86)\\ (or any path with a bracket in the name) as you’ll get this obscure error when you attempt to build: 

        make: Interrupt/Exception caught (code = 0xc00000fd, addr = 0x4217b3)

2.  **Identify the pins in the AVRISP cable  
    **The cable pinout for the AVRISP mkII is:[![](https://yetanotherhackersblog.files.wordpress.com/2011/04/avrisp-programmer-pinout.png?w=169&h=132 "AVRISP mkII pinout")](https://yetanotherhackersblog.files.wordpress.com/2011/04/avrisp-programmer-pinout.png)Pin1 is on the same side of the connector as the red stripe, and opposite where the cable enters the connector body (ie in the diagram above, the cable would be entering from the right).

3.  **Wire up the microcontroller**[  
    ](https://yetanotherhackersblog.files.wordpress.com/2011/04/avrisp-programmer-pinout.png)Wiring up the microcontroller to the programmer is pretty straightforward. Here’s the pinout for the ATtiny 85/45/25:  
    [![](https://framabag.org/camo/6a1a5773b616aab589b0c0fb6d72294058c392b9/68747470733a2f2f796574616e6f746865726861636b657273626c6f672e66696c65732e776f726470726573732e636f6d2f323031312f30342f617474696e7938352e706e673f773d363430/ "ATtiny85")](https://yetanotherhackersblog.files.wordpress.com/2011/04/attiny85.png)Some gotchas: 

    - You will need to power the circuit with an external power supply, as  the programmer doesn’t supply power to the microcontroller.
    - You should set the microcontroller’s reset pin high. Make sure you don’t use anything less than a 4.7K resistor or the programmer may not be able to set it low to put the microcontroller into programming mode.
    - Make sure you connect VTG to your VCC. Without this, the programmer assumes the circuit isn’t powered.

    Here’s a closeup of the breadboard:  
    [![](https://framabag.org/camo/e034361d6fcedd959687e7bfd81323dcf8a9838f/68747470733a2f2f796574616e6f746865726861636b657273626c6f672e66696c65732e776f726470726573732e636f6d2f323031312f30342f6176726973702d636c6f73652d75702e6a70673f773d363430/ "avrisp close up")](https://yetanotherhackersblog.files.wordpress.com/2011/04/avrisp-close-up.jpg)

4.  **Create a project in AVR Studio 4**  
    Creating a new project is easy: 

    - Hit the New Project button (or choose Project Wizard from the Project menu).
    - Choose ‘AVR GCC’ and give the project a name.
    - Choose ‘AVR Simulator 2’ and your microcontroller type.
    - Write your program.

    Here’s the program I used (it flashes an LED on pin 2):

        #define F_CPU 1000000UL
        #include <avr/io.h>
        #include <util/delay_basic.h>
        #define LED PB3
        void delay_ms(uint16_t ms){
          while (ms > 0) {
            _delay_loop_2(F_CPU/4000);
            ms--;
          }
        }
        int main(void) {
          // Set Pin 2 (PB3) as an output pin.
          DDRB |= 1 << LED;
          while(1) {

            // Set pin 2 high.
            PORTB |= 1 << LED;
            delay_ms(1000);
            // Set pin 2 low.
            PORTB &= ~(1 << LED);
            delay_ms(1000);
          }
          return 0;
        }

5.  **Flash the Program to the Microcontroller**  
    The last step. Plug in your programmer, hit the [![](https://framabag.org/camo/14e29ca8a9c19325091171882aaf7a935d12eb2a/68747470733a2f2f796574616e6f746865726861636b657273626c6f672e66696c65732e776f726470726573732e636f6d2f323031312f30342f636f6e2d627574746f6e2e706e673f773d363430/ "con button")](https://yetanotherhackersblog.files.wordpress.com/2011/04/con-button.png) button on the toolbar, chose AVRISP mkII and all going well you’ll have two green LEDs lit in your programmer. If not, have a look at the [AVRISP mkII programmer](http://www.atmel.com/dyn/resources/prod_documents/AVRISPmkII_UG.pdf), page 25 for some troubleshooting hints.To flash the program to your micrcontroller, ensure you’ve built the program, switch to the Program tab in the dialog box, hit the ‘Program’ button in the ‘Flash’ panel, select your .hex file (it should be in the ‘default’ directory inside the directory which contains your .c file), and you should be done! 

    [![](https://framabag.org/camo/6d6cd0635988c63dcdf79e273fc9c1477814d415/68747470733a2f2f796574616e6f746865726861636b657273626c6f672e66696c65732e776f726470726573732e636f6d2f323031312f30342f70726f6772616d2d6469616c6f672e706e673f773d363430/ "program dialog")](https://yetanotherhackersblog.files.wordpress.com/2011/04/program-dialog.png)

[](https://wordpress.com/about-these-ads/)

### Like this:

Like Loading...
