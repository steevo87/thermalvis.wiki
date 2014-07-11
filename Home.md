## Current Project Status

This project is currently in the development phase. It is descended from the [previous thermalvis project](https://code.google.com/p/thermalvis-ros-pkg/) hosted at googlecode. This previous project was supported only in Linux and only for the [ROS platform](http://wiki.ros.org/), with the specific package information found [here](http://wiki.ros.org/thermalvis). 

The new project will be cross-platform, supported in both Windows and Linux. It will still have ROS-integration, but will not depend on ROS to function in Linux. It will maintain support for the following four core modules:

* calibration
* data streaming
* sparse optical flow
* monocular SLAM

## Planned Improvements

Currently, only the "data streaming" and "sparse optical flow" modules are working, and they are only verified in Windows. The other two modules, and Linux compatibility, will be soon to come.

Significant performance improvements are also in progress. Although the library was motivated by a need to adapt several computer vision methods to thermal-infrared video, the flexibility required to do this should mean that it is also useful for people using regular video, or video from other spectral ranges.

## Demonstration

### Data Streaming
[![Data Streaming](http://img.youtube.com/vi/NLmeON5GbXw/0.jpg)](http://www.youtube.com/watch?v=NLmeON5GbXw) 


### Sparse Optical Flow
[![Sparse Optical Flow](http://img.youtube.com/vi/Tm1wLoPnXc0/0.jpg)](https://www.youtube.com/watch?v=Tm1wLoPnXc0) 

### Monocular SLAM
[![Monocular SLAM](http://img.youtube.com/vi/LFAEqPMPzgs/0.jpg)](https://www.youtube.com/watch?v=LFAEqPMPzgs)