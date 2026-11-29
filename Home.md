[Handout as PDF](https://github.com/christianpfitzner/ohm-odometry/blob/master/docs/odometry.pdf)

**Intelligent Robotics (ASY2) · Lab 1**

# Kinematics and odometry

*A differential drive and a mecanum drive as ROS 2 nodes*

|  |  |  |  |
|---|---|---|---|
| ⏱ Duration | 180 minutes | 👥 Work in | pairs |
| 📖 Script | Cycle 1, sections 1.1 and 1.2 | 📂 Files | `ohm-odometry/student/` |

## 1 Overview

You write two ROS 2 nodes for a simulated robot, one for a differential drive and one for a mecanum drive. Each node does three things:

- it turns the keyboard command into wheel speeds (inverse kinematics),
- it turns the measured wheel speeds back into the speed of the robot (forward kinematics),
- it adds up these speeds to a position (odometry).

The node talks to the simulator only through ROS topics. Which topics these are, you find out yourself.

**Table 1:** Schedule.

| min | task | done when |
|---|---|---|
| 0–20 | [section 3](3-Task-0-explore-the-simulator) Explore the simulator | [table 2](3-Task-0-explore-the-simulator) is filled in |
| 20–55 | [section 4](4-Task-1-differential-drive-kinematics) Differential drive: kinematics | the robot drives with the keys |
| 55–85 | [section 5](5-Task-2-differential-drive-odometry) Differential drive: odometry | the green outline follows the robot |
| 85–95 | break |   |
| 95–130 | [section 6](6-Task-3-mecanum-drive-kinematics) Mecanum drive: kinematics | the robot drives sideways with the keys |
| 130–155 | [section 7](7-Task-4-mecanum-drive-odometry) Mecanum drive: odometry | the green outline follows the robot |
| 155–180 | [section 8](8-Extra-tasks) Extra tasks |   |

**Notation** as in the script: pose $`\mathbf p = (x, y, \phi)^{\mathsf T}`$, body twist $`\xi = (v_x, v_y, \omega)^{\mathsf T}`$. The $`x`$-axis points forward, $`y`$ to the **left**, and the heading $`\phi`$ counts counter-clockwise. Speeds are in $`\mathrm{m/s}`$ and $`\mathrm{rad/s}`$, wheel speeds in $`\mathrm{rad/s}`$. The equations you need are repeated in the tasks, with the numbers they have in the script.
