# 1 Launch realsense camera
```console
ros2 launch realsense2_camera rs_launch.py align_depth.enable:=true unite_imu_method:=2 enable_gyro:=true enable_accel:=true
```
> You may need to unplug the camera and plug it back in if this process was terminated.

# 2 Launch rtabmap-ros
```console
ros2 launch rtabmap_launch rtabmap.launch.py rtabmap_args:="--delete_db_on_start" rgb_topic:=/camera/camera/color/image_raw depth_topic:=/camera/camera/aligned_depth_to_color/image_raw camera_info_topic:=/camera/camera/color/camera_info frame_id:=camera_link imu_topic:=/camera/camera/imu rviz:=true
```