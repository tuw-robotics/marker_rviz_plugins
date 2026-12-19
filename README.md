# marker_viz_plugin

> [!IMPORTANT]
> **This repository is no longer maintained.** For ROS 2, `marker_rviz_plugin` moved into the multi-package repository
> [tuw-robotics/tuw_marker](https://github.com/tuw-robotics/tuw_marker), as the package `marker_rviz`.
> Please use and report issues there. The ROS 1 branches stay here unchanged.

RViz2 (ROS 2 lyrical) plugins to visualize marker_msgs: MarkerDetection, MarkerWithCovarianceStamped and MarkerWithCovarianceArray.

```bash
ros2 run marker_rviz_plugin send_demo_msgs.py
rviz2 -d $(ros2 pkg prefix marker_rviz_plugin)/share/marker_rviz_plugin/rviz/demo_config.rviz
```
