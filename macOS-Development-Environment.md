All instructions on this page are expected to be performed in a terminal, such as Terminal.app that comes with macOS.

# Pre-setup

We will use Homebrew as package manager for macOS, to simplify installation of common tools. You can of course use a different package manager or install the tools manually if you prefer.

1. Install macOS Command Line Developer Tools:

   ```
   $ xcode-select --install
   ```

2. [Install Homebrew](https://brew.sh) (if not already installed):

   ```
   $ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
   ```

# Erlang

We will use both 

# Toolchain

2. Create a new directory where all GRiSP related projects will be stored:

   ```
   $ mkdir GRiSP && cd GRiSP
   ```

4. Install the toolchain dependencies:

   ```
   $ brew install xz
   ```

5. Install the Waf build tool. If you installed Homebrew above, `/usr/local/bin` is writable and on the path already:

   ```
   $ curl -o /usr/local/bin/waf https://waf.io/waf-2.0.2
   $ chmod +x /usr/local/bin/waf
   ```

6. Clone the GRiSP toolchain:

   ```
   $ git clone https://github.com/grisp/grisp-software.git
   ```

7. Build the GRiSP toolchain.

   ***NOTE***: On macOS 10.13, it is not possible to build GDB as part of the toolchain. Edit the `rtems-source-builder/rtems/config/4.12/rtems-default.bset` file and comment out the line containing GDB to disable building it. See https://github.com/grisp/grisp-software/issues/17

   Enter the `grisp-software` directory and start the build script:   

   ```
   $ cd grisp-software
   $ ./build/build.sh
   ```

   ☕️ Time to brew yourself a hot beverage! This build will take a long time on most machines, so have patience.

Once the toolchain is built, you can leave it in that folder. We will see later how we use it when creating a GRiSP project.