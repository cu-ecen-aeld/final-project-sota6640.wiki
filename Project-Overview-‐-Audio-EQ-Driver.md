# Overview
- We are trying to build a audio equalizer driver that leverages the existing driver (ALSA) on the Raspberry Pi to apply filters to the audio that goes out of the 3.5mm audio jack. The hardware is going to be tested using an audio output device (eg. speaker, headphones).
# Goals and motivation
- The end goal for this project is to be able to:
    - Control the volume of frequencies across the human hearing range (20Hz - 20000Hz), divided into 6 bands.
    - For example, if the user wants higher bass we will provide the ability to boost the volume of the first 2 bands (0-60Hz and 60-250Hz ranges)
# Hardware Block Diagram
![](https://github.com/cu-ecen-aeld/final-project-sota6640/blob/main/BDIAGRAM.jpg)
# Target Build System
- The plan for the project is to use Buildroot 2024.02.x release and deploy on the hardware targets Raspberry Pi 3B+/4B.
# Hardware Platform
- The project will use the Raspberry Pi 3B+/4B. The intention for the project to be able to run on either platform.
# Open Source Projects Used
- Libraries, Utilities, and Tools from the ALSA project on GitHub
    - https://github.com/alsa-project
# Previously Discussed Content
- The assignment base repository from assignment 4 will be utilized and modified for the purpose of the project. 
# New Content
- Developing for a hardware target, Raspberry Pi boards 3B+/4B
- Exploring audio drivers and developing an application that works alongside existing Linux drivers
# Shared Material
- The audio driver we are utilizing is the Advanced Linux Sound Architecture (ALSA).
# Source Code Organization
- https://github.com/cu-ecen-aeld/final-project-sota6640 -> Raspberry Pi 4b Build
- https://github.com/cu-ecen-aeld/final-project-Sriram-Y -> Application Driver 
- https://github.com/sota6640/final-project-sota6640-rpi3 -> Raspberry Pi 3b Build
# Team project members:
- Sonal Tamrakar - Responsible for host build setup and firmware
- Sriram Yadavalli - Responsible for hosting driver code and firmware
# Schedule Page
- [Project Schedule](https://github.com/users/Sriram-Y/projects/1)