# ROS 2 Odometry & Control: Differential-Drive Robot (Python)

This repository is where I am learning differential-drive robot fundamentals in ROS 2 Jazzy: nodes, kinematics, control, TF2, wheel odometry, probability, and Kalman-filter sensor fusion, simulated in Gazebo.

**Status:** In progress

## Tech Stack

| Component | Tool |
| --- | --- |
| Robotics framework | ROS 2 Jazzy |
| Operating system | Ubuntu 24.04 |
| Simulation | Gazebo Harmonic |
| Visualization | RViz2 |
| Language | Python (rclpy) |
| Build tool | colcon |

## Progress

- [ ] ROS 2 fundamentals
- [ ] Locomotion
- [ ] Control
- [ ] Kinematics
- [ ] Differential kinematics
- [ ] TF2
- [ ] Odometry
- [ ] Probability for robotics
- [ ] Sensor fusion (Kalman filter)

## Build & Run

```bash
cd ~/bumperbot_ws
colcon build --symlink-install
source install/setup.bash
ros2 run bumperbot_py_examples <node_name>
```

Replace `<node_name>` with the node you want to run.

## Related

The real robot (C++) lives in my bumperbot repo.

## Acknowledgments

Robot design and portions of the code are adapted from AntoBrandi's Bumperbot (Apache License 2.0).
