# AeroGuard-25 Main Wing-Spar Attachment Bracket — Parametric CAD & Static FEA Study

Structural design, CNC lightweighting, and material trade study (**Al 7075-T6 vs. Ti-6Al-4V**) for the main wing-spar attachment bracket of the **AeroGuard-25** (25 kg MTOW hybrid VTOL maritime surveillance UAV), built in **Onshape Parametric CAD** and validated in **SimScale Cloud FEA** (2nd-order quadratic tetrahedral mesh, Fineness 7).

- **Live Public SimScale FEA Project:** [Open Interactive 3D Results on SimScale](https://www.simscale.com/workbench/?pid=5705689498387237504)
- **Full Stress Report:** [`AeroGuard25_Bracket_FEA_Report.pdf`](./AeroGuard25_Bracket_FEA_Report.pdf)

---

## Key Results (+5.7g Ultimate Load = 700 N)

| Configuration | Material | Mass (g) | Δ Mass vs. A | Peak von Mises (MPa) | Max Displacement (mm) | Safety Factor | Margin of Safety |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Config A (Baseline)** | Al 7075-T6 | 228.98 | — | 80.98 | 0.2108 | 6.21× | +5.21 |
| **Config B (Lightweight — Selected)** | **Al 7075-T6** | **187.40** | **-18.16%** | **87.75** | **0.3190** | **5.73×** | **+4.73** |
| **Config C (Material Trade)** | Ti-6Al-4V (Gr. 5) | 295.43 | +29.02% | 87.49 | 0.2007 | 10.06× | +9.06 |

**Engineering Decision:** **Config B (Lightweight Al 7075-T6)** cuts **41.58 g per bracket (-83.16 g per aircraft)** for only an **+8.36%** rise in peak von Mises stress while maintaining a **5.73×** safety factor and `< 0.32 mm` ultimate tip deflection. Ti-6Al-4V adds **+57.65% mass** over Config B Al 7075-T6 with no mission-critical benefit.

---

## FEA Contour Visualizations

### Config A (Baseline) vs. Config B (Lightweight) — von Mises Stress (MPa)
| Baseline Solid L-Bracket (80.98 MPa Peak) | Lightweight CNC-Pocketed Bracket (87.75 MPa Peak) |
| :---: | :---: |
| <img src="./configA_von_mises.png" alt="Config A von Mises Stress" width="420"> | <img src="./configB_von_mises.png" alt="Config B von Mises Stress" width="420"> |

### Config B (Selected) — Displacement Magnitude (0.319 mm Max)
<img src="./configB_displacement.png" alt="Config B Displacement Magnitude" width="600">

---

## Hand-Calculation & Physics Verification
- **Cantilever Bending Moment (`L = 42 mm`):** `M = 700 N × 0.042 m = 29.40 N·m`
- **Euler-Bernoulli Nominal Stress:** Config A `29.40 MPa` across the `R8 mm` root fillet; Config B twin `12×10 mm` ribs `73.50 MPa` — matching SimScale contour bands cleanly.
- **Elastic Modulus Scaling (`B vs. C`):** `δ_B / δ_C = 1.5894` vs. `E_Ti / E_Al = 1.5872` (**0.14% error**).

## Repository Contents
- `AeroGuard25_Bracket_FEA_Report.pdf` — Complete engineering stress report & trade study
- `ConfigA_Baseline_Bracket.stp` — Baseline solid L-bracket STEP (AP242)
- `ConfigB_Lightweight_Bracket.stp` — Lightweight CNC-pocketed bracket STEP (AP242)
- `ConfigB_Lightweight_Bracket.stl` — Fine-resolution 3D-printable STL (mm)
- `configA_von_mises.png`, `configB_von_mises.png`, `configB_displacement.png` — SimScale FEA contour plots
