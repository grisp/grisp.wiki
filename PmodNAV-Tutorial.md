# PmodNAV

The [PmodNAV](https://store.digilentinc.com/pmod-nav-9-axis-imu-plus-barometer/) is a 9-axis IMU plus barometer device, totaling 11 axises (including barometer pressure and temperature sensors). It can be used for positional applications, such as detecting movement, rotation or direction.

> **WARNING!** *PMODs are intended to be connected at startup and never added or removed while the board is being powered on. Doing so may result in damage to the PMOD depending on its specification and build quality. Always power down the board before adding or removing PMODs!*

1. Connect the PmodNAV to a GRiSP board without power. The slot has to be SPI 1 since the PMOD is using the extended 12-pin form factor. Power on the board and access the Erlang shell.

2. Once Erlang and the GRiSP runtime has started, the PMOD drive can be started. If the GRiSP runtime is a dependency of your application, it will already be started when your application is starting up. To add the driver, use the following call:

   ```
   1> grisp:add_device(spi1, pmod_nav).
   {device,spi1,pmod_nav,<0.124.0>,
           #Ref<0.4148633910.4154982401.135288>}
   ```

   If the PMOD is not correctly connected, or a different PMOD is in the designated slot, an error will be thrown.

3. Once the driver is started, the module `pmod_nav` is used to interface with the device:

   ```
   2> pmod_nav:read(acc, [who_am_i]).
   [<<"h">>]
   ```

Since the PmodNAV consists of three different components, each with their own interface, the component you wish to use has to be specified. The three possible components identifiers are:

* `acc` for the accelerometer
* `mag` for the magnetometer
* `alt` for the altimeter

In the read example above, we accessed the accelerometer's `WHO_AM_I` register.

## Accelerometer Data

The accelerometer contains both the accelerometer and the gyro axises of the device. The accelerometer is accessed by using the component `acc` as the first argument to `read/2`.

* To read the accelerometer X, Y and Z axises in G-forces, use:

  ```
  3> pmod_nav:read(acc, [out_x_xl, out_y_xl, out_z_xl]).
  [0.005002000000000001,0.003233,0.9908840000000001]
  ```
  
  In this example, the board is lying flat on a stationary table and thus the Z axis is indicating a force of 1 G while the others are close to zero.

* To read gyro X, Y and Z axises in degrees per second:

  ```
  4> pmod_nav:read(acc, [out_x_g, out_y_g, out_z_g]).
  [1.05,1.33,-1.75]
  ```

  In this example, the board is lying still but there is still some small margin of error in the result. For a rotating board the values would be much higher.

## Magnetometer Data

The accelerometer is accessed by using the component `mag` as the first argument to `read/2`.

* To read magnetometer X, Y and Z axises in gauss:

  ```
  5> pmod_nav:read(mag, [out_x_m, out_y_m, out_z_m]).
  [38.01030000000001,38.01030000000001,38.01030000000001]
  ```

## Altimeter Data

* To read the pressure:

  ```
  6> pmod_nav:read(alt, [press_out]).
  [-2.44140625e-4]
  ```

* To read the temperature:

  ```
  7> pmod_nav:read(alt, [temp_out]).
  [42.49791666666667]
  ```