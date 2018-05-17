# Summary
The 2018 edition just ended! The team ended up staying at the 65th position with 131 teams participating to the event. Now is the time to wrap up what has worked in the robot's system and what needs to be refactored, improved or re-thought ⚙️.

## General
- While creating the strategy, make sure it is working for any robot size so the last-minute changes don't lead to a complete refactor or the previous strategies. And try to keep the __robot__ frame at the physical center of the robot, even if it is away from the __odom__ frame. We had to redo the whole strategy on the PR even if we had a working one on the first prototype (see the `navigation_navigator` section).
- Use git tags when a feature is 100% working, so one can quickly troubleshoot if a bug is a software problem or not.
- Please don't be shy to use loginfo / logwarning instead of debug. Crucial infos that could lead to horrible bugs shouldn't be in debug mode (looking at you, pathfinder's 20 seconds to find a path). If we reduce the spam of the scheduler, all should be fine.
- **Follow** the Project Roadmap if it exists! Many of these problems could have been avoided as they were written in the roadmap. Anyone can change it if and when it is needed, but a team needs organization.

## Robot management
memory_definitions and in general the way the system manages how to act if the robot is GR or PR.

## Game management
### game_status & game_timer
//nothing yet.

### arduino_hmi
- Find a way to prevent launching a strategy / arming the robot when the 12V is off.
- Brighter and more visible leds, messages that ask if the 12V is on
- Wait for nodes that take time to arm (Ax12 scan)

## AI
### ai_scheduler
- The tasks can only be executed **one by one**, whether they are services or actions; and the code cannot be easily be modified to support that. A whole new code structure must be thought through if this needs to be supported.
- The scheduler can wait for a message to be received on a certain topic, but it cannot check if the message has certain attributes set to certain values yet. Can be easily modified.
- Add the possibility to fetch data from topic/service and to reuse it on later calls.
- Add default timeouts for when action servers are not responding (ex: can't simulate a match with ax12 calls).
- Rethink the pretty print spammy thingy, and find a way to log infos (not using python print) so we can inspect .ros/logs when the strategy messed up (started from linux service)
    - => Don't print the full tree each time, only print one line when actions start and finish.

### memory_map
- The link with AI is kinda awkward: if for example the robot takes 8 balls from a container, ai/scheduler should move the map's balls into the robot's container in the map DB.
- The JSON objects are not the right solution for the GET, as the pathfinder (C++) takes so long to parse it, we have disabled the fetching before each goto (nobody modified the objects anyway). It would be nice to add that feature again (but faster), in order to dynamically disable collisions on certain objects.
  - The objects are mostly rectangles / circles with some properties, those could be passed via ROS messages.

## Navigation
### navigation_navigator
Too strict. 
- No way to move close to an edge because of the pathfinder, no way to return *in the map* when a manual movement (pwm, asserv) moved us into the walls margins (no path).
   - Add a feature to disable the pathfinder on a goal
- Navigator must handle ROS frames for managing both the robot's pos and the destination pos. E.g. when filling up the AI strategy (see `general` section), give the dest position for the center of the robot (or any other robot feature such as a gripper), and not the wheel's axis (this could change between robot versions).

### navigation_pathfinder
//nothing yet.

### navigation_collisions
- Could be remade in C++ for performance boosts.
- Let us enable/disable certain sensor sources (lidar and/or belt), see `sensors workflow` section. Easy to add.

### arduino_asserv
- Let the system control the max speed dynamically (for approaching an object slowly) and adapt navigation_navigator.

## Actuators workflow
//Nothing yet.

## Sensors workflow
Processing and recognition namespaces, drivers about all the sensors and actuators.

- Find a way to disable only certain sensors. We had to disable collisions when pushing cubes because the lidar was detecting them, but then we had no detection on the belt sensors for enemy robots.
   - Feature to toggle on/off belt sensors individually
   - Feature to toggle on/off lidar
- Make a dynamic static-frame thingy in rviz so we can quickly align the lidar frame and adjust for the physical offsets.
- Make the rviz panels for processing_lidar_objects work again, that would have been useful.