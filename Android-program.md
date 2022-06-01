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

• andruino_driver_odom: the false odometry is published, obtained from the robot motion estimations (pose and angle), and the transformations associated with them.

• andruino_driver_levels: publishes and sends to Arduino a measurement of the distance (not metric) to the origin (where the equipment was turned on) based on the power of the access points that surround the robot, it is disabled (the code is commented) because it raises consumption of the application, but it remains that way in case it becomes useful in future versions.

• andruino_driver_nav_sat_fix: publish GPS data, as Andruino R2 is an indoor robot it is disabled (the code is commented out, but it remains that way in case it will be useful in future versions).

### Topics

As within a local network each topic of each robot must have a different name, the topic name begins with the term "andruino" along with the last octet of the IP address. Thus, a topic that publishes the data of a "sensor" and that runs on a mobile connected to a local network with IP 192.168.1.113 will be named /android113/sensor

#### Subscriber topics (where XXX correspont to IP address last octect)

• **/cmd**, receives a message of type std_msgs/String to configure or control the robot, according to the serial character protocol between Android and Arduino. It is a general command that will affect all Andruino units connected to the same master, within the same subnet. So by executing the command rostopic pub /cmd std_msgs/String iiimmm250ww-250ww##, it will make the robot turn around its own axis.

• **/andruinoXXX/cmd_vel** receives a message of type geometric_msgs/Twister that gives a linear speed and an angular speed to control the robot. So when running the command rostopic pub /andruino/cmd_vel geometric_msgs/Twist '{linear: {x: 0.15, y: 0, z: 0}, angular: {x: 0, y: 0, z: 0}}', make the robot move in a straight line.

#### Publisher topics (where XXX correspont to IP address last octect )

• **/andruinoXXX/azimut** returns a message of type std_msgs/String giving the values ​​of the azimuth and angular velocity (assumes ground without inclination, as is usual in interior spaces).

• **/andruinoXXX/camera/camera_info** returns a message of type sensor_msgs/CameraInfo containing image information such as camera height and width in pixels.

•  **/andruinoXXX/camera/image/compressed** returns a message of type sensor_msgs/CompressedImage containing the compressed android camera image. Image that can be displayed with the command rosrun image_view image_view image:=/anduinoXX/camera/image compressed as shown in the following image.

 •  **/andruinoXXX/distance** returns a message of type std_msgs/String giving the values ​​of the sensors and the status of the Arduino firmware program, according to the serial character protocol. 
      
•  **/andruinoXXX/hc_sr04_Y**, where Y=1,2,3 returns a message of type sensor_msgs/range giving the distance to an object measured by the corresponding ultrasonic sensor Y.

• **/andruinoXXX/imu** returns a message of type sensor_msgs/Imu giving the values ​​of orientation, angular velocity and linear acceleration.

• **/andruinoXXX/odom **returns a message of type nav_msgs/Odometry giving the estimated x,y and orientation values.

• **/andruinoXXX/scan** returns a message of type sensor_msgs/LaserScan obtained from the union of the three ultrasonic sensors.

•  **/tf** returns some transformations between the different reference systems of the robot