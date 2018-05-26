# Description
This package is used to convert raw data from the range sensors on the *belt* (ToF sensors on the robot's walls) to rectangles that takes into account the angle uncertainty and the range precision.

ToF sensors detect in a cone in front of them :


<p align="center"><img src="img/belt_interpreter.png" height="250px" alt="Sensor properties" style="margin:auto"/></p>

The detection zone (orange) that should be a circle arc with a thickness is approximated by a rectangle for simplicity in further processing :

<p align="center"><img src="img/belt_interpreter_2.png" height="250px" alt="Sensor properties" style="margin:auto"/></p>

The node is publishes static transforms of the sensors relative to the robot. These transforms, along with the properties of the sensors, are defined in a configuration file.

All the rectangles are published relative to the static frame of its sensor, so the `angle` property of the message is always zero.



#### Authors and versions
- **v1.0 (A17) : @milesial**
    - Transforms and classifies range data
- **v2.0 (P18) : @milesial**
    - Only transforms data, classifier is a new package

# Configuration
A `belt.xml` definition file is necessary. All the sensors and their positions are defined here, as well as the general precision and angle uncertainty of the sensors.

The structure is as follows :
```xml
<belt>
  <params>
    <max_range>2</max_range> <!-- meters -->
    <angle>0.44</angle> <!-- rad -->
    <precision>0.05</precision> <!-- percents -->
  </params>
  <sensors>
    <sensor id="sensor1"> <!-- x, y in meters, a in rad -->
      <x>0.1</x>
      <y>0.15</y>
      <a>0.2</a>
    </sensor>
    <sensor id="sensor2"> <!-- x, y in meters, a in rad -->
      <x>0.1</x>
      <y>-0.15</y>
      <a>-0.2</a>
    </sensor>
    <sensor id="sensor_tera1"> <!-- x, y in meters, a in rad -->
      <x>0</x>
      <y>0</y>
      <a>0</a>
    </sensor>
  </sensors>
</belt>
```

The x, y and angle are relative to the position of the robot's tf frame. The max range is used to ignore ranges that are greater than this value.

# Communication
### Servers
Server name | Type | Function
--- | --- | ---
`/processing/belt_interpreter/rect` | Topic | The processed rectangles in the frame of each sensor are published here as a list. Each sensor appears only one time in the list.

### Clients and subscriptions
Server name | Type | Function
--- | --- | ---
`/drivers/ard_others/belt_ranges` | Topic | The node listens for raw data and stores it on a stack before processing it.
`/memory/definitions/get` | Service | The node fetches its definition file via the definitions package.

# Running the package
`rosrun processing_belt_interpreter belt_interpreter_node.py`

# How it works
The node uses maths and algorithms.