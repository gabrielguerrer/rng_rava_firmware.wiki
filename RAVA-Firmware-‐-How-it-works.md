## Preliminaries

### Foundation

The RAVA's firmware is developed in C++ language thanks to the [Free Software toolchain for the Atmel AVR microcontrollers](https://www.nongnu.org/avr-libc/) including avr-binutils, avr-gcc, and avr-libc.  
For additional details, please refer to the  [avr-libc user's manual](https://www.nongnu.org/avr-libc/user-manual/index.html).

The platform chosen for writing and compiling the Firmware code is [VSCode](https://code.visualstudio.com/) in conjunction with the [PlatformIO](https://platformio.org/) plugin.

### Libraries

At a higher level, the firmware employs the [Arduino library](https://www.arduino.cc/reference/en/). 
Its main uses encompass the [Serial and Serial1](https://www.arduino.cc/reference/en/language/functions/communication/serial/) communication classes, along with the [delayMicroseconds()](https://www.arduino.cc/reference/en/language/functions/time/delaymicroseconds/) function.

The firmware also utilizes the [FastLED](https://fastled.io/) library, providing support for LED modules that can be optionally connected to the circuit.

### Resources

To delve deeper into the realms of coding and electronics:

* C++ Language Tutorials: [cplusplus.com](https://cplusplus.com/doc/tutorial/), [w3schools.com](https://www.w3schools.com/cpp/default.asp)

* [Bit math tutorial](https://docs.arduino.cc/learn/programming/bit-math)

* [Nick Gammon's electronics tutorials](http://www.gammon.com.au/forum/index.php?bbtopic_id=123)

* [avr-gcc online disassembler](https://godbolt.org/)

* Book: [But How Do It Know?]( https://www.amazon.com/But-How-Know-Principles-Computers-ebook/dp/B00F25LEVC) - The Basic Principles of Computers for Everyone, by J. Clark Scott


## Firmware

The firmware code incorporates a documentation section at the beginning of each header file, elucidating the module's purpose.  
For a deeper understanding of the device's operation, users are encouraged to delve into the explanations, following the sequence of module and class initializations.

Next, we illustrate the documentation of RAVA's main modules, starting with rava_firmware.

### rava_firmware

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

### rava_comm

### rava_timers

### rava_rng

### rava_health