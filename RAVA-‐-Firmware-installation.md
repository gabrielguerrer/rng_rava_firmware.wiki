## Compiling

The RAVA's firmware is developed and compiled using Visual Studio Code ([VSCode](https://code.visualstudio.com/)) in conjunction with the [PlatformIO](https://platformio.org/) plugin.
* Instructions to [install VS Code](https://code.visualstudio.com/docs/setup/setup-overview) in different OS
* Instructions to [install PlatformIO](https://platformio.org/install/ide?install=vscode)

To compile the RAVA's firmware
* Download the intended version from this repository
* Launch VS Code and navigate to File -> Open Folder. Select the directory corresponding to the RAVA firmware
* A PlatformIO icon should appear in the left-hand toolbar of VS Code
* Click on the PlatformIO icon and choose the "Build" option
* If compiling for the first time, PlatformIO will download the required dependencies

Upon successful completion, the compilation generates the `firmware.hex` file, found within the `.pio/build/micro/` directory situated within the RAVA firmware's main folder.

## Uploading

The RAVA's device bootloader code must be initiated to enable a firmware update via the USB port.
The bootloader is evoked upon a hardware reset, which involves delivering a 0V pulse to the RST port. 
A simple method to achieve this is by utilizing a metallic tool to establish a momentary connection between the GND and RST pins on a powered device.
If successful, the bootloader initialization results in the operational system detecting a new device named "ATm32U4DFU".

Then, it is possible to upload the firmware using the VS Code and the PlatformIO plugin.
For such, click on the PlatformIO icon and choose the "Upload" option.

Alternatively, users can download the pre-compiled `firmware.hex` code from this repository and manually upload it to their device.  
Instructions for different operating systems are outlined below. They all assume a RAVA device connected to the USB port running the bootloader code.

### Linux and MacOs

To upload the firmware, we rely on [AVRDUDE](https://github.com/avrdudes/avrdude/), an open-source software designed to manipulate on-chip memories.  
* On a Debian based Linux OS, AVRDUDE can be installed with `sudo apt install avrdude`
* On MacOs first [install Homebrew](https://brew.sh/). Then, install AVRDUDE with `brew install avrdude`

The AVRDUDE command to upload the firmware to a RAVA device connected to the USB port is  
`avrdude -v -c flip1 -p m32u4 -P usb -U flash:w:/path_to_the/firmware.hex`

### Windows

Since I haven't managed uploading the

[Flip software](https://www.microchip.com/en-us/development-tool/flip)

* Device, Select... ATMega32u4
* Settings, Communication, USB, Open
* File, Load HEX File...
* Operations Flow -> Run

Success: Erase, Blank Check, Program, Verify green