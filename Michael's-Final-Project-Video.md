# Overview
This page provides an overview of Michael's contribution to the Wind Turbine Final Project.

# Video Outline
See [Video](https://drive.google.com/file/d/1QAksPObQZWYc3J4sJ7MyR_zE-t84Vmy3/view?usp=drive_link)

The video demonstrates:
* Overview of hardware and expected behavior
* The location and description of test files in usr/bin
* Demonstration of final application reading voltage and toggling LED

# Challenges
The most difficult challenges when implementing this project were:
* Configuring I2C in buildroot config as well as linux kernel config for Raspberry pi
* Figuring out how to set configuration for ADC using config word sent over I2C and order of I2C communications.

# Lessons Learned
The most important topics I learned from this project were:
* How to configure linux builds for Raspberry pi
* How to interact with I2C devices on linux using I2C-dev
* How to interact with GPIO on linux devices and power external devices