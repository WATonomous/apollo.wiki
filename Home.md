Welcome to the apollo wiki!

This wiki records changes made specifically for WATonomous.

# Apollo Software Architecture Modules

Code for the key functions of these modules (described below) is linked here

<img width="866" alt="ModuleDiagram" src="https://user-images.githubusercontent.com/46700318/156948710-498741f2-c6ea-4afb-aca8-ed9310684448.png">

## Perception Module

The Perception module has 2 submodules: obstacle and traffic light detection
Using cameras, LiDAR and RADAR, the obstacle submodule tracks obstacles and predicts obstacle motion and position data. 

Inputs are: LiDAR data, RADAR data, camera data, camera and RADAR calibration, and velocity and angular velocity of vehicle.

<img width="1424" alt="Apollo3 5_perception_detail" src="https://user-images.githubusercontent.com/46700318/156948687-4d6acfaa-a609-431b-aded-7142230df835.png">

### Obstacle Submodule

Outputs obstacle tracks with heading, velocity and classification information

3 main components: 
LiDAR Obstacle Perception, RADAR Obstacle Perception, Obstacle result fusion

#### LiDAR Obstacle Perception

Detailed explanation of how their LiDAR obstacle perception pipeline can be found linked [here](https://github.com/ApolloAuto/apollo/blob/r5.5.0/docs/specs/3d_obstacle_perception.md)

The pipeline is:
1. HDMap Region of Interest (ROI) Filter
2. Convolutional Neural Networks (CNN) Segmentation
3. MinBox Builder
4. HM ObjectTracker
5. Sequential TypeFusion

#### RADAR Obstacle Perception

Uses a similar pipeline as LiDAR

1. Extend the track ID (an 8 bit ID for each object) using the RADAR’s measurement state, because identifying if objects are the same in 2 adjacent frames. Since there can be more than 28 objects (8 bit ID), an object that is far away may have the same track ID as another one that’s closer
2. Use false positive filter to remove noise
3. Use HDMap RIO filter to obtain interested objects

#### Obstacle Results Fusion

Matches objects with Tracking IDs from RADAR and LiDAR (creates new objects for unmatched objects) using bipartite graphs, Hungarian algorithm, and Adaptive Kalman filter (more details linked above)

RADAR results are cached and LiDAR results trigger the fusion action. LiDAR and RADAR are used for short-ranged area while RADAR is only used for long distance.

### Traffic Light Submodule

Outputs traffic light <HERE>

5 traffic light states:
 - Red
 - Yellow
 - Green
 - Black (light not working)
 - Unknown
 
Traffic light represented by 4 points for its corners (from HD-Map)
Uses a telephoto and wide-angle camera to enlarge perception range

#### Pipline

Pre-process
 - Traffic light projection
 - Camera selection
 - Image and cached lights sync

Process
 - Rectify   — Provide the accurate traffic light bounding boxes
 - Recognize — Provide the color of each bounding box
 - Revise    — Correct the color based on the time sequence

#### Pre-Process

Input: 
 - Images from different cameras
 - Localization
 - HD Map
 - Calibration Results
 
Output:
 - Image from selected camera
 - Bounding box for traffic light (projected world coordinates to image coordinates)
 
##### Camera Selection

Given traffic light's world coordinates, the coordinates are mapped onto each camera's image coordinates.
It is better for detection than that in the wide-range image. Consequently, the image from the camera with the longest focal length that can see all the lights will be selected as the output image. 

##### Image Sync

Images arrive with a timestamp and a camera ID. The pairing of a timestamp and a camera ID is used to find the appropriate cached information

#### Process

Input
 - Image from a selected camera
 - A set of bounding boxes
Output
 - A set of bounding boxes with color labels.
 
 ##### Rectifier
 
 Finds a larger bounding box/Region of Interest (ROI) containing the traffic light, which is later used to find the accurate bounding box for the traffic light.
 Also skips the next steps if no traffic lights are found
 
 ##### Recognizer
 
 Receives ROI and list of bounding boxes.
 Outputs a 4xn vector, representing four probabilities for each traffic light color
 
 ##### Reviser
 
 Previous steps may fail due to flashing or shaded lights
 Reviser corrects the status if the status of the traffic light is Black or Unknown. When the status of this light is certain for a period of time, the Reviser outputs this saved status. Otherwise, the status of black or unknown is sent as output.

## Prediction Module

The Prediction module subscribes to Localization, Planning, and Perception modules and wraps the results into separate containers 

## Localization Module

2 types of localization modes: OnTimer or MSF (Multiple Sensor Fusion)

## Routing Module

Needs to know start (usually is the vehicle) and the end location

## Planning Module

Plans a spatial-temporal trajectory of autonomous vehicle
The Planning module interacts with almost every module.
Each driving use case is treated as a different driving scenario.
 
## Control Module

Takes planned trajectory as input and generates control commands to CanBus
It has 5 main data interfaces: OnPad, OnMonitor, OnChassis, OnPlanning, OnLocalization

## CanBus Module

2 data interfaces: OnControlCommand (triggered on receiving command) and OnGuardianCommand (more on this in the Guardian Module section)

## HD-Map

Provides library like query engine (for various information about vehicle)

## HMI Module (DreamView)

Web application that:
 - Visualizes current output of modules
 - Provides UI to view hardware status
 - Provides debugging tools

## Monitor Module

Provides HMI with hardware information

## Guardian Module

All modules working fine    Control signals are sent to CanBus (not Guardian) as normal

Monitor detects module crash    Guardian stops control signals from reaching CanBus
Brings car to stop instead with 1 of 3 ways:
1. If Ultrasonic sensor works, bring car to slow stop
2. If not responding, bring car to immediate stop
3. Special case, HMI informs driver of impending crash and after 10 seconds of no user action, brings car to immediate stop





