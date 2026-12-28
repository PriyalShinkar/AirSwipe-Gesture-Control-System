# AirSwipe

AirSwipe is a gesture-controlled desktop automation system developed as a four-member Diploma in Information Technology final-year group project (2024).

The project incorporates existing open-source gesture-control code and demonstrates webcam-based interaction with desktop applications.

## Overview

AirSwipe uses computer vision and hand landmark detection to recognise predefined gestures and map them to desktop actions.

## Features

- Cursor movement and scrolling
- PowerPoint slide navigation
- Copy and paste actions
- Zoom controls
- Window minimisation and maximisation
- System volume and brightness controls
- Centralised launcher for gesture-control modules

## Technologies Used

- Python
- OpenCV
- MediaPipe
- PyAutoGUI
- Tkinter
- PyCAW

## How It Works

The system uses MediaPipe to detect hand landmarks through a webcam. These landmarks are processed to recognise gestures and map them to desktop actions. Individual gesture-control modules can be accessed through a centralised dashboard.

## Demo

[Watch the project demonstration](https://drive.google.com/file/d/1aTF7ULsItt7P0hDyj4zzW-5Y45fy-zum/view?usp=sharing)

## Acknowledgements and Attribution

The gesture-controller code in `main.py` is based on the open-source [Gesture-Controlled-Virtual-Mouse](https://github.com/Viral-Doshi/Gesture-Controlled-Virtual-Mouse) project by Viral Doshi and contributors, distributed under the GNU General Public License v3.0.

Credit for the underlying implementation belongs to the original authors. AirSwipe is a group academic project, not an independently developed implementation of the underlying gesture controller.

## Future Improvements

- Custom gesture support
- Improved recognition accuracy and stability
- Cross-platform compatibility
- Gesture customisation through a settings interface
