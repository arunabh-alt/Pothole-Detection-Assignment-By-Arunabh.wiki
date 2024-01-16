# Contour Detection Node

## Introduction

The `ContourDetectionNode` is a crucial component of the project, responsible for detecting magenta color potholes using contour detection techniques.

## Dependencies

Ensure the following dependencies are installed:

- ROS2
- OpenCV
- Other project-specific dependencies

## Project Structure

The project is organized to efficiently manage the codebase, with distinct modules and components.
The Below pseudo-code can define the code precisely-
1. Import necessary libraries:
   - rclpy
   - Node from rclpy.node
   - Image, CameraInfo from sensor_msgs.msg
   - CvBridge
   - cv2
   - np (numpy)
   - Int32 from std_msgs.msg
   - hashlib
   - qos_profile_sensor_data from rclpy.qos
   - image_geometry

2. Define the class ContourDetectionNode(Node):
   * 2.1 Initialize class attributes:
        - camera_model as None
        - cumulative_count as 0

*    2.2 Define __init__ method:
       - 2.2.1 Call the superclass constructor with the node name 'contour_detection_node'.
       - 2.2.2 Create subscriptions for Image and CameraInfo topics.
       - 2.2.3 Create publishers for 'counts_over_time' and 'size_real_time'.
       - 2.2.4 Initialize variables and tracker for pothole detection.

*    2.3 Define image_callback method:
       - 2.3.1 Convert ROS Image message to OpenCV format.
       - 2.3.2 Apply magenta color contour detection.
       - 2.3.3 Display the result.
       - 2.3.4 Publish counts and size information.

*   2.4 Define detect_magenta_contours method:
       - 2.4.1 Convert image to HSV format.
       - 2.4.2 Threshold image to detect magenta color.
       - 2.4.3 Find contours in the image.
       - 2.4.4 Iterate through contours and identify potholes.
       - 2.4.5 Update counts and sizes, and store potholes.

*   2.5 Define get_contour_center method:
       - 2.5.1 Calculate the center of a contour using its moments.

*   2.6 Define camera_info_callback method:
      - 2.6.1 Initialize PinholeCameraModel with CameraInfo.

*   2.7 Define hash_color method:
      - 2.7.1 Generate a consistent color from the contour's unique identifier using a hash function.

*   2.8 Define calculate_euclidean_distance method:
      - 2.8.1 Calculate Euclidean distance between two points.

*  2.9 Define get_counts_over_time method:
      - 2.9.1 Return counts_over_time list.

*   2.10 Define get_size_real_time method:
       - 2.10.1 Return size_real_time list.

3. Define main function:
   - 3.1 Initialize ROS with rclpy.
   - 3.2 Create an instance of ContourDetectionNode.
   - 3.3 Spin the node.
   - 3.4 Retrieve counts_over_time and size_real_time.
   - 3.5 Print the results.
   - 3.6 Destroy the node and shutdown ROS.

4. Run the main function if the script is executed directly.

## Setting Up the Node

To set up the `ContourDetectionNode`:

1. Clone the repository:
   ```bash
   git clone https://github.com/arunabh-alt/Arunabh_Pothole_Assignment_27674565.git
### Build the package
    colcon build --symlink-install
### Source the installation:
    source install/setup.bash
## Subscribed Topics

The node subscribes to the following topics:

- `/limo/depth_camera_link/image_raw`
- `/limo/depth_camera_link/camera_info`

## Published Topics

The node publishes:

- `counts_over_time`
- `size_of_pothole`

## Pothole Detection Algorithm

The `detect_magenta_contours` method implements the magenta color contour detection algorithm. It processes images and identifies potential potholes based on color and shape.



## Results and Visualization

Potholes are visualized in the result image, and the node's output provides insights into detected potholes and their sizes.

