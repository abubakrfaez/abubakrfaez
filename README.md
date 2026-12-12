<p align="center">
  <img src="./assets/banner.svg" alt="Abubakr Faez, robotics and digital twin engineer" width="100%">
</p>

<p align="center">
  <a href="https://linkedin.com/in/abubakrfaez"><img src="https://img.shields.io/badge/LinkedIn-Connect-1C4A63?style=flat-square&logo=linkedin&logoColor=EAF4F8&labelColor=06131B"></a>
  <a href="mailto:alghurazi.abubakr@gmail.com"><img src="https://img.shields.io/badge/Email-Reach%20out-1C4A63?style=flat-square&logo=maildotru&logoColor=EAF4F8&labelColor=06131B"></a>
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

**[Calibrated Grey-Box Digital Twin for Energy-Optimal Trajectory Selection](https://github.com/abubakrfaez/cobot-energy-digital-twin)** · MSc Dissertation, Aston University

An offline twin of a Kinova Gen3 7-axis manipulator. It predicts the energy of each candidate trajectory from its planned motion and ranks the candidates before anything runs on the arm. Energy is split into a calibrated rigid-body term, a learned residual and an idle term. The code, data and results are open in the repository.

- Engineered the full chain from machine to decision: synchronised sensor acquisition over the vendor API, signal filtering, 52-feature extraction and structured storage
- Calibrated the rigid-body model in Pinocchio on dedicated Fourier excitation trajectories, cutting the validation torque error by **58.2 percent**
- Tested whether each part earns its place: six industrial tasks, two pools of 1,000 candidates per task, and every prediction committed before the 60 selected trajectories ran on the arm
- The calibrated physics model was the most accurate, at **2.7 and 3.6 percent** mean energy error. The neural residual, trained on 319 measured trajectories, made it worse (3.4 and 6.7 percent): a negative result, reported as such
- Idle draw was four fifths to nine tenths of consumption, so most of the spread between candidates is cycle time. At fixed cycle time, path geometry alone spans **17.9 percent**

`PyTorch` `Pinocchio` `ROS2` `NumPy` `SciPy` `scikit-learn` `Ubuntu`

<br>

<a href="https://github.com/abubakrfaez/autonomous-sailboat-nav">
  <img src="./assets/card-sailboat.jpg" alt="Autonomous surface vessel" width="100%">
</a>

**[Autonomous Surface Vessel](https://github.com/abubakrfaez/autonomous-sailboat-nav)** · Team Lead, Aston University

Waypoint guidance for a wind-driven vessel, running entirely on the vehicle with no external compute.

- Led a team of six and verified the hardware: Arduino Mega 2560, GPS, IMU, anemometer, servos and radio control
- Designed and wrote all of the software in C++: a non-blocking finite state machine with sensor fusion, Jaulin vector field guidance with automatic tacking, a gesture-based operator interface and a Safe Park failsafe
- Designed the tests and ran the tethered canal trials: autonomous waypoint acquisition within **6.1 m against a 7.0 m requirement**

`C++` `Arduino` `GPS` `IMU` `Sensor Fusion` `FSM`

<br>

<a href="https://abubakrfaez.github.io/collaborative-cell-sim/">
  <img src="./assets/card-cell.jpg" alt="Collaborative robot assembly cell" width="100%">
</a>

**[Collaborative Cell Simulator](https://abubakrfaez.github.io/collaborative-cell-sim/)** · Interactive, opens in your browser

A live simulation of the UR10e assembly cell I led at Aston, built to make speed and separation monitoring tangible. You play the operator: feed blanks to the conveyor while the robot runs its pick, assemble and outfeed sequence. Enter the reduced-speed zone and the robot slows. Enter the protective stop zone and it halts, as ISO/TS 15066 requires. Every stop shows up in your cycle time.

Target is the real one from the cell: **75 second cycle, 200 units per day.**

`HTML` `JavaScript` `Canvas`

---

### Further Engineering Work

| Project | What I did | Result |
|---|---|---|
| **Collaborative Robotic Assembly Cell** <br> *Team Lead, Aston University* | Designed a semi-automated UR10e cell, architected the PLC to robot master and slave control logic, integrated an adaptive gripper, nutrunner and 2D vision system | Validated 75 s cycle time against a 200 units per day target, to ISO/TS 15066 for safe 80 Nm operation alongside an operator |
| **EV Battery Thermal Management** <br> *Team Lead, Aston University* | Directed multi-domain electro-thermal simulation in MATLAB and Simscape under 5C fast-charge conditions, designed a hybrid feed-forward and PID coolant control scheme | Reduced peak thermal overshoot by 69.5 percent |

---

### Toolkit

**Languages**

<img src="https://img.shields.io/badge/Python-1C4A63?style=flat-square&logo=python&logoColor=EAF4F8&labelColor=06131B"> <img src="https://img.shields.io/badge/C++-1C4A63?style=flat-square&logo=cplusplus&logoColor=EAF4F8&labelColor=06131B"> <img src="https://img.shields.io/badge/C-1C4A63?style=flat-square&logo=c&logoColor=EAF4F8&labelColor=06131B"> <img src="https://img.shields.io/badge/MATLAB-1C4A63?style=flat-square&logo=mathworks&logoColor=EAF4F8&labelColor=06131B"> <img src="https://img.shields.io/badge/SQL-1C4A63?style=flat-square&logo=postgresql&logoColor=EAF4F8&labelColor=06131B">

**Robotics and Modelling**

<img src="https://img.shields.io/badge/ROS2-1C4A63?style=flat-square&logo=ros&logoColor=EAF4F8&labelColor=06131B"> <img src="https://img.shields.io/badge/Pinocchio-1C4A63?style=flat-square&labelColor=06131B"> <img src="https://img.shields.io/badge/Kinova%20Kortex-1C4A63?style=flat-square&labelColor=06131B"> <img src="https://img.shields.io/badge/UR10e-1C4A63?style=flat-square&labelColor=06131B"> <img src="https://img.shields.io/badge/Simulink-1C4A63?style=flat-square&logo=simulink&logoColor=EAF4F8&labelColor=06131B"> <img src="https://img.shields.io/badge/PyTorch-1C4A63?style=flat-square&logo=pytorch&logoColor=EAF4F8&labelColor=06131B"> <img src="https://img.shields.io/badge/scikit--learn-1C4A63?style=flat-square&logo=scikitlearn&logoColor=EAF4F8&labelColor=06131B">

**Industrial and Embedded**

<img src="https://img.shields.io/badge/PLC%20Control%20Logic-1C4A63?style=flat-square&labelColor=06131B"> <img src="https://img.shields.io/badge/CNC%20Diagnostics-1C4A63?style=flat-square&labelColor=06131B"> <img src="https://img.shields.io/badge/ISO%2023247-1C4A63?style=flat-square&labelColor=06131B"> <img src="https://img.shields.io/badge/ISO%2FTS%2015066-1C4A63?style=flat-square&labelColor=06131B"> <img src="https://img.shields.io/badge/Arduino-1C4A63?style=flat-square&logo=arduino&logoColor=EAF4F8&labelColor=06131B"> <img src="https://img.shields.io/badge/I2C%20%2F%20PWM-1C4A63?style=flat-square&labelColor=06131B"> <img src="https://img.shields.io/badge/Linux-1C4A63?style=flat-square&logo=linux&logoColor=EAF4F8&labelColor=06131B"> <img src="https://img.shields.io/badge/Git-1C4A63?style=flat-square&logo=git&logoColor=EAF4F8&labelColor=06131B">

---

### Background

**MSc Robotics and Autonomous Systems** · Aston University, Birmingham · 2025 to 2026<br>
Outstanding Performance Prize, MSc Robotics and Autonomous Systems<br>
Dissertation: *A Calibrated Grey-Box Offline Digital Twin for Energy-Optimal Trajectory Selection* · Distinction, 71 percent ([code, data and results](https://github.com/abubakrfaez/cobot-energy-digital-twin))

**BSc Electrical and Electronics Engineering** · Gazi University, Ankara · Graduated with Honours

Languages: Arabic (native) · English (professional) · Turkish (professional)

---

### Currently

- Open to graduate, KTP associate and digital twin engineering roles across the UK
- Providing independent AI adoption consultancy and training to start-ups and SMEs

---

<p align="center">
  <sub>Physics where it holds. Data where it does not.</sub>
</p>
