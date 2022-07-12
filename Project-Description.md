This page contains a detailed explanation of the project along with its different components and dependencies. The project can broadly be divided into a [Unity Section](#unity) and a [ROS section](#ros). This explanation also assumes that the reader is familiar with ROS and has experience with simulation in gazebo.

## Unity
The unity game engine is used to simulate the Omron mobile robot in a section of the Nokia Chennai factory. The Unity simulation has several key components required to integrate it with ROS.

* [ROS TCP connector](https://github.com/Unity-Technologies/ROS-TCP-Connector): This is a unity package that has been added in the scene via the editor package manager. It forms one end of the tcp bridge for communication with the ROS side. Apart from the TCP connection, this package also contains C# classes for ROS messages and custom message generation functions. API defined by this package is used by the C# scripts to interact with all things ROS.

* [URDF importer](https://github.com/Unity-Technologies/URDF-Importer):  This is a unity package that has been added in the scene via the editor package manager. It enables a URDF file along with its meshes to be imported directly into the unity scene as a [physics articulation](https://docs.unity3d.com/Manual/physics-articulations.html).

* [C# scripts](https://github.com/arthurgomes4/NBL_Project/tree/full_factory/Unity/Omron_LD60/Assets/Scripts): These scripts have been attached to the Omron robot model in the unity simulation. Their general function is similar to the plugins used in gazebo. The scripts give the robot GameObject functionality. Some well written example scripts can be found [here](https://github.com/Unity-Technologies/Robotics-Nav2-SLAM-Example/tree/main/Nav2SLAMExampleProject/Assets/Scripts). The scripts currently in use enable:
    * [TF Broadcasting](https://github.com/arthurgomes4/NBL_Project/blob/full_factory/Unity/Omron_LD60/Assets/Scripts/ROSTransformTreePublisher.cs): broadcasts TF2 messages describing the state of the Robot. The two global frames `map` and `odom` are situated by default at the centre of the unity world.
    * [Odometry Publishing](https://github.com/arthurgomes4/NBL_Project/blob/full_factory/Unity/Omron_LD60/Assets/Scripts/ROSOdometryPublisher.cs): Robot Odometry Data is published to `/odom`. 
    * [Clock Publishing](https://github.com/arthurgomes4/NBL_Project/blob/full_factory/Unity/Omron_LD60/Assets/Scripts/ROSClockPublisher.cs): current sim time is published to `/clock` to sync with ROS nodes.
    * [Lidar Data Publishing](https://github.com/arthurgomes4/NBL_Project/blob/full_factory/Unity/Omron_LD60/Assets/Scripts/LaserScanSensor.cs): Laser scan data is published to `/laser_scan`.
    * [Velocity Control](https://github.com/arthurgomes4/NBL_Project/blob/full_factory/Unity/Omron_LD60/Assets/Scripts/AGVController.cs): The robots velocity is controlled with command input from `/cmd_vel`.

## ROS
The ROS side consists of the ROS-tcp-endpoint, navstack nodes and RVIZ visualizer.
* [ROS_tcp_endpoint](https://github.com/arthurgomes4/NBL_Project/tree/full_factory/ROS/ROS-TCP-Endpoint): This ROS package has been cloned from [here](https://github.com/Unity-Technologies/ROS-TCP-Endpoint). It sets up a TCP endpoint as a ROS node that handles topics and services between unity and ROS. The endpoint is set to operate over `port 10000`, on `local IP 127.0.0.1`. To change the IP address or port edit the [endpoint.launch](https://github.com/arthurgomes4/NBL_Project/blob/full_factory/ROS/ROS-TCP-Endpoint/launch/endpoint.launch) file. OR pass both IP and port as arguments with `roslaunch ros_tcp_endpoint endpoint.launch tcp_ip:="<address>" tcp_port:="<number>"`.
* [omron_ld60_description](https://github.com/arthurgomes4/NBL_Project/tree/full_factory/ROS/omron_ld60_description): This ROS package contains the Omron LD60 xacro file and is used to load robot description for RVIZ.
* [omron_ld60_navigation](https://github.com/arthurgomes4/NBL_Project/tree/full_factory/ROS/omron_ld60_navigation): This ROS package contains the launch files and parameters for the nav stack to be implemented.
* **Nav Stack Setup**:
    * **move_base**: The [move_base](http://wiki.ros.org/move_base) package provides the motion planner for the robot. move_base also maintains its own costmaps and can function without any mapping node if required.
        * **Planners**: The global planner used is the [global_planner](http://wiki.ros.org/global_planner). The [dwa_local_planner](http://wiki.ros.org/dwa_local_planner) is the local planner.
        * **Costmaps**: The costmaps used by move_base are the local and global costmaps. Both are implementations of the [costmap_2d](http://wiki.ros.org/costmap_2d) package. Each costmap contains 3 layers: static, obstacles and inflation, of which static and obstacles layers require input sources.
            * **static**: is set to receive map updates from the SLAM node over the `/map` topic.
            * **obstacles**: is set to receive lidar data over the `/laser_scan` topic.
    * **gmapping**: The SLAM node is provided by the [gmapping](http://wiki.ros.org/gmapping) package, although the localization function is not utilized for the project. The gmapping node is solely used for map building. Map updates are published over `/map`.
    * **explore_lite**: The package used for frontier exploration is [explore_lite](http://wiki.ros.org/explore_lite). It Uses move_base's action server to move the robot to the next frontier. Frontiers are calculated from map updates provided by gmapping over `/map`.

<p align="center">
<img src="https://user-images.githubusercontent.com/55613848/177374567-5031bfb9-4d66-4c5d-8793-92c7338e391b.png" alt="rqt_graph" width="700"/>
</p>
<p align="center">
RQT graph of entire ROS network.
</p>

## Omron robot model
The model used in the unity simulation is a modified version of the model from the [Omron APAC Repository](https://github.com/OmronAPAC/Omron_LD_ROS_Package/blob/master/src/ld_visualisation/urdf/LD_Platform.urdf.xacro). The model has been modified to add castor wheels and lidar reference frames. The Lidar in simulation is located at the `upper_laser` reference frame. The driving wheels of the robot model are the `right_wheel` and `left_wheel`. There are 4 pivoting castor wheels.

<p align="center">
<img src="https://user-images.githubusercontent.com/55613848/178453340-291df70c-d8eb-4876-90a4-fb6206cb80f0.png" width="380"/>  <img src="https://user-images.githubusercontent.com/55613848/178453569-c65762bf-c003-4551-96eb-208ae897a3ac.png" width="400"/>
</p>
<p align="center">Fig: Modified Robot Model</p>

<p align="center">
<img src="https://user-images.githubusercontent.com/55613848/178455651-54812e7d-d208-4bda-a145-51b375461617.png"/>
</p>
<p align="center">
Fig: Robot TF Tree
</p>

