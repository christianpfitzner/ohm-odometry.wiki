Both tasks drive the robot with your own odometry instead of the keyboard. Each has its own node, `student/square_node.py` and `student/goto_node.py`. They take the topic names, the kinematics and the odometry of your drive node from tasks 1 to 4 and only replace the keyboard by a controller in `command()`; `self.pose` holds $`(x, y, \phi)`$ of your odometry. Set `ROBOT` at the top of the file to `"diff"` or `"mecanum"`. Use $`\mathrm{wrap}(\alpha) = \mathrm{atan2}(\sin\alpha, \cos\alpha)`$ to keep angles in $`(-\pi, \pi]`$.

Start the matching simulator and the node instead of your drive node, for example:

```bash
ros2 run ohm_odometry square_node.py
```

## E1: drive a square by odometry

TODO [E1a](https://github.com/christianpfitzner/ohm-odometry/blob/master/student/square_node.py#L61) and [E1b](https://github.com/christianpfitzner/ohm-odometry/blob/master/student/square_node.py#L70) in `square_node.py`. Side length $`a = 1\,\mathrm{m}`$. Store the pose $`(x_s, y_s, \phi_s)`$ at the start of every side and every corner.

<details><summary>Placeholder E1a in <code>student/square_node.py</code></summary>

```python
d = 0.0             # TODO E1a: distance driven since self.start, handout eq. (2)
```

</details>

<details><summary>Placeholder E1b in <code>student/square_node.py</code></summary>

```python
turned = 0.0            # TODO E1b: angle turned since self.start, use wrap()
```

</details>

- **Differential drive.** Side: $`v = 0.2\,\mathrm{m/s}`$, $`\omega = 0`$, until

  $`\displaystyle d = \sqrt{(x - x_s)^2 + (y - y_s)^2} \;\ge\; a . \qquad\qquad (2)`$

  Corner: $`v = 0`$, $`\omega = 0.5\,\mathrm{rad/s}`$, until $`\left|\mathrm{wrap}(\phi - \phi_s)\right| \ge \pi/2`$. Four sides, four corners.
- **Mecanum drive.** The robot needs no corners. Drive the four sides with

  $`\displaystyle (v_x, v_y) = (0.2, 0),\quad (0, 0.2),\quad (-0.2, 0),\quad (0, -0.2)\ \mathrm{m/s},`$

  each until [eq. (2)](#e1-drive-a-square-by-odometry) holds.

How far from its start does the robot end, measured with the true pose? Where does the error come from?

## E2: drive to a point

TODO [E2a](https://github.com/christianpfitzner/ohm-odometry/blob/master/student/goto_node.py#L58-L60), [E2b](https://github.com/christianpfitzner/ohm-odometry/blob/master/student/goto_node.py#L65-L67) and [E2c](https://github.com/christianpfitzner/ohm-odometry/blob/master/student/goto_node.py#L70-L71) in `goto_node.py`. Goal $`\mathbf g = (x_g, y_g)`$, here 2 m in front of and 1 m to the left of the start. Error in the hall:

<details><summary>Placeholder E2a in <code>student/goto_node.py</code></summary>

```python
dx = 0.0                # TODO E2a: the error in the hall and its length rho, handout eq. (3)
dy = 0.0
rho = 0.0
```

</details>

<details><summary>Placeholder E2b in <code>student/goto_node.py</code></summary>

```python
alpha = 0.0         # TODO E2b: angle to the goal, handout eq. (4)
v = 0.0
omega = 0.0
```

</details>

<details><summary>Placeholder E2c in <code>student/goto_node.py</code></summary>

```python
e_x = 0.0               # TODO E2c: the error in the frame of the robot, handout eq. (5)
e_y = 0.0
```

</details>

```math
\Delta x = x_g - x, \qquad \Delta y = y_g - y, \qquad \rho = \sqrt{\Delta x^2 + \Delta y^2}. \qquad\qquad (3)
```

Stop when $`\rho < 0.05\,\mathrm{m}`$.

- **Differential drive.** Angle between the heading and the direction to the goal:

  $`\displaystyle \alpha = \mathrm{wrap}\!\big(\mathrm{atan2}(\Delta y, \Delta x) - \phi\big), \qquad v = k_\rho\,\rho\cos\alpha, \qquad \omega = k_\alpha\,\alpha, \qquad\qquad (4)`$

  with $`k_\rho = 0.5\,\mathrm{s^{-1}}`$, $`k_\alpha = 1.5\,\mathrm{s^{-1}}`$ and $`v`$ limited to $`0.3\,\mathrm{m/s}`$. The factor $`\cos\alpha`$ slows the robot down while it still points away from the goal.
- **Mecanum drive.** Rotate the error into the frame of the robot with $`\mathbf R^{-1} = \mathbf R^{\mathsf T}`$ (script 1.1.6) and drive straight at the goal:

  $`\displaystyle \begin{pmatrix} e_x \\ e_y \end{pmatrix} = \mathbf R(\phi)^{\mathsf T} \begin{pmatrix} \Delta x \\ \Delta y \end{pmatrix}, \qquad v_x = k_\rho\,e_x, \qquad v_y = k_\rho\,e_y, \qquad \omega = 0 . \qquad\qquad (5)`$

  Limit $`\sqrt{v_x^2 + v_y^2}`$ to $`0.3\,\mathrm{m/s}`$ by scaling both components.

Compare the paths of both robots to the same goal.
