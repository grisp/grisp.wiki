1. First OpenOCD need to be built, it is not atomically build with the toolchain:

    ```
    $ cd $GRISP_TOOLCHAIN
    $ make openocd
    ```

2. Build your application and deploy it as usually.

3. Run OpenOCD service:

    ```
    $ sudo $GRISP_TOOLCHAIN/debug/openocd/start-openocd.sh
    ```

4. Reset the board

5. Start GDB with your application binary. This command depends on the version of Erlang used to build it:

    ```
    $ cd $MYAPP
    $ $GRISP_TOOLCHAIN/debug/openocd/start-gdb.sh --args $PWD/_grisp/grisp2/otp/23.3.4.7/install/erts-11.2.2.6/bin/beam.smp erl.rtems -C multi_time_warp -- -mode embedded -home . -pa . -root my app -boot myapp/releases/0.1.0/start
    ```

6. This will take some time for GDB to load all the symbols. When you get to the GDB shell, you can add breakpoints and then continue:

    ```
    (gdb) break erl_main.c:Init
    (gdb) continue
    ```