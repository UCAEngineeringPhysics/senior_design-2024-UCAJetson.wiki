# 1 Launch realsense camera
```console
ros2 launch realsense2_camera rs_launch.py align_depth.enable:=true unite_imu_method:=2 enable_gyro:=true enable_accel:=true
```
> You may need to unplug the camera and plug it back in if this process was terminated.

# 2 Launch rtabmap-ros
```console
ros2 launch rtabmap_launch rtabmap.launch.py rtabmap_args:="--delete_db_on_start" rgb_topic:=/camera/camera/color/image_raw depth_topic:=/camera/camera/aligned_depth_to_color/image_raw camera_info_topic:=/camera/camera/color/camera_info frame_id:=camera_link imu_topic:=/camera/camera/imu rviz:=true
```

# Nodes and Topics Topology
![rqt_graph](https://github.com/UCAEngineeringPhysics/senior_design-2024-UCAJetson/blob/7d99b6ef5b9df21c08f213d7edb280b093d9a56c/images/debug/rtabmap_realsense_node_graph.png)

# Output
```console
[INFO] [launch]: All log files can be found below /home/pbd0/.ros/log/2024-11-03-17-27-34-565028-1900x-6027
[INFO] [launch]: Default logging verbosity is set to INFO
[INFO] [rgbd_odometry-1]: process started with pid [6028]
[INFO] [rtabmap-2]: process started with pid [6030]
[INFO] [rtabmap_viz-3]: process started with pid [6032]
[INFO] [point_cloud_xyzrgb-5]: process started with pid [6036]
[INFO] [rviz2-4]: process started with pid [6034]
[rtabmap-2] [INFO] [1730676455.419227016] [rtabmap.rtabmap]: rtabmap(maps): latch                      = true
[rtabmap-2] [INFO] [1730676455.419661981] [rtabmap.rtabmap]: rtabmap(maps): map_filter_radius          = 0.000000
[rtabmap-2] [INFO] [1730676455.419701917] [rtabmap.rtabmap]: rtabmap(maps): map_filter_angle           = 30.000000
[rtabmap-2] [INFO] [1730676455.419719761] [rtabmap.rtabmap]: rtabmap(maps): map_cleanup                = true
[rtabmap-2] [INFO] [1730676455.419733557] [rtabmap.rtabmap]: rtabmap(maps): map_always_update          = false
[rtabmap-2] [INFO] [1730676455.419746141] [rtabmap.rtabmap]: rtabmap(maps): map_empty_ray_tracing      = true
[rtabmap-2] [INFO] [1730676455.419762622] [rtabmap.rtabmap]: rtabmap(maps): cloud_output_voxelized     = true
[rtabmap-2] [INFO] [1730676455.419776128] [rtabmap.rtabmap]: rtabmap(maps): cloud_subtract_filtering   = false
[rtabmap-2] [INFO] [1730676455.419815873] [rtabmap.rtabmap]: rtabmap(maps): cloud_subtract_filtering_min_neighbors = 2
[rtabmap-2] [INFO] [1730676455.419917476] [rtabmap.rtabmap]: rtabmap(maps): octomap_tree_depth         = 16
[point_cloud_xyzrgb-5] [INFO] [1730676455.426287913] [point_cloud_xyzrgb]: Approximate time sync = false
[rtabmap_viz-3] [INFO] [1730676455.431027185] [rtabmap.rtabmap_viz]: rtabmap_viz: Using configuration from "/home/pbd0/.ros/rtabmapGUI.ini"
[rgbd_odometry-1] [INFO] [1730676455.444216070] [rtabmap.rgbd_odometry]: Odometry: frame_id               = camera_link
[rgbd_odometry-1] [INFO] [1730676455.444539874] [rtabmap.rgbd_odometry]: Odometry: odom_frame_id          = odom
[rgbd_odometry-1] [INFO] [1730676455.444576474] [rtabmap.rgbd_odometry]: Odometry: publish_tf             = true
[rgbd_odometry-1] [INFO] [1730676455.444592304] [rtabmap.rgbd_odometry]: Odometry: wait_for_transform     = 0.200000
[rgbd_odometry-1] [INFO] [1730676455.444618123] [rtabmap.rgbd_odometry]: Odometry: log_to_rosout_level    = 4
[rgbd_odometry-1] [INFO] [1730676455.444652217] [rtabmap.rgbd_odometry]: Odometry: initial_pose           = xyz=0.000000,0.000000,0.000000 rpy=0.000000,-0.000000,0.000000
[rgbd_odometry-1] [INFO] [1730676455.444665242] [rtabmap.rgbd_odometry]: Odometry: ground_truth_frame_id  = 
[rgbd_odometry-1] [INFO] [1730676455.444675612] [rtabmap.rgbd_odometry]: Odometry: ground_truth_base_frame_id = 
[rgbd_odometry-1] [INFO] [1730676455.444686012] [rtabmap.rgbd_odometry]: Odometry: config_path            = 
[rgbd_odometry-1] [INFO] [1730676455.444697403] [rtabmap.rgbd_odometry]: Odometry: publish_null_when_lost = true
[rgbd_odometry-1] [INFO] [1730676455.444706220] [rtabmap.rgbd_odometry]: Odometry: publish_compressed_sensor_data = false
[rgbd_odometry-1] [INFO] [1730676455.444716429] [rtabmap.rgbd_odometry]: Odometry: guess_frame_id         = 
[rgbd_odometry-1] [INFO] [1730676455.444725917] [rtabmap.rgbd_odometry]: Odometry: guess_min_translation  = 0.000000
[rgbd_odometry-1] [INFO] [1730676455.444738311] [rtabmap.rgbd_odometry]: Odometry: guess_min_rotation     = 0.000000
[rgbd_odometry-1] [INFO] [1730676455.444754812] [rtabmap.rgbd_odometry]: Odometry: guess_min_time         = 0.000000
[rgbd_odometry-1] [INFO] [1730676455.444767646] [rtabmap.rgbd_odometry]: Odometry: expected_update_rate   = 0.000000 Hz
[rgbd_odometry-1] [INFO] [1730676455.444777185] [rtabmap.rgbd_odometry]: Odometry: max_update_rate        = 0.000000 Hz
[rgbd_odometry-1] [INFO] [1730676455.444786532] [rtabmap.rgbd_odometry]: Odometry: min_update_rate        = 0.000000 Hz
[rgbd_odometry-1] [INFO] [1730676455.444794928] [rtabmap.rgbd_odometry]: Odometry: wait_imu_to_init       = false
[rgbd_odometry-1] [INFO] [1730676455.444802643] [rtabmap.rgbd_odometry]: Odometry: sensor_data_compression_format = .jpg
[rgbd_odometry-1] [INFO] [1730676455.444810307] [rtabmap.rgbd_odometry]: Odometry: sensor_data_parallel_compression = true
[rgbd_odometry-1] [INFO] [1730676455.444826929] [rtabmap.rgbd_odometry]: Odometry: stereoParams_=0 visParams_=1 icpParams_=0
[rtabmap-2] [INFO] [1730676455.444637459] [rtabmap.rtabmap]: rtabmap: frame_id      = camera_link
[rtabmap-2] [INFO] [1730676455.444672195] [rtabmap.rtabmap]: rtabmap: map_frame_id  = map
[rtabmap-2] [INFO] [1730676455.444686773] [rtabmap.rtabmap]: rtabmap: log_to_rosout_level  = 4
[rtabmap-2] [INFO] [1730676455.444696802] [rtabmap.rtabmap]: rtabmap: initial_pose  = 
[rtabmap-2] [INFO] [1730676455.444705408] [rtabmap.rtabmap]: rtabmap: use_action_for_goal  = false
[rtabmap-2] [INFO] [1730676455.444713684] [rtabmap.rtabmap]: rtabmap: tf_delay      = 0.050000
[rtabmap-2] [INFO] [1730676455.444724695] [rtabmap.rtabmap]: rtabmap: tf_tolerance  = 0.100000
[rtabmap-2] [INFO] [1730676455.444733732] [rtabmap.rtabmap]: rtabmap: odom_sensor_sync   = false
[rtabmap-2] [INFO] [1730676455.444741567] [rtabmap.rtabmap]: rtabmap: pub_loc_pose_only_when_localizing = false
[rtabmap-2] [INFO] [1730676455.444749532] [rtabmap.rtabmap]: rtabmap: gen_scan  = false
[rtabmap-2] [INFO] [1730676455.444757257] [rtabmap.rtabmap]: rtabmap: gen_depth  = false
[rgbd_odometry-1] [INFO] [1730676455.466147362] [rtabmap.rgbd_odometry]: RGBDOdometry: approx_sync    = false
[rgbd_odometry-1] [INFO] [1730676455.466214680] [rtabmap.rgbd_odometry]: RGBDOdometry: topic_queue_size = 10
[rgbd_odometry-1] [INFO] [1730676455.466227645] [rtabmap.rgbd_odometry]: RGBDOdometry: sync_queue_size  = 2
[rgbd_odometry-1] [INFO] [1730676455.466240098] [rtabmap.rgbd_odometry]: RGBDOdometry: qos             = 1
[rgbd_odometry-1] [INFO] [1730676455.466252382] [rtabmap.rgbd_odometry]: RGBDOdometry: qos_camera_info = 1
[rgbd_odometry-1] [INFO] [1730676455.466269013] [rtabmap.rgbd_odometry]: RGBDOdometry: subscribe_rgbd = false
[rgbd_odometry-1] [INFO] [1730676455.466280345] [rtabmap.rgbd_odometry]: RGBDOdometry: rgbd_cameras   = 1
[rgbd_odometry-1] [INFO] [1730676455.466288300] [rtabmap.rgbd_odometry]: RGBDOdometry: keep_color     = false
[rtabmap-2] [INFO] [1730676455.471865311] [rtabmap.rtabmap]: Setting RTAB-Map parameter "Mem/IncrementalMemory"="true"
[rtabmap-2] [INFO] [1730676455.471985950] [rtabmap.rtabmap]: Setting RTAB-Map parameter "Mem/InitWMWithAllNodes"="false"
[rgbd_odometry-1] [INFO] [1730676455.471945273] [rtabmap.rgbd_odometry]: 
[rgbd_odometry-1] rgbd_odometry subscribed to (exact sync, topic_queue_size=10, sync_queue_size=2):
[rgbd_odometry-1]    /camera/camera/color/image_raw,
[rgbd_odometry-1]    /camera/camera/aligned_depth_to_color/image_raw,
[rgbd_odometry-1]    /camera/camera/color/camera_info
[rtabmap-2] [INFO] [1730676455.485037945] [rtabmap.rtabmap]: RTAB-Map detection rate = 1.000000 Hz
[rtabmap-2] [INFO] [1730676455.485398489] [rtabmap.rtabmap]: rtabmap: Deleted database "/home/pbd0/.ros/rtabmap.db" (--delete_db_on_start or -d are set).
[rtabmap-2] [INFO] [1730676455.485455537] [rtabmap.rtabmap]: rtabmap: Using database from "/home/pbd0/.ros/rtabmap.db" (0 MB).
[rtabmap-2] [INFO] [1730676455.551786233] [rtabmap.rtabmap]: rtabmap: Database version = "0.21.8".
[rtabmap-2] [INFO] [1730676455.551849864] [rtabmap.rtabmap]: rtabmap: SLAM mode (Mem/IncrementalMemory=true)
[rtabmap-2] [INFO] [1730676455.566409068] [rtabmap.rtabmap]: Setup callbacks
[rtabmap-2] [INFO] [1730676455.566598978] [rtabmap.rtabmap]: rtabmap: subscribe_depth = true
[rtabmap-2] [INFO] [1730676455.566622383] [rtabmap.rtabmap]: rtabmap: subscribe_rgb = true
[rtabmap-2] [INFO] [1730676455.566636049] [rtabmap.rtabmap]: rtabmap: subscribe_stereo = false
[rtabmap-2] [INFO] [1730676455.566648422] [rtabmap.rtabmap]: rtabmap: subscribe_rgbd = false (rgbd_cameras=1)
[rtabmap-2] [INFO] [1730676455.566662118] [rtabmap.rtabmap]: rtabmap: subscribe_sensor_data = false
[rtabmap-2] [INFO] [1730676455.566674812] [rtabmap.rtabmap]: rtabmap: subscribe_odom_info = true
[rtabmap-2] [INFO] [1730676455.566686404] [rtabmap.rtabmap]: rtabmap: subscribe_user_data = false
[rtabmap-2] [INFO] [1730676455.566698076] [rtabmap.rtabmap]: rtabmap: subscribe_scan = false
[rtabmap-2] [INFO] [1730676455.566708877] [rtabmap.rtabmap]: rtabmap: subscribe_scan_cloud = false
[rtabmap-2] [INFO] [1730676455.566719637] [rtabmap.rtabmap]: rtabmap: subscribe_scan_descriptor = false
[rtabmap-2] [INFO] [1730676455.566730748] [rtabmap.rtabmap]: rtabmap: topic_queue_size = 10
[rtabmap-2] [INFO] [1730676455.566742421] [rtabmap.rtabmap]: rtabmap: sync_queue_size  = 2
[rtabmap-2] [INFO] [1730676455.566754313] [rtabmap.rtabmap]: rtabmap: qos_image       = 1
[rtabmap-2] [INFO] [1730676455.566766516] [rtabmap.rtabmap]: rtabmap: qos_camera_info = 1
[rtabmap-2] [INFO] [1730676455.566777377] [rtabmap.rtabmap]: rtabmap: qos_scan        = 1
[rtabmap-2] [INFO] [1730676455.566787857] [rtabmap.rtabmap]: rtabmap: qos_odom        = 1
[rtabmap-2] [INFO] [1730676455.566799749] [rtabmap.rtabmap]: rtabmap: qos_user_data   = 1
[rtabmap-2] [INFO] [1730676455.566861717] [rtabmap.rtabmap]: rtabmap: approx_sync     = false
[rtabmap-2] [INFO] [1730676455.566901272] [rtabmap.rtabmap]: Setup depth callback
[rtabmap-2] [INFO] [1730676455.572707399] [rtabmap.rtabmap]: 
[rtabmap-2] rtabmap subscribed to (exact sync):
[rtabmap-2]    /rtabmap/odom \
[rtabmap-2]    /camera/camera/color/image_raw \
[rtabmap-2]    /camera/camera/aligned_depth_to_color/image_raw \
[rtabmap-2]    /camera/camera/color/camera_info \
[rtabmap-2]    /rtabmap/odom_info
[rtabmap-2] [WARN] [1730676455.602493134] [rtabmap.rtabmap]: New publisher discovered on topic '/camera/camera/imu', offering incompatible QoS. No messages will be sent to it. Last incompatible policy: RELIABILITY_QOS_POLICY
[rviz2-4] [INFO] [1730676455.951857115] [rviz2]: Stereo is NOT SUPPORTED
[rviz2-4] [INFO] [1730676455.952034842] [rviz2]: OpenGl version: 4.6 (GLSL 4.6)
[rviz2-4] [INFO] [1730676456.061567108] [rviz2]: Stereo is NOT SUPPORTED
[rtabmap_viz-3] libpng warning: iCCP: known incorrect sRGB profile
[rtabmap_viz-3] libpng warning: iCCP: known incorrect sRGB profile
[rtabmap_viz-3] libpng warning: iCCP: known incorrect sRGB profile
[rtabmap_viz-3] [WARN] [1730676456.430421169] [rcl.logging_rosout]: Publisher already registered for provided node name. If this is due to multiple nodes with the same name then all logs for that logger name will go out over the existing publisher. As soon as any node with that name is destructed it will unregister the publisher, preventing any further logs for that name from being published on the rosout topic.
[rtabmap_viz-3] [INFO] [1730676456.435531385] [rtabmap.rtabmap_viz]: Reading parameters from the ROS server...
[rgbd_odometry-1] [INFO] [1730676456.511030386] [rtabmap.rgbd_odometry]: Odom: quality=0, std dev=99.995000m|99.995000rad, update time=0.045932s delay=0.119249s
[rtabmap_viz-3] [INFO] [1730676456.533843071] [rtabmap.rtabmap_viz]: Parameters read = 383
[rtabmap_viz-3] [INFO] [1730676456.533916570] [rtabmap.rtabmap_viz]: Parameters successfully read.
[rgbd_odometry-1] [INFO] [1730676456.641039104] [rtabmap.rgbd_odometry]: Odom: quality=341, std dev=0.001908m|0.013634rad, update time=0.096802s delay=0.149222s
[rgbd_odometry-1] [INFO] [1730676456.700764807] [rtabmap.rgbd_odometry]: Odom: quality=414, std dev=0.000808m|0.000173rad, update time=0.049375s delay=0.108905s
[rgbd_odometry-1] [INFO] [1730676456.761993933] [rtabmap.rgbd_odometry]: Odom: quality=347, std dev=0.001304m|0.013027rad, update time=0.050202s delay=0.103436s
[rgbd_odometry-1] [INFO] [1730676456.835927263] [rtabmap.rgbd_odometry]: Odom: quality=341, std dev=0.002242m|0.015865rad, update time=0.054092s delay=0.110674s
[rviz2-4] [INFO] [1730676456.879569440] [rviz2]: Message Filter dropping message: frame 'camera_color_optical_frame' at time 1730676456.425 for reason 'discarding message because the queue is full'
[rgbd_odometry-1] [INFO] [1730676456.890283498] [rtabmap.rgbd_odometry]: Odom: quality=375, std dev=0.001163m|0.008712rad, update time=0.048001s delay=0.098333s
[rviz2-4] [INFO] [1730676456.911763535] [rviz2]: Message Filter dropping message: frame 'camera_color_optical_frame' at time 1730676456.458 for reason 'discarding message because the queue is full'
[rviz2-4] [INFO] [1730676456.942914340] [rviz2]: Message Filter dropping message: frame 'camera_color_optical_frame' at time 1730676456.492 for reason 'discarding message because the queue is full'
[rgbd_odometry-1] [INFO] [1730676456.960132139] [rtabmap.rgbd_odometry]: Odom: quality=345, std dev=0.001845m|0.017144rad, update time=0.045743s delay=0.101487s
[rtabmap-2] [INFO] [1730676456.977924168] [rtabmap.rtabmap]: rtabmap (1): Rate=1.00s, Limit=0.000s, Conversion=0.0061s, RTAB-Map=0.1895s, Maps update=0.0165s pub=0.0025s delay=0.3194s (local map=1, WM=1)
[rviz2-4] [INFO] [1730676456.998828752] [rviz2]: Message Filter dropping message: frame 'camera_color_optical_frame' at time 1730676456.525 for reason 'discarding message because the queue is full'
[rgbd_odometry-1] [INFO] [1730676457.016025390] [rtabmap.rgbd_odometry]: Odom: quality=340, std dev=0.002149m|0.017944rad, update time=0.048769s delay=0.090684s
[rviz2-4] [INFO] [1730676457.026862643] [rviz2]: Trying to create a map of size 120 x 146 using 1 swatches
[rviz2-4] [INFO] [1730676457.031201215] [rviz2]: Message Filter dropping message: frame 'camera_color_optical_frame' at time 1730676456.559 for reason 'discarding message because the queue is full'
[rtabmap_viz-3] [INFO] [1730676457.036894818] [rtabmap.rtabmap_viz]: rtabmap_viz: subscribe_depth = true
[rtabmap_viz-3] [INFO] [1730676457.036948209] [rtabmap.rtabmap_viz]: rtabmap_viz: subscribe_rgb = true
[rtabmap_viz-3] [INFO] [1730676457.036962166] [rtabmap.rtabmap_viz]: rtabmap_viz: subscribe_stereo = false
[rtabmap_viz-3] [INFO] [1730676457.036977916] [rtabmap.rtabmap_viz]: rtabmap_viz: subscribe_rgbd = false (rgbd_cameras=1)
[rtabmap_viz-3] [INFO] [1730676457.036995519] [rtabmap.rtabmap_viz]: rtabmap_viz: subscribe_sensor_data = false
[rtabmap_viz-3] [INFO] [1730676457.037011029] [rtabmap.rtabmap_viz]: rtabmap_viz: subscribe_odom_info = true
[rtabmap_viz-3] [INFO] [1730676457.037028351] [rtabmap.rtabmap_viz]: rtabmap_viz: subscribe_user_data = false
[rtabmap_viz-3] [INFO] [1730676457.037044402] [rtabmap.rtabmap_viz]: rtabmap_viz: subscribe_scan = false
[rtabmap_viz-3] [INFO] [1730676457.037060663] [rtabmap.rtabmap_viz]: rtabmap_viz: subscribe_scan_cloud = false
[rtabmap_viz-3] [INFO] [1730676457.037076312] [rtabmap.rtabmap_viz]: rtabmap_viz: subscribe_scan_descriptor = false
[rtabmap_viz-3] [INFO] [1730676457.037090880] [rtabmap.rtabmap_viz]: rtabmap_viz: topic_queue_size = 10
[rtabmap_viz-3] [INFO] [1730676457.037102703] [rtabmap.rtabmap_viz]: rtabmap_viz: sync_queue_size  = 2
[rtabmap_viz-3] [INFO] [1730676457.037113884] [rtabmap.rtabmap_viz]: rtabmap_viz: qos_image       = 1
[rtabmap_viz-3] [INFO] [1730676457.037125416] [rtabmap.rtabmap_viz]: rtabmap_viz: qos_camera_info = 1
[rtabmap_viz-3] [INFO] [1730676457.037136336] [rtabmap.rtabmap_viz]: rtabmap_viz: qos_scan        = 1
[rtabmap_viz-3] [INFO] [1730676457.037147317] [rtabmap.rtabmap_viz]: rtabmap_viz: qos_odom        = 1
[rtabmap_viz-3] [INFO] [1730676457.037158278] [rtabmap.rtabmap_viz]: rtabmap_viz: qos_user_data   = 1
[rtabmap_viz-3] [INFO] [1730676457.037168918] [rtabmap.rtabmap_viz]: rtabmap_viz: approx_sync     = false
[rtabmap_viz-3] [INFO] [1730676457.037203323] [rtabmap.rtabmap_viz]: Setup depth callback
[rviz2-4] [INFO] [1730676457.049201268] [rviz2]: Message Filter dropping message: frame 'camera_color_optical_frame' at time 1730676456.592 for reason 'discarding message because the queue is full'
[rtabmap_viz-3] [INFO] [1730676457.050827344] [rtabmap.rtabmap_viz]: 
[rtabmap_viz-3] rtabmap_viz subscribed to (exact sync):
[rtabmap_viz-3]    /rtabmap/odom \
[rtabmap_viz-3]    /camera/camera/color/image_raw \
[rtabmap_viz-3]    /camera/camera/aligned_depth_to_color/image_raw \
[rtabmap_viz-3]    /camera/camera/color/camera_info \
[rtabmap_viz-3]    /rtabmap/odom_info
[rtabmap_viz-3] [INFO] [1730676457.054923225] [rtabmap.rtabmap_viz]: rtabmap_viz started.
[rviz2-4] [INFO] [1730676457.070309569] [rviz2]: Message Filter dropping message: frame 'camera_color_optical_frame' at time 1730676456.625 for reason 'discarding message because the queue is full'
[rgbd_odometry-1] [INFO] [1730676457.087042397] [rtabmap.rgbd_odometry]: Odom: quality=320, std dev=0.001083m|0.018423rad, update time=0.052791s delay=0.095004s
[rviz2-4] [INFO] [1730676457.102806849] [rviz2]: Message Filter dropping message: frame 'camera_color_optical_frame' at time 1730676456.659 for reason 'discarding message because the queue is full'
[rviz2-4] [INFO] [1730676457.135181386] [rviz2]: Message Filter dropping message: frame 'camera_color_optical_frame' at time 1730676456.692 for reason 'discarding message because the queue is full'
[rgbd_odometry-1] [INFO] [1730676457.154856969] [rtabmap.rgbd_odometry]: Odom: quality=331, std dev=0.001522m|0.018423rad, update time=0.052410s delay=0.096122s
[rviz2-4] [INFO] [1730676457.167642808] [rviz2]: Message Filter dropping message: frame 'camera_color_optical_frame' at time 1730676456.725 for reason 'discarding message because the queue is full'
[rviz2-4] [INFO] [1730676457.198786089] [rviz2]: Message Filter dropping message: frame 'camera_color_optical_frame' at time 1730676456.759 for reason 'discarding message because the queue is full'
[rgbd_odometry-1] [INFO] [1730676457.224440075] [rtabmap.rgbd_odometry]: Odom: quality=317, std dev=0.001190m|0.013634rad, update time=0.053201s delay=0.099010s
[rviz2-4] [INFO] [1730676457.230729849] [rviz2]: Message Filter dropping message: frame 'odom' at time 1730676456.392 for reason 'discarding message because the queue is full'
[rgbd_odometry-1] [INFO] [1730676457.287519522] [rtabmap.rgbd_odometry]: Odom: quality=314, std dev=0.001293m|0.016542rad, update time=0.047894s delay=0.095393s
[rgbd_odometry-1] [INFO] [1730676457.353688430] [rtabmap.rgbd_odometry]: Odom: quality=309, std dev=0.001165m|0.016214rad, update time=0.047398s delay=0.094866s
[rviz2-4] [INFO] [1730676457.422944486] [rviz2]: Message Filter dropping message: frame 'camera_color_optical_frame' at time 1730676456.792 for reason 'discarding message because the queue is full'
[rgbd_odometry-1] [INFO] [1730676457.425831825] [rtabmap.rgbd_odometry]: Odom: quality=283, std dev=0.001663m|0.015865rad, update time=0.051620s delay=0.100313s
[rgbd_odometry-1] [INFO] [1730676457.495794150] [rtabmap.rgbd_odometry]: Odom: quality=381, std dev=0.001072m|0.014170rad, update time=0.059257s delay=0.103578s
[rgbd_odometry-1] [INFO] [1730676457.565604648] [rtabmap.rgbd_odometry]: Odom: quality=377, std dev=0.001379m|0.015089rad, update time=0.058979s delay=0.106691s
[rgbd_odometry-1] [INFO] [1730676457.629521213] [rtabmap.rgbd_odometry]: Odom: quality=353, std dev=0.001790m|0.015089rad, update time=0.057812s delay=0.103914s
[rgbd_odometry-1] [INFO] [1730676457.697614934] [rtabmap.rgbd_odometry]: Odom: quality=341, std dev=0.001601m|0.016214rad, update time=0.059252s delay=0.105311s
[rgbd_odometry-1] [INFO] [1730676457.765360344] [rtabmap.rgbd_odometry]: Odom: quality=363, std dev=0.001183m|0.017144rad, update time=0.057350s delay=0.106359s
[rviz2-4] [INFO] [1730676457.838649512] [rviz2]: Message Filter dropping message: frame 'camera_color_optical_frame' at time 1730676456.825 for reason 'discarding message because the queue is full'
[rgbd_odometry-1] [INFO] [1730676457.844893790] [rtabmap.rgbd_odometry]: Odom: quality=332, std dev=0.001875m|0.016214rad, update time=0.068100s delay=0.119198s
[rtabmap-2] [INFO] [1730676457.924607318] [rtabmap.rtabmap]: rtabmap (2): Rate=1.00s, Limit=0.000s, Conversion=0.0052s, RTAB-Map=0.1437s, Maps update=0.0078s pub=0.0017s delay=0.2656s (local map=1, WM=1)
[rviz2-4] [INFO] [1730676457.934589298] [rviz2]: Message Filter dropping message: frame 'camera_color_optical_frame' at time 1730676456.859 for reason 'discarding message because the queue is full'
[rgbd_odometry-1] [INFO] [1730676457.945446237] [rtabmap.rgbd_odometry]: Odom: quality=364, std dev=0.001744m|0.015492rad, update time=0.064157s delay=0.119705s
[rgbd_odometry-1] [INFO] [1730676458.029964161] [rtabmap.rgbd_odometry]: Odom: quality=342, std dev=0.001828m|0.014651rad, update time=0.059974s delay=0.104178s
[rgbd_odometry-1] [INFO] [1730676458.106672036] [rtabmap.rgbd_odometry]: Odom: quality=333, std dev=0.001617m|0.016542rad, update time=0.064709s delay=0.114190s
[rgbd_odometry-1] [INFO] [1730676458.200982139] [rtabmap.rgbd_odometry]: Odom: quality=353, std dev=0.002593m|0.017423rad, update time=0.061382s delay=0.108455s
[rgbd_odometry-1] [INFO] [1730676458.274875975] [rtabmap.rgbd_odometry]: Odom: quality=334, std dev=0.002670m|0.018423rad, update time=0.064585s delay=0.115653s
[rgbd_odometry-1] [INFO] [1730676458.340961826] [rtabmap.rgbd_odometry]: Odom: quality=349, std dev=0.001696m|0.017144rad, update time=0.064769s delay=0.115045s
[rgbd_odometry-1] [INFO] [1730676458.428892134] [rtabmap.rgbd_odometry]: Odom: quality=336, std dev=0.002787m|0.016214rad, update time=0.059780s delay=0.102929s
[rgbd_odometry-1] [INFO] [1730676458.504314600] [rtabmap.rgbd_odometry]: Odom: quality=330, std dev=0.001707m|0.014170rad, update time=0.061332s delay=0.111647s
[rgbd_odometry-1] [INFO] [1730676458.567508043] [rtabmap.rgbd_odometry]: Odom: quality=354, std dev=0.002971m|0.016542rad, update time=0.061518s delay=0.108153s
[rgbd_odometry-1] [INFO] [1730676458.630321194] [rtabmap.rgbd_odometry]: Odom: quality=342, std dev=0.002067m|0.018649rad, update time=0.059757s delay=0.104269s
[rgbd_odometry-1] [INFO] [1730676458.707294884] [rtabmap.rgbd_odometry]: Odom: quality=340, std dev=0.001851m|0.018188rad, update time=0.062587s delay=0.114548s
[rgbd_odometry-1] [INFO] [1730676458.796771596] [rtabmap.rgbd_odometry]: Odom: quality=321, std dev=0.002087m|0.014651rad, update time=0.061105s delay=0.103978s
[rgbd_odometry-1] [INFO] [1730676458.881208005] [rtabmap.rgbd_odometry]: Odom: quality=301, std dev=0.002521m|0.017423rad, update time=0.067666s delay=0.121719s
[rtabmap-2] [ WARN] (2024-11-03 17:27:38.958) Rtabmap.cpp:4560::process() Republishing data of requested node(s) 1 (Rtabmap/MaxRepublished=2)
[rtabmap-2] [INFO] [1730676458.975167123] [rtabmap.rtabmap]: rtabmap (3): Rate=1.00s, Limit=0.000s, Conversion=0.0042s, RTAB-Map=0.1576s, Maps update=0.0127s pub=0.0031s delay=0.2824s (local map=1, WM=1)
[rgbd_odometry-1] [INFO] [1730676458.989400679] [rtabmap.rgbd_odometry]: Odom: quality=262, std dev=0.004258m|0.016214rad, update time=0.076345s delay=0.129865s
[rgbd_odometry-1] [INFO] [1730676459.100755072] [rtabmap.rgbd_odometry]: Odom: quality=256, std dev=0.003025m|0.014170rad, update time=0.093340s delay=0.141175s
[rgbd_odometry-1] [INFO] [1730676459.276516381] [rtabmap.rgbd_odometry]: Odom: quality=282, std dev=0.002498m|0.014651rad, update time=0.102682s delay=0.150198s
[rviz2-4] [INFO] [1730676459.374650029] [rviz2]: Message Filter dropping message: frame 'camera_color_optical_frame' at time 1730676456.892 for reason 'discarding message because the queue is full'
[rgbd_odometry-1] [INFO] [1730676459.383745427] [rtabmap.rgbd_odometry]: Odom: quality=335, std dev=0.001690m|0.013634rad, update time=0.081998s delay=0.124032s
[rgbd_odometry-1] [INFO] [1730676459.491183739] [rtabmap.rgbd_odometry]: Odom: quality=337, std dev=0.001838m|0.014170rad, update time=0.080798s delay=0.131424s
[rgbd_odometry-1] [INFO] [1730676459.585207619] [rtabmap.rgbd_odometry]: Odom: quality=323, std dev=0.002180m|0.015865rad, update time=0.081570s delay=0.125404s
[rgbd_odometry-1] [INFO] [1730676459.685442504] [rtabmap.rgbd_odometry]: Odom: quality=316, std dev=0.001888m|0.015865rad, update time=0.082513s delay=0.125591s
[rgbd_odometry-1] [INFO] [1730676459.795045164] [rtabmap.rgbd_odometry]: Odom: quality=314, std dev=0.001800m|0.015492rad, update time=0.087062s delay=0.135147s
[rgbd_odometry-1] [INFO] [1730676459.910213994] [rtabmap.rgbd_odometry]: Odom: quality=272, std dev=0.002596m|0.017944rad, update time=0.099888s delay=0.150271s
[rviz2-4] [INFO] [1730676460.014350642] [rviz2]: Message Filter dropping message: frame 'camera_color_optical_frame' at time 1730676456.925 for reason 'discarding message because the queue is full'
[rgbd_odometry-1] [INFO] [1730676460.029086182] [rtabmap.rgbd_odometry]: Odom: quality=282, std dev=0.002217m|0.014170rad, update time=0.087475s delay=0.135744s
[rgbd_odometry-1] [INFO] [1730676460.122742404] [rtabmap.rgbd_odometry]: Odom: quality=322, std dev=0.002252m|0.018867rad, update time=0.084215s delay=0.129353s
[rgbd_odometry-1] [INFO] [1730676460.227209800] [rtabmap.rgbd_odometry]: Odom: quality=303, std dev=0.002281m|0.016851rad, update time=0.091594s delay=0.133772s
[rgbd_odometry-1] [INFO] [1730676460.333086550] [rtabmap.rgbd_odometry]: Odom: quality=279, std dev=0.003562m|0.017944rad, update time=0.096074s delay=0.139598s
[rgbd_odometry-1] [INFO] [1730676460.430964372] [rtabmap.rgbd_odometry]: Odom: quality=317, std dev=0.002418m|0.014651rad, update time=0.091254s delay=0.137427s
[rgbd_odometry-1] [INFO] [1730676460.523808735] [rtabmap.rgbd_odometry]: Odom: quality=304, std dev=0.004586m|0.017423rad, update time=0.082408s delay=0.130229s
[rgbd_odometry-1] [INFO] [1730676460.622645467] [rtabmap.rgbd_odometry]: Odom: quality=315, std dev=0.002621m|0.014651rad, update time=0.085459s delay=0.129020s
[rgbd_odometry-1] [INFO] [1730676460.724303593] [rtabmap.rgbd_odometry]: Odom: quality=299, std dev=0.004577m|0.016542rad, update time=0.084998s delay=0.130635s
[rgbd_odometry-1] [INFO] [1730676460.819737528] [rtabmap.rgbd_odometry]: Odom: quality=296, std dev=0.003451m|0.013634rad, update time=0.081288s delay=0.126023s
[rgbd_odometry-1] [INFO] [1730676460.924519060] [rtabmap.rgbd_odometry]: Odom: quality=297, std dev=0.003654m|0.014651rad, update time=0.084739s delay=0.130759s
[rgbd_odometry-1] [INFO] [1730676461.024776618] [rtabmap.rgbd_odometry]: Odom: quality=280, std dev=0.004508m|0.018649rad, update time=0.086944s delay=0.130971s
[rgbd_odometry-1] [INFO] [1730676461.117766697] [rtabmap.rgbd_odometry]: Odom: quality=328, std dev=0.002630m|0.016851rad, update time=0.080756s delay=0.123917s
[rgbd_odometry-1] [INFO] [1730676461.231761710] [rtabmap.rgbd_odometry]: Odom: quality=324, std dev=0.003255m|0.015089rad, update time=0.089144s delay=0.137864s
[rgbd_odometry-1] [INFO] [1730676461.330077454] [rtabmap.rgbd_odometry]: Odom: quality=309, std dev=0.004100m|0.016851rad, update time=0.087071s delay=0.136136s
[rgbd_odometry-1] [INFO] [1730676461.432454383] [rtabmap.rgbd_odometry]: Odom: quality=293, std dev=0.005451m|0.019858rad, update time=0.095013s delay=0.138465s
[rgbd_odometry-1] [INFO] [1730676461.533606298] [rtabmap.rgbd_odometry]: Odom: quality=318, std dev=0.004388m|0.016851rad, update time=0.093399s delay=0.139573s
[rgbd_odometry-1] [INFO] [1730676461.630716374] [rtabmap.rgbd_odometry]: Odom: quality=335, std dev=0.004734m|0.019078rad, update time=0.089015s delay=0.136638s
[rgbd_odometry-1] [INFO] [1730676461.734712345] [rtabmap.rgbd_odometry]: Odom: quality=309, std dev=0.004668m|0.017944rad, update time=0.091470s delay=0.140590s
[rgbd_odometry-1] [INFO] [1730676461.837275287] [rtabmap.rgbd_odometry]: Odom: quality=301, std dev=0.005015m|0.016851rad, update time=0.095010s delay=0.143107s
[rgbd_odometry-1] [INFO] [1730676461.931847989] [rtabmap.rgbd_odometry]: Odom: quality=317, std dev=0.005365m|0.017944rad, update time=0.094319s delay=0.137635s
[rgbd_odometry-1] [INFO] [1730676462.027731257] [rtabmap.rgbd_odometry]: Odom: quality=318, std dev=0.005760m|0.018423rad, update time=0.091948s delay=0.133474s
[rgbd_odometry-1] [INFO] [1730676462.122857649] [rtabmap.rgbd_odometry]: Odom: quality=316, std dev=0.005224m|0.017689rad, update time=0.087131s delay=0.128556s
[rgbd_odometry-1] [INFO] [1730676462.230945354] [rtabmap.rgbd_odometry]: Odom: quality=295, std dev=0.004166m|0.017689rad, update time=0.091254s delay=0.136599s
[rgbd_odometry-1] [INFO] [1730676462.332258696] [rtabmap.rgbd_odometry]: Odom: quality=316, std dev=0.004115m|0.015492rad, update time=0.087278s delay=0.137869s
[rgbd_odometry-1] [INFO] [1730676462.430859470] [rtabmap.rgbd_odometry]: Odom: quality=307, std dev=0.003564m|0.015865rad, update time=0.088768s delay=0.136424s
[rgbd_odometry-1] [INFO] [1730676462.534434433] [rtabmap.rgbd_odometry]: Odom: quality=312, std dev=0.003760m|0.016542rad, update time=0.090916s delay=0.139955s
[rgbd_odometry-1] [INFO] [1730676462.638721927] [rtabmap.rgbd_odometry]: Odom: quality=302, std dev=0.004250m|0.016851rad, update time=0.095520s delay=0.144197s
[rgbd_odometry-1] [INFO] [1730676462.774607986] [rtabmap.rgbd_odometry]: Odom: quality=277, std dev=0.003936m|0.015492rad, update time=0.098323s delay=0.146685s
[rgbd_odometry-1] [INFO] [1730676462.862321093] [rtabmap.rgbd_odometry]: Odom: quality=339, std dev=0.002929m|0.015089rad, update time=0.086572s delay=0.134355s
[rgbd_odometry-1] [INFO] [1730676462.961556241] [rtabmap.rgbd_odometry]: Odom: quality=327, std dev=0.003356m|0.018423rad, update time=0.088612s delay=0.133535s
[rgbd_odometry-1] [INFO] [1730676463.059764650] [rtabmap.rgbd_odometry]: Odom: quality=319, std dev=0.002887m|0.015089rad, update time=0.087071s delay=0.131706s
[rgbd_odometry-1] [INFO] [1730676463.174425568] [rtabmap.rgbd_odometry]: Odom: quality=351, std dev=0.002498m|0.015089rad, update time=0.093904s delay=0.146316s
[rgbd_odometry-1] [INFO] [1730676463.296340709] [rtabmap.rgbd_odometry]: Odom: quality=326, std dev=0.002915m|0.017144rad, update time=0.088814s delay=0.134840s
[rgbd_odometry-1] [INFO] [1730676463.403940217] [rtabmap.rgbd_odometry]: Odom: quality=315, std dev=0.003027m|0.017944rad, update time=0.095750s delay=0.142390s
[rgbd_odometry-1] [INFO] [1730676463.503753402] [rtabmap.rgbd_odometry]: Odom: quality=330, std dev=0.003851m|0.017944rad, update time=0.091694s delay=0.142154s
[rgbd_odometry-1] [INFO] [1730676463.590968553] [rtabmap.rgbd_odometry]: Odom: quality=335, std dev=0.003922m|0.020880rad, update time=0.086271s delay=0.129327s
[rgbd_odometry-1] [INFO] [1730676463.696411290] [rtabmap.rgbd_odometry]: Odom: quality=314, std dev=0.003244m|0.016542rad, update time=0.089916s delay=0.134725s
[rgbd_odometry-1] [INFO] [1730676463.803016913] [rtabmap.rgbd_odometry]: Odom: quality=286, std dev=0.003672m|0.019672rad, update time=0.092592s delay=0.141288s
[rgbd_odometry-1] [INFO] [1730676463.899354002] [rtabmap.rgbd_odometry]: Odom: quality=332, std dev=0.002001m|0.014651rad, update time=0.088729s delay=0.137580s
[rgbd_odometry-1] [INFO] [1730676463.991289930] [rtabmap.rgbd_odometry]: Odom: quality=354, std dev=0.002636m|0.019282rad, update time=0.084345s delay=0.129474s
[rtabmap_viz-3] [WARN] [1730676464.054967612] [rtabmap.rtabmap_viz]: rtabmap_viz: Did not receive data since 5 seconds! Make sure the input topics are published ("$ ros2 topic hz my_topic") and the timestamps in their header are set. If topics are coming from different computers, make sure the clocks of the computers are synchronized ("ntpdate"). Ajusting topic_queue_size (10) and sync_queue_size (2) can also help for better synchronization if framerates and/or delays are different. Parameter "approx_sync" is false, which means that input topics should have all the exact timestamp for the callback to be called.
[rtabmap_viz-3] rtabmap_viz subscribed to (exact sync):
[rtabmap_viz-3]    /rtabmap/odom \
[rtabmap_viz-3]    /camera/camera/color/image_raw \
[rtabmap_viz-3]    /camera/camera/aligned_depth_to_color/image_raw \
[rtabmap_viz-3]    /camera/camera/color/camera_info \
[rtabmap_viz-3]    /rtabmap/odom_info
```