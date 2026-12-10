# 8 GHz SIW Slot Antenna — Design, Simulation and Report

Design and full-wave simulation study of a substrate integrated waveguide (SIW) slot antenna for X-band radar applications, operating at 8 GHz. The work covers the equivalent-waveguide design theory, microstrip-to-SIW transition, longitudinal slot radiators, HFSS parametric optimisation, and the simulated impedance and radiation performance.

The repository holds the written report, the result figures taken from it, and the single HFSS project file that produced those results.

## Contents

| Path | Description |
| --- | --- |
| `report/siw-slot-antenna-8ghz-final-report.pdf` | Final project report, 35 pages (author names and student numbers removed from the title page; technical content unchanged). |
| `report/figures/` | The five result figures from report Section 5, cropped from the PDF as PNG. |
| `models/siw-slot-antenna-8ghz.aedt` | The HFSS project that matches the report (filename of the saved original: `Project2_in2024_2.aedt`). |

## Design summary

The antenna is a two-slot longitudinal SIW antenna fed by a 50 Ω microstrip line through a tapered microstrip-to-SIW transition.

| Item | Value |
| --- | --- |
| Operating frequency | 8 GHz (X-band) |
| Substrate | Rogers RT/duroid 5880, εᵣ = 2.2, tan δ low-loss, h = 0.508 mm |
| Substrate size | 60 mm × 19.2 mm × 0.508 mm |
| SIW physical width `a` | 17.2 mm (centre-to-centre of via rows) |
| Via radius / diameter / pitch | 0.3 mm / 0.6 mm / 1.0 mm (p/d = 1.67 < 2) |
| Equivalent SIW width `W_eff` | 16.82 mm, from `W_eff = a − d²/(0.95p)` |
| TE₁₀ / TE₂₀ cutoff | 6.01 GHz / 12.02 GHz (single-mode at 8 GHz) |
| Guided wavelength λ_g | 38.32 mm |
| Equivalent SIW impedance `Z_e` | 18.28 Ω (design reference for the taper) |
| Microstrip feed width `W₁` | 1.58 mm (≈ 49.96 Ω) |
| Taper end width `W₂` | 5.5 mm (≈ 19.13 Ω as a microstrip line, optimised) |
| Slots | Two longitudinal slots, 15 mm × 0.8 mm, lateral offset 0.775 mm |

The design flow is: equivalent SIW dimensions → dominant-mode check → microstrip feed and tapered transition → slot geometry from λ_g/2 → HFSS parametric optimisation of slot length, width, offset and positions.

## Simulated results (from the report)

| Metric | Value |
| --- | --- |
| Centre frequency | 8.0 GHz |
| Minimum S₁₁ | −18.2 dB |
| −10 dB band | 7.8819–8.1157 GHz |
| −10 dB bandwidth / fractional BW | 233.8 MHz / 2.92% |
| Maximum total gain | 5.94 dBi |
| Maximum realised gain (broadside) | 5.86 dBi |
| Radiation efficiency | 96.45% |
| HPBW (φ = 0° / φ = 90°) | 55.7° / 111.3° |

The five plots below are the HFSS exports reproduced in Section 5 of the report (pages 28–31); the numbers are HFSS marker readouts, not values re-derived here.

### Reflection coefficient and impedance bandwidth

Over the 4–12 GHz sweep the antenna shows one well-isolated resonance: S₁₁ sits near 0 dB outside the operating band, so the tapered transition and the SIW cavity do not introduce spurious resonances. The minimum is −18.2 dB at 8.00 GHz, and the −10 dB crossings are at 7.8819 GHz and 8.1157 GHz, giving

- absolute bandwidth: 8.1157 − 7.8819 = **233.8 MHz**
- fractional bandwidth: 233.8 / 8000 = **2.92%**

The narrow bandwidth is typical of a resonant-slot SIW antenna working in a single dominant mode; the −18.2 dB depth shows that the taper and the slot offset together match the structure at resonance.

![Wideband S₁₁ response, 4–12 GHz](report/figures/fig-5-1-s11-wideband.png)
*Figure 5.1 — Wideband S₁₁ response over the 4–12 GHz sweep.*

![Zoomed S₁₁ near resonance](report/figures/fig-5-2-s11-zoomed.png)
*Figure 5.2 — Zoomed view near resonance; the −10 dB markers are at 7.8819 GHz and 8.1157 GHz.*

### Radiation pattern and half-power beamwidth

The main beam points at θ ≈ 0° (broadside), as expected for a broad-wall longitudinal-slot design. Peak realised gain is 5.86 dBi at θ ≈ 358°, so the −3 dB level is 2.86 dBi. The crossings give

- φ = 0° plane: 27.91° and 332.18° → **HPBW ≈ 55.7°**
- φ = 90° plane: 55.53° and 304.23° → **HPBW ≈ 111.3°**

The asymmetry is physical: along the SIW axis the two slots act as a short array and narrow the beam, while across the guide the effective aperture is limited to the slot width and the guide width, widening it. No significant sidelobe or back-lobe radiation appears in the polar plot.

![Polar realised gain pattern at 8 GHz](report/figures/fig-5-3-pattern-polar.png)
*Figure 5.3 — Polar realised gain pattern at 8 GHz (φ = 90° red, φ = 0° blue).*

