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
  <strong>MAE 3260 Final Group Work: "ROLL Models: A Well-ROUNDED Approach to Control."</strong> Our group dissected a <strong>Sphero SPRK+</strong>, a spherical robot driven by an internal two-wheeled carriage that rolls the outer shell, then modeled its dynamics and designed a feedback controller. My part was the dissection (drivetrain, measurements, modeling assumptions); the sections below also cover the full group pipeline from equations of motion to a PID controller.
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

<hr>
<p align="center"><b>Group Work: From Dissection to Control</b></p>
<p>The dissection fed directly into the rest of the project: measured masses, radius, and gear ratio became model parameters, and the assumptions above defined what the model could capture.</p>

<details>
  <summary>Governing Equations (Jacquelyn Monahan)</summary>
  <p>Using Lagrange's equations with shell roll angle \(\varphi\) and carriage lean angle \(\theta\), the carriage center of mass is at \(x_c = R\varphi + \ell\sin\theta\) and \(y_c = -\ell\cos\theta\). The lumped constants are
  \[ a = I_s + (M_s + m)R^2 \qquad c = mR\ell \qquad d = m\ell^2 + I_c \]
  giving kinetic and potential energy
  \[ T = \tfrac{1}{2}a\dot\varphi^2 + c\cos\theta\,\dot\varphi\dot\theta + \tfrac{1}{2}d\dot\theta^2 \qquad V = -mg\ell\cos\theta \]
  With generalized forces \(Q_\varphi = \tau - b_s\dot\varphi\) and \(Q_\theta = \tau\), the nonlinear equations of motion are
  \[ a\ddot\varphi + c\cos\theta\,\ddot\theta - c\sin\theta\,\dot\theta^2 + b_s\dot\varphi = \tau \]
  \[ c\cos\theta\,\ddot\varphi + d\ddot\theta + mg\ell\sin\theta = \tau \]
  Linearizing about \(\theta = 0\) (\(\sin\theta \approx \theta\), \(\cos\theta \approx 1\)) gives \(M\ddot q + B\dot q + Kq = \begin{bmatrix}1 \\ 1\end{bmatrix}\tau\) with
  \[ M = \begin{bmatrix} a & c \\ c & d \end{bmatrix} \quad B = \begin{bmatrix} b_s & 0 \\ 0 & 0 \end{bmatrix} \quad K = \begin{bmatrix} 0 & 0 \\ 0 & mg\ell \end{bmatrix} \]</p>
</details>

<details>
  <summary>Transfer Functions &amp; State-Space Model (Jacquelyn Monahan)</summary>
  <p>With \(D = ad - c^2\), the transfer functions from torque are
  \[ \frac{\Phi}{\tau} = \frac{(d-c)s^2 + mg\ell}{\Delta(s)} \qquad \frac{\Theta}{\tau} = \frac{(a-c)s^2 + b_s s}{\Delta(s)} \]
  \[ \Delta(s) = (as^2 + b_s s)(ds^2 + mg\ell) - c^2 s^4 \]
  Adding the motor electrical dynamics \(L\,\dot i = V_{in} - R_a i - k_\tau(\dot\varphi + \dot\theta)\) with \(\tau = k_\tau i\), the state vector is \(x = [\varphi,\ \theta,\ \dot\varphi,\ \dot\theta,\ i]^T\) with input \(u = V_{in}\), and
  \[ \ddot\varphi = \frac{(d-c)\tau - d\,b_s\dot\varphi + c\,mg\ell\,\theta}{D} \qquad \ddot\theta = \frac{(a-c)\tau + c\,b_s\dot\varphi - a\,mg\ell\,\theta}{D} \]</p>
</details>

<details>
  <summary>Model Parameters (Swati Sriram)</summary>
  <table>
    <thead><tr><th>Parameter</th><th>Value</th><th>Source</th></tr></thead>
    <tbody>
      <tr><td>Gear reduction \(N\)</td><td>5.429</td><td>Measured from gear teeth</td></tr>
      <tr><td>Carriage COM offset \(\ell\)</td><td>0.01 m</td><td>Approximated from mass distribution</td></tr>
      <tr><td>Carriage inertia \(I_c\)</td><td>\(6.52 \times 10^{-5}\) kg m²</td><td>Approximated as rectangular carriage</td></tr>
      <tr><td>Motor resistance \(R_m\)</td><td>5.825 Ω</td><td>Estimated from datasheet</td></tr>
      <tr><td>Torque constant \(K_t\)</td><td>0.00737 N m/A</td><td>Estimated from datasheet</td></tr>
      <tr><td>Back EMF \(K_e\)</td><td>0.00737 V s/rad</td><td>Estimated from datasheet</td></tr>
      <tr><td>Motor inductance \(L_m\)</td><td>0.1 mH</td><td>Assumed</td></tr>
    </tbody>
  </table>
  <p>The Sphero was nonfunctional for us and no exact datasheet existed for its motor, so motor constants come from a comparable brushed DC motor. The initial model neglects mechanical damping and includes only back-EMF.</p>
</details>

