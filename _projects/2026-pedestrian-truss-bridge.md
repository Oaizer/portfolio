---
layout: project
title: Pedestrian Truss Bridge
description: A 12 m pedestrian bridge concept for ENGRD 2020.
permalink: /projects/pedestrian-truss-bridge/
results:
  - value: 494.46 kg
    label: Steel framing mass
  - value: "2.52"
    label: Minimum Euler factor of safety
  - value: 6.46 mm
    label: Estimated midspan deck-centerline deflection
portfolio_url: https://ollieaizer.vercel.app
technologies:
  - Engineering statics
  - LaTeX/TikZ
image: /assets/images/pedestrian-truss-elevation.png
imagealt: Side elevation of the Pratt–Warren truss showing the 12 m span, 2 m panels, 3 m center height, and both supports.
---

<style>
  .project > .project-hero {
    aspect-ratio: auto;
    object-fit: contain;
  }
  .project > .project-results {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 0.5rem 1.5rem;
    list-style: none;
    padding-left: 0;
    margin: 0 0 0.75rem;
  }
  .project-results strong {
    display: block;
    font-size: 1.4rem;
    font-variant-numeric: tabular-nums;
  }
  .project > .project-portfolio-note { margin-block: 0 1.25rem; }
  @media (max-width: 540px) {
    .project > .project-results { grid-template-columns: minmax(0, 1fr); }
    .project-results li {
      display: grid;
      grid-template-columns: 6.5rem minmax(0, 1fr);
      align-items: baseline;
      column-gap: 0.5rem;
    }
    .project-results strong { font-size: 1.15rem; }
  }
  .bridge-section {
    border-top: 1px solid currentColor;
    border-top-color: color-mix(in srgb, currentColor 20%, transparent);
    margin-block: 0.5rem;
    scroll-margin-top: 5rem;
  }
  .bridge-section > summary {
    display: list-item;
    padding: 0.8rem 0;
    cursor: pointer;
    line-height: 1.5;
  }
  .bridge-section > summary h2 {
    display: inline;
    margin: 0;
    vertical-align: baseline;
  }
  .bridge-section :is(h3, h4)[id] { scroll-margin-top: 5rem; }
</style>

<details id="design-objective" class="bridge-section" markdown="1">
<summary><h2>Design objective</h2></summary>

Design a lightweight pedestrian bridge across a narrow gorge in Ithaca. The bridge spans 12 m, is 2.0 m wide, and is designed for a total pedestrian load of 30 kN shared equally by two longitudinal trusses.

I wanted the bridge to balance visual appeal with structural strength. The raised center gives it a distinct silhouette, while the triangular bracing helps transfer loads from the deck to the supports.

</details>

<details id="selected-concept" class="bridge-section" markdown="1">
<summary><h2>Selected concept</h2></summary>

The raised-center truss combines Pratt-style outer panels with Warren-style diagonals through the middle. The deck is divided into six 2.0 m panels. The truss rises from 2.0 m at the outer posts to 3.0 m over the center, with a pin at one end and a roller at the other.

</details>

<details id="free-body-diagram" class="bridge-section" markdown="1">
<summary><h2>Free-body diagram</h2></summary>

![Pratt–Warren side truss with seven downward deck-joint loads, two upward support reactions, and zero horizontal reaction at the pin.]({{ '/assets/images/pedestrian-truss-loads.png' | relative_url }})

I treated the $30\,\mathrm{kN}$ pedestrian load as uniform over the $12\,\mathrm{m}$ span and shared equally by the two side trusses.

<div class="bridge-equations">$$
w_{\mathrm{side}} = \frac{30\,\mathrm{kN}}{2 \times 12\,\mathrm{m}} = 1.25\,\mathrm{kN/m}.
$$</div>

Each end joint carries half of its adjacent $2\,\mathrm{m}$ panel. Each interior joint carries half of each of its two adjacent panels.

<div class="bridge-equations">$$\begin{aligned}
P_{\mathrm{end}} &= (1.25\,\mathrm{kN/m})(1\,\mathrm{m}) = 1.25\,\mathrm{kN},\\
P_{\mathrm{interior}} &= (1.25\,\mathrm{kN/m})(2\,\mathrm{m}) = 2.50\,\mathrm{kN}.
\end{aligned}$$</div>

The two end loads and five interior loads add to $15.00\,\mathrm{kN}$ downward per truss. The pin and roller each supply **7.50 kN upward**, and the pin's horizontal reaction is zero. The [combined-load check](#verification-with-self-weight) includes the framing weight.

</details>

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.19.1/dist/katex-swap.min.css" integrity="sha384-/YlNbK67U4WeyjZpwGJd2C4H3Lm8gq0m47PFlrmuKj9TDQzW6HbfSbWI6gpHx2ol" crossorigin="anonymous">
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.19.1/dist/katex.min.js" integrity="sha384-a1WQdjRj162i159OYq041X6I4K8NenkrI09LlPmiHg0YOb7CR+wJOraXwK9abpnE" crossorigin="anonymous"></script>
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.19.1/dist/contrib/auto-render.min.js" integrity="sha384-bjyGPfbij8/NDKJhSGZNP/khQVgtHUE5exjm4Ydllo42FwIgYsdLO2lXGmRBf5Mz" crossorigin="anonymous"
  onload="renderMathInElement(document.querySelector('.project'), {delimiters: [{left: '$$', right: '$$', display: true}, {left: '$', right: '$', display: false}]});"></script>

<section class="bridge-analysis" markdown="1">

<details id="member-force-analysis" class="bridge-section" markdown="1">
<summary><h2>Member-force analysis</h2></summary>

I used the method of joints to find all 19 axial member forces for one side truss under pedestrian loading.

![Full truss elevation labeled B0 through B6 along the deck and T1 through T4 along the top chord. Solid dots identify the five joints solved, gray rings identify the reflected joints, and an orange ring marks the midspan check at B3.]({{ '/assets/images/bridge-members/joint-map.png' | relative_url }})

The blue arrows in the joint diagrams show assumed tension directions toward the labeled neighboring joints. Orange arrows show external loads. Positive axial force $N$ means tension and negative means compression. For an inclined member of length $L$, its force components are $N(\Delta x/L)$ and $N(\Delta y/L)$. The coordinate changes $\Delta x$ and $\Delta y$ are measured from the joint being solved toward the neighboring joint. All forces in the equations are in kN.

