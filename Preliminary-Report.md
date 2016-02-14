# Introduction
The robotic foot prosthesis is currently able to change its mechanical impedance and ankle angle trajectory. In order to command the robotic device, two field of studies is currently being explored on HIRoLab:
  1. Active control of the impedance based on muscular activities (EMG measurements);
  2. Indirect control based on knowledge of the surroundings (;In parallel, the human impedance during walking maneuvers is being estimated, in order to give a 
# System Components

# Method
Vision system outputs the ground normal vector in the camera coordinate frame. Then the IMU is used to convert it back to the inertial frame. That is possible if the coordinate transformation from the camera to the IMU is known.
The normal vector was filtered using a 15 samples moving average.

# Experimental Procedure
I placed my foot flat on the ground and inclined my instrumented shin back and forth, left and right, thus applying DP and IE angle on my ankle. With that, I simulated a ground inclination as pitch and roll, respectively.

The ground vector on the inertial frame is compared to a constant vector pointing up. And to disregard correlated error (originated from the IMU to camera transformation uncertainty, most likely), I used a rolling standard deviation of 10 samples, equivalent to 0.2 secs.

# Preliminary Results

# Future Steps