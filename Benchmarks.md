To help keep track of improvements (or regressions) in performance, this page has information about testing of the hard drive and Ethernet emulation. If you have your own results to contribute, please post in the project thread over at [68KMLA](https://68kmla.org).

## Hard Drive Emulation

| Date       | System   | OS    | Method                                     | Result                           | Source          | Notes  |
| ---------- | -------- | ----- | ------------------------------------------ | -------------------------------- | --------------- | ------ |
| 2021-07-01 | IIci     | 7.5.3 | AppleTalk, via stopwatch                   | ~1300KB/s read, ~850KB/s write   | @saybur         | 1      |

1. mode=fast, Kingston SDCS/16GB microSDHC (might be SDXC)

## Nuvolink Emulation

| Date       | System   | OS    | Method                                     | Result                           | Source          | Notes  |
| ---------- | -------- | ----- | ------------------------------------------ | -------------------------------- | --------------- | ------ |
| 2021-07-05 | IIci     | 7.5.3 | AppleTalk, via stopwatch                   | ~165KB/s down, ~125KB/s up       | @saybur         |        |
| 2021-07-05 | SE FDHD  | 6.0.8 | AppleTalk, via stopwatch                   | ~8KB/s down                      | @saybur         |        |

## DaynaPort Emulation

| Date       | System   | OS    | Method                                     | Result                           | Source          | Notes  |
| ---------- | -------- | ----- | ------------------------------------------ | -------------------------------- | --------------- | ------ |
| 2021-07-05 | IIci     | 7.5.3 | AppleTalk, via stopwatch                   | ~2.5KB/s down                    | @saybur         | 1      |
| 2021-07-05 | SE FDHD  | 6.0.8 | AppleTalk, via stopwatch                   | ~2.5KB/s down                    | @saybur         | 1      | 

1. Wireshark showed nothing abnormal in the communications: usual request/release, just with ~2 seconds in between.