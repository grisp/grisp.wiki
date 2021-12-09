| :warning: | This page has been deprecated in favor of the [`grisp_gpio` documentation](https://hexdocs.pm/grisp/grisp_gpio.html) |
| - | - |

For more information about pmod connectors see the following specification:

https://reference.digilentinc.com/_media/reference/pmod/pmod-interface-specification-1_2_0.pdf

# Pin Numbering

To relate the pin numbers below to the actual GRiSP board make sure you are looking at the board from the correct angle. Hold the board in such a way that you are looking directly into the holes of the connector, and orientate the board so that pin 1 is on the right.

Now, the pin numbers for each connector is as follows:

[[images/1x6.png]]
[[images/2x6.png]]

This numbering applies for each connector of a certain type on a board.

Now we go on to the board specific details.

# Connector Names

## GRISP 1 - connector names

Several of the above mentiond 1x6 connectors can be found on the first generation board as well as one 2x6. The names of these are as follows:

| Connector Name  | Type |
|-------|-----|
| SPI1  | 2x6 |
| SPI2  | 1x6 |
| UART  | 1x6 |
| GPIO1 | 1x6 |
| GPIO2 | 1x6 |

See the image below for the location of each of these on the actual grisp board.

[[images/board-layout.png]]

# Pin Names

## GRISP 1 - pin names

In order to refer to physical pins in erlang code, mostly for GPIO purposes, some pins have been given names. The names in question can be seen below:

### SPI1
| Pin | Name 1 |
|-------|-----|
| 1  | ss1 |
| 2  |  |
| 3  |  |
| 4  |  |
| 5  |  |
| 6  |  |
| 7  | spi1_pin7 |
| 8 | spi1_pin8 |
| 9 | spi1_pin9 |
| 10 | spi1_pin10 |
| 11 | |
| 12 | |

### SPI2
| Pin | Name 1 |
|-------|-----|
| 1  | ss2 |
| 2  |  |
| 3  |  |
| 4  |  |
| 5  |  |
| 6  |  |

### UART
| Pin | Name 1 |
|-------|-----|
| 1  | uart_1_cts |
| 2  | uart_2_txd |
| 3  | uart_3_rxd |
| 4  | uart_4_rts |
| 5  |  |
| 6  |  |

### GPIO1
| Pin | Name 1 |
|-------|-----|
| 1  | gpio1_1 |
| 2  | gpio1_2 |
| 3  | gpio1_3 |
| 4  | gpio1_4 |
| 5  |  |
| 6  |  |

### GPIO2
| Pin | Name 1 |
|-------|-----|
| 1  | gpio2_1 |
| 2  | gpio2_2 |
| 3  | gpio2_3 |
| 4  | gpio2_4 |
| 5  |  |
| 6  |  |