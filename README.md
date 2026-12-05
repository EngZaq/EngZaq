# Hi, I'm Zaid Al-Qaisi 👋

**Mechatronics Engineering — University of Jordan**
Robotics · Autonomous Systems · ROS 2 · C/C++ · Python

---

## 🏁 Graduation Project — UJ F1TENTH Autonomous Racing Car

A 1/10-scale autonomous race car that explores an unknown track, builds a map with SLAM, localizes itself, and plans a racing trajectory — developed both in simulation and on the physical vehicle.

| Repository | What it is |
|---|---|
| [**f1tenth_uj_sim**](https://github.com/EngZaq/f1tenth_uj_sim) | **Simulation stack** — autonomous unknown-track exploration, SLAM Toolbox mapping, EKF sensor fusion, AMCL localization, centerline/route planning with speed profiling, Pure Pursuit control, and a mission controller with safety watchdogs. ROS 2 Humble · F1TENTH Gym · Python |
| [**f1tenth_uj**](https://github.com/EngZaq/f1tenth_uj) | **Physical car stack** — hardware bringup for the real vehicle: LiDAR and IMU integration, sensor calibration, rf2o laser odometry, and SLAM mapping on the car. ROS 2 · Python |

**Highlights**
- Fully automatic mapping mission: unknown closed circuit → saved 2.5 cm occupancy grid → verified track topology → planned trajectory
- Map accuracy of **~4.7 cm wall RMSE** against the reference track in validated runs
- Engineering log with measured results, failure analysis, and hardware handoff documentation

**Tech:** ROS 2 Humble · Ubuntu 22.04 · SLAM Toolbox · robot_localization (EKF) · AMCL · F1TENTH Gym · Python · CMake

---

## 🛠️ Other work

- **C++ modules** (CPP_00 → cpp08) — object-oriented C++, templates, STL containers
- **[CUB3D](https://github.com/EngZaq/CUB3D)** — raycasting 3D engine in C
- **[Philosophers](https://github.com/EngZaq/Philosophers)** — concurrency with threads and mutexes in C
- **[DC-Motor-Performance-analysis](https://github.com/EngZaq/DC-Motor-Performance-analysis)** — MATLAB GUI for studying DC machine dynamic performance
