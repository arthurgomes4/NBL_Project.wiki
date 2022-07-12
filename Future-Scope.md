### Using ROS with the Real-Life Omron AMR
The Ultimate end goal of the Nokia Bell Labs - MIT Project is to implement navigation, perception and path planning algorithms provided by ROS packages on the Omron-LD60 AMR. The real-life Omron AMR can be interacted with through a simple command line interface after over an SSH connection. This command line interface is known as [ARCL](https://assets.omron.eu/downloads/manual/en/v11/i617_advanced_robotics_command_language_(arcl)_reference_manual_en.pdf) (Advanced Robotics Command Language). Every Omron Robot has an onboard ARCL server that can be SSH'd into. Intermediate ROS nodes would be required to communicate with this ARCL Server and translate data to and from ROS messages. This has been implemented in the [Omron APAC Repository](https://github.com/OmronAPAC/Omron_LD_ROS_Package).

<p align="center">
<img src="https://user-images.githubusercontent.com/55613848/178469511-3b052eb9-e8e7-4bc7-a17f-88a2eb89b972.png" width="650/>
</p>

<p align="center">
<img src="https://user-images.githubusercontent.com/55613848/178475925-ed94dbae-3040-42cd-a787-1dd9ea9f22f4.png"/>
</p>

<p align="center">
Fig: Structure of ARCL-ROS interface from the Omron APAC Repository.
</p>

### Simulating an ARCL server
Implementing such an interface in simulation would be beneficial as it would allow almost complete re-usability between simulation and real-life. The same ROS network can be first developed in simulation and then used on the real-life robot. The code from the [Omron_LD_ROS_package](https://github.com/OmronAPAC/Omron_LD_ROS_Package) (The package mentioned above) can be used on the ROS side of the socket-to-socket interface. Plugins for the simulation environment of choice would **have to be written**. These plugins must communicate over sockets with the nodes from the [Omron_LD_ROS_package](https://github.com/OmronAPAC/Omron_LD_ROS_Package). They must also interact with the robot model using simulator API.

<p align="center">
<img src="https://user-images.githubusercontent.com/55613848/178480289-5e53e045-e645-4cd8-83aa-3644fe6d19c3.png" width="650"/>
</p>
