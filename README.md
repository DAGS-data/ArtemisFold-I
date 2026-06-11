# ArtemisFold I — Autonomous Baby Clothes Folding Robot

A robotic system for folding baby clothes using computer vision and mechanical manipulation.

## Architecture

- **Random Grasp → Classify → Canonical Arrange → Flip Board**
- No keypoint detection needed — uses classification CNN for pose recognition
- Servo-driven folding board with 4 MG996R flaps
- Dual independent gripper rails with sensor-guided descent

## Brain: Arduino UNO Q

Dual-chip — QCM2290 (quad A53, Debian) runs the CNN classifier, STM32U5 (Cortex-M33) handles real-time motor/servo control.

## 2. Architecture Diagrams

| File | Description |
|------|-------------|
| [`docs/architecture.html`](./docs/architecture.html) | Interactive system architecture diagram — data flow, compute, actuators, safety |
| [`docs/cloth_folding_schema.html`](./docs/cloth_folding_schema.html) | 3-view mechanical schematic (isometric, top, side) |
| [`specs/BOM.md`](./specs/BOM.md) | Full bill of materials ($3,824 MXN / ~$200 USD) |
| [`specs/LISTA_DE_MATERIALES.md`](./specs/LISTA_DE_MATERIALES.md) | Printable shopping checklist |
| [`docs/architecture.html`](./docs/architecture.html) | Interactive system architecture diagram |
| [`docs/DESIGN.md`](./docs/DESIGN.md) | Complete design document — vision, grippers, folding, safety, control flow |

## Key Design Decisions

- **Stepper motors (NEMA 17)** for vertical Z-axis — servos can't do the 20 cm travel needed
- **VL53L0X laser ToF** sensors for distance — ultrasonic (HC-SR04) fails on soft fabric
- **Dual independent rails** — one gripper per side, each with its own leadscrew and guide rods
- **3D-printed parallel jaw claws** — SG90 servo actuated, rubber grip pads

## BOM Summary

| Category | Cost |
|----------|------|
| Folding Board (4× MG996R + MDF) | $1,010 MXN |
| Rails + Grippers (2× NEMA 17 + leadscrews + claws) | $2,094 MXN |
| Vision (webcam + mount) | $350 MXN |
| Electronics (PSU + PCA9685) | $370 MXN |
| **TOTAL** | **$3,824 MXN (~$200 USD)** |

## Status

Prototype phase — mechanical design & BOM complete. Awaiting parts procurement.
