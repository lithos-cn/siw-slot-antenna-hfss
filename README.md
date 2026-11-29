# 8 GHz SIW Slot Antenna — Design Study and HFSS Models

Design and full-wave simulation study of a substrate integrated waveguide (SIW) slot antenna for X-band radar applications, operating at 8 GHz. The work covers the equivalent-waveguide design theory, microstrip-to-SIW transition, longitudinal slot radiators, HFSS parametric optimisation, and the simulated impedance and radiation performance.

The written report is the main document of this repository; the `models/` directory archives the saved HFSS project revisions produced along the way.

## Contents

| Path | Description |
| --- | --- |
| `report/siw-slot-antenna-8ghz-final-report.pdf` | Final project report, 35 pages (author names and student numbers removed from the title page; technical content unchanged). |
| `models/*.aedt` | Seven saved Ansys HFSS project revisions, original filenames preserved. |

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

## Simulated performance (from the report)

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

The report also discusses the observed parametric trends (slot length dominates resonant frequency, slot width controls coupling and matching depth, lateral offset controls radiation), the limitations of an idealised model (PEC conductors, no connector model), and future work (extended slot arrays, via-loaded or stepped transitions for wider bandwidth, fabrication and measurement).

## HFSS model revisions

`models/` contains seven saved revisions; the report describes the final optimised geometry rather than a specific file:

| File | Description |
| --- | --- |
| `project1(finish2).aedt` | Most complete revision; saved with a solved-state flag. |
| `project1(finish).aedt` | Same saved geometry and solution settings, different solution/display state. |
| `project1.aedt` | Earlier project revision. |
| `tryout.aedt`, `tryout1.aedt`, `tryout2.aedt`, `tryout3.aedt` | Trial revisions. |

What the archived revisions contain (checked in `project1(finish2).aedt`): Ansys Electronics Desktop Student 2025 R2, design `HFSSDesign1`, HFSS Terminal Network solution type, adaptive solution at 8 GHz, fast frequency sweep 6–12 GHz with 121 points, maximum 20 adaptive passes, maximum delta S 0.02.

Known gap: those revisions use a wave port and a 6–12 GHz sweep, while the report describes a lumped port and a 4–12 GHz sweep. The `.aedt` file that produced the reported results is therefore not identified among the archived revisions, and no file here has been re-solved to reproduce the reported numbers. The report is the authoritative description of the final design.

## Opening and re-solving

1. Open a `.aedt` file in a compatible version of Ansys Electronics Desktop / HFSS.
2. Inspect geometry, materials, port, boundaries and `Setup1` before solving.
3. Validate the model, then solve `Setup1` and its frequency sweep.
4. Regenerate the S-parameter and far-field reports from the resulting solution.

`.aedtresults` directories are not included: the solved-state flags do not mean cached solution data is present, so a fresh solve is required.

## Repository scope

This repository contains the final report, the archived model revisions, and documentation. It excludes generated solver data, autosave files, presentation templates, and intermediate report drafts. Original model files are preserved without modification.
