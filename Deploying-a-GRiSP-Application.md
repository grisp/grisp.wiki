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

```console
$ rebar3 grisp deploy
===> Analyzing applications...
===> Compiling robot
* Using custom OTP (9851f060)
===> Assembling release robot-0.1.0...
===> Release successfully assembled: _build/grisp/rel/robot
* Running pre_script
* Copying release...
* Copying files...
    [robot] erl_inetrc
    [robot] grisp.ini
    [grisp] loader/entries/erlang.conf
    [robot] wpa_supplicant.conf
===> Deployment done
```
:warning: If you experience a crash please read:
[Rebar 3 crashes when deploying my project. What should I do?](https://github.com/grisp/grisp/wiki/Frequently-Asked-Questions#rebar-3-crashes-when-deploying-my-project-what-should-i-do)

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