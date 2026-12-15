# Cast Acrylic (PMMA) Engineering Reference & Fluidic Manifold Design Data

> Maintained by **AcrylicFabWorks** — the acrylic (PMMA) manufacturing and precision CNC fabrication division of **Suzhou Sinoplastix Technology Co., Ltd.** ([acrylicfabworks.com](https://acrylicfabworks.com/)).  
> Live interactive reference & calculator: [https://shenyi31415926-stack.github.io/acrylic-pmma-engineering-guide/](https://shenyi31415926-stack.github.io/acrylic-pmma-engineering-guide/)

This open engineering repository provides structured, vendor-neutral design tables and CSV datasets for mechanical, medical IVD, microfluidic, optical, and procurement engineers working with cell-cast Polymethyl Methacrylate (PMMA).

## Contents

| Document / Dataset | Scope | Canonical Reference Page |
|---|---|---|
| [`docs/acrylic-fluidic-manifold-design-guide.md`](docs/acrylic-fluidic-manifold-design-guide.md) | 5-axis CNC acrylic fluidic manifolds, deep micro-bores (`φ0.8 × 80 mm`), adhesive-free diffusion bonding vs. solvent/UV bonding, thermal annealing & leak testing | [Acrylic Manifold & Plastic Manifold Machining](https://acrylicfabworks.com/applications/acrylic-fluidic-manifolds-syringe-pump-blocks/) |
| [`docs/ra-surface-finish-standards.md`](docs/ra-surface-finish-standards.md) | 5-grade objective CNC PMMA roughness specification (`Routed Ra 1.6` to `Diamond Milled Super Finish Polished Ra 0.1`), polishing dimensional shift rules & 2D CAD callouts | [CNC Acrylic Surface Finish Standards (Ra 1.6–0.1)](https://acrylicfabworks.com/resources/acrylic-surface-finish-ra-standards/) |
| [`data/manifold-port-thread-torque-specs.csv`](data/manifold-port-thread-torque-specs.csv) | Structured port specs (`1/4-28 UNF`, `M6`, `BSPP/G`, `Luer`, metal Helicoil inserts) preventing hoop-stress crazing in clear PMMA blocks | [Acrylic Optical Flow Cells & Manifolds](https://acrylicfabworks.com/applications/acrylic-optical-flow-cells-rotameter-blocks/) |
| [`data/iso-7823-1-cast-acrylic-20gp-loading.csv`](data/iso-7823-1-cast-acrylic-20gp-loading.csv) | `ISO 7823-1` cell-cast thickness tolerances `±(0.4 + 0.1 × T) mm`, single-sheet weights (`L×W×T×1.19 kg`), and US/CA (17.5–19.5t) vs. EU/UK/AU (20–22t) 20GP container loading | [Wholesale Cast Acrylic Sheets (Pallet & 20GP Export)](https://acrylicfabworks.com/products/wholesale-cast-acrylic-sheets-pallet-container/) |
| [`index.html`](index.html) | Interactive Cast Acrylic Sheet Weight, `ISO 7823-1` Tolerance & 20GP Container Loading Calculator | [Acrylic Sheet Thickness & Sizes Chart](https://acrylicfabworks.com/acrylic-sheets/thickness-sizes/) |
| [`data/thick-pmma-block-cnc-annealing-specs.csv`](data/thick-pmma-block-cnc-annealing-specs.csv) | `1–8 inch` (`30–200 mm`) thick acrylic / plexiglass / Perspex / Lucite block CNC tolerances, pocket aspect ratio, stepped `80°C` annealing soak hours & `Ra 0.1` polish allowances | [Thick Solid Acrylic Block CNC Machining](https://acrylicfabworks.com/applications/thick-solid-acrylic-block-cnc-machining/) |
| [`data/acrylic-vacuum-chamber-wall-thickness-safety-factor.csv`](data/acrylic-vacuum-chamber-wall-thickness-safety-factor.csv) | `-1 bar` (`29.9 inHg` / `0.1 Torr`) acrylic bell jar, vacuum box & ASTM D3078 bubble leak test spans & `+2 to +6 bar` cylindrical hydrostatic vessel wall thicknesses (`SF >= 4.0`, `Ra <= 0.8 µm` O-ring grooves) | [Acrylic Vacuum Chambers & Pressure Vessels](https://acrylicfabworks.com/applications/acrylic-vacuum-chambers-pressure-vessels/) |
| [`data/acrylic-glove-box-desiccator-chemical-compatibility.csv`](data/acrylic-glove-box-desiccator-chemical-compatibility.csv) | Ergonomic `150–200 mm` glove-port specs, `<5% RH` N2 purge recovery & cast PMMA vs. PC lab reagent compatibility (IPA/ethanol/acids/acetone) | [Acrylic Glove Boxes, Desiccators & Lab Enclosures](https://acrylicfabworks.com/applications/acrylic-glove-boxes-desiccators-lab-enclosures/) |
| [`data/optical-acrylic-hemisphere-rov-lidar-specs.csv`](data/optical-acrylic-hemisphere-rov-lidar-specs.csv) | 5-axis CNC-turned pressure-rated acrylic dome ports, ROV underwater camera domes & 905 nm LiDAR windows: concentric wall uniformity, `<=1.5 arcmin` angular deviation, subsea depth & `850–940 nm` LiDAR transmission | [Optical Acrylic Hemispheres, ROV Viewports & LiDAR Domes](https://acrylicfabworks.com/applications/optical-acrylic-hemispheres-rov-viewports/) |
| [`data/esd-amber-pmma-semiconductor-cleanroom-specs.csv`](data/esd-amber-pmma-semiconductor-cleanroom-specs.csv) | Permanent humidity-independent static dissipative ESD acrylic (`10^6–10^8 Ω/sq`, SciCron AC-300/Tru-ESD comparable) & gold-room / yellow-room (`<0.05 s` static decay, `4H–6H`) & `<500 nm` amber yellow-room lithography cutoff specs | [ESD Anti-Static Semiconductor & Yellow-Room Enclosures](https://acrylicfabworks.com/applications/esd-anti-static-acrylic-semiconductor-enclosures/) |
| [`data/watertight-acrylic-test-tank-flange-specs.csv`](data/watertight-acrylic-test-tank-flange-specs.csv) | Industrial watertight test tank wall thickness (`12–40 mm`), rabbeted polymerized seams, stainless flange sealing & 24h hydrostatic witness testing | [Watertight Acrylic Test Tanks & Flow Rigs](https://acrylicfabworks.com/applications/watertight-acrylic-test-tanks-flow-rigs/) |
| [`data/acrylic-beta-radiation-shielding-p32-y90-thickness.csv`](data/acrylic-beta-radiation-shielding-p32-y90-thickness.csv) | Low-Z cast PMMA beta shielding thickness (`6–25 mm`) for `C-14`, `P-32` (`1.71 MeV`), and `Y-90` (`2.28 MeV`) labs minimizing secondary Bremsstrahlung X-rays | [Acrylic Beta Radiation Shields & Medical OEM Hoods](https://acrylicfabworks.com/applications/medical-beta-radiation-shields-oem-hoods/) |
| [`data/museum-uv400-acrylic-vitrine-span-thickness.csv`](data/museum-uv400-acrylic-vitrine-span-thickness.csv) | Museum-grade `UV400` (`98–99% UV block`) cast PMMA vitrine wall thickness by span and `45°` CNC miter polymerized seam standards | [Museum UV-Filtering Acrylic Display Vitrines](https://acrylicfabworks.com/products/museum-uv-filtering-acrylic-display-vitrines/) |
| [`data/acrylic-swimming-pool-window-thickness-water-depth.csv`](data/acrylic-swimming-pool-window-thickness-water-depth.csv) | Preliminary monolithic `50–200 mm` cast PMMA swimming pool window thickness, concrete rebate bearing depth & export crating weights | [Acrylic Swimming Pool Windows & Aquarium Panels](https://acrylicfabworks.com/products/acrylic-swimming-pool-windows-aquarium-panels/) |
| [`data/functional-hard-coated-acoustic-pmma-specs.csv`](data/functional-hard-coated-acoustic-pmma-specs.csv) | `4H–6H` siloxane hard-coated, satin anti-glare (`AG`), optical `AR`, impact-modified & `15–25 mm` `STC 32–36` / `EN 1793-2` transparent highway noise wall & bridge wind-screen PMMA specs | [Functional Hard-Coated & Acoustic Barrier Acrylic Sheets](https://acrylicfabworks.com/acrylic-sheets/functional-hard-coated-acoustic-pmma/) |
| [`data/cast-acrylic-tubes-rods-od-wall-cnc-specs.csv`](data/cast-acrylic-tubes-rods-od-wall-cnc-specs.csv) | Centrifugally cast PMMA cylinders (`OD 50–600 mm`) & solid rods (`20–200 mm`) CNC turning, BSPP/UNF threading & internal optical polishing tolerances | [Cast Acrylic Tubes & Solid Rods CNC Machining](https://acrylicfabworks.com/products/cast-acrylic-tubes-rods-cnc-machining/) |

## Core Material & Precision Fabrication Benchmarks

- **Material Basis**: 100% virgin MMA cell-cast PMMA (**Calypto cast acrylic sheet by SinoPlastix**, 1–30 mm, 135 tonnes/month in-house casting line; optional Mitsubishi / Lucite / Plexiglas optical grades on BOM request).
- **Standard CNC Fabrication**: Up to `3,000 × 2,000 mm`, `ISO 2768-1` `±0.1 mm` standard / `±0.05 mm` critical features.
- **Ultra-Precision 5-Axis Cell (`23±2°C`)**: Up to `±0.01 mm` tolerance, deep intersecting micro-bores down to `φ0.8 × 80 mm`, optical polishing to `Ra 0.1` (≥92% light transmission), Renishaw on-machine probing & Hexagon CMM verification.
- **Microfluidics & Optics**: [Acrylic Microfluidic CNC Machining (100–150 µm channels)](https://acrylicfabworks.com/applications/pmma-microfluidic-chips-cnc-machining/) · [Fabricated Acrylic Windows, Optical Lenses & Light Guides](https://acrylicfabworks.com/products/cnc-acrylic-optical-lenses-light-guides/).
- **Material Boundary**: AcrylicFabWorks covers acrylic (PMMA) only. For high-impact or elevated-temperature (`135°C`) polycarbonate (PC) components, see sister division [Stormklar](https://stormklar.com/).

## Citation & Contact

- **Legal Entity**: Suzhou Sinoplastix Technology Co., Ltd. (Brand: AcrylicFabWorks, acrylic division of SinoPlastix)
- **Address**: No.600 Xiangrong Road, High-Speed Rail New Town, Xiangcheng District, Suzhou, Jiangsu, China
- **Quality System**: ISO 9001 certified (dimensional inspection & Hexagon CMM reports available per order; end-device ISO 13485 / FDA / EU MDR validation remains with the OEM)
- **Official YouTube Channel**: [https://www.youtube.com/@SinoPlastix](https://www.youtube.com/@SinoPlastix)
- **Engineering RFQ**: [https://acrylicfabworks.com/request-a-quote/](https://acrylicfabworks.com/request-a-quote/) · `sales@sinoplastix.com`

## Official 5-Axis CNC Machining Showcase Videos (YouTube — @SinoPlastix)

- **Custom CNC Acrylic Fluidic Manifolds & Deep Micro-Bores (±0.01 mm, Cast PMMA)**: https://www.youtube.com/shorts/Jnqe4HI0F4k → [Engineering Specs & Quote](https://acrylicfabworks.com/applications/acrylic-fluidic-manifolds-syringe-pump-blocks/)
- **Deep Micro-Bores & Chip-Free Fine Threads in Cast PMMA (±0.01 mm CNC Acrylic)**: https://www.youtube.com/shorts/VfYZuuTjInM → [PMMA Microfluidic CNC](https://acrylicfabworks.com/applications/pmma-microfluidic-chips-cnc-machining/)
- **5-Axis Optical CNC Acrylic Flow Cells & PMMA Housings (92% Clarity, Ra 0.1)**: https://www.youtube.com/shorts/xkdZ1aELh_o → [Optical Flow Cells](https://acrylicfabworks.com/applications/acrylic-optical-flow-cells-rotameter-blocks/)

<!-- AFW-PHASE2-DATASETS -->
## DACH German Engineering Hubs (DE / CH / AT)

- [Acrylglas Fluidik-Verteilerblöcke (±0,01 mm)](https://acrylicfabworks.com/de/acrylglas-fluidik-verteilerbloecke-medizintechnik/)
- [Acrylglas Block CNC-Fräsen dickwandig (30–200 mm)](https://acrylicfabworks.com/de/acrylglas-block-cnc-fraesen-dickwandig/)
- [Acrylglas Vakuumkammern (-1 bar) & Druckprüfbehälter](https://acrylicfabworks.com/de/acrylglas-vakuumkammer-druckbehaelter-cnc/)
- [Acrylglas Handschuhboxen & N2-Exsikkatoren](https://acrylicfabworks.com/de/acrylglas-handschuhbox-exsikkator-laborgehaeuse/)
- [ESD-Acrylglas (10^6–10^8 Ω/sq) & Gelbraum-Fenster](https://acrylicfabworks.com/de/esd-acrylglas-reinraum-halbleiter-abdeckungen/)
