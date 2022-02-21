| :no_entry_sign: _**Outdated!**_ |
|:--------------------------------|
| This page is out of date.       |


# What's Next

These are features that we will be working on next, most likely in the coming 3-9 months timeframe.

* ~~**Support for Erlang 20+**~~

  Status: **DONE** We are on 20.2 and supporting crypto.

  Currently we only support 19.3 because that what we initially built. We have a few general modifications to the make system for Erlang and some added cross-compilation support for RTEMS as a target that we want to merge with Erlang/OTP. This will make it easier to support newer versions of Erlang in the futures as well.

* **Elixir Support**

  Status: _Tested. We have verified it is possible to run Elixir software on GRiSP, but no tooling exists yet._

  We want first-class support for running Elixir applications on GRiSP. A Mix plug-in is planned that will create Elixir releases deployable on GRiSP. The GRiSP board will boot into an Elixir shell. To do this, we need to make a common library that builds and deploys GRiSP application, that is used by both the Rebar 3 and Mix plug-ins.

* **Pre-built Binaries**

  We want to offer pre-built binary packages for both the toolchain and the Erlang VM which will make it easier to start using the GRiSP board and speed up development for users. The most important part is hosting pre-built packages of the toolchain since this takes a incredibly long time to build and after release will not change that often. This will also make it easy for us to point to specific supported versions. We eventually want to do the same for the Erlang VM itself, as long as you are not building any custom drivers (which needs to be built into the VM executable itself since RTEMS cannot run more than one executable).

  To make this work we need to have a reliable build infrastructure, both on the tooling side and on server side. The tooling needs to figure out for a project, which version to use and to make a custom build in case custom drivers are included. On the server side we need to build the versions for various platforms, and serve the correct versions to users.

# For the Future

These are features that we want to do, and that are on our backlog, but with no set date. In general, they have a lower priority than the features above (or are wildly more complex).

* **Erlang RTEMS library**

  We want to have even more control over the board and fully utilize capabilities RTEMS provides to us. An Erlang library should give access to the RTEMS shell and more OS functions like reboot and shutdown. Also operating system information such as CPU und memory usage will be accessible.

* **Deploy Over Network**

  At the moment it is possible to reload single modules over the network via normal distributed Erlang or to deploy applications onto an SD card and restart the board manually. It should be easy to deploy applications over the network, preferably with appup/relup support and integration into our Rebar 3 plug-in.