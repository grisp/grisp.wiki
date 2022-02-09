_(This guide assumes a Unix-like environment like Linux or macOS, WSL on Windows might work too if it has sufficient USB access)._

# Boot Loader and Software

GRiSP 2 ships with a boot loader (Barebox) and an Erlang demo application on the built-in eMMC storage. If you connect an SD card, the default boot loader will try to boot from that instead (if there is anything bootable on it), otherwise it will boot from eMMC.

# Guide

## Power On

Make sure you don't have an SD card inserted to boot the demo from eMMC. Start by connecting your GRiSP 2 board via a Micro-B USB cable to your computer. The board should power on with the following LED sequence:

1. Red: this means the boot loader is running
2. Green: Erlang VM has started and is loading
3. Blue: The GRiSP demo application has started
   1. The second LED flashes red for 5 seconds
   2. The second LED flashes random rainbow colors forever

## Connect

To connect to the Erlang node running on your board, we recommend you use `picocom`. See [this guide](https://github.com/grisp/grisp/wiki/Connecting-over-Serial#finding-the-usb-tty-device) for how to install and find out which USB device to use.

In this guide we are using `/dev/example` as a placeholder device. Keystrokes are represented in brackets (e.g. `<enter>`).

Once you have connected to the GRiSP board serial console, you should press the reset button to see the full boot log. First we see the boot loader output, until the Erlang VM is started at first line starting with `[ERL] ...`. Once it has finished booting you will see an Erlang shell prompt with the node name `shell@grispXXXXXX` (where `XXXXXX` is the serial number of your GRiSP board).

```console
$ picocom /dev/example --baud 115200 --echo
<reset is pressed>

barebox 2019.01.0-bsp-yocto-i.mx6ul-pd19.1.1 #10 Thu Dec 16 05:23:35 PST 2021


Board: PHYTEC phyCORE-i.MX6 Ultra Light SOM with eMMC
detected i.MX6 ULL revision 1.1
...
[ERL] Initializing
...
[ERL] Starting BEAM
uhub0: 1 port with 1 removable, self powered
uhub1: 1 port with 1 removable, self powered
warning: no interfaces have a carrier
ugen1.2: <Realtek 802.11n NIC> at usbus1
rtwn0: <Realtek 802.11n NIC, class 0/0, rev 2.00/0.00, addr 2> on usbus1
rtwn0: MAC/BB RTL8188EU, RF 6052 1T1R
Eshell V11.2.2.9  (abort with ^G)
(shell@grisp-001001)1>
```

## Things to Try

Once you have a working Erlang prompt, you can try some commands:

```erl
(shell@grisp001001)1> grisp_led:color(1, yellow). % Set the first LED's color to yellow
ok
(shell@grisp-001001)1> JMP1 = grisp_gpio:open(jumper_1, #{mode => input}). 
#Ref<0.1624234208.2812936193.181624>
(shell@grisp-001001)2> grisp_gpio:get(JMP1). 
0
% Then flip jumper 1 on the board
(shell@grisp-001001)3> grisp_gpio:get(JMP1). 
1
```

# Next Steps

The suggested next step is to do the tutorials here on the wiki. Start by learning how to [[set up a development environment|Setting Up a Development Environment]].

An index of all our tutorials, guides and documentation can be found on the [[front page of the wiki|Home]].
