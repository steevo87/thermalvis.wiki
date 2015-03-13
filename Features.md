# mm-calibrator

Built upon the OpenCV libraries, this camera calibration system is designed to be simpler and quicker to use than other alternatives. It utilizes the latest code available in the OpenCV libraries for tasks such as pattern searching, distortion modelling and intrinsic and extrinsic calibration. It also includes an implementation of an optimal frame selection algorithm which eliminates the need for the user to manually select frames for calibration. Additionally, in order to facilitate simultaneous multi-modal calibration (such as of thermal-infrared and visible spectrum cameras), it includes an alternative pattern finding algorithm designed to accurately locate a calibration mask. The system can handle image sequences, or stored or streamed video as input.

The mm-calibrator system has been integrated into ROS (Robotics Operating System) and is available with other useful resources such as a thermal-infrared camera driver at [http://code.google.com/p/thermalvis-ros-pkg/ thermalvis-ros-pkg]. 



|| http://dl.dropbox.com/u/28723659/fig-1-1-0.jpg || http://dl.dropbox.com/u/28723659/fig-1-2-0.jpg || http://dl.dropbox.com/u/28723659/fig-1-3-0.jpg ||
|| http://dl.dropbox.com/u/28723659/fig-1-4-0.jpg || http://dl.dropbox.com/u/28723659/fig-1-5-0.jpg || http://dl.dropbox.com/u/28723659/fig-1-6-0.jpg ||

===Associated papers===
If you use any of the code or data provided by this project, please cite the following paper, and if possible the project website:

*[http://eprints.qut.edu.au/49583/1/mask-based-calibration.pdf A Mask-Based Approach for the Geometric Calibration of Thermal-Infrared Cameras]* ([http://thermalvis-ros-pkg.googlecode.com/files/vidas_mask-based_2012.bib ref])

|| http://dl.dropbox.com/u/28723659/refrigeration-distorted.jpg || http://dl.dropbox.com/u/28723659/refrigeration-corrected.jpg ||