<h1 align="center">meshnet</h1>

<p align="center">
  <strong>Ad-hoc mesh routing for drone swarms. AODV-lite, 100% delivery in 20-node mesh.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C99-blue?style=for-the-badge" alt="C99">
  <img src="https://img.shields.io/badge/Dependencies-Zero-brightgreen?style=for-the-badge" alt="0 deps">
  <img src="https://img.shields.io/badge/License-Commercial-orange?style=for-the-badge" alt="License">
</p>

---

## Overview

`meshnet` is part of the **Drone Communication Stack** — encryption, reliable transport, FEC, video, and mesh routing for autonomous drones.

Ad-hoc mesh routing for drone swarms. AODV-lite, 100% delivery in 20-node mesh.

## Drone Stack Architecture

```
                 Command Link                    Video Link
Ground ──► cryptolink ──► rlink ──► feclib    vidlink ──► feclib
                                      │                      │
                                      ▼                      ▼
                                   RF Radio              RF Radio
                                      │                      │
Swarm  ──► meshnet (AODV-lite multi-hop routing)             │
Drone  ──► ahrs9 (Madgwick / Mahony / EKF attitude)         │
```

## Download

> **[Download Latest Release →](https://github.com/bauratynov/meshnet-releases/releases/latest)**

---

<p align="center">
  Part of <a href="https://github.com/bauratynov/drone-stack-releases">Drone Stack</a> — Built in Kazakhstan 🇰🇿
</p>