<details>
  <summary>Open-Loop Step Response (Swati Sriram)</summary>
  <p>We applied a 0.1 V step to both motors, small enough to stay within the small-angle approximation. The carriage oscillates between about ±4° before settling to 0°, and constant voltage produces constant velocity at steady state.</p>
  <p align="center">
    <img src="/fa25-portfolio-kyler-lin/assets/images/sphero-open-loop-step.png" alt="Open-loop step response" width="500">
  </p>
  <ul>
    <li>Steady-state velocity 0.0279 m/s</li>
    <li>Overshoot 59.34%</li>
    <li>Settling time 3.94 s</li>
    <li>Dominant time constant 1.08 s</li>
  </ul>
</details>

<details>
  <summary>Stability &amp; Frequency Response (Swati Sriram)</summary>
  <table>
    <thead><tr><th>Pole</th><th>Time constant (s)</th></tr></thead>
    <tbody>
      <tr><td>\(0\)</td><td>\(\infty\)</td></tr>
      <tr><td>\(-0.929 \pm 7.37j\)</td><td>1.08</td></tr>
      <tr><td>\(-75.7\)</td><td>0.0132</td></tr>
      <tr><td>\(-5.82 \times 10^{4}\)</td><td>\(1.72 \times 10^{-5}\)</td></tr>
    </tbody>
  </table>
  <p>All poles other than the origin have negative real parts. The dominant complex pair has \(\omega_n = 7.43\) rad/s and \(\zeta = 0.125\), confirming the carriage behaves as a lightly damped pendulum. The electrical time constant is about 17.2 μs, far faster than the mechanics.</p>
  <p>The Bode plots show the position response is largest at low frequencies, with carriage resonance near 7.4 rad/s and an antiresonance at 22 rad/s.</p>
  <p align="center">
    <img src="/fa25-portfolio-kyler-lin/assets/images/sphero-bode.png" alt="Bode plots" width="600">
  </p>
</details>

<details>
  <summary>Controller Design (Felicity Wu)</summary>
  <p>The Sphero is open-loop for position: the app commands only speed, heading, and duration, or a joystick direction, so the user closes the position loop by watching the robot. Speed, however, can be closed with the motor encoders and the IMU. The target for a speed step was overshoot below 5% and 2% settling time below 3 s.</p>
  <p>P control leaves steady-state error and cannot reject disturbances such as a slope. Adding I removes that error but worsens carriage wobble, and adding D damps the wobble, so we chose a PID controller. From the model, the voltage-to-speed relationship is approximately
  \[ G(s) = \frac{V(s)}{V_{in}(s)} \approx \frac{15.4}{s^2 + 1.86s + 55.2} \]
  where the DC gain \(0.0279/0.1 = 0.279\) times \(\omega_n^2 = 55.2\) gives the numerator, and \(2\zeta\omega_n = 1.86\).</p>
  <p>With \(C(s) = \dfrac{K_d s^2 + K_p s + K_i}{s}\), the closed-loop characteristic equation \(1 + C(s)G(s) = 0\) becomes
  \[ s^3 + (1.86 + 15.4K_d)s^2 + (55.2 + 15.4K_p)s + 15.4K_i = 0 \]
  We matched it to the desired poles \(\zeta = 0.8\) (which keeps overshoot below 5%), \(\omega_n = 4\) rad/s, and a fast third pole at \(s = -12\):
  \[ (s^2 + 6.4s + 16)(s + 12) = s^3 + 18.4s^2 + 92.8s + 192 \]
  \[ K_d = 1.07 \qquad K_p = 2.44 \qquad K_i = 12.5 \]</p>
</details>

<details>
  <summary>Closed-Loop Results (Felicity Wu)</summary>
  <p>Compared with the open loop, the PID-controlled speed rises smoothly and settles in 1.4 s. The carriage leans only about 2° before returning upright, instead of swinging between −4° and +3°, so the controller damped the wobble we predicted from the dissection.</p>
  <p align="center">
    <img src="/fa25-portfolio-kyler-lin/assets/images/sphero-open-vs-closed.png" alt="Open-loop vs PID closed-loop response" width="500">
  </p>
</details>

<details>
  <summary>References</summary>
  <ol>
    <li>"Sphero SPRK+ Edition," Core Electronics. <a href="https://coreelectronics.com.au/sphero-sprk-edition.html">coreelectronics.com.au</a></li>
    <li>G. C. Schroll, "Design of a spherical vehicle with flywheel momentum storage for high torque capabilities," B.S. thesis, MIT, 2008. <a href="https://dspace.mit.edu/bitstream/1721.1/45296/2/311867673-MIT.pdf">dspace.mit.edu</a></li>
    <li>G. C. Schroll, "Dynamic model of a spherical robot from first principles," M.S. thesis, Colorado State Univ., 2010. <a href="https://core.ac.uk/download/354390219.pdf">core.ac.uk</a></li>
    <li>Mabuchi Motor Co., Ltd., "FF-130SH-14230 Motor Specifications." <a href="https://product.mabuchi-motor.com/detail.html?id=25">mabuchi-motor.com</a></li>
    <li>MathWorks, "Control System Toolbox Documentation." <a href="https://www.mathworks.com/help/control/">mathworks.com</a></li>
    <li>"Sphero SPRK+ User Manual," Manuals+. <a href="https://manuals.plus/asin/B01GZ1S7OS">manuals.plus</a></li>
    <li>Sphero, "Movements," Sphero Edu JavaScript Wiki. <a href="https://sites.google.com/sphero.com/sphero-edu-javascript-wiki/movement">sites.google.com</a></li>
  </ol>
</details>
