⚠️ _Prerequisites: This tutorial assumes you have a **GRiSP 2 Board**, a **Micro-B USB cable** (for power), an **internet connection** (via Ethernet cable or WiFi), and a **[grisp.io verified account](https://app.grisp.io/login)** to obtain the Token._

**📖 Table of content**

- [Link a device](#link-a-device)
  - [Automatic linking (ethernet only)](#automatic-linking-ethernet-only)
  - [Manual linking (Ethernet and Wi-Fi)](#manual-linking-ethernet-and-wi-fi)
- [Navigation](#navigation)

# Link a device
## Automatic linking (ethernet only)
1. **Download** the prebuilt Application linked to your account on [grisp.io](https://app.grisp.io/grisp-manager)
2. **Prepare Your SD Card:** Extract the zip file onto a `Fat32` (on Mac is called Format `MS-DOS FAT`) formatted SD card and insert it into your `GRiSP2` board. 
3. **Initiate Automatic Registration:** Connect your board to the internet via an ethernet cable. It will automatically link to your account, which you can verify under the Devices section on (grisp.io)[https://app.grisp.io/grisp-manager].

## Manual linking (Ethernet and Wi-Fi)
**Prerequirement**: You need to setup a development Environment following this [guide](https://github.com/grisp/grisp/wiki/Setting-Up-a-Development-Environment)

If you prefer a hands-on approach or require a custom setup, you can follow these steps:

In this tutorial, we will use the name `robot` for the project. The SD card path `/tmp/sd_card` should be replaced with the path where your SD-card is mounted.

1. **Creating the project**: Follow the CLI instruction by `rebar3 grisp configure`. It will guide you in the creation of the application with all the required dependencies. In the following example, we setup a Wi-Fi connection but this can be skipped by pressing "n". We also activate distributed Erlang if you want to use the remote shell. Additionally, you will have to replace the value "MyToken" by your own private token from [grisp.io](https://app.grisp.io/grisp-manager)
```
  $ cd ~/GRiSP
  $ rebar3 grisp configure
    App name (robot)>  # Enter the name of your application, default is robot
    Erlang version (25)> # Specify the Erlang version to use, default is version 25
    SD Card Path (/path/to/SD-card)> <</tmp/sd_card>> # Define the path to the SD card where the application will be depployed
    Use Network ?(y/N)> y
    Use Wi-Fi ?(y/N)> y # Here if you want to use ethernet press "N"
    Wi-Fi SSID (My Wifi)> my_wifi # Your WiFi name
    Wi-Fi Password (...)> my_psk # Your Password 
    Enable GRiSP.io integration ?(y/N)> y
    Do you need to link your GRiSP-2 board ?(y/N)> y
    Please enter your personal device linking token (...)> <<your_token_here>> # Write the token without any <, > or "
    Enable Distributed Erlang ?(y/N)> y # If you want to use the remote shell, press "Y".
    Erlang Cookie (grisp)> MyCookie # Cookie is necessary for remote shell.
  $ cd robot
```
2. **Deploy and access the Erlang shell on your board:** [Deploy](https://github.com/grisp/grisp/wiki/Deploying-a-GRiSP-Application) your application and then access to the Erlang shell on your board. There are two ways to connect to the GRiSP board shell, depending on whether you want to use a [serial (USB)](https://github.com/grisp/grisp/wiki/Connecting-over-Serial) or the [remote shell](https://github.com/grisp/grisp/wiki/Connecting-over-WiFI-and-Ethernet#remote-shell).

3. **Link the device using the following command:** In the Erlang shell of your board run:
```
grisp_connect:link_device().
```


# Navigation

🚀  If you have any questions or encounter issues, you can either open an issue [here](https://github.com/grisp/grisp/issues) on GitHub, post on the [GRISP forum](https://erlangforums.com/c/grisp-forum/67), or join the Erlang Slack workspace and start a conversation in the [GRISP channel](https://app.slack.com/huddle/T055DJ9UH/C8DSPE9AP). There, you'll find a community of users and developers ready to assist you with any queries or problems you may have.


| ⬅️ Previous | 🏠 Home | Next ➡️        |
| ----------- | -------- | -------------- |
| - | [[Home\|Home]] | -|
