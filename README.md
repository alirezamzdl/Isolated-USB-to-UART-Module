# BW_U2UISO – Isolated USB to UART Module

A compact USB Type-C to UART bridge by **Boltwing** that keeps your computer and your target hardware electrically separated.

## Overview

BW_U2UISO connects a computer's USB port to the UART of an embedded system through a digital isolator, so the two sides do not share a ground. It is based on the Silicon Labs **CP2104** USB-to-UART bridge and the HOPERF **CMT8262N1** digital isolator.

## Key Features

- USB Type-C connector (USB 2.0 full-speed)
- Isolated TXD, RXD, RTS and CTS lines
- Baud rates from 300 bps to 2 Mbps
- Works with 2.5 V to 5.5 V target logic levels
- Optional on-board isolated DC/DC converter (not fitted by default)
- TX and RX activity LEDs (require a one-time CP2104 GPIO configuration)
- ESD protection on the USB data lines

## Advantages

- **Protects your setup:** separate grounds help avoid ground loops and problems caused by ground potential differences.
- **Flexible logic levels:** the target sets the voltage through the VCCR pin.
- **Flexible power:** use the target's own supply, or fit the DC/DC converter to power the target from the module.
- **Easy to use:** works as a standard Virtual COM Port and can be powered from USB Type-A or Type-C hosts.

## Applications

- Programming, debugging and logging of microcontroller boards
- Serial communication with motor drives and power electronics
- Equipment operating at a different ground potential
- Laboratory, test-bench and industrial service work

## Quick Start

In the default configuration (no DC/DC converter fitted):

| Module (J2) | Target        |
|-------------|---------------|
| VCCR        | VDD (2.5–5.5 V) |
| TX          | RXD           |
| RX          | TXD           |
| GND         | GND           |

1. Wire the module to your target as shown above.
2. Connect it to your computer with a USB Type-C cable.
3. Install the [Silicon Labs CP210x VCP driver](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers) if your system does not load it automatically.
4. Open the COM port in your favorite serial terminal.

## Documentation

For pinout, operating modes and electrical specifications, see the [datasheet](docs/BW_U2UISO_Datasheet%20V1.pdf).

## Important Notice

> ⚠️ This module provides **functional isolation only**. It is not a certified safety barrier. Do not use it to protect people or equipment against mains or other hazardous voltages. It is not authorised for life-support or safety-critical applications.
