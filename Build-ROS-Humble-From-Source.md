> This guide will **NOT** use docker.

# Prelude
The easiest way to install ROS Humble on Jetson Orin Nano with Jetpack 5.1.3 (Ubuntu20.04) is install the [Isaac ROS **release-2.1**](https://nvidia-isaac-ros.github.io/v/release-2.1/getting_started/isaac_ros_buildfarm_cdn.html). However, we could not get the [RTAB-Map](https://github.com/introlab/rtabmap_ros/tree/ros2) to work with [RealSense](https://github.com/IntelRealSense/realsense-ros) cameras. So, we decided to build [ROS 2 Humble](https://docs.ros.org/en/humble/index.html) from source.

This guide refers to the official [build from source guide](https://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Development-Setup.html) with extended ROS2 packages.

# System 