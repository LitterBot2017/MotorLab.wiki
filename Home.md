Welcome to the MotorLab wiki!

## Build Instructions
We have custom message for this project that's included in the MotorLab_MSG repository
You have to clone this in to a catkin workspace and run a `catkin_make install`. You also have to run a `source devel/setup.bash`.

After that, follow these instructions to update your arduino ros_lib : [http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup](http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup)


The instructions for setting up this 

## Random Notes
To attach the Arduino to the computer run the following
`rosrun rosserial_python serial_node.py /dev/<yourcomport>`