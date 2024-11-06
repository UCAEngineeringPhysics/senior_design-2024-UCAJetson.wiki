# Pre-Requisites: `imu_filter_madgwick` Configuration
1. Remap input imu topic name to `/camera/camera/imu` (from `realsense2_camera`) and output topic name to `/imu_fused` (or whatever you prefer). Change the `return` section in launch file at `<ros_workspace>/src/imu_tools/imu_filter_madgwick/launch/imu_filter.launch.py` to be:
```python
    return launch.LaunchDescription(
        [
            launch_ros.actions.Node(
                package='imu_filter_madgwick',
                executable='imu_filter_madgwick_node',
                name='imu_filter',
                output='screen',
                remappings=[
                    ('/imu/data_raw', 'camera/camera/imu'),
                    ('/imu/data', 'imu_fused'),
                ],
                parameters=[os.path.join(config_dir, 'imu_filter.yaml')],
            )
        ]
    )
```
                                                                                                                                                                                                                                                                
2. Update config file at `<ros_workspace>/src/imu_tools/imu_filter_madgwick/config/imu_filter.yaml` as follows:
```yaml
imu_filter:
  ros__parameters:
    stateless: false
    use_mag: false
    publish_tf: false
    reverse_tf: false
    fixed_frame: "odom"
    constant_dt: 0.0
    publish_debug_topics: false
    world_frame: "enu"
    gain: 0.1
    zeta: 0.0
    mag_bias_x: 0.0
    mag_bias_y: 0.0
    mag_bias_z: 0.0
    orientation_stddev: 0.0
```

3. Build the `imu_filter_madgwick` Package Agian
```console
cd <ros_workspace>
colcon build --symlink-install --packages-select imu_filter_madgwick
```

# 1 Launch realsense camera
```console
ros2 launch realsense2_camera rs_launch.py align_depth.enable:=true unite_imu_method:=1 enable_gyro:=true enable_accel:=true init_reset:=true
```

# 2 Launch IMU Filter
In a new terminal:
```console
ros2 launch imu_filter_madgwick imu_filter.launch.py 
```

# 3 Launch rtabmap-ros
In a new terminal:
```console
ros2 launch rtabmap_launch rtabmap.launch.py rtabmap_args:="--delete_db_on_start" rgb_topic:=/camera/camera/color/image_raw depth_topic:=/camera/camera/aligned_depth_to_color/image_raw camera_info_topic:=/camera/camera/color/camera_info frame_id:=camera_link imu_topic:=/imu_fused rviz:=true rtabmap_viz:=false
```

# Nodes and Topics Topology
![rqt_graph](https://github.com/UCAEngineeringPhysics/senior_design-2024-UCAJetson/blob/7d99b6ef5b9df21c08f213d7edb280b093d9a56c/images/debug/rtabmap_realsense_node_graph.png)
