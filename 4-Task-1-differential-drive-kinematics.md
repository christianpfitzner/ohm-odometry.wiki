⏱ 35 min

<img src="images/diffdrive.png" alt="diffdrive">

*Figure 2: Differential drive at the pose $`(x, y, \phi)`$. The wheels sit $`b/2`$ left and right of the centre. Compare figure 1.4 of the script.*

Stop the demo and start the simulator for your own node. The robot no longer reacts to the keys.

```bash
ros2 launch ohm_odometry diff.launch.py
```

> **📖 Lecture script, section 1.2.2**
>
> With the speeds $`v_l, v_r`$ at which the left and the right wheel roll, and the track $`b`$:
>
> ```math
> v = \frac{v_r + v_l}{2}, \qquad \omega = \frac{v_r - v_l}{b} \qquad\Rightarrow\qquad v_l = v - \omega\,\frac b2, \qquad v_r = v + \omega\,\frac b2 . \qquad\qquad (1.30)
> ```

> ✏️ **TODO 1** &nbsp; 📄 [`student/diff_drive_node.py`, lines 20–25](https://github.com/christianpfitzner/ohm-odometry/blob/master/student/diff_drive_node.py#L20-L25) &nbsp; 💡 `python3 hint.py diff 1`
>
> Write the topic names of [table 2](3-Task-0-explore-the-simulator) into the top of `student/diff_drive_node.py`.
>
> <details><summary>Placeholder diff 1 in <code>student/diff_drive_node.py</code></summary>
>
> ```python
> # TODO 1: the topic names. Find them with `ros2 topic list` while the simulator runs.
> TOPIC_ENCODERS = "TODO"     # wheel encoders              sensor_msgs/JointState
> TOPIC_KEYBOARD = "TODO"     # what the keys ask for       geometry_msgs/Twist
> TOPIC_TRUTH = "TODO"        # the true pose of the robot  geometry_msgs/PoseStamped
> TOPIC_WHEELS = "TODO"       # wheel speeds for the robot  std_msgs/Float64MultiArray
> TOPIC_ESTIMATE = "TODO"     # your pose (green outline)   geometry_msgs/PoseWithCovarianceStamped
> ```
>
> </details>

> ✏️ **TODO 2: inverse kinematics** &nbsp; 📄 [`student/diff_drive_node.py`, lines 31–35](https://github.com/christianpfitzner/ohm-odometry/blob/master/student/diff_drive_node.py#L31-L35) &nbsp; 💡 `python3 hint.py diff 2`
>
> `inverse_kinematics(v, omega)` with (1.30). It gives $`v_l, v_r`$ in $`\mathrm{m/s}`$, the simulator wants the wheels to turn at $`w`$ in $`\mathrm{rad/s}`$. A wheel with radius $`r_w`$ that rolls at $`v`$ turns at $`w = v / r_w`$. In the code, $`b`$ is `B` and $`r_w`$ is `R`.
>
> <details><summary>Placeholder diff 2 in <code>student/diff_drive_node.py</code></summary>
>
> ```python
> def inverse_kinematics(v, omega):
>     """TODO 2: robot speed (v in m/s, omega in rad/s) -> wheel speeds in rad/s. Script (1.30)."""
>     w_left = 0.0
>     w_right = 0.0
>     return w_left, w_right
> ```
>
> </details>

Start your node and drive. Forward: both wheels turn forward at the same speed. `q` (turn left): the left wheel turns backward, the right one forward. `ros2 topic echo` on your wheel-speed topic shows the numbers.

> ✏️ **TODO 3: forward kinematics** &nbsp; 📄 [`student/diff_drive_node.py`, lines 38–42](https://github.com/christianpfitzner/ohm-odometry/blob/master/student/diff_drive_node.py#L38-L42) &nbsp; 💡 `python3 hint.py diff 3`
>
> `forward_kinematics(w_left, w_right)`: the left half of (1.30). Turn the wheel speeds back into rolling speeds first.
>
> <details><summary>Placeholder diff 3 in <code>student/diff_drive_node.py</code></summary>
>
> ```python
> def forward_kinematics(w_left, w_right):
>     """TODO 3: wheel speeds in rad/s -> robot speed (v in m/s, omega in rad/s). Script (1.30)."""
>     v = 0.0
>     omega = 0.0
>     return v, omega
> ```
>
> </details>

> **✅ Checkpoint**
>
> The robot drives forward with `w` and turns left with `q`. `rqt_graph` looks like [fig. 1](2-Getting-started).
