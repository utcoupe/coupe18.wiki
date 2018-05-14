# Summary
The 2018 edition just ended! The team ended up staying at the 65th position with 131 teams participating to the event. Now is the time to wrap up what has worked in the robot's system and what needs to be refactored, improved or re-thought ⚙️.

## Robot management
memory_definitions and in general the way the system manages how to act if the robot is GR or PR.

## Game management
HMI, game_status, ai_timer.

## AI
### ai_scheduler
The system AI works for all the basic needs, and does not need to modified if the current features are enough for the next edition. Several features are yet to be implemented though:
- The tasks can only be executed **one by one**, whether they are services or actions; and the code cannot be easily be modified to support that. A whole new code structure must be thought through if this needs to be supported.
- The scheduler can wait for a message to be received on a certain topic, but it cannot check if the message has certain attributes set to certain values yet. Can be easily modified.
- TODO more?

### memory_map
The map has been useful to store the robots' shapes (used in e.g. `navigation_collisions`), manage navigation waypoints and display RViz markers. It also has all the features needed to transfers objects from certain paths to others, or GET and SET objects attributes. 

However, the link with AI is kinda awkward: if for example the robot takes 8 balls from a container, ai/scheduler should move the map's balls into the robot's container in the map DB.

## Navigation
navigation_navigator, navigation_pathfinder, navigation_collisions, arduino_asserv.

## Sensors & actuators
processing and recognition namespaces, drivers about all the sensors and actuators.