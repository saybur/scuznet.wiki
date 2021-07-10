scuznet requires a memory card to operate. The card should be in FAT16, FAT32,
or exFAT<sup>1</sup> format. In the root of the card, there must be a
`scuznet.ini` configuration file, which includes the information needed for
the board to set itself up. An example of this configuration file is available
in the main repository, with the full description of options kept here.

## General Notes

The firmware prevents SCSI ID collisions between different devices defined in
the file, but does not attempt to prevent ID collisions against other devices.
Use caution when choosing IDs to avoid this.

If there is a configuration parsing error, the board will halt bootup and flash
a LED pattern. See [[Error Reporting]] for the meaning of those messages.

## `[scuznet]`

This section controls options that affect all parts of the board.

### `debug`

When set to _yes_, the board will generate debugging bytes on the debug USART
pin. This has no effect if the firmware was not compiled with the `-DDEBUGGING`
option. There can be a minor performance penalty with this option, and it
should generally be disabled unless needed.

### `parity`

When set to _yes_, this enables SCSI transmission parity. This is required for
some hosts, although most (all?) older Mac hosts do not need it. There is a
performance penalty with this option and it should generally be disabled unless
needed.

Note that reception parity is not currently used in the firmware.

## `[ethernet]`

This section controls the emulated Ethernet device. This section may be omitted
to disable the Ethernet device.

### `id`

Sets the SCSI ID of the emulated device.

### `driver`

Sets the type of emulation to use. The following options are available:

* _nuvo_ enables **Nuvotech Nuvolink SC** emulation.
* _dayna_ enables **DaynaPORT SCSI/Link** emulation.

### `mac`

Sets the [MAC address](https://en.wikipedia.org/wiki/MAC_address) of the
emulated device, in AA:BB:CC:DD:EE:FF notation. If omitted, the device
will use the compiled default. Most users should specify their own MAC
address to prevent possible conflicts on their network.

## `[hdd]`

Controls the hard drive emulation. This section is optional and may be omitted.
Up to four sections are supported: `[hdd1]` (aliased to `[hdd]`), `[hdd2]`,
`[hdd3]`, and `[hdd4]`, allowing up to four virtual hard drives.

For each hard drive, a single image file is used to store the data. This image
is in 'raw' format, where byte 0 corresponds to the first byte visible to the
host.

The virtual hard drives can be formatted within classic Mac OS using a variety
of era-appropriate SCSI tools. Patched versions of **HD SC Setup** are known to
work correctly.

### `id`

Sets the SCSI ID of the emulated device.

### `filename`

This sets the file on the volume that will be used as the emulated hard drive
data store. The hard drive emulation will report the size of the file as the
size of the virtual hard drive.

[Long filenames](https://en.wikipedia.org/wiki/Long_filename) are only
supported if the FatFs setting `FF_USE_LFN` was set during compilation. By
default, this only occurs on ATxmega128A3U and larger microcontrollers.

### `size`

If the file defined in `filename` does not exist, _and_ this value is set, a
new file will be created for the virtual hard drive that is this many
megabytes in size. If the file already exists this line will be ignored.

### `mode`

Sets the type of hard drive emulation used on the memory card. The options are:

* _normal_: the default option, all access to the file is done via the FAT
  filesystem. This has a performance penalty, particularly on FAT16 and FAT32
  volumes, due to the way the FAT filesystem works with larger files. The
  penalty can be reduced by using exFAT and formatting with larger cluster
  sizes, or using one of the other options.
* _fast_: during startup, the firmware will scan the file to determine if it
  is [fragmented](https://en.wikipedia.org/wiki/Design_of_the_FAT_file_system#Fragmentation).
  If the file is determined to be contiguous, the read/write mode is changed
  to bypass the FAT filesystem where possible. This will significantly
  increase random I/O performance. Most users should select this option if
  unsure.
* _forcefast_: as above, but no check for fragmentation is performed, and the
  FAT filesystem is always bypassed. **There is an increased risk of data**
  **loss with this option**. This is an expert option: only enable if you are
  certain the file is, and will remain, contiguous.

Note that all files created via the `size` option earlier will be contiguous
by default.

1: exFAT support only available on ATxmega128A3U or larger microcontrollers.
