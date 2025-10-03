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
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

# Previously Discussed Content
Will be referencing material from previous buildroot assignment as well as character device driver to form the new driver for the ADC.

# New Content
Using I2C as well as GPIO to communicate with ADC and send power to LED.

# Shared Material
Will be using some of the previously made character driver to create new ADC driver.

# Source Code Organization
Buildroot Repository will be hosted at [Buildroot](https://github.com/cu-ecen-aeld/final-project-mcook12)

Application code will be hosted in a repository at [Application](https://github.com/mcook12/final-project-assignment-turbinemodel)

## Team project members:
Michael Cook

# Schedule Page
[Schedule](https://github.com/users/mcook12/projects/1)
                                                                                                                                                                                                                       