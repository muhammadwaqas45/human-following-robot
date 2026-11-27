# Human-Following Robot 🤖

An Arduino-based human-following robot prototype developed as a first-semester ICT hardware project at FAST-NUCES. The robot uses infrared sensors for directional object detection and an ultrasonic sensor for distance measurement to control its movement through differential motor control.

## Overview

The Human-Following Robot is a prototype designed to respond to nearby objects using sensor-based navigation. It combines ultrasonic distance sensing and infrared detection with an Arduino microcontroller to control two DC motors, allowing the robot to move forward, turn, and stop based on sensor readings.

Developed as a hands-on engineering project, it demonstrates the integration of embedded programming, electronic components, sensors, motor control, and basic robotics.

## Components Used

| Component | Purpose |
|---|---|
| Arduino Uno | Processes sensor inputs and controls the robot |
| HC-SR04 Ultrasonic Sensor | Measures distance to objects ahead |
| 2 IR Sensors | Detect objects from the left and right sensing areas |
| L298N Motor Driver | Controls motor direction and speed |
| 2 DC Geared Motors | Drive the robot's wheels |
| Robot Chassis | Supports and mounts the components |
| Battery | Supplies power to the system |

## How It Works

The robot continuously reads the distance from the ultrasonic sensor and the digital outputs of both IR sensors.

- **Directional detection:** The IR sensors detect objects within their respective sensing areas. When one sensor detects an object and the other does not, the robot adjusts the motor speeds to turn.
- **Distance control:** The HC-SR04 ultrasonic sensor measures the distance to an object ahead. When the measured distance falls within the programmed range, the robot moves forward.
- **Motor control:** The Arduino sends control signals to the L298N motor driver, which controls the direction and PWM speed of both motors.
- **Stopping:** When the programmed detection conditions are not satisfied, the robot stops.

The system operates through a continuous sensor-reading and motor-control loop.

## Hardware Connections

### Arduino Uno to Sensors

| Component | Arduino Pin |
|---|---|
| Right IR Sensor OUT | D2 |
| Left IR Sensor OUT | D3 |
| Ultrasonic TRIG | D11 |
| Ultrasonic ECHO | D12 |

### Arduino Uno to L298N Motor Driver

| Motor Driver Pin | Arduino Pin |
|---|---|
| ENA (Right Motor Speed) | D5 |
| IN1 | D7 |
| IN2 | D8 |
| ENB (Left Motor Speed) | D6 |
| IN3 | D9 |
| IN4 | D10 |

Sensor and driver power connections should follow the hardware configuration, with a common ground between the relevant electronic components.

## Software and Libraries

- **Programming Language:** C++ (Arduino)
- **IDE:** Arduino IDE
- **Library:** NewPing

The NewPing library is used to simplify ultrasonic distance measurement with the HC-SR04 sensor.

### Installation

1. Open the Arduino IDE.
2. Navigate to **Sketch → Include Library → Manage Libraries**.
3. Search for `NewPing`.
4. Install the NewPing library.
5. Open the project source code and upload it to the Arduino Uno.

## Movement Logic

| Sensor Condition | Robot Response |
|---|---|
| Right IR detects, left IR does not | Turns right |
| Left IR detects, right IR does not | Turns left |
| Neither IR sensor triggers a directional condition, distance is 10–30 cm | Moves forward |
| None of the movement conditions are satisfied | Stops |

The IR-based turning conditions take priority over the ultrasonic distance condition in the program.

## Project Limitations

- IR sensors detect objects within their sensing range, not specifically humans.
- The robot does not use camera-based human recognition or identity tracking.
- Movement is based on predefined sensor conditions rather than intelligent path planning.
- The prototype does not implement comprehensive obstacle avoidance.

## Future Improvements

- Camera-based human detection using computer vision.
- Selected-person tracking.
- Improved obstacle avoidance.
- Adaptive following-distance control.
- Voice-command integration.
- Wireless control and monitoring.
- Encoder-based motor control.

## Team THYNK

Developed collaboratively by:

- Muhammad Waqas
- Ali
- Rafay Ahmed
- Muhammad Rohaan Baig

**Course:** ICT  
**Institution:** FAST-NUCES

Special thanks to **Sir Shahbaz Siddiqui** for providing the project components and guidance throughout the development process.

---

*Built as a first-semester Computer Engineering hardware project.*
