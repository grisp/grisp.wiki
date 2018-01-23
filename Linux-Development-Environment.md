# Pre-setup

This instructions have been tested on Ubuntu 16.04 and on Fedora 27. Possibly they also apply to your OS.

## Install all dependencies:

### Ubuntu 16.04

```
sudo apt-get install build-essential git unzip zlib1g-dev bison flex texinfo curl automake autoconf libreadline-dev libncurses-dev libssl-dev libyaml-dev libxslt-dev libffi-dev libtool unixodbc-dev python2.7-dev python-minimal
```

Install the Waf build tool

   ```
   $ mkdir ~/bin 
   $ curl -o ~/bin/waf https://waf.io/waf-2.0.2
   $ chmod +x ~/bin/waf
   ```

### Fedora 27

```
sudo dnf install waf xz zlib zlib-devel bison flex texinfo @development-tools gcc-c++ python python2-devel automake autoconf readline-devel ncurses-devel compat-openssl10-devel libyaml-devel libxslt-devel libffi-devel libtool unixODBC-devel
```


## Create a new directory where all GRiSP related projects will be stored:

   ```
   $ mkdir GRiSP && cd GRiSP
   ```

   For the rest of the tutorials, this will be the base directory we work in.

# Erlang

We will compile Erlang our own, to make sure everything is included and on the right version. We use ['asdf'](https://github.com/asdf-vm/asdf) for that purpose.

1. Get it
   ```
   $ git clone https://github.com/asdf-vm/asdf.git ~/.asdf --branch v0.4.1
   ```

2. Configure `asdf` for your shell. We assume Bash here:

   ```
   $ echo -e '\n. $HOME/.asdf/asdf.sh' >> ~/.bashrc
   $ echo -e '\n. $HOME/.asdf/completions/asdf.bash' >> ~/.bashrc
   $ source ~/.bashrc
   ```

3. Install Erlang 20.2:

   ```
   $ asdf plugin-add erlang
   $ asdf install erlang 20.2
   ```

4. Activate Erlang 20.2 for global use:

   ```
   $ asdf global erlang 20.2
   ```

   If you just want Erlang 20.2 for your GRiSP projects only, you need to activate it locally in each project folder: `asdf local erlang 20.2`.

# Toolchain

1. Clone the GRiSP toolchain:

   ```
   $ git clone https://github.com/grisp/grisp-software.git
   $ cd grisp-software
   ```

2. Build the GRiSP toolchain.

   ```
   $ ./build/build.sh
   ```

   ☕️ Time to brew yourself a hot beverage! This build will take a long time on most machines, so have patience.

Once the toolchain is built, you can leave it in that folder. We will see later how we use it when creating a GRiSP project.

# Rebar 3 and GRiSP Rebar Plugin

To make it easier to create GRiSP projects, we will install the Rebar 3 plugin globally. This allows us to use the project templates bundled with the plugin.

1. Install Rebar 3.
   
   ```
   $ mkdir ~/bin
   $ curl -o ~/bin/rebar3 https://s3.amazonaws.com/rebar3/rebar3
   $ chmod +x ~/bin/rebar3
   ```

   Or you can also [build it yourself](https://github.com/erlang/rebar3). But make sure you build it with an older or equal version of Erlang that you use for your GRiSP projects (currently 20.2), otherwise Rebar will not work since the byte code will be newer than what that Erlang version supports.

2. Create the global Rebar 3 configuration file and enable the Hex package management and GRiSP plugins:

   ```
   $ mkdir -p ~/.config/rebar3
   ```

   Enter the following content in `~/.config/rebar3/rebar.config` (or add to the plugin list if it already exists):

   ```erlang
   {plugins, [
       rebar3_hex,
       rebar3_grisp
   ]}.
   ```

3. List the available plugins to confirm the installation worked:

   ```
   $ rebar3 plugins list
   --- Global plugins ---
   rebar3_hex
   rebar3_grisp
   
   $
   ```