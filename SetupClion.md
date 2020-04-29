# Setup ROS in Clion

CLion needs to be informed of the ROS-specific environment variables. These variables are retrieved in the current shell when you source the workspace.
The simplest way to provide CLion with ROS environment variables is to launch the IDE from the same shell. After the workspace is sourced.

1 . For that edit your **.bashrc** with the variables sourcing and a alias to launch Clion:

```
source <path to catkin_ws>/devel/setup.bash
alias clion = '<path to clion binary>/bin/clion.sh'
```

2 . After you have launched CLion from terminal we need to configure the Cmake inside the IDE in order
to have a single build across the IDE and console, we need to set CLion build paths to the catkin workspace directories.

**CMake options:**
```
-DCATKIN_DEVEL_PREFIX:PATH = <path to catkin_ws>/devel
```
**Generation path:**
```
<path to catkin_ws>/build
```

3 . To open the project Click **File | Open** and select **CMakeLists.txt** in the src directory of your ROS workspace, then choose **Open as Project**.

Note: If you use catkin_tools, there is no top-level CMakeLists.txt for the whole workspace. In this case, you need to open each package as a separate project in CLion (choose CMakeLists.txt from the package directory).