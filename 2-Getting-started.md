**Your own copy.** Fork `ohm-odometry` on GitHub (button *Fork* at the top right), then clone your fork and the simulator into the `src/` folder of your workspace:

```bash
git clone git@github.com:<your-name>/ohm-odometry.git
```

```bash
git clone git@github.com:christianpfitzner/ir-mecanum-lab.git
```

Your work then lives in your own repository. Commit after every task and push, so nothing is lost at the end of the session.

**Build.** Build both once, then source the workspace in every new terminal:

```bash
colcon build --symlink-install --packages-select mecanum_lab_interfaces mecanum_lab ohm_odometry
```

```bash
source install/setup.bash
```

You do not need to build again after a change to your node. Start it again.

**Two ways to start the simulator.**

- `diff_demo.launch.py` and `mecanum_demo.launch.py`: the simulator uses its own kinematics. The keys drive the robot, no node of yours is needed.
- `diff.launch.py` and `mecanum.launch.py`: the robot moves only on the wheel speeds your node sends. Without your node it stands still, with wrong kinematics it drives wrong.

**Your files.** `student/diff_drive_node.py` for tasks 1 and 2, `student/mecanum_drive_node.py` for tasks 3 and 4. Each is a complete ROS 2 node. You only change the lines marked `TODO`; subscribing, publishing and reading the messages are already there. Your node runs in a second terminal:

```bash
ros2 run ohm_odometry diff_drive_node.py
```

**Hints.** Every TODO has three hints: the idea, how to write it in Python with a check in numbers, and the code. Each call opens the next one, in the folder `ohm-odometry`:

```bash
python3 hint.py diff 2
```

`diff 1` to `diff 4` are the TODOs of `diff_drive_node.py`, `mecanum 1` to `mecanum 4` those of `mecanum_drive_node.py`, `E1a` to `E2c` those of the extra tasks. `python3 hint.py` alone shows the hints you have opened. The first hint of a TODO opens at once, the next one only after a try of your own and five minutes after the previous one.

**What the node does.** 50 times per second the simulator sends the wheel encoders. For each message the node computes the wheel speeds, calls your forward kinematics and your odometry step, and publishes the new pose. The simulator draws it as a green outline of the robot, with a line for the heading and a green line for the path. Also 50 times per second, the node takes the last keyboard command, calls your inverse kinematics and publishes the wheel speeds.

<img src="images/nodegraph.png" alt="nodegraph">

*Figure 1: The simulator and your node, drawn like `rqt_graph`: nodes are ellipses, topics are boxes, arrows point from publisher to subscriber.*
