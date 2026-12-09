---
layout: project
title: Pedestrian Truss Bridge
description: A 12 m pedestrian bridge concept for ENGRD 2020.
permalink: /projects/pedestrian-truss-bridge/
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

The two side trusses share the 30 kN pedestrian load equally. For one truss, the equivalent deck-joint loads are **1.25 kN downward at each end joint** and **2.50 kN downward at each of the five interior joints**, totaling 15.00 kN. The pin and roller each supply **7.50 kN upward**, and the pin's horizontal reaction is zero. This load case covers pedestrian loading.

</details>

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.19.1/dist/katex-swap.min.css" integrity="sha384-/YlNbK67U4WeyjZpwGJd2C4H3Lm8gq0m47PFlrmuKj9TDQzW6HbfSbWI6gpHx2ol" crossorigin="anonymous">
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.19.1/dist/katex.min.js" integrity="sha384-a1WQdjRj162i159OYq041X6I4K8NenkrI09LlPmiHg0YOb7CR+wJOraXwK9abpnE" crossorigin="anonymous"></script>
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.19.1/dist/contrib/auto-render.min.js" integrity="sha384-bjyGPfbij8/NDKJhSGZNP/khQVgtHUE5exjm4Ydllo42FwIgYsdLO2lXGmRBf5Mz" crossorigin="anonymous"
  onload="renderMathInElement(document.querySelector('.bridge-analysis'), {delimiters: [{left: '$$', right: '$$', display: true}, {left: '$', right: '$', display: false}]});"></script>

<section class="bridge-analysis" markdown="1">

<details id="member-force-analysis" class="bridge-section" markdown="1">
<summary><h2>Member-force analysis</h2></summary>

I used the method of joints to find all 19 axial member forces for one side truss under pedestrian loading.

![Full truss elevation labeled B0 through B6 along the deck and T1 through T4 along the top chord. Solid dots identify the five joints solved, gray rings identify the reflected joints, and an orange ring marks the midspan check at B3.]({{ '/assets/images/bridge-members/joint-map.png' | relative_url }})

The blue arrows in the joint diagrams show assumed tension directions toward the labeled neighboring joints. Orange arrows show external loads. Positive axial force $N$ means tension and negative means compression. For an inclined member of length $L$, its force components are $N(\Delta x/L)$ and $N(\Delta y/L)$. The coordinate changes $\Delta x$ and $\Delta y$ are measured from the joint being solved toward the neighboring joint. All forces in the equations are in kN.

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
  .bridge-equations { overflow-x: auto; }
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

The trial tube meets the **2.0 factor of safety** in the Euler buckling check for this pedestrian load case and the assumed restraint.

</details>

<details id="structural-mass-calculation" class="bridge-section" markdown="1">
<summary><h2>Structural mass calculation</h2></summary>