![Rectangular realised gain plot for HPBW extraction](report/figures/fig-5-4-gain-rectangular.png)
*Figure 5.4 — Rectangular realised gain plot used for the HPBW readout; marker m1 = 5.8591 dBi at θ = 358.0°.*

### Gain and radiation efficiency

The 3D total gain peaks at 5.94 dBi and falls to −20.72 dBi on the back side, confirming broadside radiation. Realised gain at broadside is 5.86 dBi, slightly below total gain because of the residual impedance mismatch. Radiation efficiency is 96.45%, i.e. almost all accepted power is radiated; the low-loss Rogers RT/duroid 5880 substrate and the field confinement of the via rows are the main reasons.

![3D total gain pattern at 8 GHz](report/figures/fig-5-5-gain-3d.png)
*Figure 5.5 — 3D total gain pattern at 8 GHz; maximum 5.94 dBi.*

### Parametric trends observed during optimisation

- **Slot length `s_l`** — the most sensitive parameter for the resonant frequency: longer slots shift S₁₁ down in frequency, shorter slots shift it up. The final 15 mm is well below the initial λ_g/2 ≈ 19 mm estimate, reflecting the finite guide length, the nearby taper and mutual coupling between the two slots.
- **Slot width `S_w`** — controls coupling strength and matching depth: wider slots couple more strongly but give a shallower, broader dip; 0.8 mm gave the best compromise with a −18.2 dB minimum.
- **Lateral offset** — a centred slot radiates almost nothing; 0.775 mm gave enough coupling from the TE₁₀ surface current without over-coupling.
- **Slot positions** — the finite SIW section creates a standing-wave field, so the positions change both radiated power and the input impedance.

### Limitations stated in the report

PEC conductors of zero thickness, a perfectly uniform isotropic substrate, and no connector or probe transition: in a real board, conductor thickness and roughness, via plating quality, material tolerance and the feeding interface would all add loss and shift the resonance. The reported S₁₁ is therefore a best-case simulation, and fabrication plus measurement is needed to confirm it.

## The HFSS model

`models/siw-slot-antenna-8ghz.aedt` is the project that corresponds to the report; every number and figure in Section 5 comes from it. Saved settings, read from the file:

| Item | Value in the file | Report reference |
| --- | --- | --- |
| Product | Ansys Electronics Desktop **2024 R2** (kernel 24) | figure watermarks "Ansys 2024 R2" |
| Design / solution type | `HFSSDesign1`, `HFSS Terminal Network` | Section 4.1 |
| Substrate box | 60 × 19.2 × 0.508 mm, Rogers RT/duroid 5880 | Table 4.1 |
| Via rows | centres at y = 1 mm and y = 18.2 mm → a = 17.2 mm; radius 0.3 mm; 1 mm pitch | d = 0.6 mm, p = 1.0 mm, p/d = 1.67 |
| Feed and taper | feed 1.58 mm wide, tapered polyline to the SIW aperture | W₁ = 1.58 mm |
| Slots | two rectangles 15 × 0.8 mm at y = 8.425 mm and y = 9.975 mm | s_l = 15 mm, s_w = 0.8 mm, offset ±0.775 mm from the 9.6 mm centreline |
| Port | Lumped port, 50 Ω, on a 1.56 mm wide terminal | Section 4.7 |
| Setup1 | 8 GHz, max ΔS 0.02, up to 20 passes | 8 GHz adaptive |
| Sweep | fast, 4–12 GHz, 401 points | Section 4.7 |
| Boundaries | Perfect E top/bottom metal, radiation boundary on the air box, infinite sphere for far field | Section 4.6 |

Thus the file, the report tables and the figure watermarks agree on geometry, port type, sweep range and solver version.

### Opening and re-solving

1. Open `models/siw-slot-antenna-8ghz.aedt` in Ansys Electronics Desktop 2024 R2 or newer.
2. Inspect geometry, materials, port, boundaries and `Setup1` before solving.
3. Validate, then solve `Setup1` and its frequency sweep.
4. Regenerate the S-parameter and far-field reports from the new solution.

The `.aedtresults` directory is **not** included: the cached solution data (mesh, fields, 5 adaptive passes) would add about 136 MB, and a fresh solve is required in any case on a different machine.

## Provenance

- The model was recovered from a local archive of the project folder. Its original filename was `Project2_in2024_2.aedt`; it has been renamed for clarity here and is otherwise unmodified.
- The solution files in the archive's `Project2_in2024_2.aedtresults` are timestamped 2026-05-23 13:06–13:07, and the report PDF was created 2026-05-23 15:47 — the results and the report come from the same working session. The `.aedt` itself was last saved 2026-05-26, i.e. re-opened after the report was written.
- Earlier design iterations (`project1*.aedt`, `tryout*.aedt`, `Project2_in2024.aedt`) were kept out of this repository: they use a 40 mm board, a wave port or 12.8 × 1.0 mm centred-ish slots, and do not correspond to the reported results.
- The same archive also contained the unrelated reference models `SIW_slot_array_antennas_3_fine*.aedt` (3.2–3.8 GHz, fully parametric array example created in 2023); they are not part of this project.

## Repository scope

This repository contains the final report, its result figures, the matching HFSS project file, and this documentation. Generated solver data, autosave files, presentation templates, intermediate report drafts and the earlier design iterations are not included.
