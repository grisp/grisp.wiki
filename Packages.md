# Version 1.0

## Format

The OTP installation is compressed into a single `.tar.gz` archive. The following will be stripped out before creating the archive:

* `erts-*/bin/beam` (since we use `beam.bin`) *peer: I would keep that since it contains the debug symbols if needed*
* `erts-*/{include,lib,src,man,doc}` folders
* `usr` folder
* `bin/{erl,start_erl,start,epmd}` files
* `lib/*/{src,c_src,examples}` folders (unclear if they're needed to build the release, but probably not)

The following can be investigated to further minimize the size of packages:

* compression of `lib/*` app folders into `.ez` archives (could speed up booting of VM as well) *peer: would do that later after we verified it really speeds up booting)*

The file name should be `grisp_otp_build_<VERSION>.tar.gz` where `<VERSION>` is the OTP version string used in `rebar.config` (see [Rebar Configuration](#rebar-configuration)).

*peer: shouldn’t this also depend on at least the grisp app version too?  Another possibility would be to have a hash over all files that would be copied into otp (e.g. sorted and makng sure the filenames are hashed too, and the hash being done using a defined order over the files e.g. sorted path names)*

## Downloading

Archives will be put on an DigitalOcean Spaces bucket and be publicly available via HTTP/HTTPS. The address for a packages will be `https://endpoint.example.com/packages/otp/build/grisp_otp_build_<VERSION>.tar.gz`.

### Rebar Configuration

The Rebar configuration semantics are changed to allow for package downloads to be the default. The toolchain path is moved into a `build` key, and only if this key exists a source build will be performed. If it doesn't exist, the version configured for OTP will be used to download the right package.

Example:

```erlang
{grisp, [
    {otp, [{version, "20.2"}]},
    {deploy, [{destination, "/Volumes/GRISP"}]},
    {build, [ % Source only built if this exists
        {toolchain, [{directory, "PATH/TO/TOOLCHAIN"}]}
    ]}
]}.
```

### Caching

Once the packages is downloaded, it is to be placed in `$HOME/.cache/grisp/packages/otp/build/grisp_otp_build_<VERSION>.tar.gz`. If a package already exists when downloading, an MD5 sum should be calculated for the existing cached package and used in the `ETag` header when requesting the same package version from the repository. If the packages is newer in the repository, a new version should be downloaded and replace the current cached one.

### Placement

Packages should be extracted from the cache to the `_grisp/otp/<VERSION>/package` folder. If the folder already exists, it should only be replaced with a new extraction if the folder modification time is older than the cached archive.

The `deploy` task should be updated to figure out if OTP is built from source or from package and use the correct folder when creating the release.

## Plug-In Behavior

The `deploy` task should be enhanced to automatically download the archived OTP build. If building from source is configured, the `deploy` plugin should fail if there is no OTP install in `_grisp/otp/<VERSION>/install` and require running `rebar3 grisp build` manually before.