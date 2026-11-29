⏱ 25 min

The mecanum robot also moves sideways. Its displacement $`(v_x\,\Delta t,\; v_y\,\Delta t)`$ is given in the frame of the robot and has to be rotated into the frame of the hall with $`\mathbf R(\phi)`$, the rotation matrix (1.6) of the script. Taking the heading in the middle of the step, $`\bar\phi = \phi_k + \Delta\phi/2`$ with $`\Delta\phi = \omega\,\Delta t`$, as in (1.29):

```math
\begin{pmatrix} x \\ y \end{pmatrix}_{k+1} = \begin{pmatrix} x \\ y \end{pmatrix}_{k} + \mathbf R(\bar\phi) \begin{pmatrix} v_x \\ v_y \end{pmatrix} \Delta t , \qquad \phi_{k+1} = \phi_k + \Delta\phi , \qquad \mathbf R(\phi) = \begin{pmatrix}\cos\phi & -\sin\phi\\ \sin\phi & \cos\phi\end{pmatrix}. \qquad\qquad (1)
```

For $`v_y = 0`$ this is the step of task 2. (The exact step along the arc is shorter by the factor $`\sin(\Delta\phi/2)/(\Delta\phi/2)`$. At 50 steps per second that factor differs from 1 by less than $`10^{-4}`$.)

> ✏️ **TODO 4: odometry step** &nbsp; 📄 [`student/mecanum_drive_node.py`, lines 55–57](https://github.com/christianpfitzner/ohm-odometry/blob/master/student/mecanum_drive_node.py#L55-L57) &nbsp; 💡 `python3 hint.py mecanum 4`
>
> `odometry_step(x, y, phi, vx, vy, omega, dt)`: multiply out eq. (1) and write the three lines for $`x`$, $`y`$ and $`\phi`$.
>
> <details><summary>Placeholder mecanum 4 in <code>student/mecanum_drive_node.py</code></summary>
>
> ```python
> def odometry_step(x, y, phi, vx, vy, omega, dt):
>     """TODO 4: the pose (x, y, phi) after driving dt seconds with (vx, vy, omega). Handout, equation (1)."""
>     return x, y, phi
> ```
>
> </details>

> **✅ Checkpoint**
>
> Drive forward, sideways and in curves. The green outline still covers the robot.
