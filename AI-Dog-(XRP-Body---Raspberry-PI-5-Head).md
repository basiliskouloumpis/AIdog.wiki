The XRP Quadruped Robot Dog is a low-cost, 3D-printed, 12-servo robotic dog controlled by an XRP microcontroller and a PCA9685 16-channel PWM servo driver. The Raspberry Pi 5 is used as the high-level “brain” of the robot dog. While the XRP microcontroller is responsible for low-level servo control and executing movement files, the Raspberry Pi 5 handles perception, decision-making, and command generation. In this project, the Raspberry Pi 5 works together with the camera system to recognize the authorized user. When the robot detects and recognizes the correct person, it enables selected commands and sends them to the XRP over Bluetooth.

Final project logic = 

Camera sees face
        ↓
Raspberry Pi 5 recognizes you
        ↓
If face == authorized person
        ↓
Raspberry Pi allows commands
        ↓
Command is sent by Bluetooth to XRP
        ↓
XRP runs the correct movement file

The project currently supports basic posture control, individual servo testing, crawl gait, and trot gait experiments. The mechanical body is based on a SpotMicro-style quadruped chassis with four legs, each using three servos: hip, femur, and knee.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/4282fd57-868e-4087-9aa1-41a971adaf3c" />

The purpose of this project is to build a practical, expandable robot dog that can:

* Stand in a calibrated neutral position.
* Move each servo independently for testing and calibration.
* Perform a stable crawling gait, moving one leg at a time.
* Perform an experimental trot gait, moving diagonal leg pairs.
* Receive commands from a Raspberry Pi 5.
* Use Bluetooth communication between Raspberry Pi and XRP.
* Serve as a base for future camera, ultrasonic, IMU, and AI upgrades.