# SurgeX-Shield
SurgeX Shield — Smart Motor Health Detection System

An IoT-based educational prototype for monitoring motor condition using an ESP32.

Project Credit

Developed by Team SURGEX at Odisha University of Technology and Research (OUTR) for OUTR Hackfest 2026.

This repository is maintained as a team project presentation and continuation copy. All original contributors are credited.

🔗 Quick Links

- "Live Wokwi Simulation" (https://wokwi.com/projects/482685944805488641)
- "Original Team SURGEX Repository" (https://github.com/aryaman762/Smart-Motor-Health-Detection-System)
- "Project Photograph" (https://raw.githubusercontent.com/aryaman762/Smart-Motor-Health-Detection-System/main/PROJECT%20PICTURE.jpeg)
- "Circuit Diagram" (https://raw.githubusercontent.com/aryaman762/Smart-Motor-Health-Detection-System/main/simulation/SMART%20MOTOR%20HEALTH%20DETECTION%20SYSTEM%20CIRCUIT%20DIAGRAM%20-%20TEAM%20SURGEX.png)

📌 Project Overview

SurgeX Shield demonstrates a low-cost motor-health monitoring concept. An ESP32 reads vibration and temperature inputs, accepts simulated current and speed values, and presents a condition/health indication through a display and alert components.

The objective is to demonstrate how embedded systems and IoT concepts can be applied to basic motor-condition monitoring.

⚙️ Key Features

- Vibration monitoring using an MPU6050 sensor.
- Temperature monitoring using a DS18B20 sensor.
- Potentiometer-based simulation of current and speed inputs.
- OLED display for system status.
- LED indicators for visual alerts.
- Buzzer-based warning system.
- Rule-based motor health/status indication.
- Optional cloud-data integration using ThingSpeak.

🧰 Hardware and Software

Component| Purpose
ESP32 Development Board| Main controller
MPU6050| Vibration and motion measurement
DS18B20| Temperature measurement
Potentiometers| Simulated current and speed inputs
OLED Display| Status output
LEDs| Visual indication
Buzzer| Audible alert
Arduino IDE| Firmware development
Wokwi| Circuit simulation

🖼️ Project Images

Project Photograph

"SurgeX Shield Project" (https://raw.githubusercontent.com/aryaman762/Smart-Motor-Health-Detection-System/main/PROJECT%20PICTURE.jpeg)

Circuit Diagram

"SurgeX Shield Circuit Diagram" (https://raw.githubusercontent.com/aryaman762/Smart-Motor-Health-Detection-System/main/simulation/SMART%20MOTOR%20HEALTH%20DETECTION%20SYSTEM%20CIRCUIT%20DIAGRAM%20-%20TEAM%20SURGEX.png)

🚀 Live Simulation

Explore and test the project through Wokwi:

"▶ RUN SURGEX SHIELD SIMULATION" (https://wokwi.com/projects/482685944805488641)

You can inspect the circuit, run the simulation and vary the potentiometer inputs to observe changes in the system.

📂 Source Code and Documentation

The original project files and documentation are available in the Team SURGEX source repository:

- "ESP32 Firmware" (https://github.com/aryaman762/Smart-Motor-Health-Detection-System/blob/main/smart_motor_health_CODE%20FOR%20ESP32.ino)
- "Wokwi Simulation Sketch" (https://github.com/aryaman762/Smart-Motor-Health-Detection-System/blob/main/simulation/sketch.ino)
- "Circuit Configuration" (https://github.com/aryaman762/Smart-Motor-Health-Detection-System/blob/main/simulation/diagram.json)
- "Required Libraries" (https://github.com/aryaman762/Smart-Motor-Health-Detection-System/blob/main/simulation/libraries.txt)
- "Wokwi Project Configuration" (https://github.com/aryaman762/Smart-Motor-Health-Detection-System/blob/main/simulation/wokwi-project.txt)
- "Wiring Documentation" (https://github.com/aryaman762/Smart-Motor-Health-Detection-System/blob/main/docs/wiring.md)
- "MIT License" (https://github.com/aryaman762/Smart-Motor-Health-Detection-System/blob/main/LICENSE)

⚠️ Prototype Limitations

Current and RPM/speed are represented by potentiometer inputs in this prototype. They are not measured by dedicated current or RPM sensors.

This project is an educational proof of concept, not a certified industrial protection system or a validated predictive-maintenance product. It should not be relied upon for safety-critical machinery.

👥 Team SURGEX

Odisha University of Technology and Research (OUTR)

Project contributors:

1. Aryaman Praharaj
2. Anshuman Praharaj
3. Ayushman Praharaj
4. Arkadyuti Baral

This is a collaborative group project. All original contributors deserve appropriate recognition for their work.

📜 License

This project is distributed under the MIT License.

Please retain the original copyright and permission notice from the "source LICENSE file" (https://github.com/aryaman762/Smart-Motor-Health-Detection-System/blob/main/LICENSE).

---

SURGEX SHIELD | TEAM SURGEX | OUTR HACKFEST 2026
