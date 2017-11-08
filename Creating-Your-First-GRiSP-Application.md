# Creating a New Project

1. First, we create a new project using the GRiSP application template in the directory created in the previous tutorials. We will use the name `robot` for the project in this tutorial. The destination path `/tmp/sd_card` should be replaced with where your SD-card is mounted in your operating system. For a FAT32 formatted SD-card with the name `GRISP` the locations will be:

   * On macOS it will be `/Volumes/GRISP`
   * On Linux it varies, but `/media/GRISP` is common. Check the details for your distribution.
   
   It also works fine with using `/tmp/sd_card` which lets you to test the deployment locally and allows you to copy the files to an SD-card at a later time.

   ```
   $ cd ~/GRiSP
   $ rebar3 new grispapp name=robot dest=/tmp/sd_card
   ===> Writing robot/src/robot.erl
   ===> Writing robot/src/robot_sup.erl
   ===> Writing robot/src/robot.app.src
   ===> Writing robot/rebar.config
   ===> Writing robot/.gitignore
   ===> Writing robot/LICENSE
   ===> Writing robot/README.md
   $ cd robot
   ```

2. Add the path to the toolchain installation in `rebar.config`

   ```erlang
   {deps, [grisp]}.

   {plugins, [rebar3_grisp]}.

   {erl_opts, [debug_info]}.

   {grisp, [
       {otp_release, "19"},
       {deploy, [
           {destination, "/tmp/sd_card"}
       ]},
       {toolchain, [
           {root, "/PATH/TO/GRiSP/grisp-software/rtems-install/rtems-4.12"}
       ]}
   ]}.

   {relx, [
       {release, {robot, "0.1.0"}, [robot]}
   ]}.
   ```

   The path `"/PATH/TO/GRiSP/grisp-software/rtems-install/rtems-4.12"` needs to point to where you have your toolchain installed with the sub path `/rtems-install/rtems-4.12` added on. Because of how the toolchain works currently, the path has to be a full path (e.g. starting with `/Users/you/GRiSP` on macOS or `/home/you/GRiSP` on linux) 

3. The next step is to build Erlang for the GRiSP board itself:

   ```
   $ rebar3 grisp build
   ===> Verifying dependencies...
   ===> Checking out Erlang/OTP 19.3.6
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

This is all that is needed to start development and later deploy the application to the GRiSP board itself.

# Adding Code

Let us create an application that uses the color LEDs already present on the board.

1. Edit `src/robot.erl` to contain the following:

   ```erlang
   % @doc robot public API.
   % @end
   -module(robot).

   -behavior(application).

   % Callbacks
   -export([start/2]).
   -export([stop/1]).

   %--- Callbacks -----------------------------------------------------------------

   start(_Type, _Args) ->
       {ok, Supervisor} = robot_sup:start_link(),
       LEDs = [1, 2],
       [grisp_led:flash(L, red, 500) || L <- LEDs],
       timer:sleep(5000),
       grisp_led:off(2),
       Random = fun() ->
           {rand:uniform(2) - 1, rand:uniform(2) -1, rand:uniform(2) - 1}
       end,
       grisp_led:pattern(1, [{100, Random}]),
       {ok, Supervisor}.

   stop(_State) -> ok.
   ```

   This will flash both LED red for 5 seconds, then switch to a randomly generated pattern on the first LED.

2. Make sure your changes compile without issues locally:

   ```
   $ rebar3 compile
   ===> Verifying dependencies...
   ===> Compiling robot
   $
   ```