### Joint coordinates and in-plane rigidity

For one side truss, I set the origin at the pin at $B_0$. The $x$ axis runs along the span toward the roller, and $y$ is measured upward from the deck joints.

| Joint | $x$ (m) | $y$ (m) |
|---|---:|---:|
| $B_0$ | $0$ | $0$ |
| $B_1$ | $2$ | $0$ |
| $B_2$ | $4$ | $0$ |
| $B_3$ | $6$ | $0$ |
| $B_4$ | $8$ | $0$ |
| $B_5$ | $10$ | $0$ |
| $B_6$ | $12$ | $0$ |
| $T_1$ | $2$ | $2$ |
| $T_2$ | $5$ | $3$ |
| $T_3$ | $7$ | $3$ |
| $T_4$ | $10$ | $2$ |

I calculated each member length from $L=\sqrt{(\Delta x)^2+(\Delta y)^2}$. From $T_1$ toward $T_2$, for example, the coordinate differences are $3\,\mathrm{m}$ and $1\,\mathrm{m}$. The length is $\sqrt{10}\,\mathrm{m}$, and the horizontal and vertical direction factors are $3/\sqrt{10}$ and $1/\sqrt{10}$.

The side truss is a chain of triangles that share full edges. In the pin-jointed model, a triangle's three side lengths fix its shape. Starting with $B_0B_1T_1$, the next triangle shares $B_1T_1$ and fixes the position of $B_2$ through its two members to that edge. The same pattern continues along the span, so the truss cannot fold in its own plane without changing a member length. The pin provides two reaction components, and the roller provides one vertical reaction. Together they restrain rigid-body translation and rotation in the plane.

Each joint supplies one horizontal and one vertical equilibrium equation. With $19$ member forces, $3$ reaction components, and $11$ joints, the count is $19+3=2(11)=22$. Together with the triangulated geometry and the support restraints, this makes the side truss statically determinate in its plane.

### Worked joints

<style>
  .bridge-analysis,
  .bridge-analysis h2,
  .bridge-analysis h3,
  .bridge-analysis h4 {
    font-family: "KaTeX_Main", Georgia, serif;
    letter-spacing: normal;
  }
  .bridge-analysis {
    font-size: 1.0625rem;
    line-height: 1.6;
  }
  .bridge-analysis p { max-width: 72ch; }
  .bridge-analysis th,
  .bridge-analysis td { font-variant-numeric: tabular-nums; }
  .bridge-joint-step {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.75rem 1.5rem;
    margin-block: 1.5rem;
  }
  .bridge-joint-step img {
    flex: 0 1 12rem;
    width: min(100%, 12rem);
    height: auto;
    margin: 0;
  }
  .bridge-joint-step div {
    flex: 1 1 20rem;
    min-width: 0;
  }
  .bridge-joint-step h4 { margin-top: 0; }
  .bridge-equations,
  .bridge-table-wrap { overflow-x: auto; }
  .bridge-equations .katex-display {
    margin: 0.65rem 0;
  }
  .bridge-equations .katex-display > .katex { text-align: left; }
  .bridge-analysis .katex { font-size: 1.02em; }
</style>

<div class="bridge-joint-step">
  <img src="{{ '/assets/images/bridge-members/joint-b0.png' | relative_url }}" alt="Joint B0 with member arrows toward B1 and T1 and a net upward force of 6.25 kN.">
  <div>
    <h4>1. $B_0$ at the left pin</h4>
    <p>The 7.50 kN reaction and the 1.25 kN deck load give 6.25 kN upward. The end post rises 2 m over a 2 m run, so its horizontal and vertical direction factors are both 1/√2.</p>
    <div class="bridge-equations">$$\begin{aligned}
      \sum F_x &= N_{B_0B_1} + \frac{N_{B_0T_1}}{\sqrt{2}} = 0 \\
      \sum F_y &= 6.25 + \frac{N_{B_0T_1}}{\sqrt{2}} = 0
    \end{aligned}$$</div>
    <p><strong>Result.</strong> $N_{B_0T_1}=-6.25\sqrt{2}\approx-8.84\,\mathrm{kN}$ and $N_{B_0B_1}=+6.25\,\mathrm{kN}$.</p>
  </div>
</div>

<div class="bridge-joint-step">
  <img src="{{ '/assets/images/bridge-members/joint-b1.png' | relative_url }}" alt="Joint B1 with member arrows toward B0, B2, and T1 and a 2.50 kN downward load.">
  <div>
    <h4>2. $B_1$ at the first interior deck joint</h4>
    <div class="bridge-equations">$$\begin{aligned}
      \sum F_x &= -6.25 + N_{B_1B_2} = 0 \\
      \sum F_y &= -2.50 + N_{B_1T_1} = 0
    \end{aligned}$$</div>
    <p><strong>Result.</strong> $N_{B_1B_2}=+6.25\,\mathrm{kN}$ and $N_{B_1T_1}=+2.50\,\mathrm{kN}$.</p>
  </div>
</div>

<div class="bridge-joint-step">
  <img src="{{ '/assets/images/bridge-members/joint-t1.png' | relative_url }}" alt="Joint T1 with member arrows toward B0, B1, B2, and T2.">
  <div>
    <h4>3. $T_1$ above $B_1$</h4>
    <p>The known end post contributes 6.25 kN in each positive direction. The known vertical member contributes 2.50 kN downward.</p>
    <div class="bridge-equations">$$\begin{aligned}
      \sum F_x &= 6.25 + \frac{N_{B_2T_1}}{\sqrt{2}} + \frac{3N_{T_1T_2}}{\sqrt{10}} = 0 \\
      \sum F_y &= 3.75 - \frac{N_{B_2T_1}}{\sqrt{2}} + \frac{N_{T_1T_2}}{\sqrt{10}} = 0
    \end{aligned}$$</div>
    <p><strong>Result.</strong> $N_{B_2T_1}\approx+1.77\,\mathrm{kN}$ and $N_{T_1T_2}\approx-7.91\,\mathrm{kN}$.</p>
  </div>
