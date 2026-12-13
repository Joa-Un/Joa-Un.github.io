# Joakim Unha's Project Portfolio
A collection of robotics, automation, embedded systems and electronics projects from university studies, research and personal development.

## **Wireless Sensor Box (WSB)**

!TODO thumbnail  
**Project type:** University work project  
**Technologies:** C, C++, Python, ESP32-C6, ROS 2, Wi-Fi, UDP, SPI, CAN

### **Overview**

The Wireless Sensor Box (WSB) is a modular wireless sensor system developed as part of a work project at Tampere University. Its purpose is to collect motion and sensor data from industrial equipment and transmit it wirelessly to a computer for further processing and integration with ROS 2-based systems.  

The system is built around an ESP32-C6 microcontroller and integrates a BNO086 inertial measurement unit (IMU), battery power supply and supporting electronics. The enclosure and mounting components were designed and manufactured using 3D printing.

#### **System Architecture**

The primary version of the sensor box uses an ESP32-C6 to acquire motion data from the BNO086 IMU over SPI. The microcontroller processes the incoming sensor data and transmits it over Wi-Fi using UDP packets.  
A receiver node running on a laptop listens for incoming UDP packets, processes the received sensor measurements and publishes the data as ROS 2 topics. This makes the sensor measurements available to other ROS 2 nodes and applications.

#### **Data flow**

1. Sensor acquisition: ESP32-C6 reads IMU measurements over SPI.  
2. Data transmission: Sensor data is transmitted wirelessly over Wi-Fi using UDP.  
3. Data reception: A Python-based receiver application running on a laptop receives the UDP packets.  
4. ROS 2 integration: The receiver processes the data and publishes it to ROS 2 topics.  

### **CAN Bus Version**

An alternative version of the sensor box was developed for CAN-bus sensors.  

This version reads data from a SICK wire draw encoder and an IMU over CAN bus. The ESP32 receives and processes the CAN messages before forwarding the sensor data over Wi-Fi using UDP to a receiving computer.  

This architecture allows data from multiple sensor sources to be collected and integrated into the same ROS 2-based processing environment.  

### **My Contributions & Skills Developed**

- Embedded programming: Developed ESP32 firmware using C and ESP-IDF.
- Sensor integration: Integrated BNO086 IMU communication over SPI and worked with CAN bus-based sensor interfaces.
- Wireless communication: Implemented Wi-Fi communication and UDP-based data transmission.
- ROS 2 integration: Developed receiver-side software for processing UDP packets and publishing sensor data as ROS 2 topics.
- Software development: Worked with C, C++ and Python across embedded and computer-side applications.
- Electronics design: Worked on electronic schematics, component selection and system integration.
- Mechanical design: Designed and 3D-printed enclosures and mounting components.

### **Project Media**

Pictures and videos of the project.

#### **System in Operation**

<video controls width="25%">
  <source src="assets/projects/WSB/box_demo.mp4" 
  type="video/mp4">
</video>

#### System Overview TODO

<img
  src="assets/projects/WSB/TODO.jpg"
  alt="TODO"
  width="25%">
/>


#### Hardware & Electronics

TODO

#### Additional Images

TODO

## Bosch Future Mobility Challenge

TODO  

## Master's Thesis

TODO  

## Robotics Project Work

TODO  

## Advanced Robotics -course Final Project

TODO  

## Smaller projects 

### Bachelor's Thesis

TODO  

### Hoverboard hack (WIP)

TODO

### Electronic Scale

TODO

