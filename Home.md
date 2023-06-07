Welcome to the Multi-agent_blueROV2 wiki!

Note: Access to the bluerov2garden Gazebo simulator is assumed, and is necessary to simulate the system.

SETUP:
 - connect the RPis in the sensing rigs and a computer to a local network with internet access
 - open two terminals
 - SSH into the RPis
 - clone the repository to the RPis.
 - navigate to the rov_workspace/ folder in both terminals
 - enter command colcon build in both terminals
 - Enter command . install/setup.bash in both terminals
 - launch the nodes by running the command ros2 launch mpc_controller rov_launch.py in both terminals
 - launch the simulator by running ros2 launch bluerov_launch bluerov_launch.py

 The MPC's are now running on each of the sensing rigs, and are controlling the ROVs in the simulator.