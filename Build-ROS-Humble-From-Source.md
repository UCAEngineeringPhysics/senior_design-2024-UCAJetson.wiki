> This guide will **NOT** use docker.

# Intro
The easiest way to install ROS Humble on Jetson Orin Nano with Jetpack 5.1.3 (Ubuntu20.04) is install the [Isaac ROS **release-2.1**](https://nvidia-isaac-ros.github.io/v/release-2.1/getting_started/isaac_ros_buildfarm_cdn.html). However, we could not get the [RTAB-Map](https://github.com/introlab/rtabmap_ros/tree/ros2) to work with [RealSense](https://github.com/IntelRealSense/realsense-ros) cameras. So, we decided to build [ROS 2 Humble](https://docs.ros.org/en/humble/index.html) from source.

This guide refers to the official [build from source guide](https://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Development-Setup.html) with extended ROS2 packages.

# System Setup
## Increase SWAP Space
[How To Add Swap Space](https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-20-04)
> And I added 20Gb. 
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
1. Enable Ubuntu Universe Repository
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
  libboost-all-dev \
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
Create a source workspace and clone all base repos:
```console
mkdir -p ~/ros/humble/src
cd ~/ros/humble/src
vcs import --input https://raw.githubusercontent.com/ros2/ros2/humble/ros2.repos
``` 
The source workspace should look like this:
```
/home/<username>/ros/humble/src/
├── ament
├── eclipse-cyclonedds
├── eclipse-iceoryx
├── eProsima
├── ignition
├── osrf
├── ros
├── ros2
├── ros-perception
├── ros-planning
├── ros-tooling
└── ros-visualization
```

## Extend Base Collections with more Flavors
```console
cd ~/ros/humble/src  # make sure you are still at the right location
git clone https://github.com/ros/diagnostics.git -b ros2-humble  # rs depend
git clone https://github.com/ros-perception/vision_opencv.git -b humble  # rs depend
git clone https://github.com/ros-perception/perception_pcl.git -b ros2  # rs depend
git clone https://github.com/ros-perception/pcl_msgs.git -b ros2  # rs depend
git clone https://github.com/christianrauch/apriltag_msgs.git  # rtabmap depend
git clone https://github.com/ros/bond_core.git -b ros2  # nav2 depend
git clone https://github.com/BehaviorTree/behaviortree_cpp_v3-release.git -b release/humble/behaviortree_cpp_v3/3.8.7-1  # nav2 depend
git clone https://github.com/ros/angles.git -b ros2  # nav2 depend
git clone https://github.com/ros2-gbp/ompl-release.git -b release/humble/ompl
git clone https://github.com/CCNYRoboticsLab/imu_tools.git -b humble 
git clone https://github.com/IntelRealSense/realsense-ros.git -b ros2-master
git clone https://github.com/ros-navigation/navigation2.git -b humble
git clone https://github.com/introlab/rtabmap.git
git clone https://github.com/introlab/rtabmap_ros.git -b ros2
```

## Install Dependencies using `rosdep`
```console
cd ~/ros/humble/  # Get ready to build
sudo apt upgrade
sudo rosdep init
rosdep update
rosdep install --from-paths src --ignore-src -r -y --skip-keys "fastcdr rti-connext-dds-6.0.1 urdfdom_headers"
```

## Build the Code in the Workspace
```console
cd ~/ros/humble/
export MAKEFLAGS="-j4" # using all 6 cores may lead to unexpected termination
colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release --packages-ignore nav2_mppi_controller nav2_system_tests nav2_behaviors
```

# Post-Installation
## Get ROS Environment Ready for Future Usage
```console
echo "source ~/ros/humble/install/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

## Demo Test
1. Run `talker` from `demo_nodes_cpp` package:
```console
ros2 run demo_nodes_cpp talker
```
2. Open a new terminal and run `listener` from `demo_nodes_py` package:
```console
ros2 run demo_nodes_py listener
```

# Outro
Test handheld camera SLAM refer to [RTABMAP Usage](RTABMAP-Usage) guide.  


