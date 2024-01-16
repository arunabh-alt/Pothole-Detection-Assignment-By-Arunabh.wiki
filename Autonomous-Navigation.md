# Obstacle Avoidance and Position Tracking Node

This Python script defines a ROS2 node named `ObstacleAvoidanceAndPositionTracking` that combines obstacle avoidance behavior and position tracking for a mobile robot.

# Table of Contents

1. [Introduction](#introduction)
2. [Node Initialization](#node-initialization)
3. [Subscriptions](#subscriptions)
4. [Publisher](#publisher)
5. [Initialization and Parameters](#initialization-and-parameters)
6. [Scan Callback](#scan-callback)
7. [Odometry Callback](#odometry-callback)
8. [Distance Between Poses](#distance-between-poses)
9. [Camera Info Callback](#camera-info-callback)
10. [Pothole Count Callback](#pothole-count-callback)
11. [Stop Initial Movement](#stop-initial-movement)
12. [Main Function](#main-function)
13. [Script Execution](#script-execution)
14. [About](#about)
15. [Associated URLs](#associated-urls)
## Introduction

This Python script defines a ROS2 node named `ObstacleAvoidanceAndPositionTracking` that combines obstacle avoidance behavior and position tracking for a mobile robot. Here's a detailed explanation of the key points in the code:
## Node Initialization

The `ObstacleAvoidanceAndPositionTracking` class inherits from `rclpy.node.Node` and is initialized with the node name `'obstacle_avoidance_and_position_tracking'`.

## Subscriptions

Subscriptions are created for three different topics:

- `/scan`: Laser scan data for obstacle detection.
- `/limo/depth_camera_link/camera_info`: Camera information for image geometry.
- `/odom`: Odometry data for position tracking.
- `counts_over_time`: Pothole count data.

## Publisher

A publisher is created to publish `Twist` messages to the `'cmd_vel'` topic, controlling the robot's velocity.

## Initialization and Parameters

- The initial position, positions list, and other variables are initialized.
- The `initial_movement_timer` is created to stop the initial movement after 10 seconds.
- A parameter `total_pothole_count` with an initial value of 0 is declared.

## Scan Callback

The `scan_callback` function processes laser scan data to perform obstacle avoidance. If an obstacle is detected within a threshold distance, the robot stops forward motion and rotates to avoid the obstacle.

## Odometry Callback

The `odometry_callback` function handles odometry data for position tracking. The initial position is stored during the initial movement. The current position is continuously updated in the `positions` list. Checks are performed to determine when the robot returns to its initial position.


This repository contains code for a robot odometry system implemented in Python. The key components are explained below.

The `distance_between_poses` function calculates the Euclidean distance between two Pose objects in a three-dimensional space. It handles cases where poses are unavailable or incomplete gracefully.

```python
def distance_between_poses(self, pose1, pose2):
    # Check if either pose is None
    if pose1 is None or pose2 is None:
        return float('inf')  # or any large value to indicate infinite distance

    # Check if the 'position' attribute is present in the poses
    if hasattr(pose1, 'position') and hasattr(pose2, 'position'):
        # Calculate the Euclidean distance between two Pose objects
        return ((pose1.position.x - pose2.position.x)**2 +
                (pose1.position.y - pose2.position.y)**2 +
                (pose1.position.z - pose2.position.z)**2)**0.5
    else:
        return float('inf')
```


## Pothole Count Callback

The `pothole_count_callback` function processes pothole count data. The total pothole count is logged when the robot returns to its initial position.

## Stop Initial Movement

The `stop_initial_movement` function stops the initial movement after 10 seconds.

## Main Function

The `main` function initializes the ROS2 node, creates an instance of `ObstacleAvoidanceAndPositionTracking`, spins the node, and shuts down the node when done.

## Script Execution

The `if __name__ == '__main__':` block ensures that the script runs when executed directly.

Overall, this script demonstrates a ROS2 node that combines obstacle avoidance and position tracking functionalities for a mobile robot. It subscribes to relevant sensor data, processes it to control the robot's behavior, and provides insights into the robot's position and pothole count.
## About

This section provides additional information about the project, its goals, and contributors.

---

## Associated URLs

- [GitHub Repository](https://github.com/arunabh-alt/Arunabh_Pothole_Assignment_27674565.git)
- [Documentation](https://github.com/arunabh-alt/Arunabh_Pothole_Assignment_27674565/wiki)
- [Issue Tracker](https://github.com/arunabh-alt/Arunabh_Pothole_Assignment_27674565/issues)
