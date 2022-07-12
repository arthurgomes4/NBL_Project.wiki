### Using ROS with the Real-Life Omron AMR
The Ultimate end goal of the Nokia Bell Labs - MIT Project is to implement navigation, perception and path planning algorithms provided by ROS packages on the Omron-LD60 AMR. The real-life Omron AMR can be interacted with through a simple command line interface after over an SSH connection. This command line interface is known as [ARCL](https://assets.omron.eu/downloads/manual/en/v11/i617_advanced_robotics_command_language_(arcl)_reference_manual_en.pdf) (Advanced Robotics Command Language). Every Omron Robot has an onboard ARCL server that can be SSH'd into. Intermediate ROS nodes would be required to communicate with this ARCL Server and translate data to and from ROS messages. This has been implemented in the [Omron APAC Repository](https://github.com/OmronAPAC/Omron_LD_ROS_Package).

<p align="center">
<img src="https://user-images.githubusercontent.com/55613848/178469511-3b052eb9-e8e7-4bc7-a17f-88a2eb89b972.png" width="500/>
</p>

### Simulating an ARCL server