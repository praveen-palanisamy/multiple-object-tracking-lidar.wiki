### Step 1: Setup your sensor

This wiki will guide you through the steps to setup Velodyne VLP 16 as your sensor. If you have a different LIDAR/sensor, the steps will be similar.

<ol>
<li>
<a href="https://wiki.ros.org/velodyne/Tutorials/Getting%20Started%20with%20the%20Velodyne%20VLP16#Setting_up_your_computer_to_communicate_with_the_Velodyne_sensor">Setting up your computer to communicate with the Velodyne sensor</a><ol><li>
<a href="https://wiki.ros.org/velodyne/Tutorials/Getting%20Started%20with%20the%20Velodyne%20VLP16#Configure_your_computer.2BIBk-s_IP_address_through_the_Gnome_interface">Configure your computer’s IP address through the Gnome interface</a></li><li>
<a href="https://wiki.ros.org/velodyne/Tutorials/Getting%20Started%20with%20the%20Velodyne%20VLP16#Connecting_your_computer_to_LIDAR_through_terminal">Connecting your computer to LIDAR through terminal</a></li><li>
<a href="https://wiki.ros.org/velodyne/Tutorials/Getting%20Started%20with%20the%20Velodyne%20VLP16#Checking_the_configurations">Checking the configurations</a></li></ol></li><li>
<a href="https://wiki.ros.org/velodyne/Tutorials/Getting%20Started%20with%20the%20Velodyne%20VLP16#Installing_ROS_dependencies">Installing ROS dependencies</a></li><li>
<a href="https://wiki.ros.org/velodyne/Tutorials/Getting%20Started%20with%20the%20Velodyne%20VLP16#Installing_the_VLP16_driver">Installing the VLP16 driver</a></li><li>
<a href="https://wiki.ros.org/velodyne/Tutorials/Getting%20Started%20with%20the%20Velodyne%20VLP16#Viewing_the_Data">Viewing the Data</a></li><li>
<a href="https://wiki.ros.org/velodyne/Tutorials/Getting%20Started%20with%20the%20Velodyne%20VLP16#Troubleshooting">Troubleshooting</a></li>
</ol>

### Step 2: Publish pointclouds to `/filtered_cloud` ROS topic

By default, the ROS node for the sensor will publish data on some default topic. For example, the Velodyne VLP 16 node discussed above will publish the point cloud data to: the `/velodyne_points`. You can easily remap the topics so that the data gets published on to the `/filtered_cloud` topic by using this line in your roslaunch file (VLP16_points.launch):

 `<remap from="velodyne_points" to="filtered_cloud"/>`.

Visit [this](https://wiki.ros.org/roslaunch/XML/remap) page for information on the remap tag. You can also use the commandline topic mapping like this: 

`rosrun sensor_pkg_name sensor_node_name velodyne_points:=filtered_cloud`

Then follow the [usage instructions on this repo to start tracking objects!](https://github.com/praveen-palanisamy/multiple-object-tracking-lidar#usage)

### Additional info

1. [Understanding ROS topics](http://wiki.ros.org/ROS/Tutorials/UnderstandingTopics)
2. [Laser scans and point clouds in ROS; Converting laser scans to point clouds](http://wiki.ros.org/laser_pipeline/Tutorials/IntroductionToWorkingWithLaserScannerData)