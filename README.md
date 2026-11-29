# MECH 501 Final Project — NACA 0012 & NACA 2412 Airfoil RANS Study

**Authors:** Vincenzo Bigattini & Jensen Booler  
**Flow Conditions:** $Re_c = 6.0 \times 10^6$, incompressible (`simpleFoam`), $U_\infty = 1.0\text{ m/s}$, $\nu = 1.6667 \times 10^{-7}\text{ m}^2/\text{s}$, $\alpha = 4.0^\circ$, $A_{\text{ref}} = 0.01\text{ m}^2$

This repository contains the OpenFOAM case setups, mesh generation scripts, post-processing code, and plots for our MECH 501 project comparing turbulence models ($k\text{-}\omega$ SST vs. Spalart-Allmaras), near-wall treatments (wall-resolved vs. wall functions), and camber effects (NACA 0012 vs. NACA 2412).

---

## Repository Layout
- `setup/` — OpenFOAM case dictionaries (`0/`, `constant/`, `system/`) for all simulated cases (`naca0012`, `naca0012_base`, `naca0012_sa_h1`, `naca0012_sst_wf`, `naca2412`).
- `scripts/` — Gmsh C-grid generators (`generate_mesh.py`, `generate_mesh_2412.py`), mesh conversion script (`setup_meshes.sh`), $y^+$ and GCI scripts (`compute_yplus.py`, `run_gci_report.py`), and plotting scripts.
- `plots/` & `figures/` — GCI, runtime, $C_p$, mesh comparison, and eddy-viscosity images used in the report and slides.
- `docs/` — Working notes for Phase 1 GCI verification (`GCI_VERIFICATION.md`) and Phase 2 runs (`notes_phase2.md`).

*(Note: `runs/` directories and generated `polyMesh` files are excluded from the submission zip to stay under the 20 MB limit; they can be regenerated using the steps below.)*

---

## Phase 1: Grid Independence Study (NACA 0012, $k\text{-}\omega$ SST)

We generated three structured C-grids with a constant refinement ratio $r = \sqrt{2} \approx 1.414$ and checked grid sensitivity using ASME V&V 20.

| Grid | Mesh File | Hex Cells | $\Delta y_1$ | Mean $y^+$ | Max $y^+$ | Iterations | $C_l$ | $C_d$ | $C_{m,\text{pitch}}$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **$h_3$ (Coarse)** | `naca_0012_h3.msh` | 30,504 | $1.50 \times 10^{-5}\text{ m}$ | 1.82 | 3.72 | 2,500 | 0.3951 | 0.0410 | -0.0023 |
| **$h_2$ (Medium)** | `naca_0012_h2.msh` | 61,600 | $1.06 \times 10^{-5}\text{ m}$ | 1.31 | 2.81 | 5,000 | 0.3910 | 0.0333 | -0.0004 |
| **$h_1$ (Fine)**   | `naca_0012_h1.msh` | 123,504 | $0.75 \times 10^{-5}\text{ m}$ | **0.93** | 2.11 | 2,500 | 0.4033 | 0.0270 | +0.0008 |

- **GCI takeaway:** $C_l$ oscillates slightly across the three meshes ($R = -3.03$, half-range spread $\pm 1.52\%$), while $C_d$ drops monotonically ($R = +0.82$, $p_{\text{obs}} = 0.58$) but is not yet grid-independent ($\text{GCI}_{21} = 70.0\%$ with $F_s = 3.0$, $C_{d,\text{ext}} = 0.0207$).
- **Stability notes:** To prevent startup blow-ups (`sigFpe`) on the $y^+ \le 1$ grids, we used tightened under-relaxation ($p = 0.2$, $U = k = \omega = 0.5$, `nNonOrthogonalCorrectors 2;`), `cellLimited Gauss linear 1;` gradient limiters, and field mapping from the coarser grid:
  ```bash
  mapFields ../naca0012_h2 -sourceTime 5000 -consistent
  ```

---

## Phase 2: Model Comparison, Wall Functions & Camber Study

