# 🛸 Counter-Drone Multi-Agent Simulation

> **Blackvolt Technologies Pvt. Ltd.** | Aug 2025 – Present  
> Human-in-the-Loop · Heterogeneous Agents · Contested Airspace

[![ROS2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)](https://ros.org)
[![Gazebo](https://img.shields.io/badge/Gazebo-F05138?style=flat-square)](https://gazebosim.org)
[![ArduPilot](https://img.shields.io/badge/ArduPilot_SITL-02569B?style=flat-square)](https://ardupilot.org)
[![Status](https://img.shields.io/badge/Status-Active_Development-red?style=flat-square)]()

> ⚠️ **Note:** This is a documentation repository. Operational code is proprietary to Blackvolt Technologies Pvt. Ltd. and is not publicly available.

---

## Overview

A multi-agent, human-in-the-loop simulation for counter-drone operations in contested airspace — developed under **Blackvolt Technologies** (V-NEST incubated, VIT Chennai).

The core research question: **how do distributed autonomous agents maintain coherent decision-making under partial observability and communication degradation?**

---

## System Architecture

```
                    ┌─────────────────────────┐
                    │   Human Command Node    │
                    │  (Operator Intent Input)│
                    └────────────┬────────────┘
                                 │ High-level intent
                    ┌────────────▼────────────┐
                    │   Coordination Layer    │
                    │  Intent sync · Handoffs │
                    │  Failure handling       │
                    └──┬──────────┬──────────┬┘
                       │          │          │
              ┌────────▼──┐ ┌────▼────┐ ┌──▼──────────┐
              │ Interceptor│ │ Tracker │ │ Command Node │
              │   Agent   │ │  Agent  │ │    Agent     │
              └───────────┘ └─────────┘ └─────────────┘
```

### Agent Roles

| Agent | Primary Function | Failure Mode |
|---|---|---|
| **Interceptor** | Active neutralisation of target drone | Handoff to tracker if intercept window missed |
| **Tracker** | Continuous target localisation and trajectory prediction | Degrade to last-known position + uncertainty cone |
| **Command Node** | Operator interface, intent distribution, situation awareness | Human fallback for unresolved conflict states |

---

## Technical Stack

| Layer | Technology |
|---|---|
| Simulation Environment | Gazebo (Harmonic) |
| Agent Framework | ROS 2 (Jazzy) |
| Flight Controller | ArduPilot SITL |
| Coordination | Custom ROS 2 coordination layer |
| Communication | ROS 2 topics/services with simulated packet loss |

---

## Research Focus

The simulation is designed to probe failure modes that purely autonomous systems encounter in real operational contexts:

- **Partial observability** — agents act on incomplete sensor data
- **Communication degradation** — coordination under simulated packet loss and latency
- **Intent ambiguity** — how agent network interprets underspecified human commands
- **Role handoffs** — clean state transfer when an agent fails or leaves engagement window

This work is being developed under Blackvolt Technologies with defence applications context.

---

## Status

🔴 Active development — targeting initial operational scenario validation Q3 2026

---

*Blackvolt Technologies Pvt. Ltd. | V-NEST, VIT Chennai*
