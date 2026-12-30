# 1.5-Tonne Automotive Mechanical Scissor Jack — Kinematics, Stress, Buckling & 3D CAD

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![CAD](https://img.shields.io/badge/CAD-SolidWorks%20%7C%20STL-red)
![FEA](https://img.shields.io/badge/FEA-ANSYS%20Static%20%26%20Buckling-yellow)
![Domain](https://img.shields.io/badge/Domain-Machine%20Design-green)

A complete **Mechanical Engineering Machine Design & Structural Analysis** project modeling a **1.5-tonne (14.715 kN) automotive scissor jack**. It covers linkage kinematics, ISO trapezoidal power-screw mechanics, self-locking verification, combined Von Mises screw stress, M10 pivot pin double shear, Euler column buckling across three arm materials, a parametric 3D binary STL CAD assembly, and a step-by-step **SolidWorks & ANSYS** replication guide.

> **Author:** Purvesh Dnyaneshwar Chaudhari — B.Tech Mechanical Engineering, Gangamai College of Engineering, Nagaon (Dhule)  
> **Portfolio Companion:** Follows [`disc-brake-rotor-analysis`](https://github.com/purvesh9850/disc-brake-rotor-analysis) (Thermal-Structural FEA) with a pure **Kinematics, Machine Design & Buckling** project.

---

## 1. Design Specifications

| Parameter | Symbol | Value | Notes |
|---|---|---|---|
| Rated Lifting Capacity | $W$ | 1,500 kg (**14,715 N**) | Static vertical load ($g = 9.81\text{ m/s}^2$) |
| Arm Pin-to-Pin Length | $L$ | **200 mm** | 4 symmetric arms (2 upper, 2 lower) |
| Base + Saddle Offset | $h_0$ | **55 mm** | Combined base plate & saddle height |
| Elevation Angle Range | $\theta$ | **15° to 65°** | Lift range **158.5 mm → 417.5 mm** |
| Horizontal Trunnion Span | $S$ | **386.4 mm → 169.0 mm** | $S = 2L\cos\theta$ |
| Power Screw Standard | — | **Tr24 × 5** | ISO metric trapezoidal, single-start ($\beta = 15^\circ$) |
| Mean / Core Diameter | $d_m / d_c$ | **21.5 mm / 18.5 mm** | Material: EN8 / AISI 1045 ($S_y = 450\text{ MPa}$) |
| Friction Coefficients | $\mu / \mu_c$ | **0.15 / 0.12** | Lightly lubricated steel thread / thrust collar ($r_c = 14\text{ mm}$) |
| Crank / Ratchet Handle | $L_h$ | **350 mm** | For manual operator effort calculation |
| Pivot Pins | $d_{\text{pin}}$ | **M10 (10 mm)** | EN8 steel in double shear |
| Arm Cross-Section | $A / I_{\min}$ | **184.0 mm² / 3,020.99 mm⁴** | Stamped U-channel (26 mm web × 14 mm flange × 4 mm thick) |

> **Design Iteration Note:** An initial **Tr16×4** screw yielded under worst-case full load at $\theta = 15^\circ$ ($\text{FoS} = 0.59$). Upgrading to **Tr24×5** in EN8/AISI 1045 keeps combined Von Mises stress safely below yield across the full stroke.

---

## 2. Verified Analytical Results

### A. Power Screw & Linkage Mechanics (Tr24 × 5, EN8 Steel)

| Metric | Worst-Case ($\theta = 15^\circ$) | Typical Mid-Lift ($\theta = 30^\circ$) |
|---|---|---|
| Lift Height $H$ | 158.5 mm | 255.0 mm |
| Axial Screw Tension $F_s = W\cot\theta$ | **54.92 kN** | **25.41 kN** |
| Single Arm Compression $F_{\text{arm}} = W/(2\sin\theta)$ | **28.43 kN** | **14.68 kN** |
| Total Raising Torque $T_R$ (thread + collar) | **229.21 N·m** | **106.06 N·m** |
| Handle Force ($L_h = 350\text{ mm}$) | **654.9 N** | **303.0 N** |
| Screw Direct Tensile Stress $\sigma_t$ | 204.3 MPa | — |
| Screw Torsional Shear Stress $\tau_t$ | 110.2 MPa | — |
| Screw Von Mises Stress $\sigma_{\text{vm}}$ | **279.5 MPa** | **129.3 MPa** |
| **Screw Factor of Safety (FoS)** | **1.61 (PASS)** | **3.48 (PASS)** |
| **Pivot Pin Shear Stress / FoS** ($\theta = 15^\circ$) | **181.0 MPa / FoS 1.43** | — |

- **Lead Angle ($\alpha$):** $4.234^\circ$  
- **Effective Friction Angle ($\phi' = \arctan(\mu / \cos 15^\circ)$):** $8.827^\circ$  
- **Self-Locking Condition ($\phi' > \alpha$):** **TRUE (Safe — will not overhaul/drop under load)**  
- **Overall Mechanical Efficiency ($\eta$):** **19.07%**

### B. Arm Material Comparison — Yield & Euler Buckling ($\theta = 15^\circ$, $F_{\text{arm}} = 28.43\text{ kN}$)

| Material | $P_{cr}$ (kN) | Yield FoS ($\theta=15^\circ$) | Buckling FoS ($\theta=15^\circ$) | Yield FoS ($\theta=30^\circ$) | Buckling FoS ($\theta=30^\circ$) | 4-Arm Mass (kg) |
|---|---|---|---|---|---|---|
| **Mild Steel (AISI 1020)** | 152.81 | 2.27 | 5.38 | 4.39 | 10.41 | 1.16 |
| **Carbon Steel (AISI 1045 / EN8)** | 152.81 | **2.91** | **5.38** | **5.64** | **10.41** | 1.16 |
| **Aluminum 6061-T6** | 51.43 | 1.79 | 1.81 | 3.46 | 3.50 | **0.40** |

---

## 3. Results & Engineering Plots

### Kinematics, Force & Torque vs. Elevation Angle
![Kinematics and Torque](results/kinematics_and_torque.png)

### Power Screw Efficiency & Self-Locking Margin
![Efficiency and Self-Locking](results/efficiency_and_self_locking.png)

### Arm Material Comparison — Yield & Euler Buckling
![Arm Stress and Buckling](results/arm_stress_and_buckling.png)

---

## 4. Parametric 3D CAD Model (`cad/scissor_jack_assembly.stl`)

A ready-to-inspect **binary STL assembly** generated in Python (`src/generate_stl.py`) at mid-lift elevation ($\theta = 40^\circ$, total height $306.1\text{ mm}$) — viewable directly in GitHub's 3D file viewer or importable into SolidWorks, Fusion 360, or FreeCAD.

```text
cad/scissor_jack_assembly.stl   # Units: mm, Z-up, Tr24 power screw + 4 arms + trunnions + M10 pins
```

---

## 5. SolidWorks & ANSYS Replication Guide

1. **SolidWorks Assembly:** Model the base plate, top saddle, 4 U-channel arms (`200 mm` pin-to-pin), 2 trunnion blocks, M10 pins, and Tr24×5 screw. Apply *Concentric* and *Coincident* mates, plus a *Screw Mate* (`5 mm/rev`) between the trunnion nut and central lead screw.
2. **ANSYS Static Structural:** Import as STEP, assign *Structural Steel* (`AISI 1045 / EN8`), apply **Fixed Support** on the base plate bottom, and a **14,715 N downward force** on the top saddle at $\theta = 15^\circ$. Check Equivalent (Von Mises) Stress on the screw root and M10 pins.
3. **ANSYS Eigenvalue Buckling:** Link the Static Structural solution to an *Eigenvalue Buckling* system to extract the first buckling load multiplier and compare with the analytical Euler value ($P_{cr} = 152.81\text{ kN}$).

---

## 6. How to Run Locally

```bash
pip install numpy matplotlib
python src/scissor_jack_analysis.py
python src/generate_stl.py
```

### Repository Structure
```text
mechanical-scissor-jack-analysis/
├── cad/
│   └── scissor_jack_assembly.stl
├── results/
│   ├── kinematics_and_torque.png
│   ├── efficiency_and_self_locking.png
│   └── arm_stress_and_buckling.png
├── src/
│   ├── scissor_jack_analysis.py
│   └── generate_stl.py
└── README.md
```
