# Setting up Wi-Fi when creating a new GRiSP project

When you create a [new GRiSP project](https://github.com/grisp/grisp/wiki/Creating-Your-First-GRiSP-Application), you can decide to generate the network configuration files. You can also setup a Wi-Fi connection from the CLI by entering the SSID and the PSK.

1. Run the command `rebar grisp configure`
2. Follow the steps until the CLI ask you if you want to use the Network. At that step, press "y"
3. When the CLI asks you if you want to use Wi-Fi, press "y". The CLI will then ask you to provide the SSID and the PSK of your Wi-Fi network
4. Proceed with the remaining options

Here is an example for a Wi-Fi network with SSID "mywifi" and a psk "s3cr3tpassw0rd":
```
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
When this is done, you are ready to deploy your application following this tutorial: [[Deploying a GRiSP Application]]

You can also use the non-interactive mode of the command `rebar3 grisp configure`. For example using the same wifi settings:

```
rebar3 grisp configure -i false -n true -w true --dest="/tmp/GRISP" --ssid="mywifi" --psk="s3cr3tpassw0rd"
```
If you want to setup a static IP address jump to [this section](https://github.com/grisp/grisp/wiki/Connecting-over-WiFI-and-Ethernet/#static-ip-address-1)

# Adding connectivity to existing GRISP projects.

This section applies if you have an existing GRiSP project and want to add connectivity to it. As an example, we will use the project created in [[Creating Your First GRiSP Application]] as a base for this tutorial.

## Rebar

First, we need to add the native Erlang implementation of Erlang Port Mapping Daemon (EPMD) as a dependency to our project. This is because the EPMD that ships with Erlang by default is running as a separate process, which is not possible on the GRiSP board since we are running Erlang as the kernel itself.

Update `rebar.config` and add the Erlang implementation of EPMD as a dependency to your GRiSP project. Change the following line:

```erlang
{deps, [grisp]}.
```

To this:

```erlang
{deps, [
    grisp,
    {epmd, {git, "https://github.com/erlang/epmd", {ref, "4d1a59"}}}
]}.
```

You also need to include the EPMD application into the release further down in `rebar.config`. Change the following lines:

```erlang
{relx, [
    {release, {my_project, "0.1.0"}, [my_project]}
]}.
```

To this:

```erlang
{relx, [
    {release, {my_project, "0.1.0"}, [{epmd, none}, my_project]}
]}.
```

The reason we are using `{epmd, none}` instead of just `epmd` is that `net_kernel` inside the Erlang VM will take care of starting EPMD internally.

## Erlang Inet

⚠️ If you use [grisp.io](https://app.grisp.io/), you must skip this step

Next, we need to add the necessary overlay files to the `grisp` folder in the project so that they are copied to the SD card. We need to add an `erl_inetrc` file to override Erlang's Inet settings. Any file inside `$PROJECT/grisp/<platform>/common/deploy/files` or `$PROJECT/grisp/default/common/deploy/files` will get copied onto the SD-card when deploying the project (where `<platform>` corresponds to the target GRiSP hardware platform). Any file in the `files` folder ending in `.mustache` will also be used as a template for the file named without that ending (e.g. the custom `grisp.ini` that we use below).

First create the directory structure in the root of your project:

```
$ mkdir -p grisp/default/common/deploy/files
```

Create a new file at `grisp/default/common/deploy/files/erl_inetrc` with the contents:

```erlang
%--- Erlang Inet Configuration -------------------------------------------------

% Add hosts
{host, {X,X,X,X}, ["Host"]}.

% Do not monitor the hosts file
{hosts_file, ""}.

% Disable caching
{cache_size, 0}.

% Specify lookup method
{lookup, [file, dns]}.
```

where `{X,X,X,X}` is replaced with the IP-number of your development host that you want to connect from (e.g. `{192,168,1,103}`) and `"Host"` is replaced with the hostname of that machine (e.g. `"MyLaptop"`).

### Finding out the IP address of the GRiSP board when using DHCP

One way is to look into the DHCP server and figure out which new devices have shown up.  How this is done depends on the DHCP server used.  One surefire way is to connect via serial to the board and find out the IP address via the shell:

```
(myapp@grisp123)1> inet:getifaddrs().
{ok,[{"lo0",
      [{flags,[up,loopback,running,multicast]},
       {addr,{127,0,0,1}},
       {netmask,{255,255,255,0}}]},
     {"wlan0",
      [{flags,[up,broadcast,running,multicast]},
       {addr,{192,168,1,234}},
       {netmask,{255,255,255,0}},
       {broadaddr,{192,168,1,255}}]}]}
```

Here we can see that the IP address of this particular GRiSP board is `192.168.1.234`

## GRiSP INI

We also need to override the default `grisp.ini` file to start Erlang correctly with the right parameters. Start by copying the default for your target platform, `grisp_base` or `grisp2`:

* [`grisp/grisp_base/common/deploy/files/grisp.ini.mustache`](https://github.com/grisp/grisp/blob/master/grisp/grisp_base/common/deploy/files/grisp.ini.mustache)
* [`grisp/grisp2/common/deploy/files/grisp.ini.mustache`](https://github.com/grisp/grisp/blob/master/grisp/grisp2/common/deploy/files/grisp.ini.mustache)

Place the file at the same location in your project, e.g. `grisp/grisp2/common/deploy/files/grisp.ini.mustache` for a GRiSP 2 project. Next, we need to modify the file to enable networking and distributed Erlang.

1. Under the `[erlang]` section, append the `args` with: `-internal_epmd epmd_sup -kernel inetrc "./erl_inetrc" -sname {{release_name}} -setcookie MyCookie` where `MyCookie` is the cookie you want to use. This will enable distributed Erlang with a pre-defined password cookie.
2. Under the `[network]` section, make sure the flag `ip_self` is set to `dhcp` and `wlan` is set to `enable`:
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
With that configuration both GRiSP 1 and 2 boards will try to connect to the first open WiFi network it will find.
In addition, the Ethernet port of the GRiSP 2 board with be setup using DHCP. For instructions of how to connect to an encrypted Wi-Fi network with a password, see the [Configuring Wi-Fi](#configuring-wi-fi) chapter.

## Configuring Ethernet (Grisp2 only)

With the previous configuration, Ethernet should already be working, and an ethernet interface named `ffec0` should be created. To disable WiFi and use only the wired Ethernet port, the line `wlan=enable` could be removed from `grisp.ini.mustache`:

```ini
[network]
ip_self = dhcp
```


### Static IP address

To enforce the IP address to be used by the ethernet interface, the DHCP client configuration file should be provided.
Create the file `grisp/default/common/deploy/files/dhcpcd.conf`:

```
interface ffec0
static ip_address=X.X.X.X/24
static routers=Y.Y.Y.Y
static domain_name_servers=Z1.Z1.Z1.Z1 Z2.Z2.Z2.Z2

```

Replace the following:
 - `X.X.X.X` with the IP address you want for the Ethernet interface of the GRiSP 2 board.
 - `Y.Y.Y.Y` with the IP of your network gateway router.
 - `Z1.Z1.Z1.Z1` and `Z2.Z2.Z2.Z2` with the IP of the DSN server you want the board to use, note that you can specify only one if needed.


## Configuring WiFi

With the GRiSP ini file configured previously the board should have a `wlan0` interface that will try to connect to the first open WiFi network.

### WPA

If you want to connect to an encrypted network add the following line to the `[network]` section in `grisp/grisp2/common/deploy/files/grisp.ini.mustache`:

```
wpa = wpa_supplicant.conf
```

Then add the file `grisp/default/common/deploy/files/wpa_supplicant.conf` with the following contents:

```
network={
    ssid="mynetwork"
    key_mgmt=WPA-PSK
    psk="secret"
}
```

`ssid` should contain the exact case-sensitive name of the network you want to join and `psk` is the password. This configuration example assumes a wireless network with WPA Personal security.

If the network is **not** secured, you can connect to it by adapting the contents of `grisp/grisp_base/files/wpa_supplicant.conf`. Simply remove the `psk` key and set the value of `key_mgmt` to `NONE` as seen below.

```
network={
  ssid="mynetwork"
  key_mgmt=NONE
}
```

### Static IP address

To enforce the IP address to be used by the WiFi interface, the DHCP client configuration file should be provided.
Create the file `grisp/default/common/deploy/files/dhcpcd.conf`:

```
interface wlan0
static ip_address=X.X.X.X/24
static routers=Y.Y.Y.Y
static domain_name_servers=Z1.Z1.Z1.Z1 Z2.Z2.Z2.Z2

```

Replace the following:
 - `X.X.X.X` with the IP address you want for the Ethernet interface of the GRiSP 2 board.
 - `Y.Y.Y.Y` with the IP of your network gateway router.
 - `Z1.Z1.Z1.Z1` and `Z2.Z2.Z2.Z2` with the IP of the DSN server you want the board to use, note that you can specify only one if needed.

Note that when using both WiFi and Ethernet the `dhcpcd.conf` can contains the configuration for both interfaces.


# Deploy

Deploy your release as usual:

```
$ rebar3 grisp deploy -n my_project -v 0.1.0
```

This should copy the new files to the SD-card, and include EPMD as a dependency in the release.

# Connect

There are two main ways to connect to the GRiSP node. The first is remote shell, where you get access to the shell running on the board itself. The second is to connect an external node, which is useful to reload code remotely on the GRiSP

Both methods require a lookup of the GRiSP board hostname. The easiest way to achieve this is to add the GRiSP board to a new line in your `/etc/hosts` file:

```
X.X.X.X my_grisp_board
```

where `X.X.X.X` is the IP number your GRiSP board has on the wireless network. To be able to connect to it, you need to be able to reach this IP address.

## Remote Shell

To connect a remote shell, run the following command:

```
$ erl -sname my_remote_shell -remsh my_project@my_grisp_board -setcookie MyCookie
```

* `my_remote_shell` is just a name for the local node which is spawned in the background
* `my_project` should be the same as the release name you used (and which is used as `sname` in `grisp.ini`)
* `my_grisp_board` is the hostname for the GRiSP board IP address
* `MyCookie` is the cookie you used in `grisp.ini`

## Connect External Node

Connecting an external node can be done either via pure Erlang, or using Rebar.

### Rebar

Because we don't want to start the GRiSP runtime locally, we have to tell Rebar to not start any applications (by default, all applications included in the release gets started). Add the following to your `rebar.config`:

```erlang
{shell, [{apps, []}]}.
```

To connect, start a shell and give it a node name and use the same cookie as above.

```
$ rebar3 as test shell --sname my_dev_node --setcookie MyCookie
```

Once the shell is connected, connect to the GRiSP node. When this is done, you can remotely load modules:

```erlang
(my_dev_node@Host)1> net_adm:ping(my_project@my_grisp_board).
pong
(my_dev_node@Host)2> nodes().
[my_project@my_grisp_board]
```

***TIP:*** Use `r3:do(compile)` in the Rebar shell to recompile and load your module locally, then use `nl/1` to load it remotely. Example:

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

### Pure Erlang

If you want to use just Erlang to connect, use the following command:

```
$ erl -sname my_dev_node -setcookie MyCookie
```

And then connect to the node as you would in the Rebar shell:

```erlang
(my_dev_node@Host)1> net_adm:ping(my_project@my_grisp_board).
pong
(my_dev_node@Host)2> nodes().
[my_project@my_grisp_board]
```