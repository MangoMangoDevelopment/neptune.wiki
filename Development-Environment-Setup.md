## Required Software

* Visual Studio 2015
* [Unity 5.3.4](https://unity3d.com/unity/whats-new/unity-5.3.4)
* [Python 2.7.11](https://www.python.org/downloads/release/python-2711/)

## Git Setup

Follow the initial configuration steps in [[Git Workflow]].

## ROS Dependency Configuration

In the `neptune/lib` directory, run the `install.sh` script to install ROS dependencies as Python modules.

## UrdfToUnity

In `UrdfToUnity/Config`, edit `xacro.config` to point to `python.exe` and `neptune/lib/xacro-1.11.0/scripts/xacro` on your local machine.
