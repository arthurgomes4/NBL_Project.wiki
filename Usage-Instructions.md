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