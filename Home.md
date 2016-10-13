Welcome to the MotorLab wiki!
## Launch file instruction
To start the launch file just send in the following command:
roslaunch motorlab_translator motor_lab_launcher.launch

## Build Instructions
We have custom message for this project that's included in the MotorLab_MSG repository
You have to clone this in to a catkin workspace and run a `catkin_make install`. You also have to run a `source devel/setup.bash`.

After that, follow these instructions to update your arduino ros_lib : [http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup](http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup)

## GUI Setup Instructions
So we're using the rqt platform to run our GUI. You need to clone the rqt_motorlab_gui repo into your catkin workspace and again you need to run a `catkin_make`. I also ususally do `catkin_make install` as well to be safe.

Remember to `source devel/setup.bash`

Then type `rqt` into terminal.

When rqt is finally open go to the `perspectives` menu select `import` and pick the test.perspective file also included in the repo. The GUI should load.

## Attach Arduino Instructions
To attach the Arduino to the computer run the following
`rosrun rosserial_python serial_node.py /dev/<yourcomport>`
For example
`rosrun rosserial_python serial_node.py /dev/ttyACM0`