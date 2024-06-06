# Toolchain

## Pre-Built Toolchains

All prebuilt toolchains we provide are compiled for x86 processors. We will add Arm64 prebuilts in future.

The easiest way to use our toolchain is through docker. 
Setting the following entry in the `rebar.config` will delegate to a container the build commands.
Please make sure your docker deamon is running.
   ```erlang
   % ...

   {grisp, [
       % ...
       {build, [
           {toolchain, [
               {docker, "grisp/grisp2-rtems-toolchain"}
           ]}
       ]}.
   % ...
   ```
We also have a couple of pre-compiled toolchains if you do not want to use docker.

* [Linux](https://grisp.s3.amazonaws.com/platforms/grisp2/toolchain/grisp2-rtems-toolchain_Linux_5.15.0-1041-azure_3771738875665c6c56fd6b79d2dd3f9b364d0748.tar.gz)
* [macOS](https://grisp.s3.amazonaws.com/platforms/grisp2/toolchain/grisp2-rtems-toolchain_macOS_11.6.3_3122986b9cd7073f42f1387f3981c812a2909b68.tar.gz)

These can be extracted to any directory and configured as described in the [Use](#use) section.

## Build From Source

To build a VM from source you need an installation of the [GRiSP2 toolchain](https://github.com/grisp/grisp2-rtems-toolchain).

Please refer to the main page repository [README](https://github.com/grisp/grisp2-rtems-toolchain/blob/master/README.md) and follow the instrutions on how to build.

☕️ Time to brew yourself a hot beverage! This build will take a long time on most machines, so have patience.

Once the toolchain is built, you can leave it in that folder. We will see later how we use it when creating a GRiSP project.

# Use

1. To tell the Rebar 3 GRiSP plug-in that we want to build from source, we need to add a `build` key to the GRiSP section. We also need to configure which directory our toolchain exists in. Add the path to the toolchain installation in `rebar.config` under `grisp` → `build` → `toolchain` → `directory`:

   ```erlang
   % ...

   {grisp, [
       % ...
       {build, [
           {toolchain, [
               {directory, "/PATH/TO/GRiSP/TOOLCHAIN"}
                % Or if you choose to use docker
               {docker, "grisp/grisp2-rtems-toolchain"}
                % `directory` has precedence over `docker`
           ]}
       ]}.

   % ...
   ```

   The path `"/PATH/TO/GRiSP/TOOLCHAIN"` needs to point to the root folder where you have your toolchain installed. Because of how the toolchain works currently, the path has to be a full path (e.g. starting with `/Users/you/GRiSP` on macOS or `/home/you/GRiSP` on Linux).

2. The next step is to build Erlang for the GRiSP board itself:

   ```
   $ rebar3 grisp build
   ===> Verifying dependencies...
   ===> Checking out Erlang/OTP 21.0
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