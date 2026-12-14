# Engineering Fact Sheet — Naitsa Open-Source Hall-Effect Split Keyboard
**Technical Reference & Design Notes**  
*Author:* Naitsa (`u/-naitsa-`)  
*Date:* December 2026  
*Status:* Hardware Rev A built & working daily (LED power-gate MOSFET `Q1` bypassed to `VCC`; fix queued for Rev B) | Firmware `v0.4.6` running on both 30-key halves | Switch V6.8 (2-magnet, 2.90 mm travel) + Keycaps V4.6 + Magnetic Top Plate & Case  

---

## 1. Overview: Why Naitsa Exists

Naitsa is a low-profile, split ortholinear (`18.00 × 17.00 mm` spacing) open-source keyboard using springless 3D-printed magnetic switches and ratiometric Hall-effect sensors.

### Community Attribution:
Inspired by open-source maker explorations—notably **u/riskable** (3-magnet OpenSCAD switch), **u/Joe_Scotto** (ScottoKeebs), **Keyboard Layout Editor NG**, and the **nice!nano** community. Building upon that inspiration, the **Naitsa Switch (V6.8)** mechanical architecture (monolithic U-Body, Keyed SideWall, South-facing LED chimney, and 2-magnet attraction geometry) was modeled, simulated with Magpylib, and calibrated in translucent PETG.

### PCB Art & Coincidence:
The front silkscreen of PCB Rev A features **"The Langlois Bridge at Arles" (1888) by Vincent van Gogh**, manufactured in matte black solder mask with crisp white silkscreen. It came from a downloaded paintings wallpaper folder; only later did the author notice that tenting the two split halves makes them look like an opening drawbridge.

---

## 2. Multimodal Analog Expression: Beyond Binary Typing

