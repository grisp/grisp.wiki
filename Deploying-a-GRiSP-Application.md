# Deployment

Deploying your application to an SD-card is performed by the Rebar 3 GRiSP plugin. It will download a pre-built Erlang VM for GRiSP and create a normal Erlang release produced by Rebar which uses this VM.

The application and its release will get deployed to the directory configured in `grisp` → `deploy` → `destination`:

```
{grisp, [
    ...
    {deploy, [
        {destination, "/tmp/GRISP"}
    ]}
]}.
```

| :information_source: _**Tip**_ |
|:-------------------------------|
| Use a local temporary directory to deploy to while testing, and when it works switch to the SD card path. |

## Steps

1. Make sure the destination folder or SD-card is empty:

   ```
   $ rm -rf /tmp/sd_card/*
   ```

2. Run the `deploy` task in the GRiSP plugin:

   ```
   $ rebar3 grisp deploy -n robot -v 0.1.0
   ===> Verifying dependencies...
   ===> [{relname,"robot"},{relvsn,"0.1.0"},{force,false}]
   * Downloading prebuilt OTP package
   * Cached file is up to date
   * Current package up to date
   ===> Verifying dependencies...
   ===> Compiling foobar
   ===> Starting relx build process ...
   ===> Resolving OTP Applications from directories:
             foobar/_build/grisp/lib
             ~/.cache/grisp/packages/otp/build/grisp_otp_build_20.2_130a2bff8b12eef72c7fac699b012e81c33bcb49cc2318706e9f07e0b4a4726
             foobar/_build/grisp/rel
   ===> Resolved foobar-0.1.0
   ===> Including Erts from ~/.cache/grisp/packages/otp/build/grisp_otp_buld_20.2_130a2b8ff8b12eef72c7fac699b012e81c33bcb49cc2318706e9f07e0b4a4726
   ===> release successfully created!
   ===> Deploying foobar-0.1.0 to /Volumes/GRISP
   * Copying files...
   * Copying release...
   ```

3. Unmount the SD-card.

   * On macOS, use `diskutil unmount /Volumes/GRISP`
   * On Linux, use `umount /media/GRISP` (make sure to use the right path for your distribution)

# Automate Pre- and Post-Tasks

You can automate the cleaning of the SD-card and the unmounting by using the the `pre_script` and `post_script` settings.

In `rebar.config` under the GRiSP deploy section, change it to look like the following:

```erlang
{grisp, [
    % ...
    {deploy, [
        {pre_script, "rm -rf /Volumes/GRISP/*"},
        {destination, "/Volumes/GRISP"},
        {post_script, "diskutil unmount /Volumes/GRISP"}
    ]}
    % ...
}
```

This will clear the SD-card as preparation and unmount after the deployment is finished.

***NOTE:*** Make sure the destination path and unmounting method is correct for your operating system, see [Creating Your First GRiSP Application - Creating a New Project](https://github.com/grisp/grisp/wiki/Creating-Your-First-GRiSP-Application#creating-a-new-project).

# Next Step

Continue with the guide [[Connecting over Serial]].