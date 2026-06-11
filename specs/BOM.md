# ArtemisFold I — Bill of Materials (Prototype v3)

## Brain: Arduino UNO Q ✅ (already owned)

**Why it's perfect:** Dual-chip — QCM2290 (quad A53, Debian) runs the CNN classifier, STM32U5 (Cortex-M33) handles real-time motor/servo control. No need for a separate Raspberry Pi.

---

## Design: Dual Gripper + Sensor-Guided Descent

```
                     ┌──────────────────────┐
                     │    Overhead Camera    │
                     │    (USB or ESP32-CAM) │
                     └──────────┬───────────┘
                                │
     ┌──────────────────────────┴──────────────────────────┐
    LEFT RAIL                                           RIGHT RAIL
     │                                                   │
     │  ┌─────────────┐                       ┌─────────────┐
     │  │  Stepper    │ ← NEMA 17             │  Stepper    │
     │  │  T8 leadscrew                       │  T8 leadscrew
     │  └──────┬──────┘                       └──────┬──────┘
     │         │                                     │
     │    ┌────▼────┐                           ┌────▼────┐
     │    │ CARRIAGE│ ← slides on rail          │ CARRIAGE│
     │    │         │                           │         │
     │    │ ┌─────┐ │                           │ ┌─────┐ │
     │    │ │CLAW │ │ ← SG90 opens/closes       │ │CLAW │ │
     │    │ │fingers│                          │ │fingers│
     │    │ └─────┘ │                           │ └─────┘ │
     │    │  VL53L0X│ ← distance sensor         │  VL53L0X│
     │    │  [▼down]│                           │  [▼down]│
     │    └────┬────┘                           └────┬────┘
     │         │                                     │
     │         └──────────────┬──────────────────────┘
     │                        │
     │         ┌──────────────▼──────────────┐
     │         │       FOLDING BOARD         │
     │         │                             │
     └────────►│       MG996R × 4            │◄────────┘
               │       4 flaps, 2 axes       │
               └─────────────────────────────┘
```

### Why stepper motors for the rails (not servos)

The vertical Z-axis needs **15-25 cm of travel** to descend onto the cloth. A servo only rotates 180° — that gives ~3 cm of linear travel with a leadscrew, nowhere near enough. A NEMA 17 stepper rotates **continuously** with precise position control, driving a T8 leadscrew for smooth, full-range vertical motion.

### How the descent works

```
1. Camera classifies cloth → returns "t-shirt, rotated 30°"
2. Grippers move to XY position above cloth
3. Grippers start descending (NEMA 17 steppers via leadscrews)
4. VL53L0X sensors read distance continuously:
   - 25 cm → 20 cm → 15 cm → 10 cm → 5 cm → 3 cm → STOP!
5. Grippers close (SG90) — cloth grasped
6. Grippers lift, arrange cloth on folding board
7. Folding board flaps execute the fold sequence
```

**Why VL53L0X instead of HC-SR04:** Ultrasonic sound waves get **absorbed by soft fabric** — the echo is weak or missing. VL53L0X uses infrared laser time-of-flight that bounces off any surface, including cloth. Reliable readings every time.

---

## BOM — Total: ~$3,824 MXN (~$200 USD)

### Category A: Folding Board

| # | Item | Qty | Unit | Total | Purpose |
|---|------|-----|------|-------|---------|
| A1 | MG996R servo (metal gear, 10 kg·cm) | 4 | $120 MXN | $480 | Drive folding flaps |
| A2 | MDF board 3mm, 60×60 cm | 1 | $80 MXN | $80 | Folding surface |
| A3 | PLA filament 1kg | 1 | $350 MXN | $350 | 3D-print hinges, brackets, flap mounts, gripper arms |
| A4 | M3 screws + nuts kit | 1 | $60 MXN | $60 | Assembly |
| A5 | Rubber sheet (anti-slip) 30×30 cm | 1 | $40 MXN | $40 | Grip surface on flaps |

**Subtotal A: $1,010 MXN**

### Category B: Rails + Carriage + Claws (per gripper)

Each gripper has its own independent rail. Two rails total, one per side.

#### B1 — Vertical Motion (per rail)

| # | Item | Qty | Unit | Total | Purpose |
|---|------|-----|------|-------|---------|
| B1a | NEMA 17 stepper motor (1.5 A, 40 N·cm) | 2 | $150 MXN | $300 | Drives the leadscrew for vertical Z-axis |
| B1b | A4988 stepper driver module | 2 | $60 MXN | $120 | Controls stepper from UNO Q GPIO |
| B1c | T8 leadscrew 8mm, 300mm length + brass nut | 2 | $120 MXN | $240 | Converts rotation → linear motion |
| B1d | 8mm hardened guide rod, 300mm | 4 | $80 MXN | $320 | Smooth vertical sliding (2 per rail = stability) |
| B1e | LM8UU linear ball bearing | 8 | $20 MXN | $160 | Slides on guide rods (4 per carriage) |
| B1f | 5mm→8mm flexible shaft coupler | 2 | $40 MXN | $80 | Connects stepper shaft to leadscrew |

**Why NEMA 17 instead of servo:** Servos only rotate 180°. To descend 20 cm with a T8 leadscrew (8mm lead = 8mm per turn), you need 25 full rotations. A stepper does this precisely. The VL53L0X sensor tells the stepper when to stop.

#### B2 — Carriage + Claw (per gripper)

