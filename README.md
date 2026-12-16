# chompy-os
# ChompyOS (`v0.1-alpha`) — Autonomous Guide Dog Navigation Stack

![Build Status](https://img.shields.io/badge/build-distracted_by_leaf-yellow)
![Teeth Status](https://img.shields.io/badge/mode-land_shark-red)
![Obedience](https://img.shields.io/badge/sit_accuracy-78%25_(with_treats)-orange)
![License](https://img.shields.io/badge/license-belly_rubs-brightgreen)

<p align="center">
  
  <img src="assets/chompers.jpg" width="420" alt="Chompy in his guide dog training vest">
  
</p>

An open-source, four-legged **Autonomous Pedestrian Guidance & Obstacle Avoidance System** currently undergoing pre-production calibration in a residential foster environment.

> ⚠️ **WARNING: EARLY ALPHA BUILD (`v0.1-alpha`).** Do not deploy Chompy for mission-critical sidewalk navigation yet. Model weights are heavily overfitted to kibble and frequently enter an infinite loop when encountering tennis balls, pigeons, or suspiciously crunchy leaves.

---

## System Architecture

```text
[ Nose (Olfactory LiDAR) ] ──┐
                             ├──► [ Peanut-Sized Neural Net ] ──► [ Tail Wag Actuator ]
[ Floppy Ears (Sonar) ] ─────┘              │
                                            ▼
                             [ Sudden Nap / Zoomies Scheduler ]
