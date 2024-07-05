🖥️ _Software prerequisites: This guide assumes a Unix-like environment like Linux or macOS. WSL on Windows might work too if it has USB access. Prior [setup of the development environment](https://github.com/grisp/grisp/wiki/Setting-Up-a-Development-Environment) is required._

🛠️ _Equipment Prerequisites: This tutorial assumes you have a **GRiSP 2 Board**, a **Micro-B USB cable** (for power), a **SD-Card**, and an **internet connection** (via Ethernet cable or WiFi)._ 

**📖 Table of content**

- [Setting up Wi-Fi when creating a new GRiSP project](#setting-up-wi-fi-when-creating-a-new-grisp-project)
- [Adding connectivity to existing GRISP projects](#adding-connectivity-to-existing-grisp-projects)
  - [Erlang Port Mapping Daemon (EPMD)](#erlang-port-mapping-daemon-epmd)
  - [Erlang Inet](#erlang-inet)
    - [Finding out the IP address of the GRiSP board when using DHCP](#finding-out-the-ip-address-of-the-grisp-board-when-using-dhcp)
  - [GRiSP INI](#grisp-ini)
  - [Configuring Ethernet (Grisp2 only)](#configuring-ethernet-grisp2-only)
    - [Static IP address by the Ethernet interface](#static-ip-address-by-the-ethernet-interface)
  - [Configuring WiFi](#configuring-wifi)
    - [WPA](#wpa)
    - [Static IP address by the WiFi interface](#static-ip-address-by-the-wifi-interface)
- [Deploy](#deploy)
- [Connect](#connect)
  - [Remote Shell](#remote-shell)
  - [Connect External Node](#connect-external-node)
    - [Rebar](#rebar)
    - [Pure Erlang: use just Erlang to connect](#pure-erlang-use-just-erlang-to-connect)
- [Navigation](#navigation)

# Setting up Wi-Fi when creating a new GRiSP project

When you create a [new GRiSP project](https://github.com/grisp/grisp/wiki/Creating-Your-First-GRiSP-Application), you can set up the network configuration files, including Wi-Fi connection, from the CLI by entering the SSID and the PSK. Here's how to do it:

1. Run the `rebar grisp configure` command.
2. Follow the prompts until it asks if you want to use the network. Press `y` for yes.
3. When asked if you want to use Wi-Fi, press `y` again. Then enter your Wi-Fi `SSID` and `PSK` (password) when prompted.
4. Continue with the remaining prompts.

Here is an example for a Wi-Fi network with SSID "mywifi" and a password "s3cr3tpassw0rd":

```console
$ rebar3 grisp configure
App name (robot)> 
Erlang version (25)> 
SD Card Path (/path/to/SD-card)> /tmp/GRISP
Use Network ?(y/N)> y
Use Wi-Fi ?(y/N)> y
Wi-Fi SSID (My Wifi)> mywifi
Wi-Fi Password (...)> s3cr3tpassw0rd
Enable GRiSP.io integration ?(y/N)> 
Enable Distributed Erlang ?(y/N)> 
```

After this, you're ready to deploy your application. Follow the instructions in the tutorial: [[Deploying a GRiSP Application]].

You can also use the non-interactive mode of the `rebar3 grisp configure` command. If you don't specify arguments, the default settings will be used. Check the available arguments [here](https://github.com/grisp/rebar3_grisp?tab=readme-ov-file#create-new-application). For example, to use the same Wi-Fi settings:

```console
rebar3 grisp configure -i false -n true -w true --dest="/tmp/GRISP" --ssid="mywifi" --psk="s3cr3tpassw0rd"
```

If you need to set up a static IP address jump to [this section](https://github.com/grisp/grisp/wiki/Connecting-over-WiFI-and-Ethernet/#static-ip-address-by-the-wifi-interface).

# Adding connectivity to existing GRISP projects

This section is for adding connectivity to an existing GRiSP project. We'll use the project created in [[Creating Your First GRiSP Application]] as a base for this tutorial, which initially did not include network.

## Erlang Port Mapping Daemon (EPMD)

First, let's integrate the Erlang Port Mapping Daemon (EPMD) into our project. EPMD is crucial for managing distributed Erlang nodes, serving as a registry to track active nodes on hosts and ports, enabling communication in distributed systems. In GRiSP projects, EPMD facilitates communication between Erlang nodes on the GRiSP board and other network nodes.

By default, EPMD runs as a separate process, but on the GRiSP board where Erlang is the kernel, this setup isn't feasible. Thus, we'll update `rebar.config` to include EPMD as a dependency:

Update `rebar.config` to include EPMD as a dependency. Add the following line:

```erlang
{deps, [
    grisp,
    {epmd, {git, "https://github.com/erlang/epmd", {ref, "4d1a59"}}}
]}.
```

Update also the `relx` section in `rebar.config` file to include the EPMD application:

```erlang
{relx, [
    {release, {my_project, "0.1.0"}, [{epmd, none}, my_project]}
]}.
```

We are using `{epmd, none}` instead of just `epmd` because specifying `none` tells Erlangs VM's `net_kernel` to handle EPMD internally, avoiding the need for an external process..

## Erlang Inet

⚠️ If you use [grisp.io](https://app.grisp.io/), you must skip this step.

To prepare your project for deployment, we need to include certain overlay files in:

- `$PROJECT/grisp/default/common/deploy/files` folder.
- `$PROJECT/grisp/<plataform>/common/deploy/files` folder (`<platform>` corresponds to the target GRiSP hardware platform like `grisp_base` or `grisp2`).

These files will be copied to the SD card during project deployment. Additionally, any file in the `files` folder ending in `.mustache` will serve as a template for the file with the same name but without the `.mustache` ending. For example, the custom `grisp.ini.mustache` and the `grisp.ini` follows this pattern.

All the files and directories int `etc` (e.g. grisp/default/common/deploy/files/etc/hosts) will be copied in `/etc` during boot time. This is where all the system configuration files should be added, `hosts` for static hostname resolution, `resolv.conf` for DNS definition and dhcpcd.conf for DHCP client configuration. If not specified, the `grisp` dependency is providing default value for these files to generate `resolv.conf` with the DNS given by the DHCP server.

In this section we are going to override /etc/hosts so the grisp board can resolve your development host IP address.

First create the directory structure in the root of your project:

```
$ mkdir -p grisp/default/common/deploy/files/etc
```

Create a new file at `grisp/default/common/deploy/files/etc/hosts` with the contents:

```
X.X.X.X Host
```

Replace `X.X.X.X` with the IP address of your development host that you want to connect from (e.g. `192.168.1.103`) and `Host` with the hostname of that machine (e.g. `MyLaptop`).

You can find your hostname and IP address like this:

- macOS:
  - Hostname: `hostname` command.
  - IP Address: Use `ipconfig getifaddr en0` command.
- Linux:
  - Hostname: `hostname`.
  - IP Address: Use `hostname -I`.

### Finding out the IP address of the GRiSP board when using DHCP

To find the GRiSP board's IP address when using Dynamic Host Configuration Protocol (DHCP), you can check the DHCP server to see which new devices have connected.

Another method is to connect to the board via serial and access the shell. Once in the shell, you can run the command `inet:getifaddrs()`:

```erlang
(myapp@grisp123)1> inet:getifaddrs().
{ok,[{"lo0",
      [{flags,[up,loopback,running,multicast]},
       {addr,{127,0,0,1}},
       {netmask,{255,255,255,0}}]},
     {"wlan0",
      [{flags,[up,broadcast,running,multicast]},
       {addr,{192,168,1,234}}, % IP address
       {netmask,{255,255,255,0}},
       {broadaddr,{192,168,1,255}}]}]}
```

This command will display information about the network interfaces, including the IP address assigned to the board. In the example provided, the IP address of the GRiSP board is `192.168.1.234`.

## GRiSP INI

To ensure Erlang starts correctly with the appropriate parameters, we need to override the default `grisp.ini` file. Begin by copying the default file for your target platform, either `grisp_base` or `grisp2`:

- [`grisp/grisp_base/common/deploy/files/grisp.ini.mustache`](https://github.com/grisp/grisp/blob/master/grisp/grisp_base/common/deploy/files/grisp.ini.mustache)
- [`grisp/grisp2/common/deploy/files/grisp.ini.mustache`](https://github.com/grisp/grisp/blob/master/grisp/grisp2/common/deploy/files/grisp.ini.mustache)

Place the copied file in the corresponding location within your project, such as `grisp/grisp2/common/deploy/files/grisp.ini.mustache` for a `GRiSP 2` project. Next, modify the file to enable networking and distributed Erlang.

1. In the `[erlang]` section, add the following arguments to the `args` parameter: `-internal_epmd epmd_sup -kernel inetrc "./erl_inetrc" -sname {{release_name}} -setcookie MyCookie`, replacing `MyCookie` with your desired cookie. This enables distributed Erlang with a predefined password cookie.
2. Ensure the `[network]` section contains the flag `ip_self=dhcp` and `wlan=enable` to enable DHCP for the Ethernet port and Wi-Fi respectively:

   ```ini
   [network]
   ip_self = dhcp
   wlan=enable
   ```

3. The hostname is automatically generated based on your board's serial number (e.g. `grisp-001001`) but if you want to customize it, you can use the `hostname` flag:

   ```ini
   [network]
   ...
   hostname = my_grisp_board
   ```

With this configuration, both GRiSP 1 and 2 boards will try to connect to the first open Wi-Fi network. Additionally, the Ethernet port of the GRiSP 2 board will be configured using DHCP.

For instructions on connecting to an encrypted Wi-Fi network with a password, refer to the [Configuring Wi-Fi](#configuring-wifi) section of this chapter.

## Configuring Ethernet (Grisp2 only)

With the previous configuration of [EPMD](#erlang-port-mapping-daemon-epmd), [Erlang Inet](#erlang-inet) and [grisp.ini](#grisp-ini), Ethernet should already be operational, and an Ethernet interface named `ffec0` should be established. To exclusively utilize the wired Ethernet port and disable Wi-Fi, you can remove the line `wlan=enable` from `grisp.ini.mustache`.

### Static IP address by the Ethernet interface

To enforce the IP address to be used by the Ethernet interface, you'll need to provide the DHCP client configuration file. Create the file `grisp/default/common/deploy/files/etc/dhcpcd.conf`:

```conf
interface ffec0
static ip_address=X.X.X.X/24
static routers=Y.Y.Y.Y
static domain_name_servers=Z1.Z1.Z1.Z1 Z2.Z2.Z2.Z2

```

Replace the following:

- `X.X.X.X`: This should be replaced with the desired IP address for the Ethernet interface of your GRiSP 2 board.
- `Y.Y.Y.Y`: Use the IP address of your network gateway router. On macOS, you can find it by running `netstat -nr | grep default` in the Terminal. On Linux, use `ip route | grep default`.
- `Z1.Z1.Z1.Z1` and `Z2.Z2.Z2.Z2`: These should be replaced with the IP addresses of the DNS servers you want the board to use. You can specify only one if needed.

## Configuring WiFi

With the [grisp.ini](#grisp-ini) file configured previously the board should have a `wlan0` interface that will try to connect to the first open WiFi network.

### WPA

If you want to connect to an encrypted network add the following line to the `[network]` section in `grisp/grisp2/common/deploy/files/grisp.ini.mustache`:

```conf
wpa = wpa_supplicant.conf
```

Then add the file `grisp/default/common/deploy/files/wpa_supplicant.conf` with the following contents:

```conf
network={
    ssid="mynetwork"
    key_mgmt=WPA-PSK
    psk="secret"
}
```

Replace `"mynetwork"` with the exact case-sensitive name of your network, and `"secret"` with your network password. This configuration example assumes a wireless network with WPA Personal security.

If the network is **not** secured, you can connect to it by adapting the contents of `grisp/grisp_base/files/wpa_supplicant.conf`. Simply remove the psk key and set the value of `key_mgmt` to `NONE` as seen below:

```conf
network={
  ssid="mynetwork"
  key_mgmt=NONE
}
```

### Static IP address by the WiFi interface

To enforce the IP address to be used by the WiFi interface, the DHCP client configuration file should be provided.
Create the file `grisp/default/common/deploy/files/etc/dhcpcd.conf`:

```console
interface wlan0
static ip_address=X.X.X.X/24
static routers=Y.Y.Y.Y
static domain_name_servers=Z1.Z1.Z1.Z1 Z2.Z2.Z2.Z2

```

Replace the following:

- `X.X.X.X`: This should be replaced with the desired IP address for the Ethernet interface of your GRiSP 2 board.
- `Y.Y.Y.Y`: Use the IP address of your network gateway router. On macOS, you can find it by running `netstat -nr | grep default` in the Terminal. On Linux, use `ip route | grep default`.
- `Z1.Z1.Z1.Z1` and `Z2.Z2.Z2.Z2`: These should be replaced with the IP addresses of the DNS servers you want the board to use. You can specify only one if needed.

_Note: when using both WiFi and Ethernet the `dhcpcd.conf` can contains the configuration for both interfaces._

# Deploy

Deploy your release as usual:

```console
$ rebar3 grisp deploy -n my_project -v 0.1.0
```

This should copy the new files to the SD-card, and include EPMD as a dependency in the release.

# Connect

There are two main ways to connect to the GRiSP node. The first is remote shell, where you get access to the shell running on the board itself. The second is to connect an external node, which is useful to reload code remotely on the GRiSP.

Both methods require a lookup of the GRiSP board hostname. The easiest way to achieve this is to add the GRiSP board to a new line in your `/etc/hosts` file:

```console
X.X.X.X my_grisp_board
```

where `X.X.X.X` is the IP number your GRiSP board has on the wireless network, checks [how to find out the IP address of the GRiSP board when using DHCP](#finding-out-the-ip-address-of-the-grisp-board-when-using-dhcp). To be able to connect to it, you need to be able to reach this IP address.

## Remote Shell

To connect a remote shell, run the following command:

```console
$ erl -sname my_remote_shell -remsh my_project@my_grisp_board -setcookie MyCookie
```

- `my_remote_shell` is just a name for the local node which is spawned in the background
- `my_project` should be the same as the release name you used (and which is used as `sname` in `grisp.ini`)
- `my_grisp_board` is the hostname for the GRiSP board IP address
- `MyCookie` is the cookie you used in `grisp.ini`

## Connect External Node

Connecting an external node can be done either via pure Erlang, or using Rebar.

### Rebar

Because we don't want to start the GRiSP runtime locally, we have to tell Rebar to not start any applications (by default, all applications included in the release gets started). Add the following to your `rebar.config`:

```erlang
{shell, [{apps, []}]}.
```

To connect, start a shell and give it a node name and use the same cookie as above.

```console
$ rebar3 as test shell --sname my_dev_node --setcookie MyCookie
```

Once the shell is connected, connect to the GRiSP node. When this is done, you can remotely load modules:

```erlang
(my_dev_node@Host)1> net_adm:ping(my_project@my_grisp_board).
pong
(my_dev_node@Host)2> nodes().
[my_project@my_grisp_board]
```

**TIP:** Use `r3:do(compile)` in the Rebar shell to recompile and load your module locally, then use `nl/1` to load it remotely. Example:

```erlang
(my_dev_node@Host)3> r3:do(compile).
Verifying dependencies...
Compiling grisp
Compiling my_project
ok
(my_dev_node@Host)4> nl(my_module).
abcast
```

If you see `pong` when connecting and `abcast` when loading the module on the connected nodes, you should have successfully hot code loaded that module over Wi-Fi on the GRiSP board.

### Pure Erlang: use just Erlang to connect

If you want to use just Erlang to connect, use the following command:

```console
$ erl -sname my_dev_node -setcookie MyCookie
```

And then connect to the node as you would in the Rebar shell:

```erlang
(my_dev_node@Host)1> net_adm:ping(my_project@my_grisp_board).
pong
(my_dev_node@Host)2> nodes().
[my_project@my_grisp_board]
```

# Navigation

📚 You can find an index of all our tutorials, guides, and documentation on the [[front page of the wiki|Home]].

🚀 If you have any questions or encounter issues, you can either open an issue [here](https://github.com/grisp/grisp/issues) on GitHub, post on the [GRISP forum](https://erlangforums.com/c/grisp-forum/67),or join the Erlang Slack workspace and start a conversation in the [GRISP channel](https://app.slack.com/huddle/T055DJ9UH/C8DSPE9AP). There, you'll find a community of users and developers ready to assist you with any queries or problems you may have.

| ⬅️ Previous | 🏠 Home | Next ➡️        |
| ----------- | ------- | ------------- |
| [[Connecting over Serial]] | [[Home\|Home]] | [[Pmods (Peripherical modules)]]|
