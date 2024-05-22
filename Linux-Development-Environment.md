**📖 Table of content**
- [Pre-setup](#pre-setup)
  - [Install all dependencies](#install-all-dependencies)
    - [Ubuntu 16.04](#ubuntu-1604)
    - [Fedora 27](#fedora-27)
  - [Create a new directory where all GRiSP related projects will be stored](#create-a-new-directory-where-all-grisp-related-projects-will-be-stored)
- [Erlang Installation](#erlang-installation)
  - [Frequent problems](#frequent-problems)
- [Rebar3 and GRiSP Rebar Plugin](#rebar3-and-grisp-rebar-plugin)
- [Navigation](#navigation)

# Pre-setup

This instructions have been tested on Ubuntu 16.04 and on Fedora 27. Possibly they also apply to your OS.

## Install all dependencies

### Ubuntu 16.04

```console
sudo apt-get install build-essential git unzip zlib1g-dev bison flex texinfo curl automake autoconf libreadline-dev libncurses-dev libssl-dev libyaml-dev libxslt-dev libffi-dev libtool unixodbc-dev python2.7-dev python-minimal
```

### Fedora 27

```console
sudo dnf install waf xz zlib zlib-devel bison flex texinfo @development-tools gcc-c++ python python2-devel automake autoconf readline-devel ncurses-devel compat-openssl10-devel libyaml-devel libxslt-devel libffi-devel libtool unixODBC-devel
```

## Create a new directory where all GRiSP related projects will be stored

   ```console
   $ mkdir GRiSP && cd GRiSP
   ```

   For the rest of the tutorials, this will be the base directory we work in.

# Erlang Installation

We will compile Erlang our own, to make sure everything is included and on the right version. We use ['asdf'](https://github.com/asdf-vm/asdf) for that purpose.

1. Get it

   ```console
   $ git clone https://github.com/asdf-vm/asdf.git ~/.asdf --branch v0.4.1
   ```

2. Configure `asdf` for your shell. We assume Bash here:

   ```console
   $ echo -e '\n. $HOME/.asdf/asdf.sh' >> ~/.bashrc
   $ echo -e '\n. $HOME/.asdf/completions/asdf.bash' >> ~/.bashrc
   $ source ~/.bashrc
   ```

3. Install Erlang 22.0:

   ```console
   $ asdf plugin-add erlang
   $ asdf install erlang 22.0
   ```

4. Activate Erlang 22.0 for global use:

   ```console
   $ asdf global erlang 22.0
   ```

   If you just want Erlang 22.0 for your GRiSP projects only, you need to activate it locally in each project folder: `asdf local erlang 22.0`.

## Frequent problems

- Install Erlang 24.1 and older require OpenSSL 1.1

# Rebar3 and GRiSP Rebar Plugin

To make it easier to create GRiSP projects, we will install the Rebar 3 plugin globally. This allows us to use the project templates bundled with the plugin.

1. Install Rebar 3.

   ```console
   $ mkdir ~/bin
   $ curl -o ~/bin/rebar3 https://s3.amazonaws.com/rebar3/rebar3
   $ chmod +x ~/bin/rebar3
   ```

   Or you can also [build it yourself](https://github.com/erlang/rebar3). But make sure you build it with an older or equal version of Erlang that you use for your GRiSP projects (currently 22.0), otherwise Rebar will not work since the byte code will be newer than what that Erlang version supports.

2. Create the global Rebar 3 configuration file and enable the Hex package management and GRiSP plugins:

   ```console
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