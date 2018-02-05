Welcome to the PIC18-bootloader wiki!

This project is a bootloader for the Microchip PIC18 devices that allows users to download code into the MCU via the UART interface.

The code is written in assembly and compiled with the Microchip's MPASM assembler.
The source code from this repo is configured specifically for the PIC18F25K22 device, but with minor modifications it can be adapted to other PIC18 devices.

# Bootloader and user code in flash memory

[[https://github.com/spanceac/PIC18-bootloader/blob/master/images/memory.png]]

[[https://github.com/spanceac/PIC18-bootloader/blob/master/images/code_flow.png|thumb]]