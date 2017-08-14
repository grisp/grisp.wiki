# Supported Types of C Code

* OTP Patches
  * `erl_main.c`
* Drivers
* NIFs
* Other C code
* External libraries

# Directory Structure

## Application Directory Tree

```sh
src/
  module.erl
grisp/
  common/
    drivers/
      i2c_drv.c
  $PLATFORM/
    files/ # -> GRiSP root
      example.file
    nifs/  # -> erts/emulator/nifs/common/...
      my_nif.c
    drivers/ # -> erts/emulator/drivers/unix/
      spi_drv.c
    sys/ # -> erts/emulator/sys/unix/
      mycode.c
      erl_main.c
```

## Types of Applications

* GRiSP Runtime
* Your Application
* Dependencies