### Results Summary & Experimental Benchmarks (Cases A–E)
| Case / Reference | Airfoil | Model | Near-Wall | Cells | Mean $y^+$ | $C_l$ | $C_d$ | $C_{m,\text{pitch}}$ | $L/D$ |
| :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **NASA TMR / Ladson** | NACA 0012 | Exp. (tripped) | — | — | — | 0.445 | 0.0083 | ~0.000 | ~54 |
| **Case A** | NACA 0012 | $k\text{-}\omega$ SST | WR ($y^+ \le 1$) | 123,504 | 0.93 | 0.4033 | 0.02699 | +0.00081 | 14.9 |
| **Case B** | NACA 0012 | Spalart-Allmaras | WR ($y^+ \le 1$) | 123,504 | 0.24 | 0.4658 | 0.00432 | -0.00525 | 107.7 |
| **Case C** | NACA 0012 | $k\text{-}\omega$ SST | WF (`nutk`) | 24,124 | 47.1 | 0.4192 | 0.02796 | -0.00334 | 15.0 |
| **Abbott & von Doenhoff** | NACA 2412 | Exp. (smooth) | — | — | — | 0.650 | 0.0070 | -0.050 | ~93 |
| **Case D** | NACA 2412 | $k\text{-}\omega$ SST | WF (`nutk`) | 123,504 | 563.1 | 0.6568 | 0.02869 | -0.05459 | 22.9 |
| **Case E** | NACA 2412 | Spalart-Allmaras | WF (`Spalding`) | 123,504 | 554.9 | 0.6919 | 0.01107 | -0.05409 | 62.5 |

### Serial Runtime Comparison (NACA 0012 on `cpupool1`)
| Case | Cells | Iterations | CPU Time | Wall-Clock Time | Speedup |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Case A ($k\text{-}\omega$ SST WR)** | 123,504 | 2,500 | 1,590 s | 1,785 s (29.8 min) | 1.0x |
| **Case B (SA WR)** | 123,504 | 2,500 | ~1,160 s | 1,277 s (21.3 min) | 1.4x |
| **Case C ($k\text{-}\omega$ SST WF)** | 24,124 | 3,000 | 168 s | 199 s (3.3 min) | **9.0x** |

### Main Findings
- **SA vs. $k\text{-}\omega$ SST (NACA 0012):** Wall-resolved SA (Case B) matches attached wind-tunnel lift well ($C_l = 0.4658$, $+4.7\%$ vs. Ladson) and runs $1.4\times$ faster than SST, though it underpredicts total drag ($C_d = 0.00432$) and wall shear ($y^+ = 0.24$). Wall-resolved SST (Case A) predicts lower lift ($C_l = 0.4033$) and much higher drag ($C_d = 0.02699$), likely driven by first-order upwind turbulence convection and unconverged drag.
- **Wall functions (Case C):** Coarsening the NACA 0012 grid into the log-law region ($y^+ = 47.1$, $24.1\text{k}$ cells) cuts cell count by $80.5\%$ and runtime by $88.8\%$ ($9.0\times$ faster) while staying within $+3.96\%$ in $C_l$ and $+3.59\%$ in $C_d$ of Case A.
- **Camber effects (Cases D & E):** Adding $2\%$ camber raises SST lift to $C_l = 0.6568$ ($+1.0\%$ vs. Abbott & von Doenhoff) and shifts $C_{m,\text{pitch}}$ to $-0.055$. Note that the NACA 2412 grid had mean $y^+ \approx 555\text{--}563$ (above the standard $30 \le y^+ \le 300$ log-law band), which degrades wall-function accuracy.

---

## How to Reproduce (OpenFOAM v2412)
1. **Generate and convert the meshes:**
   For the NACA 0012 grid triad ($h_3, h_2, h_1$):
   ```bash
   module load openfoam/v2412 gmsh
   bash scripts/setup_meshes.sh
   ```

   For the NACA 0012 wall-function mesh (Case C):
   ```bash
   mkdir -p data
   python3 scripts/generate_mesh.py wf 0012
   gmsh -3 -format msh2 naca_0012_wf.geo -o data/naca_0012_wf.msh
   gmshToFoam data/naca_0012_wf.msh -case setup/naca0012_sst_wf
   ```
   For the NACA 2412 Mesh (Cases D & E):
   ```bash
   mkdir -p data
   python3 scripts/generate_mesh_2412.py h1
   gmsh -3 -format msh2 naca_2412_h1.geo -o data/naca_2412_h1.msh
   gmshToFoam data/naca_2412_h1.msh -case setup/naca2412/sst_h1
   cp -r setup/naca2412/sst_h1/constant/polyMesh setup/naca2412/sa_h1/constant/
   ```
2. **Run a case (example: Case B, Spalart-Allmaras on $h_1$):**
   ```bash
   mkdir -p runs/naca0012_sa_h1
   cp -r setup/naca0012_sa_h1/* runs/naca0012_sa_h1/
   cp -r setup/naca0012/h1/constant/polyMesh runs/naca0012_sa_h1/constant/
   simpleFoam -case runs/naca0012_sa_h1 | tee runs/naca0012_sa_h1/log.simpleFoam
   ```

3. **Compute $y^+$, run GCI checks, and regenerate plots:**
   ```bash
   simpleFoam -postProcess -func wallShearStress -latestTime -case runs/naca0012_sa_h1
   python3 scripts/compute_yplus.py runs/naca0012_sa_h1 2500 3.75e-06
   python3 scripts/run_gci_report.py
   python3 scripts/plot_presentation_charts.py
   ```