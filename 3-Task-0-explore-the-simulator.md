⏱ 20 min

1. Start the simulator with its own kinematics:

   ```bash
   ros2 launch ohm_odometry diff_demo.launch.py
   ```

   Click into the window and drive with `w`/`s` (forward, back) and `q`/`e` (turn). What happens with `a`/`d` (sideways)?
2. In a second terminal, list the topics and look at each one in table 2:

   ```bash
   ros2 topic list
   ```

   ```bash
   ros2 topic info -v <topic>
   ```
3. Drive forward and watch the encoder message. Which numbers change? How often does it arrive?

   ```bash
   ros2 topic echo <topic>
   ```

   ```bash
   ros2 topic hz <topic>
   ```
4. Open `rqt_graph` and switch off the filters *Dead sinks* and *Leaf topics*. Compare with [fig. 1](2-Getting-started). What is still missing?
5. Stop the simulator (Ctrl-C) and start `mecanum_demo.launch.py`. What changes in the encoder message?

**Table 2:** The topics between your node and the simulator. Fill in.

|  | topic name | message type | rate |
|---|---|---|---|
| wheel encoders |   |   |   |
| keyboard command |   |   |   |
| true pose of the robot |   |   |   |
| wheel speeds (your node) |   |   |   |
| pose of your odometry |   |   |   |

> The last two topics have no publisher yet, the simulator only listens to them. They still show up in `ros2 topic list`. Your pose goes to the topic of type `PoseWithCovarianceStamped`.
