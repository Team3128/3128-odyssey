# Practicals

## Introduction

Code itself is not the only knowledge required to succeed in the Controls department. 
This documentation functions as a place to add any miscillaneous information, both on the software and wiring side, that will help members.

Authors: William Yuan (Wallim), Audrey Zheng, Maggie Liang, Lucas Han

## Vision Practicals

### Flashing an Orange Pi
When you first start using an Orange Pi, the micro SD card needs to be flashed with the Orange Pi image:

1. Connect the SD card to your computer using a dongle.
2. Download and open [Balena Etcher](https://etcher.balena.io/)
3. Go to [Orange Pi releases page](https://github.com/PhotonVision/photonvision/releases) and download the latest version of the Orange Pi 5 (orangepi5.img.xz)
4. Use Balena Etcher to flash the Orange Pi file onto the SD card. Put the SD Card into the Orange Pi

### Flashing Cameras:
1. With your computer and camera, directly connect to the camera's wifi using a radio.
2. Open photonvision in a new window using photonvision.local:5800. The dashboard should show the camera feed directly on your computer.
3. In dashboard, make sure the type is set to "AprilTag."
4. Rename the camera under the cameras tab. To access this camera in the future, use cameraname.local:5800 where cameraname is the new name.
5. Under the settings tab, change the team number to 3128.
6. For calibration, open the cameras tab and print out the calibration board (an 8x8 charuco board) by pressing generate board (skip if you already have a calibration board)
7. Under the cameras tab, scroll down and press "start calibration" and begin your calibration by holding up the charuco board to the camera and lining it up with the dots on the screen. Repeat this 12 or more times. Make sure your resolution is set to 1280x720. 
8. When finished, press "finish calibration" and verify that the cameras can recognize april tags by holding one up to a camera. If the calibration is successful, there should be lines indicating the orientation and location of the april tag.

