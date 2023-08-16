## Compiling

The RAVA's firmware is developed and compiled using Visual Studio Code ([VSCode](https://code.visualstudio.com/)) in conjunction with the [PlatformIO](https://platformio.org/) plugin.

Instructions to [install VS Code](https://code.visualstudio.com/docs/setup/setup-overview) in different OS.

Instructions to [install PlatformIO](https://platformio.org/install/ide?install=vscode)
* In Linux, python3-venv is required. Install it with `sudo apt install python3-venv`


To compile the RAVA's firmware
* Download the intended version from this repository
* Launch VS Code and navigate to File -> Open Folder. Select the directory corresponding to the RAVA firmware
* If opening the project for the first time, PlatformIO will download the required dependencies
* Click on the PlatformIO icon in the left-hand toolbar of VS Code and choose the "Build" option


Upon successful completion, the compilation generates a `firmware.hex` file, found within the `.pio/build/micro/` directory situated within the RAVA firmware's main folder.

## Uploading

The RAVA's device bootloader code must be initiated to enable a firmware update via the USB port.
The bootloader is evoked upon a hardware reset, which involves delivering a 0V pulse to the RST port. 
A simple method to achieve this is by utilizing a metallic tool to establish a momentary connection between the GND and RST pins on a powered device.
If successful, the bootloader initialization results in the operational system detecting a new device named "ATm32U4DFU".

Then, it is possible to upload the firmware using VS Code and the PlatformIO plugin.
After opening the firmware's folder, click on the PlatformIO icon and choose the "Upload" option.

Alternatively, users can download the pre-compiled `firmware.hex` code from this repository and manually upload it to their device.  
Instructions for different operating systems are outlined below. They all assume a RAVA device connected to the USB port running the bootloader code.

### Linux and MacOs

To upload the firmware, we rely on [AVRDUDE](https://github.com/avrdudes/avrdude/), an open-source software designed to manipulate on-chip memories.  
* On a Debian based Linux OS, AVRDUDE can be installed with `sudo apt install avrdude`  
Depending on your distribution, you may need to grant permission to utilize the USB port. For instance, in Ubuntu, this can be accomplished by including your user in the dialout group with `sudo usermod -a -G dialout $USER`
* On a MacOs, start by installing the package management system [Homebrew](https://brew.sh/), which also installs the Xcode command line tools (xcode-select)  
Then, get AVRDUDE with `brew install avrdude`



The AVRDUDE command to upload the firmware to a RAVA device connected to the USB port is  
`avrdude -v -c flip1 -p m32u4 -P usb -U flash:w:/path_to_the/firmware.hex`

### Windows

Despite multiple attempts, I haven't managed using AVRDUDE to upload the RAVA's firmware on Windows. If you know how to, please let me know.

An alternative approach is to use Microchip's [Flip software](https://www.microchip.com/en-us/development-tool/flip) and its Java GUI interface. Download FLIP (with JRE included if you don't have the Java runtime yet), and once running proceed as follows

* Click on Device -> Select and choose ATMega32u4
* Navigate to Settings -> Communication -> USB. In the new window, click on the Open button
* Click on File -> Load HEX File and choose the firmware.hex file to be uploaded
* Operations Flow -> Run

A successful upload is indicated by the appearance of green circles next to the Erase, Blank Check, Program, and Verify labels.