---
layout: project
title: Sphero Dissection — ROLL Models
---

<script>
  window.MathJax = { tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']] } };
</script>
<script async src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/3.2.2/es5/tex-mml-chtml.js"></script>

<style>
  details { border: 1px solid #ddd; border-radius: 6px; padding: 0.75rem 1.25rem; margin-bottom: 1rem; }
  details summary { font-weight: 700; cursor: pointer; }
</style>

<p>
  <strong>MAE 3260 Final Group Work: "ROLL Models: A Well-ROUNDED Approach to Control."</strong> Our group dissected a <strong>Sphero SPRK+</strong>, a spherical robot driven by an internal two-wheeled carriage that rolls the outer shell, then modeled its dynamics and designed a feedback controller. My part was the dissection: understanding the drivetrain, taking measurements, and setting the modeling assumptions the rest of the group built on.
</p>

<hr>
<p align="center"><b>Team &amp; Division of Labor</b></p>
<ul>
  <li><b>Kyler Lin</b> — dissection, drivetrain, measurements, and modeling assumptions (this page)</li>
  <li><b>Jacquelyn Monahan</b> — governing equations, transfer functions, linearized state-space model (<a href="https://cornell-mae-ug.github.io/fa25-portfolio-jackie-mon20/projects/2021-radio-rendering/">portfolio</a>)</li>
  <li><b>Swati Sriram</b> — MATLAB/Simulink model, open-loop step and frequency response (<a href="https://cornell-mae-ug.github.io/fa25-portfolio-ss4325-hub/projects/2022-trig-analysis/">portfolio</a>)</li>
  <li><b>Felicity Wu</b> — PID feedback controller, command following and disturbance rejection (<a href="https://cornell-mae-ug.github.io/fa25-portfolio-fyw5/projects/2026-systems/">portfolio</a>)</li>
</ul>

<hr>
<p align="center"><b>What We Found Inside</b></p>
<p>We opened the shell and removed the internal carriage. No component touches the ground: two wheels on the carriage press against the inside of the shell, and the carriage hangs below the shell center like a pendulum. When the wheels turn, the shell rolls under the carriage and the carriage swings away from vertical. Gravity acting on that offset mass is what lets the Sphero accelerate, brake, and hold speed. A stripped screw kept us from seeing the components directly under the circuit board.</p>

<p align="center">
  <img src="/fa25-portfolio-kyler-lin/assets/images/sphero-carriage.jpg" alt="Sphero internal carriage" width="450">
  <br><em>Internal carriage with motors, gears, and drive wheels</em>
</p>

<table>
  <thead>
    <tr><th>Component</th><th>Qty</th><th>Findings</th><th>Role in the model</th></tr>
  </thead>
  <tbody>
    <tr><td>Shell</td><td>1</td><td>Hollow shell, mass 42 g, outer radius 36.5 mm</td><td>Rolling body; thin spherical shell</td></tr>
    <tr><td>Carriage + pendulum mass</td><td>1</td><td>Remaining mass 139 g (181 g total minus 42 g shell)</td><td>Hangs below shell center; sets the lean dynamics</td></tr>
    <tr><td>DC motors with encoders</td><td>2</td><td>Standard Motor FP130-KT/14225/DV; small encoder on each motor</td><td>Torque source; encoders measure wheel speed</td></tr>
    <tr><td>Drive wheels + gears</td><td>2</td><td>Gear reduction between each motor and wheel</td><td>Transmit torque to the shell</td></tr>
    <tr><td>Circuit board</td><td>1</td><td>Microcontroller, IMU, and motor driver chips</td><td>Reads sensors and drives the motors</td></tr>
  </tbody>
</table>

<details>
  <summary>How the Sphero Moves</summary>
  <p>A motor turning its wheel exerts a tangential force on the shell. This puts a torque on the shell in the direction of travel and an equal and opposite reaction torque on the pendulum, which swings forward by a lean angle. Gravity on the offset mass produces a restoring torque, and the pendulum settles where that torque balances the motor's reaction torque. A larger motor torque gives a larger lean angle, which increases the gravitational moment driving the ball forward.</p>
</details>

<details>
  <summary>Why It Wobbles</summary>
  <p>The carriage is a pendulum with very little natural damping, so a sudden torque change such as starting or stopping makes it swing back and forth after the shell has moved. Gravity acts as the spring and the carriage inertia as the mass, so we expect lightly damped complex poles near the imaginary axis in the transfer function from motor voltage to carriage angle. On the board, the IMU measures carriage tilt and the encoders measure wheel speed, so feedback can adjust motor torque to damp the swing.</p>
</details>

<details>
  <summary>Modeling Assumptions</summary>
  <ul>
    <li><b>Straight-line motion only:</b> no steering, planar calculations</li>
    <li><b>Rolling without slipping</b> on a flat level surface: \(x = R\varphi\)</li>
    <li><b>Thin spherical shell:</b> \(I_s = \tfrac{2}{3} M_s R^2\)</li>
    <li><b>Carriage as one rigid pendulum:</b> mass at a single center of mass a distance \(\ell\) below the shell center, with small lean angle \(\sin\theta \approx \theta\)</li>
    <li><b>Two identical motors</b> combined into a single torque</li>
    <li><b>Simple motor model</b> with constant supply voltage</li>
    <li><b>Linear rolling resistance:</b> friction modeled as \(b_s\dot{\varphi}\) with constant \(b_s\)</li>
  </ul>
</details>

<details>
  <summary>Group Results</summary>
  <p>Linearizing the equations of motion gives \(M\ddot{q} + B\dot{q} + Kq = \begin{bmatrix}1 \\ 1\end{bmatrix}\tau\), which Jackie turned into a four-state model with motor current. Swati simulated it in MATLAB:</p>
  <ul>
    <li>Dominant poles at \(-0.929 \pm 7.37j\): \(\omega_n = 7.43\) rad/s and \(\zeta = 0.125\), a lightly damped pendulum</li>
    <li>Open-loop 0.1 V step: velocity settles at 0.0279 m/s with 59.34% overshoot and a 3.94 s settling time</li>
  </ul>
  <p>Felicity approximated the voltage-to-speed relationship as
  \[ G(s) \approx \frac{15.4}{s^2 + 1.86s + 55.2} \]
  and tuned a PID controller by pole matching (\(\zeta = 0.8\), \(\omega_n = 4\) rad/s, third pole at \(-12\)), giving \(K_p = 2.44\), \(K_i = 12.5\), \(K_d = 1.07\). The closed-loop speed settles in 1.4 s and the carriage leans only about 2° instead of swinging between −4° and +3°.</p>
</details>

<details>
  <summary>References</summary>
  <ol>
    <li>"Sphero SPRK+ Edition," Core Electronics. <a href="https://coreelectronics.com.au/sphero-sprk-edition.html">coreelectronics.com.au</a></li>
    <li>G. C. Schroll, "Design of a spherical vehicle with flywheel momentum storage for high torque capabilities," B.S. thesis, MIT, 2008. <a href="https://dspace.mit.edu/bitstream/1721.1/45296/2/311867673-MIT.pdf">dspace.mit.edu</a></li>
  </ol>
</details>
