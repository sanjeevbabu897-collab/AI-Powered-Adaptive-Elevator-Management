AI-Powered Adaptive Elevator Management with Passenger Presence Verification

Project Overview
This project focuses on developing an intelligent elevator management system that verifies passenger presence before accepting an elevator request. It uses computer vision and embedded systems to improve elevator operating efficiency and reduce unnecessary movements.

The system uses a Raspberry Pi 4 Model B and YOLOv4-Tiny object detection algorithm to identify passengers in a predefined elevator waiting area.

Objectives
- Verify passenger presence before accepting elevator requests.
- Prevent unnecessary elevator movements.
- Automate elevator movement using a DC motor and motor driver.
- Detect elevator floor positions using IR sensors.
- Simulate multiple elevators and select the nearest suitable elevator.
- Display elevator selection and status through an OLED display.

Hardware Components
- Raspberry Pi 4 Model B
- Pi Camera Module
- Johnson 100 RPM High-Torque DC Motor
- BTS7960 Motor Driver
- IR Sensors (3 units)
- OLED Display
- Push Buttons
- DC Power Supply

Software and Technologies
- Python
- YOLOv4-Tiny Object Detection
- Computer Vision
- Raspberry Pi OS
- Visual Studio Code
- I2C Communication

Working Principle

1. A passenger presses the UP or DOWN request button.
2. The camera captures the elevator waiting area.
3. YOLOv4-Tiny detects whether a passenger is present.
4. If a passenger is detected, Raspberry Pi processes the request and sends control signals to the BTS7960 motor driver.
5. The motor driver controls the DC motor to move the elevator in the required direction.
6. Three IR sensors detect the elevator position at different floor levels.
7. When the elevator reaches the requested floor, Raspberry Pi stops the motor.
8. The multi-elevator simulation selects a suitable elevator based on floor position and movement direction, and displays the selection on the OLED.

If no passenger is detected, the elevator request is cancelled.

System Architecture

**Passenger Request → Camera → YOLOv4-Tiny Detection → Raspberry Pi → BTS7960 Motor Driver → DC Motor → IR-Based Floor Detection**

The multi-elevator selection functionality is implemented through a separate simulation and OLED display.

Key Features
- AI-based passenger presence verification.
- Automatic elevator movement.
- Three-floor position detection.
- Prevention of unnecessary elevator trips.
- Multi-elevator selection simulation.
- Real-time elevator status indication using OLED.

Project Outcome
The physical prototype demonstrates passenger verification, automatic elevator movement and floor detection. The simulation demonstrates suitable elevator selection based on passenger location and elevator availability.

Future Scope
- Integration with real-world elevator control systems.
- Advanced elevator scheduling algorithms.
- Improved passenger detection under different lighting conditions.
- Integration with IoT-based building management systems.

Keywords
Artificial Intelligence, Computer Vision, YOLOv4-Tiny, Raspberry Pi, Elevator Automation, Embedded Systems, Motor Control, IR Sensors.
