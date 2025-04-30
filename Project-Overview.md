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

##EDIT: 
For customizing the Yocto recipe and to get an idea of the template, I used the following:
1. assignment-5 repository (https://github.com/cu-ecen-aeld/assignment-5-HardikMinochaESE/blob/main/base_external/package/aesd-assignments/aesd-assignments.mk)  to look at the way I had configured the init.d scripts in Buildroot.
2. Assignment-3-and-later repo (https://github.com/cu-ecen-aeld/assignments-3-and-later-HardikMinochaESE/blob/main/server/aesdsocket-start-stop.sh)
I used this code to refer to the start-stop scripts using start-stop-daemon to be used by init.d
3. Assignment-6 Repo (https://github.com/cu-ecen-aeld/assignment-6-HardikMinochaESE/blob/main/meta-aesd/recipes-aesd-assignments/aesd-assignments/aesd-assignments_git.bb)
I used this aesd-assignments-git.bb file as a template to include my own driver files staged at a separate repo, as a package in my Yocto build.

# New Content

The new content I plan to cover in this assignment is controlling physical GPIO PWM generation (from kernel) to interface sensors with I2C.

# Shared Material

Will not be using any shared material from previous semesters.

# Source Code Organization

Yocto Repository is hosted at:

https://github.com/cu-ecen-aeld/final-project-HardikMinochaESE

ApplicationX code is be hosted in a repository at:

https://github.com/HardikMinochaESE/i2c-lcd-driver-final-project


## Team project members:

This is a solo project. Hence no extra team members are involved.

# Schedule Page

Link: https://github.com/users/HardikMinochaESE/projects/1/views/1

## 1. Week-1 (April 7 -April 13)

Will work on obtaining the required hardware and getting the Yocto build system to generate an image. Will also verify that the hardware can boot using the built image.

## 2. Week-2 (April 14 - April 20)

Will work on writing the device driver to obtain CPU on-die temperature and display it on the 16x2 LCD.

## 3. Week-3 (April 21 - April 27)

Will work on controlling the Fan using a simple proportional control algorithm using PWM on a GPIO pin.

## 4. Buffer Week (April 28 - May 2) 

Fix any remaining integration issues and finalize project documentation.