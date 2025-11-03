# ROS2 Package Architecture 

<img alt="fbot_architecture-Page-1 drawio" src="https://github.com/user-attachments/assets/8d58430b-4cb8-49cc-a171-e0d28676170f" />

## Package Overview

This page will give a brief overview of every ROS2 Package utilized by our team.

**[fbot_learning:](https://github.com/fbotathome/fbot_learning)** Contains a few exercises to introduce the fundamental concepts of ROS2.

**[fbot_behavior:](https://github.com/fbotathome/fbot_behavior)** provides high-level behavior control, task coordination, and decision-making modules for BORIS. It is designed to handle various tasks and scenarios encountered during RoboCup@Home events using the YASMIN state machine framework.

**[fbot_navigation:](https://github.com/fbotathome/fbot_navigation)** provides ROS2-based navigation, mapping, localization, and path planning for the BORIS robot. It integrates SLAM, Nav2, and robot localization for autonomous navigation in RoboCup@Home and similar robotics competitions.

**[fbot_hri:](https://github.com/fbotathome/fbot_hri)** is a ROS 2 package suite designed for comprehensive human-robot interaction applications. It provides essential capabilities for robots to communicate naturally with humans through speech, express emotions through facial expressions and head movements, and display information to operators through integrated screen management.

**[fbot_vision:](https://github.com/fbotathome/fbot_vision)**  is a ROS 2 package suite designed for robotic vision applications. It provides real-time object detection, face recognition, person tracking with pose estimation, and vision-language model capabilities for interactive robotics systems. It was designed for the RoboCup@Home and the robot BORIS competition but is adaptable to various robotics scenarios.

**[fbot_world:](https://github.com/fbotathome/fbot_world)** is a ROS 2 package for managing poses in world map scenarios. It allows loading and saving poses for reuse across different robotic applications. It was designed for the RoboCup@Home and the robot BORIS competition but is adaptable to various robotics scenarios.

**[fbot_bringup:](https://github.com/fbotathome/fbot_bringup)** contains the main launch files responsible for launching all the different nodes from the different robot packages.

**[fbot_manipulator:](https://github.com/fbotathome/fbot_manipulator)** contains all the necessary packages for controlling and performing manipulation tasks with the WX200 manipulator. It includes everything required to interface with, configure, and execute manipulation routines using the WX200 arm, ensuring full compatibility with the Interbotix framework.

**[fbot_description:](https://github.com/fbotathome/fbot_description)** contains ROS 2 description packages for the BORIS robot and related platforms, including URDFs, meshes, launch files, configuration, and control setups. These packages provide the physical and simulation models, sensor integration, and control interfaces required for RoboCup@Home and other robotics competitions.

**[fbot_simulation:](https://github.com/fbotathome/fbot_simulation)** provides a simulation environment using ROS 2 and Gazebo.

**[fbot_agent:](https://github.com/fbotathome/fbot_agent)** provides a high level agent to use other packages to perform general purpose tasks.