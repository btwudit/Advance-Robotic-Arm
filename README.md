# Advanced Robotic Arm

A vision-guided robotic arm project designed to identify objects through an overhead camera, pick them up and place them at a destination selected from a computer.

The goal is to combine computer vision with operator-controlled manipulation in a single workflow.

> **Project status:** Repository scaffold and documentation are in place. Source code, wiring details, calibration data and tested operating instructions are still to be uploaded.

## Overview

The intended workflow is:

1. An overhead camera captures the work area.
2. OpenCV processes the image and identifies supported objects.
3. The operator selects a destination using the computer interface.
4. The control software maps the selected task to arm movement commands.
5. The arm performs a calibrated pick-and-place sequence.

Object detection, coordinate mapping and motion control must be validated against the final hardware before this workflow can be considered operational.

## Hardware direction

The current repository description identifies **MG996R** and **MG60S** servo motors. The exact number of servos, joint assignment, controller board, gripper design and power distribution still need to be documented from the final build.

Do not treat this description as a wiring guide or a confirmed bill of materials.

## Intended software modules

- **Vision:** Camera capture, image processing and object detection.
- **Calibration:** Camera-to-workspace coordinate mapping.
- **Control:** Joint commands, motion limits and movement sequencing.
- **Computer interface:** Manual control and destination selection.
- **Validation:** Tests for coordinate transforms, motion limits and recovery behaviour.

## Conceptual architecture

~~~text
Overhead Camera
      |
      v
Camera Capture -> OpenCV / Object Detection
                         |
                         v
                 Workspace Coordinates
                         |
Computer UI ------> Task Selection
      |                  |
      +--------> Motion Controller
                         |
                         v
                  Servo Controller
                         |
                         v
                   Robotic Arm
~~~

This is a conceptual layout. The final controller, communication protocol and coordinate transformations will be added after the source files and hardware design are uploaded.

## Repository structure

~~~text
Advance-Robotic-Arm/
├── README.md
├── requirements.txt
├── .gitignore
└── docs/
    └── PROJECT_STATUS.md
~~~

The `vision/`, `control/`, `interface/`, `config/` and `tests/` modules are planned, but are not present in the current repository scaffold.

## Python environment

The initial dependency file contains OpenCV and NumPy.

**Windows (PowerShell)**

~~~powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
~~~

**macOS / Linux**

~~~bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
~~~

A run command will be added when the application entry point is uploaded.

## Calibration and safe testing

A reliable pick-and-place system needs measured camera and workspace calibration, a known arm home position, joint limits, defined pickup and placement heights, and confirmation that each target is reachable.

Keep the workspace clear during initial tests, start with conservative movement limits and maintain an accessible power cutoff. Object detection is not a safety system; supervise all motion.

## Development checklist

- [ ] Upload the final hardware list, wiring and mechanical design
- [ ] Add camera capture and calibration
- [ ] Implement and validate object detection
- [ ] Map camera coordinates to arm workspace coordinates
- [ ] Add computer-based manual controls
- [ ] Integrate motion planning and pick-and-place sequencing
- [ ] Test repeatability, joint limits and stop behaviour
- [ ] Add photos, a demonstration video and reproducible setup instructions

## License

No open-source license is currently specified. All rights remain with the repository owner unless a license is added.
