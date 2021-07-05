This firmware is designed to be compiled with the open source avr-binutils,
avr-gcc, and avr-libc toolchain. Variations have not been well tested, but for
the most part there are no GCC-specific bits to the source and it should
build fine with other tools. If you do use a different toolchain and
encounter problems, please open an issue with details.

Before compiling, the Makefile needs to be updated to reflect:

1) The hardware revision being targeted. This firmware has been designed to
   target the ATxmega A3U series microcontrollers, but the actual board layout
   could be done in a number of different ways. The currently supported
   hardware variants are `-DHW_V01` and `-DHW_V02`, the latter of which is the
   version in the `hardware` directory.
2) The programming tool being used. @saybur uses a
   (Olimex AVR-ISP-MK2)[https://www.olimex.com/Products/AVR/Programmers/AVR-ISP-MK2/open-source-hardware],
   but that's not an endorsement and many other PDI programmers will work fine
   too.
3) The specific ATxmega A3U being targeted. Due to memory limits, the
   ATxmega64A3U has fewer features than the larger chips (long-filename and
   exFAT support are missing). However, as of this writing the great chip
   shortage of 2021 is in full-swing, and any chip in the series is a valid
   target for the firmware.

After updating the Makefile, a simple `make` then `make flash` will program the
chip. If using the "standard" DB-25 layout, there is an [[Offline Self Test]]
function available in the firmware to help check if an individual board is
correctly assembled.