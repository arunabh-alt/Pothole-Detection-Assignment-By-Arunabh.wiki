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

## Pothole Detection Algorithm

The `detect_magenta_contours` method implements the magenta color contour detection algorithm. It processes images and identifies potential potholes based on color and shape.

## Pothole Tracking

The node uses a tracker to maintain a record of detected potholes over time.

## Grid Mapping

An occupancy grid is employed for mapping pothole positions in the environment.

## File Handling

The node handles file operations, creating directories and storing pothole sizes.

## Camera Information Handling

The `camera_info_callback` manages camera information received during runtime.

## Results and Visualization

Potholes are visualized in the result image, and the node's output provides insights into detected potholes and their sizes.

## Running the Code