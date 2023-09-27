## Preliminaries

### Foundation

The RAVA's firmware is developed in C++ language thanks to the [Free Software toolchain for the Atmel AVR microcontrollers](https://www.nongnu.org/avr-libc/) including avr-binutils, avr-gcc, and avr-libc. 
For additional details, please refer to the  [avr-libc user's manual](https://www.nongnu.org/avr-libc/user-manual/index.html).

The platform chosen for writing and compiling the Firmware code is [VSCode](https://code.visualstudio.com/) in conjunction with the [PlatformIO](https://platformio.org/) plugin.

### Libraries

At a higher level, the firmware employs the [Arduino library](https://www.arduino.cc/reference/en/). 
Its main uses encompass the [Serial and Serial1](https://www.arduino.cc/reference/en/language/functions/communication/serial/) communication classes, along with the [delayMicroseconds()](https://www.arduino.cc/reference/en/language/functions/time/delaymicroseconds/) function.

The firmware also utilizes the [FastLED](https://fastled.io/) library, providing support for LED modules that can be optionally connected to the circuit.

### Learning resources

To delve deeper into the realms of coding and electronics:

* C++ Language Tutorials: [cplusplus.com](https://cplusplus.com/doc/tutorial/), [w3schools.com](https://www.w3schools.com/cpp/default.asp)

* [Bit math tutorial](https://docs.arduino.cc/learn/programming/bit-math)

* [Nick Gammon's electronics tutorials](http://www.gammon.com.au/forum/index.php?bbtopic_id=123)

* [ATmega32u4 datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7766-8-bit-AVR-ATmega16U4-32U4_Datasheet.pdf)

* [avr-gcc online disassembler](https://godbolt.org/)

* Book: [But How Do It Know?]( https://www.amazon.com/But-How-Know-Principles-Computers-ebook/dp/B00F25LEVC) - The Basic Principles of Computers for Everyone, by J. Clark Scott


## Firmware

The firmware code includes a documentation section at the beginning of each header file, elucidating the module's purpose. To gain a deeper understanding of how the device operates, users are encouraged to explore the code and these explanations by following the sequence of module initializations within the setup() function from rava_firmware.

Next, we illustrate the documentation of RAVA's main modules, starting with rava_firmware.

### rava_firmware

This is the main file that orchestrates the RAVA's firmware functioning. Its core 
functions are:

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
which may or may not involve sending information back. The main command is 
COMM_RNG_BYTES, which initiates the generation and transmission of random bytes.

Command identification codes are defined in rava_comm.h, and categorized into distinct 
groups, each associated with a specific source file and header. These categories 
encompass device, eeprom, pwm, rng, health, led, lamp, peripherals, and interfaces. 

### rava_comm

The comm module defines the communication protocol employed for controlling the
RAVA device. It implements a leader/follower design, wherein a leader device initiates 
communication by issuing requests that prompt the RAVA device to respond accordingly.

Since the primary task of the device is to transmit random bytes within the range 
of 0 to 255, the use of message-ending characters is impractical. Instead, the 
communication protocol relies on fixed-size messages, including information about 
the quantity of additional bytes when required. 

All exchanges start with an 8-byte message header. The first byte always holds the 
character '$' (00100100), signifying the start of the package. The second byte 
encodes the command identification code, while the subsequent bytes house the payload 
data. The payload content varies according to the specific command being executed.
Data exchange adheres to the little-endian format.

The device continuously scans its communication interfaces using the read_msg_header() 
function. When a byte matching '$' is encountered, the next 7 bytes are promptly read
resulting in the command id and the data payload. Subsequently, the task_serial_read() 
function within the main loop takes action based on the received command identifier.
Following the execution of the required task, the device may transmit information 
back using the write_msg_header() function.

Additionally, this file includes all available command identifiers within the 
RAVA_COMMAND_IDS enum. It also defines the COMM classes responsible for exchanging
information through the established serial port, which includes both the USB 
connection (class COMM_USB) and the USART interface (class COMM_SERIAL).

### rava_timers

The ATmega32u4 microcontroller features four counter/timers (0, 1, 3, and 4) as 
well as a watchdog timer. For an in-depth comprehension of their operations and 
capabilities, refer to the microcontroller's [datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7766-8-bit-AVR-ATmega16U4-32U4_Datasheet.pdf).

In summary, the entropy generation within the RAVA circuit relies on timers 0, 1, 
and 4. Timer 3 can be optionally employed to generate random bytes at predefined 
intervals, or it can allocate its functionality to another application as needed. 
The watchdog timer functions as a 60Hz clock, supporting the operations of the 
LED and LAMP modules.

Next, a more detailed description of each timer class.

**TIMER0** is employed to count digital pulses originating from the PD7 port, which 
is connected to CMP2. This operation forms the foundation for producing entropy 
within the randomness channel designated as "B".

TIMER0 is also employed the Arduino library to provide functions such as micros(), 
millis(), and delay(). The Timer0 setup is defined in the init() function of the 
wiring.c file as follows:

```
TCCR0A |= _BV(WGM01) | _BV(WGM00); // Fast PWM, TOP at 0xff
TCCR0B |= _BV(CS01) | _BV(CS00); // clk_IO / 64
TIMSK0 |= _BV(TOIE0); // Overflow Int. Enable; Occurs every 256/(16M/64)s=1.024 ms
```

To broaden the circuit's application range, this functionality remains partially 
undisturbed. For such, the timer 0 clock configuration is temporarily switched to 
an external source during the random bit generation process, only to be reverted 
to its original configuration upon task completion. 

**TIMER1** is dedicated to count digital pulses originating from the PD6 port, which 
is connected to CMP1. This operation forms the foundation for producing entropy 
within the randomness channel designated as "A".

**TIMER3** may be employed by the RNG module to produce and send bytes in a regular 
interval, or it can be exposed as a peripheral for custom applications as PWM, 
trigger output, and interrupt at a given interval -- see rava_peripherals.

The maximum interval is 4194 ms, given by 2**16/(16M/1024).

**TIMER4** is dedicated to provide the PWM signal used by the boost converter module 
which converts the 5V USB input into a higher voltage used to create the avalanche 
noise -- see rava_pwm.

It configures the PLL Postcaler Factor to run clk_USB and clk_TMR at 48MHz.

**WDT** functions as a 60Hz clock -- see rava_led and rava_lamp. 

### rava_rng

### rava_health