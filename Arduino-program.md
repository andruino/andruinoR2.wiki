
### Installing firmware on Arduino

The Arduino program was tested with the Arduino IDE 1.8 version. To program your Arduino you can download the folder https://github.com/andruino/andruinoR2/tree/master/arduino and open the .ino file with the Arduino IDE 1.8

To know how to install a program in Arduino you can consult https://www.arduino.cc/en/Guide/ArduinoUno

### Firmware functions

The Arduino firmware contains a simple and approximate low-level model that allows the conversion of linear and angular velocities to PWM values  and low-level control. Firmware also implements calibration and test modes, as well as sends the values ​​of the ultrasonic and light sensors to the Android.

### Parameters lists (adjustable from ROS using "rosparam set" commands)

 

Communication between Android and Arduino is implemented via a serial protocol.
