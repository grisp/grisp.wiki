# Deployment

Deploying your application to an SD-card is performed by the Rebar 3 GRiSP plugin. It will download a pre-built Erlang VM for GRiSP and create a normal Erlang release produced by Rebar which uses this VM.

1. Make sure the destination folder or SD-card is empty:

   ```
   $ rm -rf /tmp/sd_card/*
   ```

2. Run the `deploy` task in the GRiSP plugin:

   ```
   $ rebar3 grisp deploy --relname robot --relvsn 0.1.0
   ===> [{relname,"robot"},{relvsn,"0.1.0"},{force,false}]
   ===> Verifying dependencies...
   ===> Compiling robot
   ===> Starting relx build process ...
   ===> Resolving OTP Applications from directories:
           GRiSP/robot/_build/grisp/lib
           GRiSP/robot/_grisp/otp/19.3.6/install
           GRiSP/robot/_build/grisp/rel
   ===> Resolved robot-0.1.0
   ===> Including Erts from GRiSP/robot/_grisp/otp/19.3.6/install
   ===> release successfully created!
   ===> Deploying robot-0.1.0 to /tmp/sd_card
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