Traditional mechanical switches provide a single binary state (0 or 1) determined by a stamped metal contact leaf. Naitsa continuously tracks the physical displacement of every key across its full `2.90 mm` stroke using ratiometric Hall-effect sensors (`HAL403SO`).

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ CONTINUOUS ANALOG DISPLACEMENT MAPPING (2.90 mm TRAVEL STROKE)               │
├──────────────────────┬──────────────────────┬───────────────────────────────┤
│ Mode                 │ Input Behavior       │ Real-World Application        │
├──────────────────────┼──────────────────────┼───────────────────────────────┤
│ 1. Expressive MIDI   │ Continuous Pressure- │ Real-time synth modulation,   │
│    Musical Controller│ Sensitive Expression │ filter cutoff sweeps, vibrato │
│                      │ per Key              │ directly on the home row      │
├──────────────────────┼──────────────────────┼───────────────────────────────┤
│ 2. Proportional      │ Continuous Travel    │ Smooth acceleration, walking  │
│    Analog Gamepad    │ (0% to 100% Vector)  │ speed control, stealth pacing │
│                      │                      │ without external joysticks    │
├──────────────────────┼──────────────────────┼───────────────────────────────┤
│ 3. Adaptive Keyboard │ Per-Key Calibration  │ 0%–100% min/max calibration,  │
│    & Rapid Trigger   │ & Dynamic Thresholds │ custom actuation & release    │
│                      │                      │ tailored to each switch       │
├──────────────────────┼──────────────────────┼───────────────────────────────┤
│ 4. Precision Analog  │ Firmware-Level Micro-│ Live in v0.4.6: holding FN    │
│    WASD Mouse        │ Velocity Scaling per │ turns WASD into a proportional│
│    (Live in v0.4.6)  │ Key Travel Depth     │ HID mouse with OLED HUD       │
└──────────────────────┴──────────────────────┴───────────────────────────────┘
```

---

## 3. Electrical Architecture & Power Budget

### 3.1 Sensor Power Comparison: HAL403SO vs Legacy SS49E

| Parameter | Legacy Hall Sensor (SS49E) | Rev A Sensor (HAL403SO) | Engineering Advantage |
|:---|:---:|:---:|:---|
| **Operating Voltage** | 4.5 V – 6.0 V (Needs boost or 5V VBUS) | **1.6 V – 3.6 V** (Native 3.3 V rail) | Eliminates boost converter noise & losses |
| **Supply Current ($I_{\text{DD}}$)** | 6.0 mA – 10.0 mA (8.0 mA typ) | **1.4 mA typ / 2.0 mA max** | **> 4.3× reduction in active sensing power** |
| **30-Key Matrix Current** | 180 mA – 240 mA continuous | **42 mA typ** | Cuts 140–200 mA off the power bus |
| **Output Resistance ($R_{\text{OUT}}$)** | ~50 Ω | **10 kΩ** | Low output loading; fast $RC$ settling with 100 nF |
| **Sensitivity** | 1.4 – 1.8 mV/Gauss @ 5V | **4.1 mV/Gauss @ 3.3V** | High magnetic resolution without external preamps |
| **Linear Range** | ±650 Gauss | **±390 Gauss** | Matched to N52 magnet stroke geometry |
| **Package / Mounting** | TO-92S (Through-hole / hand bent) | **SOT-23-3 (SMD)** | Machine-assembled on bottom copper (`B.Cu`) |

---

### 3.2 Power Management & Rev A Hardware Errata

#### A. Rev A (Built & Working Daily)
- **Wired / Power-Bank Operation (No LiPo):** Although the SuperMini nRF52840 supports Bluetooth and charging, Naitsa is currently used wired (or via a USB power bank) out of caution around LiPo batteries on a first DIY PCB.
- **LED Power-Gate MOSFET (`Q1`) Erratum & Bypass:** The `AO3401A` P-MOSFET footprint (`Q1`) on Rev A had an incorrect pinout (flagged by the fab pre-assembly and overlooked). During bring-up with a spare Arduino and jumper wires, `3V3_LED` was bypassed directly to `VCC` (`3V3_A`), lighting all 78/80 `SK6812MINI-E` LEDs (2 underglow footprints `D11`/`D12` were omitted on Rev A). Firmware caps active RGB current at `≤ 35 mA` to protect the SuperMini LDO. `Q1` and `D11`/`D12` will be fixed in Rev B.
- **Unsoldered Azoteq Trackpads:** Dual ambidextrous 6-pin I²C headers (`J_TP_L`, `J_TP_R`) are present on Rev A, and Azoteq trackpads were purchased, but left unsoldered because the firmware analog WASD mouse works well in daily use.

#### B. Rev B Direction — Not Yet Designed
Rev B has **not been designed yet**. Priorities for a future revision include fixing the `Q1` MOSFET footprint, restoring `D11`/`D12`, testing the Azoteq trackpads, and exploring sensor rail power gating.

---

## 4. Analog Front-End & Multiplexing Topology

### 4.1 Dual-Bank 16:1 Partitioned Architecture

```
[30x HAL403SO Sensors + 2x Hard-GND Channels]
          │
          ├── Bank A (Keys 1-16) ──> [U1: TMUX1308] (0-7) ─┐
          │                         [U2: TMUX1308] (0-7) ─┴─> MUX_OUT   ──> AIN7 (P0.31)
          │
          └── Bank B (Keys 17-30 + 2 GND) 
                                 ──> [U3: TMUX1308] (0-7) ─┐
                                     [U4: TMUX1308] (0-7) ─┴─> MUX_OUT_B ──> AIN5 (P0.29)
