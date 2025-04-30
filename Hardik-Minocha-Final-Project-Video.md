# Overview
This page provides an overview of Hardik Minocha's contribution to the AESD Final Project
Since this was a solo project, all the implementation was done entirely by the aforementioned.

# Video Outline

Video link at: https://www.youtube.com/watch?v=osmMEboeIRA&t=2s&ab_channel=HardikMinocha

The video demonstrates:

1) A working 16x2 LCD driver that updates the CPU Core temperature to the display.
2) A working PWM driver: The fan spins due to the output PWM on the device GPIO.
3) A working thermal_lcd bridge script that handles the read/write operations between sysfs files, and also performs PWM duty cycle calculations 

## Challenges

1. I2C driver for the kernel involved a lot of new learning about how these subsystems are incorporated in the OS.
2. Had to learn how to enable or disable hardware-specific peripherals in the Yocto script instead of the config.txt file for RPi.
3. Had to learn how to create a layer and custom recipe for Yocto from scratch. 
4. PWM channels are not allotted to the driver since the hardware needs a specific software switch

## Lessons Learned
1. Learned how to organize my project better using Git submodules. This helped me keep development and stable releases separate and made collaboration easier.
2. Understood how to write and modify Yocto recipes, and became more comfortable using the Yocto documentation to figure out issues and customize builds.
3. Realized the importance of the device tree and kernel configuration when working with hardware on embedded systems like the Raspberry Pi.
4. Got better at debugging problems by checking kernel logs and understanding how drivers get loaded during boot.
5. Learned that sometimes hardware features like PWM need extra software configuration before they can be used—this taught me to always check both hardware and software sides.
6. Discovered that building everything from scratch (like a custom Yocto layer) can be hard at first, but it's a great way to really understand how all the pieces fit together.