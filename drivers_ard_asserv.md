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