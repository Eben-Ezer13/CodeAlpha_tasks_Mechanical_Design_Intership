# 🦾 Task 3 — Motion Simulation | CodeAlpha Internship

> **Kinematic Motion Simulation of a Robotic Arm using CATIA V5 DMU Kinematics**  
> CodeAlpha Mechanical Design & Simulation Internship

---

## 📋 Project Overview

This project presents a **motion simulation** of a multi-body **robotic arm** mechanism designed and animated in **CATIA V5** using the **DMU Kinematics** module. The assembly consists of multiple articulated rigid parts that replicate the rotational movements of an industrial robotic arm.

> 🎬 **A full video demonstration of the simulation is available — see section below.**

---

## 🛠️ Software Used

| Tool | Details |
|------|---------|
| Software | CATIA V5 |
| Modeling Module | Part Design + Assembly Design |
| Simulation Module | DMU Kinematics |
| File Format | `.CATProduct` |

---

## 🤖 Assembly Description

The robotic arm is a **multi-part articulated assembly** modeled in CATIA V5. It simulates the motion of a serial robotic arm with revolute joints, replicating a typical industrial pick-and-place movement.

### Assembly Components

| Part | Role |
|------|------|
| Base Plate | Fixed ground support |
| Vertical Column | Static support pillar |
| Lower Arm | First articulated link — shoulder joint |
| Upper Arm | Second articulated link — elbow joint |
| End Effector | Final moving element — tool tip |

### Motion Simulated

- **Phase 1** — Base rotation around vertical Z-axis
- **Phase 2** — Lower arm elevation at shoulder joint
- **Phase 3** — Upper arm adjustment at elbow joint
- **Phase 4** — End-effector reaches target position

---

## 🎬 Simulation Video

The complete motion simulation is recorded and available here :

> 📹 **[Watch the simulation video] https://drive.google.com/file/d/1G0DbUS3eRnahGQqtFmcYT8FKXj4GEX0c/view?usp=sharing**  
> 

The video demonstrates :
- ✅ Full kinematic motion of all joints
- ✅ End-effector trajectory through space
- ✅ CATIA V5 DMU Kinematics real-time playback
- ✅ Multi-body articulated arm movement

---

## 📁 Project Structure

```
Task3_RoboticArm_MotionSimulation/
│
├── README.md                             ← This file
│
├── CATProduct/
│   └── RoboticArm_Assembly.CATProduct    ← Full assembly + kinematics setup
│
└── Video/
    └── RoboticArm_Simulation.mp4         ← Motion simulation recording
```

---

## 🔍 Key Learnings

- Designing a **multi-body articulated assembly** requires careful constraint management in CATIA V5 Assembly Design.
- **DMU Kinematics** allows defining real joint types (revolute) and simulating prescribed motion laws.
- The **end-effector trajectory** is directly influenced by the combination of joint angles, demonstrating the principle of **forward kinematics**.
- Proper **ground fixing** of the base is essential to obtain physically meaningful simulation results.
- This simulation is directly applicable to **industrial robot programming** and workspace analysis.

---

## 📚 References

- CATIA V5 DMU Kinematics User Guide — Dassault Systèmes
- Introduction to Robotics: Mechanics and Control — John J. Craig

---

## 👤 Author

**EGBADODJI Komi Eben-ezer**  
Mechanical Engineering Intern — CodeAlpha  
📧 egbadodjiebenezer@gmail.com  
🔗 www.linkedin.com/in/eben-ezer-komi-egbadodji

---

*This project was completed as part of the **CodeAlpha Mechanical Design & Simulation Internship** — Task 3: Motion Simulation.*
