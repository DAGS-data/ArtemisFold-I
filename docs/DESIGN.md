# ArtemisFold I — Design Document

## Autonomous Baby Clothes Folding Robot · Prototype v3

---

## 1. System Overview

ArtemisFold I is a robotic system that takes a pile of baby clothes and folds them autonomously. It uses a top-down camera, a CNN classifier running on an Arduino UNO Q (dual-chip Linux + Cortex-M33), dual independent gripper rails with sensor-guided descent, and a 4-panel servo-driven folding board.

```
Pile → Camera → CNN (garment + rotation) → Random Grasp → Classify Pose →
Canonical Arrange → Place on Board → Fold Sequence (L→R→BOT→TOP) → Done
```

### Key Metrics

| Metric | Value |
|--------|-------|
| Garment types | 5 (t-shirt, pants, towel, sock, onesie) |
| CNN model | MobileNetV3-Small (~2.5M params) |
| Inference time | ~50ms on QCM2290 GPU |
| Gripper Z travel | 20 cm (NEMA 17 + T8 leadscrew) |
| Board size | 60×60 cm (3mm MDF) |
| Flaps | 4× MG996R (left, right, bottom, top) |
| Total BOM | $3,824 MXN (~$200 USD) |
| Budget BOM | $2,794 MXN (~$146 USD) |

---

## 2. Controller: Arduino UNO Q

The UNO Q is a **dual-chip board** — one chip for high-level ML, one for real-time control. No separate Raspberry Pi needed.

| Chip | Role | OS | Tasks |
|------|------|----|-------|
| **QCM2290** (Quad Cortex-A53) | Vision + Planning | Debian Linux | CNN inference, pose planning, fold state machine, Python RPC |
| **STM32U5** (Cortex-M33) | Realtime Control | Zephyr RTOS | PWM/servo control, stepper pulses, I²C sensor bus, safety monitor |

**Inter-chip communication:** `Arduino_RouterBridge` — Unix socket IPC at `/run/arduino-router.sock`. Python on QCM2290 calls RPC handlers on STM32U5. All handlers must be async (blocking `delay()` hangs the bridge thread).

---

## 3. Vision Pipeline

```
Camera (USB 720p / ESP32-CAM)
    ↓  MJPEG stream, 30 cm above board
Frame Capture (Python on QCM2290)
    ↓  640×480 → crop to 224×224
CNN Classifier (MobileNetV3-Small, ONNX/TFLite)
    ↓  ~50ms inference
{garment_type: "t-shirt", rotation_angle: 30°}
    ↓
Pose Planner — can I fold this now or do I need to rearrange?
    ├─ "Yes" → Fold State Machine
    └─ "No"  → Random Grasp → classify again → arrange canonically
```

### Why a CNN classifier, not keypoint detection?

Keypoint detection on deformable cloth is fragile — wrinkles change the shape, lighting shifts, and fabric stretches unpredictably. A classifier trained on N garment poses (flat, rotated, crumpled, inside-out) is more robust. The robot doesn't need to know *where* each pixel of the garment is — it needs to know *what orientation* the garment is in so it can decide: fold now, or rearrange.

### Lighting

White LED strip around the camera mount for consistent illumination. Prevents shadows from confusing the classifier.

---

## 4. Gripper System: Dual Independent Rails

```
               ┌──────────────────────┐
               │    Overhead Camera    │
               └──────────┬───────────┘
                          │
   ┌──────────────────────┴──────────────────────┐
  LEFT RAIL                                   RIGHT RAIL
   │                                             │
   │  NEMA 17 → 5mm→8mm coupler → T8 leadscrew  │
   │  2× 8mm guide rods                          │
   │  4× LM8UU bearings                          │
   │  A4988 stepper driver (1/16 microstep)      │
   │  3D-printed carriage                        │
   │  SG90 servo → parallel-jaw claw             │
   │  VL53L0X laser ToF (I²C 0x29)               │
   │                                             │
   └──────────────────────┬──────────────────────┘
                          │
              ┌───────────▼───────────┐
              │     FOLDING BOARD      │
              └───────────────────────┘
```

### Why stepper motors (NEMA 17), not servos

A servo rotates ~180°. With a leadscrew that gives ~3 cm of linear travel — nowhere near the **15-25 cm** needed to descend from the overhead rail to the board. A NEMA 17 rotates **continuously** with precise microstepping — the VL53L0X sensor tells it when to stop, not the angle.

### Why dual rails, not a gantry

