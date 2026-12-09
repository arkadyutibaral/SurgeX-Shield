
<h1 align="center">SURGEX SHIELD</h1>

<h3 align="center">Smart Motor Health Detection System</h3>

<p align="center">
  An IoT-based educational prototype for monitoring motor condition using an ESP32.
</p>

<p align="center">
  <strong>TEAM SURGEX | OUTR HACKFEST 2026</strong>
</p>

<hr>

<h2>Project Credit</h2>

<p>
  Developed collaboratively by <strong>Team SURGEX</strong> at
  <strong>Odisha University of Technology and Research (OUTR)</strong>
  for OUTR Hackfest 2026.
</p>

<p>
  This repository is maintained as a team project presentation and
  continuation copy. All original contributors are credited.
</p>

<hr>

<h2>Quick Links</h2>

<ul>
  <li>
    <a href="https://wokwi.com/projects/482685944805488641">
      Live Wokwi Simulation
    </a>
  </li>
  <li>
    <a href="https://github.com/aryaman762/Smart-Motor-Health-Detection-System">
      Original Team SURGEX Repository
    </a>
  </li>
  <li>
    <a href="https://raw.githubusercontent.com/aryaman762/Smart-Motor-Health-Detection-System/main/PROJECT%20PICTURE.jpeg">
      Project Photograph
    </a>
  </li>
  <li>
    <a href="https://raw.githubusercontent.com/aryaman762/Smart-Motor-Health-Detection-System/main/simulation/SMART%20MOTOR%20HEALTH%20DETECTION%20SYSTEM%20CIRCUIT%20DIAGRAM%20-%20TEAM%20SURGEX.png">
      Circuit Diagram
    </a>
  </li>
</ul>

<hr>

<h2>Project Overview</h2>

<p>
  SurgeX Shield demonstrates a low-cost motor-health monitoring concept.
  An ESP32 reads vibration and temperature inputs, accepts simulated
  current and speed values, and presents a condition/health indication
  through a display and alert components.
</p>

<p>
  The objective is to demonstrate how embedded systems and IoT concepts
  can be applied to basic motor-condition monitoring.
</p>

<h2>Key Features</h2>

<ul>
  <li>Vibration monitoring using an MPU6050 sensor.</li>
  <li>Temperature monitoring using a DS18B20 sensor.</li>
  <li>Potentiometer-based simulation of current and speed inputs.</li>
  <li>OLED display for system status.</li>
  <li>LED indicators for visual alerts.</li>
  <li>Buzzer-based warning system.</li>
  <li>Rule-based motor health/status indication.</li>
  <li>Optional cloud-data integration using ThingSpeak.</li>
</ul>

<h2>Hardware and Software</h2>

<table>
  <thead>
    <tr>
      <th>Component</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ESP32 Development Board</td>
      <td>Main controller</td>
    </tr>
    <tr>
      <td>MPU6050</td>
      <td>Vibration and motion measurement</td>
    </tr>
    <tr>
      <td>DS18B20</td>
      <td>Temperature measurement</td>
    </tr>
    <tr>
      <td>Potentiometers</td>
      <td>Simulated current and speed inputs</td>
    </tr>
    <tr>
      <td>OLED Display</td>
      <td>Status output</td>
    </tr>
    <tr>
      <td>LEDs</td>
      <td>Visual indication</td>
    </tr>
    <tr>
      <td>Buzzer</td>
      <td>Audible alert</td>
    </tr>
    <tr>
      <td>Arduino IDE</td>
      <td>Firmware development</td>
    </tr>
    <tr>
      <td>Wokwi</td>
      <td>Circuit simulation</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>Project Images</h2>

<h3>Project Photograph</h3>

<p align="center">
  <a href="https://raw.githubusercontent.com/aryaman762/Smart-Motor-Health-Detection-System/main/PROJECT%20PICTURE.jpeg">
    <img
      src="https://raw.githubusercontent.com/aryaman762/Smart-Motor-Health-Detection-System/main/PROJECT%20PICTURE.jpeg"
      alt="SurgeX Shield Project Photograph"
      width="85%">
  </a>
