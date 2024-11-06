> This guide will **NOT** use docker.

# Prelude
The easiest way to install ROS Humble on Jetson Orin Nano with Jetpack 5.1.3 (Ubuntu20.04) is install the [Isaac ROS **release-2.1**](https://nvidia-isaac-ros.github.io/v/release-2.1/getting_started/isaac_ros_buildfarm_cdn.html). However, we could not get the [RTAB-Map](https://github.com/introlab/rtabmap_ros/tree/ros2) to work with [RealSense](https://github.com/IntelRealSense/realsense-ros) cameras. So, we decided to build [ROS 2 Humble](https://docs.ros.org/en/humble/index.html) from source.

This guide refers to the official [build from source guide](https://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Development-Setup.html) with extended ROS2 packages.

# System Setup
## Set Locale
```console
locale  # check for UTF-8

sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale  # verify settings
```

## Add the ROS 2 apt repository
1. Enobale Ubuntu Universe Repository
```console
sudo apt install software-properties-common
sudo add-apt-repository universe
```
2. Add the ROS 2 GPG key 
```console
sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
```
3. Add the repository to your sources list
```console
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

## Install development tools and ROS tools
1. Install common packages
```console
sudo apt update && sudo apt install -y \
  python3-flake8-docstrings \
  python3-pip \
  python3-pytest-cov \
  ros-dev-tools \
```
> Make sure you don't get warning or error messages regarding the GPG key.

2. Install python packages
```console
python3 -m pip install -U \
   flake8-blind-except \
   flake8-builtins \
   flake8-class-newline \
   flake8-comprehensions \
   flake8-deprecated \
   flake8-import-order \
   flake8-quotes \
   "pytest>=5.3" \
   pytest-repeat \
   pytest-rerunfailures \
```

# Get ROS 2 Source Code
Create a workspace and clone all repos:
```console
mkdir -p ~/ros/humble/src
cd ~/ros/humble
vcs import --input https://raw.githubusercontent.com/ros2/ros2/humble/ros2.repos src
``` 




