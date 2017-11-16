The GRiSP board exposes two serial interfaces over its USB port. The first is for debugging and flashing the bootloader. The second is where you will have bootmessages and finally a functional Erlang shell.

# Linux

On most distributions the device we want to connect is `/dev/ttyUSB1`. You can verify where the two FTDI USB Serial USB Device converters ended up by running `dmesg` after connecting your GRiSP board.

To finally connect:
```
$ screen /dev/ttyUSB1 115200
```

115200 is the baudrate we need to use.

Some distributions require you to run `screen` with `sudo`. Some distributions require users to be in the `dialaut` system group.