```

- **Multiplexer IC:** Texas Instruments **TMUX1308PWR** (8:1 Analog Multiplexer, TSSOP-16).
- **On-Resistance ($R_{\text{on}}$):** 59 Ω typ (120 Ω max at 3.3 V, flatness 1.5 Ω).
- **Switch Capacitance:** $C_{\text{D(OFF)}} = 37\text{ pF}$, $C_{\text{D(ON)}} = 40\text{ pF}$, pin capacitance 9–11 pF.
- **Capacitance Reduction via Dual ADC Split:**  
  Routing Bank A (`U1` + `U2`) to **AIN7 (P0.31)** and Bank B (`U3` + `U4`) to **AIN5 (P0.29)** isolates the nodes, reducing total line capacitance by **34%** and stabilizing settling at `35 µs` in Zephyr `v0.4.6`.
- **Hardware Zero-Reference Autocalibration:**  
  Channels 7 of `U3` and `U4` are tied directly to analog `GND`, reading a clean `0 mV` floor during scan frames.

---

## 5. Mechanical Engineering: 2-Magnet Switch (V6.8) & Keycaps (V4.6)

### 5.1 Kinematic Specifications (Switch V6.8 "U-Body + Open-Chimney SideWall + Bottom-Mag Stem")

| Parameter | Value | Engineering Notes |
|:---|:---:|:---|
| **Outer Envelope** | 12.00 × 11.00 × 8.90 mm | Compact ortholinear `18.00 × 17.00 mm` switch spacing |
| **Total Stroke (Travel)** | **2.90 mm** | Full continuous travel over bottom-mounted HAL403SO |
| **Magnetic Suspension** | 2 Neodymium N52 Magnets | 100% springless; attraction pulls stem up at rest |
| **Bridge Magnet ($S_2$)** | Ø4.00 × 1.50 mm | Fixed inside U-housing center bridge |
| **Stem Magnet (Bottom)** | Ø4.00 × 1.50 mm | Mounted at bottom of stem, approaching PCB at bottom-out |
| **LED Path** | South-Facing Chimney | Open SideWall archway + `2.80 mm` plate/keycap chimney |
| **Static & Kinematic Collisions** | **0.0000 mm³** | Verified in Blender/Python CAD verification suite |

### 5.2 Calibrated Bambu Lab A1 Production Tolerances (Translucent PETG)

- **Press-fit magnet sockets:** **Ø 4.10 mm** (vertical housing), **Ø 4.15–4.18 mm** (horizontal/bridge), zero glue required.
- **Stem $\leftrightarrow$ Keycap connector:** **8.05 mm** male plug $\leftrightarrow$ **8.05 mm** 4-way reinforced female socket.
- **Keycaps V4.6:** Tilted at `-62°` on a 4-point pop-off sled (`0.20 mm` Z-gap, `Supports: OFF`), with extruded front legends painted using a Sharpie marker.

---

## 6. Rev B Direction — Medici Grant Objective (Not Yet Designed)

Rev B has not been designed. These are the exploration areas targeted by the Medici grant, to be engineered only after Rev A bring-up:

1. **Custom On-PCB Capacitive Trackpad (Azoteq IC):** Instead of breakout boards, etch the capacitive X/Y electrode grid into PCB copper and assemble only the raw Azoteq controller IC.
2. **Dedicated Left & Right PCBs:** Move beyond Rev A's reversible ambidextrous compromise to asymmetric boards tailored to each hand.
3. **Bare-Metal nRF52840 SoC On-Board:** Evaluate soldering the bare nRF52840 SoC, crystal network, and ceramic antenna directly on the main PCB (replacing the SuperMini daughterboard).
4. **Synchronized Sensor Power Gating:** Explore gating `3V3_A` during scan bursts — targets of all-day wireless operation and sub-20 µA deep sleep are **objectives, not Rev A specs**.

---

## 7. Beyond the Keyboard: The Future of Human-Computer Interaction (HCI)

The keyboard is only the first chapter of our mission to redefine human-machine synergy:

- **Spatial Eye-Tracking Glasses with Monitor Bezel Detection:** Lightweight open-hardware glasses tracking pupil gaze while front-facing miniature sensors detect physical monitor bezels, mapping natural gaze coordinates directly to the cursor across multi-monitor setups without requiring head turns.
- **Capacitive Surface (Touchpad) Lightweight Mouse:** An ultra-light ergonomic mouse integrating a capacitive touchpad surface on the shell for fluid gesture navigation, panning, and continuous analog actuation without mechanical switch fatigue.
- **Non-Invasive Continuous Input Devices:** Exploring subtle wearable interfaces—such as gyroscopic spatial rings, gestural smart wristbands, and micro-movement sensors—for effortless, ambient, and hands-free computing control.

---

## 8. Medici Project (1517 Fund) — $1,000 USD Grant Allocation

The $1,000 USD Medici grant is deployed with strict cost discipline. Past R&D expenditures (~$500 USD) were 100% self-funded by the author using personal savings as proof of builder commitment and execution capacity, and are **not** requested for reimbursement. The entire $1,000 USD grant is forward-looking capital dedicated to R&D continuity, Rev B exploration, trademark protection, and open maker guides:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ 1517 FUND MEDICI GRANT BUDGET ALLOCATION ($1,000 USD TOTAL)                 │
├──────────────────────────────────────┬─────────────┬────────────────────────┤
│ Category & Item                      │ Cost (USD)  │ Engineering Purpose    │
├──────────────────────────────────────┼─────────────┼────────────────────────┤
│ 1. Rev B Prototyping                 │   $250.00   │ Fund a Rev B PCB       │
│    PCB run, sensors, OLEDs, encoders,│             │ iteration informed by  │
│    LiPo batteries & N52 magnets      │             │ Rev A testing; units   │
├──────────────────────────────────────┼─────────────┼────────────────────────┤
│ 2. Brand, Legal & Tax Advisory       │   $300.00   │ Register trademark in  │
│    IMPI trademark registration,      │             │ Mexico, prior-art, IP  │
│    prior-art search & tax consulting │             │ & fiscal certification │
├──────────────────────────────────────┼─────────────┼────────────────────────┤
│ 3. Materials R&D, Tooling & Creator  │   $450.00   │ Specialized filaments, │
│    Specialized filaments, nozzles,   │             │ custom nozzles, BMCU   │
│    BMCU multicolor / resin 3D & mic  │             │ multicolor, resin & mic│
├──────────────────────────────────────┼─────────────┼────────────────────────┤
│ TOTAL                                │  $1,000.00  │ 100% Direct Product R&D│
└──────────────────────────────────────┴─────────────┴────────────────────────┘

*Note: Rev B prototyping is informed by Rev A physical bring-up. Rev B is not yet designed; figures above represent targeted allocations.*
```

