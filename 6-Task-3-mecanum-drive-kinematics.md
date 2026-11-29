⏱ 35 min

Stop the simulator and your node, then start both for the mecanum robot (the demo is `mecanum_demo.launch.py`):

```bash
ros2 launch ohm_odometry mecanum.launch.py
```

```bash
ros2 run ohm_odometry mecanum_drive_node.py
```

TODO 1, the topic names, is the same as in task 1 (hints: `python3 hint.py mecanum 1`).

<img src="images/mecanum.png" alt="mecanum">

*Figure 3: Mecanum drive at the pose $`(x, y, \phi)`$, rollers in X layout. Compare figure 1.11 of the script.*

> **📖 Lecture script, section 1.2.6**
>
> Wheels $`\omega_0`$ front left, $`\omega_1`$ front right, $`\omega_2`$ rear left, $`\omega_3`$ rear right, wheel radius $`r`$, half distances $`l_x, l_y`$ (`R`, `LX`, `LY` in the code).
>
> ```math
> \begin{pmatrix}\omega_0\\ \omega_1\\ \omega_2\\ \omega_3\end{pmatrix} = \frac 1r \begin{pmatrix} 1 & -1 & -(l_x + l_y)\\ -1 & -1 & -(l_x + l_y)\\ 1 & 1 & -(l_x + l_y)\\ -1 & 1 & -(l_x + l_y) \end{pmatrix} \begin{pmatrix} v_x\\ v_y\\ \omega \end{pmatrix} \qquad\qquad (1.39)
> ```
>
> ```math
> \begin{pmatrix} v_x\\ v_y\\ \omega \end{pmatrix} = \frac r4 \begin{pmatrix} 1 & -1 & 1 & -1\\ -1 & -1 & 1 & 1\\ \frac{-1}{l_x + l_y} & \frac{-1}{l_x + l_y} & \frac{-1}{l_x + l_y} & \frac{-1}{l_x + l_y} \end{pmatrix} \begin{pmatrix}\omega_0\\ \omega_1\\ \omega_2\\ \omega_3\end{pmatrix} \qquad\qquad (1.40)
> ```

> **The right wheels count the other way round.** In the script, $`\omega_1`$ and $`\omega_3`$ are negative when the robot drives forward, as on a robot whose right motors are mounted mirrored. In the simulator every wheel is positive when it rolls forward. So $`w_\text{FR} = -\omega_1`$ and $`w_\text{RR} = -\omega_3`$.

> ✏️ **TODO 2: inverse kinematics** &nbsp; 📄 [`student/mecanum_drive_node.py`, line 41](https://github.com/christianpfitzner/ohm-odometry/blob/master/student/mecanum_drive_node.py#L41) &nbsp; 💡 `python3 hint.py mecanum 2`
>
> `inverse_kinematics(vx, vy, omega)` with (1.39) and the note above. The line for the front left wheel is already there.

> ✏️ **TODO 3: forward kinematics** &nbsp; 📄 [`student/mecanum_drive_node.py`, line 49](https://github.com/christianpfitzner/ohm-odometry/blob/master/student/mecanum_drive_node.py#L49) &nbsp; 💡 `python3 hint.py mecanum 3`
>
> `forward_kinematics(w_fl, w_fr, w_rl, w_rr)` with (1.40). Use $`\omega_1 = -w_\text{FR}`$ and $`\omega_3 = -w_\text{RR}`$.

> **✅ Checkpoint**
>
> Forward, sideways (`a`/`d`) and turning each work without the other two motions.
