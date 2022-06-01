## Development enviroment and installing firmware on Android

Android program was developed in Eclipse with Android Development Tools (ADT) plugin. Source code can be found on https://github.com/andruino/andruinoR2/tree/master/android/andruino_driver

## Code functions

### Nodes

Code implements the following **ROS nodes**:

• andruino_driver_azimuth: publishes the azimuth and angular velocity obtained form the Android sensors, and sends them to the Arduino board.
• andruino_driver_camera: publish the camera image.

• andruino_driver_command: receives command strings for execution, and if necessary passes these to the Arduino.

• andruino_driver_cmd_vel: receives control commands expressed as linear speed and angular speed to operate the robot.

• andruino_driver_distance: receives the data from Arduino: the sensors of the shield (ultrasound and ldrs), as well as the status, and publishes the topics of the sensors and the corresponding transformations.

• andruino_driver_imu: publishes the theme associated with the Android imu.

• andruino_driver_odom: the false odometry is published (no hardware encoders in the wheels), obtained from the robot motion estimations (pose and angle), and the transformations associated with them.

• andruino_driver_levels: publishes and sends to Arduino a measurement of the distance (not metric) to the origin (where the equipment was turned on) based on the power of the access points that surround the robot, it is disabled (the code is commented) because it raises consumption of the application, but it remains that way in case it becomes useful in future versions.

• andruino_driver_nav_sat_fix: publish GPS data, as Andruino R2 is an indoor robot it is disabled (the code is commented out, but it remains that way in case it will be useful in future versions).

### Topics

As within a local network each topic of each robot must have a different name, the topic name begins with the term "andruino" along with the last octet of the IP address. Thus, a topic that publishes the data of a "sensor" and that runs on a mobile connected to a local network with IP 192.168.1.113 will be named /android113/senso

#### Subscriber topics



