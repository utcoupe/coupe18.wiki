# Description
This package is the driver interface between the ROS system and the controller board.

#### Authors and versions
- **v1.0 (A17) : @tfuhrman**
    - First version of the driver with the controller board based on Arduino
    - Simulation of the robot displacement

# Configuration
For now there is no configuration file to use the driver.


# Communication
The communication is divided in two sections : the first one is for the communication with the ROS system and the second one for the communication with the controller board.

## ROS system

### Servers
| Server name | Type | Function |
| --- | --- | --- |
|`/drivers/ard_asserv/goto_action` | Action | X |
|`/drivers/ard_asserv/goto` | Service | Ask the robot to move. Use action goto_action instead. |
|`/drivers/ard_asserv/pwm` | Service | Ask the robot to move, using PWM command. |
|`/drivers/ard_asserv/speed` | Service | Ask the robot to move, using speed command. |
|`/drivers/ard_asserv/set_pos` | Service | Set the position of the robot. This will over-right the current position of the robot in the control board. |
|`/drivers/ard_asserv/emergency_stop` | Service | Set the emergency flag, if true, the robot will stop immediately. If false, the robot will move again (if emergency_stop previously set). |
|`/drivers/ard_asserv/parameters` | Service | Change robot parameters |
|`/drivers/ard_asserv/management` | Service | X |
|`/drivers/ard_asserv/pose2d` | Topic | Robot pose2d (x, y) in meters and angle in radians, computed by the control board, using odometry. |
|`/drivers/ard_asserv/speed` | Topic | Robot speed (linear, pwm_speed and wheel_speed for each side), computed by the control board, using odometry. |

### Clients and subscriptions
No clients nor subscriptions.

## Controller board
//TODO

# Running the package
//TODO add port_finder

```bash
rosrun drivers_ard_asserv ard_asserv_node.py
```

# How it works
//TODO


** old documentation, to remove and put in the new one **

# Package summary

This package is a driver to interface the ROS system and the control board (currently and Arduino), which handles the movement of the robot.

# Package interfaces
## Topics
### Input
No input topics.
### Output
* pose2d : robot pose2d, computed by the control board, using odometry
* speed : robot speed
## Services
* goto : ask the robot to move. Use action goto_action instead
* pwm : ask the robot to move, using PWM command
* speed : ask the robot to move, using speed command
* set_pos : set the position of the robot. This will over-right the current position of the robot in the control board
* emergency_stop : set the emergency flag, if true, the robot will stop immediately
* parameters : change robot parameters
  * Mode parameter
    * 0 : SPDMAX, change the maximal speed of the robot and the speed_ratio (used for robot rotation)
      * Use the spd and spd_ratio parameter
    * 1 : ACCMAX, change the maximal acceleration of the robot
      * Use the acc parameter
    * 4 : PIDALL, change the PID coefficient for the left and right controllers
      * Use the p, i, d parameters
* management : manage some useful things of the robot
  * Mode parameter
    * 0 : KILLG, kill the current goal stored in the control board
    * 1 : CLEANG, clean the internal stack of the control board
## Actions
* DoGoto : ask the robot to move, using ROS actionlib to have an asynchronous feedback
  * Mode parameter
    * 0 : GOTO, ask the robot to go to a x,y position (in meters)
    * 1 : GOTOA, ask the robot to go to a x,y position with an angle (in meters and radians)
    * 2 : ROT, ask the robot to go to and angle position, using modulo (in radians)
    * 3 : ROTNOMODULO, ask the robot to go to and angle position, not using modulo. This is used to ask the robot to turn multiple times, which is useful for odometry setting (in radians)

# Package advanced information
## Serial communication protocol
//TODO

//TODO port_finder use, asserv returns, simulation