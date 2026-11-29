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

> ✏️ **TODO 1** &nbsp; 📄 [`student/diff_drive_node.py`, line 21](https://github.com/christianpfitzner/ohm-odometry/blob/master/student/diff_drive_node.py#L21) &nbsp; 💡 `python3 hint.py diff 1`
>
> Write the topic names of [table 2](3-Task-0-explore-the-simulator) into the top of `student/diff_drive_node.py`.

> ✏️ **TODO 2: inverse kinematics** &nbsp; 📄 [`student/diff_drive_node.py`, line 33](https://github.com/christianpfitzner/ohm-odometry/blob/master/student/diff_drive_node.py#L33) &nbsp; 💡 `python3 hint.py diff 2`
>
> `inverse_kinematics(v, omega)` with (1.30). It gives $`v_l, v_r`$ in $`\mathrm{m/s}`$, the simulator wants the wheels to turn at $`w`$ in $`\mathrm{rad/s}`$. A wheel with radius $`r_w`$ that rolls at $`v`$ turns at $`w = v / r_w`$. In the code, $`b`$ is `B` and $`r_w`$ is `R`.

Start your node and drive. Forward: both wheels turn forward at the same speed. `q` (turn left): the left wheel turns backward, the right one forward. `ros2 topic echo` on your wheel-speed topic shows the numbers.

> ✏️ **TODO 3: forward kinematics** &nbsp; 📄 [`student/diff_drive_node.py`, line 40](https://github.com/christianpfitzner/ohm-odometry/blob/master/student/diff_drive_node.py#L40) &nbsp; 💡 `python3 hint.py diff 3`
>
> `forward_kinematics(w_left, w_right)`: the left half of (1.30). Turn the wheel speeds back into rolling speeds first.

> **✅ Checkpoint**
>
> The robot drives forward with `w` and turns left with `q`. `rqt_graph` looks like [fig. 1](2-Getting-started).
