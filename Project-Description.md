# Project Description
Keep reading for a detailed explanation of the project along with its different components and dependencies. The project can broadly be divided into a [Unity Section](#unity) and a [ROS section](#ros).

### Unity
The unity game engine is used to simulate the Omron mobile robot in a section of the Nokia Chennai factory. The Unity simulation has several key components required to integrate it with ROS.

* [ROS TCP connector](https://github.com/Unity-Technologies/ROS-TCP-Connector): This is a unity package that has been added in the scene via the editor package manager. It forms one end of the tcp bridge for communication with the ROS side. Apart from the TCP connection, this package also contains C# classes for ROS messages and custom message generation functions. API defined by this package is used by the C# scripts to interact with all things ROS.

* [URDF importer](https://github.com/Unity-Technologies/URDF-Importer):  This is a unity package that has been added in the scene via the editor package manager. It enables a URDF file along with its meshes to be imported directly into the unity scene as a [physics articulation](https://docs.unity3d.com/Manual/physics-articulations.html).

* [C# scripts](https://github.com/arthurgomes4/NBL_Project/tree/full_factory/Unity/Omron_LD60/Assets/Scripts): These scripts have been attached to the Omron robot model in the unity simulation. Their general function is similar to the plugins used in gazebo. The scripts give the robot GameObject functionality. Some well written example scripts can be found [here](https://github.com/Unity-Technologies/Robotics-Nav2-SLAM-Example/tree/main/Nav2SLAMExampleProject/Assets/Scripts). The scripts currently in use enable:
    * [TF Broadcasting](https://github.com/arthurgomes4/NBL_Project/blob/full_factory/Unity/Omron_LD60/Assets/Scripts/ROSTransformTreePublisher.cs): broadcasts TF2 messages describing the state of the Robot. The two global frames `map` and `odom` are situated by default at the centre of the unity world.
    * [Odometry Publishing](https://github.com/arthurgomes4/NBL_Project/blob/full_factory/Unity/Omron_LD60/Assets/Scripts/ROSOdometryPublisher.cs): Robot Odometry Data is published to `/odom`. 
    * [Clock Publishing](https://github.com/arthurgomes4/NBL_Project/blob/full_factory/Unity/Omron_LD60/Assets/Scripts/ROSClockPublisher.cs): current sim time is published to `/clock` to sync with ROS nodes.
    * [Lidar Data Publishing](https://github.com/arthurgomes4/NBL_Project/blob/full_factory/Unity/Omron_LD60/Assets/Scripts/LaserScanSensor.cs): Laser scan data is published to `/laser_scan`.
    * [Velocity Control](https://github.com/arthurgomes4/NBL_Project/blob/full_factory/Unity/Omron_LD60/Assets/Scripts/AGVController.cs): The robots velocity is controlled with command input from `/cmd_vel`.