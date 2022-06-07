### Enviroment

The minimum scenario is a PC and a robot (Android mobile connected by OTG to Arduino) in the same Wi-Fi network. 
On the robot, the andruino_driver must be installed on the Android phone (https://github.com/andruino/andruinoR2/blob/master/android/andruino_driver/bin/andruino_driver.apk), and the andruino firmware must be installed on Arduino (https://github.com/andruino/andruinoR2/tree/master/arduino). 
On the PC, Ros must be installed (http://wiki.ros.org/indigo/Installation/Ubuntu)

You should pay attention to the firewalls and security settings of your network access point or router. To begin with, it is recommended to use a different mobile from the one used in the Andruino as a hotspot for the creation of an independent Wi-Fi network, to which the Andruino mobile and the PC that runs the ROS master must be connected.

### First steps

0) Connect PC and cellular phone mounted on the robot to the same Wifi network (IPv4)

1) Get PC's IP and cellular's IP with the commands "ip address","ifconfig" or "ipconfig" or looking configurations.

2) Check the connectivity between PC and Andruino mobile using the ping command.

3) Execute "roscore" in a terminal on the PC.

4) Wait until the command "rostopic list" return a valid response, in other terminal on the PC.

5) Connects the Android to Arduino via otg cable, to power up the Arduino. When connecting Android and Arduino the robot must make a slight movement back and forth

6) On Android must run automatically the andruino_driver program or ask to run it. In case it does not run automatically, run it from the mobile screen.

7) On the cell phone screen it should appear asking for the IPv4 and port of the ROS master. Enter the IP of the PC noted in step 1 and press OK. Next it should show the output of the camera on the cell phone screen.

8) On the PC, execute the command "rostopic list" and the list of AndruinoR2 topics should be displayed. Execute "rostopic echo /andruinoXXX/azimut", changing XXX by the correct number, to show the topics values (serial information about azimut and angular velocity).

9) On the PC, execute command "rostopic pub /cmd std_msgs/String iiimmm250ww-250ww##" and the robot must rotate on its own axis

10) To determine if the cables that connect the electronics to the motors, you must execute the following commands, and obtain the indicated movements.
>> * "rostopic pub /cmd std_msgs/String iiimmm250ww0ww##" get a clockwise rotation

>> * "rostopic pub /cmd std_msgs/String iiimmm0ww250ww##" get a counterclockwise rotation

>> * "rostopic pub /cmd std_msgs/String iiimmm250ww250ww##" get a forward movement

>> * "rostopic pub /cmd std_msgs/String iiimmm-250ww-250ww##" get a backward movement

If the movements do not correspond to those indicated, rearrange the cables coming from the motors on the shield.

11) On the PC, execute command "rosrun image_view image_view image:=/camera/image compressed" to view the robot (cellular phone) camera on the PC screen.

12) Determine if the sign of the angular velocity is correct (right-hand rule)

>> rostopic pub /andruino/cmd_vel geometry_msgs/Twist '{linear: {x: 0, y: 0, z: 0}, angular: {x: 0, y: 0, z: -1.0}}' #get a clockwise rotation

>> rostopic pub /andruino/cmd_vel geometry_msgs/Twist '{linear: {x: 0, y: 0, z: 0}, angular: {x: 0, y: 0, z: 1.0}}' #get a counterclockwise rotation

>> rostopic pub /andruino/cmd_vel geometry_msgs/Twist '{linear: {x: 1, y: 0, z: 0}, angular: {x: 0, y: 0, z: 0}}' #get a straight forward movement

>> rostopic pub /andruino/cmd_vel geometry_msgs/Twist '{linear: {x: -1, y: 0, z: 0}, angular: {x: 0, y: 0, z: 0}}' #get a straight backward movement


To guarantee the correct movement, you must enter the parameters of the platform you are using, carry out the calibration tests and define the appropriate parameters.

13) Analyze the protocols used in ROS using Wireshark.



 