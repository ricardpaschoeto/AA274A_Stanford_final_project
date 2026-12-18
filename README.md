# Autonomous Food-Delivery Robot — Stanford AA274A Final Project

Final project for **Stanford AA274A: Principles of Robot Autonomy I**: a TurtleBot that explores an unknown city environment, localizes the food vendors, and autonomously picks up and delivers food orders back to home base — integrating SLAM/localization, mapping, motion planning, control, and object detection in a ROS/Gazebo simulation.

Part of my Stanford Graduate Certificate in Robotics and Autonomous Systems (in progress, expected June 2027). Course homework solutions live in [AA274A_Stanford_Robotics_Homeworks](https://github.com/ricardpaschoeto/AA274A_Stanford_Robotics_Homeworks), where this project is linked as a submodule.

## System overview

The robot runs a full autonomy stack in simulation:

- **Localization & mapping:** gmapping-based SLAM, map registration/fixing utilities, and a localization node fusing odometry and scan data.
- **Planning:** grid-based A\* planning (`grids.py`, `navigator.py`) with path smoothing, goal commanding, and multi-goal sequencing for vendor pickup and delivery.
- **Control:** heading and pose controllers with visual servoing for final approach to vendors.
- **Perception:** MobileNet-SSD object detection (TensorFlow model included) for recognizing vendors/signs, with detection visualization and camera relay nodes.
- **Supervision:** a finite-state supervisor (`supervisor.py`, `supervisor_nav.py`) orchestrating exploration, pickup, and delivery phases.
- **Simulation:** Gazebo worlds (city, arena, maze, signs), TurtleBot3 Burger models with camera/lidar/gripper variants, and RViz configurations for localization and navigation.

## Repository layout

- `scripts/` — ROS nodes: localization, navigation, planning, control, detection, supervision, teleoperation
- `world/` — Gazebo worlds (project city, arena, maze, signs)
- `models/`, `robots/`, `urdf/` — environment and TurtleBot3 descriptions
- `launch/` — ROS launch files; `rviz/` — visualization configs
- `tfmodels/` — detection models and label maps
- `pictures/` — result screenshots (FSM, A\* paths, city map, robot)

## How to run

Requires a ROS (catkin) workspace with Gazebo and TurtleBot3 packages, as used in the AA274A course environment:

```bash
# inside your catkin workspace
catkin_make && source devel/setup.bash
roslaunch <package> <launch-file>   # see launch/ for city/navigation setups
```

Course-specific environment scripts (`roslocal.sh`, `rostb3.sh`) are included for reference. This is coursework built on the AA274A starter framework; the autonomy integration, planning/control tuning, and project logic are my work.

## Author

**Ricardo Paschoeto** — Electronic & Computer Engineer; machine learning and instrumentation & control for safety-critical industrial systems.
[LinkedIn](https://www.linkedin.com/in/ricardo-paschoeto-719a9824/) · [GitHub](https://github.com/ricardpaschoeto)
