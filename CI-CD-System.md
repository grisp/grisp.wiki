GRiSP CI User Documentation
============================

The GRiSP CI/CD system can be found at https://public.ci.stritzinger.com/ . The guest user has read pivileges on everything.
The system will send back notifications to PRs and indicate success and failure.

What happens after a change to grisp-sofware?
---------------------------------------------

* *grisp-software* runs and builds a new toolchain
* *new-toolchain-otp-VERSION* run, a new RTEMS/OTP executable is built for each Erlang version
* If everything succeeds toolchain is deployed to AWS with *deploy-toolchain-to-s3*

What happens after a change to grisp?
--------------------------------------

* *grisp-REASON-otp-VERSION* run, they build a new OTP and create a simple grisp app.
* If all of them succeed, and something in OTP has changed (drivers, RTEMS...) it is deployed to AWS with *deploy-otp-to-s3*

What happens after a change to rebar3_grisp?
----------------------------------------------

* *rebar3-grisp-REASON-grisp-GRISPVERSION-tools-TOOLSVERSION-build-BUILD-otp-OTPVERSION* are triggered. An attempt is made to deploy a new grispapp with the versions of the libraries. There is a pipeline to build OTP and also one to use the precompiled one from AWS. All combinations of grisp and grisp_tools versions are tested.

What happens after a change to grisp_tools?
----------------------------------------------

* *tools-REASON-grisp-VERSION-rebar-VERSION-build-BUILD-otp-OTPVERSION* are triggered. A Grisp app is built with all combinations of versions, using a prebuilt or a freshly compiled OTP.