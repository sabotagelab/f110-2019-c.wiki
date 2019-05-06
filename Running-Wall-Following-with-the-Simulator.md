1) Terminal 1

      roscore

2) Terminal 2

      cd f110-2019-c/week4-wall-ws

      source devel/setup.bash

      cd src/algorithms/wall_following/scripts

      ./control.py

3) Terminal 3

      cd f110-2019-c/week4-wall-ws/src/algorithms/wall_following/scripts

      ./pid_error.py

4) Terminal 4

      source devel/setup.bash

      roslaunch wall_following wall_following.launch

* Instead of step 4 which gets LiDAR data from simulator, can also get from bag file

      rosbag play file_title.bag