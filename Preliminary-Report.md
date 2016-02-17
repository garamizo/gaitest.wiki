# Introduction
The robotic foot prosthesis is able to change its mechanical impedance and ankle angle trajectory. In order to command the robotic device, two field of studies are explored on HIRoLab:
  1. Active control of the impedance based on muscular activities (EMG measurements);
  2. Indirect control based on knowledge of the environment ground surroundings using visual information;

This report describes the method and preliminary results of the visual system for the indirect control approach. Specifically, the vision system aims to estimate the ground inclination using stereo vision and inertial measurements. Therefore, this system will be referred as ground estimator.

## Related Work

# System Components
The following tables lists the system components and its specifications.

| Component | Device | Description |
| --- | --- | --- |
Stereo camera | Leap Motion | Originally intended for computer interface based on hand gestures tracking, its SDK also provides stereo frames. It uses infrared (IR) cameras and IR LED emitter as to not depend on the environment illumination. It outputs two 640x240 image frames at 60 fps.
Attitude and heading reference system | 9DOF Razor AHRS | Fuse measurements from tri-axial accelerometer, gyroscope and magnetometer to estimate the complete 3d body orientation.

The AHRS is placed to the top of the stereo camera and both are attached to a shin guard for easy experimentation.

# Method
Stereo images -> Disparity/Depth image -> Point cloud -> Box cropped -> Downsampled -> Plane model coefficients -> LP filter

AHRS attitude -> Yaw removal -> Camera to world rotation

Two measurements are acquired in parallel: the ground normal vector from the vision system and the camera attitude from the AHRS. The normal vector is initially represented in the camera coordinate system and then converted to the inertial frame with the AHRS orientation information.
The plane model coefficients are acquired from the stereo images through the following steps:
  - Stereo acquisition: a pair of 640x240 px intensity image frames acquired at 30 fps;
  - Disparity/Depth image: 
  - Point cloud;
  - Box cropping: Removes points outside of a volume of interest. The box disregard the user foot and points far away from the foothold.
  - Downsampling: The point cloud surfaces are downsampled such that neighbor points are spaced by 3 cm.
  - Plane model coefficients: The model is composed by a normal vector and vertical axis intersect.
  - Low-pass filter: The plane coefficients are filtered to remove spurious noise from the visual system.

The ground incline is calculated first converting the ground vector to the person's heading frame, with Z pointing up and X forward, using the AHRS data. The cross product between the ground normal vector and the up vector defines an axis of rotation. The dot product between the same vectors result in the cosine of the angle displacement. The axis and angle rotation is converted into Y-X-Z Euler angle to recover the pitch (Y) and roll (X) inclinations of the ground.

# Experimental Procedure
Two tests were performed to verify the performance of the system: a planted foot test and a walking on a flat surface. 

In the first experiment, the foot was fixed float on the ground and the instrumented shin was rocked slowly back (-25 deg) and forth (30 deg), left (-20 deg) and right (20 deg), thus applying DP and IE angle on the ankle. The objective of this test was to test the accuracy of the system in optimal conditions. The closer the roll and pitch angles are from a flat line, the more accurate is the measurement. Except from situations where the ground is completed occluded (around 19 sec), all measurements were away from the mean by at most 3 deg, as shown in the Figure.

![](report/img/planted.png)

The second test assess if the system can capture fast occurring motions. A subject walked 16 gait cycles on a flat surface and normal speed. Even though the ground angles were off from the expected (close to zero), the errors were correlated to the AHRS angle. Following is the history of the ground estimation and the estimation mean and one standard deviation through gait steps.

![](report/img/history.png)

![](report/img/segmented.png)

That is an indicator of the following causes of error:
  1. AHRS requires calibration or can't keep up with the body rates;
  2. Vision system estimator has a correlated error to the angle of view of speed;
  
Before the heel-strike, the standard deviation of the pitch angle is 3.5 deg, which might be considered sufficiently small for the robotic application. 

# Workplan
  - [x] Hardware interface and synchronization
  - [x] Planted-foot experiment
  - [x] Flat ground walking test
  - [ ] Suddenly inclined ground walking test
  - [ ] AHRS calibration

