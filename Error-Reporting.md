If a critical runtime error occurs, the device will show a series of long LED
flashes, followed by an optional number of short LED flashes. Consult the
following table to determine what the issue is.

| Long # | Short # | Issue                                                   |
| ------ | ------- | ------------------------------------------------------- |
| 1-4    | FatFs   | Error working with hard drive image.                    |
| 5      | FatFs   | Can't open or read the `scuznet.ini` file.              |
| 6      | 0       | General error in the INI parser.                        |
| 6      | 1-255   | Error in the INI file @ line equal to short flashes.    |
| 7      | 0       | Device experienced a power brown-out.                   |
| 8      | 0       | Unable to open the memory card.                         |

When a hard drive image cannot be accessed, the long flashes will indicate what
configuration item is causing the issue, where 1 is for `[hdd1]`, 2 for
`[hdd2]`, etc.

For the `FatFs` items above, the number of short flashes is the underlying
**FatFs** fault code ID. Common issues include:

| ID  | FatFs Code      | Issue                                              |
| --- | --------------- | -------------------------------------------------- |
| 1   | FR_DISK_ERR     | A low-level problem with the memory card.          |
| 3   | FR_NOT_READY    | The memory card was not ready for the operation.   |
| 5   | FR_NO_FILE      | The specified file does not exist.                 |
| 6   | FR_INVALID_NAME | The specified file name was invalid.               |
| 7   | FR_DENIED       | Insufficient space for 'size=X' command.           |

Refer to `lib/ff/ff.h` for a full listing.

Additionally, there is a debugging interface that receives raw bytes output by
the firmware. This is intended mainly for development work, but can be accessed
as follows:

1) Connect the RX pin of a suitable UART-to-USB adapter to the debugging pin.
2) Connect the ground pin of the UART-to-USB adapter to a common ground with
   the board.
3) Open a serial terminal and connect to the adapter, configured for 500kbaud,
   8-N-1 communication, with no flow control, in receive-only mode.

Refer to `debug.h` for a list of symbols.