# FAQ for the GRiSP Project

* [Can I run Elixir applications on GRiSP?](#can-i-run-elixir-applications-on-grisp)
* [Is it possible to run the GRiSP runtime on my local computer?](#is-it-possible-to-run-the-grisp-runtime-on-my-local-computer)
* [I cannot find the USB device under `/dev` used to connect over Serial. What should I do?](#i-cannot-find-the-usb-device-under-dev-used-to-connect-over-serial-what-should-i-do)
* [Which file system should the SD card be formatted with?](#which-file-system-should-the-SD-card-be-formatted-with)
* [Rebar 3 crashes when deploying my project. What should I do?](#rebar-3-crashes-when-deploying-my-project-what-should-i-do)

### Can I run Elixir applications on GRiSP?

Yes, you can. GRiSP runs a normal Erlang VM on the hardware and nothing prevents it from executing Elixir and Elixir applications (since they compile to Erlang byte code). 

Currently, there is no tooling to help you deploy Elixir applications. A release created with Elixir that uses the Rebar 3 built Erlang Run-Time System (ERTS) should work out of the box. See [Build OTP for GRiSP](https://github.com/grisp/rebar3_grisp#build-otp-for-grisp) in the [`rebar3_grisp` plugin README](https://github.com/grisp/rebar3_grisp).

### Is it possible to run the GRiSP runtime on my local computer?

Yes, with some tweaking. The GRiSP runtime has an emulation layer implement as part of its test code. If you check out the GRiSP runtime, you can run `rebar3 as test shell` to start it in emulated mode. This will use the `config/test.config` file when starting the Rebar shell which will replace the low-level driver implementations with emulated ones. If you want to be able to do this for your own project which depends on the GRiSP runtime, you need to copy the `config/test.config` file to your project, and add the following to your `rebar.config`:

```
{profiles, [
    {test, [
        {deps, [grisp_emulation]},
        {shell, [
            {apps, [grisp_emulation, your_app_name]},
            {config, "config/test.config"}
        ]}
    ]}
]}.
```

### I cannot find the USB device under `/dev` used to connect over Serial. What should I do?

First, make sure that the USB cable is plugged in correctly and that the board has power (the LEDs should light up when it is connected). If you still cannot find the device, try with a different USB cable. You need to use a cable that is capable of data transfers, not only power. When in doubt, choose a cable from a respected brand or a one that comes from an existing mobile device or similar that you know works.

Sometimes it is necessary to install FTDI drivers for the chip that is on the board, FT2232D. The drivers can be found [here](http://www.ftdichip.com/Drivers/VCP.htm) ([installation instructions](http://www.ftdichip.com/Support/Documents/InstallGuides.htm)). Note that this is not needed on all operating systems and versions, only some and we have not figured out which yet.

### Which file system should the SD card be formatted with?

You should format your SD cards as FAT32 (_not_ exFAT).
#### MacOs
You can safely use Disk Utility.
#### Linux
| ⚠️Linux known issue |
|:-------------------------------|
| If you use Linux, expecially Gparted, you could experience boot crashes with fat32 partitions bigger then 8GB.
 We have an open issue about this: [#108](https://github.com/grisp/grisp/issues/108)|

To avoid this issue please format you partition with:

    sudo mkfs.fat -F32 -a -v -I /dev/your-sd-partition

NB: Make sure to run `mkfs.fat` on the partition, and not the entire block device. For example, if your device is under `/dev/sdb`, make sure to use `/dev/sdb1`.


### Rebar 3 crashes when deploying my project. What should I do?
#### ⚠️ 3.19.0 & 3.20.0 | ✅ Fixed in 3.21.0 |
In rebar3 versions 3.19.0 and 3.20.0 the relx application does not generate `dyn_erl` script.
This leads to a crash of our plugin at the copy step: 
```
$ rebar3 grisp deploy
...
===> Assembling release robot-0.1.0...
===> Copying _build/grisp/rel/robot/erts-x.x.x.x/bin/dyn_erl to _build/grisp/rel/robot/erts-x.x.x.x/bin/erl failed with reason: no such file or directory
```
*Solution*: use rebar3 3.21.0

The workaround:
*  Manually `cp _build/grisp/rel/robot/erts-x.x.x.x/bin/erl _build/grisp/rel/robot/erts-x.x.x.x/bin/dyn_erl` and try to deploy again
#### 3.4.7
Currently there is a bug in Rebar 3 version 3.4.7 that prevents the same plugin from being included both locally in the project `rebar.config` and globally in `~/.config/rebar3/rebar.config`. To work around this, either use Rebar 3.4.6 or 3.5.0 or later (a temporary workaround is to remove the plugin in your local project `rebar.config`).

More information: https://github.com/erlang/rebar3/pull/1686