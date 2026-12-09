---
layout: project
title: Pedestrian Truss Bridge
description: A 12 m pedestrian bridge concept for ENGRD 2020.
permalink: /projects/pedestrian-truss-bridge/
technologies:
  - Engineering statics
  - LaTeX/TikZ
image: /assets/images/pedestrian-truss-bridge.png
imagealt: Dimensioned side elevation of the raised-center Pratt–Warren truss with six deck panels, a pin, and a roller.
---

## Design objective

Design a lightweight pedestrian bridge across a narrow gorge in Ithaca. The bridge spans 12 m, is 2.0 m wide, and is designed for a total pedestrian load of 30 kN shared equally by two longitudinal trusses.

I wanted the bridge to balance visual appeal with structural strength. The raised center gives it a distinct silhouette, while the triangular bracing helps transfer loads from the deck to the supports.

## Selected concept

The raised-center truss combines Pratt-style outer panels with Warren-style diagonals through the middle. The deck is divided into six 2.0 m panels. The truss rises from 2.0 m at the outer posts to 3.0 m over the center, with a pin at one end and a roller at the other.

The concept elevation was drawn in LaTeX/TikZ. Member sizing and final verification are in progress.

## Free-body diagram

![Pratt–Warren side truss with seven downward deck-joint loads, two upward support reactions, and zero horizontal reaction at the pin.]({{ '/assets/images/bridge-free-body-diagram.png' | relative_url }})

The two side trusses share the 30 kN pedestrian load equally. For one truss, the equivalent deck-joint loads are **1.25 kN downward at each end joint** and **2.50 kN downward at each of the five interior joints**, totaling 15.00 kN. The pin and roller each supply **7.50 kN upward**, and the pin's horizontal reaction is zero. This load case covers pedestrian loading. Member self-weight will be included in the final analysis.

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.19.1/dist/katex-swap.min.css" integrity="sha384-/YlNbK67U4WeyjZpwGJd2C4H3Lm8gq0m47PFlrmuKj9TDQzW6HbfSbWI6gpHx2ol" crossorigin="anonymous">
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.19.1/dist/katex.min.js" integrity="sha384-a1WQdjRj162i159OYq041X6I4K8NenkrI09LlPmiHg0YOb7CR+wJOraXwK9abpnE" crossorigin="anonymous"></script>
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.19.1/dist/contrib/auto-render.min.js" integrity="sha384-bjyGPfbij8/NDKJhSGZNP/khQVgtHUE5exjm4Ydllo42FwIgYsdLO2lXGmRBf5Mz" crossorigin="anonymous"
  onload="renderMathInElement(document.querySelector('.bridge-analysis'), {delimiters: [{left: '$$', right: '$$', display: true}, {left: '$', right: '$', display: false}]});"></script>

<section class="bridge-analysis" markdown="1">

## Member-force analysis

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

## Material selection and yield check

