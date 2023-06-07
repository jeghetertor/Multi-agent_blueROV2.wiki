Welcome to the Multi-agent_blueROV2 wiki!
SETUP:
 - connect the RPis in the sensing rigs to a local network with internet access.
 - SSH into the RPis
 - clone the repository to the RPis.
 - navigate to the rov_workspace/ folder
 - enter command colcon build
 - Enter command . install/setup.bash
 - launch the nodes by running the command ros2 launch mpc_controller rov_launch.py
 - 