⏱ 30 min

Each encoder message is one step of $`\Delta t`$ seconds. Your forward kinematics gives $`v`$ and $`\omega`$ for it; the odometry adds up the steps to a pose.

> **📖 Lecture script, section 1.2.2**
>
> Distance of the wheels and of the kinematic centre:
>
> ```math
> \Delta s_l = v_l\,\Delta t, \qquad \Delta s_r = v_r\,\Delta t, \qquad \Delta s_k = \frac{\Delta s_l + \Delta s_r}{2}. \qquad\qquad (1.27)
> ```
>
> Radius of the arc and change of the heading:
>
> ```math
> r = \frac b2 \cdot \frac{\Delta s_r + \Delta s_l}{\Delta s_r - \Delta s_l}, \qquad \Delta\phi = \frac{\Delta s_r - \Delta s_l}{b}. \qquad\qquad (1.28)
> ```
>
> Pose update, with $`\phi_0`$ the heading before the step:
>
> ```math
> \Delta s = 2r\sin\!\Big(\frac{\Delta\phi}{2}\Big), \qquad \Delta x = \Delta s\cos\!\Big(\frac{\Delta\phi}{2} + \phi_0\Big), \qquad \Delta y = \Delta s\sin\!\Big(\frac{\Delta\phi}{2} + \phi_0\Big). \qquad\qquad (1.29)
> ```

> ✏️ **TODO 4: odometry step** &nbsp; 📄 [`student/diff_drive_node.py`, lines 45–47](https://github.com/christianpfitzner/ohm-odometry/blob/master/student/diff_drive_node.py#L45-L47) &nbsp; 💡 `python3 hint.py diff 4`
>
> `odometry_step(x, y, phi, v, omega, dt)` with (1.27) to (1.29). In the function you have $`v`$ and $`\omega`$, so $`\Delta s_k = v\,\Delta t`$, $`\Delta\phi = \omega\,\Delta t`$ and $`r = \Delta s_k / \Delta\phi`$.
>
> <details><summary>Placeholder diff 4 in <code>student/diff_drive_node.py</code></summary>
>
> ```python
> def odometry_step(x, y, phi, v, omega, dt):
>     """TODO 4: the pose (x, y, phi) after driving dt seconds with (v, omega). Script (1.27)-(1.29)."""
>     return x, y, phi
> ```
>
> </details>

> When the robot drives straight, $`\Delta\phi = 0`$ and the radius is infinite: Python divides by zero. What is $`\Delta s`$ in that case? Handle it with an `if`.

Start your node and drive. Press `t` in the window to show the true path of the robot next to the green path of your odometry. While the robot stands still, compare the two poses:

```bash
ros2 topic echo <true pose topic> --once
```

```bash
ros2 topic echo <your pose topic> --once
```

> **✅ Checkpoint**
>
> After a minute of driving in curves and straight lines, the green outline still covers the robot.
