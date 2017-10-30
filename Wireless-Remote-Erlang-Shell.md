# Configuration


## Rebar Configuration

Add the Erlang implementation of EPMD as a dependency to you GRiSP project:

```erlang
{deps, [
    grisp,
    {epmd, ?URL}
]}.
```

You also need to include EPMD into the release:

```erlang
{relx, [
    {release, {my_project, "0.1.0"}, [{epmd, none}, robot]}
]}.
```

## Erlang Network Configuration

Next, we need to add the necessary overlay files to the `grisp` folder so that they are copied to the SD-card. We need to add an `erl_inetrc` file to override Erlang's Inet settings. We also need to override the default `grisp.ini` file to start Erlang correctly with the right parameters.

Create a new file at `grisp/grisp_base/files/erl_inetrc` with the contents:

```erlang
%--- Erlang Inet Configuration -------------------------------------------------

% Add hosts
{host, {X,X,X,X}, ["Host"]}.

% Do not monitor the hosts file
{hosts_file, ""}.

% Disable caching
{cache_size, 0}.

% Specify lookup method
{lookup, [file, native]}.
```

where `{X,X,X,X}` is replaced with the IP-number of your development host that you want to connect to (e.g. `{192,168,1,103}`) and `"Host"` is replaced with the hostname of that machine (e.g. `"MyLaptop"`).

Create the file `grisp/grisp_base/files/grisp.ini.mustache` with the following contents:

```ini
[boot]
image_path = /media/mmcsd-0-0/{{release_name}}/erts-{{erts_vsn}}/bin/beam.bin

[erlang]
args = erl.rtems -- -home . -pa . -root {{release_name}} -boot {{release_name}}/releases/{{release_version}}/{{release_name}} -internal_epmd epmd_sup -kernel inetrc "./erl_inetrc" -sname {{release_name}} -setcookie MyCookie

[network]
ip_self = dhcp
wlan = enable
hostname = my_grisp_board
```

Replace `MyCookie` with a cookie that you want to use, and set a `hostname` under `[network]`.

# Deploy

Deploy your release as usual:

```sh
$ rebar3 grisp deploy -n my_project -v 0.1.0
```

This should copy the new files to the SD-card, and include EPMD as a dependency in the release.