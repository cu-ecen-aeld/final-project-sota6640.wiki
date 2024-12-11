# Overview
This page provides an overview of Sonal Tamrakar's contribution to the AESD Final Project with collaboration with Sriram Yadavalli.
# Video Outline
[Audio EQ Driver Demo (Sonal)](https://youtu.be/g1B5mgc2oYw)   
The video demonstrates: 
* Project Overview 
* Hardware Utilized
* Setup sound related kernel modules (ALSA)
* Integrate audio capture/playback
* Manage PCM (Pulse Code Modulation) devices
* Demonstration and Testing
# Challenges
My most difficult challenge when implementing this project were:
* Understanding sound card drivers that the target Raspberry Pi needed.
* The appropriate Buildroot configurations for the the ALSA implementation.
* Understanding the FFT implementation
* Implementing correct PCM streams
# Lessons Learned
* Buildroot configurations can get complicated. It's best to figure this out first.
* Load Buildroot images early on as possible on hardware to ensure functionality
* Routing audio through the 3.5mm audio jack of the Raspberry Pi board.