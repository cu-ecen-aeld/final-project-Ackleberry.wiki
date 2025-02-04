# Overview
My employer is interested using the STM32MP1 SoC and the Prolific PL7413 power metering chip in a new product. The goal of this project is to look into the feasibility and features of the prolific PL7413 and then showcase its functionality by writing a driver and controlling it with a server application. A client will be able to connect to the sever and send various commands to control and query measurement data.

![image](https://github.com/user-attachments/assets/c114b864-6c0d-46a7-9a23-5fb85a9cf1b5)

# Target Build System
Yocto

# Hardware Platform
I plan to leverage the STM32MP135 development kit by ST Micro. The STM32MP1 chip family is supported by Yocto and the OpenSTLinux distro.
They have a wiki, https://wiki.st.com/stm32mpu/wiki/STM32MPU_Distribution_Package, that helps developers get up and running. I have procured the development board myself.

# Open Source Projects Used
[Open ST Linux](https://github.com/STMicroelectronics/meta-st-openstlinux) - OpenSTLinux project by STMicroelectronics based on Yocto and OpenEmbedded framework.

# Previously Discussed Content
I plan to reference the courses aesdsocket application and related linux drivers. I do not plan to copy these references.

# New Content
1. Setting up Linux/Yocto on an STM32MP1 development board.
2. Driver development for hardware not covered in the course.

# Shared Material
I referenced my previous assignments server implementation: https://github.com/cu-ecen-aeld/assignments-3-and-later-Ackleberry

# Source Code Organization

Buildroot or Yocto Repository will be hosted at [cu-ecen-aeld/final-project-Ackleberry](https://github.com/cu-ecen-aeld/final-project-Ackleberry)

ApplicationX code will be hosted in in a repository at [Ackleberry/ecen-5713-final-project](https://github.com/Ackleberry/ecen-5713-final-project)

## Team project members:

Brooks Anderson

# Schedule Page
https://github.com/users/Ackleberry/projects/1/

https://github.com/cu-ecen-aeld/final-project-Ackleberry/wiki/Final-Project-Assignment-Schedule