
### Development enviroment and installing firmware on Arduino

The Arduino program was tested with the Arduino IDE 1.8 version. To program your Arduino you can download the folder https://github.com/andruino/andruinoR2/tree/master/arduino and open the .ino file with the Arduino IDE 1.8

To know how to install a program in Arduino you can consult https://www.arduino.cc/en/Guide/ArduinoUno

### Firmware functions

The Arduino firmware contains a simple and approximate low-level model (skid steer or differential), allows the conversion of linear and angular velocities to PWM values  and implements low-level control based on azimut and angular velocity measured in android. Firmware also implements calibration and test modes, as well as sends the values ​​of the ultrasonic and light sensors to the Android.

### Parameters lists 

Default values are for original Skid Steer Andruino based on CIC 21-135 Six Leg Walking Gearbox Kit. 
Parameters are adjustable from ROS using "rosparam set /andruinoXX/KYYY" command. 

*  Kvel Linear velocity correction factor
*  Komega Angular velocity correction factor
*  Kssr Modification of the radius of the wheels, to make the Skid Steer model equivalent to the Differential model
*  Kssb Modification of the distance between wheels, to make the Skid Steer model equivalent to the Differential model
*  KssIccr Modification of the radius of curvature, to make the Skid Steer model equivalent to the Differential model
*  SlopeLeft Slope of relationship between PWM and left wheel angular velocity
*  OffsetLeft Offset of the relationship between PWM and left wheel angular speed
*  SlopeRight Slope of relationship between PWM and rigth wheel angular velocity
*  OffsetRighet Offset of the relationship between PWM and right wheel angular speed
*  KpLine Constant value PID proportional for straight line movement
*  KiLine Constant value PID integral for straight line movement
*  KdLine Constant value PID derivative for straight line movement
*  KpSpin Constant value PID proportional for pure spin movement
*  KiSpin Constant value PID integral for pure spin movement
*  KdSpin Constant value PID derivative for pure spin movement
*  PWMAX Max PWM value
*  PWMIN Min PWM value

Example: command "rosparam set /andruinoXX/KpLine 350.0" sets a value of 350 for the proportional pid constant for straight line motion
 

### Android - Arduino communication
Communication between Android and Arduino is implemented via a serial protocol over OTG-Bus. Can be inspected connecting Arduino running the firmware to the Serial Monitor tool on Arduino IDE.

General message structure:

|  			Start of Frame (3 bytes) 		 |  			Type of messages  			 (1 byte) 		 |  			Field 1  			 		 |  			Field Separator (2 bytes) 		 |  			…... 		 |  			Field X 		 |  			Field  			 Separator  			 (2 bytes) 		 |  			End of Frame (3 bytes) 		 |
|----------------------------|-------------------------------|-------------|-----------------------------|--------|-----------|---------------------------------|--------------------------|
|  			iii / ooo 		                |  			aaa 		                         |  			1.34 		      |  			ww 		                        |  			   			 		  |  			124 		     |  			ww 		                            |  			### 		                    |

Message example: iiimmm250ww250ww## (it applies value 250 to PWM in both DC-motors)

#### Start of Frame
* iii from Android to Arduino  
* ooo from Arduino to Android

#### Type of messages
* aaa transmits azimuth values ​​and angular velocity
* bbb transmits values ​​associated with the access points that surround the robot
* ccc returns information from the Arduino to the Android in test mode, for debugging or other uses.
* kkk speed command (in Twist format), control command in ROS
* mmm applies a PWM value to the motors
* ppp command to modify the parameters of the robot or controller model
* ttt sets a test or operating mode
* sss returns to Android the value of the sensors and status of Arduino

Example: Command "rostopic pub /cmd std_msgs/String iiimmm250ww250ww##" causes the robot to move forward

### Test modes 

* 001 Stops the motors and resets the state.
* 002 Loitering without crashing using ultrasonic sensors (mode off).
* 003 With no prior knowledge of the world, he learns and orients himself to the light, using the LDRs (mode off).
* 004 Obtain experimentally the relationship between angular velocity and PWM values.
* 006 It moves in a straight line with PID orientation control. 
* 007 Linear velocity calibration using the front ultrasonic sensor. The robot must be facing perpendicular to a straight wall.
* 010 Get the maximum angular velocity.
* 011 Pure spin calibration using a 180 degree spin.
* 012 Stops the motors, resets the status and resets fake odometry.
* 014 Describes a semicircular path to adjust linear and angular speeds in curved motion.
* 017 Pronounce a sentence in English.
 
Example: Command 2rostopic pub /cmd std_msgs/String iiittt017ww"Hello world"ww##" causes the robot to pronounce the phrase "hello world"