<p align="center">
  <img src="./assets/banner.svg" alt="Abubakr Faez, robotics and digital twin engineer" width="100%">
</p>

<p align="center">
  <a href="https://linkedin.com/in/abubakrfaez"><img src="https://img.shields.io/badge/LinkedIn-Connect-1C4A63?style=flat-square&logo=linkedin&logoColor=EAF4F8&labelColor=06131B"></a>
  <a href="mailto:alghurazi.abubakr@outlook.com"><img src="https://img.shields.io/badge/Email-Reach%20out-1C4A63?style=flat-square&logo=maildotru&logoColor=EAF4F8&labelColor=06131B"></a>

  <img src="https://img.shields.io/badge/Birmingham,%20UK-1C4A63?style=flat-square&logo=googlemaps&logoColor=EAF4F8&labelColor=06131B">
  <img src="https://img.shields.io/badge/Right%20to%20work-UK,%20no%20sponsorship-1C4A63?style=flat-square&labelColor=06131B">
</p>

---

### About

I work on the layer where a robot's physics model meets its measured behaviour.

Rigid-body dynamics tell you what a machine *should* consume. The meter tells you what it *actually* consumed. The difference is friction, transmission loss and drive electronics, and it is where most of the energy goes. My dissertation closes that gap with a grey-box twin that predicts a Kinova Gen3's energy draw before a trajectory is ever executed, then ranks candidate motions so the cheaper one gets chosen.

Underneath that sits shop-floor experience: fault diagnosis across a fleet of over 200 CNC machine tools, PLC control logic, and collaborative cell design to ISO/TS 15066. I write the embedded C++ that drives hardware and the Python that models it.

**Interests:** digital twins · physics-informed machine learning · collaborative robotics · industrial data acquisition · Industry 4.0 and ISO 23247

---

### Selected Work

<a href="https://github.com/abubakrfaez/cobot-energy-digital-twin">
  <img src="./assets/card-twin.jpg" alt="Energy-optimal robotics digital twin" width="100%">
</a>

