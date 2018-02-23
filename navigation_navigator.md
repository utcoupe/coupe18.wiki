# Description
This program is an interface between the AI and the drivers. It takes a target position, asks the [`pathfinder`](wiki/navigation_pathfinder) to create a path and sends all the waypoints to the [`asserv`](wiki/drivers_ard_asserv). It will by warn by [`collision`](wiki/navigation_collision) in case of obstacles appearing on the way.

#### Authors and versions
- **v0.0.1 (A17) @Mindstan**
    - Navigator works with services
    - Current robot position got from asserv
- **v0.0.2 (A17) @Mindstan**
    - Navigator works with actions
    - Navigator listens collision
    - Current robot position got from tf frames
    - Target position can be a named waypoint

# Configuration
No specific configuration is required.

# Communication
### Servers

### Clients and subscribtions

# How it works