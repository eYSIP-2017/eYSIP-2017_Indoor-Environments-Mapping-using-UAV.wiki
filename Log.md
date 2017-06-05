**24 May 2017 - 31 May 2017**
* Replaced gazebo2 with gazebo7  
    * Intel RealSense Gazebo Plugin works only on gazebo7
    * Run bash_scripts/install_gazebo7.sh to install gazebo7 on ROS Indigo
* Installed the ardrone_autonomy and ardrone_simulator_gazebo7 packages   
    * ardrone_autonomy - drivers for ardrone   
    * ardrone_simulator_gazebo7 - tum_simulator for ardrone for gazebo7 on ROS Indigo
* Wrote a python script for keyboard control of the ardrone
* Wrote python scripts to navigate the ardrone based on an aruco marker using PID control
    * Using front camera
    * Using bottom camera to land on the marker
    * Using bottom camera to trace a square
    * Difficulties - Getting the right values for the PID parameters
* Installed the realsense_gazebo_plugin package
    * Contains gazebo plugins for the Intel RealSense R200 camera
    * Publishes color, depth, ir and ir2 image data
* Installed the ROS realsense package
    * Package to interface Intel RealSense cameras with ROS
    * Publishes color, depth, ir and ir2 image data
    * Publishes pointcloud data
* Installed the depth_image_proc package
    * Package to get pointcloud data from depth and color images and camera info using the pointcloud_xyzrgb nodelet
    * Difficulties:
        * Problem: The gazebo plugin for realsense does not publish camera metadata and calibration parameters(camera info)   
          Solution: Wrote a python script to publish camera info (obtained from the physical realsense camera) for depth and color cameras in sync with the image data
        * Problem: The default encoding of the depth image is mono16, which is not supported by the depth_image_proc nodelets    
          Solution: Changed the encoding of the depth image from mono16 to 16UC1 using the toCvShare function of the cv_bridge library
        * Problem: The frame of the depth image had to be changed to that of the color image for the package to function   
          Solution: Used the register nodelet of the package to transform the frame of the depth image to the frame of the color image
        * Problem: Register nodelet requires a transform from the depth image to the color image   
          Solution: Created a static_transform_publisher node to publish tf data (based on placement of the depth and color cameras in the SDF model of the realsense camera)   
   
**1 June 2017**
* Researched about the various mapping techniques available in ROS   
    * octomaps require a localization process(e.g. hector_mapping) running in the background, whereas RTABmap comes packed with SLAM which is used for localization and loop closure detection. Hence we chose to use RTABmap to create a map of the environment
* Installed the ROS RTABmap package:   
    `sudo apt-get install ros-indigo-rtabmap-ros`
* Wrote a python script to publish Odometry information of the ardrone in gazebo
* Created a static_tranform_publisher node to publish tf data for the links in the quadrotor

**2 June 2017**
* Created a launch to generate a map using rtabmap_ros
* Started literature review of autonomous mapping

**5 June 2017**  
* Created a world file for the drone to map
* Wrote a bash script to launch all necessary processes
* Literature review