**[Industrial Digital Twin for Energy Prediction and Decision Support](https://github.com/abubakrfaez/cobot-energy-digital-twin)** · MSc Dissertation, Aston University

A grey-box twin of a Kinova Gen3 7-axis manipulator. A rigid-body physics model provides the mechanical baseline; a neural residual network learns the unmodelled friction and electrical losses on top of it.

- Engineered the full chain from machine to decision: synchronised sensor acquisition over the vendor API, signal filtering, 52-feature extraction and structured storage
- Deployed as a decision support engine across 11 production tasks, delivering a measured **13.5 to 19.5 percent energy reduction** with 100 percent ranking accuracy over 63 hardware trials
- Reached **2.6 to 6.2 percent prediction error from 319 samples**, where purely data-driven methods need on the order of 60,000, by embedding process physics into the model

`PyTorch` `Pinocchio` `ROS2` `NumPy` `SciPy` `scikit-learn` `Ubuntu`

<br>

<a href="https://github.com/abubakrfaez/autonomous-sailboat-nav">
  <img src="./assets/card-sailboat.jpg" alt="Autonomous surface vessel" width="100%">
</a>

**[Autonomous Surface Vessel](https://github.com/abubakrfaez/autonomous-sailboat-nav)** · Aston University

Waypoint guidance for a wind-driven vessel, running entirely on the vehicle with no external compute.

- Architected a non-blocking C++ finite state machine on an Arduino Mega 2560 with GPS, IMU and anemometer sensor fusion
- Implemented the Jaulin vector field guidance law with automatic tacking, a gesture-based operator interface and a Safe Park failsafe
- Led the open-water trial programme to autonomous waypoint acquisition within **6.1 m against a 7.0 m requirement**

`C++` `Arduino` `GPS` `IMU` `Sensor Fusion` `FSM`
<br>

**[Collaborative Cell Simulator](https://abubakrfaez.github.io/collaborative-cell-sim/)** · Interactive

A browser simulation of the UR5e assembly cell I led at Aston, built to make speed and separation monitoring tangible. You play the operator: feed blanks to the conveyor while the robot runs its pick, assemble and outfeed sequence. Enter the reduced-speed zone and the robot slows; enter the protective stop zone and it halts, as ISO/TS 15066 requires. Every stop shows up in your takt time. Target is the real one from the cell: 75 second takt, 200 units per day.

`Canvas` `2-link inverse kinematics` `FSM` `ISO/TS 15066`
---

### Further Engineering Work

| Project | What I did | Result |
|---|---|---|
| **Collaborative Robotic Assembly Cell** <br> *Team Lead, Aston University* | Designed a semi-automated UR5e cell, architected the PLC to robot master and slave control logic, integrated an adaptive gripper, nutrunner and 2D vision system | Validated 75 s cycle time against a 200 units per day target, to ISO/TS 15066 for safe 80 Nm operation alongside an operator |
| **EV Battery Thermal Management** <br> *Team Lead, Aston University* | Directed multi-domain electro-thermal simulation in MATLAB and Simscape under 5C fast-charge conditions, designed a hybrid feed-forward and PID coolant control scheme | Reduced peak thermal overshoot by 69.5 percent |

---

### Toolkit

**Languages**

<img src="https://img.shields.io/badge/Python-1C4A63?style=flat-square&logo=python&logoColor=EAF4F8&labelColor=06131B">
<img src="https://img.shields.io/badge/C++-1C4A63?style=flat-square&logo=cplusplus&logoColor=EAF4F8&labelColor=06131B">
<img src="https://img.shields.io/badge/C-1C4A63?style=flat-square&logo=c&logoColor=EAF4F8&labelColor=06131B">
<img src="https://img.shields.io/badge/MATLAB-1C4A63?style=flat-square&logo=mathworks&logoColor=EAF4F8&labelColor=06131B">
<img src="https://img.shields.io/badge/SQL-1C4A63?style=flat-square&logo=postgresql&logoColor=EAF4F8&labelColor=06131B">

**Robotics and Modelling**

<img src="https://img.shields.io/badge/ROS2-1C4A63?style=flat-square&logo=ros&logoColor=EAF4F8&labelColor=06131B">
<img src="https://img.shields.io/badge/Pinocchio-1C4A63?style=flat-square&labelColor=06131B">
<img src="https://img.shields.io/badge/Kinova%20Kortex-1C4A63?style=flat-square&labelColor=06131B">
<img src="https://img.shields.io/badge/UR5e-1C4A63?style=flat-square&labelColor=06131B">
<img src="https://img.shields.io/badge/Simulink-1C4A63?style=flat-square&logo=simulink&logoColor=EAF4F8&labelColor=06131B">
<img src="https://img.shields.io/badge/PyTorch-1C4A63?style=flat-square&logo=pytorch&logoColor=EAF4F8&labelColor=06131B">
<img src="https://img.shields.io/badge/scikit--learn-1C4A63?style=flat-square&logo=scikitlearn&logoColor=EAF4F8&labelColor=06131B">

**Industrial and Embedded**

<img src="https://img.shields.io/badge/PLC%20Control%20Logic-1C4A63?style=flat-square&labelColor=06131B">
<img src="https://img.shields.io/badge/CNC%20Diagnostics-1C4A63?style=flat-square&labelColor=06131B">
<img src="https://img.shields.io/badge/ISO%2023247-1C4A63?style=flat-square&labelColor=06131B">
<img src="https://img.shields.io/badge/ISO%2FTS%2015066-1C4A63?style=flat-square&labelColor=06131B">
<img src="https://img.shields.io/badge/Arduino-1C4A63?style=flat-square&logo=arduino&logoColor=EAF4F8&labelColor=06131B">
<img src="https://img.shields.io/badge/I2C%20%2F%20PWM-1C4A63?style=flat-square&labelColor=06131B">
<img src="https://img.shields.io/badge/Linux-1C4A63?style=flat-square&logo=linux&logoColor=EAF4F8&labelColor=06131B">
<img src="https://img.shields.io/badge/Git-1C4A63?style=flat-square&logo=git&logoColor=EAF4F8&labelColor=06131B">

---

### Background

**MSc Robotics and Autonomous Systems** · Aston University, Birmingham · 2025 to 2026

**BSc Electrical and Electronics Engineering** · Gazi University, Ankara · Graduated with Honours

Languages: Arabic (native) · English (professional) · Turkish (professional)

---

### Currently

- Completing the MSc dissertation on energy-optimal trajectory planning for industrial manipulators
- Open to graduate, KTP associate and digital twin engineering roles across the UK
- Providing independent AI adoption consultancy and training to start-ups and SMEs

---

<p align="center">
  <sub>Physics where it holds. Data where it does not.</sub>
</p>
