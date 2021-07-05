# Offline Self-Test Routine

_Important note: this applies only to the pending changes in the 'netdev'_
_branch. If using the base 'master' branch, see README.md in the 'testing'_
_subdirectory for information. This notice will be removed when 'netdev' is_
_merged._

To diagnose assembly issues, the firmware contains a self-testing routine,
which can be activated by setting `selftest=yes` under the `[scuznet]` section
of the `scuznet.ini` configuration file. This boots the firmware into a routine
that checks if connections from the microcontroller. Not every assembly issue
can be detected this way, but it can help check if certain pins are bridged or
if a chip is misbehaving.

**Very important note: before setting `selftest=yes`, ensure the device is**
**disconnected from the bus.** The self-test will drive pins arbitrarily,
which may cause issues with connected devices. Instead, you need to connect a
special test dongle to the SCSI connector:

## Test Dongle

Several control signals on the board do not have an associated line driver. For
testing, the following cross-connections from the control lines to the data
lines are needed. This could be done with jumper wires, but it would likely be
easier to construct a specially-made DB25 male jack to allow easy re-use. The
following connections should be made.

![Wiring for the test device.](https://raw.githubusercontent.com/saybur/scuznet/master/testing/dongle.svg)

## Error Reports

On startup, the board always attempts to read the `scuznet.ini` file. After
`selftest=yes` is detected, the board will rapidly pulse the LED for five
seconds prior to invoking the tests. If there isn't any rapid light pulsing,
and instead there is an immediate flash code, refer to the standard error table
for information about diagnosis.

If all tests pass, the board will slow-pulse the status LED.

If a self-test error condition is detected, the LED will flash a number of long
pulses, then a number of short pulses, then an optional set of long pulses.
_These are not the same as the standard error codes._ Look up the respective
pulses in the list below to see what the codes mean.

* 1-x-0: TDB(x-1) is registering '1' when not being driven (external pull-down 
  not working).
* 2-x-y: TDB(x-1) is causing TDB(y-1) to change unexpectedly.
* 3-x-y: TDB(x-1) is causing RDB(y-1) to change unexpectedly.
* 4-x-1: the 'x' control line is registering assertion while released.
* 4-x-2: the 'x' control line is not registering assertion while driven.
* 5-x-y: control line 'x' is causing control line 'y' to change unexpectedly.
* 6-1-0: Ethernet controller read register attempt failed.
* 6-2-0: Ethernet controller write register attempt failed.
* 6-3-0: Ethernet controller PHY read register attempt failed.

A test of the memory card is done implicitly: if `scuznet.ini` is read
successfully, the connection to the memory card is probably fine.

The control line flash codes are as follows:

* ACK: 1
* SEL: 2
* ATN: 3
* RST: 4
* C/D: 5
* I/O: 6
* MSG: 7
* REQ: 8
* BSY: 9
* DBP: 10