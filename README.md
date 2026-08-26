# 🎮 Physics Playground

A small interactive Unreal Engine 5 scene built to explore real-time physics simulation — a rolling ramp, a domino chain reaction, and a hinge-constrained seesaw, all built with Blueprints.

![Engine](https://img.shields.io/badge/Unreal%20Engine-5-0E1128?style=flat-square&logo=unrealengine&logoColor=white)
![Blueprints](https://img.shields.io/badge/Scripting-Blueprints-0E1128?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)

---

## 🎬 Demo

<!-- Replace with your actual video/GIF -->
[▶ Watch the walkthrough clip](https://youtu.be/fcGnljrL77M)

<!-- Or embed a GIF directly: -->
<!-- ![Playground demo](screenshots/demo.gif) -->

---

## 🧩 What's In It

| Zone | Mechanic |
|---|---|
| **Ramp** | Physics-enabled spheres rolling down an inclined surface, testing mass and physical material behaviour |
| **Domino Chain** | Dominoes spaced evenly, triggering a full chain reaction from a single push |
| **Seesaw** | A plank balanced on a fulcrum using a Physics Constraint (hinge), tipping realistically under weight |

---

## 📸 Screenshots

<!-- Add your screenshots here -->
| Wide shot | Ramp | Dominoes | Seesaw |
|---|---|---|---|
| <img width="1920" height="1029" alt="Wide" src="https://github.com/user-attachments/assets/262a9af9-e29d-490a-b7ed-06d878fcd4a8" />
| <img width="1920" height="1029" alt="Ramp" src="https://github.com/user-attachments/assets/feb68150-dfa4-4aa6-a80d-9c8cc78f14b5" />
| <img width="1920" height="1029" alt="Domino" src="https://github.com/user-attachments/assets/f9ce4334-a19f-454e-be57-eec30637da59" />
| <img width="1920" height="1029" alt="SeeSaw" src="https://github.com/user-attachments/assets/9d58d4e2-fe6d-4689-96be-efef7092dd95" />

---

## 🛠️ What I Learned

- **Physics Constraints** — set up a hinge constraint on the seesaw by locking linear motion and limiting angular swing on a single axis, so the plank tips instead of spinning freely or sliding off its pivot
- **Fast, precise placement** — used grid snapping with Alt+Drag duplication to space all 15 dominoes evenly without placing each one manually
- **A real engine gotcha** — when I scaled the whole level down as a group, rotated objects (like the tilted ramp) came out visibly warped. Unreal scales grouped actors along each object's own local axis rather than a shared world axis, so anything rotated shears during a group scale. Fixed it by resetting rotation to 0 before scaling, then reapplying the original rotation afterward — the object scales cleanly since it's axis-aligned during the operation

---

## ⚙️ Tech

- **Engine:** Unreal Engine 5
- **Scripting:** Blueprints
- **Systems used:** Physics simulation, Physics Constraints, grid-snapped actor placement, dynamic materials, lighting (Directional Light + Sky Light)
---
## 🚀 Opening This Project

1. Clone or download this repository
2. Open `PhysicsPlayground.uproject` in Unreal Engine 5
3. Open the `PhysicsPlayground` level from the Content Browser
4. Press Play

---

## 👋 About Me

Built by **Shahul Gani** — MSc Mechatronics graduate transitioning into game and simulation design.

[LinkedIn](https://linkedin.com/in/shahulgani) · [Email](mailto:shahulblaze@gmail.com)