A gantry (single XY bridge holding both grippers) is mechanically simpler but can't do **independent grasping** — both grippers would always be at the same height. Dual independent rails let each gripper descend to its own depth, pick up different points on the garment, and lift to different heights for arrangement.

### Why VL53L0X laser ToF, not HC-SR04 ultrasonic

| | HC-SR04 (ultrasonic) | VL53L0X (laser) |
|---|---|---|
| **Works on fabric** | ❌ Sound absorbed by cloth | ✅ IR reflects reliably |
| **Range** | 2-400 cm | 3-200 cm |
| **Beam** | 15° cone | 25° cone (narrower spot) |
| **Speed** | ~30ms | ~30ms |
| **Interface** | 2 GPIO pins | I²C (shared bus) |
| **Price** | ~$40 MXN | ~$120 MXN |

### Sensor-Guided Descent

```
1. Pose planner selects grasp point → sends XY position
2. Gripper moves to XY above cloth
3. Stepper starts descending (NEMA 17 → T8 leadscrew)
4. VL53L0X reads distance continuously:
   25 cm → 20 cm → 15 cm → 10 cm → 5 cm → 3 cm → STOP
5. SG90 closes claw → cloth grasped
6. Stepper reverses → lift → arrange
```

---

## 5. Claw Design

**Parallel-jaw design** — two 3D-printed PLA fingers connected to an SG90 micro servo. Opens ~5 cm, closes to 0 mm. Rubber grip pads (self-adhesive) on the fingertips prevent fabric from slipping during lift.

```
  SG90 servo horn
       │
  ┌────▼────┐
  │  GEAR   │ ← 3D-printed linkage
  │  ┌──┐   │
  │  │  │   │
  │  │  │ ←─ Finger L
  │  └──┘   │
  │  ┌──┐   │
  │  │  │ ←─ Finger R
  │  └──┘   │
  └─────────┘
  VL53L0X mounted under jaw, pointing down
```

---

## 6. Folding Board

4-panel flip design. 3mm MDF base, PLA hinges. 4× MG996R servos (metal gear, 10 kg·cm torque) drive each flap.

```
                   ▲ TOP FLAP (MG996R)
  ┌─────────────────────────────────────┐
  │                                     │
  │ LEFT    │   CENTER (fixed)   │ RIGHT │
  │ FLAP    │   20 × 16 cm       │ FLAP  │
  │ 5cm     │   non-slip mat     │ 5cm   │
  │ MG996R  │                    │ MG996R│
  │         │                    │       │
  ├─────────┴────────────────────┴───────┤
  │            BOTTOM FLAP (MG996R)       │
  └──────────────────────────────────────┘
```

### Fold Sequence

| Step | Action | Servo |
|------|--------|-------|
| 1 | Left flap folds inward | MG996R #1 |
| 2 | Right flap folds inward | MG996R #2 |
| 3 | Bottom flap folds upward | MG996R #3 |
| 4 | Top flap folds downward | MG996R #4 |

Sequence varies by garment type. A onesie might be L→R→BOT, a t-shirt might be L→R→BOT→TOP. Predefined in the fold state machine.

---

## 7. Electronics & I²C Bus

```
                   ┌──────────────────┐
                   │   Arduino UNO Q   │
                   │                   │
                   │  QCM2290 (Linux)  │
                   │        ↕ IPC      │
                   │  STM32U5 (RTOS)   │
                   └──┬──────┬─────┬───┘
                      │      │     │
            ┌─────────▼──┐ ┌─▼─────▼──┐
            │  GPIO pins │ │  I²C Bus  │
            │            │ │           │
            │ A4988 ×2   │ │ PCA9685   │──► 8 servos (4×MG996R + 2×SG90)
            │ (STEP/DIR) │ │ @ 0x40    │
            │            │ │           │
            │ NEMA 17 ×2 │ │ VL53L0X L │──► distance sensor 1
            │            │ │ @ 0x29    │
            │            │ │           │
            │            │ │ VL53L0X R │──► distance sensor 2
            │            │ │ @ 0x30    │
            └────────────┘ └───────────┘
```

### I²C addresses

| Device | Address | Purpose |
|--------|---------|---------|
| PCA9685 | 0x40 | 16-channel PWM servo driver |
| VL53L0X L | 0x29 | Left claw distance sensor |
| VL53L0X R | 0x30 | Right claw distance sensor |

All three share one I²C bus — no pin conflicts. The PCA9685 handles PWM generation so the STM32U5 doesn't need to bit-bang servo signals.

### Power Budget

