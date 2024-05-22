_⚠️ Requirements: Before proceeding with this guide, ensure you have set up your development environment and create your application according to [[Setting Up a Development Environment]] and [[Creating Your First GRiSP Application]]._

**📖 Table of content**

- [Deployment](#deployment)
  - [Steps](#steps)
- [Automate Pre- and Post-Tasks](#automate-pre--and-post-tasks)
- [Navigation](#navigation)

# Deployment

Deploying your application to an SD-card is performed by the `rebar3 grisp plugin`. It will download a pre-built Erlang VM for GRiSP and create a standard Erlang release produced by `rebar` which uses this VM.

The application and its release will get deployed to the directory configured in `rebar.config` file at `grisp` → `deploy` → `destination`. 

```
{grisp, [
    ...
    {deploy, [
        {destination, "/tmp/GRISP"}
    ]}
]}.
```

Make sure to update this configuration if necessary to point to your SD card path.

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

_**NOTE:** Make sure the destination path and unmounting method is correct for your operating system, for help setting the destination path correctly, see [Creating Your First GRiSP Application - Creating a New Project](https://github.com/grisp/grisp/wiki/Creating-Your-First-GRiSP-Application#creating-a-new-project) to check where the destination should be._

# Navigation

📚 You can find an index of all our tutorials, guides, and documentation on the [[front page of the wiki|Home]].

🚀 If you have any questions or encounter issues, you can either open an issue [here](https://github.com/grisp/grisp/issues) on GitHub, post on the [GRISP forum](https://erlangforums.com/c/grisp-forum/67),or join the Erlang Slack workspace and start a conversation in the [GRISP channel](https://app.slack.com/huddle/T055DJ9UH/C8DSPE9AP). There, you'll find a community of users and developers ready to assist you with any queries or problems you may have.

| ⬅️ Previous | 🏠 Home | Next ➡️        |
| ----------- | -------- | -------------- |
| [[Creating Your First GRiSP Application]] | [[Wiki Home\|Home]] | [[Connecting over Serial]]|
