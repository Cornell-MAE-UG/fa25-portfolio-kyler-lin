---
layout: project
title: Fluid-Mechanical Dissection — Lawn Mower Carburetor
---

<script>
  window.MathJax = { tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']] } };
</script>
<script async src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/3.2.2/es5/tex-mml-chtml.js"></script>

<style>
  .video-wrap { position: relative; padding-bottom: 56.25%; height: 0; margin: 1rem 0 2rem; }
  .video-wrap iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }
  details { border: 1px solid #ddd; border-radius: 6px; padding: 0.75rem 1.25rem; margin-bottom: 1rem; }
  details summary { font-weight: 700; cursor: pointer; }
</style>

<p>
  <strong>MAE 3230 Fluid-Mechanical Dissection</strong> (Cornell University, Fall 2026). Our group, <strong>Team Ninja</strong>, took apart a <strong>Briggs &amp; Stratton 550E lawn mower engine</strong> and analyzed the fluid mechanics of its <strong>carburetor</strong>: how the Venturi nozzle uses a pressure drop at the throat to draw fuel into the intake airstream without pumps or sensors.
</p>

<hr>
<p align="center"><b>Videos</b></p>

<p><b>Teardown Video</b></p>
<div class="video-wrap">
  <iframe src="https://www.youtube.com/embed/YfjHym00VAM" title="Teardown video" allowfullscreen></iframe>
</div>

<p><b>Fluid-Mechanical Dissection Video</b></p>
<div class="video-wrap">
  <iframe src="https://www.youtube.com/embed/F9s6jzZpqlI" title="Fluid-mechanical dissection video" allowfullscreen></iframe>
</div>

<hr>
<p align="center"><b>Team &amp; Division of Labor</b></p>
<p>Kyler Lin, Mehrab Hossain, Monna Li, Jawad Mohamed, and Stephanie Cheng. We disassembled the lawnmower and its engine together, all contributed to the slides, and all contributed to the overall presentation script. We then split the dissection video by topic:</p>
<ul>
  <li><b>Kyler</b> — project introduction; streamlines and Bernoulli reasoning at the throat</li>
  <li><b>Mehrab</b> — Venturi geometry and control-volume analysis (quantitative results)</li>
  <li><b>Monna</b> — assumptions, governing equations, and dimensionless numbers; flow separation; summary</li>
  <li><b>Jawad</b> — four-stroke engine operation; model assumptions</li>
  <li><b>Stephanie</b> — carburetor introduction; component layout and how the parts work together</li>
</ul>

<hr>
<p align="center"><b>How It Works</b></p>
<p>On the intake stroke the descending piston creates a low-pressure region that draws air through the carburetor. The air accelerates through the Venturi, and the resulting pressure drop at the throat lifts fuel from the atmospheric-pressure float bowl into the airstream. The float valve holds the bowl level and the butterfly valve throttles the airflow. Since both suction and airflow scale with inlet velocity, fuel delivery tracks airflow automatically and the mixture stays roughly constant.</p>

<details>
  <summary>Models &amp; Governing Equations</summary>
  <p>We model the flow as steady, incompressible, inviscid, and one-dimensional.</p>
  <ul>
    <li><b>Incompressible:</b> \(M = u/a < 0.3\)</li>
    <li><b>Inviscid:</b> high \(Re = \rho u L / \mu\), so wall friction losses are neglected</li>
  </ul>
  \[ A_1 u_1 = A_2 u_2 \qquad\qquad p + \tfrac{1}{2}\rho u^2 + \rho g z = \text{const} \]
  <p>Height change across the carburetor is negligible, so the \(\rho g z\) term drops out. Streamlines crowd together at the throat, so velocity is highest and pressure lowest there.</p>
</details>

<details>
  <summary>Quantitative Analysis</summary>
  <p>Measured: inlet \(D_1 = 0.969\) in and throat \(D_2 = 0.673\) in, giving \(A_{in} = 0.7375\) in² and \(A_{throat} = 0.3557\) in².</p>
  <p><b>Control volume 1 (air only, \(\rho_{air} = 1.225\) kg/m³):</b></p>
  \[ \frac{u_{throat}}{u_{in}} = \frac{A_{in}}{A_{throat}} = 2.073 \]
  \[ p_1 - p_2 = \tfrac{1}{2}\rho_{air}\left(2.073^2 - 1\right)u_{in}^2 = 2.02\,u_{in}^2 \quad (\text{kg/m}^3) \]
  <p><b>Control volume 2 (mixture):</b> with a 14.7:1 air-fuel ratio and \(\rho_{gasoline} = 747.5\) kg/m³,</p>
  \[ \rho_{mix} = \frac{m_{mix}}{V_{mix}} = 1.308 \text{ kg/m}^3 \]
  \[ p_4 - p_3 = \tfrac{1}{2}\rho_{mix}\left(1 - \tfrac{1}{2.073^2}\right)u_{throat}^2 = 0.502\,u_{throat}^2 \]
  <p>This is the ideal pressure recovery in the diffuser; real recovery is lower because of separation and mixing at the fuel jet. We assumed the outlet matches the inlet diameter (the real outlet is irregular) and treated the mixture as a single fluid downstream.</p>
</details>

<details>
  <summary>Flow Separation &amp; Geometry</summary>
  <p>Sharp area changes in the diverging section cause the flow to separate from the wall, which wastes pressure recovery. A gradual divergence keeps the flow attached and preserves the suction the Venturi is designed to create.</p>
</details>

<details>
  <summary>Conclusion</summary>
  <p>The Venturi more than doubles the air velocity (\(2.07\times\)), producing the pressure drop that draws fuel into the airstream. Basic fluid mechanics replaces a complex fuel injection system with a simple, compact, passive design.</p>
</details>

<p align="center"><b>Slides</b></p>
<p><a href="https://docs.google.com/presentation/d/1n1rOhBedoKhbyN8jDVM862aau5YToFJ9OBDztaa1CMc/edit?usp=sharing">View the presentation slides</a></p>