</div>

<div class="bridge-joint-step">
  <img src="{{ '/assets/images/bridge-members/joint-b2.png' | relative_url }}" alt="Joint B2 with member arrows toward B1, B3, T1, and T2 and a 2.50 kN downward load.">
  <div>
    <h4>4. $B_2$ at the second interior deck joint</h4>
    <div class="bridge-equations">$$\begin{aligned}
      \sum F_x &= -7.50 + N_{B_2B_3} + \frac{N_{B_2T_2}}{\sqrt{10}} = 0 \\
      \sum F_y &= -1.25 + \frac{3N_{B_2T_2}}{\sqrt{10}} = 0
    \end{aligned}$$</div>
    <p><strong>Result.</strong> $N_{B_2T_2}=\frac{5\sqrt{10}}{12}\approx+1.32\,\mathrm{kN}$ and $N_{B_2B_3}=\frac{85}{12}\approx+7.08\,\mathrm{kN}$.</p>
  </div>
</div>

<div class="bridge-joint-step">
  <img src="{{ '/assets/images/bridge-members/joint-t2.png' | relative_url }}" alt="Joint T2 with member arrows toward T1, T3, B2, and B3.">
  <div>
    <h4>5. $T_2$ at the left edge of the raised center</h4>
    <div class="bridge-equations">$$\begin{aligned}
      \sum F_x &= \frac{85}{12} + N_{T_2T_3} + \frac{N_{B_3T_2}}{\sqrt{10}} = 0 \\
      \sum F_y &= 1.25 - \frac{3N_{B_3T_2}}{\sqrt{10}} = 0
    \end{aligned}$$</div>
    <p><strong>Result.</strong> $N_{B_3T_2}=\frac{5\sqrt{10}}{12}\approx+1.32\,\mathrm{kN}$ and $N_{T_2T_3}=-7.50\,\mathrm{kN}$.</p>
  </div>
</div>

<div class="bridge-joint-step">
  <img src="{{ '/assets/images/bridge-members/joint-b3.png' | relative_url }}" alt="Midspan joint B3 with member arrows toward B2, B4, T2, and T3 and a 2.50 kN downward load.">
  <div>
    <h4>Midspan check at $B_3$</h4>
    <p>The mirrored pairs are $B_0$ and $B_6$, $B_1$ and $B_5$, $B_2$ and $B_4$, $T_1$ and $T_4$, and $T_2$ and $T_3$. Mirrored members carry equal axial forces.</p>
    <div class="bridge-equations">$$\begin{aligned}
      \sum F_x &= -N_{B_2B_3} + N_{B_3B_4} \\
      &\quad + \frac{N_{B_3T_3}-N_{B_3T_2}}{\sqrt{10}} = 0 \\
      \sum F_y &= -2.50 + \frac{3(N_{B_3T_2}+N_{B_3T_3})}{\sqrt{10}} = 0
    \end{aligned}$$</div>
    <p>The horizontal components cancel in mirrored pairs. The two diagonals each contribute 1.25 kN upward, balancing the 2.50 kN deck load.</p>
  </div>
</div>

### Complete member-force table

| Member | Length (m) | Force (kN) | Action |
|---|---:|---:|---|
| $B_0B_1$ | 2.000 | $+6.25$ | Tension |
| $B_1B_2$ | 2.000 | $+6.25$ | Tension |
| $B_2B_3$ | 2.000 | $+7.08$ | Tension |
| $B_3B_4$ | 2.000 | $+7.08$ | Tension |
| $B_4B_5$ | 2.000 | $+6.25$ | Tension |
| $B_5B_6$ | 2.000 | $+6.25$ | Tension |
| $B_0T_1$ | 2.828 | $-8.84$ | Compression |
| $T_1T_2$ | 3.162 | $-7.91$ | Compression |
| $T_2T_3$ | 2.000 | $-7.50$ | Compression |
| $T_3T_4$ | 3.162 | $-7.91$ | Compression |
| $T_4B_6$ | 2.828 | $-8.84$ | Compression |
| $B_1T_1$ | 2.000 | $+2.50$ | Tension |
| $B_5T_4$ | 2.000 | $+2.50$ | Tension |
| $B_2T_1$ | 2.828 | $+1.77$ | Tension |
| $B_4T_4$ | 2.828 | $+1.77$ | Tension |
| $B_2T_2$ | 3.162 | $+1.32$ | Tension |
| $B_3T_2$ | 3.162 | $+1.32$ | Tension |
| $B_3T_3$ | 3.162 | $+1.32$ | Tension |
| $B_4T_3$ | 3.162 | $+1.32$ | Tension |

The largest tension is **7.08 kN** in the bottom chord on either side of midspan. The largest compression is **8.84 kN** in the two inclined end posts.

</details>

<details id="material-selection-and-yield-check" class="bridge-section" markdown="1">
<summary><h2>Material selection and yield check</h2></summary>

