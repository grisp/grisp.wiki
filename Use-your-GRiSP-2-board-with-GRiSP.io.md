🖥️ _Software prerequisites: This guide assumes a Unix-like environment like Linux or macOS. WSL on Windows might work too if it has USB access. Prior [setup of the development environment](https://github.com/grisp/grisp/wiki/Setting-Up-a-Development-Environment) and a **[grisp.io verified account](https://app.grisp.io/login)**, to obtain the Token, are required._

🛠️ _Equipment Prerequisites: This tutorial assumes you have a **GRiSP 2 Board**, a **Micro-B USB cable** (for power), a **SD-Card**, and an **internet connection** (via Ethernet cable or WiFi)._ 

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
If you prefer a hands-on approach or require a custom setup, you can follow these steps.

**Prerequirement**: To set up your development environment for GRiSP applications, follow this [guide](https://github.com/grisp/grisp/wiki/Setting-Up-a-Development-Environment).

1. **Creating the project**: Run the following command in your terminal to create the project: `rebar3 grisp configure`. This command will guide you through the creation of your application and install all the necessary dependencies. During the configuration process, you'll be prompted to set up a Wi-Fi connection, if you prefer to skip this step, simply press `"n"`. We also activate distributed Erlang if you want to use the remote shell. Additionally, you will have to replace the `<<your_token_here>>` by your own private token from [grisp.io](https://app.grisp.io/grisp-manager), replace `<</tmp/sd_card>>` with the path where your SD card is mounted. 

  ```console
      $ cd ~/GRiSP
      $ rebar3 grisp configure

        # Enter the name of your application
        App name (default: robot)>

        # Specify the Erlang version to use
        Erlang version (default: 25)>

        # Define the path to the SD card where the application will be deployed
        SD Card Path (default: /path/to/SD-card)>
        
        Use Network ? (y/N)> y

        # If you want to use ethernet press 'n'
        Use Wi-Fi ? (y/N)> y

        # Your Wi-Fi name
        Wi-Fi SSID> my_wifi

        # Your password
        Wi-Fi Password> my_psk


        Enable GRiSP.io integration ? (y/N)> y


        Do you need to link your GRiSP-2 board ? (y/N)> y

        # Write the token without any <, > or "
        Please enter your personal device linking token> <<your_token_here>>

        # If you want to use the remote shell press 'y'
        Enable Distributed Erlang ?(y/N)> y

        # Cookie is necessary for remote shell.
        Erlang Cookie (default: grisp)> MyCookie
      $ cd robot
  ```

2. Deploy and access the Erlang shell on your board: [Deploy](https://github.com/grisp/grisp/wiki/Deploying-a-GRiSP-Application) your application and then access to the Erlang shell on your board. There are two ways to connect to the GRiSP board shell, depending on whether you want to use a [serial (USB)](https://github.com/grisp/grisp/wiki/Connecting-over-Serial) or an [internet connection](https://github.com/grisp/grisp/wiki/Connecting-over-WiFI-and-Ethernet#remote-shell).

3. **Link the device using the following command:** In the Erlang shell of your board run:

  ```console
    grisp_connect:link_device().
  ```

4. Check Registration Status: Confirm your device's registration under the Devices section below.

# Navigation

🚀  If you have any questions or encounter issues, you can either open an issue [here](https://github.com/grisp/grisp/issues) on GitHub, post on the [GRISP forum](https://erlangforums.com/c/grisp-forum/67), or join the Erlang Slack workspace and start a conversation in the [GRISP channel](https://app.slack.com/huddle/T055DJ9UH/C8DSPE9AP). There, you'll find a community of users and developers ready to assist you with any queries or problems you may have.


| ⬅️ Previous | 🏠 Home | Next ➡️        |
| ----------- | -------- | -------------- |
| - | [[Home\|Home]] | -|
