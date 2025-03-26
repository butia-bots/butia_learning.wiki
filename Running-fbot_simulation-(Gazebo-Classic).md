# Installation
To set up the Gazebo Simulation follow these steps:

First, make sure you have [installed ROS2 Humble](https://github.com/butia-bots/butia_learning/wiki/Installing-ROS-2-Humble) and have a fbot_ws directory with /src, then proceed to install Gazebo using:
```
sudo apt update 
sudo apt upgrade
sudo apt install gazebo11 
```   

```
# If sudo apt install gazebo11 fails, try using:
sudo apt install gazebo
```   
     
Navigate into the fbot_ws/src directory, then clone the necessary git repositories:
```
cd fbot_ws/src
git clone https://github.com/butia-bots/fbot_simulation.git
git clone https://github.com/butia-bots/fbot_description.git
git clone https://github.com/butia-bots/fbot_navigation.git
git clone https://github.com/butia-bots/fbot_manipulator.git
```

Following this, change to the branches that are being used for simulation:
```
cd fbot_description
git checkout feature/add-moveit-config
cd ..
cd fbot_manipulator
git checkout feature/boris-gazebo
cd ..
cd fbot_navigation
git checkout feature/navigation-with-slam
cd ...
```

After that, install the necessary packages:
```
sudo apt install ros-humble-nav2-bringup 
sudo apt install ros-humble-gazebo-ros-pkgs
sudo apt install ros-humble-topic-tools
sudo apt install ros-humble-moveit-common
sudo apt install ros-humble-moveit-visual-tools
```

Initialize rosdep inside your workspace, update it to fetch the latest package information and install the required ROS package dependencies:
```
#In case you don't have rosdep installed, use:
sudo apt-get install python3-rosdep
```

```
sudo rosdep init 
rosdep update
rosdep install -i --from-path src --rosdistro humble -y
```

Once the dependencies are installed, proceed with building and sourcing the workspace:
```
#In case you don't have colcon installed, use:
sudo apt install python3-colcon-common-extensions
```

```
colcon build
source install/local_setup.zsh
source /opt/ros/humble/setup.zsh
source /usr/share/gazebo/setup.sh
export LC_NUMERIC="en_US.UTF-8"
```

# Running the simulation

To run the simulation launch the gpsr file, using:
```
ros2 launch fbot_simulation gpsr.launch.py  
```