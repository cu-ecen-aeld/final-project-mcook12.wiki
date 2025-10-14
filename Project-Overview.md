# Overview
This project is a small scale model of a wind turbine generator using a dc motor to generate a small voltage (mV).
The voltage will be detected by an ADC that will send the digital output to a Raspberry pi 3.
Any detected voltage coming from the motor will trigger the raspberry pi to turn on an LED connected through GPIO.
The purpose of this project is to gain experience with GPIO and ADC control and SPI communication in embedded Linux devices and to tie in with another course I recently took (Wind Turbine Sensors).

![Block Diagram](https://github.com/cu-ecen-aeld/final-project-mcook12/blob/main/images/screenshot.png)

# Target Build System
This project will use Buildroot.

# Hardware Platform
I plan to create this project using a Raspberry pi 3 B+ that I provided and is supported by buildroot.
Additionally I will use a 1.5-6V DC motor, ADS1015 ADC, LED and resistor.

# Open Source Projects Used
* Used for I2C driver reference guide. (https://docs.kernel.org/i2c/writing-clients.html) (https://docs.kernel.org/i2c/dev-interface.html)
* I2C-tools
* libgpiod. [Reference1](https://libgpiod.readthedocs.io/en/latest/core_chips.html) [Reference2](https://wiki.friendlyelec.com/wiki/index.php/GPIO_Programming:_Using_the_libgpiod_Library)

# Previously Discussed Content
* Will be referencing material from previous buildroot assignment as well as character device driver.
* Referencing previously covered material to initialize I2C module in rootfs init directory.

# New Content
* Using I2C as well as GPIO to communicate with ADC and send power to LED.
* Sending configuration to ADC through I2C to set sampling mode/rate and gain.

# Shared Material
N/A

# Source Code Organization
Buildroot Repository will be hosted at [Buildroot](https://github.com/cu-ecen-aeld/final-project-mcook12)

Application code will be hosted in a repository at [Application](https://github.com/mcook12/final-project-assignment-turbinemodel)

## Team project members:
Michael Cook

# Schedule Page
[Schedule](https://github.com/users/mcook12/projects/1/views/1)

# Video Page
[Video](https://github.com/cu-ecen-aeld/final-project-mcook12/wiki/Michael's-Final-Project-Video)
                                                                                                                                                                                                                       