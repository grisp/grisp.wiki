# Version 1.0

## Format

The OTP installation is compressed into a single `.tar.gz` archive. The following will be stripped out before creating the archive:

* `erts-*/bin/beam` (since we use `beam.bin`)
* `erts-*/{include,lib,src,man,doc}` folders
* `usr` folder
* `bin/{erl,start_erl,start,epmd}` files
* `lib/*/{src,c_src,examples}` folders (unclear if they're needed to build the release, but probably not)

The following can be investigated to further minimize the size of packages:

* compression of `lib/*` app folders into `.ez` archives (could speed up booting of VM as well)

The file name should be `grisp_otp_build_<VERSION>.tar.gz` where `<VERSION>` is the OTP version string used in `rebar.config` (see [Rebar Configuration](#rebar-configuration)).

## Downloading

### Caching

### Placement

### Rebar Configuration
