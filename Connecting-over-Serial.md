🖥️ _Software prerequisites: This guide assumes a Unix-like environment like Linux or macOS. WSL on Windows might work too if it has USB access. Prior [setup of the development environment](https://github.com/grisp/grisp/wiki/Setting-Up-a-Development-Environment) is required._

🛠️ _Equipment Prerequisites: This tutorial assumes you have a **GRiSP 2 Board** and a **Micro-B USB cable** (for power)._ 

**📖 Table of content**

- [Finding the USB TTY Device](#finding-the-usb-tty-device)
  - [Linux](#linux)
    - [WSL2](#wsl2)
  - [macOS](#macos)
- [Connecting](#connecting)
  - [Alternatives](#alternatives)
    - [rlwrap (line editing capabilities)](#rlwrap-line-editing-capabilities)
    - [Serial.app (macOS)](#serialapp-macos)
    - [screen](#screen)
- [Notes](#notes)
  - [Local Echo](#local-echo)
- [Navigation](#navigation)

# Finding the USB TTY Device

The GRiSP board has two serial interfaces over its USB port:

- **Debugging and Bootloader Flashing**: The `tty USB 0` interface.
- **Boot Messages and Erlang Shell**: The `tty USB 1` interface, where you'll see boot messages and access the Erlang shell.

This `tty` interface means you interact with the device using text commands.

## Linux

When you connect your GRiSP board to a Linux computer, it appears as a device named `/dev/ttyUSB1`. This is the interface through which you can communicate with your GRiSP board from your computer.

To check where your GRiSP board is connected, you can use the `dmesg` command in your terminal immediately after plugging in the board. This command displays a log of recent system messages, including information about newly connected devices.

_Note: When you plug your GRiSP board into the computer, it shows up as `ftdi_sio ttyUSB1`.  Inside, `FTDI` chips act like translators, converting signals between `USB` (your computer's format) and `serial` (the board's format), making communication seamless._

### Configuring udev

You can add rules to have udev create the link `/dev/ttyGRISP` automatically:

```
sudo cat << EOF | sudo tee /etc/udev/rules.d/grisp.rules
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6010", ENV{ID_USB_INTERFACE_NUM}=="00", MODE="777", SYMLINK+="ttyGRISP_DBG"
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6010", ENV{ID_USB_INTERFACE_NUM}=="01", MODE="777", SYMLINK+="ttyGRISP"
EOF
```

Then to restart udev and apply the new rules:

```
sudo udevadm control --reload-rules && sudo service udev restart && sudo udevadm trigger
```

### WSL2

To connect a USB device to a Linux distribution running on WSL 2, follow this tutorial: [Connect USB devices](https://learn.microsoft.com/en-us/windows/wsl/connect-usb). Once connected, you can proceed as you would on a regular Linux system.

## macOS

On macOS you can list the USB serial devices you need like this:

```console
$ ls /dev/*usb*
/dev/cu.usbserial-010010  /dev/tty.usbserial-010010
/dev/cu.usbserial-010011  /dev/tty.usbserial-010011

```

We want the `tty` devices, and specifically the second one (the first is the debugging interface). In this example the serial number of the GRiSP board is `1001`, so the device we want is `/dev/tty.usbserial-010011`.

To find the exact device to use you can use the following command:
```
ls /dev/tty*usb*<<serial>>*1
```
Replace `<<serial>>` for the serial number of your GRiSP board.

# Connecting

This guide will walk you through connecting to your GRiSP board over serial communication using a program called [picocom](https://github.com/npat-efault/picocom).

On Debian/Ubuntu, you can install picocom by running the following command:

```console
sudo apt-get install picocom
```

On macOS users (with Homebrew), picocom can be installed with the following command:

```console
brew install picocom
```

Now that picocom is installed, we can proceed to establish the serial connection. The `/dev/example` placeholder will represent the actual path to the USB device we discovered earlier. The baud rate, which determines the speed of data transmission during communication, will be set to `115200`, a common speed for serial communication.

Once the connection is established, if you type `foo.` and press `<Enter>`, you'll observe the following interaction:

```console
$ picocom /dev/example --baud 115200 --echo
...
Terminal ready
foo. 
foo
(shell@grisp-001001)2> 
```

To detach from the picocom serial console press <kbd>Ctrl + a + x</kbd>.

| :warning: _**Caution!**_ |
|:-------------------------------|
| Don't press <kbd>Ctrl + d</kbd>, as this will shutdown the Erlang VM running on the GRiSP board! |

## Alternatives

### rlwrap (line editing capabilities)

To get line editing capabilities, you can use the readline wrap utility `rlwrap` together with picocom (or screen).

Install on Debian/Ubuntu:

```console
sudo apt-get install rlwrap
```

Install on macOS (with Homebrew).

```console
brew install rlwrap
```

You can then use it to get line editing for the serial console (including persistent history):

```console
rlwrap --always-readline picocom /dev/example ...
```

| :warning: _**Caution!**_ |
|:-------------------------------|
| You cannot use the picocom key commands anymore, you have to use <kbd>Ctrl</kbd>+<kbd>c</kbd> instead to quit. |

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

# Navigation

📚 You can find an index of all our tutorials, guides, and documentation on the [[front page of the wiki|Home]].

🚀 If you have any questions or encounter issues, you can either open an issue [here](https://github.com/grisp/grisp/issues) on GitHub, post on the [GRISP forum](https://erlangforums.com/c/grisp-forum/67),or join the Erlang Slack workspace and start a conversation in the [GRISP channel](https://app.slack.com/huddle/T055DJ9UH/C8DSPE9AP). There, you'll find a community of users and developers ready to assist you with any queries or problems you may have.

⚠️ If you're following the [[GRiSP 2 Hardware Quickstart]] tutorial, return to continue there and do not proceed to the next section.

| ⬅️ Previous | 🏠 Home | Next ➡️        |
| -------- | ---- | ------------ |
| - | [[Home\|Home]] | [[Connecting over WiFI and Ethernet]]|
