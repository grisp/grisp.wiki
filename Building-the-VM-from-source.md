To build a VM from source you need the following pre-requisites:

1. An installation of the [GRiSP toolchain](https://github.com/grisp/grisp-software).

## Steps

1. To tell the Rebar 3 GRiSP plug-in that we want to build from source, we need to add a `build` key to the GRiSP section. We also need to configure which directory our toolchain exists in. Add the path to the toolchain installation in `rebar.config` under `grisp` → `build` → `toolchain` → `directory`:

   ```erlang
   % ...

   {grisp, [
       % ...
       {build, [
           {toolchain, [
               {directory, "/PATH/TO/GRiSP/grisp-software/rtems-install/rtems-4.12"}
           ]}
       ]}.

   % ...
   ```

   The path `"/PATH/TO/GRiSP/grisp-software/rtems-install/rtems-4.12"` needs to point to where you have your toolchain installed with the sub path `/rtems-install/rtems-4.12` added on. Because of how the toolchain works currently, the path has to be a full path (e.g. starting with `/Users/you/GRiSP` on macOS or `/home/you/GRiSP` on Linux)

2. The next step is to build Erlang for the GRiSP board itself:

   ```
   $ rebar3 grisp build
   ===> Verifying dependencies...
   ===> Checking out Erlang/OTP 20.2
   * Cloning...  (this may take a while)
   ===> Preparing GRiSP code
   * Copying C code...
   * Patching OTP...
   ===> Building
   * Running autoconf...
   * Running configure...  (this may take a while)
   * Building...  (this may take a while)
   * Installing...
   ===> Done
   $ 
   ```