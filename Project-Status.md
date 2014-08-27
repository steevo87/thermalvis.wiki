## Project Status

This project is currently in the development phase. It is descended from the [previous thermalvis project](https://code.google.com/p/thermalvis-ros-pkg/) hosted at googlecode. This previous project was supported only in Linux and only for the [ROS platform](http://wiki.ros.org/), with the specific package information found [here](http://wiki.ros.org/thermalvis). In ROS, it was verified under versions Electric and Fuerte only, and limited to the old *rosmake* build system.

The new project will be cross-platform, supported in both Windows 7+ and Linux (Ubuntu 12.04+). It will still have ROS-integration, but will not depend on ROS to function in Linux. Initial ROS-Integration will be for Indigo on Ubuntu 14.04 LTS, but it is intended to support earlier versions of ROS back down to Ubuntu 12.04 LTS. However, it will only be supported for versions utilizing the *catkin* build system, so definitely nothing earlier than Fuerte. 

The project will maintain support for the following four core modules:

* calibration
* data streaming (tentatively complete)
* sparse optical flow (complete)
* monocular SLAM

Once stability of these modules on all proposed platforms has been achieved, more attention will be given to improve algorithm performance, particularly in terms of accuracy, reliability and processing efficiency.

Although the library was motivated by a need to adapt several computer vision methods to thermal-infrared video, the flexibility required to do this should mean that it is also useful for people using regular video, or video from other spectral ranges.