[Overview](https://github.com/cu-ecen-aeld/final-project-atharvanan1/wiki/Project-Overview#overview)
[Description](https://github.com/cu-ecen-aeld/final-project-atharvanan1/wiki/Project-Overview#description)
In this project, we will develop an IoT device which gathers temperature data from I2C Sensor. This project will be based on STM32MP1 Processor.

[Motivation](https://github.com/cu-ecen-aeld/final-project-atharvanan1/wiki/Project-Overview#motivation)
The motivation for this system is largely for our own education - we are excited to learn how Yocto build environment works, how we can utilize this development environment to develop applications - all the way from gathering sensor data to displaying it to the user. In addition, we will be developing a useful application which will allow the user to monitor temperature. Further, we will change the machine configuration for the processor using the Yocto build environment.

[High-level goals](https://github.com/cu-ecen-aeld/final-project-atharvanan1/wiki/Project-Overview#high-level-goals)
Create an application to display temperature values using QT.
Develop a I2C library to get data from temperature sensor.
Build our custom Linux system using Yocto
Assign peripherals to different processor using Yocto
[Block Diagrams](https://github.com/cu-ecen-aeld/final-project-atharvanan1/wiki/Project-Overview#block-diagrams)
HW Block Diagram

SW Block Diagram

[Target Build System](https://github.com/cu-ecen-aeld/final-project-atharvanan1/wiki/Project-Overview#target-build-system)
Yocto

[Hardware Platform](https://github.com/cu-ecen-aeld/final-project-atharvanan1/wiki/Project-Overview#hardware-platform)
[STM32MP1 Support Package for Yocto](https://github.com/cu-ecen-5013/final-project-atharvanan1/wiki/STM32MP1-Board-Support-Package)

[Application Development for STM32MP1](https://wiki.st.com/stm32mpu/wiki/Getting_started/STM32MP1_boards/STM32MP157C-DK2)

[Starter Package for STM32MP1](https://www.st.com/en/embedded-software/stm32mp1starter.html)

[Distribution Package for STM32MP1](https://wiki.st.com/stm32mpu/wiki/STM32MP1_Distribution_Package)

[Developer Package for STM32MP1](https://wiki.st.com/stm32mpu/wiki/STM32MP1_Developer_Package)

[Hardware Platform Details - STM32MP157A-DK1](https://wiki.st.com/stm32mpu/wiki/STM32MP157X-DKX_-_hardware_description)

[Open Source Projects Used](https://github.com/cu-ecen-aeld/final-project-atharvanan1/wiki/Project-Overview#open-source-projects-used)
[Open ST Linux](https://github.com/STMicroelectronics/meta-st-openstlinux) - OpenSTLinux project by STMicroelectronics based on Yocto and OpenEmbedded framework.

[Previously Discussed Content](https://github.com/cu-ecen-aeld/final-project-atharvanan1/wiki/Project-Overview#previously-discussed-content)
No previously discussed content used

[New Content](https://github.com/cu-ecen-aeld/final-project-atharvanan1/wiki/Project-Overview#new-content)
Setting up Yocto build environment for STM32MP1 Board
Custom peripheral assignment using machine configurations
Setting up custom recipes and modifying pre-existing recipes in Yocto
Linux Application leveraging QT APIs
[Shared Material](https://github.com/cu-ecen-aeld/final-project-atharvanan1/wiki/Project-Overview#shared-material)
No shared material used from other courses.

[Source Code Organization](https://github.com/cu-ecen-aeld/final-project-atharvanan1/wiki/Project-Overview#source-code-organization)
Yocto Repository will be hosted [here](https://github.com/atharvanan1/aesd_project_build).

Linux Application code will be hosted [here](https://github.com/atharvanan1/aesd_linux_app)

Application for M4 Core will be hosted [here](https://github.com/atharvanan1/aesd_m4_app)

[Group Overview](https://github.com/cu-ecen-aeld/final-project-atharvanan1/wiki/Project-Overview#group-overview)
[Team project members:](https://github.com/cu-ecen-aeld/final-project-atharvanan1/wiki/Project-Overview#team-project-members)
Bryan Cisneros
Atharva Nandanwar
[Schedule Page](https://github.com/cu-ecen-aeld/final-project-atharvanan1/wiki/Project-Overview#schedule-page)
[Final Project Assignment Schedule Page](https://github.com/cu-ecen-5013/final-project-atharvanan1/wiki/Final-Project-Assignment-Schedule-Page)
