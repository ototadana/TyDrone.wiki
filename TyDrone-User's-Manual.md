### Important Notice: Disclaimer of Warranty
This software is available for all users to freely utilize; however, there is no guarantee provided regarding its use. In the event that any inconvenience or damage arises from the use of this software—such as if a drone behaves unpredictably and causes damage, or if the drone itself malfunctions—the developers cannot be held responsible. Please acknowledge and accept these risks when using this software, and do so at your own responsibility.

### Contents
- [1. Initial Setup for Meta Quest](#1-initial-setup-for-meta-quest)
- [2. Launching the Application](#2-launching-the-application)
- [3. Calibration](#3-calibration)
- [4. Basic Operations](#4-basic-operations)
- [5. Calling the Virtual Cockpit to Your Position](#5-calling-the-virtual-cockpit-to-your-position)
- [6. Engaging FPV Mode for an Immersive Experience](#6-engaging-fpv-mode-for-an-immersive-experience)
- [7. Recording Your Flights](#7-recording-your-flights)

# 1. Initial Setup for Meta Quest
1. **Enabling Developer Mode on Meta Quest:** Ensure that Developer Mode is activated on your Meta Quest.
2. **Downloading TyDrone APK:** Visit the [releases page](https://github.com/ototadana/TyDrone/releases) and download the latest APK file.
3. **Installing TyDrone APK:** With your Meta Quest in Developer Mode, use the SideQuest application or ADB tools to install the downloaded APK.

# 2. Launching the Application
Follow these steps to start using the TyDrone application with your Tello drone:

1. **Power On Your Tello Drone:** Locate the power button on your Tello drone and turn it on.
2. **Don the Headset:** Put on your Mixed Reality headset.
3. **Connect to Tello via WiFi on the MR Device:** Open your MR device's WiFi settings and connect to your Tello drone's network.
4. **Launch the TyDrone Application:** Navigate through the MR device's menu to find and start the TyDrone app.
5. **Virtual Cockpit Displayed:** Upon launching, the TyDrone application will display a virtual cockpit.

![Virtual Cockpit](https://github.com/ototadana/TyDrone/assets/4137885/381d61e2-363f-4533-8049-1be5e1071612)

The virtual cockpit in the TyDrone application is equipped with two switch panels, one on each side, and a 3D model for operating the actual Tello drone in the real world.

### Right Switch Panel
![switch-board-right](https://github.com/ototadana/TyDrone/assets/4137885/887b383b-7253-4c5c-87b0-465e62255f71)

- **Takeoff** and **Land** Buttons: To initiate takeoff or landing sequences.
- **FPV** Switch: To engage the first-person view for immersive control.
- **Monitor** Switch: This switch toggles the position of the display monitor showing the live video feed from the Tello drone.
- **Calibrate** Switch: For adjusting the drone's orientation to match the virtual model.
- Battery Indicator: To check the remaining battery life of the Tello drone.

### Left Switch Panel
![switch-board-left](https://github.com/ototadana/TyDrone/assets/4137885/8e862ac7-efbd-44da-9d7b-7d545f9f42e2)

- **Fast** Switch: To enable quicker movements and responses from the drone.
- **Simple** Switch: Engage this switch to streamline the virtual cockpit's display for a more simplified interface.
- **Recording** Switch: To start and stop recording the footage captured by Tello’s onboard camera.

# 3. Calibration

Accurate control of the Tello drone is achieved by aligning the virtual model with the drone's physical position:

1. **Orientation Check:** Initially, observe both the physical Tello drone and its 3D model in the virtual environment to ensure they face the same direction.
2. **Calibrate Start:** If the orientations do not match, tap the 'Calibrate' switch to begin the alignment process.
3. **Calibrate Confirm:** Maneuver the virtual model to align with the Tello's actual orientation. Once aligned, tap the 'Calibrate' switch again to lock in the calibration.

<details>
<summary>View Calibration Procedure</summary>
<img src="https://github.com/ototadana/TyDrone/assets/4137885/dc3bce71-3efd-4393-bc39-9e2a3d1dab2d" alt="Calibration">
</details>

# 4. Basic Operations
### Takeoff and Landing
To initiate takeoff, press the Takeoff button located on the right switch panel.

<details>
<summary>View Takeoff Demonstration</summary>
<img src="https://github.com/ototadana/TyDrone/assets/4137885/681bb3f2-a9e7-4947-a255-961942cfca37" alt="Takeoff Demonstration">
</details>

### Movement
Move the virtual space's 3D model to navigate the Tello drone in the real world. Releasing your hand from the 3D model will put the Tello into a hovering state.

<details>
<summary>View Movement Demonstration</summary>
<img src="https://github.com/ototadana/TyDrone/assets/4137885/191d9618-0970-460a-ac35-3eaaf0d36c69" alt="Movement Demonstration">
</details>

### Rotation
Touching the ball near the 3D model will rotate the drone. Touching the ball on the right will rotate it clockwise, while touching the ball on the left will rotate it counterclockwise.

<details>
<summary>View Rotation Demonstration</summary>
<img src="https://github.com/ototadana/TyDrone/assets/4137885/403066f8-3110-4183-a1b5-6ecef75be7a8" alt="Rotation Demonstration">
</details>

# 5. Calling the Virtual Cockpit to Your Position
Easily bring the virtual cockpit to your immediate view by presenting your right palm towards your face, which prompts the 'Call Cockpit' switch to appear. With a simple tap, the cockpit relocates right before your eyes for effortless access.

<details>
<summary>View Call Cockpit Demonstration</summary>
<img src="https://github.com/ototadana/TyDrone/assets/4137885/ff2f9b70-63ac-4251-9e1e-3000236f1817" alt="Call Cockpit Demonstration">
</details>

# 6. Engaging FPV Mode for an Immersive Experience
Activate the First-Person View (FPV) by toggling the "FPV" switch located on the right-side switch panel. This enlarges the monitor displaying the live feed from Tello's camera, switching your control mode to a pilot's perspective. Unlike the standard operation mode where you pilot Tello by sight, FPV mode allows you to maneuver based on the drone's camera feed, offering a truly immersive flying experience.

# 7. Recording Your Flights
Engage the "Recording" switch to initiate video capture from Tello. When turned on, it begins recording the live feed. To save the footage, simply switch "Recording" off, and the video will be stored in the Download folder as an MP4 file. Remember to turn the switch off before exiting the application to ensure your video is saved correctly.
