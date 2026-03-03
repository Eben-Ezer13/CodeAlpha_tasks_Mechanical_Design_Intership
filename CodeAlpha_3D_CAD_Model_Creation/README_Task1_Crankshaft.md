# ⚙️ Task 1 — 3D CAD Model Creation | CodeAlpha Internship

> **3D CAD Modeling of a Crankshaft using CATIA V5 Part Design**  
> CodeAlpha Mechanical Design & Simulation Internship

---

## 📋 Project Overview

This project presents a detailed **3D CAD model of a crankshaft** designed from scratch using **CATIA V5 Part Design** module. The crankshaft is a critical mechanical component used in internal combustion engines to convert the reciprocating motion of pistons into rotational motion.

> 🎬 **A full video walkthrough of the modeling process is available — see section below.**

---

## 🛠️ Software Used

| Tool | Details |
|------|---------|
| Software | CATIA V5 |
| Module | Part Design |
| File Format | `.CATPart` |

---

## 🔩 Component Description

A **crankshaft** is one of the most geometrically complex components in mechanical engineering. It consists of main journals, crank pins, crank webs, and counterweights, all requiring precise 3D modeling techniques.

### Material

| Property | Value |
|----------|-------|
| Material | Steel |
| Application | Internal combustion engine |
| Manufacturing process | Forging / Casting |

---

## 🧱 Modeling Methodology — CATIA V5 Part Design

The crankshaft was built using the following feature tree sequence :

```
Product1
└── Part1 (Part1.1)
    └── PartBody
        ├── Pad.1         → Main shaft base geometry
        ├── Pad.2         → Crank web extrusion
        ├── Draft.1       → Draft angle on crank webs
        ├── Pocket.1      → Material removal / lightening holes
        ├── Pad.3         → Crank pin geometry
        ├── Mirror.1      → Symmetrical replication of crank webs
        ├── Add.1         → First counterweight
        ├── Add.2         → Second counterweight
        ├── Add.3         → Third counterweight
        └── Shaft.1       → Main journal / rotational shaft feature
```

### Modeling Steps Summary

| Step | Feature | Description |
|------|---------|-------------|
| 1 | Pad.1 | Base sketch extruded to form main shaft body |
| 2 | Pad.2 | Crank web profile extruded |
| 3 | Draft.1 | Draft angles applied for manufacturability |
| 4 | Pocket.1 | Material removal for weight optimization |
| 5 | Pad.3 | Crank pin added at offset position |
| 6 | Mirror.1 | Geometry mirrored for symmetrical webs |
| 7 | Add.1/2/3 | Counterweights added for dynamic balance |
| 8 | Shaft.1 | Final shaft revolved to complete journals |

---

## 🎬 Explanation Video

A complete video walkthrough of the 3D modeling process is available here :

> 📹 **[Watch the modeling video] https://drive.google.com/file/d/1gttVit1-a7n8jfu-EW_DI7UVhLAEETXL/view?usp=sharing**  

The video covers :
- ✅ Step-by-step Part Design feature creation
- ✅ Sketch constraints and dimensions
- ✅ Use of Mirror, Draft and Shaft features
- ✅ Final 3D model review and rotation

---

## 📁 Project Structure

```
Task1_Crankshaft_CAD/
│
├── README.md                  ← This file
│
├── CATPart/
│   └── Crankshaft.CATPart     ← Full CATIA V5 part file
│
└── Video/
    └── Crankshaft_Modeling.mp4   ← Modeling walkthrough video
```

---

## 🔍 Key Learnings

- Mastery of **advanced Part Design features** : Pad, Pocket, Draft, Mirror, Shaft and Boolean Add operations.
- The **Mirror feature** significantly reduces modeling time for symmetrical components like crankshafts.
- **Draft angles** are essential for manufacturability — they allow the part to be ejected from molds during casting or forging.
- **Counterweights** placement is critical for dynamic balance and reducing vibrations in rotating machinery.
- The **Shaft feature** (revolve) is the most efficient approach for generating cylindrical journal geometries.

---

## 📚 References

- CATIA V5 Part Design User Guide — Dassault Systèmes
- Shigley's Mechanical Engineering Design — Budynas & Nisbett
- Internal Combustion Engine Fundamentals — John B. Heywood

---

## 👤 Author

**EGBADODJI Komi Eben-ezer**  
Mechanical Engineering Intern — CodeAlpha  
📧 egbadodjiebenezer@gmail.com  
🔗 www.linkedin.com/in/eben-ezer-komi-egbadodji

---

*This project was completed as part of the **CodeAlpha Mechanical Design & Simulation Internship** — Task 1: 3D CAD Model Creation.*
