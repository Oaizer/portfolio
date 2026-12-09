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

## Material and cross-section selection

I selected **ASTM A500 Grade C steel square hollow structural sections (HSS)** for the trial design. Steel provides a specified yield strength of $F_y=345\,\mathrm{MPa}$ and an elastic modulus of $E=200\,\mathrm{GPa}$. A square tube has the same bending stiffness about both principal axes. I used a larger tube for the end posts and top chord, where compression makes buckling important, and a smaller tube for the bottom chord and web members, which are in tension under pedestrian loading. [Steel Tube Institute material data](https://steeltubeinstitute.org/resources/astm-a500/) · [AISC 360-22](https://www.aisc.org/aisc/publications/current-standards/aisc-360/)

| Members | Nominal HSS size (in.) | Area (mm²) | Radius of gyration (mm) |
|---|---|---:|---:|
| Bottom chord and webs (14) | 1½ × 1½ × ⅛ | 393.5 | 14.10 |
| Top chord and end posts (5) | 2 × 2 × ⅛ | 541.9 | 19.33 |

The dimensions are nominal. The area and radius of gyration are converted from the catalog properties for the A500 design wall thickness of 0.116 in. [Atlas Tube square HSS section properties](https://www.atlastube.com/wp-content/uploads/2018/04/A500-Square-Current.pdf)

### Axial stress and buckling

The forces below come from the **pedestrian load case**, with 15 kN on each side truss. I calculated signed axial stress as $\sigma=N/A$ and compared the nominal member capacity with the magnitude of the service force. The course target for that ratio is **2.0**.

**Tension example.** The bottom-chord member $B_2B_3$ carries 7.08 kN in tension. Its gross-section stress and yield factor are

<div class="bridge-equations">$$\begin{aligned}
  \sigma &= \frac{7{,}083\,\mathrm{N}}{393.5\,\mathrm{mm}^2}
    = +18.00\,\mathrm{MPa}, \\
  \frac{F_y}{\lvert\sigma\rvert} &= \frac{345}{18.00} = 19.17.
\end{aligned}$$</div>

**Compression example.** The sloping top-chord member $T_1T_2$ carries 7.91 kN in compression. Its axial stress is $-14.59\,\mathrm{MPa}$. For this check, I assumed each compression member acts as pin-ended with $K=1.0$, with lateral restraint at the panel points so the unbraced length equals its joint-to-joint length. The 2 in. HSS has catalog wall slenderness $b/t=14.2$, below the AISC nonslender limit of 33.7 for this steel. The 3.162 m sloping member has $KL/r=163.6$, placing it on the elastic branch of the AISC column curve. [AISC 360-22, Sections B4 and E3](https://www.aisc.org/aisc/publications/current-standards/aisc-360/)

<div class="bridge-equations">$$\begin{aligned}
  F_e &= \frac{\pi^2 E}{(KL/r)^2} = 73.75\,\mathrm{MPa}, \\
  F_n &= 0.877F_e = 64.68\,\mathrm{MPa}, \\
  P_n &= F_n A = 35.05\,\mathrm{kN}, \\
  \frac{P_n}{\lvert N\rvert} &= \frac{35.05}{7.91} \approx 4.43.
\end{aligned}$$</div>

The smaller 1½ in. tube would give the same sloping member a buckling capacity of only 13.54 kN and a capacity-to-demand ratio of **1.71**. The 2 in. tube clears the target, so I used it for all five compression members to keep the section schedule simple.

### Stress results by member group

The tension rows use gross-section yielding capacity $F_yA$. The end posts and sloping top chord use the elastic buckling calculation shown above. The shorter horizontal top chord uses the inelastic branch, $F_n=0.658^{F_y/F_e}F_y$.

| Member group | Force each (kN) | Stress each (MPa) | Capacity / demand |
|---|---:|---:|---:|
| Outer bottom chord (4) | $+6.25$ | $+15.88$ | 21.72 |
| Bottom chord at midspan (2) | $+7.08$ | $+18.00$ | 19.17 |
| Inclined end posts (2) | $-8.84$ | $-16.31$ | 4.96 |
| Sloping top chord (2) | $-7.91$ | $-14.59$ | **4.43** |
| Horizontal top chord (1) | $-7.50$ | $-13.84$ | 11.39 |
| Verticals (2) | $+2.50$ | $+6.35$ | 54.31 |
| Outer web diagonals (2) | $+1.77$ | $+4.49$ | 76.81 |
| Center web diagonals (4) | $+1.32$ | $+3.35$ | 103.05 |

The sloping top chord governs the trial member sizing even though the end posts carry more compression. Its longer unbraced length reduces its buckling capacity. These are axial member checks for the idealized truss. Connection strength, bracing details, and deflection remain separate checks.

</section>
