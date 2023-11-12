### Important Notice: Disclaimer of Warranty
This software is provided "as is" for all users to freely utilize; however, there is no warranty of any kind regarding its use. In the event that any inconvenience or damage arises from the use of this software—such as unpredictable drone behavior causing damage, or if the drone itself malfunctions—the developers cannot be held liable. Users must acknowledge and accept these risks when using the software and do so at their own risk.

### Contents
- [1. Initial Setup for Meta Quest](#1-initial-setup-for-meta-quest)
- [2. Launching the Application](#2-launching-the-application)
- [3. Calibration](#3-calibration)
- [4. Basic Operations](#4-basic-operations)
- [5. Calling the Virtual Cockpit to Your Position](#5-calling-the-virtual-cockpit-to-your-position)
- [6. Engaging FPV Mode for an Immersive Experience](#6-engaging-fpv-mode-for-an-immersive-experience)
- [7. Recording Your Flights](#7-recording-your-flights)

# 1. Initial Setup for Meta Quest
1. **Enable Developer Mode on Meta Quest:** Ensure that Developer Mode is activated on your Meta Quest.
2. **Download the TyDrone APK:** Visit the [releases page](https://github.com/ototadana/TyDrone/releases) and download the latest APK file.
3. **Install the TyDrone APK:** With your Meta Quest in Developer Mode, use the SideQuest application or ADB tools to install the downloaded APK.

# 2. Launching the Application
To use the TyDrone application with your Tello drone, follow these steps:

1. **Power On Your Tello Drone:** Find the power button on your Tello drone and turn it on.
2. **Wear the Headset:** Put on your Mixed Reality headset.
3. **Connect to Tello's WiFi on the MR Device:** Open the WiFi settings on your MR device and connect to your Tello drone's network.
4. **Start the TyDrone Application:** Through the MR device's menu, locate and launch the TyDrone app.
5. **Virtual Cockpit Display:** The TyDrone application will present a virtual cockpit upon starting.

![Virtual Cockpit](https://github.com/ototadana/TyDrone/assets/4137885/381d61e2-363f-4533-8049-1be5e1071612)

The virtual cockpit in the TyDrone application features two switch panels, one on each side, and a 3D model for operating the actual Tello drone in the real world.

### Right Switch Panel
![Right Switch Panel](https://github.com/ototadana/TyDrone/assets/4137885/fb977457-a55a-46fa-87e4-df84cafa491a)

- **Takeoff** and **Land** Buttons: Use these to initiate takeoff or landing.
- **FPV** Switch: Engage this for a first-person control view.
- **Monitor** Switch: Toggle the live video feed display position from the Tello drone.
- **Calibrate** Switch: Adjust the drone's orientation to match the virtual model.
- **Battery Indicator:** Check the remaining battery life of the Tello drone.

### Left Switch Panel
![Left Switch Panel](https://github.com/ototadana/TyDrone/assets/4137885/8e862ac7-efbd-44da-9d7b-7d545f9f42e2)

- **Fast** Switch: To enable quicker movements and responses from the drone.
- **Simple** Switch: Engage this switch to streamline the virtual cockpit's display for a more simplified interface.
- **Recording** Switch: To start and stop recording the footage captured by Tello’s onboard camera.

# 3. Calibration
Accurate control of the Tello drone is achieved by aligning the drone's physical orientation with the virtual model.

1. **Orientation Check:** Initially, observe both the physical Tello drone and its 3D model in the virtual environment to ensure they face the same direction.
2. **Calibrate Start:** If the orientations do not match, tap the 'Calibrate' switch to begin the alignment process.
3. **Calibrate Confirm:** Maneuver the physical Tello drone to align its orientation with the virtual model's. Once aligned, tap the 'Calibrate' switch again to lock in the calibration.

<details>
<summary>View Calibration Procedure</summary>
<img src="https://github.com/ototadana/TyDrone/assets/4137885/dc3bce71-3efd-4393-bc39-9e2a3d1dab2d" alt="Calibration">
</details>

# 4. Basic Operations
### Takeoff and Landing
Press the Takeoff button on the right switch panel to initiate takeoff. To land the drone, press the Land button, and it will descend to the ground.

<details>
<summary>View Takeoff Demonstration</summary>
<img src="https://github.com/ototadana/TyDrone/assets/4137885/681bb3f2-a9e7-4947-a255-961942cfca37" alt="Takeoff Demonstration">
</details>

### Movement
Move the virtual space's 3D model to navigate the Tello drone in the real world. Releasing your hand from the 3D model will put the Tello into a hovering state.

<details open>
<summary>Hide Movement Demonstration</summary>
<img src="https://github.com/ototadana/TyDrone/assets/4137885/f55f9b84-d5d8-498e-b755-65eac215b0ce" alt="Movement Demonstration 1">
<img src="https://github.com/ototadana/TyDrone/assets/4137885/793e449c-c45e-4d88-9edc-e9ea784df9e3" alt="Movement Demonstration 2">
</details>


### Rotation
Touching the ball near the 3D model will rotate the drone. Touching the ball on the right will rotate it clockwise, while touching the ball on the left will rotate it counterclockwise.

<details open>
<summary>Hide Rotation Demonstration</summary>
<img src="https://github.com/ototadana/TyDrone/assets/4137885/78266eae-dafc-4458-999d-902f05891344" alt="Rotation Demonstration">
<img src="https://github.com/ototadana/TyDrone/assets/4137885/61baed8b-25dc-4e0d-8280-793407b354b8" alt="Rotation Demonstration">
</details>

# 5. Calling the Virtual Cockpit to Your Position
When you face the palm of your right hand towards your face, the Call Cockpit switch appears. Tapping this button makes the virtual cockpit appear right before your eyes.

<details>
<summary>View Call Cockpit Demonstration</summary>
<img src="https://github.com/ototadana/TyDrone/assets/4137885/ff2f9b70-63ac-4251-9e1e-3000236f1817" alt="Call Cockpit Demonstration">
</details>

# 6. Engaging FPV Mode for an Immersive Experience
Activate the First-Person View (FPV) by toggling the "FPV" switch located on the right-side switch panel. This enlarges the monitor displaying the live feed from Tello's camera, switching your control mode to a pilot's perspective. Unlike the standard operation mode where you pilot Tello by sight, FPV mode allows you to maneuver based on the drone's camera feed, offering a truly immersive flying experience.

<details open>
<summary>Hide FPV Demonstration</summary>
<img src="https://github.com/ototadana/TyDrone/assets/4137885/6c24e8d0-e80b-4cff-82f6-6bef8d860fd9" alt="FPV  Demonstration">
</details>

# 7. Recording Your Flights
Engage the "Recording" switch to initiate video capture from Tello. When turned on, it begins recording the live feed. To save the footage, simply switch "Recording" off, and the video will be stored in the Download folder as an MP4 file. Remember to turn the switch off before exiting the application to ensure your video is saved correctly.
