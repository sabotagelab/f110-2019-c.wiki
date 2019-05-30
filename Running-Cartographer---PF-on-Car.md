## For Cartographer:

`roslaunch racecar teleop.launch`

`source /home/nvidia/cartographer_ws/devel_isolated/setup.bash`

`​roslaunch cartographer_ros f110_2d_viz.launch`


To save map:

`rosrun map_server map_saver -f mymap.pgm --occ 51 --free 49`

## For Particle Filter:

`roslaunch localization particle_filter_live.launch`
