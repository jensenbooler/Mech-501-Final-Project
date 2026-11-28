# Phase 1: Grid Convergence & Discretization Uncertainty Analysis

**Case:** NACA 0012 Grid Convergence ($Re_c = 6.0 \times 10^6$, $\alpha = 4.0^\circ$, `simpleFoam`, $k\text{-}\omega$ SST)  
**Refinement Ratio:** $r = \sqrt{2} \approx 1.414$

---

## 1. Converged Force and Mesh Metrics

| Metric / Parameter | Coarse Grid ($h_3$) | Medium Grid ($h_2$) | Fine Grid ($h_1$) |
| :--- | :---: | :---: | :---: |
| **Hex Cells ($N$)** | 30,504 | 61,600 | 123,504 |
| **Mean Airfoil $y^+$** | 1.82 | 1.31 | **0.93** |
| **Max Airfoil $y^+$** | 3.72 | 2.81 | 2.11 |
| **Converged Lift ($C_l$)** | **0.395056** | **0.391010** | **0.403262** |
| **Converged Drag ($C_d$)** | **0.040999** | **0.033308** | **0.026992** |
| **Pressure Drag ($C_{d,p}$)** | 0.034284 | 0.026298 | 0.015512 |
| **Viscous Drag ($C_{d,v}$)** | 0.006716 | 0.007009 | 0.011480 |
| **Pitching Moment ($C_m$)** | -0.002279 | -0.000370 | +0.000810 |

---

## 2. ASME V&V 20 Discretization Uncertainty Analysis

Using constant grid refinement factor $r = \sqrt{2} \approx 1.414$:

| Quantity ($\phi$) | Step Error $\varepsilon_{32}$ | Step Error $\varepsilon_{21}$ | Convergence Ratio ($R$) | Apparent Order ($p$) | Zero-Grid Value ($\phi_{\text{ext}}$) | Numerical Uncertainty ($\text{GCI}_{21}$) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Lift ($C_l$)** | $+0.004046$ | $-0.012252$ | $-3.0282$ *(Oscillatory, $|R|>1$)* | N/A | $0.397136$ *(Mean)* | $\Delta_{\text{osc}} / \phi_1 = \mathbf{\pm 1.52\%}$ |
| **Drag ($C_d$)** | $+0.007691$ | $+0.006316$ | $+0.8212$ *(Monotonic)* | $0.57$ *(Observed)*<br>$2.00$ *(Formal)* | $-0.00135$ *(Obs.)*<br>$0.02068$ *(Formal)* | $322.5\%$ *(Obs., $F_s=3.0$)*<br>$\mathbf{70.0\%}$ *(Formal $p=2.0$, $F_s=3.0$)* |

---

## 3. Technical Notes

### 1. Lift Discretization Spread ($C_l$)
- **Non-Asymptotic Oscillation:** Lift exhibits sign-alternating behavior between refinement levels ($e_{a,21} = 3.04\%$, $R = -3.03 < -1$), so logarithmic apparent order and formal GCI do not apply.
- **Uncertainty Bound:** Discretization spread is bounded via the three-grid half-range:
  $$\Delta_{\text{osc}} = \frac{1}{2} |C_{l,1} - C_{l,2}| = \frac{1}{2} |0.403262 - 0.391010| = 0.006126$$
  $$\frac{\Delta_{\text{osc}}}{C_{l,1}} = \mathbf{\pm 1.52\%}$$

### 2. Drag Discretization Uncertainty ($C_d$)
- **Monotonic Decay:** Total drag decreases monotonically across the triad ($0.0410 \to 0.0333 \to 0.0270$), with viscous drag settling toward physical boundary-layer levels as near-wall cells resolve.
- **Apparent Order Depletion ($p_{\text{obs}} = 0.57$):** Order degradation below theoretical second-order is driven by first-order upwind convective discretization (`bounded Gauss upwind`) on turbulence transport terms (`div(phi,k)` and `div(phi,omega)`) and high streamwise cell aspect ratios across the $25c$ downstream wake.
- **Conservative Safety Factor ($F_s = 3.0$):** Because $p_{\text{obs}}$ differs substantially from the formal second-order scheme ($p = 2.0$), ASME V&V 20 prescribes $F_s = 3.0$, yielding $\text{GCI}_{21,\text{formal}} = \mathbf{70.0\%}$ and an extrapolated infinite-grid drag of $C_{d,\text{ext}} = 0.02068$.

### 3. Near-Wall Resolution Verification
- Fine grid $h_1$ achieves an area-weighted $\text{mean } y^+ = 0.93$ (peak $y^+ = 2.11$ at the leading-edge suction peak), verifying first-cell placement within the viscous sublayer ($y^+ \le 1.0$) for low-$Re$ SST integration.