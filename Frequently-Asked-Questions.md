### Rebar 3 crashes when deploying my project. What should I do?

Currently there is a bug in Rebar 3 in versions 3.4.7 and later that prevents the same plugin from being included both locally in the project `rebar.config` and globally in `~/.config/rebar3/rebar.config`. To work around this, either use Rebar 3.4.6 or earlier, or remove the plugin in your local project `rebar.config` for now, until the problem is fixed.

More information: https://github.com/erlang/rebar3/pull/1650