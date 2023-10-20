# Ore Cart Hardware

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

Welcome to the OreCart Project! This project enhances OreCart Shuttle Buses on campus by enabling internet-connected features, offering students real-time bus locations and arrival times, and optimizing operations through collection of passenger ingress/egress data.

A custom device, described in this repo, is installed in each bus.

Please note that this hardware repository is just one part of the larger project. You can find the frontend and backend components [here](https://github.com/OreCart/OreCart-App).

## About
The hardware device is based around the nRF9160, a versatile chip that combines an application core (CPU) with an [LTE-M](about-lte) and [GPS](about-gps) modem into a single integrated unit.

><img src="https://www.nordicsemi.com/-/media/Images/Products/SiP/nRF9160-SiP/nRF9160_SiP_Stacked_web.png" alt="The nRF9160 Chip" width="200" />
>
>*The nRF9160 chip.*

In addition, this project is also compatible with the [RP2040](rp2040) connected to a [SIM7080G](sim7080g).

The underlying operating system for this hardware is [Zephyr](zephyr).

## Running the Project
There are various ways to get this project up and running:

- If you own either an nRF9160-based device, like the [Sparkfun Thing Plus nRF9160](sparkfun-thing-plus-nrf9160), or an RP2040-based device, like the [Raspberry Pi Pico](rasperry-pi-pico), connected to a [SIM7080G](sim7080g), you can test this code directly on the hardware.

- Alternatively, we also provide options to [emulate](emulate-code) the code on your own computer (Windows/MacOS/Linux AMD64/ARM64) without the need for additional hardware.

For detailed instructions on running the project, please refer to the [Running the Project](running-the-project) page.
