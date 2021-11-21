A general description of the observation can be found [here](https://github.com/haosulab/ManiSkill#observations). Below is a detailed explanation of the `agent` vector.

In `pointcloud` or `rgbd` modes, the observation dict includes a vector called `agent`, which describes robot proprioceptive data.
In `state` mode, the observation is the concatenation of : 1) object-relevant information including pose, velocity, angular velocity of the object, as well as joint angles and joint velocities if it is an articulated object; 2) necessary task-relevant information (e.g., [the indicator of the target door/drawer](https://github.com/haosulab/ManiSkill/blob/main/mani_skill/env/open_cabinet_door_drawer.py#L195-L199)); 3) the same 'agent' vector with the one in `pointcloud` or `rgbd` modes. The function used to generate observation in 'state' mode is [here](https://github.com/haosulab/ManiSkill/blob/main/mani_skill/env/base_env.py#L471-L480).

Here we provide a description of the `agent` vector, which is return by `env.agent.get_state(with_controller_state=False)`. The function can be found [here](https://github.com/haosulab/ManiSkill/blob/main/mani_skill/agent/agent.py#L329-L352).

In `OpenCabinetDoor` and `OpenCabinetDrawer`, where the robot has one arm: (**all positions and velocities below are in the world frame**)
```
fingers_pos(state[0:6]): the positions of the two fingers (3 dim per finger)
fingers_vel(state[6:12]): the velocities of the two fingers (3 dim per finger)
base_pos(state[12:14]): the x,y position of the mobile robot base
base_orientation(state[14:15]): the mobile robot base's rotation around z-axis
base_vel(state[15:17]): the x,y velocity of the mobile robot base
base_ang_vel(state[17:18]): the angular velocity of the mobile robot base around z-axis
qpos(state[18:28]): The joint angles of the robot, excluding the joints in the mobile base. The order of the joints can be found [here](https://github.com/haosulab/ManiSkill/blob/main/mani_skill/assets/config_files/robots/mobile_a2_single_arm.yml#L8-L17).
qvel(state[28:38]): The joint velocities of the robot, excluding the joints in the mobile base.
```

In `PushChair` and `MoveBucket`, where the robot has two arms: (all positions and velocities below are in the world frame)
```
fingers_pos(state[0:12]): the positions of the four fingers in two arms (3 dim per finger)
fingers_pos(state[12:24]): the velocities of the four fingers in two arms (3 dim per finger)
base_pos(state[24:26]): the x,y position of the mobile robot base
base_orientation(state[26:27]): the mobile robot base's rotation around z-axis
base_vel(state[27:29]): the x,y velocity of the mobile robot base
base_ang_vel(state[29:30]): the angular velocity of the mobile robot base around z-axis
qpos(state[30:49]): The joint angles of the robot, excluding the joints in the mobile base. The order of the joints can be found [here](https://github.com/haosulab/ManiSkill/blob/4651eb7cb4eb4dbdac42022d2de8f302cb1ca1b2/mani_skill/assets/config_files/robots/mobile_a2_dual_arm.yml#L7-L25)
qvel(state[49:68]): The joint velocities of the robot, excluding the joints in the mobile base.
```