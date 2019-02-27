In the manually steering toturial, we used rqt to send commands the robot. We are now going to send the commands from the command line. To do this, we need to send a specific message to a specific topic.

1. Open three terminal windows. This can be done with `Ctrl-Alt-T`, followed by `Ctrl-Shift-O` and `Ctrl-Shift-O` again.

2. Start the Clearpath-configured Husky simulation environment

`$ roslaunch husky_gazebo husky_playpen.launch`

3. Start the visualisation in RVIZ

`$ roslaunch husky_viz view_robot.launch`

4. Explore nodes and topics.
To see which nodes are running, enter `rosnodes list` in the third terminal. Which nodes are running?