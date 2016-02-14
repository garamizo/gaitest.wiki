# Introduction
The robotic foot prosthesis is currently able to change its mechanical impedance and ankle angle trajectory. In order to command the robotic device, two field of studies is currently being explored on HIRoLab:
  1. Active control of the impedance based on muscular activities (EMG measurements);
  2. Indirect control based on knowledge of the environment ground surroundings using visual information;

This report describes the method and preliminary results of the visual system for the indirect control approach. Specifically, the vision system currently aims to estimate the ground inclination using stereo vision and inertial measurements. Therefore, this system will be referred as ground estimator.

# System Components
The following tables lists the system components and its specifications.

| Component | Device | Description |
| --- | --- | --- |
Stereo camera | Leap Motion | Originally intended for computer interface based on hand gestures tracking, its SDK also provides stereo frames. It uses infrared (IR) cameras and IR LED emitter as to not depend on the environment illumination. It outputs two 640x240 image frames at 60 fps.
Inertial Measurement Unit | 9DOF Razor IMU | 

# Method
Vision system outputs the ground normal vector in the camera coordinate frame. Then the IMU is used to convert it back to the inertial frame. That is possible if the coordinate transformation from the camera to the IMU is known.
The normal vector was filtered using a 15 samples moving average.

# Experimental Procedure
I placed my foot flat on the ground and inclined my instrumented shin back and forth, left and right, thus applying DP and IE angle on my ankle. With that, I simulated a ground inclination as pitch and roll, respectively.

The ground vector on the inertial frame is compared to a constant vector pointing up. And to disregard correlated error (originated from the IMU to camera transformation uncertainty, most likely), I used a rolling standard deviation of 10 samples, equivalent to 0.2 secs.

# Preliminary Results

# Future Steps