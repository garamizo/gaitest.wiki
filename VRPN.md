## Installation

Install all dependencies for [VRPN](http://wiki.ros.org/vrpn_client_ros):

```bash
cd ~/catkin_ws/src
git clone https://github.com/clearpathrobotics/vrpn_client_ros.git
cd ..
rosdep install --from-paths .
catkin_make
. devel/setup.bash
```

## Optitrack Setup
  1. Calibrate and define trackables
  2. Open Network configurations
  3. Enable checkbox *Broadcast Frame Data* on the *VRPN Streaming Engine* pane.