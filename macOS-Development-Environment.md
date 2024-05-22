_All instructions on this page are expected to be performed in a terminal, such as Terminal.app that comes with macOS._

**📖 Table of content**

- [Pre-setup](#pre-setup)
- [Erlang Installation](#erlang-installation)
  - [Frequent problems](#frequent-problems)
- [Rebar3 and GRiSP Rebar Plugin](#rebar3-and-grisp-rebar-plugin)
- [Navigation](#navigation)

# Pre-setup

We will use Homebrew as package manager for macOS, to simplify installation of common tools. You can of course use a different package manager or install the tools manually if you prefer.

1. Install macOS Command Line Developer Tools by running the following command and waiting for a popup asking you to install the command line tools:

   ```console
   $ xcode-select --install
   xcode-select: note: install requested for command line developer tools
   $
   ```

2. [Install Homebrew](https://brew.sh) (if not already installed):

   ```console
   $ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
   ```

3. Create a new directory where all GRiSP-related projects will be stored:

   ```console
   $ mkdir GRiSP && cd GRiSP
   ```

   For the rest of the tutorials, this will be the base directory we work in.

# Erlang Installation

We will use [`asdf`](https://github.com/asdf-vm/asdf) to install Erlang via the [`asdf-erlang`](https://github.com/asdf-vm/asdf-erlang) plugin.

1. Install `asdf`:

   ```console
   $ brew install asdf
   ```

2. Configure `asdf` for your shell. We assume Bash and Homebrew here ([instructions for other shells](https://github.com/asdf-vm/asdf#setup)):

   ```console
   $ echo -e 'source /usr/local/opt/asdf/asdf.sh' >> ~/.bashrc
   $ echo -e 'source /usr/local/etc/bash_completion.d/asdf.bash' >> ~/.bashrc
   $ source ~/.bashrc
   ```

2. Install the `asdf-erlang` plugin:

   ```console
   $ asdf plugin-add erlang
   ```

3. _(optional)_ Install wxMac to get wxWidgets working with Erlang:

   ```console
   $ brew install wxmac
   ```

4. Install Erlang 22.0 (or the latest minor version by checking `asdf list-all erlang`):

   ```console
   $ asdf install erlang 22.0
   ```

   _Note: You can safely ignore the Java popups. Installing Java is only needed to get the Java bindings for Erlang which we will not need.

5. Activate Erlang 22.0 for global use:

   ```console
   $ asdf global erlang 22.0
   ```

   If you just want Erlang 22.0 for your GRiSP projects only, you need to activate it locally in each project folder: `asdf local erlang 22.0`.

## Frequent problems

- Install [Erlang 24.1 and older require OpenSSL 1.1](https://github.com/erlang/otp/issues/4577#issuecomment-925962048)

# Rebar3 and GRiSP Rebar Plugin

To make it easier to create GRiSP projects, we will install the Rebar3 plugin globally. This allows us to use the project templates bundled with the plugin.

1. Install Rebar 3. If you installed Homebrew above, `/usr/local/bin` is writable and on the path already:

   ```console
   $ curl -o /usr/local/bin/rebar3 https://s3.amazonaws.com/rebar3/rebar3
   $ chmod +x /usr/local/bin/rebar3
   ```

2. Create the global Rebar3 configuration file and enable the Hex package management and GRiSP plugins:

   ```console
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

   ```console
   $ rebar3 plugins list
   --- Global plugins ---
   rebar3_hex
   rebar3_grisp
   
   $
   ```

# Navigation

📚 You can find an index of all our tutorials, guides, and documentation on the [[front page of the wiki|Home]].

🚀 If you have any questions or encounter issues, you can either open an issue [here](https://github.com/grisp/grisp/issues) on GitHub, post on the [GRISP forum](https://erlangforums.com/c/grisp-forum/67),or join the Erlang Slack workspace and start a conversation in the [GRISP channel](https://app.slack.com/huddle/T055DJ9UH/C8DSPE9AP). There, you'll find a community of users and developers ready to assist you with any queries or problems you may have.

| ⬅️ Previous | 🏠 Home | Next ➡️        |
| ----------- | -------- | -------------- |
| [[Setting Up a Development Environment]] | [[Home\|Home]] | [[Creating Your First GRiSP Application]]|
