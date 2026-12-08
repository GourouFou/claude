---
title: "OBD-II Adapter for Arduino"
url: "http://www.arduinodev.com/hardware/obd-kit/"
domain: "www.arduinodev.com"
created_at: "2017-05-23T02:18:08+0200"
updated_at: "2017-05-23T02:18:09+0200"
language: ""
reading_time: 7
wallabag_id: 664453
status: unread
tags: []
---

# OBD-II Adapter for Arduino

Source : [www.arduinodev.com](http://www.arduinodev.com/hardware/obd-kit/)

This product works as a vehicle [OBD-II](http://en.wikipedia.org/wiki/OBD-II) data bridge for Arduino, providing OBD-II data access with [Arduino library](http://arduinodev.com/hardware/obd-kit/#library) as well as power supply (converted and regulated from OBD-II port) for Arduino and its attached devices. The product and its library are compatible with all Arduino series including all 8-bit AVR based Arduino as well as 32-bit Arduino DUE and Yún.

## Features

- Directly pluggable into vehicle’s OBD-II port
- Serial data interface (UART or I2C)
- High efficiency DC-DC module for 5V/3.3V DC output up to 2A
- Supporting CAN bus, KWP2000 and ISO9141-2 protocols
- Fast (up to 100Hz) access to all [OBD-II PIDs](http://en.wikipedia.org/wiki/OBD-II_PIDs) available in vehicle ECU
- Embedded 3-axis accelerometer, 3-axis gyroscope and temperature sensors ([model B](http://arduinodev.com/hardware/obd-kit/#model_b) only)
- Extendable and actively maintained Arduino library and example sketches provided

  
**Enhanced features of model B**

Model B has an additional MPU6050 module built inside, which provides accelerometer, gyroscope and temperature sensor all accessible via I2C. The [accelerometer](http://en.wikipedia.org/wiki/Accelerometer) can be used for measuring car’s acceleration and steering G-force. The [gyroscope](http://en.wikipedia.org/wiki/Gyroscope) can be used for measuing car’s orientation without GPS. When the adapter is plugged and locked in the car’s OBD-II port, the MPU6050 module inside the case will always stay static to the car body, so the sensor data can reflect the movement of the car accurately. A programming guide using this module is available in the [official Arduino playground](http://playground.arduino.cc/Main/MPU-6050).

Model B connects with Arduino through I2C interface (SDA/SCL). OBD-II data and embedded sensor data are both accessed via I2C. As the library has encapsulated all the necessary I2C operations, users don’t need to do any I2C programming to access the data. The library APIs are completely identical to that of Model A.

## Compatibility

The adapter stays plugged into the OBD port usually located under the steering column or slightly to the left of it. It supports the following countries and year of manufacture:

- United States (Gas) 1996+
- United States (Diesel) 2004+
- Canada (Gas) 1998+
- Europe + UK (Gas) 2001+
- Europe + UK (Diesel) 2004+
- Australia + NZ (Gas/Diesel) 2006+

Vehicles made prior to the dates above may still be OBD-II certified. To check if your vehicle is OBD-II certified, open your hood and find the sticker that looks like this:

[![obd_sticker](https://framabag.org/camo/4b99ff093f5cd09290e72edb1e61861f6bb7e494/687474703a2f2f61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30332f6f62645f737469636b65722e676966/)](https://framabag.org/camo/4b99ff093f5cd09290e72edb1e61861f6bb7e494/687474703a2f2f61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30332f6f62645f737469636b65722e676966/)

**Following vehicle protocols are supported.**

- CAN 500Kbps/11bit
- CAN 250Kbps/11bit
- CAN 500Kbps/29bit
- CAN 250Kbps/29bit
- ISO9141-2
- KWP2000 Fast
- KWP2000 5Kbps

In order to be compatible with most wide variety of Arduino, the OBD-II Adapter is available in both 5V and 3.3V versions. The 5V version is compatible with all 8-bit AVR based Arduino models including Arduino UNO, Arduino Duemilanove, Arduino Leonardo, Arduino Micro, Arduino Nano, Arduino Mini, Arduino Pro Mini, Arduino MEGA 1280/2560/ADK. The 3.3V version is compatible with most 32-bit Arduino models including Arduino DUE and Yún

## Getting Started

The adapter stays plugged into the OBD port usually located under the steering column or slightly to the left of it.

  
[![](https://framabag.org/camo/66e163d0c4a2dbfaf83e4290b40537677d7fd8fb/687474703a2f2f61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30332f6f62646b6974312d313530783135302e6a7067/ "OBD-II to TTL Adapter")](http://arduinodev.com/wp-content/uploads/2012/03/obdkit1.jpg) [![](https://framabag.org/camo/8de3667fe9987387556847d7995b6e6fd0ca5ac2/687474703a2f2f61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30332f50313034303935382d313530783135302e6a7067/ "The OBD-II Port")](http://arduinodev.com/wp-content/uploads/2012/03/P1040958.jpg) [![](https://framabag.org/camo/982f9f17430870452c6cc6dbaf0adb6cebd88917/687474703a2f2f61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30332f50313034303935372d313530783135302e6a7067/ "Plugged OBD-II Adapter")](http://arduinodev.com/wp-content/uploads/2012/03/P1040957.jpg)

  
A cable comes out from the adapter and splits into one 4-pin connector two 2-pin connectors, including power lines (VCC/GND)and data lines (Rx/Tx or SDA/SCL). They can be connected to Arduino with onboard breakout pins or breakout shield. Your Arduino device will look tidy in car with only one cable.

  
[![](https://framabag.org/camo/aea5e65a263c208279d46c2959c7d3b825eb642e/687474703a2f2f61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30332f6f62645f616461707465725f6f75747075745f636f6e6e6563746f722d313530783135302e6a7067/ "obd_adapter_output_connector")](http://arduinodev.com/wp-content/uploads/2012/03/obd_adapter_output_connector.jpg) [![](https://framabag.org/camo/425fa1397294f8b4b58e157448a3115fdfc95460/687474703a2f2f61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30332f50313034303934372d313530783135302e6a7067/ "P1040947")](http://arduinodev.com/wp-content/uploads/2012/03/P1040947.jpg)

  
**Power Lines:**

- Red: VCC (connecting to Arduino’s VCC)
- Black: GND (connecting to Arduino’s GND)

**Data Lines (Model A):**

- Blue: Rx (wired to Arduino’s serial Tx)
- Yellow: Tx (wired to Arduino’s serial Rx)

**Data Lines (model B):**

- Blue: SDA
- Yellow: SCL

## The Library

[A dedicated Arduino library](https://github.com/stanleyhuangyc/ArduinoOBD/tree/master/libraries/OBD) is developed and maintained regularly, providing a set of easy-to-use APIs to retrieve real-time data from a vehicle.

Here is an example code of a simplest engine RPM indicator, which uses the pin 13 LED (built in every Arduino board) to indicate whether the engine is above 3000 rpm.

    #include <Wire.h>
    #include <OBD.h>

    COBD obd; /* for Model A (UART version) */

    void setup()
    {
      // we'll use the debug LED as output
      pinMode(13, OUTPUT);
      // start communication with OBD-II adapter
      obd.begin();
      // initiate OBD-II connection until success
      while (!obd.init());
    }

    void loop()
    {
      int value;
      // save engine RPM in variable 'value', return true on success
      if (obd.read(PID_RPM, value)) {
        // light on LED on Arduino board when the RPM exceeds 3000
        digitalWrite(13, value > 3000 ? HIGH : LOW);
      }
    }

Most commonly use PIDs are defined in OBD library as followings.

**Engine**

- PID_RPM – Engine RPM (rpm)
- PID_ENGINE_LOAD – Calculated engine load (%)
- PID_COOLANT_TEMP – Engine coolant temperature (°C)
- PID_ENGINE_LOAD – Calculated Engine load (%)
- PID_ABSOLUTE_ENGINE_LOAD – Absolute Engine load (%)
- PID_TIMING_ADVANCE – Ignition timing advance (°)
- PID_ENGINE_OIL_TEMP – Engine oil temperature (°C)
- PID_ENGINE_TORQUE_PERCENTAGE – Engine torque percentage (%)
- PID_ENGINE_REF_TORQUE – Engine reference torque (Nm)

**Intake/Exhaust**

- PID_INTAKE_TEMP – Intake temperature (°C)
- PID_INTAKE_PRESSURE – Intake manifold absolute pressure (kPa)
- PID_MAF_FLOW – MAF flow pressure (grams/s)
- PID_BAROMETRIC – Barometric pressure (kPa)

**Speed/Time**

- PID_SPEED – Vehicle speed (km/h)
- PID_RUNTIME – Engine running time (second)
- PID_DISTANCE – Vehicle running distance (km)

**Driver**

- PID_THROTTLE – Throttle position (%)
- PID_AMBIENT_TEMP – Ambient temperature (°C)

**Electric Systems**

- PID_CONTROL_MODULE_VOLTAGE – vehicle control module voltage (V)
- PID_HYBRID_BATTERY_PERCENTAGE – Hybrid battery pack remaining life (%)

Additional defines can be added to access all [OBD-II PIDs](http://en.wikipedia.org/wiki/OBD-II_PIDs) which the car’s ECU provides. The complete source code of the library and examples is hosted on [GitHub](https://github.com/stanleyhuangyc/ArduinoOBD).

## Kits & Applications

### [Arduino OBD-II/GPS Data Logger Kits](http://arduinodev.com/hardware/#logger_kits)

To make it even easier to get started with the OBD-II adapter especially for perform some data logging, several kits for are available [here](http://arduinodev.com/hardware/#logger_kits).  
[![](https://framabag.org/camo/a535df173e0c48c37e99601485ff319d0ea2f907/687474703a2f2f61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30322f6f62646c6f676765725f6e616e6f5f70617274732d313530783135302e6a7067/ "Arduino OBD-II Data Logger Kit #1")](http://arduinodev.com/low-cost-arduino-obd-ii-logger/) [![](https://framabag.org/camo/b7c4aae00d2b5f2b5dda330cb2b3e3f70b8be69b/687474703a2f2f61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30342f44534330303239352d313530783135302e6a7067/ "Arduino OBD-II Data Logger Kit #2")](http://arduinodev.com/hardware/obd-kit-2/) [![](https://framabag.org/camo/90ae477afaf58edc51680683eb121278b2163d57/687474703a2f2f61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30342f44534330303736332d313530783135302e6a7067/ "Arduino OBD-II Data Logger Kit #3")](http://arduinodev.com/obd-ii-gps-accelerometer-gyro-data-logger-based-on-arduino-mega2560/)

### Some interesting applications

By having access to these data, an Arduino can store, compute and show the realtime vehicle status in any unique way you can think of. Here are some of my works done with Arduino and the OBD-II adapter.  
[![](https://framabag.org/camo/e7dcf69220710097c95a40adcc12d5837629f4dc/687474703a2f2f61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30322f494d475f303134362d313530783135302e6a7067/ "Arduino car dashboard gadget")](http://arduinodev.com/hardware/obd-kit/obd-lcd4884/) [![](https://framabag.org/camo/fd87712c483deb0a152057bd57fba7067e83f7fe/687474703a2f2f61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30322f61726475696e6f5f7267625f6d61747269785f72706d5f696e64696361746f722d313530783135302e6a7067/ "Car data indicator made of Arduino and RGB LED Matrix")](http://arduinodev.com/arduino-obd-data-indicator-rgb-matrix/) [![](https://framabag.org/camo/23381ef3d49a05978403e21c8efac377f94bfa1c/687474703a2f2f61726475696e6f6465762e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30362f50313035303130392d313530783135302e6a7067/ "Arduino GPS and OBD-II data logger")](http://arduinodev.com/ultimate-gps-obd-data-logger-displayer/)  

## FAQ

**Q: What is this product used for?**  
A: The most straight-forward use of this product is for making Arduino possible to access vehicle data easily. The OBD-II data, together with other data from GPS or all kinds sensors, can be logged and stored on SD/TF card with Arduino and that makes an open-source vehicle data logger (check out the [data logger kits](http://arduinodev.com/hardware/#logger_kits)). More extensively, many interesting interaction applications requiring car data can be made.

**Q: How is the adapter powered?**  
A: The adapter gets power from the 12V DC output from the OBD-II port.

**Q: Does my Arduino needs power from somewhere in the car?**  
A: The adapter provides regulated 5V or 3.3V DC output to provide power for Arduino via its power connector. Your Arduino can be powered by connecting the power connector (VCC/GND) to Arduino’s VCC and GND pins, so no extra power input is needed.

**Q: Do I need a CAN bus shield to use with the adapter?**  
A: Definitely no. The adapter retrieves data from CAN bus, like a CAN bus shield does and convert the more complicated CAN bus interface to simple serial UART interface which Arduino and most embedded systems are easy to access. The data connection is provided by adapter’s data connector (Rx and Tx).

**Q: How do I connect the adapter with my Arduino?**  
A: The adapter works with all models of Arduino with the dedicated Arduino library and is connected with Arduino by connecting adapter’s Tx to Arduino’s Rx (D0) and adapter’s Rx to Arduino’s Tx (D1). If you want to connect and disconnect the adapter with your Arduino effortlessly, it’s recommended to use a common I/O breakout shield or use an Arduino board with breakout pins for Rx/Tx/VCC/GND.

**Q: Is the power provided by the adapter always available in car?**  
A: This depends on whether the OBD-II port of your car still has power after ignition is off. Actually it is so with most cars.

**Q: What’s the maximum frequency of data polling?**  
A: The OBD-II PIDs are polled one after another. The time for a polling depends on the speed of car’s ECU computer and how busy the computer is in different status. With a typical modern car with CAN bus, the time can be as low as 10ms. In other word, up to 100 times of data polling can be done in one second.

## Product Gallery

## Support

For seeking support, please visit [this forum](http://www.dfrobot.com/forum/index.php?topic=806.msg3679;topicseen#new). You can post your inquries or questions there and they will be replied soon.

## User Feedbacks

> Just wanted to let you know that I got the adapter today and took it for a spin on the race car. Worked great out of the box!  
> Haven’t tried the accelerometer/gyro yet or the legacy protocols but will do that in a couple weeks.
>
> Thanks
>
> Brian Calder @ Bluefire Racing  
> 2005 Mustang GT  
> \#404 NASA Texas American Iron  
> www.bluefireracing.com

## Order Now

[TABLE]
