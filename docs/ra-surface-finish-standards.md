# CNC Acrylic (PMMA) Surface Finish Standards (`Ra 1.6` to `Ra 0.1`)

> Source: **AcrylicFabWorks** ([CNC Acrylic Surface Finish Standards](https://acrylicfabworks.com/resources/acrylic-surface-finish-ra-standards/))

## Five-Grade Objective Roughness Scale

| Grade | Designation | Roughness (`Ra`) | Visual & Optical Result | Recommended Surfaces | Relative Cost |
|---|---|---|---|---|---|
| 1 | `ROUTED` | `1.6 µm` | Frosted matte; fine cutter tracks | Hidden mounting faces, structural brackets, gasket grooves | `1.0x` |
| 2 | `ROUTED SUPER FINISH` | `0.8 µm` | Semi-translucent; soft diffusion | Non-optical equipment panels & covers | `1.2x` |
| 3 | `DIAMOND MILLED` | `0.4 µm` | Clear-translucent straight off diamond cutter; sharp edges | Industrial sight blocks & sharp-edge features | `1.5x` |
| 4 | `DIAMOND MILLED SUPER FINISH` | `0.2 µm` | Clear glass-like finish with high geometric flatness | Analytical flow cells, optical prisms, internal galleries | `1.9x` |
| 5 | `DIAMOND MILLED SUPER FINISH POLISHED` | `0.1 µm` | Crystal water-clear mirror finish (`>=92%` light transmission) | IVD manifolds, microfluidic read windows, optical lenses & light guides | `2.4x` |

## Managing Dimensional Shift on Tight Tolerances

Mechanical buffing or solvent vapor polishing can shift outer dimensions by **`0.01–0.05 mm`** and slightly round sharp corners. On `±0.01 mm` mating bores or O-ring seats, annotate your 2D drawing explicitly:

```text
GENERAL SURFACES: Grade 1 ROUTED (Ra 1.6)
OPTICAL WINDOWS & WETTED BORES: Grade 5 DIAMOND MILLED SUPER FINISH POLISHED (Ra 0.1)
CRITICAL ±0.01 mm O-RING BORES: Mask prior to vapor polishing; verify on CMM after annealing.
```
