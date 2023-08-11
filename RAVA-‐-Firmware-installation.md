## Compiling

[VSCode](https://code.visualstudio.com/)

[PlatformIO](https://platformio.org/) plugin.

## Uploading

### Linux

`avrdude -v -c flip1 -p m32u4 -P usb -U flash:w:/path_to_the/firmware.hex`

### Windows

[Flip software](https://www.microchip.com/en-us/development-tool/flip)

* Device, Select... ATMega32u4
* Settings, Communication, USB, Open
* File, Load HEX File...
* Operations Flow -> Run

Success: Erase, Blank Check, Program, Verify green