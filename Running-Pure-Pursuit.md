I added a new package in the src folder called, "resistors_pure_pursuit."

Before you run it, make sure you have the map-server package: sudo apt-get install ros-kinetic-map-server.

Open a new terminal and run rviz: rosrun rviz rviz

To run it in simulation: roslaunch resistors_pure_pursuit pure_pursuit_sim.launch
To run it on the car: roslaunch resistors_pure_pursuit pure_pursuit.launch

In both launch files, I have it set to find the package on my computer. For yours, where is says "default="/home/jesse/f110....." you will want to change jesse to nvidia for the car.

In the scripts file is pure_pursuit.py.  Two variables we want to play with are LOOKAHEAD_DISTANCE and VELOCITY.  I have them set to the recommended starting values in the instructions, but we will want to play with them.  I still need to finish up the instructions in the Build Manual (pg 65), but this is a good start.