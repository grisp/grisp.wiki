The GRiSP board exposes two serial interfaces over its USB port. The first is for debugging and flashing the bootloader. The second is where you will have bootmessages and finally a functional Erlang shell.

# Finding the USB TTY Device

## Linux

On most distributions the device we want to connect is `/dev/ttyUSB1`. You can verify where the two FTDI USB Serial USB Device converters ended up by running `dmesg` after connecting your GRiSP board.

## macOS

On macOS you can list the USB serial devices like this:

```console
$ ls /dev/*usb*
/dev/cu.usbserial-010010  /dev/tty.usbserial-010010
/dev/cu.usbserial-010011  /dev/tty.usbserial-010011

```

We want the TTY devices, and specifically the second one (the first is the debugging interface). In this example the serial number of the GRiSP board is `1001`, and the device we want is `/dev/tty.usbserial-010011`.

To find the exact device to use you can use the following command:
```
ls /dev/tty*usb*<serial>*1
```
where `<serial>` is the serial number of your GRiSP board.

# Connecting

This guide will use `/dev/example` as a placeholder for the actual full path to the device discovered above. The correct baud rate to use is `115200`.

The suggested way to connect over serial is to use [picocom](https://github.com/npat-efault/picocom).

Install on Debian/Ubuntu:
```
sudo apt-get install picocom
```

Install on macOS (with Homebrew).
```
brew install picocom
```

Connect to the correct USB device using the following command:

```
picocom /dev/example --baud 115200 --echo
```

Example typing `foo.<enter>bar.<enter>` after booting and connecting:

```console
$ picocom /dev/example --baud 115200 --echo
...
Terminal ready
foo.
foo.
foo
(shell@grisp-001001)2> bar.
bar.
bar
(shell@grisp-001001)3>
```

To detach from the picocom serial console press <kbd>Ctrl</kbd>+<kbd>a</kbd>,<kbd>Ctrl</kbd>+<kbd>x</kbd>.

| :warning: _**Caution!**_ |
|:-------------------------------|
| Don't press <kbd>Ctrl</kbd>+<kbd>d</kbd>, as this will shutdown the Erlang VM running on the GRiSP board! |

## Alternatives

### rlwrap

To get line editing capabilities, you can use the readline wrap utility `rlwrap` together with picocom (or screen).

Install on Debian/Ubuntu:
```
sudo apt-get install rlwrap
```

Install on macOS (with Homebrew).
```
brew install rlwrap
```

You can then use it to get line editing for the serial console (including persistent history):

```
rlwrap --always-readline picocom /dev/example ...
```

The drawback is that you cannot use the picocom key commands anymore and have to use <kbd>Ctrl</kbd>+<kbd>c</kbd> instead to quit.

### Serial.app (macOS)

While `picocom` or `screen` are quite handy because they literally run everywhere, a nice commercial alternative on macOS is [Serial.app](https://www.decisivetactics.com/products/serial/).

It has an option for buffered line editing making interacting with the Erlang shell much more pleasant (_Terminal_ → _Settings..._ → _Emulation_ → _Send mode_ → _Line Buffered_).

### screen

Screen has several problems compared to `picocom` or other tools. It doesn't reset the serial port correctly (meaning it is hard or impossible to reconnect to the console unless you unplug the device) and is not easy to configure with local echo. It is however installed by default.

| :information_source: _**Note**_ |
|:-------------------------------|
| Some distributions require you to run `screen` with `sudo`. Some distributions require users to be in the `dialaut` system group. |

To connect, use the command:

```
$ screen /dev/example 115200
```

To exit from the screen serial connection, press <kbd>Ctrl</kbd>+<kbd>a</kbd>,<kbd>d</kbd>. _Do not press <kbd>Ctrl</kbd>+<kbd>d</kbd> as that will shut down the Erlang VM running on GRiSP._

# Notes

## Local Echo

There is still a bug which prevents typed text from appearing in the Erlang shell until you press enter. We are moving towards the termios driver from FreeBSD instead of the RTEMS built in one which will have no such issue.

If you use line editing (either with [`rlwrap`](#rlwrap) or [Serial](#serialapp-macos)) this won't be a problem. Alternatively, you can enable local echo. For `picocom` you can enable local echo with the `--echo` flag which helps a lot until the bug is fixed. Serial has a `Echo typed characters` option in its Terminal Settings (_Terminal_ → _Settings..._ → _Terminal Settings_). Alternatively you can use `rlwrap` to get line editing mode.

Using `screen` at the moment you will have to work "blind" when tying characters or [connect over the network](https://github.com/grisp/grisp/wiki/Wireless-Remote-Erlang-Shell).  Having an Editor buffer ready from where Erlang command-lines can be cut  and pasted is also handy.

# Next Step

Continue with the guide [[Connecting over WiFI and Ethernet]].
