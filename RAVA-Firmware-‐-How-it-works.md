## Overview

Setup followed by loop

### Setup

PWM configures timer 4

RNG configures timers 0, 1 and 3

LED configures the WDT

Configuration

### Loop

## Communication protocol

leader / follower design

Comm header packets size of 8 bytes.
The first byte is always '$' , translates to the byte 0b00100100, and marks the comm start.
The second byte represents the specific command.
The remaining bytes, represent header payload data that vary according to the command.

The serial listening asks if a byte is available and test it to see if it matches the message start byte.
If so, it reads the next 7 bytes, finding the command id and its data payload.
Depending on the comm id, it may read more extra bytes where the quantity is informed in the header.

It is not possible to use a message end character as the device produces random bytes, sometimes they would match such character.
So the message size is more fundamental.

It then takes some action according to the user request, maybe sending data back depending on the command.
Its important to say that the device never sends data on its own. It always follows the leader commands.

## Randomness generation

## LED

## LAMP

## Peripherals



## Base

avr-libc is a Free Software project whose goal is to provide a high quality C library for use with GCC on Atmel AVR microcontrollers.
Together, avr-binutils, avr-gcc, and avr-libc form the heart of the Free Software toolchain for the Atmel AVR microcontrollers.

https://www.nongnu.org/avr-libc/

* [reference](https://www.nongnu.org/avr-libc/user-manual/modules.html)
* [user's manual](https://www.nongnu.org/avr-libc/user-manual/pages.html)

Arduino library

* [reference](https://www.arduino.cc/reference/en/)
* [libraries](https://www.arduino.cc/reference/en/libraries/)

##  Libraries

Arduino FreeRTOS
https://github.com/feilipu/Arduino_FreeRTOS_Library

FastLED
https://fastled.io/

## Resources

C++ Language Tutorials
* [cplusplus.com](https://cplusplus.com/doc/tutorial/)
* [w3schools.com](https://www.w3schools.com/cpp/default.asp)

Nick Gammon tutorials
http://www.gammon.com.au/forum/index.php?bbtopic_id=123

Bit math tutorial
https://docs.arduino.cc/learn/programming/bit-math

AVR GCC online disassembler
https://godbolt.org/

Books
* J. Clark Scott, But How Do It Know? - The Basic Principles of Computers for Everyone
 https://www.amazon.com/But-How-Know-Principles-Computers-ebook/dp/B00F25LEVC

## RAVA

### Startup

### Tasks

### RNG

### RNG Health

