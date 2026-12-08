# 3D Conjugate Heat Transfer (CHT) Analysis of an Aluminum Heat Sink.

Steady-state 3D Conjugate Heat Transfer (CHT) simulation of an 11-fin aluminum heat sink under forced-air cross-flow cooling using **Ansys Discovery** and **Ansys Fluent (2026 R1)**.

## 1. Geometry & Boundary Conditions
* **Heat Sink:** 11-fin extruded Aluminum (`130 mm × 50 mm × 55 mm` overall; `5.0 mm` base thickness; `5.0 mm` fin spacing).
* **Fluid Domain:** Rectangular wind tunnel (`210 mm × 60 mm × 60 mm`) with `30 mm` upstream and `50 mm` downstream buffers, creating an `83.3%` frontal area blockage in cross-flow orientation.
* **Thermal Load:** `50 W` uniform heat flux (`7,786 W/m²`) applied to the base footprint (`heat_source`).
* **Airflow Inlet:** `2.0 m/s` uniform velocity at `25 °C` (`0 Pa` gauge pressure outlet; adiabatic tunnel walls).

## 2. Meshing & Numerical Setup
* **Mesh Strategy:** Conformal shared-topology mesh (`< 1.0M` elements) with `3` prism inflation layers grown across all `53` wetted aluminum-air faces to resolve near-wall velocity and thermal gradients.
* **Solver:** Pressure-based steady-state solver, **SST k-ω** turbulence model, and **Energy** equation enabled with coupled fluid-solid interface walls.
* **Verification:** Iterative residuals converged below `1e-6` (energy) and `1e-3` (continuity/momentum) within `300` iterations, achieving a **0.066% net global heat balance error** (`50.01 W` in vs. `49.97 W` out).

## 3. Quantitative Results Summary

| Performance Metric | Value | Engineering Note |
| :--- | :--- | :--- |
| **Average Base Temperature ($T_{\text{base,avg}}$)** | `54.91 °C` | `29.91 °C` rise above `25 °C` ambient |
| **Peak Solid Temperature ($T_{\text{max}}$)** | `57.85 °C` | `2.94 °C` conductive spreading gradient across base |
| **Base-to-Ambient Thermal Resistance ($R_{\text{th}}$)** | `0.60 °C/W` | Keeps junction well below `85 °C` electronics limit |
| **Total Pressure Drop ($\Delta P_{\text{total}}$)** | `95.13 Pa` | Driven by cross-flow form drag and fin separation |
| **Peak Bypass Velocity ($V_{\text{max}}$)** | `12.09 m/s` | ~6× acceleration through `5 mm` top/side clearances |
| **Ideal Aerodynamic Pumping Power ($P_{\text{pump}}$)** | `0.69 W` | At `0.0072 m³/s` (`15.26 CFM`) volumetric flow rate |

## 4. Flow & Thermal Visualizations

### Surface & Fluid Temperature Distribution
![Temperature Contour](temp_contour.png)

### Cross-Flow Velocity Field & Bypass Jet
![Velocity Contour](velocity_contour.png)

### 3D Airflow Pathlines
![3D Pathlines](pathlines.png)

### Steady-State Base Temperature Convergence
![Convergence Plot](convergence_temp.png)
