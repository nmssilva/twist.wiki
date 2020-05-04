## Overview

TurtleBot is a low-cost, personal robot kit with open-source software. TurtleBot was created at Willow Garage by Melonee Wise and Tully Foote in November 2010. With TurtleBot, you’ll be able to build a robot that can drive around your house, see in 3D, and have enough horsepower to create exciting applications.

The TurtleBot kit consists of a mobile base, 2D/3D distance sensor, laptop computer or SBC(Single Board Computer), and the TurtleBot mounting hardware kit. In addition to the TurtleBot kit, users can download the TurtleBot SDK from the ROS wiki. TurtleBot is designed to be easy to buy, build, and assemble, using off the shelf consumer products and parts that easily can be created from standard materials. As an entry-level mobile robotics platform, TurtleBot has many of the same capabilities of the company’s larger robotics platforms, like PR2.

TurtleBot is also the selected HW platform **(pends confirmation)** for the **TWIST** project. OpenCR or Raspberry are both alternatives for robot-side HW.

## TurtleBot 2

TurtleBot2 consists of a Yujin Kobuki base, a 2,200mAh battery pack, a Kinect sensor, an Asus 1215N laptop with a dual-core processor, fast charger, charging dock, and a hardware mounting kit attaching everything together and adding future sensors. Turtlebot2 was released in Oct 2012.

## SDK setup

http://wiki.ros.org/Robots/TurtleBot/SDK%20Setup

### Important notes:
* There should be a workstation (SBC - single-board computer) and a turtlebot machine. When the 
bot is the running the ROS master:
* On turtlebot, ROS master, and ROS hostname? has the IP of the bot:
```bash
echo export ROS_MASTER_URI=http://IP_OF_TURTLEBOT:11311 >> ~/.bashrc
echo export ROS_HOSTNAME=IP_OF_TURTLEBOT >> ~/.bashrc
```
* On the workstation, ROS master has ip of the turtlebot, ROS hostname? has the ip of the workstation;
```bash
echo export ROS_MASTER_URI=http://IP_OF_TURTLEBOT:11311 >> ~/.bashrc
echo export ROS_HOSTNAME=IP_OF_WORKSTATION >> ~/.bashrc
```

The ROS master can run in the host: http://emanual.robotis.com/docs/en/platform/turtlebot3/pc_setup/ 
But I guess we want it to run in the turtlebot, so that we don't need the additional configuration machine unless we need to do some listening/configuration.


### Simulation

Clone to workspace and build from the source the following nodes:
* https://github.com/ROBOTIS-GIT/turtlebot3;
* https://github.com/ROBOTIS-GIT/turtlebot3_simulations.git;
* https://github.com/ROBOTIS-GIT/turtlebot3_msgs.git;


## Resources:
http://emanual.robotis.com/docs/en/platform/turtlebot3/overview/#overview

http://wiki.ros.org/Robots/TurtleBot/SDK%20Setup