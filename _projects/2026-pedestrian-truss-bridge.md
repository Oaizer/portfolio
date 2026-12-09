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

## Member-force analysis

I used the method of joints to find all 19 axial member forces for one side truss under pedestrian loading.

![Full truss elevation labeled B0 through B6 along the deck and T1 through T4 along the top chord. Solid dots identify the five joints solved, gray rings identify the reflected joints, and an orange ring marks the midspan check at B3.]({{ '/assets/images/bridge-members/joint-map.png' | relative_url }})

The blue arrows in the joint diagrams show assumed tension directions toward the labeled neighboring joints. Orange arrows show external loads. Positive member force means tension and negative means compression. To keep the arithmetic exact, I used the coefficient <var>c</var> = <var>N</var>/<var>L</var>, where <var>N</var> is axial force and <var>L</var> is member length. The horizontal and vertical force components are <var>c</var> times the corresponding coordinate differences, measured from the joint being solved to its neighbor.

### Worked joints

<style>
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
</style>

<div class="bridge-joint-step">
  <img src="{{ '/assets/images/bridge-members/joint-b0.png' | relative_url }}" alt="Joint B0 with member arrows toward B1 and T1 and a net upward force of 6.25 kN.">
  <div>
    <h4>1. B<sub>0</sub> at the left pin</h4>
    <p>The 7.50 kN reaction and the 1.25 kN deck load give a net upward force of 6.25 kN.</p>
    <p>ΣF<sub>x</sub> = 2c<sub>B0B1</sub> + 2c<sub>B0T1</sub> = 0<br>
       ΣF<sub>y</sub> = 6.25 + 2c<sub>B0T1</sub> = 0</p>
    <p><strong>Result.</strong> c<sub>B0T1</sub> = −25/8 and c<sub>B0B1</sub> = 25/8 kN/m. Multiplying by the respective lengths gives −8.84 kN in the end post and +6.25 kN in the bottom chord.</p>
  </div>
</div>

<div class="bridge-joint-step">
  <img src="{{ '/assets/images/bridge-members/joint-b1.png' | relative_url }}" alt="Joint B1 with member arrows toward B0, B2, and T1 and a 2.50 kN downward load.">
  <div>
    <h4>2. B<sub>1</sub> at the first interior deck joint</h4>
    <p>ΣF<sub>x</sub> = −6.25 + 2c<sub>B1B2</sub> = 0<br>
       ΣF<sub>y</sub> = −2.50 + 2c<sub>B1T1</sub> = 0</p>
    <p><strong>Result.</strong> c<sub>B1B2</sub> = 25/8 and c<sub>B1T1</sub> = 5/4 kN/m.</p>
  </div>
</div>

<div class="bridge-joint-step">
  <img src="{{ '/assets/images/bridge-members/joint-t1.png' | relative_url }}" alt="Joint T1 with member arrows toward B0, B1, B2, and T2.">
  <div>
    <h4>3. T<sub>1</sub> above B<sub>1</sub></h4>
    <p>ΣF<sub>x</sub> = 25/4 + 2c<sub>B2T1</sub> + 3c<sub>T1T2</sub> = 0<br>
       ΣF<sub>y</sub> = 15/4 − 2c<sub>B2T1</sub> + c<sub>T1T2</sub> = 0</p>
    <p><strong>Result.</strong> Substitute c<sub>T1T2</sub> = 2c<sub>B2T1</sub> − 15/4 into the horizontal equation to get c<sub>B2T1</sub> = 5/8 and c<sub>T1T2</sub> = −5/2 kN/m.</p>
  </div>
</div>

<div class="bridge-joint-step">
  <img src="{{ '/assets/images/bridge-members/joint-b2.png' | relative_url }}" alt="Joint B2 with member arrows toward B1, B3, T1, and T2 and a 2.50 kN downward load.">
  <div>
    <h4>4. B<sub>2</sub> at the second interior deck joint</h4>
    <p>ΣF<sub>x</sub> = −15/2 + 2c<sub>B2B3</sub> + c<sub>B2T2</sub> = 0<br>
       ΣF<sub>y</sub> = −5/4 + 3c<sub>B2T2</sub> = 0</p>
    <p><strong>Result.</strong> c<sub>B2T2</sub> = 5/12 and c<sub>B2B3</sub> = 85/24 kN/m.</p>
  </div>
</div>

<div class="bridge-joint-step">
  <img src="{{ '/assets/images/bridge-members/joint-t2.png' | relative_url }}" alt="Joint T2 with member arrows toward T1, T3, B2, and B3.">
  <div>
    <h4>5. T<sub>2</sub> at the left edge of the raised center</h4>
    <p>ΣF<sub>x</sub> = 85/12 + 2c<sub>T2T3</sub> + c<sub>B3T2</sub> = 0<br>
       ΣF<sub>y</sub> = 5/4 − 3c<sub>B3T2</sub> = 0</p>
    <p><strong>Result.</strong> c<sub>B3T2</sub> = 5/12 and c<sub>T2T3</sub> = −15/4 kN/m.</p>
  </div>
</div>

<div class="bridge-joint-step">
  <img src="{{ '/assets/images/bridge-members/joint-b3.png' | relative_url }}" alt="Midspan joint B3 with member arrows toward B2, B4, T2, and T3 and a 2.50 kN downward load.">
  <div>
    <h4>Midspan check at B<sub>3</sub></h4>
    <p>The mirrored pairs are B<sub>0</sub> and B<sub>6</sub>, B<sub>1</sub> and B<sub>5</sub>, B<sub>2</sub> and B<sub>4</sub>, T<sub>1</sub> and T<sub>4</sub>, and T<sub>2</sub> and T<sub>3</sub>. Mirrored members carry equal axial forces.</p>
    <p>ΣF<sub>x</sub> = −2(85/24) + 2(85/24) − 5/12 + 5/12 = 0<br>
       ΣF<sub>y</sub> = −2.50 + 3(5/12) + 3(5/12) = 0</p>
  </div>
</div>

### Complete member-force table

| Member | Length (m) | Force (kN) | Action |
|---|---:|---:|---|
| B₀–B₁ | 2.000 | +6.25 | Tension |
| B₁–B₂ | 2.000 | +6.25 | Tension |
| B₂–B₃ | 2.000 | +7.08 | Tension |
| B₃–B₄ | 2.000 | +7.08 | Tension |
| B₄–B₅ | 2.000 | +6.25 | Tension |
| B₅–B₆ | 2.000 | +6.25 | Tension |
| B₀–T₁ | 2.828 | −8.84 | Compression |
| T₁–T₂ | 3.162 | −7.91 | Compression |
| T₂–T₃ | 2.000 | −7.50 | Compression |
| T₃–T₄ | 3.162 | −7.91 | Compression |
| T₄–B₆ | 2.828 | −8.84 | Compression |
| B₁–T₁ | 2.000 | +2.50 | Tension |
| B₅–T₄ | 2.000 | +2.50 | Tension |
| B₂–T₁ | 2.828 | +1.77 | Tension |
| B₄–T₄ | 2.828 | +1.77 | Tension |
| B₂–T₂ | 3.162 | +1.32 | Tension |
| B₃–T₂ | 3.162 | +1.32 | Tension |
| B₃–T₃ | 3.162 | +1.32 | Tension |
| B₄–T₃ | 3.162 | +1.32 | Tension |

The largest tension is **7.08 kN** in the bottom chord on either side of midspan. The largest compression is **8.84 kN** in the two inclined end posts.

[Download the LaTeX member-force handout (PDF)]({{ '/assets/docs/bridge-member-force-analysis.pdf' | relative_url }})
