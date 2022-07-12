### Setting Up The Unity Simulation
1. Open the Unity Hub.
2. Open the [unity project](https://github.com/arthurgomes4/NBL_Project/tree/full_factory/Unity/Omron_LD60) from the unity hub.
3. The IP address and port number of the ROS master can be set from `Robotics > ROS settings`. It is set by default to local address `127.0.0.1` and port `10000`.

### Setting up ROS TCP endpoint
This package is used to set up the other end of the TCP bridge. The endpoint is set to operate over `port 10000`, on `local IP 127.0.0.1`. To change the IP address or port edit the [endpoint.launch](https://github.com/arthurgomes4/NBL_Project/blob/full_factory/ROS/ROS-TCP-Endpoint/launch/endpoint.launch) file. OR pass both IP and port as arguments with `roslaunch ros_tcp_endpoint endpoint.launch tcp_ip:="<address>" tcp_port:="<number>"` while launching the node.

### Running the Project
1. Launch the TCP endpoint on the ROS side with `roslaunch ros_tcp_endpoint endpoint.launch`.
2. Press the play button to run the scene in the Unity Editor.
3. Launch Nav stack with `roslaunch omron_ld60_navigation omron_navigation_demo.launch`. This will launch move_base, gmapping, explore_lite. 
4. Open up RVIZ for visualization with `roslaunch omron_ld60_description load_visualization.launch`

### Optional Parameter Modification
Several Parameters can be varied in the Unity simulation as well as in the ROS Nav stack. This may change performance and robot behaviour.

**Unity Simulation**

The operating parameters of various robot components and sensors can be altered. These editable fields can be found in the inspector window when the `ld60_castors` GameObject from the `MainScene` is selected.

* **Velocity Controller**: The robots velocity is controlled with command input from `/cmd_vel`.

  ![Screenshot from 2022-07-12 15-02-01](https://user-images.githubusercontent.com/55613848/178459600-7f5236bb-a8c0-45c1-bdf6-b9266c8988dd.png)

* **Clock**: current sim time is published to `/clock` to sync with ROS nodes.

  ![Screenshot from 2022-07-12 15-02-29](https://user-images.githubusercontent.com/55613848/178461342-d89f1ed3-984b-41bb-9268-6a44f4795833.png)

* **TF broadcaster**: broadcasts TF2 messages describing the state of the Robot. The two global frames `map` and `odom` are situated by default at the centre of the unity world.

  ![Screenshot from 2022-07-12 15-02-38](https://user-images.githubusercontent.com/55613848/178461405-2a883d9c-624a-49b4-939f-8f821c775ba6.png)

* **Odometry**: Robot Odometry Data is published to `/odom`.

  ![Screenshot from 2022-07-12 15-02-46](https://user-images.githubusercontent.com/55613848/178461480-becf249a-76f3-4a5b-8af7-a8001521e517.png)

* **Lidar**: Laser scan data is published to `/laser_scan`. Note that this script is a component of the `upper_laser` GameObject.

  ![Screenshot from 2022-07-12 15-03-19](https://user-images.githubusercontent.com/55613848/178461514-b53d7bb1-30f2-46dd-9b3f-d37161ca76b4.png)

**ROS Nav Stack**: All parameters can be found in the [omron_ld60_navigation](https://github.com/arthurgomes4/NBL_Project/tree/full_factory/ROS/omron_ld60_navigation) package.