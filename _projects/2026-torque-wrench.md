---
layout: project
title: Torque Wrench Design
technologies: MATLAB, Fusion, ANSYS, Granta
---

<script>
  window.MathJax = { tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']] } };
</script>
<script async src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/3.2.2/es5/tex-mml-chtml.js"></script>

<style>
  .tw { --line: rgba(128,128,128,.28); --soft: rgba(128,128,128,.08); --accent: #b31b1b; --ok: #1b7f3b; line-height: 1.6; }
  .tw h2 { margin: 3rem 0 .4rem; padding-top: .5rem; border-top: 2px solid var(--accent); }
  .tw h3 { margin: 1.8rem 0 .4rem; }
  .tw .lede { font-size: 1.1rem; max-width: 46rem; }
  .tw .kicker { text-transform: uppercase; letter-spacing: .08em; font-size: .78rem; opacity: .7; margin: 0; }
  .tw .stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: .75rem; margin: 1.5rem 0; }
  .tw .stat { border: 1px solid var(--line); border-radius: 10px; padding: .9rem 1rem; background: var(--soft); }
  .tw .stat b { display: block; font-size: 1.6rem; line-height: 1.2; }
  .tw .stat span { font-size: .85rem; opacity: .75; }
  .tw nav { display: flex; flex-wrap: wrap; gap: .5rem 1.2rem; margin: 1rem 0 0; font-weight: 600; }
  .tw nav a { text-decoration: none; }
  .tw nav a:hover { text-decoration: underline; }
  .tw table { width: 100%; border-collapse: collapse; margin: 1rem 0; font-size: .95rem; }
  .tw th, .tw td { border-bottom: 1px solid var(--line); padding: .5rem .6rem; text-align: left; vertical-align: top; }
  .tw th { font-size: .8rem; text-transform: uppercase; letter-spacing: .05em; opacity: .75; }
  .tw .pass { color: var(--ok); font-weight: 700; }
  .tw figure { margin: 1.5rem 0; }
  .tw figure img { max-width: 100%; height: auto; border: 1px solid var(--line); border-radius: 8px; display: block; margin: 0 auto; }
  .tw figcaption { text-align: center; font-size: .85rem; opacity: .75; margin-top: .4rem; }
  .tw .row { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1rem; }
  .tw .callout { border-left: 4px solid var(--accent); background: var(--soft); padding: .8rem 1.1rem; border-radius: 0 8px 8px 0; margin: 1.2rem 0; }
  .tw .cols { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1rem; }
  .tw .card { border: 1px solid var(--line); border-radius: 10px; padding: .9rem 1.1rem; }
  .tw .card h4 { margin: 0 0 .4rem; }
  .tw pre { overflow-x: auto; font-size: .8rem; border: 1px solid var(--line); border-radius: 8px; padding: .8rem; }
  .tw details summary { cursor: pointer; font-weight: 700; }
</style>

<div class="tw">

<p class="kicker">MAE 3270 · Cornell University · Fall 2026 · Worked alone</p>

<p class="lede">
  A <strong>3/8 inch drive, horizontally indicating torque wrench rated for 600 in-lbf</strong>. The wrench reads torque from how far the handle bends, so the design bends as far as possible at rated torque without failing by yielding, crack growth or fatigue. I selected the material, sized the handle by hand calculation, modeled it in CAD, and verified it with FEM.
</p>

<div class="stats">
  <div class="stat"><b>1.06 in</b><span>FEM deflection at 600 in-lbf</span></div>
  <div class="stat"><b>0.79 lb</b><span>weight</span></div>
  <div class="stat"><b>$2.38</b><span>material cost</span></div>
  <div class="stat"><b>17-4PH</b><span>H900 stainless steel</span></div>
</div>

<nav>
  <a href="#baseline">Baseline design</a>
  <a href="#design">My design</a>
  <a href="#fem">FEM results</a>
  <a href="#summary">Weight &amp; cost</a>
  <a href="#reflection">Reflection</a>
</nav>

<h2 id="baseline">Baseline Design</h2>
<p>I first analyzed the provided M42 steel baseline (\(L = 16\) in, \(h = 0.45\) in, \(b = 0.5\) in) by hand and with FEM.</p>

<figure>
  <img src="/fa25-portfolio-kyler-lin/assets/images/baseline-handcalc.png" alt="Baseline hand calculations" style="max-width:650px">
  <figcaption>Hand calculation of the baseline design</figcaption>
</figure>

<div class="row">
  <figure><img src="/fa25-portfolio-kyler-lin/assets/images/baseline-fem-deflection.png" alt="Baseline FEM deflection"><figcaption>FEM total deformation: 0.51519 in</figcaption></figure>
  <figure><img src="/fa25-portfolio-kyler-lin/assets/images/baseline-fem-stress.png" alt="Baseline FEM stress"><figcaption>FEM normal stress: 96.642 ksi / -80.713 ksi</figcaption></figure>
</div>

<table>
  <thead><tr><th></th><th>Hand calc</th><th>FEM</th></tr></thead>
  <tbody>
    <tr><td>Max normal stress</td><td>35.56 ksi</td><td>96.642 ksi and -80.713 ksi</td></tr>
    <tr><td>Load-point deflection</td><td>0.4214 in</td><td>0.51519 in</td></tr>
  </tbody>
</table>

<h3>How do the FEM and hand calculated maximum normal stresses compare?</h3>
<p>The hand calculated max stress was 35.56 ksi, while the FEM extremes are 96.642 ksi and -80.713 ksi. The FEM values are significantly greater, but this is because the hand calcs only account for the handle without the drive. The FEM peak is at the sharp corner where the drive meets the handle, creating a stress concentration, so there are geometry factors that are not accounted for in the hand calcs either. Along the centerline of the handle, the stress begins to match more closely (34.91 is close to 35.56).</p>
<figure>
  <img src="/fa25-portfolio-kyler-lin/assets/images/baseline-probe.png" alt="Centerline probe" style="max-width:600px">
  <figcaption>Centerline probe: -34910 psi</figcaption>
</figure>

<h3>How do the FEM and hand calculated displacements compare?</h3>
<p>The hand value is 0.4214 in and the FEM is 0.51519 in, so the FEM is a bit higher. The hand calcs assume that the handle of the wrench is fixed rigidly at its root, but the FEM is fixed at the drive. Because only drive 2 is bounded to 0 deformation, there can be additional deformation and possibly shearing that can occur at drive 1 in addition to the handle's deformation.</p>

<h2 id="design">My Design</h2>

<h3>Material: 17-4PH Stainless (H900)</h3>
<div class="cols">
  <div class="card">
    <h4>Properties</h4>
    <table>
      <tbody>
        <tr><td>\(E\)</td><td>28.6e6 psi</td></tr>
        <tr><td>\(s_u\)</td><td>170e3 psi</td></tr>
        <tr><td>\(K_{IC}\)</td><td>43e3 psi√in</td></tr>
        <tr><td>Fatigue strength</td><td>51.8e3 psi at \(10^7\) cycles (\(R = -1\)); about 89.0 ksi at \(10^5\) cycles (script estimate)</td></tr>
        <tr><td>Density</td><td>0.281 lb/in³</td></tr>
        <tr><td>Cost</td><td>$3/lb</td></tr>
      </tbody>
    </table>
  </div>
  <div class="card">
    <h4>Design choices</h4>
    <p>The material has high yield strength, excellent water corrosion resistance, and is recyclable.</p>
    <p>The geometry is a long, thin beam for deflection, with \(b\) sized so the stress is near the crack-growth limit.</p>
  </div>
</div>

<p>Bending stress does not depend on \(L\), while deflection grows with \(L^2\):</p>
\[ \sigma = \frac{6M}{b h^2} \qquad\qquad \delta = \frac{4 M L^2}{E\, b\, h^3} \]

<h3>Hand calculation results</h3>
<p>\(L = 19\) in, \(h = 0.45\) in, \(b = 0.33\) in, with a maximum stress of 53.87 ksi.</p>
<table>
  <thead><tr><th>Quantity</th><th>Hand calc</th><th>Requirement</th><th></th></tr></thead>
  <tbody>
    <tr><td>Deflection</td><td>1.007 in</td><td>at least 1.0 in</td><td class="pass">Pass</td></tr>
    <tr><td>\(X_0\) (strength)</td><td>3.16</td><td>at least 2.0</td><td class="pass">Pass</td></tr>
    <tr><td>\(X_K\) (crack)</td><td>2.01</td><td>at least 2.0</td><td class="pass">Pass</td></tr>
    <tr><td>\(X_S\) (fatigue)</td><td>1.65</td><td>at least 1.5</td><td class="pass">Pass</td></tr>
  </tbody>
</table>
<figure>
  <img src="/fa25-portfolio-kyler-lin/assets/images/matlab-output.png" alt="MATLAB output" style="max-width:520px">
  <figcaption>MATLAB output for the final design</figcaption>
</figure>

<details>
<summary>MATLAB script</summary>
<pre><code>%% MAE 3270 Torque Wrench: hand calc script
clear; clc;
name = '17-4PH Stainless (H900)';
M    = 600;        % torque (in-lbf)
L    = 19;         % load distance (in)
h    = 0.45;       % depth, in load direction (in)
b    = 0.33;       % thickness (in)
E    = 28.6e6;     % Young's modulus (psi)
su   = 170e3;      % strength: yield (ductile) or ultimate (brittle) (psi)
KIC  = 43e3;       % fracture toughness (psi*sqrt(in))
sf7 = 51.8e3;  Nreq = 1e5;                 % 1e7-cycle strength, required life
B   = log10(sf7/(0.9*su)) / log10(1e7/1e3);
sf  = 0.9*su * (Nreq/1e3)^B;               % strength at 1e5 cycles (psi)
rho  = 0.281;      % density (lb/in^3)
cost = 3;          % $/lb
a    = 0.04;       % assumed crack depth (in)
F    = 1.12;       % edge-crack geometry factor
dreq = 1.0;        % min deflection (in)
X0req = 2; XKreq = 2; XSreq = 1.5;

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
</details>

<h3>CAD model</h3>
<div class="row">
  <figure><img src="/fa25-portfolio-kyler-lin/assets/images/cad-overview.png" alt="CAD overview"><figcaption>Full wrench</figcaption></figure>
  <figure><img src="/fa25-portfolio-kyler-lin/assets/images/cad-dimensions.png" alt="CAD dimensions"><figcaption>Key dimensions</figcaption></figure>
</div>
<p>Key dimensions: handle width 0.45 in, thickness 0.33 in, square drive 0.375 in, drive height 0.50 in, 0.40 in clamped region and 0.05 in corner fillet radius. The measured handle length is 19.50 in, and the load distance \(L = 19\) in is measured from the drive center.</p>

<h2 id="fem">FEM Results</h2>
<div class="cols">
  <figure><img src="/fa25-portfolio-kyler-lin/assets/images/load-bc.png" alt="Loads and boundary conditions"><figcaption>A is 0 displacement in x, y, and z. B is a force (600 lbf-in / 19 in) = 31.579 lbf.</figcaption></figure>
  <figure><img src="/fa25-portfolio-kyler-lin/assets/images/deflection-final.png" alt="Total deformation"><figcaption>Total deformation: 1.0598 in maximum</figcaption></figure>
</div>
<figure>
  <img src="/fa25-portfolio-kyler-lin/assets/images/contour-full.png" alt="Normal stress contour" style="max-width:700px">
  <figcaption>Normal stress contour (Z axis): 83018 psi maximum, -90242 psi minimum</figcaption>
</figure>
<div class="row">
  <figure><img src="/fa25-portfolio-kyler-lin/assets/images/probe-48299.png" alt="Probe 1"><figcaption>Beam probe: -48299 psi</figcaption></figure>
  <figure><img src="/fa25-portfolio-kyler-lin/assets/images/probe-56415.png" alt="Probe 2"><figcaption>Beam probe: -56415 psi</figcaption></figure>
</div>
<div class="callout">
  Maximum normal stress is 83018 psi in tension and -90242 psi in compression at the corner where the drive meets the handle. Away from the junction, the beam stress is about -48299 to -56415 psi, which is relatively close to the hand calc max value of 53.87 ksi. Load-point deflection is 1.0598 in, meeting the requirement of at least 1.0 in.
</div>

<h2 id="summary">Weight, Cost &amp; Environmental Factors</h2>
<div class="cols">
  <div class="card"><h4>Weight</h4><p>0.79 lb (handle weight only)</p></div>
  <div class="card"><h4>Cost</h4><p>$2.38 (at $3/lb)</p></div>
  <div class="card"><h4>Recyclable</h4><p>Yes</p></div>
  <div class="card"><h4>Water corrosion resistance</h4><p>Excellent</p></div>
  <div class="card"><h4>Machinability</h4><p>Good</p></div>
</div>
<p>This wrench is light, cheap, very resistant to corrosion due to water, not difficult to manufacture, and recyclable, which makes it easy to use and a good long term investment as a wrench.</p>

<h2 id="reflection">Reflection</h2>
<div class="cols">
  <div class="card">
    <h4>Other factors for a product I would sell</h4>
    <p><b>Environmental:</b> It should be a design that lasts for a significant amount of time so that it isn't thrown away.</p>
    <p><b>Economic:</b> mass manufacturing cost including both time and money, the tools needed for production, calibration costs per wrench, and pricing against other wrenches out there.</p>
    <p><b>Safety:</b> must have easily legible scaling, large enough factor of safety, and must last long enough so that it becomes apparent that the wrench is getting worn out before it becomes unsafe to use.</p>
    <p><b>Aesthetic and ergonomic:</b> grip comfort, a balanced feel, a finish that resists wear and corrosion, and enough weight to feel high quality.</p>
  </div>
  <div class="card">
    <h4>What I would need to learn</h4>
    <p>I would need to understand the accuracy standards and calibration methods for torque tools and tolerance stack-ups. I might also need to know the machining methods since that would contribute to the cost of manufacturing the wrench also.</p>
  </div>
  <div class="card">
    <h4>How I would learn it</h4>
    <p>I would read handbooks on the information and skills needed, or I would ask experienced engineers. I could also disassemble existing wrenches to see how they are built.</p>
  </div>
  <div class="card">
    <h4>Why lifelong learning matters</h4>
    <p>Technology, materials, software and standards are always changing, and many projects often involve something new (otherwise it wouldn't be an ongoing project). I plan to keep learning by working on hands-on projects either through project team or personal projects. I could also try to keep up with changing standards that get posted online.</p>
  </div>
</div>

</div>
