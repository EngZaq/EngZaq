<h1 align="center">Zaid Al-Qaisi</h1>
<p align="center">
  <b>Mechatronics Engineer · Robotics & Autonomous Systems Software</b><br>
  Final-year Mechatronics Engineering, University of Jordan · Software engineering at 42 Amman
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/zaid-alqaisi"><img src="https://img.shields.io/badge/LinkedIn-zaid--alqaisi-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:zqaisi2004@gmail.com"><img src="https://img.shields.io/badge/Email-zqaisi2004%40gmail.com-D14836?logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Open%20to-Internships-2ea44f" alt="Open to internships">
</p>

---

### About me

I build software that makes machines move on their own: perception, state estimation, mapping, planning and control, from simulation through to real hardware. My engineering degree gives me the mechanics, electronics and control theory; 42's peer-to-peer program gives me low-level C/C++, Linux and systems skills. I like problems where both matter at once.

- 🤖 Focus: **ROS 2, SLAM & localization, motion planning, control, embedded/real-time software**
- 🏎️ Graduation project: an **autonomous F1TENTH race car**, simulation stack and physical vehicle
- 🧑‍🏫 Chairperson of the **Zemex** Mechatronics Club · Robotics & C++ instructor at **Eureka Academy**
- 🎯 Looking for: **robotics / autonomous systems / embedded software internships**

---

### 🏁 Featured: UJ F1TENTH Autonomous Racing Car (graduation project)

A 1/10-scale race car that is dropped on an **unknown track**, explores it, builds a map, localizes itself and plans a racing line, all on ROS 2.

| | Repository | What I built |
|---|---|---|
| 🖥️ | **[f1tenth_uj_sim](https://github.com/EngZaq/f1tenth_uj_sim)** | Full autonomy stack in simulation: unknown-track exploration, SLAM Toolbox mapping, EKF wheel-speed/IMU fusion, AMCL localization, centerline + route optimization with a vehicle-body clearance audit and speed profile, Pure Pursuit control, and a mission controller with stop guards and a watchdog |
| 🚗 | **[f1tenth_uj](https://github.com/EngZaq/f1tenth_uj)** | Bringing it to the real car: LiDAR and IMU drivers, sensor calibration, rf2o laser odometry and SLAM mapping on the vehicle |

**Results and engineering practice**
- End-to-end **automatic mapping mission**: unknown closed circuit → 2.5 cm occupancy grid → topology check → planned trajectory, with no human input
- **~4.7 cm wall RMSE** map accuracy against the ground-truth track
- Traced a map-corruption bug to SLAM **loop closure** (1.6 m / 25° pose jump, 5× worse map) with controlled A/B runs, then added an automated regression check for sudden pose corrections
- Backed by **17 test modules** (trajectory safety, swept-collision, localization confidence…) and **GitHub Actions CI**; the README states plainly what is validated and what is not yet

`ROS 2 Humble` `Python` `SLAM Toolbox` `robot_localization (EKF)` `AMCL` `F1TENTH Gym` `Ubuntu 22.04` `GitHub Actions`

---

### 🛠️ Technical skills

| Area | Tools |
|---|---|
| **Robotics** | ROS 2, SLAM, EKF sensor fusion, AMCL, path planning, Pure Pursuit, LiDAR/IMU integration |
| **Languages** | C, C++ (OOP, templates, STL), Python, Bash, MATLAB |
| **Systems** | Linux, Docker & Docker Compose, Make/CMake, Git, multithreading |
| **Engineering** | Control systems, electrical machines, MATLAB/Simulink, SolidWorks, ANSYS |

---

### 📂 More projects

| Project | Description | Stack |
|---|---|---|
| **[Inception](https://github.com/EngZaq/inseption)** | Containerized web infrastructure: NGINX (TLS 1.2/1.3) → WordPress/PHP-FPM → MariaDB, each built from its own Debian Dockerfile, with a private network, persistent volumes and Docker secrets | Docker, Compose, NGINX, Linux |
| **[CUB3D](https://github.com/EngZaq/CUB3D)** | Raycasting 3D game engine written from scratch in the style of early first-person shooters | C, MiniLibX |
| **[Philosophers](https://github.com/EngZaq/Philosophers)** | Dining-philosophers simulation solving deadlock and data races with threads and mutexes | C, pthreads |
| **[DC Motor Performance Analysis](https://github.com/EngZaq/DC-Motor-Performance-analysis)** | Model and GUI for a shunt-excited DC motor's transient and steady-state behaviour: start-up, loading, braking | MATLAB, Simulink |
| **[C++ Modules 00–08](https://github.com/EngZaq?tab=repositories&q=cpp)** | Progressive C++98 track: classes, inheritance, polymorphism, exceptions, casts, templates and STL containers/algorithms | C++98 |
