# Advanced Robotic Arm

A computer-vision-assisted robotic arm designed to identify objects through an overhead camera, pick them up, and place them at a user-selected destination. The system is intended to support both vision-assisted operation and direct control from a computer.

> **Project status:** Initial repository setup. Hardware details, firmware, control interface, and tested workflows will be documented as implementation files are added.

## Overview

The project brings together a camera-based perception pipeline and a controllable robotic manipulator:

1. An overhead camera captures the workspace.
2. OpenCV processes the camera feed to detect and locate supported objects.
3. The operator selects a destination or target position from the computer interface.
4. The control software converts the selected task into arm movement commands.
5. The arm performs a pick-and-place sequence, subject to calibration and safety checks.

The exact object-detection method, motion-planning approach, actuator configuration, and communication protocol will be documented once the implementation is uploaded and verified.

## Intended Features

- **Overhead vision:** Camera mounted above the work area for a top-down view.
- **Object perception:** OpenCV-based image processing to identify supported objects and estimate their workspace locations.
- **Pick and place:** Move an object from a detected pickup location to an operator-selected destination.
- **Computer control:** Operate and supervise the arm from a computer.
- **Manual and assisted operation:** Keep direct operator control available alongside vision-assisted workflows.
- **Modular software:** Separate vision, coordinate calibration, motion control, and user-interface components.

## System Architecture

```text
Overhead Camera
      |
      v
Camera Capture -> OpenCV / Object Detection
                         |
                         v
                 Workspace Coordinates
                         |
Computer UI <------ Task Selection
      |                  |
      +--------> Task / Motion Controller
                         |
                         v
                  Motor Controller
                         |
                         v
                  Robotic Arm
                         |
                         v
                  Pick / Place
```

This is a conceptual architecture. The actual hardware interfaces and coordinate transformations will be added after the source files and component specifications are available.

## Repository Structure

```text
Advance-Robotic-Arm/
├── README.md
├── requirements.txt
├── .gitignore
├── docs/
│   └── PROJECT_STATUS.md
├── vision/          # Camera capture, calibration, and OpenCV pipeline
├── control/         # Arm control and motion logic
├── interface/       # Computer-based control interface
├── config/          # Calibration and hardware configuration
└── tests/           # Software tests and validation
```

Directories shown as future modules may be created as development progresses.

## Getting Started

The repository is being prepared for the source-code upload. The exact installation and run commands depend on the final camera, controller, actuator, and interface implementation.

### Prerequisites

- A computer running a supported Python version
- Python 3
- A compatible camera
- The robotic arm and its motor-control electronics
- OpenCV-compatible camera drivers

### Python environment

Create and activate a virtual environment:

**Windows (PowerShell)**
```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the currently listed vision dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Run instructions will be added after the project files are uploaded and reviewed.

## Calibration and Coordinate Mapping

Reliable pick-and-place operation requires mapping camera image coordinates to the arm's workspace coordinates. This typically involves:

- Camera positioning and intrinsic calibration, where required
- Workspace reference points and camera-to-workspace transformation
- Arm home position and joint limits
- Pickup and placement height definitions
- Verification of reachable positions

Calibration values must be measured for the actual build. Do not copy example coordinates from another robot.

## Safety

- Keep hands and loose objects clear of the arm's motion envelope during operation.
- Test new motion sequences at low speed and with the workspace clear.
- Use conservative joint limits and a readily accessible power cutoff.
- Never rely on object detection alone as a safety mechanism.
- Supervise all motion; do not leave the arm operating unattended.
- Confirm that the gripper, payload, and mounting structure are appropriate for the actual hardware.

## Development Roadmap

- [ ] Upload hardware details, wiring, and source files
- [ ] Implement and test camera capture
- [ ] Add camera and workspace calibration
- [ ] Implement object detection and location estimation
- [ ] Add computer-based manual controls
- [ ] Integrate motion planning and pick-and-place sequencing
- [ ] Validate repeatability, limits, and recovery behaviour
- [ ] Add setup instructions, screenshots, and demonstration video

## Contributing

For now, keep changes focused and document hardware assumptions, tested configurations, and any calibration requirements. Once the implementation is uploaded, contribution and development workflows can be made more specific.

## License

No license has been selected yet. Until one is added, all rights are reserved by the repository owner by default. Please do not assume the code is open for reuse.

## Acknowledgements

Built as a hands-on robotics project combining computer vision, embedded control, and human-operated automation.