</p>

<h3>Circuit Diagram</h3>

<p align="center">
  <a href="https://raw.githubusercontent.com/aryaman762/Smart-Motor-Health-Detection-System/main/simulation/SMART%20MOTOR%20HEALTH%20DETECTION%20SYSTEM%20CIRCUIT%20DIAGRAM%20-%20TEAM%20SURGEX.png">
    <img
      src="https://raw.githubusercontent.com/aryaman762/Smart-Motor-Health-Detection-System/main/simulation/SMART%20MOTOR%20HEALTH%20DETECTION%20SYSTEM%20CIRCUIT%20DIAGRAM%20-%20TEAM%20SURGEX.png"
      alt="SurgeX Shield Circuit Diagram"
      width="85%">
  </a>
</p>

<hr>

<h2>Live Simulation</h2>

<p>
  Explore and test the project through the Wokwi simulator.
</p>

<p align="center">
  <a href="https://wokwi.com/projects/482685944805488641">
    <strong>▶ OPEN SURGEX SHIELD SIMULATION</strong>
  </a>
</p>

<p>
  You can inspect the circuit, run the simulation and vary the
  potentiometer inputs to observe changes in the system.
</p>

<hr>

<h2>Source Code and Documentation</h2>

<p>
  The original project files and documentation are available in the
  Team SURGEX source repository:
</p>

<ul>
  <li>
    <a href="https://github.com/aryaman762/Smart-Motor-Health-Detection-System/blob/main/smart_motor_health_CODE%20FOR%20ESP32.ino">
      ESP32 Firmware
    </a>
  </li>
  <li>
    <a href="https://github.com/aryaman762/Smart-Motor-Health-Detection-System/blob/main/simulation/sketch.ino">
      Wokwi Simulation Sketch
    </a>
  </li>
  <li>
    <a href="https://github.com/aryaman762/Smart-Motor-Health-Detection-System/blob/main/simulation/diagram.json">
      Circuit Configuration
    </a>
  </li>
  <li>
    <a href="https://github.com/aryaman762/Smart-Motor-Health-Detection-System/blob/main/simulation/libraries.txt">
      Required Libraries
    </a>
  </li>
  <li>
    <a href="https://github.com/aryaman762/Smart-Motor-Health-Detection-System/blob/main/simulation/wokwi-project.txt">
      Wokwi Project Configuration
    </a>
  </li>
  <li>
    <a href="https://github.com/aryaman762/Smart-Motor-Health-Detection-System/blob/main/docs/wiring.md">
      Wiring Documentation
    </a>
  </li>
  <li>
    <a href="https://github.com/aryaman762/Smart-Motor-Health-Detection-System/blob/main/LICENSE">
      MIT License
    </a>
  </li>
</ul>

<hr>

<h2>Prototype Limitations</h2>

<p>
  <strong>Important:</strong> Current and RPM/speed are represented by
  potentiometer inputs in this prototype. They are not measured by
  dedicated current or RPM sensors.
</p>

<p>
  This project is an educational proof of concept, not a certified
  industrial protection system or a validated predictive-maintenance
  product. It should not be relied upon for safety-critical machinery.
</p>

<hr>

<h2>Team SURGEX</h2>

<p>
  <strong>Odisha University of Technology and Research (OUTR)</strong>
</p>

<ol>
  <li>Aryaman Praharaj</li>
  <li>Anshuman Praharaj</li>
  <li>Ayushman Praharaj</li>
  <li>Arkadyuti Baral</li>
</ol>

<p>
  This is a collaborative group project. All original contributors
  deserve appropriate recognition for their work.
</p>

<hr>

<h2>License</h2>

<p>
  This project is distributed under the <strong>MIT License</strong>.
  Please retain the original copyright and permission notice from the
  <a href="https://github.com/aryaman762/Smart-Motor-Health-Detection-System/blob/main/LICENSE">
    original LICENSE file
  </a>.
</p>

<hr>

<p align="center">
  <strong>SURGEX SHIELD</strong><br>
  TEAM SURGEX | OUTR HACKFEST 2026
</p>
