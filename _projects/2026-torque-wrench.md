---
layout: project
title: Torque Wrench Design
---

<script>
  window.MathJax = { tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']] } };
</script>
<script async src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/3.2.2/es5/tex-mml-chtml.js"></script>

<style>
  .tw { --line: rgba(128,128,128,.28); --soft: rgba(128,128,128,.08); --accent: #b31b1b; --ok: #1b7f3b; --warn: #b26a00; line-height: 1.6; }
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
  .tw .note { color: var(--warn); font-weight: 600; }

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

<p class="kicker">MAE 3270 · Cornell University · Fall 2026 · Individual project</p>

<p class="lede">
  A <strong>3/8 inch drive, horizontally indicating torque wrench rated for 600 in-lbf</strong>. The wrench reads torque from how far the handle bends, so the design goal is to bend as far as possible at rated torque without failing by yielding, crack growth or fatigue. I picked the material, sized the handle by hand, built it in Fusion, and checked it with ANSYS.
</p>

<div class="stats">
  <div class="stat"><b>1.06 in</b><span>FEM deflection at 600 in-lbf (requirement: at least 1.0)</span></div>
  <div class="stat"><b>0.79 lb</b><span>handle weight</span></div>
  <div class="stat"><b>$2.38</b><span>handle material cost</span></div>
  <div class="stat"><b>17-4PH</b><span>H900 stainless steel</span></div>
</div>

<nav>
  <a href="#problem">Problem</a>
  <a href="#baseline">Baseline check</a>
  <a href="#design">My design</a>
  <a href="#fem">FEM verification</a>
  <a href="#material">Cost &amp; environment</a>
  <a href="#reflection">Reflection</a>
</nav>

<h2 id="problem">The Problem</h2>
<p>The wrench must survive a fully reversed torque of \(\pm 600\) in-lbf for \(10^5\) cycles and meet these requirements:</p>
<table>
  <thead><tr><th>Requirement</th><th>Target</th></tr></thead>
  <tbody>
    <tr><td>Load-point deflection at rated torque</td><td>at least 1.0 in</td></tr>
    <tr><td>Yield safety factor \(X_0\)</td><td>at least 2</td></tr>
    <tr><td>Crack growth safety factor \(X_K\) (0.04 in edge crack)</td><td>at least 2</td></tr>
    <tr><td>Fatigue safety factor \(X_S\)</td><td>at least 1.5</td></tr>
    <tr><td>Also</td><td>low cost, machinable, recyclable, corrosion resistant</td></tr>
  </tbody>
</table>
<p>Modeling the handle as a cantilever of length \(L\), width \(h\) and thickness \(b\), loaded by \(P = M/L\) at its tip:</p>
\[ \sigma = \frac{6M}{b h^2} \qquad\qquad \delta = \frac{PL^3}{3EI} = \frac{4 M L^2}{E\, b\, h^3} \]

<h2 id="baseline">Step 1: Checking My Method on the Baseline</h2>
<p>Before designing anything, I analyzed the provided M42 steel baseline (\(L = 16\) in, \(h = 0.45\) in, \(b = 0.5\) in) by hand and in ANSYS.</p>

<figure>
  <img src="/fa25-portfolio-kyler-lin/assets/images/baseline-handcalc.png" alt="Baseline hand calculations" style="max-width:650px">
  <figcaption>Baseline hand calculation</figcaption>
</figure>

<table>
  <thead><tr><th></th><th>Hand calc</th><th>FEM</th></tr></thead>
  <tbody>
    <tr><td>Max normal stress</td><td>35.56 ksi</td><td>96.642 ksi / -80.713 ksi</td></tr>
    <tr><td>Load-point deflection</td><td>0.4214 in</td><td>0.51519 in</td></tr>
  </tbody>
</table>

<div class="row">
  <figure><img src="/fa25-portfolio-kyler-lin/assets/images/baseline-fem-stress.png" alt="Baseline FEM stress"><figcaption>FEM normal stress</figcaption></figure>
  <figure><img src="/fa25-portfolio-kyler-lin/assets/images/baseline-fem-deflection.png" alt="Baseline FEM deflection"><figcaption>FEM total deformation</figcaption></figure>
</div>

<div class="callout">
  <b>Why stress differs.</b> The hand formula describes pure bending of the handle only. The FEM peak sits at the sharp corner where the drive meets the handle, a stress concentration that beam theory ignores. Away from that corner, on the handle centerline, FEM reads 34.91 ksi against the hand value of 35.56 ksi.
</div>
<figure>
  <img src="/fa25-portfolio-kyler-lin/assets/images/baseline-probe.png" alt="Centerline probe" style="max-width:600px">
  <figcaption>Centerline probe: -34910 psi</figcaption>
</figure>
<div class="callout">
  <b>Why deflection differs (about 22% higher in FEM).</b> The hand calculation assumes the handle root is perfectly rigid. In the FEM the handle is attached through the drive, and the drive and its joint flex under load, so the root rotates slightly and adds deflection at the tip.
</div>

<p>Takeaway: the hand method is reliable for the handle, and the FEM adds the local effects near the drive. I used the hand calculation to size the design and the FEM to verify it.</p>

<h2 id="design">Step 2: Designing the Wrench</h2>

<h3>Material: 17-4PH stainless, H900</h3>
<div class="cols">
  <div class="card">
    <h4>Properties</h4>
    <table>
      <tbody>
        <tr><td>\(E\)</td><td>28.6e6 psi</td></tr>
        <tr><td>Yield strength</td><td>170e3 psi</td></tr>
        <tr><td>\(K_{IC}\)</td><td>43e3 psi√in</td></tr>
        <tr><td>Fatigue, \(10^7\) cycles</td><td>51.8e3 psi</td></tr>
        <tr><td>Fatigue, \(10^5\) cycles</td><td>about 89.0e3 psi</td></tr>
        <tr><td>Density</td><td>0.281 lb/in³</td></tr>
      </tbody>
    </table>
    <p style="font-size:.85rem;opacity:.75">The \(10^5\) cycle value is estimated from a Basquin fit between \(10^3\) and \(10^7\) cycles.</p>
  </div>
  <div class="card">
    <h4>Why it fits</h4>
    <p>High yield strength lets a thin handle bend far at low stress, and fresh water corrosion resistance is excellent. It is also recyclable. The tradeoff is limited toughness at H900, so <b>crack growth is the governing constraint</b>.</p>
  </div>
</div>

<h3>Geometry: let stress set thickness, let length set deflection</h3>
<p>The two equations above decouple nicely. Stress does not depend on \(L\), while deflection grows with \(L^2\). So I:</p>
<ol>
  <li>Found the allowable stress from the three stress requirements: \(\sigma_{allow} = 54.15\) ksi, set by crack growth.</li>
  <li>Chose \(h = 0.45\) in and sized \(b\) so stress sits just under that limit.</li>
  <li>Lengthened the handle until deflection reached 1 inch.</li>
</ol>
<p>The result is \(L = 19\) in, \(h = 0.45\) in and \(b = 0.33\) in. The thin, long handle keeps weight and cost low.</p>

<h3>Hand-calculation results</h3>
<table>
  <thead><tr><th>Quantity</th><th>Hand calc</th><th>Requirement</th><th></th></tr></thead>
  <tbody>
    <tr><td>Max stress \(\sigma\)</td><td>53.87 ksi</td><td></td><td></td></tr>
    <tr><td>Deflection \(\delta\)</td><td>1.007 in</td><td>at least 1.0 in</td><td class="pass">Pass</td></tr>
    <tr><td>\(X_0\) (yield)</td><td>3.16</td><td>at least 2</td><td class="pass">Pass</td></tr>
    <tr><td>\(X_K\) (crack growth)</td><td>2.01</td><td>at least 2</td><td class="pass">Pass</td></tr>
    <tr><td>\(X_S\) (fatigue)</td><td>1.65</td><td>at least 1.5</td><td class="pass">Pass</td></tr>
  </tbody>
</table>
<figure>
  <img src="/fa25-portfolio-kyler-lin/assets/images/matlab-output.png" alt="MATLAB output" style="max-width:520px">
  <figcaption>MATLAB output for the final design</figcaption>
</figure>

<h3>CAD</h3>
<div class="row">
  <figure><img src="/fa25-portfolio-kyler-lin/assets/images/cad-overview.png" alt="CAD overview"><figcaption>Full wrench</figcaption></figure>
  <figure><img src="/fa25-portfolio-kyler-lin/assets/images/cad-dimensions.png" alt="CAD dimensions"><figcaption>Key dimensions</figcaption></figure>
</div>
<p>Handle width 0.45 in, thickness 0.33 in, square drive 0.375 in, drive height 0.50 in, a 0.40 in clamped region and a 0.05 in corner fillet. The measured handle length is 19.50 in, and the load distance \(L = 19\) in is measured from the drive center.</p>

<h2 id="fem">Step 3: FEM Verification</h2>
<div class="cols">
  <figure><img src="/fa25-portfolio-kyler-lin/assets/images/load-bc.png" alt="Loads and boundary conditions"><figcaption>A: fixed support on the upper 0.4 in of the drive (zero displacement in x, y, z). B: 31.579 lbf (600/19) at the handle end.</figcaption></figure>
  <figure><img src="/fa25-portfolio-kyler-lin/assets/images/deflection-final.png" alt="Total deformation"><figcaption>Total deformation: 1.0598 in maximum</figcaption></figure>
</div>
<figure>
  <img src="/fa25-portfolio-kyler-lin/assets/images/contour-full.png" alt="Normal stress contour" style="max-width:700px">
  <figcaption>Normal stress (Z axis): 83018 psi maximum, -90242 psi minimum</figcaption>
</figure>
<div class="row">
  <figure><img src="/fa25-portfolio-kyler-lin/assets/images/probe-48299.png" alt="Probe 1"><figcaption>Beam probe: -48299 psi</figcaption></figure>
  <figure><img src="/fa25-portfolio-kyler-lin/assets/images/probe-56415.png" alt="Probe 2"><figcaption>Beam probe: -56415 psi</figcaption></figure>
</div>

<table>
  <thead><tr><th>Check</th><th>Hand</th><th>FEM</th></tr></thead>
  <tbody>
    <tr><td>Deflection</td><td>1.007 in</td><td class="pass">1.0598 in</td></tr>
    <tr><td>Stress in the handle, away from the drive</td><td>53.87 ksi</td><td>48.3 to 56.4 ksi</td></tr>
    <tr><td>Peak stress at the drive corner</td><td>not modeled</td><td>83.0 ksi tension / -90.2 ksi compression</td></tr>
    <tr><td>\(X_K\)</td><td>2.01</td><td>1.92 (using the 56.4 ksi probe)</td></tr>
  </tbody>
</table>

<div class="callout">
  <b>Honest read of the results.</b> Deflection passes in FEM. The handle stress agrees with the hand calculation within about 5%, so the hand calculation remains the design basis. The 83 ksi peak is a local concentration at a sharp corner, and it is where this design would improve next: a larger fillet at the drive would lower it. Using the highest beam probe, \(X_K\) falls slightly below 2, so the next iteration would lengthen the handle slightly and thicken it a little (for example \(L = 19.5\) in and \(b = 0.34\) in) to add margin.
</div>

<h2 id="material">Cost &amp; Environmental Factors</h2>
<div class="cols">
  <div class="card"><h4>Weight</h4><p>0.79 lb (handle only)</p></div>
  <div class="card"><h4>Cost</h4><p>$2.38 at $3/lb</p></div>
  <div class="card"><h4>Recyclable</h4><p>Yes</p></div>
  <div class="card"><h4>Corrosion (fresh water)</h4><p>Excellent</p></div>
  <div class="card"><h4>Machinability</h4><p>Machining speed of 40 sfm (Granta)</p></div>
</div>

<h2 id="reflection">Reflection</h2>
<div class="cols">
  <div class="card">
    <h4>What else would a real product need?</h4>
    <p><b>Environmental:</b> a long-lived design that is not thrown away. <b>Economic:</b> manufacturing cost in time and money, tooling, calibration per wrench, and pricing against competitors. <b>Safety:</b> easily legible scaling, an adequate safety factor, and wear that shows before the wrench is unsafe. <b>Aesthetic:</b> grip comfort, balance, a durable finish and a quality feel.</p>
  </div>
  <div class="card">
    <h4>What I would need to learn</h4>
    <p>Accuracy standards and calibration methods for torque tools, tolerance stack-ups, and machining methods, since they drive manufacturing cost.</p>
  </div>
  <div class="card">
    <h4>How I would learn it</h4>
    <p>Read handbooks, ask experienced engineers, and disassemble existing wrenches to see how they are built.</p>
  </div>
  <div class="card">
    <h4>Why lifelong learning matters</h4>
    <p>Technology, materials, software and standards keep changing, and most projects involve something new. I plan to keep learning through hands-on project team and personal projects, and by following changing standards online.</p>
  </div>
</div>

<h2>Appendix: MATLAB Script</h2>
<details>
<summary>Show the design script</summary>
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
</details>

</div>
