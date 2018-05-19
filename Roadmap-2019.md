# Roadmap for coupe19 (*draft*)

## ~1. Upgrade those logs~

- **Nice logs (INFO) that trace everything that appends while on the goal chains, without spamming**
- **As many debug logs will now be info, we can add finer debug logs**
- **The next points are to be added as info or error logs, not debug**

**DONE!~**

- [x] Scheduler logs
    - [x] Sent a goal, received a response, waiting for something
    - [x] No more pretty print : brief logs on last, current and maybe next action
- [x] Small timer logs every 20s
- [x] No more timer spam
- [x] Movement chain
    - [x] Navigator
      - received / finished goal
      - better logs on replanning
      - reasons for stop or goal cancel
    - [x] Pathfinder
      - received / finished request
      - infos on path
      - time taken
      - error when no path
      - error when image too big
    - [x] Asserv
      - received / finished goal
      - margins used
    - [x] Collision
      - less spammy
- [x] Actuator chain
    - [x] Dispatcher
      - received / finished goal
      - timeout used
      - type of actuators
    - [x] AX12
      - received / finished goal
      - success on read / write to registers
- [x] Sensor chain
    - [x] Belt interpreter
      - Error when sensors not working (same bad value for a while)


## 2. Make RVIZ great again

- [ ] Panel for processing_lidar_objects
- [ ] objects_classifier : Display good / bad segments
- [ ] Remove collisions markers as they are the same as red objects
- [ ] Display the robot orientation clearly, and choose between interactive markers and the map to display robots
- [ ] Panel to tweak the *laser* static tf frame and see results in live
- [ ] collisions : Highlight obstacles that are stopping us
- [ ] navigation / pathfinder : Highlight obstacles that are blocking us
- [ ] navigation : Add go backward to navigation marker
- [ ] pathfinder : Display the path or the fact that no path was found

## 3. Schedule the future

- [ ] Non blocking actions
- [ ] Check for variables in received data
- [ ] Use part of received data in later calls
- [ ] Improve the detection of successful actions
    - [ ] Orders have a new XML tag that lets us define when the order will be successful (e.g. set the name of the success variable, and possibility to check for other variable values).
- [ ] Default timeout for when action servers are not responding

## 4. Navigate to the moon
- [ ] Ability to disable the pathfinder on goals
- [ ] Can take the pos for the frame *robot*, and call asserv to bring *odom* to a calculated pos.
- [ ] Migrate collision to C++
- [ ] asserv / navigator : dynamic max speed to approach goals slowly
- [ ] Smart PWM : pwm until we are no longer moving (to hug a wall)
- [ ] Simulation: pwm, blocking against a wall
- [ ] Set pos only on x or y or a when hugging a wall
- [ ] If pathfinder start or end pos is invalid, no need for the navigator to try again the same thing

## 5. Smart sensors
- [ ] belt_interpreter can disable individual sensors at any time
- [ ] lidar_objects can disable lidar at any time
- [ ] objects_classifier has to classify as map when the obstacle is in the robot

___

**+ other things from 2018 roadmap and conclusions**