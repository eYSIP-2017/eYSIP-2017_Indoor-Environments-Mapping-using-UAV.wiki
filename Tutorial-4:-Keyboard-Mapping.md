# Indoor Environment Mapping Tutorials  
## Keyboard Mapping  
  
* Required ROS Packages  
  * For using Realsense R200 camera in Gazebo
    1. realsense_gazebo_plugin [2] - [1]
  * For registering the depth image to colour image frame 
    1. depth_image_proc - [1]
    2. image_common - [1]
  * For incremental mapping
    1. rtabmap_ros - sudo apt-get install ros-indigo-rtabmap-ros
  * For keyboard control of the ARDrone
    1. cvg_sim_gazebo - [1]

* Required Files
  * demo.launch (realsense_gazebo_plugin/launch) - Launch Gazebo7 and load the simulated world
  * register.launch (realsense_gazebo_plugin/launch) - Launch  a nodelet to register the depth image to the colour image frame
  * pub_camera_info.py (realsense_gazebo_plugin/scripts) - Run a script to publish fake depth and color camera info for the simulated cameras
  * ardrone_get_odometry.py (cvg_sim_gazebo/scripts) - Run a script to fetch pose of the ardrone in Gazebo and publish the tf
  * realsense.launch (realsense_gazebo_plugin/launch) - Launch the RTAB-Map package
  * keyboard.py (cvg_sim_gazebo/scripts) - Start the keyboard tele-op to control the drone in Gazebo