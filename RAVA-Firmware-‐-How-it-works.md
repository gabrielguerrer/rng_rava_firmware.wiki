## Preliminaries

### Foundation

The RAVA's firmware is developed in C++ language thanks to the [Free Software toolchain for the Atmel AVR microcontrollers](https://www.nongnu.org/avr-libc/) including avr-binutils, avr-gcc, and avr-libc. 
For additional details, please refer to the  [avr-libc user's manual](https://www.nongnu.org/avr-libc/user-manual/index.html).

The platform chosen for writing and compiling the Firmware code is [VSCode](https://code.visualstudio.com/) in conjunction with the [PlatformIO](https://platformio.org/) plugin.

### Libraries

At a higher level, the firmware employs the [Arduino library](https://www.arduino.cc/reference/en/). 
Its main uses encompass the [Serial and Serial1](https://www.arduino.cc/reference/en/language/functions/communication/serial/) communication classes, along with the [delayMicroseconds()](https://www.arduino.cc/reference/en/language/functions/time/delaymicroseconds/) function. 
For the ATmegaA32u4 microcontroller, the Serial class establishes a CDC communication protocol with the computer host. Both Linux and Windows come equipped with generic drivers for CDC, not requiring any specific driver software.

The firmware also utilizes the [FastLED](https://fastled.io/) library, providing support for LED modules that can be optionally connected to the circuit.

### Learning resources

To delve deeper into the realms of coding and electronics:

* C++ Language Tutorials: [cplusplus.com](https://cplusplus.com/doc/tutorial/), [w3schools.com](https://www.w3schools.com/cpp/default.asp)

* [avr-gcc online disassembler](https://godbolt.org/)

* [ATmega32u4 datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7766-8-bit-AVR-ATmega16U4-32U4_Datasheet.pdf)

* [Nick Gammon's electronics tutorials](http://www.gammon.com.au/forum/index.php?bbtopic_id=123)

* [Bit math tutorial](https://docs.arduino.cc/learn/programming/bit-math)

* Book: [But How Do It Know?]( https://www.amazon.com/But-How-Know-Principles-Computers-ebook/dp/B00F25LEVC) - The Basic Principles of Computers for Everyone, by J. Clark Scott

* USB Resources
  * [Microchip: How USB Works](https://microchipdeveloper.com/xwiki/bin/view/applications/usb/how-it-works/)
  * [Usb.org: Defined Class Codes](https://www.usb.org/defined-class-codes)
  * [Microsoft: USB serial driver (Usbser.sys)](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/usb-driver-installation-based-on-compatible-ids)
  * [Linux ACM driver v0.16](https://www.kernel.org/doc/html/v5.3/usb/acm.html)

## Firmware

The firmware code includes a documentation section at the beginning of each header file, elucidating the module's purpose. To gain a deeper understanding of how the device operates, users are encouraged to explore the code and these explanations by following the sequence of module initializations within the setup() function from rava_firmware.cpp.

Next, we display the documentation of RAVA's core modules related to entropy generation.

### rava_firmware

This is the main file that orchestrates the RAVA's firmware functioning. Its
core functions are:

1. Setup: At the outset, the code initializes instances of various components in
accordance with the preprocessor variables specified in rava_config.h. Each
component class proceeds through its initialization routines to configure the
microcontroller (MCU) for its intended functionality. Some classes retrieve
their configuration parameters from the device's EEPROM memory.

2. Health Startup Tests: Following initialization, startup tests are conducted
to assess the randomness quality. In the event of a test failure, the code
enters a loop, invoking task_health_startup_failed() to report the problem.
During this state, entropy generation is suspended until the health-related
issues are resolved.

3. Command Processing: Assuming the startup tests succeed, the code enters a
loop within task_serial_read(). This function monitors the serial interface for
incoming commands from a leader device. Each received command initiates a
specific action, which may or may not involve sending information back.

Command identification codes are defined in rava_comm.h, and categorized into
distinct groups, each associated with a specific source file and header. These
categories encompass device, eeprom, pwm, rng, health, led, lamp, peripherals,
and interfaces.

### rava_comm

The comm module defines the serial protocol utilized to control the RAVA device
through the CDC driver established by Arduino's Serial class. It implements a
leader/follower design, wherein a leader device initiates communication by 
issuing requests that prompt the RAVA device to respond accordingly.

Since the primary task of the device is to transmit random bytes within the
range of 0 to 255, the use of message-ending characters is impractical. Instead,
the communication protocol relies on fixed-size messages, including information
about the quantity of additional bytes when required.

All exchanges start with an 8-byte message. The first byte holds the character
'$' (00100100), signifying the message start. The second byte encodes the
command's identification code, while the subsequent bytes house the command's
specific data. It's important to note that data transmission follows the
little-endian format.

The device continuously scans its communication interfaces using the
read_msg_header() function. When a byte matching '$' is encountered, the next 7
bytes are promptly read resulting in the command id and the data payload.
Subsequently, the task_serial_read() function within the main loop takes action
based on the received command identifier. Following the execution of the
required task, the device may transmit information back using the
write_msg_header() function.

Additionally, this file includes all available command identifiers within the
RAVA_COMMAND_IDS enum. It also defines the COMM classes responsible for
exchanginginformation through the established serial port, which includes both
the USB connection (class COMM_USB) and the USART interface (class COMM_SERIAL).

### rava_timers

The ATmega32u4 microcontroller features four counter/timers (0, 1, 3, and 4) and
a watchdog timer. The entropy generation within the RAVA circuit relies on
timers 0 and 1 for pulse counting and on timer 4 for the PWM boost signal.
Timer 3 can be optionally employed to generate random bytes at predefined
intervals or allocating its functionality to another application related to
rava_peripherals. Timer3 is used also as the clock for the LAMP module. The 
watchdog timer functions as a 60Hz clock, supporting the operations of the LED 
module.

Next, a more detailed description of each timer class.

**TIMER0** is employed to count digital pulses originating from the PD7 port
connected to CMP2. This operation constitutes the foundation for generating
entropy within the randomness channel designated as "B".

TIMER0 is also employed the Arduino library to provide functions such as
micros(), millis(), and delay(). The Timer0 setup is defined in the init()
function of the wiring.c file as follows:

```
TCCR0A |= _BV(WGM01) | _BV(WGM00); // Fast PWM, TOP at 0xff
TCCR0B |= _BV(CS01) | _BV(CS00); // clk_IO / 64
TIMSK0 |= _BV(TOIE0); // Overflow Int. Enable; Occurs every 256/(16M/64)s=1.024 ms
```

To broaden the circuit's application range, this functionality remains partially
undisturbed: During the random bit generation process, the timer 0 clock
configuration is temporarily switched to an external source, being reverted to
its original configuration upon task completion.

**TIMER1** dedicated to count digital pulses originating from the PD6 port
connected to CMP1. This operation constitutes the foundation for generating
entropy within the randomness channel designated as "A".

Interrupt and PWM functionalities are available for alternate use alongside
randomness generation.

**TIMER3** can be utilized by the RNG module to trigger the generation and
transmission of random bytes at regular intervals, with a maximum interval of
4194 ms, determined by 2**16/(16M/1024).

Additionaly, it serves as a chronometer and can raise interrupts at specified
intervals. It is also employed by peripherals for custom applications on
specific ports, including PWM, trigger output, and sound generation -- refer to
rava_peripherals for further details.

**TIMER4** is dedicated to provide the PWM signal used by the boost converter module
which converts the 5V USB input into a higher voltage used to create the
avalanche noise -- see rava_pwm_boost for more details.

It configures the PLL Postcaler Factor to run clk_USB and clk_TMR at 48MHz.

**WDT** functions as a 60Hz clock -- see rava_led for more details. 

### rava_pwm_boost

The PWM BOOST module configures Timer4 to produce the PWM signal on port B6 fed
to the Boost converter, the electronic module responsible for increasing the
USB 5V input into a higher voltage applied to the noise sources.

The PWM configuration accepts two parameters: the PWM frequency and the PWM duty
cycle (ranging from 0 to 255). During initialization, these values are loaded
from EEPROM memory, but it is also possible to reconfigure them during runtime
without affecting the EEPROM values.

### rava_rng

The RNG module coordinates pulse count measurements in the differential channels
outputs (V_CMP1 and V_CMP2) to generate and transmit random bits, bytes,
integers and floats. Randomness is generated concurrently across both randomness
cores.

The RNG configuration uses the sampling interval parameter. During
initialization, the value is loaded from EEPROM memory, but it is also possible
to reconfigure it during runtime without affecting the EEPROM values.

A single pulse count measurement proceeds in read_pulse_count() as:

```
// Reset counters  
timer1->reset_counter();
timer0->reset_counter();

// Wait for the sampling interval
delayMicroseconds(_sampling_interval_us);

// Measure counters
*rng_a = timer1->read_counter();
*rng_b = timer0->read_counter();
```

Where the variables rnd_a and rnd_b are assigned the pulse count measurements
obtained from the differential channels V_CMP1 and V_CMP2, respectively. The
single bit assignment in read_bit() then proceeds by:

```
// Bit value derives from count parity
*rnd_a = rnd_a & 1;
*rnd_b = rnd_b & 1;
```

This performs an AND bitwise operation to verify whether the least significant
bit of the pulse count is set to 1, indicating an odd number. Consequently, the
variables rnd_a and rnd_b are assigned values of 1 or 0 based on pulse counts'
parity.

The generation of a single byte in the read_byte() function is achieved by
repeating the previous operations eight times and setting a 1 bit in the
resultant byte if the pulse count is odd:

```
// Clear output bytes
*rnd_byte_a = 0;
*rnd_byte_b = 0;

// Bits loop
for (uint8_t i = 0; i < 8; i++)
  {
  ... // Pulse count measurements: rnd_a, rnd_b

  // If odd, enable the corresponding bit in the byte output
  if (rnd_a & 1)
    *rnd_byte_a |= 1 << i;
  if (rnd_b & 1)
    *rnd_byte_b |= 1 << i;
  }

// Health monitoring
rnd_health_continuous->run_tests(rnd_byte_a, rnd_byte_b);
```

Upon the completion of random bytes rnd_byte_a and rnd_byte_b, they are input
into the continuous test implemented in the rava_health module, which continuously
monitors the entropy quality.

The function responsible for coordinating the generation and transmission of N
random bytes is send_bytes(). Although not essential due to the inherent output
quality, it provides the option to include a post-processing step with the
following algorithms:
- Von Neumann
- XOR
- XOR a la Dichtl (Dichtl, Markus. "Bad and good ways of post-processing biased
  physical random numbers." Fast Software Encryption: 14th International Workshop,
  FSE 2007, Luxembourg, Luxembourg, March 26-28, 2007, Revised Selected Papers 14.
  Springer Berlin Heidelberg, 2007.)

The RNG module includes the start_bytes_stream() function, which utilizes Timer3
to trigger the generation and transmission of a specific number of random bytes
at regular intervals. If the interval is set to 0, the RNG is dedicated to
producing randomness at its maximum throughput.

Summarizing, the RNG class provides methods for generating and transmitting:
- Pulse counts -- send_pulse_counts()
- Single bits -- send_bits()
- Random Bytes -- send_bytes()
- Random bytes at regular intervals -- start_bytes_stream()
- Random integers in the [0, int_max) interval -- send_int8s() and send_int16s()
- Random floats in the [0, 1) interval -- send_floats()

Its important to note that all read_ and gen_ functions used for producing
randomness must be preceded by read_initialize() and followed by
read_finalize(). This process is automatically handled by all send_ functions.

### rava_health

The health module implements entropy monitoring tests that adhere to the NIST
requirements outlined in the "Recommendation for the Entropy Sources" document
(M. Sonmez, E. Barker, J. Kelsey, K. McKay, M. Baish, and M. Boyle, "Sp800-90b:
Recommendation for the entropy sources used for random bit generation", National
Institute of Standards & Technology (NIST), 2018).

Upon powering up the circuit, startup tests are executed by the HEALTH_STARTUP
class to assess the proper functioning of the noise sources. If the initial
tests are successful, the circuit becomes ready to receive commands and generate
random bytes; otherwise, it communicates the failure and rejects randomness
generation commands while in the task_health_startup_failed() loop.

The startup tests evaluate the probability distributions of the 2-valued bits,
the 256-valued bytes, and the average pulse count numbers. The bit and bias
threshold values are chosen to correspond to a probability of 0.001% of
occurring by chance.

In addition, continuous tests are conducted by the HEALTH_CONTINUOUS class for
every generated byte while the noise source is operational. The firmware
implements two NIST recommended tests: repetition count and adaptive proportion.
The first detects catastrophic failures that may cause the noise source to
become "stuck" on a single output value for a long period. The second detects a
loss of entropy that might occur due to some physical failure or external
factors affecting the noise source. The threshold values for both tests are
selected to match a probability of 2^-20 of occurring by chance.

Continuous tests' errors do not disable the randomness generation. Instead,
users can request error information using the send_errors() function, enabling
them to take appropriate actions based on the failure rate.