# Overview

This project aims to create a CPU Temperature Monitoring and Fan Control system. The system involves getting individual CPU core temperatures from the die, implementing a simple proportional fan speed control algorithm to control an external fan using PWM, and displaying the CPU core temperatures on an external display using I2C. This shall be built as a driver with the kernel using Yocto.

![Block_Diagram](https://github.com/user-attachments/assets/e16db7ca-1ae9-4bed-9eec-53333a87e875)

The motivation for this project comes from years of gaming and being frustrated with manufacturer BIOS or drivers not supporting user fan control by fault. Thermal throttling the CPU is always a pain because the manufacturer's fan control algorithm is not good enough or buggy. This will allow users to implement their custom fan control algorithms using this project as a basis and even access data in real time, even on a headless configuration.

# Target Build System

The target build system of choice shall be Yocto. Yocto support for Raspberry Pi 4B exists in the public domain with detailed build steps.

# Hardware Platform

The hardware platform of choice is Raspberry Pi 4B because of existing Yocto support. Will need to borrow two boards from the department for the project. In addition, two I2C-based 16x2 LCDs and a Raspberry Pi Fan will be required.

# Open Source Projects Used

Open Source Projects used as reference will be as follows:
1. Yocto Poky with meta-RaspberryPi
2. Rasberry Pi GPIO Device Driver Tutorial: https://embetronicx.com/tutorials/linux/device-drivers/gpio-driver-basic-using-raspberry-pi/
3. Rasberry Pi I2C Device Driver Tutorial: https://embetronicx.com/tutorials/linux/device-drivers/i2c-linux-device-driver-using-raspberry-pi/

# Previously Discussed Content

I only intend to use the Yocto assignment as a basis to build a Linux image for the RPi 4b hardware.

# New Content

The new content I plan to cover in this assignment is controlling physical GPIO PWM generation (from kernel) to interface sensors with I2C.

# Shared Material

Will not be using any shared material from previous semesters.

# Source Code Organization

TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in a repository at [TBD]

We request X additional repositories for applications Y and Z.


## Team project members:

This is a solo project. Hence no extra team members are involved.

# Schedule Page

TBD: Include link to shared schedule wiki page below. 

Link: https://github.com/cu-ecen-aeld/final-project-HardikMinochaESE/wiki/Project-Schedule