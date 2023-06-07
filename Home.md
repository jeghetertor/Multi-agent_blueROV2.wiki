Welcome to the Multi-agent_blueROV2 wiki!
SETUP:
 - connect the RPis in the sensing rigs to a local network with internet access.
 - open two terminals
 - SSH into the RPis
 - clone the repository to the RPis.
 - navigate to the rov_workspace/ folder in both terminals
 - enter command colcon build in both terminals
 - Enter command . install/setup.bash in both terminals
 - launch the nodes by running the command ros2 launch mpc_controller rov_launch.py in both terminals

 The MPC's are now running on each of the sensing rigs.