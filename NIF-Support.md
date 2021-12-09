(_This guide assumes some familiarity with Erlang NIFs._)

Natively Implemented Function (NIF) support for GRiSP is based on statically linked NIFs. They are an internal form of NIFs used in the BEAM and OTP for the `crypto` and `socket` module among other internal modules.

# Requirements

GRiSP supports NIFs in the form of statically linked NIFs only. This is because Erlang on RTEMS cannot load dynamic libraries (which normal NIF usage is based on).

> **Technological Background**
>
> Internally in the GRiSP build tools, we copy C code into the Erlang Runtime System's (ERTS) source directory, and piggyback on the already existing make system for Erlang/OTP by patching the OTP makefiles. The reason we do this is because we have an already existing cross compilation configuration to build Erlang/OTP for the GRiSP platforms, and this way we can easily get custom C code built by the the Erlang make system itself. If we would not do this, we would have to build our own archives and include them with the `--enable-static-nifs=/path/to/my_nif.a` flag manually, including building the NIF code with the RTEMS toolchain outside of Erlang/OTP.

There are some special requirements for statically linked NIFs in GRiSP. They must:

1. Have a main C file named `NAMEOFDRIVER_nif.c`. This file must reside in your application top level folder, under the following path:
   ```
   grisp/<platform>/<version>/build/nifs/NAMEOFDRIVER_nif.c
   ```
   Replace `<platform>` and `<version>` with the target GRiSP platform and OTP version. E.g. `grisp2` and `23`. The GRiSP platform can be one of `grisp2`, `grisp_base` or `common` (which is used for all platforms). OTP version can be a fully specified version number (e.g. `23.3.4.9`), a prefix (e.g. `23.3` or `23`) or `default` (matching any version).

2. Have the C macro `STATIC_ERLANG_NIF` defined to `1` at the top of `NAMEOFDRIVER_nif.c`.

   ```c
   #define STATIC_ERLANG_NIF 1
   
   #include <erl_nif.h>

   ...
   ```

   | :warning: _**Warning!**_ |
   |:-------------------------------|
   | The `STATIC_ERLANG_NIF` macro _must_ be defined before the include of `erl_nif.h`. Otherwise the driver will not become a proper static NIF. |

3. Set the name of the driver and module in the call to `ERL_NIF_INIT` to `NAMEOFDRIVER`.

   If the name of the driver, the Erlang module and the argument to `ERL_NIF_INIT` is not the same, some variation of the following error will occur:

   ```
   1> someothername:hello().
   ** exception error: undefined function someothername:hello/0
   2> =WARNING REPORT==== 1-Jan-1988::00:00:16.776359 ===
   The on_load function for module someothername returned:
   {error,{load_failed,"Failed to load NIF library test: 'file not found'"}}
   ```

   Note that for normal, dynamically loaded NIFs the messages is more accurate (`"Library module name 'test' does not match calling module 'niftest'"`).

4. Have an Erlang module named `NAMEOFDRIVER.erl` (see #3).

# Example

**`src/test.erl`**

```erl
-module(test).

-export([on_load/0]).
-export([hello/0]).

-on_load(on_load/0).

on_load() ->
    ok  = erlang:load_nif(atom_to_list(?MODULE), 0).

hello() -> hello_nif().

hello_nif() ->
    erlang:nif_error("NIF library not loaded").

```

**`grisp/grisp2/nifs/test_nif.c`**

```c
#define STATIC_ERLANG_NIF 1

#include <erl_nif.h>

static ERL_NIF_TERM hello_nif(ErlNifEnv* env, int argc, const ERL_NIF_TERM argv[])
{
    return enif_make_string(env, "Hello world!", ERL_NIF_LATIN1);
}

static ErlNifFunc nif_funcs[] =
{
    {"hello_nif", 0, hello_nif}
};

ERL_NIF_INIT(test, nif_funcs, NULL, NULL, NULL, NULL)
```