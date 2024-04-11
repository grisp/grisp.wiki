_(This guide assumes a Unix-like environment like Linux or macOS, WSL on Windows might work too if it has sufficient USB access)._

![Close-up of GRiSP 2 board](https://www.grisp.org//images/GRiSP2.jpg)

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

## Connect over Serial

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

## Remote Shell

The best way to interact with an Erlang VM running on a GRiSP board is via an Erlang remote shell. Remote shells uses Erlang distribution to connect to another node over the network and present its shell as if it were a local shell.

To try distributed Erlang with the GRiSP demo image, you need Ethernet access to a network that has a working DHCP configuration (so that the GRiSP board can receive an IP address). The computer you use for this guide needs to be connected to this network too.

**The Erlang version shipped on the first batch of GRiSP2 boards is OTP-23, which means there are now versions >= OTP-26 which are no longer compatible.**. Make sure you are ideally running OTP-23 on your computer to connect to the built in application.  Once you run your own software that's no longer necessary.

Once the GRiSP board is plugged in to Ethernet you should see the following messages printed (either when plugging the cable in, or at boot if the cable is already plugged in by then):

```
...
info: ffec0: link state changed to UP
...
err: ffec0: ipv4_addroute: File exists
err: ffec0: ipv4_addroute: File exists
...
```

They might arrive out-of-order or sandwiched in-between the normal Erlang output (the errors come from the FreeBSD network stack and can be safely ignored).

To confirm you have an IP address, use the `inet` module:

```erl
(shell@grisp-001001)4> inet:getifaddrs().
{ok,[{"ffec0",
      [{flags,[up,broadcast,running,multicast]},
       {addr,{65152,0,0,0,21037,62719,65059,41419}},
       {netmask,{65535,65535,65535,65535,0,0,0,0}},
       {addr,{192,168,2,2}}, % This field should exist! It is the IP number of your board
       {netmask,{255,255,255,0}},
       {broadaddr,{192,168,2,255}},
       {hwaddr,"P-#"}]},
     {"lo0",
      [{flags,[up,loopback,running,multicast]},
       {addr,{0,0,0,0,0,0,0,1}},
       {netmask,{65535,65535,65535,65535,65535,65535,65535,65535}},
       {addr,{65152,0,0,0,0,0,0,1}},
       {netmask,{65535,65535,65535,65535,0,0,0,0}},
       {addr,{127,0,0,1}},
       {netmask,{255,255,255,0}}]}]}
```

The IP number can be seen in the `addr` field of the `ffec0` network device. Once you have your IP number, you need to make your computer aware of it. Add the following line to your `/etc/hosts` file:

```
192.168.X.Y grisp-XXXXXX
```

Where `192.168.X.Y` is the actual IP number your GRiSP board got assigned. `grisp-XXXXXX` should match the hostname from the Erlang prompt shown on your GRiSP board. Next, you can use Erlang to create a remote shell (remember to use the correct host name). The default Erlang cookie is `grisp`.

```console
$ erl -sname my_remote_shell -remsh shell@grisp-XXXXXX -setcookie grisp
Erlang/OTP 23 [erts-11.2.2.8] [source] [64-bit] [smp:8:8] [ds:8:8:10] [async-threads:1] [hipe]

Eshell V11.2.2.9  (abort with ^G)
(shell@grisp-001001)1>
(shell@grisp-001001)1> grisp_led:color(2, red).
ok
```

This shell gives a much nicer experience than the serial connection. You have the full power of the normal Erlang shell, including tab completion and history!


## Things to Try

### Hardware API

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

### Distributed Erlang

If you have completed the [Remote Shell](#remote-shell) step you could try creating a distributed Erlang network:

```console
$ erl -sname computer -setcookie grisp
Erlang/OTP 23 [erts-11.2.2.8] [source] [64-bit] [smp:8:8] [ds:8:8:10] [async-threads:1] [hipe]

Eshell V11.2.2.8  (abort with ^G)
(computer@myhost)1>
```

Now you can run some distributed code:

```erl
(computer@myhost)1> net_adm:ping('shell@grisp-001001').
pong
(computer@myhost)2> nodes().
['shell@grisp-001001']
(computer@myhost)5> rpc:call('shell@grisp-001001', io, format, [user, "foobar~n", []]).
ok % This should print the text "foobar" in the serial console of the GRiSP board

```

# Next Steps

The suggested next step is to do the tutorials here on the wiki. Start by learning how to [[set up a development environment|Setting Up a Development Environment]].

An index of all our tutorials, guides and documentation can be found on the [[front page of the wiki|Home]].
