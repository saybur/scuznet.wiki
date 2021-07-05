scuznet requires a memory card to operate. The card should be in FAT16, FAT32,
or exFAT<sup>1</sup> format. On the card, there must be a `scuznet.ini` configuration
file, which includes all the information needed for the board to set itself up.
An example of this configuration file is available in the main repository.

The virtual hard drives can be formatted within classic Mac OS using a variety
of era-appropriate SCSI tools. Patched versions of **HD SC Setup** are known to
work correctly.

1: exFAT support only available on ATxmega128A3U or larger microcontrollers.