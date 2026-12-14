# Hi, my name is Lautaro Petrigh

Robotics engineer. I build the autonomy stack for self-driving agricultural machinery —
everything between the CAN bus and the behavior tree. ROS 2 and C++, on real hardware in
real fields.
The areas it covers:
`ros2_control` hardware interfaces over CAN, EKF fusion of odometry, IMU and RTK GNSS,
LiDAR processing and costmap layers, and Nav2 planners, controllers and behavior tree nodes.

--


**Open source**

- [septentrio_gnss_driver#194](https://github.com/septentrio-gnss/septentrio_gnss_driver/pull/194)
  — named PVT solution-type constants and a bitmask across the driver's messages, so
  downstream code can test GNSS fix quality straight from the message definition.
- [sick_scan_xd#532](https://github.com/SICKAG/sick_scan_xd/issues/532) — reported a
  malformed `LaserScan` header on the multiScan165 that made the scans unusable for SLAM;
  SICK traced it to a 2π wrap-around in the `angle_increment` calculation and fixed it.
