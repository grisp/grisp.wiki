All instructions on this page are expected to be performed in a terminal, such as Terminal.app that comes with macOS.

# Pre-setup

We will use Homebrew as package manager for macOS, to simplify installation of common tools. You can of course use a different package manager or install the tools manually if you prefer.

1. Install macOS Command Line Developer Tools. Run the following command and wait for a popup asking you to install the command line tools:

   ```
   $ xcode-select --install
   xcode-select: note: install requested for command line developer tools
   $
   ```

2. [Install Homebrew](https://brew.sh) (if not already installed):

   ```
   $ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
   ```

3. Create a new directory where all GRiSP related projects will be stored:

   ```
   $ mkdir GRiSP && cd GRiSP
   ```

   For the rest of the tutorials, this will be the base directory we work in.

# Erlang

We will use both [`kerl`](https://github.com/kerl/kerl) and [`asdf`](https://github.com/asdf-vm/asdf) to install Erlang via the [`asdf-kerl`](https://github.com/eproxus/asdf-kerl) plugin.

1. Install `kerl` and `asdf`:

   ```
   $ brew install kerl asdf
   ```

2. Configure `asdf` for your shell. We assume Bash here (instructions for other shells):

   ```
   $ echo -e 'source /usr/local/opt/asdf/asdf.sh' >> ~/.bashrc
   $ echo -e 'source /usr/local/etc/bash_completion.d/asdf.bash' >> ~/.bashrc
   $ source ~/.bashrc
   ```

2. Install the `asdf-kerl` plugin:

   ```
   $ asdf plugin-add erlang https://github.com/eproxus/asdf-kerl
   ```

3. Install wxMac to get wxWidgets working with Erlang:

   ```
   $ brew install wxmac
   ```

4. Install Erlang 19.3:

   ```
   $ asdf install erlang 19.3
   ```

   You can safely ignore the Java popups. Installing Java is only needed to get the Java bindings for Erlang which we will not need.

5. Activate Erlang 19.3 for global use:

   ```
   $ asdf global erlang 19.3
   ```

   If you just want to this version Erlang 19.3 for your GRiSP projects, you need to activate it locally in each project folder: `asdf local erlang 19.3`.

# Toolchain

1. Install the toolchain dependencies:

   ```
   $ brew install xz
   ```

2. Install the Waf build tool. If you installed Homebrew above, `/usr/local/bin` is writable and on the path already:

   ```
   $ curl -o /usr/local/bin/waf https://waf.io/waf-2.0.2
   $ chmod +x /usr/local/bin/waf
   ```

3. Clone the GRiSP toolchain:

   ```
   $ git clone https://github.com/grisp/grisp-software.git
   $ cd grisp-software
   $ git checkout grisp_base-1.2-beta
   ```

4. Build the GRiSP toolchain.

   ***NOTE***: On macOS 10.13, it is not possible to build GDB as part of the toolchain. Edit the `rtems-source-builder/rtems/config/4.12/rtems-default.bset` file and comment out the line containing GDB to disable building it. See https://github.com/grisp/grisp-software/issues/17

   Enter the `grisp-software` directory and start the build script:   

   ```
   $ cd grisp-software
   $ ./build/build.sh
   ```

   ☕️ Time to brew yourself a hot beverage! This build will take a long time on most machines, so have patience.

Once the toolchain is built, you can leave it in that folder. We will see later how we use it when creating a GRiSP project.

# Rebar 3 and GRiSP Rebar Plugin

To make it easier to create GRiSP projects, we will install the Rebar 3 plugin globally. This allows us to use the project templates bundled with the plugin.

1. Install Rebar 3. We use the same location as for `was`:

   ```
   $ curl -o /usr/local/bin/rebar3 https://s3.amazonaws.com/rebar3/rebar3
   $ chmod +x /usr/local/bin/rebar3
   ```

2. Create the global Rebar 3 configuration file and enable the Hex package management and GRiSP plugins:

   ```
   $ mkdir -p ~/.config/rebar3
   $ touch ~/.config/rebar3/rebar.config
   $ open -a TextEdit ~/.config/rebar3/rebar.config
   ```

   Enter the following content for `rebar.config` (or add to the plugin list if it already exists):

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