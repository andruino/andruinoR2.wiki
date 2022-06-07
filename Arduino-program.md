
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
 

### Android - Arduino communication
Communication between Android and Arduino is implemented via a serial protocol over OTG-Bus. Can be inspected connecting Arduino running the firmware to the Serial Monitor tool on Arduino IDE.

General message structure:

|  			Start of Frame (3 bytes) 		 |  			Type of messages  			 (1 byte) 		 |  			Field 1  			 		 |  			Field Separator (2 bytes) 		 |  			…... 		 |  			Field X 		 |  			Field  			 Separator  			 (2 bytes) 		 |  			End of Frame (3 bytes) 		 |
|----------------------------|-------------------------------|-------------|-----------------------------|--------|-----------|---------------------------------|--------------------------|
|  			iii / ooo 		                |  			aaa 		                         |  			1.34 		      |  			ww 		                        |  			   			 		  |  			124 		     |  			ww 		                            |  			### 		                    |
