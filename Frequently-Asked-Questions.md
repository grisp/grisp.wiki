### Rebar 3 crashes when deploying my project. What should I do?

Currently there is a bug in Rebar 3 in versions 3.4.7 and later that prevents the same plugin from being included both locally in the project `rebar.config` and globally in `~/.config/rebar3/rebar.config`. To work around this, either use Rebar 3.4.6 or earlier, or remove the plugin in your local project `rebar.config` for now, until the problem is fixed.

More information: https://github.com/erlang/rebar3/pull/1650

### Can I run Elixir applications on GRiSP?

Yes, you can. GRiSP runs a normal Erlang VM on the hardware and nothing prevents it from executing Elixir and Elixir applications (since they compile to Erlang byte code). 

Currently, there is no tooling to help you deploy Elixir applications. A release created with Elixir that uses the Rebar 3 built Erlang Run-Time System (ERTS) should work out of the box. See [Build OTP for GRiSP](https://github.com/grisp/rebar3_grisp#build-otp-for-grisp) in the [`rebar3_grisp` plugin README](https://github.com/grisp/rebar3_grisp).