| # | Item | Qty | Unit | Total | Purpose |
|---|------|-----|------|-------|---------|
| B2a | SG90 micro servo | 2 | $45 MXN | $90 | Opens/closes the claw fingers |
| B2b | **VL53L0X** ToF distance sensor (I²C) | 2 | $120 MXN | $240 | Mounted on bottom of claw, reads distance during descent |
| B2c | 3D-printed claw (parallel jaw, 2 fingers) | 2 | PLA incl. | — | Printed from A3 filament — opens ~5 cm, closes to 0 |
| B2d | Rubber grip pads (self-adhesive) | 4 | $10 MXN | $40 | Stick to claw fingertips for fabric grip |
| B2e | 3D-printed carriage plate | 2 | PLA incl. | — | Holds claw, servo, VL53L0X, and mounts to LM8UU bearings |
| B2f | M3×20mm screws + nuts (claw assembly) | 8 | $3 MXN | $24 | Mount claw to servo horn + carriage |

**How the claw works:** SG90 servo horn connects to a gear or linkage that opens/closes two 3D-printed fingers. Simple parallel-jaw design. Rubber pads prevent fabric from slipping.

#### B3 — Frame + Mounting

| # | Item | Qty | Unit | Total | Purpose |
|---|------|-----|------|-------|---------|
| B3a | Aluminum profile 2020, 400mm | 4 | $80 MXN | $320 | Vertical uprights — mount rails + steppers |
| B3b | 2020 corner brackets + T-nuts (pack of 20) | 1 | $120 MXN | $120 | Join profiles, mount steppers |
| B3c | M5×12mm screws + T-nuts (stepper mount) | 8 | $5 MXN | $40 | Secure NEMA 17 to 2020 profile |

**Subtotal B: $2,094 MXN**

> **Budget option (winch):** Replace NEMA 17 + A4988 + leadscrew + coupler ($740) with continuous-rotation servo + string winch ($300). Travel is rougher but saves $440. Subtotal B drops to **$1,654 MXN**.



### Category C: Vision

| # | Item | Qty | Unit | Total | Purpose |
|---|------|-----|------|-------|---------|
| C1 | USB webcam 720p | 1 | $200 MXN | $200 | Overhead camera for CNN classification |
| C2 | Tripod or desk clamp arm | 1 | $150 MXN | $150 | Mount camera above folding board |

**Subtotal C: $350 MXN**

### Category D: Electronics & Power

| # | Item | Qty | Unit | Total | Purpose |
|---|------|-----|------|-------|---------|
| D1 | 5V 10A power supply | 1 | $180 MXN | $180 | Power 8 servos (peak ~2A each) |
| D2 | PCA9685 servo driver (I²C) | 1 | $80 MXN | $80 | Drive all 8 servos from one I²C bus |
| D3 | Jumper wires (M-M, M-F, F-F kit) | 1 | $50 MXN | $50 | Connections |
| D4 | Breadboard 830 points | 1 | $60 MXN | $60 | Prototyping |

**Subtotal D: $370 MXN**

---

## Cost Breakdown

| Category | Items | MXN | USD |
|----------|-------|-----|-----|
| Folding Board | 4× MG996R + MDF + PLA + rubber | $1,010 | ~$53 |
| **Rails + Grippers** | 2× NEMA 17 + leadscrews + guide rods + bearings + 2× SG90 + 2× VL53L0X + claws + 2020 frame | **$2,094** | **~$110** |
| Vision | Webcam + mount | $350 | ~$18 |
| Electronics | PSU + PCA9685 + A4988 drivers + breadboard | $370 | ~$19 |
| **TOTAL** | | **$3,824 MXN** | **~$200 USD** |

### Budget Trim

| Remove | Use instead | Save |
|--------|-------------|------|
| USB webcam ($200) | ESP32-CAM (owned) | -$200 |
| Tripod ($150) | Books + tape | -$150 |
| NEMA 17 + leadscrew ($740) | Winch + cont. rotation servo ($300) | -$440 |
| MDF board ($80) | Cardboard | -$80 |
| VL53L0X ×2 ($240) | HC-SR04 ×2 ($80) | -$160 |
| **Budget total** | | **~$2,794 MXN (~$146 USD)** |

---

## Sensor Comparison: HC-SR04 vs VL53L0X

| | HC-SR04 (ultrasonic) | VL53L0X (laser ToF) |
|---|---|---|
| **Range** | 2–400 cm | 3–200 cm |
| **On fabric** | ❌ Poor — sound absorbed | ✅ Excellent — IR reflects |
| **Beam width** | 15° cone | 25° cone (narrower IR spot) |
| **Speed** | ~30 ms per reading | ~30 ms per reading |
| **Interface** | 2 pins (TRIG/ECHO) | I²C (shares bus with PCA9685) |
| **Price** | ~$40 MXN | ~$120 MXN |
| **UNO Q** | Via Arduino_RouterBridge | Via I²C from Linux side |

**Recommendation:** VL53L0X for reliable fabric detection. The I²C bus handles both VL53L0X sensors + PCA9685 on different addresses — no pin conflicts.

---

## Where to Buy (Mexico)

| Store | Best for |
|-------|----------|
| **Mercado Libre** | Servos, power supply, breadboard |
| **Amazon México** | VL53L0X, USB webcam, PCA9685 |
| **Steren** | Jumper wires, screws, rubber sheet |
| **Home Depot** | MDF board (they'll cut to size) |
| **3D Hubs / local** | 3D printing if you don't have a printer |

---

## Already Owned

| Item | Status |
|------|--------|
| Arduino UNO Q (ARIA) | ✅ Running at 192.168.0.190 |
| Adafruit Motor Shield V1 | ✅ Connected |
| ESP32-CAM | ✅ Could use as overhead camera (save $200) |

---
