# Introduction
The robotic foot prosthesis is able to change its mechanical impedance and ankle angle trajectory. In order to command the robotic device, two field of studies are explored on HIRoLab:
  1. Active control of the impedance based on muscular activities (EMG measurements);
  2. Indirect control based on knowledge of the environment ground surroundings using visual information;

This report describes the method and preliminary results of the visual system for the indirect control approach. Specifically, the vision system aims to estimate the ground inclination using stereo vision and inertial measurements. Therefore, this system will be referred as ground estimator.

## Related Work

### Accuracy Analysis of Surface Normal Reconstruction in Stereo Vision
Describes the fundamentals of plane estimation, accuracy analysis, and try to optimize stereo parameters.

### Modeling Arbitrarily Oriented Slanted Planes for Efficient Stereo Vision based on Block Matching
Apply image transformation before the disparity calculation to compensate the horizon effect. This improves accuracy and can be used in case we are interested in mapping the ground for several steps ahead.

### Terrain Mapping for Off-road Autonomous Ground Vehicles Using Rational B-Spline Surfaces and Stereo Vision
The ground is modelled as an interpolation of points, using least square solver.

# System Components
The following tables lists the system components and its specifications.

| Component | Device | Description |
| --- | --- | --- |
Stereo camera | Leap Motion | Originally intended for computer interface based on hand gestures tracking, its SDK also provides stereo frames. It uses infrared (IR) cameras and IR LED emitter as to not depend on the environment illumination. It outputs two 640x240 image frames at 60 fps.
Attitude and heading reference system | 9DOF Razor AHRS | Fuse measurements from tri-axial accelerometer, gyroscope and magnetometer to estimate the complete 3d body orientation at 50 Hz.

The AHRS is placed to the top of the stereo camera and both are attached to a shin guard for easy experimentation. The camera points directly downward and is located around 10 cm above the ankle, outside of the shin.

![](report/img/mockup.png)

Figure. Mockup of the ground estimator. Composed on the stereo camera and AHRS.

# Method
`Stereo images -> Disparity/Depth image -> Point cloud -> Box cropped -> Downsampled + surface normals -> Plane model coefficients -> LP filter`

`AHRS attitude -> Yaw removal -> Camera to world rotation`

Two measurements are acquired in parallel: the ground normal vector from the vision system and the camera attitude from the AHRS. The normal vector is initially represented in the camera coordinate system and then converted to the inertial frame with the AHRS orientation information.
The plane model coefficients are acquired from the stereo images through the following steps:
  - Stereo acquisition: a pair of 640x240 px intensity image frames acquired at 30 fps;
  - Disparity/Depth image: 
  - Point cloud;
  - Box cropping: Removes points outside of a volume of interest. The box disregard the user foot and points far away from the foothold.
  - Downsampling: The point cloud surfaces are downsampled such that neighbor points are spaced by 3 cm.
  - Surface normals: Use the "K neirest neighbors" points to calculate the surface normal at each point. (Equivalent to function derivative or Jacobian in the point cloud perspective, to improve model fitting)
  - Plane model coefficients: The model is composed by a normal vector and vertical axis intersect using the RANSAC fitting;
  - Low-pass filter: The plane coefficients are filtered to remove spurious noise from the visual system. Filtered with a 3rd order Butterworth filter with cuttoff frequency of 15 Hz.

The ground incline is calculated first converting the ground vector to the person's heading frame, with Z pointing up and X forward, using the AHRS data. The cross product between the ground normal vector and the up vector defines an axis of rotation. The dot product between the same vectors result in the cosine of the angle displacement. The axis and angle rotation is converted into Y-X-Z Euler angle to recover the pitch (Y) and roll (X) inclinations of the ground.

The system is ran on the Robotic Operation System (ROS), which uses the hardware interface, image processing and Point Cloud Library (PCL) bindings package. The quaternion acquisition occurs at 50 Hz, and the image acquisition at 30 Hz. All the calculations are performed at 30 Hz on a mid-range laptop, limited by the image acquisition time.

# Experimental Procedure
The system performance was verified with two experiments: a planted foot test and a walking on a flat surface. 

In the first experiment, the foot was fixed float on the ground and the instrumented shin was rocked slowly back (-25 deg) and forth (30 deg), left (-20 deg) and right (20 deg), thus applying DP and IE angle on the ankle. The objective of this test was to test the accuracy of the system in optimal conditions. The closer the roll and pitch angles are from a flat line, the more accurate is the measurement. Except from situations where the ground is completed occluded (around 19 sec), all measurements were away from the mean by at most 3 deg, as shown in the Figure.

![](report/img/planted.png)

Figure. Planted foot test results

The second test assess if the system can capture fast occurring motions. A subject walked 16 gait cycles on a flat surface and normal speed. Even though the ground angles were off from the expected (close to zero), the errors were correlated to the AHRS angle. Following is the history of the ground estimation and the estimation mean and one standard deviation through gait steps.

![](report/img/history.png)

Figure. Walking test time history

Figure 5 represents the mean and standard deviation of the estimated ground plane inclinations across all 16 gait realizations, with the phase starting from heel-strike. Before the heel-strike (0.9 to 1 phase), the standard deviation of the pitch angle is 3.5 deg, which might be considered sufficiently small for the robotic application.

![](report/img/segmented.png)

Figure 5. Mean and standard deviation of the estimated roll and pitch ground angles vs gait phase. Phase starts at heel-strike.

Since the test was realized walking over a flat surface, both calculated pitch and roll should be a flat line. That is an indicator of the following causes of error:
  1. AHRS requires calibration or the time constant of its built-in filter is slower than the measured motion;
  2. Vision system estimator has a correlated error to the ground angle of view or to the camera speed;

At any case, the smaller standard error means the system is repeatable, so a compensation factor can be multiplied to the estimated inclination angles at the pre-heel-strike phase. 

# Workplan
  - [x] Hardware interface and synchronization
  - [x] Planted-foot experiment
  - [x] Flat ground walking test
  - [ ] Suddenly inclined ground walking test
  - [ ] AHRS calibration

