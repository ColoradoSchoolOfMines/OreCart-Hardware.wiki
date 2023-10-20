# Ore Cart Hardware
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

Welcome to the OreCart Project!
This project adds internet-connected functionality to the existing OreCart Shuttle Buses on campus, allowing them to operate more efficiently by providing students with accurate and live information about bus arrival times and current locations. The project also provides data-collection facilities to optimize future operations, such as an driver-facing interface to count students coming on/off the bus.

To allow for this, a custom device has been developed. One of these devices is placed in each bus, the code and design of which is included in this repo.

This hardware repo is only one component of this project, the frontend/backend can be found [here](https://github.com/OreCart/OreCart-App).

## About
The hardware device is based around the nRF9160, which combines our application core (CPU) with an [LTE-M](about-lte) and [GPS](about-gps) modem into a single chip!

> <img src="https://www.nordicsemi.com/-/media/Images/Products/SiP/nRF9160-SiP/nRF9160_SiP_Stacked_web.png" alt="The nRF9160 Chip" width="200"/>
> <br/>
>
> *The nRF9160 chip.*

In addition, this project is also compatible with the [RP2040](rp2040) connected to a [SIM7080G](sim7080g).

[Zephyr](zephyr) is used as the underlying operating system.

## Running the Project
There are many ways to get this project running!

If you own either an nRF9160-based device, like the [Sparkfun Thing Plus nRF9160](sparkfun-thing-plus-nrf9160), or an RP2040-based device, like the [Raspberry Pi Pico](rasperry-pi-pico), connected to a [SIM7080G](sim7080g), you can test this code directly on hardware!

Otherwise, we also provide options to (emulate)[emulate-code] the code on your own computer (Windows/MacOS/Linux AMD64/ARM64), without any additional hardware.

To get started running the project, go to the [Running the Project](running-the-project) page.