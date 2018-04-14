# General TODO

This page enumerates the main tasks the team needs to develop in order to have a functional system.

## ~~1. Navigation stack~~

- **Can go from point A to point B by following a path with several waypoints.**

#### DONE!~
- [x] Connect coupe17 asserv to ROS (set_pos, tf position, goto...)
- [x] Basic navigator
    - [x] Accepts action goals
    - [x] Gets path from pathfinder (static obstacles)
- [x] Handles goal reached or not.

## ~~2. Collisions stack~~

- **Listens to one belt sensor and stops when there is a collision.**
- **Stops and waits for the path to be clear. 5 seconds stopped => cancel navigation.**

#### DONE!~
- [x] Refactor collisions
    - [x] Navigator manually activates collision
    - [x] Scheduler can choose collision activation
- [x] Bug asserv (double commands)

## 3. Game management

- **Basic scheduler, jack and game_status management**
- **Stops at the end of the game, all nodes**

#### TODO
- [x] Functional HMI and init workflow
    - [x] Implement init responses on all nodes
- [x] New USB selector node
- [ ] Validate tests
- [ ] PID perfectly tuned!

## 4. Actuators

- **Can control the majority of movement devices from scheduler.**

#### TODO
- [ ] Test and complete dispatcher
- [x] Connect arduino/others
    - [x] Servos (set_pos)
    - [x] DC motors (set_pwm, on_off=set_pwm255)
    - [ ] DC motors w/ encoder (set_speed, enable_pid)
- [x] Connect drivers/AX12
    - [x] Simple angle control
    - [x] Continuous rotation
    - [x] Service to set registers
    - [x] Tests

## 5. Better obstacle detection

- **All belt sensors connected**
- **belt_interpreter (inflates belt points to rects) splitted to create an additional node, object_classifier (takes belt rects and lidar objects, classifies them with outside/map/inside flags).**
- **LiDAR connected and obstacles going to collisions**

#### TODO
- [X] Develop enemy_tracker
    - [X] Estimates enemy speed!
    - [ ] Connect to collisions, dynamic objects support
- [x] LiDAR connection
    - [x] lidar_objects tests and setup
    - [x] Collisions connection
- [X] Independent object_classifier node, superior nodes integration.
- [x] Dynamic objects support on collisions
- [X] Pathfinder and collisions connected to belt, lidar and map obstacles

## 6. Better AI : Team management

- **AI automagically adapts if the team is GREEN or ORANGE.**
- **ai/scripts if needed, ai/scheduler supporting loops (while + for)**
- **Game score is estimated and displayed on the HMI screen.**

#### TODO
- [x] memory/map can seamlessly handle `green` or `orange` teams
- [x] ai/scheduler can have team-specific actions
    - [x] Supports loops (while + for)
    - [ ] Supports conditions
    - [ ] Supports simultaneous tasks
    - [ ] Supports task pauses and resumes
- [ ] New enemy_watcher node, watches for enemy actions based on its position => disables ai/scheduler actions
- [x] ai/scheduler continuously sends score to HMI


## 7. Better navigation V1

- **Navigator accepts waypoints, PWMs, collisions-or-not-collisions, XYA, XY.**
- **Goes slower when a far-off collision is detected**
- **When stopped, waits for 3 seconds hoping for a clear path (continues if clear; if not, re-plan and retry until there's no way).**
- **Scheduler can specify a goto referencing a robot's sub frame (e.g. the robot's gripper)**

#### TODO
- [ ] Navigator accepts different movement modes (waypoints, PWMs, XYA, XY; collisions)
- [ ] ROS location sent to ard_asserv
- [ ] Better collision management in navigator 
    - [ ] goes slower when a dangerous collision is fired
    - [ ] retries before aborting when stopped…
- [ ] Navigator can accept different frame_ids for goals (e.g. scheduler tells to go to pos (2.8, 1.2, 3.14) with frame_id /robot_grripper_1 => the gripper will be at that pos, not the robot's center)


## 8. Better localization

- **IMU data coming in**
- **Particle filter on LiDAR**
- **Kalman filter on localizer (IMU, LiDAR, Odom)**
- **Basic displacement resolver methods**

#### TODO
- [ ] Particle filter on LiDAR data => position estimation from LiDAR
- [ ] IMU connected and filtered data coming in
- [ ] Kalman filter between LiDAR particle filter, odom, IMU.
- [ ] Basic displacement
    - [ ] Navigator can crash into a wall for displacement
    - [ ] Localizer can correct its position when the robot goes against a wall

## 9. Better navigation V2

- **Navigation backwards mode : when blocked or to gain speed (for a re-plan, for staying away from the enemy or for getting to the goal faster).**
- Advanced navigation speeds and modes.

#### TODO
- [ ] IMU detects falls, sends system HALT
- [ ] Navigator can go backwards if pathfinder needs it 
    - [ ] After a collision
    - [ ] In regular navigation
- [ ] Scheduler can choose G0 or G1 navigation speed
- [ ] Automatic approach waypoint support
- [ ] Navigator can follow or go to a dynamic object (data coming from sensors, not map)

## 10. Better vision

- **Pico Flexx connected, using z layers for detecting obstacles.**
- **RGB Camera support**
- **Cube finder uses LiDAR and Pico data to find cubes and update their position.**

#### TODO
- [ ] LiDAR displacement from a corner
- [ ] Cube_finder development with LiDAR and Pico Flexx
- [ ] ccp_finder development with RGB camera