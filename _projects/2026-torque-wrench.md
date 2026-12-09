---
layout: project
title: Torque Wrench Design 
---

<script>
  window.MathJax = { tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']] } };
</script>
<script async src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/3.2.2/es5/tex-mml-chtml.js"></script>

<style>
  details { border: 1px solid #ddd; border-radius: 6px; padding: 0.75rem 1.25rem; margin-bottom: 1rem; }
  details summary { font-weight: 700; cursor: pointer; }
  details img { max-width: 100%; height: auto; }
  details pre { overflow-x: auto; font-size: 0.8rem; }
</style>

<p>
  <strong>MAE 3270 Design Project</strong> (Cornell University, Fall 2026). I designed a <strong>3/8 inch drive horizontally indicating torque wrench rated for 600 in-lbf</strong>, combining hand calculations, fracture and fatigue analysis, Fusion CAD and ANSYS finite element analysis. I worked alone. The final design is a <strong>17-4PH H900 stainless</strong> handle that deflects 1.06 in at rated torque and meets every safety factor requirement.
</p>

<hr>
<p align="center"><b>Design at a Glance</b></p>
<table>
  <thead><tr><th>Quantity</th><th>Hand calc</th><th>FEM</th><th>Requirement</th></tr></thead>
  <tbody>
    <tr><td>Load-point deflection</td><td>1.007 in</td><td>1.0598 in</td><td>\(\ge 1.0\) in</td></tr>
    <tr><td>\(X_0\) (yield)</td><td>3.16</td><td>—</td><td>\(\ge 2\)</td></tr>
    <tr><td>\(X_K\) (crack growth)</td><td>2.01</td><td>1.92 (at -56415 psi probe)</td><td>\(\ge 2\)</td></tr>
    <tr><td>\(X_S\) (fatigue)</td><td>1.65</td><td>—</td><td>\(\ge 1.5\)</td></tr>
    <tr><td>Weight / cost</td><td colspan="3">0.79 lb (handle only) / $2.38 at $3/lb</td></tr>
  </tbody>
</table>

<details>
  <summary>Baseline Design: Hand Calculation vs. FEM</summary>
  <p>The provided baseline is an M42 steel wrench with \(L = 16\) in, \(h = 0.45\) in and \(b = 0.5\) in.</p>
  <p align="center">
    <img src="/fa25-portfolio-kyler-lin/assets/images/baseline-handcalc.png" alt="Baseline hand calculations" width="650">
  </p>
  <p align="center">
    <img src="/fa25-portfolio-kyler-lin/assets/images/baseline-fem-deflection.png" alt="Baseline FEM deflection" width="600">
    <br><em>Total deformation: 0.51519 in maximum</em>
  </p>
  <p align="center">
    <img src="/fa25-portfolio-kyler-lin/assets/images/baseline-fem-stress.png" alt="Baseline FEM stress" width="600">
    <br><em>Normal stress: 96.642 ksi maximum, -80.713 ksi minimum</em>
  </p>
  <p><b>Stress.</b> The hand calculation gives 35.56 ksi, while the FEM extremes are 96.642 ksi and -80.713 ksi. The hand formula only describes the handle in pure bending. The FEM peak sits at the sharp corner where the drive meets the handle, a stress concentration the hand calculation ignores. Along the handle centerline the FEM stress approaches the hand value (34.91 ksi vs. 35.56 ksi).</p>
  <p align="center">
    <img src="/fa25-portfolio-kyler-lin/assets/images/baseline-probe.png" alt="Centerline probe" width="600">
  </p>
  <p><b>Deflection.</b> The hand value is 0.4214 in and the FEM value is 0.51519 in, about 22% higher. The hand calculation assumes a rigidly fixed root. In the FEM, the drive and its joint to the handle flex under load, so the root rotates slightly and adds deflection at the load point.</p>
</details>

<details>
  <summary>Material and Design Choices</summary>
  <table>
    <thead><tr><th>Property (17-4PH H900)</th><th>Value</th></tr></thead>
    <tbody>
      <tr><td>Young's modulus, \(E\)</td><td>28.6e6 psi</td></tr>
      <tr><td>Yield strength, \(s_u\)</td><td>170e3 psi</td></tr>
      <tr><td>Fracture toughness, \(K_{IC}\)</td><td>43e3 psi√in</td></tr>
      <tr><td>Fatigue strength</td><td>51.8e3 psi at \(10^7\) cycles (\(R = -1\)); about 89.0 ksi at \(10^5\) cycles, estimated from a Basquin fit between \(10^3\) and \(10^7\) cycles</td></tr>
      <tr><td>Density / cost</td><td>0.281 lb/in³ / $3/lb</td></tr>
    </tbody>
  </table>
  <p><b>Material:</b> High yield strength allows a thin handle that deflects a lot at low stress. It has excellent fresh water corrosion resistance and is recyclable (Granta). Toughness is limited at H900, so crack growth governs the design.</p>
  <p><b>Geometry:</b> Bending stress does not depend on \(L\), while deflection grows with \(L^2\):</p>
  \[ \sigma = \frac{6M}{b h^2} \qquad\qquad \delta = \frac{4 M L^2}{E\, b\, h^3} \]
  <p>I set \(b\) so the stress sits just under the crack-growth allowable (54.15 ksi from the design solver), then lengthened the handle to reach 1 in of deflection. The result is \(L = 19\) in, \(h = 0.45\) in and \(b = 0.33\) in, with \(\sigma = 53.87\) ksi.</p>
</details>

<details>
  <summary>MATLAB Hand Calculation Script</summary>
<pre><code>%% MAE 3270 Torque Wrench: hand calc script
clear; clc;
name = '17-4PH Stainless (H900)';
M    = 600;        % torque (in-lbf)
L    = 19;         % load distance (in)
h    = 0.45;       % depth, in load direction (in)
b    = 0.33;       % thickness (in)
E    = 28.6e6;     % Young's modulus (psi)
su   = 170e3;      % yield strength (psi)
KIC  = 43e3;       % fracture toughness (psi*sqrt(in))
sf7 = 51.8e3;  Nreq = 1e5;
B   = log10(sf7/(0.9*su)) / log10(1e7/1e3);
sf  = 0.9*su * (Nreq/1e3)^B;               % strength at 1e5 cycles (psi)
rho  = 0.281;  cost = 3;
a    = 0.04;   F = 1.12;
dreq = 1.0;  X0req = 2; XKreq = 2; XSreq = 1.5;

P     = M / L;
I     = b * h^3 / 12;
sigma = M * (h/2) / I;
delta = P * L^3 / (3 * E * I);
KI = F * sigma * sqrt(pi * a);
X0 = su / sigma;  XK = KIC / KI;  XS = sf / sigma;
weight = rho * b * h * L;  matcost = weight * cost;

sig_allow = min([su/X0req, sf/XSreq, KIC/(XKreq * F * sqrt(pi*a))]);
h_vec = 0.20:0.01:0.60;
L_min = sqrt(3 * E * h_vec * dreq / (2 * sig_allow));
b_req = 6 * M ./ (sig_allow * h_vec.^2);</code></pre>
  <p align="center">
    <img src="/fa25-portfolio-kyler-lin/assets/images/matlab-output.png" alt="MATLAB output" width="500">
  </p>
</details>

<details>
  <summary>CAD Model</summary>
  <p align="center">
    <img src="/fa25-portfolio-kyler-lin/assets/images/cad-overview.png" alt="CAD overview" width="600">
  </p>
  <p align="center">
    <img src="/fa25-portfolio-kyler-lin/assets/images/cad-dimensions.png" alt="CAD key dimensions" width="600">
  </p>
  <p>Key dimensions: handle width \(h = 0.45\) in, thickness \(b = 0.33\) in, square drive 0.375 in, drive height 0.50 in, 0.40 in clamped region and 0.05 in corner fillet radius. The measured handle length is 19.50 in; the load distance \(L = 19\) in is measured from the drive center.</p>
</details>

<details>
  <summary>FEM Setup and Results</summary>
  <p align="center">
    <img src="/fa25-portfolio-kyler-lin/assets/images/load-bc.png" alt="Loads and boundary conditions" width="450">
  </p>
  <p>A: fixed support (zero displacement in x, y and z) on the upper 0.4 in of the drive. B: a 31.579 lbf force (\(600/19\)) applied at the handle end.</p>
  <p align="center">
    <img src="/fa25-portfolio-kyler-lin/assets/images/contour-full.png" alt="Normal stress contour" width="650">
    <br><em>Normal stress (Z axis)</em>
  </p>
  <p align="center">
    <img src="/fa25-portfolio-kyler-lin/assets/images/probe-48299.png" alt="Probe 1" width="400">
    <img src="/fa25-portfolio-kyler-lin/assets/images/probe-56415.png" alt="Probe 2" width="400">
  </p>
  <p align="center">
    <img src="/fa25-portfolio-kyler-lin/assets/images/deflection-final.png" alt="Total deformation" width="650">
    <br><em>Total deformation: 1.0598 in maximum</em>
  </p>
  <p>The maximum normal stress is 83018 psi in tension and -90242 psi in compression, at the corner where the drive meets the handle. Away from the junction, the beam stress is about -48299 to -56415 psi, close to the hand value of 53.87 ksi. Using the -56415 psi probe, \(X_K \approx 1.92\) versus 2.01 from the hand calculation, so the FEM agrees within about 5% and the hand calculation is the design basis. A fillet at the drive corner would reduce the local peak.</p>
</details>

<details>
  <summary>Weight, Cost and Environmental Factors</summary>
  <ul>
    <li><b>Weight:</b> 0.79 lb (handle only)</li>
    <li><b>Cost:</b> $2.38 at $3/lb</li>
    <li><b>Recyclable:</b> Yes</li>
    <li><b>Fresh water corrosion resistance:</b> Excellent (Granta)</li>
    <li><b>Machinability:</b> Machining speed of 40 sfm (Granta)</li>
  </ul>
</details>

<details>
  <summary>Reflection</summary>
  <p><b>1. Other factors for a product I would sell.</b> Environmental: a long-lasting design so it is not thrown away. Economic: mass manufacturing cost in time and money, tooling, calibration cost per wrench, and pricing against competitors. Safety: easily legible scaling, a large enough factor of safety, and wear-out that becomes apparent before the wrench is unsafe. Aesthetic and ergonomic: grip comfort, balanced feel, a wear and corrosion resistant finish, and enough weight to feel high quality.</p>
  <p><b>2. Additional knowledge needed.</b> Accuracy standards and calibration methods for torque tools, tolerance stack-ups, and machining methods, since they drive manufacturing cost.</p>
  <p><b>3. How I would learn it.</b> Read handbooks, ask experienced engineers, and disassemble existing wrenches to see how they are built.</p>
  <p><b>4. Lifelong learning.</b> Technology, materials, software and standards keep changing, and most projects involve something new. I plan to keep learning through hands-on project team and personal projects, and by following changing standards online.</p>
</details>