| Component | Current (peak) | Voltage |
|-----------|---------------|---------|
| MG996R ×4 | 2A each (8A total) | 5V |
| SG90 ×2 | 0.5A each (1A) | 5V |
| NEMA 17 ×2 | 1.5A each (3A) | 12V |
| UNO Q | 0.5A | USB-C 5V |
| **Total** | **~12.5A peak** | — |

**PSU:** 5V 10A for servo bank + separate 12V supply for steppers (or buck converter from 12V).

---

## 8. Safety

| Layer | Mechanism |
|-------|-----------|
| **VL53L0X proximity** | Hard stop at 3 cm — if fabric is unexpectedly close, steppers halt immediately |
| **Kill switch** | Physical relay on STM32U5 GPIO — cuts all motor power |
| **Current limiting** | A4988 drivers have adjustable current limits |
| **Soft limits** | Fold state machine validates each step — won't fold into thin air |
| **Watchdog** | STM32U5 has hardware watchdog timer — resets if control loop freezes |

---

## 9. Control Flow

```
┌─ INIT ───────────────────────────────────────────────────────┐
│ 1. Home all axes (steppers to top, flaps to flat)            │
│ 2. I²C bus scan (PCA9685 + 2× VL53L0X)                      │
│ 3. Camera capture test frame                                 │
│ 4. CNN model load (ONNX/TFLite on QCM2290)                   │
└──────────────────────────────────────────────────────────────┘
                              ↓
┌─ MAIN LOOP ──────────────────────────────────────────────────┐
│ while garments in pile:                                       │
│   camera.capture() → CNN.classify()                          │
│   if garment in canonical pose (flat, centered, right-side-up)│
│     fold_sequence(garment_type)                              │
│   else                                                       │
│     random_grasp() → lift → classify → arrange → place       │
│                                                              │
│ fold_sequence(type):                                         │
│   case "t-shirt":  L→R→BOT→TOP                              │
│   case "onesie":   L→R→BOT                                  │
│   case "pants":    BOT→L→R                                  │
│   case "towel":    L→R (no BOT/TOP)                         │
│   case "sock":     pair + fold in half                      │
└──────────────────────────────────────────────────────────────┘
```

---

## 10. Bill of Materials

See [`specs/BOM.md`](./specs/BOM.md) for the complete itemized BOM.

| Category | Items | Cost (MXN) |
|----------|-------|------------|
| Folding Board | 4× MG996R + MDF + PLA + rubber | $1,010 |
| Rails + Grippers | 2× NEMA 17 + leadscrews + guide rods + bearings + 2× SG90 + 2× VL53L0X + claws + 2020 frame | $2,094 |
| Vision | Webcam + mount | $350 |
| Electronics | PSU + PCA9685 + A4988 + breadboard | $370 |
| **TOTAL** | | **$3,824 MXN** |

### Budget Trim

| Replace | With | Save |
|---------|------|------|
| USB webcam ($200) | ESP32-CAM (owned) | -$200 |
| Tripod ($150) | Books + tape | -$150 |
| NEMA 17 + leadscrew ($740) | Winch + continuous rotation servo ($300) | -$440 |
| MDF board ($80) | Cardboard | -$80 |
| VL53L0X ×2 ($240) | HC-SR04 ×2 ($80) | -$160 |
| **Budget total** | | **$2,794 MXN** |

---

## 11. Where to Buy (Mexico)

| Store | Best for |
|-------|----------|
| Mercado Libre | Servos, power supply, breadboard |
| Amazon México | VL53L0X, USB webcam, PCA9685 |
| Steren | Jumper wires, screws, rubber sheet |
| Home Depot | MDF board (they'll cut to size) |
| 3D Hubs / local | 3D printing if you don't have a printer |

---

## 12. Documents

| File | Description |
|------|-------------|
| [`docs/architecture.html`](./docs/architecture.html) | Interactive system architecture diagram (dark-themed SVG) |
| [`docs/cloth_folding_prototype.pdf`](./docs/cloth_folding_prototype.pdf) | Mathematical model: state-space, affine warp, grasping heuristics |
| [`docs/cloth_folding_schema.html`](./docs/cloth_folding_schema.html) | 3-view schematic (isometric, top, side) |
| [`specs/BOM.md`](./specs/BOM.md) | Full itemized bill of materials |
| [`specs/LISTA_DE_MATERIALES.md`](./specs/LISTA_DE_MATERIALES.md) | Printable shopping checklist |

---

## 13. Status

**Prototype phase** — mechanical design and BOM complete. Awaiting parts procurement.

Next steps: 3D-print carriage plates and claws → assemble rails → test sensor-guided descent → train CNN on baby clothes dataset → integrate fold sequences.
