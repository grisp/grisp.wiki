🛠️ _This tutorial assumes that you have a GRiSP 2 Board, a Micro-B USB cable for power and data transmission, and the PmodNav._

**📖 Table of content**

- [Pmod](#pmod)
  - [PmodNAV](#pmodnav)
    - [Setup](#setup)
    - [PmodNav Components](#pmodnav-components)
      - [Accelerometer Data (Acceloremeter \& Gyro)](#accelerometer-data-acceloremeter--gyro)
      - [Magnetometer Data](#magnetometer-data)
      - [Altimeter Data](#altimeter-data)
- [Navigation](#navigation)

# Pmod

A Peripheral Module (Pmod) is a small, add-on board that you can plug into a bigger development board (like a GRiSP board) to give it extra features. In this tutorial, we will discuss how to use a Pmod with the GRiSP board: specifically, we will use the Pmod NAV as an example. If you want to follow this tutorial using a different PMOD, please refer to the [documentation](https://hexdocs.pm/grisp/).

> ⚠️ __WARNING!__ PMODs are intended to be connected at startup and never added or removed while the board is being powered on. Doing so may result in damage to the PMOD depending on its specification and build quality. Always power down the board before adding or removing PMODs!

## PmodNAV

The [PmodNAV](https://store.digilentinc.com/pmod-nav-9-axis-imu-plus-barometer/) contains:

- **9-axis inertial measurement unit (IMU)**: Includes an **accelerometer**, **gyroscope** (measures rotation speed), and **magnetometer** (determines direction).
- **Barometer**: Includes a **pressure sensor** (measures atmospheric pressure) and **temperature sensor** (measures ambient temperature).

Some use cases of the PmodNAV can be applications where you need to track movement, orientation, or environmental conditions.

### Setup

1. Connect the PmodNAV to a GRiSP board **without powering it on**. Ensure it's inserted into the `SPI2` slot due to the extended 12-pin form factor.

2. Power on the GRiSP board.

3. Access the Erlang shell on the GRiSP board by either [connecting over a serial interface](https://github.com/grisp/grisp/wiki/Connecting-over-Serial) or [remotely connecting via your PC's Erlang shell](https://github.com/grisp/grisp/wiki/Connecting-over-WiFI-and-Ethernet#remote-shell).

4. Once Erlang and the GRiSP runtime has started, the PMOD drive can be started. To manually start the driver, execute the following command:

  ```erlang
  1> grisp:add_device(spi2, pmod_nav).
   {device,spi1,pmod_nav,<0.124.0>,
           #Ref<0.4148633910.4154982401.135288>}
   ```

  Upon successful initiation, you'll receive confirmation of the device being added. If the PMOD is not correctly connected, or a different PMOD is in the designated slot, an error will be thrown.

5. Once the driver is started, the module `pmod_nav` is used to interface with the device:

   ```erlang
   2> pmod_nav:read(acc, [who_am_i]).
   [<<"h">>]
   ```

### PmodNav Components

Since the PmodNAV consists of three different components, each with their own interface, the component you wish to use has to be specified. The three possible components identifiers are:

- `acc` for the accelerometer.
- `mag` for the magnetometer.
- `alt` for the altimeter.

#### Accelerometer Data (Acceloremeter & Gyro)

The accelerometer data is accessed by using the component `acc` as the first argument to `read/2`.

- To read the **accelerometer** itself `X, Y, Z` axises in `G-forces`, use:

  ```erlang
  3> pmod_nav:read(acc, [out_x_xl, out_y_xl, out_z_xl]).
  [0.005002000000000001,0.003233,0.9908840000000001]
  ```
  
  In this example, the board is lying flat on a stationary table and thus the `Z` axis is indicating a force of `1G` while the others are close to `0`.

- To read **gyro** `X, Y, Z` axises in `degrees per second`:

  ```erlang
  4> pmod_nav:read(acc, [out_x_g, out_y_g, out_z_g]).
  [1.05,1.33,-1.75]
  ```

  In this example, the board is lying still but there is still some small margin of error in the result. For a rotating board the values would be much higher.

#### Magnetometer Data

The magnetometer data is accessed by using the component `mag` as the first argument to `read/2`.

- To read magnetometer `X, Y, Z` axises in `gauss`:

  ```erlang
  5> pmod_nav:read(mag, [out_x_m, out_y_m, out_z_m]).
  [38.01030000000001,38.01030000000001,38.01030000000001]
  ```

#### Altimeter Data

The altimeter data is accessed by using the component `alt` as the first argument to `read/2`.

- To read the pressure:

  ```erlang
  6> pmod_nav:read(alt, [press_out]).
  [-2.44140625e-4]
  ```

- To read the temperature:

  ```erlang
  7> pmod_nav:read(alt, [temp_out]).
  [42.49791666666667]
  ```

# Navigation

📚 You can find an index of all our tutorials, guides, and documentation on the [[front page of the wiki|Home]].

🚀 If you have any questions or encounter issues, you can either open an issue [here](https://github.com/grisp/grisp/issues) on GitHub, post on the [GRISP forum](https://erlangforums.com/c/grisp-forum/67),or join the Erlang Slack workspace and start a conversation in the [GRISP channel](https://app.slack.com/huddle/T055DJ9UH/C8DSPE9AP). There, you'll find a community of users and developers ready to assist you with any queries or problems you may have.

| ⬅️ Previous | 🏠 Home | Next ➡️        |
| ----------- | -------- | -------------- |
| [[Setting Up a Development Environment]] | [[Home\|Home]] | [[Creating Your First GRiSP Application]]|
