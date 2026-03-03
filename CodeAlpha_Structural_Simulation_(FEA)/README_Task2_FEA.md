# 🔩 Task 2 — Structural Simulation (FEA) | CodeAlpha Internship

> **Finite Element Analysis of a Cantilever Beam using CATIA V5**  
> CodeAlpha Mechanical Design & Simulation Internship

---

## 📋 Project Overview

This project presents a **Finite Element Analysis (FEA)** performed on a cantilever beam (console) using **CATIA V5 — Generative Structural Analysis (GPS)** module. The goal is to analyze the structural behavior of the component under a distributed load by studying stress distribution, deformation, and factor of safety.

---

## 🛠️ Software Used

| Tool | Version |
|------|---------|
| CATIA V5 | R21 |
| Module | Generative Structural Analysis (GPS) |
| Mesh type | OCTREE Tetrahedron |

---

## 📐 Component Description

The analyzed component is a **stepped cantilever beam** (resembling a console/bracket shape), modeled directly in CATIA V5 Part Design.

| Parameter | Value |
|-----------|-------|
| Base dimensions | 100 mm × 80 mm |
| Upper section | 55 mm × 55 mm |
| Material | Steel |
| Young's Modulus (E) | 200 GPa |
| Poisson's Ratio (ν) | 0.3 |
| Yield Strength | 250 MPa |

---

## ⚙️ Simulation Setup

### 1. Geometry & Modeling
The beam was modeled using two **Pad** operations (Sketch.1 and Sketch.2) in CATIA V5 Part Design, creating a stepped cross-section component. Steel material was assigned from the CATIA material library.

### 2. Meshing
An **OCTREE Tetrahedron** mesh was applied globally:

| Parameter | Value |
|-----------|-------|
| Global Size | 15 mm |
| Absolute Sag | 2.302 mm |
| Element Type | Linear |

### 3. Boundary Conditions

| Condition | Location | Type |
|-----------|----------|------|
| Fixed Support (Clamp) | Bottom face of the base | All DOF = 0 |
| Distributed Force | Free edge (top of beam) | 2500 N in Y-direction |

### 4. Loads Applied

| Load Case | Force | Direction |
|-----------|-------|-----------|
| Case 1 | 2500 N | Y-axis (vertical) |

---

## 📊 Results

### Von Mises Stress Distribution

| Result | Value |
|--------|-------|
| Maximum Von Mises Stress | **1.59 × 10⁷ N/m²** (15.9 MPa) |
| Minimum Von Mises Stress | **8.29 × 10⁴ N/m²** (0.083 MPa) |
| Critical Zone | Base / fixed support region |

The stress map shows a **gradient from high (red/orange) near the fixed support** to low (blue) at the free end — consistent with classical cantilever beam theory.

### Observations
- The maximum stress concentration is located at the **junction between the base and the vertical section**, which is the expected critical zone for a cantilever under bending.
- The free end shows minimal stress, confirming correct boundary condition setup.
- The color contour (blue → green → yellow → red) clearly illustrates the stress gradient.

### Factor of Safety

$$FOS = \frac{\sigma_{yield}}{\sigma_{max}} = \frac{250 \text{ MPa}}{15.9 \text{ MPa}} \approx 15.7$$

> ✅ The component is **structurally safe** under the applied load. The high factor of safety suggests the component can withstand significantly larger loads before yielding.

---

## 🖼️ Screenshots

| Step | Description |
|------|-------------|
| `img_01_mesh.png` | OCTREE Tetrahedron mesh setup (15mm, Linear elements) |
| `img_02_clamp.png` | Fixed support applied on bottom face |
| `img_03_force.png` | Distributed Force 2500N applied on free edge |
| `img_04_compute.png` | Computation launch dialog |
| `img_05_deformation.png` | Deformed shape result |
| `img_06_vonmises.png` | Von Mises stress distribution (color map) |
| `img_07_sketch1.png` | Base sketch — 100mm × 80mm |
| `img_08_sketch2.png` | Upper section sketch — 55mm × 55mm |

---

## 📁 Project Structure

```
Task2_FEA_CantileverBeam/
│
├── README.md                   ← This file
├── CATPart/
│   └── Part1.CATPart           ← CATIA V5 Part file
├── CATAnalysis/
│   └── Analysis1.CATAnalysis   ← CATIA V5 FEA file
├── Screenshots/
│   ├── img_01_mesh.png
│   ├── img_02_clamp.png
│   ├── img_03_force.png
│   ├── img_04_compute.png
│   ├── img_05_deformation.png
│   ├── img_06_vonmises.png
│   ├── img_07_sketch1.png
│   └── img_08_sketch2.png
└── Video/
    └── FEA_Simulation_Walkthrough.mp4   ← Video explanation of the simulation
```

---

## 🔍 Key Learnings

- Setting up a **Static Case** with proper constraints is critical to obtain physically correct results.
- The **OCTREE Tetrahedron** mesh is well-suited for solid 3D parts with complex geometry.
- Von Mises stress criterion is appropriate for **ductile materials** like steel to predict yielding.
- The stress concentration at geometric transitions (step change) confirms the importance of fillet design in real components.

---

## 📚 References

- CATIA V5 Generative Structural Analysis User Guide — Dassault Systèmes
- Shigley's Mechanical Engineering Design — Budynas & Nisbett
- Mechanics of Materials — Beer & Johnston

---

## 👤 Author

**EGBADODJI Komi Eben-ezer**  
Mechanical Engineering Intern — CodeAlpha  
📧 egbadodjiebenezer@gmail.com  
🔗 www.linkedin.com/in/eben-ezer-komi-egbadodji

---

*This project was completed as part of the **CodeAlpha Mechanical Design & Simulation Internship** — Task 2: Structural Simulation (FEA).*
