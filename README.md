# scout_ws

ROS 2 Humble workspace for the AgileX Scout Mini, with a 2D LiDAR and laser odometry. It was used for the mobile base in the [Scout + PiPER mobile manipulator](https://alvin0523.github.io/projects/scout-piper-mobile-manipulator/) project at HKUST.

## Packages

| Package | Role |
|---|---|
| [`scout_ros2`](https://github.com/Alvin0523/scout_ros2) | Scout base driver |
| [`ugv_sdk`](https://github.com/Alvin0523/ugv_sdk) | AgileX vehicle SDK used by the driver |
| [`Lakibeam_ROS2_Driver`](https://github.com/Alvin0523/Lakibeam_ROS2_Driver) | 2D LiDAR driver |
| [`rf2o_laser_odometry`](https://github.com/Alvin0523/rf2o_laser_odometry) | Odometry from laser scans |

## Setup

Needs Linux (x86-64) and [Pixi](https://pixi.sh).

```bash
git clone --recursive https://github.com/Alvin0523/scout_ws.git
cd scout_ws
pixi install
pixi run build
```

`pixi run clean` removes the build output.
