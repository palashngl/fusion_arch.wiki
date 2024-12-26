# **Sensory fusion system architecture- a modular framework for Sensing, Localization, Perception, Planning, and Control**


1. Sensing (Pink Modules):
   1.1 Camera Sensing:
       • Camera_driver: Captures image data from onboard cameras and sends it to the perception pipeline.
   1.2 LiDAR Sensing:
       • Lidar_drivers: Handles data acquisition from LiDAR sensors.
       • Pointcloud: Processes raw LiDAR data into usable point clouds.
       • Crop_filter: Crops out unnecessary data based on a defined measurement range.
       • Voxel_filter: Reduces the size of the point cloud for efficiency.
   1.3 GNSS Sensing:
       • GNSS_driver: Captures GPS position data for localization.
       • Filter: Improves raw GPS data accuracy.
   1.4 IMU Sensing:
       • IMU_driver: Captures motion data from the inertial measurement unit (IMU).
       • IMU_relocator: Corrects and filters IMU data for use in localization.

2. Localization (Blue Modules):
   • Map_loader & Pointcloud_loader: Loads map data and point cloud data for localization.
   • Position_initializer: Sets up initial pose estimation for the vehicle.
   • Matcher: Matches sensor data to map data to estimate position.
   • Localizer: Combines multiple sources (GNSS, LiDAR, IMU) for accurate localization.
   • Gyro_odometer: Tracks vehicle motion using gyroscopic and odometer data.
   • Filter: Refines localization results to reduce noise and improve accuracy.

3. Perception (Green Modules):
   3.1 LiDAR Pipeline:
       • Map_filter & Point_validator: Preprocess raw point cloud data.
       • Shape_estimation: Identifies shapes and sizes of objects.
       • Object_merger: Combines data from multiple sensors to identify objects.
   3.2 Camera Pipeline:
       • Tensorrt_dual_tasknetwork: Processes image data for object detection.
       • Cluster_merge: Merges detected clusters from camera and LiDAR for better understanding.
   3.3 Object Tracker:
       • Multi_object_tracker: Tracks detected objects over time.
       • Tracking_merger: Combines tracking data from different sources.
   3.4 Map-based Prediction:
       • Predicts object movement using map context and sensor data.

4. Planning (Yellow Modules):
   4.1 Mission Planner:
      • Determines high-level routes and goals based on the map and destination.
   4.2 Behavior Path Planner:
      • Plans motion based on scenarios like lane changes, avoidance, and following.
   4.3 Behavior Velocity Planner:
      • Adjusts vehicle speed based on dynamic environments (e.g., detection areas, blind spots).
   4.4 Trajectory Follower:
      • Converts high-level plans into detailed trajectories for execution.

5. Control (Yellow Modules):
   • Scenario Selector: Chooses the most appropriate trajectory based on the current environment.
   • Vehicle_cmd: Issues commands to control the vehicle's acceleration, steering, and braking.

6. Vehicle Interface (Blue Module):
   • Vehicle_interface: Serves as the interface between the autonomous system and the vehicle’s physical controls.