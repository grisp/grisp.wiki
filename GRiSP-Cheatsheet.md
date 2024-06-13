# GRiSP Cheatsheet

A GRiSP cheatsheet is a quick reference guide tailored for experienced users of the GRiSP development board. If you lack prior experience or encounter any issues, we recommend following the corresponding [tutorial](https://github.com/grisp/grisp).

**📖 Table of content**

- [GRiSP Cheatsheet](#grisp-cheatsheet)
  - [Connect to the GRiSP Board Shell](#connect-to-the-grisp-board-shell)
    - [Over a Serial](#over-a-serial)
    - [Via Ethernet or WIFI](#via-ethernet-or-wifi)
  - [Create and Deploy an App](#create-and-deploy-an-app)
    - [Create an App](#create-an-app)
    - [Deploy an App](#deploy-an-app)
  - [PMODs](#pmods)
- [Navigation](#navigation)

## Connect to the GRiSP Board Shell

### Over a Serial

To connect to the GRiSP board via a serial connection, use the following commands:

| Command | With Readline Capabilities |
|:------------------|:------------------|
| `picocom /dev/example --baud 115200 --echo` | `rlwrap --always-readline picocom ...` |

Substitute `/dev/example` with your tty USB serial interface (e.g., `/dev/tty.usbserial-010010`). 

| ⚠️ _**Caution!**_ |
|:------------------|
| **Picocom:** To detach from the picocom serial console, press <kbd>Ctrl</kbd> + <kbd>a</kbd> + <kbd>x</kbd>. |
| **Rlwrap:** You cannot use the picocom key commands anymore; you have to use <kbd>Ctrl</kbd> + <kbd>c</kbd> to quit. |

### Via Ethernet or WIFI

Make sure your `/etc/hosts` file has the IP address of the GRiSP board set. For more details on finding the IP address, check [this guide](https://github.com/grisp/grisp/wiki/Connecting-over-WiFI-and-Ethernet#finding-out-the-ip-address-of-the-grisp-board-when-using-dhcp). Then, use the following command:

```sh
erl -sname my_remote_shell -remsh my_project@my_grisp_board -setcookie MyCookie
```

- `my_remote_shell`: Name for the local node which is spawned in the background.
- `my_project`: The release name you used (and which is used as `sname` in `grisp.ini`).
- `my_grisp_board`: The hostname for the GRiSP board IP address included in `/etc/hosts`.
- `MyCookie`: The cookie you used in `grisp.ini`.

If you are using the boot loader demo app and do not insert a bootable SD card, the default values are:

```sh
erl -sname my_remote_shell -remsh shell@my_grisp_board -setcookie grisp
```

## Create and Deploy an App

### Create an App

| Using CLI Command | Non-interactive Command |
|-------------------|-------------------------|
| `rebar3 grisp configure` | `rebar3 grisp configure -i false ...` |
| **Description:** | **Description:** |
| This command configures your GRiSP project interactively. | This command configures your GRiSP project non-interactively, using default options if specific arguments are not provided. Check the available arguments [here](https://github.com/grisp/rebar3_grisp?tab=readme-ov-file#create-new-application). |

### Deploy an App

| Command               |
|-----------------------|
| `rebar3 grisp deploy` |
| Configuration in `rebar.conf`: `{grisp, [{deploy, [{destination, <<sd/card/path>>}]}]}.` |

## PMODs

|Adding a PMOD device in Erlang|
|------------------------------|
|`grisp:add_device(spi2, <<pmod_name>>)`|
|⚠️ Always power down the board before adding or removing PMODs! |

For more information about the existing PMOD functions, refer to the [documentation](https://hexdocs.pm/grisp/).

# Navigation

📚 You can find an index of all our tutorials, guides, and documentation on the [front page of the wiki](https://github.com/grisp/grisp/wiki).

🚀 If you have any questions or encounter issues, you can either open an issue [here](https://github.com/grisp/grisp/issues) on GitHub, post on the [GRiSP forum](https://erlangforums.com/c/grisp-forum/67), or join the Erlang Slack workspace and start a conversation in the [GRiSP channel](https://app.slack.com/huddle/T055DJ9UH/C8DSPE9AP). There, you'll find a community of users and developers ready to assist you with any queries or problems you may have.

| ⬅️ Previous | 🏠 Home | Next ➡️        |
|--------------|--------|---------------|
| -            | [Home](https://github.com/grisp/grisp/wiki) | - |