🖥️ Software prerequisites: This guide assumes a Unix-like environment like Linux or macOS. WSL on Windows might work too if it has USB access. Prior [setup of the development environment](https://github.com/grisp/grisp/wiki/Setting-Up-a-Development-Environment) is required.

🛠️ Equipment prerequisites: This tutorial assumes that you have a **GRISP 2 Board**, a **Micro-B USB cable*** (used for power), and a **SD-Card**.

**📖 Table of content**

- [Prepare your SD card](#prepare-your-sd-card)
- [Creating a New Project](#creating-a-new-project)
- [Adding Code](#adding-code)
- [Navigation](#navigation)

# Prepare your SD card

You should format your SD cards as `FAT32` (not exFAT). Please read this FAQ to know how prepare your SD card before proceding:
[Which file system should the SD card be formatted with?](https://github.com/grisp/grisp/wiki/Frequently-Asked-Questions#which-file-system-should-the-SD-card-be-formatted-with)

# Creating a New Project

Follow these steps to create and configure a new project for your GRiSP board using `rebar3 grisp plugin`.

1. **Navigate to your GRISP projects directory** (on your computer):

   ```console
   $ cd ~/GRiSP
   ```

2. **Run the `rebar3 grisp configure` command**: This command will start a CLI that guides you through the creation of your project.

   ```console
   $ rebar3 grisp configure
   ```

3. **Provide the project details**:
   - App name: Press `<Enter>` to choose default name `robot`.
   - Erlang version: Press `<Enter>` to choose default version `25`.
   - SD Card Path: Type the path where your SD-card is mounted in your operating system. For a FAT32 formatted SD-card with the name `GRISP`, the locations will most likely be:
     - `/Volumes/GRISP` on macOS
     - `/media/GRISP` on Linux is common, but it can vary. Check the details for your distribution.
     - `/tmp/sd_card` if you want to test the deployment locally and copy the files to an SD-card at a later time.
   - Use Network: Type `N` and press `<Enter>`.

   It should look something like this:

   ```console
   $ rebar3 grisp configure
   App name (robot)> % Press <Enter> to choose default value
   Erlang version (25)> 
   SD Card Path (/path/to/SD-card)> /tmp/sd_card
   Use Network ?(y/N)> N
   ```

4. Navigate into the project directory:

   ```console
   $ cd robot
   ```

This creates an empty app from the template, which is all you need to start development and later deploy the application to the GRiSP board itself.

# Adding Code

Let’s add some functionality to your new application using the LEDs on the GRiSP board.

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

   This code will flash both LEDs red for 5 seconds, then switch to a randomly generated pattern on the first LED.

2. Compile your changes locally without issues:

   ```console
   $ rebar3 compile
   ===> Verifying dependencies...
   ===> Compiling robot
   $
   ```

# Navigation

📚 You can find an index of all our tutorials, guides, and documentation on the [[front page of the wiki|Home]].

🚀 If you have any questions or encounter issues, you can either open an issue [here](https://github.com/grisp/grisp/issues) on GitHub, post on the [GRISP forum](https://erlangforums.com/c/grisp-forum/67),or join the Erlang Slack workspace and start a conversation in the [GRISP channel](https://app.slack.com/huddle/T055DJ9UH/C8DSPE9AP). There, you'll find a community of users and developers ready to assist you with any queries or problems you may have.

| ⬅️ Previous | 🏠 Home | Next ➡️        |
| ----------- | -------- | -------------- |
| [[Setting Up a Development Environment]] | [[Home\|Home]] | [[Deploying a GRiSP Application]]|