The combined member length is **96.575 m** across both side trusses. Using **2 × 2 × 0.065 in. square steel tube** for every member, the catalog mass per meter is **2.485 kg/m**. [Atlas Tube section properties](https://www.atlastube.com/wp-content/uploads/2018/04/A500-Square-Current.pdf)

<div class="bridge-equations">$$
  m_{\mathrm{trusses}} = (96.575\,\mathrm{m})(2.485\,\mathrm{kg/m})
    \approx 240\,\mathrm{kg}.
$$</div>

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

Midspan governs at **$2.43\,\mathrm{mm}$ downward**, below the **$25\,\mathrm{mm}$ limit** for the pedestrian load case.

</details>

<details id="design-comparison" class="bridge-section" markdown="1">
<summary><h2>Design comparison</h2></summary>

I compared the original Pratt with the selected Pratt–Warren using the same $12\,\mathrm{m}$ span, square steel tube, pedestrian load, and support and restraint assumptions. The table reports the combined mass of both side trusses.

| Metric | Pratt | Pratt–Warren | Target |
|---|---:|---:|---:|
| Truss mass (kg) | $257$ | $\mathbf{240}$ | Minimize |
| Minimum Euler buckling FoS | $2.83$ | $\mathbf{2.94}$ | $\geq 2.00$ |
| Maximum deck deflection (mm) | $2.91$ | $\mathbf{2.43}$ | $\leq 25$ |

**Buckling.** I divided the Euler critical load by the magnitude of the compressive force for each member. The Pratt’s end post governs at $22.68/8.0039\approx2.83$. The Pratt–Warren’s sloping top chord governs at $23.25/7.91\approx2.94$.

**Deflection.** I used the unit-load method for both layouts. Midspan governs in both, with $2.91\,\mathrm{mm}$ downward for the Pratt and $2.43\,\mathrm{mm}$ for the Pratt–Warren.

I chose the Pratt–Warren because it uses **about $17\,\mathrm{kg}$ less steel** for the two side trusses while meeting both targets under the pedestrian load. It also deflects $0.48\,\mathrm{mm}$ less at midspan.

<details class="pratt-calculations" markdown="1">
<summary>Show the Pratt calculations</summary>

![Dimensioned 12 m Pratt truss elevation with the bottom joints B0 to B6 and top joints T1 to T5.]({{ '/assets/images/pratt-comparison-elevation.png' | relative_url }})

### Pratt mass

One side has six $2.0\,\mathrm{m}$ bottom-chord members, four $2.0\,\mathrm{m}$ top-chord members, five $2.5\,\mathrm{m}$ verticals, and six inclined members. Each inclined member has a $2.0\,\mathrm{m}$ run and a $2.5\,\mathrm{m}$ rise or drop.

<div class="bridge-equations">$$\begin{aligned}
  L_{\mathrm{side}} &= 6(2)+4(2)+5(2.5)+6\sqrt{2^2+2.5^2}\\
  &\approx 51.709\,\mathrm{m},\\
  m_{\mathrm{trusses}}
  &=2(51.709\,\mathrm{m})(2.485\,\mathrm{kg/m})\\
  &\approx 257\,\mathrm{kg}.
\end{aligned}$$</div>

### Pratt compression and buckling

The pedestrian load gives $7.50\,\mathrm{kN}$ upward at each support. At $B_0$, the downward $1.25\,\mathrm{kN}$ joint load leaves a net $6.25\,\mathrm{kN}$ upward. The end post $B_0T_1$ is $3.2016\,\mathrm{m}$ long. If tension is positive, its vertical force component and the resulting axial force are

<div class="bridge-equations">$$\begin{aligned}
  \sum F_y &= 6.25 + N_{B_0T_1}\frac{2.5}{3.2016}=0,\\
  N_{B_0T_1} &\approx -8.0039\,\mathrm{kN}.
\end{aligned}$$</div>

I solved the other joints using the same force-component equations. For the end post, I used $K=1.0$, $E=200{,}000\,\mathrm{N/mm^2}$, and $I=117{,}793\,\mathrm{mm^4}$ with lateral restraint at both ends.

<div class="bridge-equations">$$\begin{aligned}
  P_{\mathrm{cr}}&=\frac{\pi^2EI}{(KL)^2}
      =22.68\,\mathrm{kN},\\
  \mathrm{FoS}&=\frac{P_{\mathrm{cr}}}{\lvert N\rvert}
            =\frac{22.68}{8.0039}\approx2.83.
\end{aligned}$$</div>

I applied the same Euler equation to every compression pair, using each member’s length and force. The end posts have the lowest factor of safety.

| Compression pair | $\lvert N\rvert$ (kN) | $P_{\mathrm{cr}}$ (kN) | FoS |
|---|---:|---:|---:|
| $B_0T_1$, $T_5B_6$ | $8.0039$ | $22.68$ | $\mathbf{2.83}$ |
| $T_1T_2$, $T_4T_5$ | $8.00$ | $58.13$ | $7.27$ |
| $T_2T_3$, $T_3T_4$ | $9.00$ | $58.13$ | $6.46$ |
| $B_2T_2$, $B_4T_4$ | $1.25$ | $37.20$ | $29.76$ |

### Pratt deflection

A virtual $1.00\,\mathrm{kN}$ load at $B_3$ gives an upward reaction of $0.50\,\mathrm{kN}$ at each support. Solving vertical equilibrium at $B_0$ again gives the normalized virtual end-post force $n_{B_0T_1}=-0.50(3.2016/2.5)\approx-0.64031$. With $N_i$ in N and $L_i$ in mm, the two end posts contribute the following amount to the midspan deflection.

<div class="bridge-equations">$$\begin{aligned}
  \delta_{B_3} &= \sum_i\frac{N_i n_i L_i}{EA},\\
  \delta_{\mathrm{end\,posts}}
  &=\frac{2(-8003.9)(-0.64031)(3201.6)}
          {(200{,}000)(296.77)}\\
  &\approx 0.5529\,\mathrm{mm}.
\end{aligned}$$</div>

The table accounts for all 21 members. For paired members, $L_i$, $N_i$, and $n_i$ apply to each member. The last column includes both contributions. I used unrounded values when summing the rows.

| Members | $L_i$ (m) | $N_i$ (kN) | $n_i$ | Row sum (mm) |
|---|---:|---:|---:|---:|
| $B_0B_1$, $B_5B_6$ | $2.000$ | $5.0000$ | $0.40000$ | $0.1348$ |
| $B_1B_2$, $B_4B_5$ | $2.000$ | $5.0000$ | $0.40000$ | $0.1348$ |
| $B_2B_3$, $B_3B_4$ | $2.000$ | $8.0000$ | $0.80000$ | $0.4313$ |
| $B_0T_1$, $T_5B_6$ | $3.202$ | $-8.0039$ | $-0.64031$ | $0.5529$ |
| $T_1T_2$, $T_4T_5$ | $2.000$ | $-8.0000$ | $-0.80000$ | $0.4313$ |
| $T_2T_3$, $T_3T_4$ | $2.000$ | $-9.0000$ | $-1.20000$ | $0.7278$ |
| $B_1T_1$, $B_5T_5$ | $2.500$ | $2.5000$ | $0.00000$ | $0.0000$ |
| $B_2T_2$, $B_4T_4$ | $2.500$ | $-1.2500$ | $-0.50000$ | $0.0526$ |
| $B_3T_3$ | $2.500$ | $0.0000$ | $0.00000$ | $0.0000$ |
| $T_1B_2$, $T_5B_4$ | $3.202$ | $4.8023$ | $0.64031$ | $0.3317$ |
| $T_2B_3$, $T_4B_3$ | $3.202$ | $1.6008$ | $0.64031$ | $0.1106$ |
| **Midspan deflection** | | | | **$2.9078$** |

Repeating the unit-load calculation at the other deck joints gives $1.60\,\mathrm{mm}$ at $B_1$ and $B_5$, $2.50\,\mathrm{mm}$ at $B_2$ and $B_4$, and zero at the supports. The largest deck deflection is **$2.91\,\mathrm{mm}$ downward at $B_3$**.

</details>

</details>

<details id="verification-with-self-weight" class="bridge-section" markdown="1">
<summary><h2>Verification with member self-weight</h2></summary>

I added the weight of the steel members to the pedestrian load and repeated the checks on one side truss. Each of the two matching trusses carries $15.00\,\mathrm{kN}$ of pedestrian load and the weight of its own tubing.

### Splitting each member’s weight

The tube has a catalog mass per meter of $\mu=2.485\,\mathrm{kg/m}$. I assigned half of each member’s mass to each of its two joints, then multiplied the mass at each joint by $g=9.81\,\mathrm{m/s^2}$ to get its downward force. For example, the $2.00\,\mathrm{m}$ member $B_0B_1$ contributes about $2.485\,\mathrm{kg}$ to each end joint, or $0.02438\,\mathrm{kN}$ downward at each end. In general, the weight assigned to a joint $j$ is

<div class="bridge-equations">$$
  W_j=\frac{g}{2}\sum_{i\text{ meeting }j}\mu L_i.
$$</div>

At $B_0$, the members meeting the joint are $B_0B_1$ and $B_0T_1$. Half of their combined mass is $\mu(2+\sqrt{8})/2=6.000\,\mathrm{kg}$, giving $0.05886\,\mathrm{kN}$ downward. In the table, each value applies to **one** joint, including where two joint labels share a row.

| Joint(s) | Mass (kg) | Self-weight (kN) | Pedestrian (kN) | Total (kN) |
|---|---:|---:|---:|---:|
| $B_0$, $B_6$ | $6.000$ | $0.05886$ | $1.25$ | $1.30886$ |
| $B_1$, $B_5$ | $7.456$ | $0.07314$ | $2.50$ | $2.57314$ |
| $B_2$, $B_4$ | $12.415$ | $0.12179$ | $2.50$ | $2.62179$ |
| $B_3$ | $12.829$ | $0.12586$ | $2.50$ | $2.62586$ |
| $T_1$, $T_4$ | $13.444$ | $0.13189$ | $0.00$ | $0.13189$ |
| $T_2$, $T_3$ | $14.274$ | $0.14003$ | $0.00$ | $0.14003$ |

The joint weights add to $1.17725\,\mathrm{kN}$ for one side truss, so the total downward load is $16.17725\,\mathrm{kN}$. The loads are symmetric, giving equal upward reactions of $8.08863\,\mathrm{kN}$ and zero horizontal reaction at the pin.

### Combined member forces and strength checks

I used the updated reactions and joint loads in the same method-of-joints equations. At $B_0$, for example, the combined downward load is $1.30886\,\mathrm{kN}$.

<div class="bridge-equations">$$\begin{aligned}
  \sum F_y &= 8.08863-1.30886
      + \frac{N_{B_0T_1}}{\sqrt{2}}=0,\\
  N_{B_0T_1}&\approx-9.5880\,\mathrm{kN}.
\end{aligned}$$</div>

The table gives the signed force and stress for each member. For the last column, I used the updated forces in the unit-load calculation. A row with two members includes both of their deflection contributions.

| Members | Force each (kN) | Stress each (MPa) | Midspan contribution (mm) |
|---|---:|---:|---:|
| $B_0B_1$, $B_5B_6$ | $+6.7798$ | $22.84$ | $0.22845$ |
| $B_1B_2$, $B_4B_5$ | $+6.7798$ | $22.84$ | $0.22845$ |
| $B_2B_3$, $B_3B_4$ | $+7.7207$ | $26.02$ | $0.43359$ |
| $B_0T_1$, $T_4B_6$ | $-9.5880$ | $-32.31$ | $0.64615$ |
| $T_1T_2$, $T_3T_4$ | $-8.5812$ | $-28.92$ | $0.72288$ |
| $T_2T_3$ | $-8.1583$ | $-27.49$ | $0.27490$ |
| $B_1T_1$, $B_5T_4$ | $+2.5731$ | $8.67$ | $0.00000$ |
| $B_2T_1$, $B_4T_4$ | $+1.9249$ | $6.49$ | $0.06486$ |
| $B_2T_2$, $B_4T_3$ | $+1.3289$ | $4.48$ | $-0.03731$ |
| $B_3T_2$, $B_3T_3$ | $+1.3839$ | $4.66$ | $0.07772$ |
| **Midspan deflection** | | | **$2.63968$** |

**Yielding.** Using $A=296.77\,\mathrm{mm^2}$ and $\sigma=N/A$, the highest stress magnitude is $32.31\,\mathrm{MPa}$ in the inclined end posts. The minimum yield factor of safety is $345/32.31\approx10.68$.

**Euler buckling.** I used $P_{\mathrm{cr}}=\pi^2EI/(KL)^2$ with $K=1.0$ and the same assumed lateral restraint at the member ends. The Euler loads depend on the sections and unbraced lengths. I divided those loads by the updated compression forces.

| Compression members | Force magnitude (kN) | Euler load (kN) | Factor of safety |
|---|---:|---:|---:|
| Inclined end posts | $9.5880$ | $29.06$ | $3.03$ |
| Sloping top chord | $8.5812$ | $23.25$ | **$2.71$** |
| Horizontal top chord | $8.1583$ | $58.13$ | $7.13$ |

### Combined-load deflection

The virtual unit-load forces $n_i$ stay the same because the truss geometry and supports are the same. I replaced the real forces $N_i$ with the combined-load forces in $\delta_{B_3}=\sum_i N_i n_i L_i/(EA)$. For example, the two sloping top-chord members each have $n_i=-0.79057$ and contribute together

<div class="bridge-equations">$$\begin{aligned}
  \delta_{\mathrm{pair}} &=\frac{2(-8581.2)(-0.79057)(3162.28)}
                              {(200{,}000)(296.77)}\\
  &\approx 0.72288\,\mathrm{mm}.
\end{aligned}$$</div>

The sum in the member table gives $2.64\,\mathrm{mm}$ downward at $B_3$. Checking the other deck joints gives $1.80\,\mathrm{mm}$ at $B_1$ and $B_5$, $2.46\,\mathrm{mm}$ at $B_2$ and $B_4$, and zero at the supports. Midspan still governs.

With pedestrian load and the steel members’ self-weight, the truss meets the modeled requirements. The minimum factor of safety is **$2.71$** against a requirement of **$2.0$**, and the maximum deck deflection is **$2.64\,\mathrm{mm}$** against a limit of **$25\,\mathrm{mm}$**.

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
