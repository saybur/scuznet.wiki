# Toolbox API

scuznet has limited support for the toolbox API commands originally developed for use with the BlueSCSI project. As of July 2024, only the file download feature is included.

To download files from the memory card onto your Mac, create a folder called `shared` in the base of the memory card. Copy files onto the card from a modern computer. You can use a tool like [scuzEMU](https://github.com/saybur/scuzEMU) to access the files from your Mac.

The firmware must be built with -DUSE_TOOLBOX set to include these features.
