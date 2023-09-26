# Preliminaries

## Foundation

The RAVA's firmware is developed in C++ language thanks to the [Free Software toolchain for the Atmel AVR microcontrollers](https://www.nongnu.org/avr-libc/) including avr-binutils, avr-gcc, and avr-libc.  
For additional details, please refer to the  [avr-libc user's manual](https://www.nongnu.org/avr-libc/user-manual/index.html).

The platform chosen for developing and compiling the Firmware code is [VSCode](https://code.visualstudio.com/) in conjunction with the [PlatformIO](https://platformio.org/) plugin.

## Libraries

At a higher level, the firmware employs the [Arduino library](https://www.arduino.cc/reference/en/). 
Its main uses encompass the [Serial and Serial1](https://www.arduino.cc/reference/en/language/functions/communication/serial/) communication classes, along with the [delayMicroseconds()](https://www.arduino.cc/reference/en/language/functions/time/delaymicroseconds/) function.

The firmware also utilizes the [FastLED](https://fastled.io/) library, providing support for LED modules that can be optionally connected to the circuit.

## Resources

Below, a material selection 
To learn more about coding and electronics:

* C++ Language Tutorials: [cplusplus.com](https://cplusplus.com/doc/tutorial/), [w3schools.com](https://www.w3schools.com/cpp/default.asp)

* [Bit math tutorial](https://docs.arduino.cc/learn/programming/bit-math)

* [Nick Gammon's electronics tutorials](http://www.gammon.com.au/forum/index.php?bbtopic_id=123)

* [avr-gcc online disassembler](https://godbolt.org/)

* Book: [But How Do It Know?]( https://www.amazon.com/But-How-Know-Principles-Computers-ebook/dp/B00F25LEVC) - The Basic Principles of Computers for Everyone, by J. Clark Scott


# Firmware

## Overview



The firmware code is documented, and the user can navigate through the header files for

Setup followed by loop

### Setup

PWM configures timer 4

RNG configures timers 0, 1 and 3

LED configures the WDT

It is possible to enable and disable specific modules in rava_config.h
As those are proprocessor changes, those options act in the firmware size.
Hence, if the user wants to develop new capabilities or interface with another devices, its possible to save size.

### Loop

## rava_firmware

This is the main file that orchestrates the RAVA's firmware functioning. Its core 
operations are outlined as follows:

1. Setup: At the outset, the code initializes instances of various components in 
accordance with the preprocessor variables specified in rava_config.h. Each component 
class proceeds through its initialization routines to configure the microcontroller 
(MCU) for its intended functionality. Some classes retrieve their configuration 
parameters from the device's EEPROM memory.

2. Health Startup Tests: Following initialization, startup tests are conducted to
assess the randomness quality. In the event of a test failure, the code enters a 
loop, invoking task_health_startup_failed() to report the problem. During this state, 
entropy generation is suspended until the health-related issues are resolved.

3. Command Processing: Assuming the startup tests succeed, the code enters a loop 
within task_serial_read(). This function monitors the serial interface for incoming 
commands from a leader device. Each received command initiates a specific action, 
which may or may not involve sending information back to the leader device.

Command identification codes are defined in rava_comm.h, and categorized into distinct 
groups, each associated with a specific source file and header. These categories 
encompass device, eeprom, pwm, rng, health, led, lamp, peripherals, and interfaces. 

## rava_config

The configuration file serves three primary purposes by defining:

1. USB parameters defining the values used by the operating system to identify the 
device.

2. Preprocessor directives enabling specific capabilities. By deactivating unnecessary 
functionalities, users can reduce flash memory consumption. The space optimization 
allows the users to incorporate additional code addressing their specific needs.

3. Default EEPROM parameter values. Those values are used to repopulate the EEPROM
in the event of a memory reset.

## rava_comm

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

## Health tests

## LED

## LAMP

## Peripherals