I chose **ASTM A500 Grade C steel** because it is widely available as square structural tubing, has a specified yield strength of $345\,\mathrm{MPa}$, and can be welded using standard fabrication methods. For outdoor use, a protective finish such as hot-dip galvanizing would help protect the steel from corrosion. [Steel Tube Institute material data](https://steeltubeinstitute.org/resources/astm-a500/) · [FHWA corrosion guidance](https://highways.fhwa.dot.gov/sites/fhwa.dot.gov/files/FHWA-HRT-24-127.pdf#page=4)

I used the largest tensile and compressive forces from the pedestrian load case to find the minimum gross area for a **factor of safety of 2.0 against yielding**.

<div class="bridge-equations">$$\begin{aligned}
  \lvert\sigma\rvert &= \frac{\lvert N\rvert}{A}, \\
  \mathrm{FoS}_{\mathrm{yield}} &= \frac{F_y}{\lvert\sigma\rvert}
    = \frac{F_y A}{\lvert N\rvert}, \\
  A_{\min} &= \frac{2\lvert N\rvert}{F_y}.
\end{aligned}$$</div>

| Load case | Governing members | Force magnitude (kN) | Minimum area (mm²) |
|---|---|---:|---:|
| Tension | $B_2B_3$ and $B_3B_4$ | 7.08 | 41.06 |
| Compression | $B_0T_1$ and $T_4B_6$ | 8.84 | 51.24 |

</details>

<details id="buckling-check" class="bridge-section" markdown="1">
<summary><h2>Buckling check</h2></summary>

I modeled the truss members as pin-ended, with $K=1.0$. For this check I assumed lateral restraint at both ends of each compression member, so the unbraced length is the distance between its joints.

The sloping top-chord members $T_1T_2$ and $T_3T_4$ govern. Each carries **7.91 kN in compression** over a **3.162 m** unbraced length. The required capacity for a factor of safety of 2.0 is **15.81 kN**, calculated from the unrounded force.

The smallest-area passing square tube I found was **2 × 2 × 0.065 in. ASTM A500 HSS**. Its gross area is **297 mm²**, and its second moment of area is $I=117{,}793\,\mathrm{mm^4}$. I used $E=200\,\mathrm{GPa}$ to calculate the Euler critical load and factor of safety.

<div class="bridge-equations">$$\begin{aligned}
  P_{\mathrm{cr}} &= \frac{\pi^2EI}{(KL)^2} = 23.25\,\mathrm{kN}, \\
  \mathrm{FoS}_{\mathrm{buckling}} &=
    \frac{P_{\mathrm{cr}}}{\lvert N\rvert} = \frac{23.25}{7.91} \approx 2.94.
\end{aligned}$$</div>

The trial tube meets the **2.0 factor of safety** under pedestrian load. The [combined-load check](#updated-euler-buckling-check) includes the weight of the crossbeams and bracing.

</details>

<details id="lateral-bracing" class="bridge-section" markdown="1">
<summary><h2>Lateral bracing</h2></summary>

![Dimensioned deck and upper bracing plans showing the X-braces and joint labels. The transverse end-frame drawing labels the upper tie, side-truss post, deck crossbeam, walkway opening, and four moment connections.]({{ '/assets/images/bridge-bracing-plans.png' | relative_url }})

The two side trusses are $2.0\,\mathrm{m}$ apart. Crossbeams connect them at every deck joint, with X-braces beneath the walking surface. Transverse ties and X-braces connect the upper chords. In each plan, the diagonals turn the bays into triangles so sideways movement requires the braces to stretch or shorten.

At the upper level, the braces carry lateral forces toward the transverse end frames at $x=2\,\mathrm{m}$ and $x=10\,\mathrm{m}$. The side-truss verticals, deck crossbeam, and upper tie at each of those stations form a frame with moment-resisting corners. This leaves the pedestrian opening clear. The frame transfers load to the braced deck and then to bearings that restrain transverse movement. The roller end can still move along the span.

The upper bracing is placed at the chord joints to provide the lateral restraint assumed in the Euler check. That check uses the distance between adjacent joints as the unbraced length.

</details>

<details id="structural-mass-calculation" class="bridge-section" markdown="1">
<summary><h2>Structural mass calculation</h2></summary>

I multiplied each member group's combined length by its catalog mass per meter. The side trusses, transverse upper ties, and X-braces use **2 × 2 × 0.065 in.** square HSS. The deck crossbeams use **3 × 3 × 1/8 in.** square HSS. Both are ASTM A500 Grade C steel. [Atlas Tube section properties](https://www.atlastube.com/wp-content/uploads/2018/04/A500-Square-Current.pdf)

### Catalog-to-SI conversions

I used $1\,\mathrm{lb}=0.45359237\,\mathrm{kg}$, $1\,\mathrm{ft}=0.3048\,\mathrm{m}$, and $1\,\mathrm{in}=25.4\,\mathrm{mm}$.

<div class="bridge-equations">$$\begin{aligned}
\mu &= \frac{(1.67)(0.45359237)}{0.3048}
    \approx 2.485\,\mathrm{kg/m},\\
\mu_b &= \frac{(4.75)(0.45359237)}{0.3048}
    \approx 7.069\,\mathrm{kg/m},\\
A &= 0.46(25.4)^2 \approx 296.77\,\mathrm{mm^2},\\
I &= 0.283(25.4)^4 \approx 117{,}793\,\mathrm{mm^4},\\
I_b &= 1.78(25.4)^4 \approx 740{,}892\,\mathrm{mm^4},\\
S_b &= 1.19(25.4)^3 \approx 19{,}501\,\mathrm{mm^3}.
\end{aligned}$$</div>

Here $\mu$, $A$, and $I$ are for the smaller tube. $\mu_b$, $I_b$, and $S_b$ are for the deck crossbeam.

### Member-length subtotal

| Members on one side | Count | Length subtotal (m) |
|---|---:|---:|
| Lower chord | $6$ | $6(2)$ |
| Upper chord | $3$ | $2+2\sqrt{10}$ |
| Verticals | $2$ | $2(2)$ |
| Inclined end posts | $2$ | $2\sqrt{8}$ |
| Interior diagonals | $6$ | $2\sqrt{8}+4\sqrt{10}$ |

<div class="bridge-equations">$$\begin{aligned}
L_{\mathrm{one\ side}} &= (18+4\sqrt{8}+6\sqrt{10})\,\mathrm{m}\\
                       &\approx 48.287\,\mathrm{m},\\
L_{\mathrm{both\ sides}} &= 2L_{\mathrm{one\ side}}
                          \approx 96.575\,\mathrm{m}.
\end{aligned}$$</div>

There are seven $2\,\mathrm{m}$ deck crossbeams and four $2\,\mathrm{m}$ upper ties. The six deck bays and the center upper bay each have two diagonals of length $\sqrt{2^2+2^2}=\sqrt{8}\,\mathrm{m}$. Each of the two outer upper bays has two diagonals of length $\sqrt{3^2+2^2+1^2}=\sqrt{14}\,\mathrm{m}$ because the upper chord changes height by $1\,\mathrm{m}$.

| Members | Total length (m) | Mass per meter (kg/m) | Mass (kg) |
|---|---:|---:|---:|
| Side-truss members | $96.575$ | $2.485$ | $240.01$ |
| Deck crossbeams | $14.000$ | $7.069$ | $98.96$ |
| Deck X-braces | $33.941$ | $2.485$ | $84.35$ |
| Top transverse ties | $8.000$ | $2.485$ | $19.88$ |
| Top X-braces | $20.623$ | $2.485$ | $51.25$ |

<div class="bridge-equations">$$\begin{aligned}
m_{\mathrm{steel}} &= \sum_i \mu_i L_i = 494.46\,\mathrm{kg},\\
W_{\mathrm{steel}} &= m_{\mathrm{steel}}g = 4.851\,\mathrm{kN}.
\end{aligned}$$</div>

The total covers the steel framing on both sides, including the crossbeams and braces. Decking, railings, and connections would add weight.

</details>


<details id="vertical-deflection" class="bridge-section" markdown="1">
<summary><h2>Vertical deflection</h2></summary>

I used the **unit-load method** to find how far the deck moves under the pedestrian load. The member-force analysis gives the real axial force $N_i$ in each member. A second set of forces comes from a virtual load placed at the joint where I want the displacement.

### Virtual load at midspan

For the virtual case I applied a single $1.00\,\mathrm{kN}$ downward load at $B_3$. Taking moments about $B_0$ gives the roller reaction. Vertical equilibrium gives the pin reaction.

![Virtual load diagram showing 1.00 kN downward at B3 and 0.50 kN upward at each support, 6.0 m from midspan.]({{ '/assets/images/bridge-unit-load.png' | relative_url }})

<div class="bridge-equations">$$\begin{aligned}
  R^{(v)}_{6y}(12)-1.00(6)&=0,\\
  R^{(v)}_{6y}&=0.50\,\mathrm{kN},\\
  R^{(v)}_{0y}&=1.00-0.50=0.50\,\mathrm{kN}.
\end{aligned}$$</div>

I solved the same joint equilibrium equations as before, this time using the virtual load and its reactions. I divided each virtual member force by the applied $1.00\,\mathrm{kN}$ to get the dimensionless value $n_i$. Tension is positive and compression is negative in both load cases.

### Worked member contribution

At $B_0$, vertical equilibrium gives $n_{B_0T_1}=-0.50\sqrt{2}$. The vertical member $B_1T_1$ carries zero virtual force because $B_1$ has no vertical load in this case. At $T_1$, the inclined end post therefore contributes $+0.50$ to both force-component equations.

<div class="bridge-equations">$$\begin{aligned}
  0.50 + \frac{n_{B_2T_1}}{\sqrt{2}}
       + \frac{3n_{T_1T_2}}{\sqrt{10}} &=0,\\
  0.50 - \frac{n_{B_2T_1}}{\sqrt{2}}
       + \frac{n_{T_1T_2}}{\sqrt{10}} &=0,\\
  n_{T_1T_2} &= -\frac{\sqrt{10}}{4}\approx -0.79057.
\end{aligned}$$</div>

Under the real load, a member changes length by $N_iL_i/(EA)$. I multiplied that change by $n_i$ and added the contributions to find the displacement in the direction of the virtual load. For the trial tube I used $E=200{,}000\,\mathrm{N/mm^2}$ and $A=296.77\,\mathrm{mm^2}$.

<div class="bridge-equations">$$\begin{aligned}
  \delta_{B_3}&=\sum_i\frac{N_i n_i L_i}{EA},\\
  \delta_{B_3}^{(T_1T_2)}
    &=\frac{(-7905.7)(-0.79057)(3162.28)}
            {(200{,}000)(296.77)}\\
    &\approx 0.3330\,\mathrm{mm}.
\end{aligned}$$</div>

### Midspan sum

The table shows all 19 members. Two members listed together have the same $L_i$, $N_i$, and $n_i$, and the contribution includes both. Lengths and real forces are displayed in meters and kN. I used mm and N in the calculation and summed the unrounded contributions.

| Members | $L_i$ (m) | $N_i$ (kN) | $n_i$ | Contribution (mm) |
|---|---:|---:|---:|---:|
| $B_0B_1$, $B_5B_6$ | $2.000$ | $6.2500$ | $0.50000$ | $0.2106$ |
| $B_1B_2$, $B_4B_5$ | $2.000$ | $6.2500$ | $0.50000$ | $0.2106$ |
| $B_2B_3$, $B_3B_4$ | $2.000$ | $7.0833$ | $0.83333$ | $0.3978$ |
| $B_0T_1$, $T_4B_6$ | $2.828$ | $-8.8388$ | $-0.70711$ | $0.5957$ |
| $T_1T_2$, $T_3T_4$ | $3.162$ | $-7.9057$ | $-0.79057$ | $0.6660$ |
| $T_2T_3$ | $2.000$ | $-7.5000$ | $-1.00000$ | $0.2527$ |
| $B_1T_1$, $B_5T_4$ | $2.000$ | $2.5000$ | $0.00000$ | $0.0000$ |
| $B_2T_1$, $B_4T_4$ | $2.828$ | $1.7678$ | $0.35355$ | $0.0596$ |
| $B_2T_2$, $B_4T_3$ | $3.162$ | $1.3176$ | $-0.26352$ | $-0.0370$ |
| $B_3T_2$, $B_3T_3$ | $3.162$ | $1.3176$ | $0.52705$ | $0.0740$ |
| **Midspan deflection** | | | | **$2.4299$** |

### Maximum deck deflection

I repeated the calculation with the virtual load at $B_1$ and $B_2$. For a load at distance $x$ from the pin on the $12\,\mathrm{m}$ span, the normalized pin and roller reactions are $(12-x)/12$ and $x/12$, respectively. Symmetry gives the results at $B_5$ and $B_4$.

| Joint | Downward deflection (mm) |
|---|---:|
| $B_0$, $B_6$ | $0.00$ |
| $B_1$, $B_5$ | $1.67$ |
| $B_2$, $B_4$ | $2.27$ |
| $B_3$ | **$2.43$** |

Midspan governs at **$2.43\,\mathrm{mm}$ downward**, below the **$25\,\mathrm{mm}$ limit** for the pedestrian load case. The [combined-load check](#updated-vertical-deflection) adds the framing weight and local bending of the floor beam.

</details>

<details id="verification-with-self-weight" class="bridge-section" markdown="1">
<summary><h2>Verification with member self-weight</h2></summary>

I added the steel framing weight to the pedestrian loads and resolved the side-truss forces. The loads and framing are symmetric across the width, so one side truss carries half the total.

### Joint loads and support reactions

For each joint I assigned half the mass of every member that ends there. For example, $B_0$ receives half the mass of $B_0B_1$, the inclined end post, one crossbeam, and one deck diagonal. Let $\mu=2.485\,\mathrm{kg/m}$ for the smaller tube and $\mu_b=7.069\,\mathrm{kg/m}$ for the crossbeam. The lengths in this calculation are in meters.

<div class="bridge-equations">$$\begin{aligned}
m_j &= \tfrac12\sum_{i\ \mathrm{at}\ j}\mu_iL_i, \qquad W_j = m_jg,\\
m_{B_0} &= \tfrac{\mu}{2}(2+\sqrt8)+\tfrac{\mu_b}{2}(2)
               +\tfrac{\mu}{2}\sqrt8\\
        &= 16.583\,\mathrm{kg}, \qquad W_{B_0}=0.16268\,\mathrm{kN}.
\end{aligned}$$</div>

<div class="bridge-table-wrap" markdown="1">

| Joint on one side | Side-truss mass (kg) | Added mass (kg) | Weight (kN) | Pedestrians (kN) | Total down (kN) |
|---|---:|---:|---:|---:|---:|
| $B_0,\;B_6$ | $6.000$ | $10.583$ | $0.16268$ | $1.25000$ | $1.41268$ |
| $B_1,\;B_5$ | $7.456$ | $14.098$ | $0.21144$ | $2.50000$ | $2.71144$ |
| $B_2,\;B_4$ | $12.415$ | $14.098$ | $0.26009$ | $2.50000$ | $2.76009$ |
| $B_3$ | $12.829$ | $14.098$ | $0.26416$ | $2.50000$ | $2.76416$ |
| $T_1,\;T_4$ | $13.444$ | $7.135$ | $0.20188$ | $0.00000$ | $0.20188$ |
| $T_2,\;T_3$ | $14.274$ | $10.649$ | $0.24450$ | $0.00000$ | $0.24450$ |

</div>

One side truss carries $15.00000+2.42533=17.42533\,\mathrm{kN}$. The resultant acts at midspan. Taking moments about the pin and summing vertical forces gives the reactions.

<div class="bridge-equations">$$\begin{aligned}
R_{B_6,y}(12)&=(17.42533)(6),\\
R_{B_0,y}&=R_{B_6,y}=8.71267\,\mathrm{kN},\qquad R_{B_0,x}=0.
\end{aligned}$$</div>

### Updated member forces and yielding

I used the same method of joints as in the pedestrian-only analysis, with $P_j$ now equal to the total downward load in the table. At each joint I used $\sum_i N_i\Delta x_i/L_i + R_x=0$ and $\sum_i N_i\Delta y_i/L_i + R_y-P_j=0$. At $B_0$, for example, the two member forces are

<div class="bridge-equations">$$\begin{aligned}
0 &= 8.71267-1.41268+N_{B_0T_1}\frac{2}{\sqrt8},\\
N_{B_0T_1}&=-10.3237\,\mathrm{kN},\\
N_{B_0B_1}&=-N_{B_0T_1}\frac{2}{\sqrt8}=7.3000\,\mathrm{kN}.
\end{aligned}$$</div>

Positive $N_i$ indicates tension. Each listed force and stress is for one member. The last column sums the midspan deflection contributions of all members in the row.

<div class="bridge-table-wrap" markdown="1">

| Members | $L_i$ (m) | $N_i$ (kN) | $\sigma_i$ (MPa) | $n_i$ | Contribution (mm) |
|---|---:|---:|---:|---:|---:|
| $B_0B_1,\;B_5B_6$ | $2.000$ | $7.3000$ | $24.60$ | $0.50000$ | $0.24598$ |
| $B_1B_2,\;B_4B_5$ | $2.000$ | $7.3000$ | $24.60$ | $0.50000$ | $0.24598$ |
| $B_2B_3,\;B_3B_4$ | $2.000$ | $8.3333$ | $28.08$ | $0.83333$ | $0.46799$ |
| $B_0T_1,\;T_4B_6$ | $2.828$ | $-10.3237$ | $-34.79$ | $-0.70711$ | $0.69573$ |
| $T_1T_2,\;T_3T_4$ | $3.162$ | $-9.2391$ | $-31.13$ | $-0.79057$ | $0.77830$ |
| $T_2T_3$ | $2.000$ | $-8.7940$ | $-29.63$ | $-1.00000$ | $0.29632$ |
| $B_1T_1,\;B_5T_4$ | $2.000$ | $2.7114$ | $9.14$ | $0.00000$ | $0.00000$ |
| $B_2T_1,\;B_4T_4$ | $2.828$ | $2.0718$ | $6.98$ | $0.35355$ | $0.06981$ |
| $B_2T_2,\;B_4T_3$ | $3.162$ | $1.3651$ | $4.60$ | $-0.26352$ | $-0.03833$ |
| $B_3T_2,\;B_3T_3$ | $3.162$ | $1.4568$ | $4.91$ | $0.52705$ | $0.08182$ |

</div>

With $A=296.77\,\mathrm{mm^2}$, the maximum tensile stress is $28.08\,\mathrm{MPa}$ in $B_2B_3$ and $B_3B_4$. The maximum compressive stress magnitude is $34.79\,\mathrm{MPa}$ in the inclined end posts. Using $A_{\min}=2\lvert N\rvert/F_y$ gives a required area of $48.31\,\mathrm{mm^2}$ in tension and $59.85\,\mathrm{mm^2}$ in compression. The selected side-truss section has a minimum yield factor of safety of $345/34.79=9.92$.

### Updated Euler buckling check

I used pin-ended members with $K=1.0$ and assumed the brace points provide lateral restraint. For $T_1T_2$, the joint coordinates give $L=\sqrt{3^2+1^2}\,\mathrm{m}=3162.28\,\mathrm{mm}$. The combined-load compression force is $9239.1\,\mathrm{N}$. I used $E=200\,\mathrm{GPa}=200{,}000\,\mathrm{N/mm^2}$ and the converted catalog value of $I$.

<div class="bridge-equations">$$\begin{aligned}
P_{\mathrm{cr}} &= \frac{\pi^2EI}{(KL)^2}\\
 &= \frac{\pi^2(200{,}000\,\mathrm{N/mm^2})(117{,}793\,\mathrm{mm^4})}
          {[(1.0)(3162.28\,\mathrm{mm})]^2}\\
 &\approx 23{,}252\,\mathrm{N}=23.25\,\mathrm{kN},\\
\mathrm{FoS}_{\mathrm{Euler}} &= \frac{23{,}252\,\mathrm{N}}{9239.1\,\mathrm{N}}
 \approx 2.52.
\end{aligned}$$</div>

The reflected member $T_3T_4$ has the same length and force, so it has the same factor of safety.

| Compression members | $\lvert N_i\rvert$ (kN) | $P_{\mathrm{cr}}$ (kN) | Euler factor of safety |
|---|---:|---:|---:|
| $B_0T_1,\;T_4B_6$ | $10.3237$ | $29.06$ | $2.82$ |
| $T_1T_2,\;T_3T_4$ | $9.2391$ | $23.25$ | $2.52$ |
| $T_2T_3$ | $8.7940$ | $58.13$ | $6.61$ |

### Updated vertical deflection

For the side truss, the normalized unit-load forces $n_i$ are the same as in the pedestrian-only calculation because the truss geometry and supports are the same. I used the updated $N_i$ in $\delta_{B_3}=\sum_i N_i n_i L_i/(EA)$. For the two sloping chord members, both $N_i$ and $n_i$ are negative, so their contribution is downward.

<div class="bridge-equations">$$\begin{aligned}
\delta_{\mathrm{pair}} &=
\frac{2(-9239.1)(-0.79057)(3162.28)}{(200{,}000)(296.77)}
=0.77830\,\mathrm{mm},\\
\delta_{B_3} &= 2.844\,\mathrm{mm}\ \text{downward}.
\end{aligned}$$</div>

Moving the unit load to the other deck joints gives $1.938\,\mathrm{mm}$ at $B_1$ and $B_5$, $2.646\,\mathrm{mm}$ at $B_2$ and $B_4$, and zero at the supports. The midspan side-truss joint moves the most.

To estimate deflection on the centerline of the walking surface, I also checked the $2.0\,\mathrm{m}$ crossbeam at $B_3$ as a simply supported beam. The interior station receives $5.0\,\mathrm{kN}$ of pedestrian load across the two sides. I spread that load uniformly over the crossbeam and added its own weight. The catalog properties of the beam are $I_b=740{,}892\,\mathrm{mm^4}$ and $S_b=19{,}501\,\mathrm{mm^3}$.

<div class="bridge-equations">$$\begin{aligned}
w &= \frac{5000\,\mathrm{N}}{2000\,\mathrm{mm}}
   +0.06934\,\mathrm{N/mm}\\
  &\approx 2.5693\,\mathrm{N/mm},\\
M_{\max} &= \frac{w L_b^2}{8} = 1.285\,\mathrm{kN}\cdot\mathrm{m},\\
\sigma_b &= \frac{M_{\max}}{S_b} = 65.88\,\mathrm{MPa},\\
\mathrm{FoS}_{b} &= \frac{345}{65.88} = 5.24,\\
\delta_b &= \frac{5w L_b^4}{384EI_b}=3.612\,\mathrm{mm},\\
\delta_{\mathrm{centerline}} &= 2.844+3.612=6.456\,\mathrm{mm}.
\end{aligned}$$</div>

Under pedestrian loading and steel framing self-weight, the minimum factor of safety in these gravity checks is **$2.52$** from Euler buckling, above the **$2.0$ minimum**. The maximum estimated vertical deflection is **$6.46\,\mathrm{mm}$** at the deck centerline, below the **$25\,\mathrm{mm}$ limit**.

</details>


<details id="design-comparison" class="bridge-section" markdown="1">
<summary><h2>Design comparison</h2></summary>

I compared the Pratt and Pratt–Warren with the same $12\,\mathrm{m}$ span, $2.0\,\mathrm{m}$ width, steel sections, and pedestrian loads. Both have the same crossbeams and deck X-bracing. Each has ties at its upper joints and X-braces in all upper bays. I included each layout's own steel framing weight in its force and deflection checks.

| Measure | Pratt | Pratt–Warren | Requirement |
|---|---:|---:|---:|
| Steel framing mass (kg) | $521.42$ | $494.46$ | |
| Minimum Euler factor of safety | $2.41$ | $2.52$ | $\geq 2.0$ |
| Midspan deck centerline deflection (mm) | $7.06$ | $6.46$ | $\leq 25$ |

I chose the Pratt–Warren because it uses about $27\,\mathrm{kg}$ less steel framing and has $0.60\,\mathrm{mm}$ less calculated vertical deflection at the deck centerline. [Pratt–Warren calculations](#verification-with-self-weight)

<details class="pratt-calculations" markdown="1">
<summary>Show the Pratt calculations</summary>

![Pratt truss elevation with a 12.0 m span, six 2.0 m panels, and a 2.5 m height. Bottom joints B0 through B6 and top joints T1 through T5 are labeled, with a pin at B0 and a roller at B6.]({{ '/assets/images/pratt-calculation-elevation.png' | relative_url }})

#### Pratt mass

Each side truss has $12\,\mathrm{m}$ of lower chord, $8\,\mathrm{m}$ of upper chord, five $2.5\,\mathrm{m}$ verticals, and six inclined members of length $\sqrt{2^2+2.5^2}=\sqrt{10.25}\,\mathrm{m}$. Across the width, the deck framing uses the same seven crossbeams and twelve X-brace diagonals as the Pratt–Warren. At the upper level the Pratt has five transverse ties and eight diagonals across four bays, all at the same elevation.

<div class="bridge-equations">$$\begin{aligned}
L_{\mathrm{sides}} &= 2(12+8+5(2.5)+6\sqrt{10.25})
   =103.419\,\mathrm{m},\\
L_{\mathrm{ties}} &= 5(2)=10.000\,\mathrm{m},\\
L_{\mathrm{X,upper}} &= 8\sqrt8=22.627\,\mathrm{m},\\
m_{\mathrm{steel}} &= \mu(103.419+12\sqrt8+10+8\sqrt8)+\mu_b(14)\\
    &=521.42\,\mathrm{kg}.
\end{aligned}$$</div>

#### Pratt reactions, member forces, and Euler buckling

I split each member's mass between its two joints as in the Pratt–Warren check. The Pratt framing adds $2.55757\,\mathrm{kN}$ per side. With $15.00000\,\mathrm{kN}$ of pedestrian load per side and a symmetric load pattern, both vertical reactions are $8.77879\,\mathrm{kN}$. The longitudinal horizontal reaction is zero.

<div class="bridge-table-wrap" markdown="1">

| Joint on one side | Side-truss mass (kg) | Added mass (kg) | Weight (kN) | Pedestrians (kN) | Total down (kN) |
|---|---:|---:|---:|---:|---:|
| $B_0,\;B_6$ | $6.464$ | $10.583$ | $0.16723$ | $1.25000$ | $1.41723$ |
| $B_1,\;B_5$ | $8.077$ | $14.098$ | $0.21754$ | $2.50000$ | $2.71754$ |
| $B_2,\;B_4$ | $12.055$ | $14.098$ | $0.25656$ | $2.50000$ | $2.75656$ |
| $B_3$ | $16.034$ | $14.098$ | $0.29559$ | $2.50000$ | $2.79559$ |
| $T_1,\;T_5$ | $13.548$ | $6.000$ | $0.19177$ | $0.00000$ | $0.19177$ |
| $T_2,\;T_4$ | $12.055$ | $9.515$ | $0.21160$ | $0.00000$ | $0.21160$ |
| $T_3$ | $8.077$ | $9.515$ | $0.17257$ | $0.00000$ | $0.17257$ |

</div>

At $B_0$, the vertical component of the end-post force balances the net upward load. The joint equations give

<div class="bridge-equations">$$\begin{aligned}
N_{B_0T_1} &= -(8.77879-1.41723)\frac{\sqrt{10.25}}{2.5}
               =-9.4274\,\mathrm{kN},\\
N_{B_0B_1} &= -N_{B_0T_1}\frac{2}{\sqrt{10.25}}
               =5.8892\,\mathrm{kN}.
\end{aligned}$$</div>

I solved the remaining joints using the same force-component equations. For the end posts, the pin-ended Euler load is $\pi^2(200{,}000)(117{,}793)/(3201.56)^2=22.68\,\mathrm{kN}$. Dividing by the compression force gives the governing factor of safety of $2.41$. The maximum axial stress magnitude is $35.85\,\mathrm{MPa}$ in $T_2T_3$ and $T_3T_4$, giving a minimum side-truss yield factor of safety of $345/35.85=9.62$.

| Compression members | $\lvert N_i\rvert$ (kN) | $P_{\mathrm{cr}}$ (kN) | Euler factor of safety |
|---|---:|---:|---:|
| $B_0T_1,\;T_5B_6$ | $9.4274$ | $22.68$ | $2.41$ |
| $T_1T_2,\;T_4T_5$ | $9.4510$ | $58.13$ | $6.15$ |
| $T_2T_3,\;T_3T_4$ | $10.6383$ | $58.13$ | $5.46$ |
| $B_2T_2,\;B_4T_4$ | $1.6957$ | $37.20$ | $21.94$ |
| $B_3T_3$ | $0.1726$ | $37.20$ | $215.57$ |

#### Pratt deflection

A downward virtual load at $B_3$ gives a normalized upward reaction of $0.50$ at each support. Joint equilibrium gives $n_{B_0T_1}=-0.50\sqrt{10.25}/2.5=-0.64031$. The table shows the full virtual-work sum $\sum_i N_i n_i L_i/(EA)$ with $N_i$ in N and $L_i$ in mm in the calculation. Listed forces apply to a single member, and the last column includes every member in that row.

| Members | $L_i$ (m) | $N_i$ (kN) | $n_i$ | Contribution (mm) |
|---|---:|---:|---:|---:|
| $B_0B_1,\;B_5B_6$ | $2.000$ | $5.8892$ | $0.40000$ | $0.15875$ |
| $B_1B_2,\;B_4B_5$ | $2.000$ | $5.8892$ | $0.40000$ | $0.15875$ |
| $B_2B_3,\;B_3B_4$ | $2.000$ | $9.4510$ | $0.80000$ | $0.50954$ |
| $B_0T_1,\;T_5B_6$ | $3.202$ | $-9.4274$ | $-0.64031$ | $0.65121$ |
| $T_1T_2,\;T_4T_5$ | $2.000$ | $-9.4510$ | $-0.80000$ | $0.50954$ |
| $T_2T_3,\;T_3T_4$ | $2.000$ | $-10.6383$ | $-1.20000$ | $0.86032$ |
| $B_1T_1,\;B_5T_5$ | $2.500$ | $2.7175$ | $0.00000$ | $0.00000$ |
| $B_2T_2,\;B_4T_4$ | $2.500$ | $-1.6957$ | $-0.50000$ | $0.07142$ |
| $B_3T_3$ | $2.500$ | $-0.1726$ | $0.00000$ | $0.00000$ |
| $T_1B_2,\;T_5B_4$ | $3.202$ | $5.7017$ | $0.64031$ | $0.39385$ |
| $T_2B_3,\;T_4B_3$ | $3.202$ | $1.9006$ | $0.64031$ | $0.13128$ |

The sum gives $3.445\,\mathrm{mm}$ downward at $B_3$. Repeating the calculation gives $1.879\,\mathrm{mm}$ at $B_1$ and $B_5$, $2.955\,\mathrm{mm}$ at $B_2$ and $B_4$, and zero at the supports. Adding the same $3.612\,\mathrm{mm}$ midspan crossbeam deflection gives $7.057\,\mathrm{mm}$ at the Pratt deck centerline.

</details>

</details>


</section>

<script>
  function openLinkedBridgeSection() {
    const target = document.getElementById(window.location.hash.slice(1));
    const section = target?.closest("details.bridge-section");
    if (section) {
      section.open = true;
      target.scrollIntoView({ block: "start" });
    }
  }
  openLinkedBridgeSection();
  window.addEventListener("hashchange", openLinkedBridgeSection);
</script>
