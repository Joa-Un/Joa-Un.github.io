### Bachelor's Thesis

**Thesis:** Remote Control of a Two-Wheeled Self-Balancing Vehicle via Accelerometer Data Manipulation  
**Project type:** Bachelor's Thesis – Tampere University  
**Technologies:** C, ESP32, Arduino IDE, I2C, MPU-6050, Embedded Systems, Logic Analyzer  

<img
  src="../../assets/projects/bachelors_thesis/thumbnail.jpg"
  alt="Citybot Offroad Self-balance"
  width="25%">
</img>

#### Overview

The thesis investigates the feasibility of remotely controlling a two-wheeled self-balancing vehicle (Citybot Offroad Self-Balance) without permanently modifying its original hardware or firmware.

The proposed approach involves integrating an ESP32 microcontroller between the vehicle's MPU-6050 inertial measurement unit (IMU) and its main Atmega32 microcontroller. By intercepting and manipulating accelerometer data over the I2C bus, the system aims to influence the vehicle's built-in balancing controller and enable remote movement.

<img
  src="../../assets/projects/bachelors_thesis/system.jpg"
  alt="Testing setup"
  width="25%">
</img>

#### Development & Implementation

- **Reverse Engineering:** Investigated the vehicle's electronics, sensor interfaces and existing control architecture.
- **Embedded Programming:** Developed ESP32 firmware to act as an intermediary between the IMU and the vehicle's main processor.
- **I2C Communication:** Implemented sensor data interception, forwarding and manipulation while maintaining compatibility with the original system.
- **Hardware Integration:** Designed and implemented the required electrical connections, integrating the ESP32 without permanently modifying the vehicle.
- **Debugging & Testing:** Used a logic analyzer and PulseView to investigate I2C communication timing, identify synchronization issues and analyze hardware-related failures.
- **Hardware Troubleshooting:** Investigated communication instability potentially caused by electromagnetic interference from the vehicle's motors.

#### Results & Skills Developed

Successfully implemented an intermediary microcontroller capable of intercepting, forwarding and modifying IMU data without modifying the vehicle's original firmware.

Although hardware-related communication instability prevented the completion of the remote control functionality, the project provided practical experience in reverse engineering, embedded systems integration, low-level communication protocols and debugging real-world hardware.