# Obstacle Avoidance and Position Tracking Node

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

## Distance Between Poses

The `distance_between_poses` function calculates the Euclidean distance between two `Pose` objects.

## Camera Info Callback

The `camera_info_callback` function processes camera information.

## Pothole Count Callback

The `pothole_count_callback` function processes pothole count data. The total pothole count is logged when the robot returns to its initial position.

## Stop Initial Movement

The `stop_initial_movement` function stops the initial movement after 10 seconds.

## Main Function

The `main` function initializes the ROS2 node, creates an instance of `ObstacleAvoidanceAndPositionTracking`, spins the node, and shuts down the node when done.

## Script Execution

The `if __name__ == '__main__':` block ensures that the script runs when executed directly.

Overall, this script demonstrates a ROS2 node that combines obstacle avoidance and position tracking functionalities for a mobile robot. It subscribes to relevant sensor data, processes it to control the robot's behavior, and provides insights into the robot's position and pothole count.