I used **ASTM A500 Grade C steel** as the trial material. Its specified yield strength is $F_y = 345\,\mathrm{MPa}$. I used the largest tensile and compressive forces from the pedestrian load case to find the minimum gross area for a **factor of safety of 2.0 against yielding**. [Steel Tube Institute material data](https://steeltubeinstitute.org/resources/astm-a500/)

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

## Buckling check

I modeled the truss members as pin-ended, with $K=1.0$. For this check I assumed lateral restraint at both ends of each compression member, so the unbraced length is the distance between its joints.

The sloping top-chord members $T_1T_2$ and $T_3T_4$ govern. Each carries **7.91 kN in compression** over a **3.162 m** unbraced length. The required capacity for a factor of safety of 2.0 is **15.81 kN**, calculated from the unrounded force.

The smallest-area passing square tube I found was **2 × 2 × 0.065 in. ASTM A500 HSS**. Its gross area is **297 mm²**, and its second moment of area is $I=117{,}793\,\mathrm{mm^4}$. Using $E=200\,\mathrm{GPa}$, the tube’s elastic buckling load and nominal compressive capacity are

<div class="bridge-equations">$$\begin{aligned}
  P_E &= \frac{\pi^2EI}{(KL)^2} = 23.25\,\mathrm{kN}, \\
  P_n &= 0.877P_E = 20.39\,\mathrm{kN}, \\
  \mathrm{FoS}_{\mathrm{buckling}} &=
    \frac{P_n}{\lvert N\rvert} = \frac{20.39}{7.91} \approx 2.58.
\end{aligned}$$</div>

The trial tube meets the **2.0 factor of safety** for this pedestrian load case and the assumed restraint. [AISC 360-22, Section E3](https://www.aisc.org/aisc/publications/current-standards/aisc-360/)

## Structural mass calculation

The combined member length is **96.575 m** across both side trusses. Using **2 × 2 × 0.065 in. square steel tube** for every member, the catalog mass per meter is **2.485 kg/m**. [Atlas Tube section properties](https://www.atlastube.com/wp-content/uploads/2018/04/A500-Square-Current.pdf)

<div class="bridge-equations">$$
  m_{\mathrm{trusses}} = (96.575\,\mathrm{m})(2.485\,\mathrm{kg/m})
    \approx 240\,\mathrm{kg}.
$$</div>

## Comparison of the three truss concepts

I compared the Pratt, Warren, and raised-center Pratt–Warren **as drawn**, using the same tube for every member. All three have a 12 m span, six 2 m deck panels, and two matching side trusses. The Pratt and Warren are 2.5 m high. The selected Pratt–Warren rises to 3.0 m.

![Same-scale comparison of the Pratt, Warren, and Pratt–Warren, showing member counts and the estimated mass of both side trusses.]({{ '/assets/images/truss-comparison/concept-comparison.png' | relative_url }})

Mass is for both side trusses. The buckling factor of safety (FoS) is the lowest for any compression member, and deflection is the maximum along the deck.

| Truss | Mass (kg) | Buckling FoS | Deflection (mm) |
|---|---:|---:|---:|
| Pratt | 257 | 2.49 | 2.91 |
| Warren | 270 | **4.18** | 2.98 |
| **Pratt–Warren** | **240** | 2.58 | **2.43** |
| Course targets | Minimize | ≥ 2.00 | ≤ 25 |

I used **2 × 2 × 0.065 in. ASTM A500 Grade C square tubing** throughout, with $A=296.77\,\mathrm{mm^2}$, $I=117{,}793\,\mathrm{mm^4}$, and $E=200{,}000\,\mathrm{N/mm^2}$. Each planar model has a pin at $B_0$, a roller at $B_6$, and 15 kN of pedestrian load on one side truss. The deck joint loads are 1.25 kN at each end and 2.50 kN at each of the five interior joints. For the buckling comparison I used $K=1.0$ and assumed lateral restraint at the member ends. [Atlas Tube section properties](https://www.atlastube.com/wp-content/uploads/2018/04/A500-Square-Current.pdf)

### Deriving the mass

Every layout has six 2 m bottom-chord members. The lengths below add the top chord, posts, and diagonals to get the length of **one side truss**. Multiplying by two and by the catalog mass of $2.485\,\mathrm{kg/m}$ gives the mass of both side trusses.

<div class="bridge-equations">$$\begin{aligned}
  L_{\mathrm{Pratt}} &= 12+8+5(2.5)+6\sqrt{2^2+2.5^2} \\
    &\approx 51.709\,\mathrm{m},\\
  L_{\mathrm{Warren}} &= 12+10+12\sqrt{1^2+2.5^2} \\
    &\approx 54.311\,\mathrm{m},\\
  L_{\mathrm{Pratt\text{--}Warren}} &= 12+2+2(2)+4\sqrt{8}+6\sqrt{10} \\
    &\approx 48.287\,\mathrm{m},\\
  m_{\mathrm{both}} &= 2L(2.485\,\mathrm{kg/m}).
\end{aligned}$$</div>

### Deriving the buckling comparison

I solved the horizontal and vertical equilibrium equations at each joint using the force components $N\Delta x/L$ and $N\Delta y/L$. The vertical reactions are 7.50 kN at both ends for all three layouts. For a worked example, consider the **Pratt end post** $B_0T_1$. It rises 2.5 m over a 2.0 m run, so its length is $\sqrt{2^2+2.5^2}=3.202\,\mathrm{m}$. At the left pin, the net upward load is $7.50-1.25=6.25\,\mathrm{kN}$.

<div class="bridge-equations">$$\begin{aligned}
  \sum F_y &= 6.25+N_{B_0T_1}\frac{2.5}{3.202}=0,\\
  N_{B_0T_1} &\approx -8.00\,\mathrm{kN}.
\end{aligned}$$</div>

I checked each compression member using the AISC column-strength equations. In the governing cases below, the nominal capacity is $P_n=0.877P_E$, with $P_E=\pi^2EI/(KL)^2$. The factor of safety is the nominal capacity divided by the magnitude of the axial force. [AISC 360-22, Section E3](https://www.aisc.org/aisc/publications/current-standards/aisc-360/)

| Governing member pair | $L$ (m) | $\lvert N\rvert$ (kN) | $P_E$ (kN) | $P_n$ (kN) | Factor |
|---|---:|---:|---:|---:|---:|
| Pratt end posts | 3.202 | 8.00 | 22.68 | 19.89 | 2.49 |
| Warren end posts | 2.693 | 6.73 | 32.07 | 28.13 | 4.18 |
| Pratt–Warren sloping top chord | 3.162 | 7.91 | 23.25 | 20.39 | 2.58 |

### Deriving the vertical deflections

I used the **unit-load method**. The real pedestrian load gives each member force $N_i$. For the virtual case, I removed those loads and applied a downward 1 kN load at the joint being checked. At midspan $B_3$, that gives a 0.50 kN reaction at each support. I solved the same joint equilibrium equations again and divided each virtual member force by the applied 1 kN to get the dimensionless coefficient $n_i$. For example, the Pratt end post above has $n_i=-0.50(3.202/2.5)/1.00=-0.6403$. [Virtual work method](https://temple.manifoldapp.org/read/structural-analysis/section/936c1221-e29a-431c-99ec-a4c25dc7b700)

A member’s axial change in length under the real loading is $N_iL_i/(EA)$. Multiplying each change by $n_i$ and summing gives the vertical displacement in the direction of the applied unit load.

<div class="bridge-equations">$$
  \delta_{B_3} = \sum_i n_i\frac{N_i L_i}{EA}.
$$</div>

For example, in the Pratt–Warren, $T_1T_2$ and $T_3T_4$ each have $N_i=-7.9057\,\mathrm{kN}$, $n_i=-0.79057$, and $L_i=3162.28\,\mathrm{mm}$. Together they contribute **0.6660 mm** to the downward displacement. In the tables, $L$ and $N$ are displayed in meters and kN. I converted them to mm and N before evaluating the sum and used unrounded values throughout. When two members share a row, the length and forces apply to each member, and the row sum includes both.

<details class="truss-comparison-data" markdown="1">
<summary>Pratt member calculations</summary>

![Pratt truss with joint labels B0 to B6 and T1 to T5.]({{ '/assets/images/truss-comparison/pratt-concept.png' | relative_url }})

| Members | $L$ (m) | $N$ (kN) | $n$ | Row sum (mm) |
|---|---:|---:|---:|---:|
| $B_0B_1$, $B_5B_6$ | 2.000 | 5.0000 | 0.40000 | 0.1348 |
| $B_1B_2$, $B_4B_5$ | 2.000 | 5.0000 | 0.40000 | 0.1348 |
| $B_2B_3$, $B_3B_4$ | 2.000 | 8.0000 | 0.80000 | 0.4313 |
| $B_0T_1$, $T_5B_6$ | 3.202 | -8.0039 | -0.64031 | 0.5529 |
| $T_1T_2$, $T_4T_5$ | 2.000 | -8.0000 | -0.80000 | 0.4313 |
| $T_2T_3$, $T_3T_4$ | 2.000 | -9.0000 | -1.20000 | 0.7278 |
| $B_1T_1$, $B_5T_5$ | 2.500 | 2.5000 | 0.00000 | 0.0000 |
| $B_2T_2$, $B_4T_4$ | 2.500 | -1.2500 | -0.50000 | 0.0526 |
| $B_3T_3$ | 2.500 | 0.0000 | 0.00000 | 0.0000 |
| $T_1B_2$, $T_5B_4$ | 3.202 | 4.8023 | 0.64031 | 0.3317 |
| $T_2B_3$, $T_4B_3$ | 3.202 | 1.6008 | 0.64031 | 0.1106 |
| **Midspan deflection** | | | | **2.9078** |

</details>

<details class="truss-comparison-data" markdown="1">
<summary>Warren member calculations</summary>

![Warren truss with joint labels B0 to B6 and T1 to T6.]({{ '/assets/images/truss-comparison/warren-concept.png' | relative_url }})

| Members | $L$ (m) | $N$ (kN) | $n$ | Row sum (mm) |
|---|---:|---:|---:|---:|
| $B_0B_1$, $B_5B_6$ | 2.000 | 2.5000 | 0.20000 | 0.0337 |
| $B_1B_2$, $B_4B_5$ | 2.000 | 6.5000 | 0.60000 | 0.2628 |
| $B_2B_3$, $B_3B_4$ | 2.000 | 8.5000 | 1.00000 | 0.5728 |
| $T_1T_2$, $T_5T_6$ | 2.000 | -5.0000 | -0.40000 | 0.1348 |
| $T_2T_3$, $T_4T_5$ | 2.000 | -8.0000 | -0.80000 | 0.4313 |
| $T_3T_4$ | 2.000 | -9.0000 | -1.20000 | 0.3639 |
| $B_0T_1$, $T_6B_6$ | 2.693 | -6.7315 | -0.53852 | 0.3289 |
| $T_1B_1$, $B_5T_6$ | 2.693 | 6.7315 | 0.53852 | 0.3289 |
| $B_1T_2$, $T_5B_5$ | 2.693 | -4.0389 | -0.53852 | 0.1973 |
| $T_2B_2$, $B_4T_5$ | 2.693 | 4.0389 | 0.53852 | 0.1973 |
| $B_2T_3$, $T_4B_4$ | 2.693 | -1.3463 | -0.53852 | 0.0658 |
| $T_3B_3$, $B_3T_4$ | 2.693 | 1.3463 | 0.53852 | 0.0658 |
| **Midspan deflection** | | | | **2.9834** |

</details>

<details class="truss-comparison-data" markdown="1">
<summary>Pratt–Warren member calculations</summary>

![Selected truss with joint labels B0 to B6 and T1 to T4.]({{ '/assets/images/bridge-members/joint-map.png' | relative_url }})

| Members | $L$ (m) | $N$ (kN) | $n$ | Row sum (mm) |
|---|---:|---:|---:|---:|
| $B_0B_1$, $B_5B_6$ | 2.000 | 6.2500 | 0.50000 | 0.2106 |
| $B_1B_2$, $B_4B_5$ | 2.000 | 6.2500 | 0.50000 | 0.2106 |
| $B_2B_3$, $B_3B_4$ | 2.000 | 7.0833 | 0.83333 | 0.3978 |
| $B_0T_1$, $T_4B_6$ | 2.828 | -8.8388 | -0.70711 | 0.5957 |
| $T_1T_2$, $T_3T_4$ | 3.162 | -7.9057 | -0.79057 | 0.6660 |
| $T_2T_3$ | 2.000 | -7.5000 | -1.00000 | 0.2527 |
| $B_1T_1$, $B_5T_4$ | 2.000 | 2.5000 | 0.00000 | 0.0000 |
| $B_2T_1$, $B_4T_4$ | 2.828 | 1.7678 | 0.35355 | 0.0596 |
| $B_2T_2$, $B_4T_3$ | 3.162 | 1.3176 | -0.26352 | -0.0370 |
| $B_3T_2$, $B_3T_3$ | 3.162 | 1.3176 | 0.52705 | 0.0740 |
| **Midspan deflection** | | | | **2.4299** |

</details>

I repeated the virtual-load calculation at each deck joint. The supports have zero vertical displacement, and mirrored deck joints have equal values. Midspan governs for all three layouts.

| Concept | Downward at $B_1$, $B_5$ | Downward at $B_2$, $B_4$ | Downward at $B_3$ |
|---|---:|---:|---:|
| Pratt | 1.60 mm | 2.50 mm | 2.91 mm |
| Warren | 1.57 mm | 2.62 mm | 2.98 mm |
| Pratt–Warren | 1.67 mm | 2.27 mm | 2.43 mm |

### Design choice

All three concepts meet the comparison targets under pedestrian loading and the stated restraint assumptions. The Warren has the highest buckling factor of safety. I chose the Pratt–Warren because it gives the lowest truss mass and smallest calculated deck deflection in this comparison, and its raised center gives the bridge the silhouette I wanted.

</section>
