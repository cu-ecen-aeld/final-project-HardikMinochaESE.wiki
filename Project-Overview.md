# Overview

This project aims to create a CPU Temperature Monitoring and Fan Control system. The system involves getting individual CPU core temperatures from the die, implementing a simple proportional fan speed control algorithm to control an external fan using PWM, and displaying the CPU core temperatures on an external display using I2C. This shall be built as a driver with the kernel using Yocto.

# Target Build System

The target build system of choice shall be Yocto. There is sufficient support from Yocto for raspberry pi 4B to find and build a recipe for the hardware.

# Hardware Platform

The hardware platform of choice is Raspberry Pi 4B because of existing build system support. Will need to borrow two boards from the department for the project. In addition, would need two I2C-based 16x2 LCD displays, and a Raspberry Pi Fan.

# Open Source Projects Used

Open Source Projects used as reference will be as follows:
1. Yocto Poky with meta-RaspberryPi
2. Rasberry Pi GPIO Device Driver Tutorial: https://embetronicx.com/tutorials/linux/device-drivers/gpio-driver-basic-using-raspberry-pi/
3. Rasberry Pi I2C Device Driver Tutorial: https://embetronicx.com/tutorials/linux/device-drivers/i2c-linux-device-driver-using-raspberry-pi/

# Previously Discussed Content

As of now, I only intend to use the Yocto assignment as a basis to build linux image for the RPi 4b hardware.

# New Content

The new content I plan to cover in this assignment is controlling physical GPIOs (from kernel) of the CPU to interface sensors with I2C along with PWM generation.

# Shared Material

Will not be using any shared material from previous semesters.

# Source Code Organization

TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.


## Team project members:

This is a solo project. Hence no extra team members are involved.

# Schedule Page

TBD: Include link to shared schedule wiki page below. 