---

## 9. Open-Source Licensing (CERN-OHL-W) & Monetization Model

### 9.1 Open Hardware License: CERN-OHL-W
All schematic captures, board layouts, firmware source code, and 3D CAD models are released under the **CERN-OHL-W v2 (Weakly Reciprocal Open Hardware License)**. This allows makers and creators worldwide to study, replicate, modify, and build upon our designs freely, ensuring hardware modifications remain open while allowing flexible modular integration.

### 9.2 Long-Term Monetization Roadmap
To ensure long-term independence and financial sustainability without closing the source code, the project establishes three complementary revenue streams:

1. **Third-Party Product Certification (Protected Trademark):**  
   While the design files are freely licensed under CERN-OHL-W (publicly released upon PCB Rev A physical validation to ensure a robust, verified build), the project trademark (finalized after clearance search) will be formally registered (IMPI in Mexico). Third-party vendors and commercial makers can freely produce and sell compatible hardware, but can apply for an **Official Quality Certification Mark** (validating electrical safety, sensor calibration tolerances, and build quality), creating a high-trust commercial ecosystem and licensing revenue.
2. **Official Patreon Community:**  
   A dedicated community tier providing supporters and hardware enthusiasts with early-access CAD drops, experimental devlogs, raw firmware test branches, and direct advisory input on next-generation physical interfaces.
3. **Simple Direct Donations:**  
   Frictionless direct community support channels (GitHub Sponsors, Ko-fi, Stripe) for builders and developers who benefit from the open CAD models, Zephyr firmware, and KiCad designs.
