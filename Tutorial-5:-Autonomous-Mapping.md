# Indoor Environment Mapping Tutorials  
## Autonomous Mapping  
  
* Required ROS Packages  
  * For using Realsense R200 camera in Gazebo
    1. realsense_gazebo_plugin [2] - [1]
  * For registering the depth image to colour image frame 
    1. depth_image_proc - [1]
    2. image_common - [1]
  * For generation of point clouds from colour and registered depth image
    1. rtabmap_ros - sudo apt-get install ros-indigo-rtabmap-ros
  * For frontier based exploration
    1. autonomous_exploration - [1]
  * For path planning 
    1. move_it - sudo apt-get install ros-indigo-moveit
  * For keyboard control of the ARDrone
    1. cvg_sim_gazebo - [1]

* Required Files
  * ardrone_realsense.launch (realsense_gazebo_plugin/launch) - Launch Gazebo7 and load the simulated world
  * register.launch (realsense_gazebo_plugin/launch) - Launch  a nodelet to register the depth image to the colour image frame
  * pub_camera_info.py (realsense_gazebo_plugin/scripts) - Run a script to publish fake depth and color camera info for the simulated cameras
  * rtabmap_pcl.launch (realsense_gazebo_plugin/launch) - Launch nodelet to convert depth and color image to pointcloud
  * ardrone_get_odometry.py (cvg_sim_gazebo/scripts) - Run a script to fetch pose of the ardrone in Gazebo and publish the tf
  * moveit.launch (roslaunch move_it/launch) -  Launch the MoveIt! path planner
  * send_goal.py (realsense_gazebo_plugin/scripts) - Start the script to send goals to MoveIt! 
  * server.py (realsense_gazebo_plugin/scripts) - Start the actionlib server to execute the waypoints from MoveIt!
  * client.py (realsense_gazebo_plugin/scripts) - Start the actionlib client to execute the waypoints from MoveIt!
  * keyboard.py (cvg_sim_gazebo/scripts) - Start the keyboard tele-op to control the drone in Gazebo
  * fbet.launch (realsense_gazebo_plugin/launch) - Launch the node to generate goals for autonomous mapping
* PID Loops
  * Four PID loops are used in the aruco_land.py script to control the drones position.
    1. Translation along X axis (Roll)
    2. Translation along Y axis (Pitch)
    3. Translation along Z axis (Altitude)
    4. Rotation along Z axis (Yaw)

* Procedure
  1. Launch the ardrone_testworld.launch present in cvg_sim_gazebo package inside ardrone_simulator_gazebo7 folder
  2. Drag and drop an aruco marker into the world from the insert tab in the left pane of Gazebo
  3. Start the ARDrone in simulation using the keyboard tele-op script (keyboard.py) present in cvg_sim_gazebo package and fly the drone until the the ArUco is visible in the bottom camera feed
  4. Start the aruco_land.py script to hover the drone directly above the ArUco marker

* Appendix
  * Github Link for packages - https://github.com/eYSIP-2017/eYSIP-2017_Indoor-Environments-Mapping-using-UAV
  * Link to install Gazebo7 - https://github.com/eYSIP-2017/eYSIP-2017_Indoor-Environments-Mapping-using-UAV/blob/master/bash_scripts/install_gazebo7.sh