# Setup Gazebo

If you had already ROS Melodic installed it's expected that Gazebo simulator is already installed too.
To confirm that, simple run on terminal:

```
gazebo
```

The Gazebo simulator GUI should start. Confirm the Gazebo version! For ROS melodic should be Gazebo 9.

### Install gazebo_ros_pkgs

Install Pre-Built Debians:

```
sudo apt-get install ros-melodic-gazebo-ros-pkgs ros-melodic-gazebo-ros-control
```

### Testing Gazebo with ROS Integration

1 . Be sure to always source the appropriate ROS setup file:

```
source <path to ws>/devel/setup.bash
```

2 . Run ROS and Gazebo

```
roscore &
rosrun gazebo_ros gazebo
```

To verify that the proper ROS connections are setup, view the available ROS topics:

```
rostopic list
```

The following should be printed:

```
...
/gazebo/link_states
/gazebo/model_states
/gazebo/parameter_descriptions
/gazebo/parameter_updates
/gazebo/set_link_state
/gazebo/set_model_state
...
```

Check the Gazebo services:

```
rosservice list
```

Launch something funny that moves:

```
roslaunch gazebo_ros mud_world.launch
```

