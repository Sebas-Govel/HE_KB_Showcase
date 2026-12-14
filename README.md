# Naitsa — Open-Source Springless Hall-Effect Split Keyboard
> **By [`u/-naitsa-`](https://www.reddit.com/user/-naitsa-/) • Low-profile split ortholinear (`18.00 × 17.00 mm`) with 3D-printed 2-magnet switches**

[![Live Showcase](https://img.shields.io/badge/Live_Showcase-GitHub_Pages-38bdf8?style=for-the-badge&logo=github)](https://sebas-govel.github.io/HE_KB_Showcase/)
[![Status](https://img.shields.io/badge/Status-Rev_A_Built_%26_Working-10b981?style=for-the-badge)](https://sebas-govel.github.io/HE_KB_Showcase/)
[![Firmware](https://img.shields.io/badge/Firmware-Zephyr_RTOS_v0.4.6-a855f7?style=for-the-badge)](https://sebas-govel.github.io/HE_KB_Showcase/)
[![Hardware License](https://img.shields.io/badge/License-CERN--OHL--W_v2-amber?style=for-the-badge)](https://sebas-govel.github.io/HE_KB_Showcase/)

---

## Live Showcase
Explore the real build photos, typing video, interactive 2-magnet switch 3D viewer, analog demos, and honest post-mortem at:  
**[https://sebas-govel.github.io/HE_KB_Showcase/](https://sebas-govel.github.io/HE_KB_Showcase/)**

Technical specs are available in **[ENGINEERING_FACT_SHEET.md](ENGINEERING_FACT_SHEET.md)** and **[fact_sheet.html](fact_sheet.html)**.

---

## What's Inside
- **Springless 3D-Printed Switches (V6.8):** 2 neodymium N52 magnets (Ø4×1.5 mm), zero metal springs, `2.90 mm` continuous travel, South-facing LED chimney, printed in translucent PETG.
- **Ambidextrous PCB Rev A (30 keys/half):** `30× HAL403SO` ratiometric Hall sensors, `4× TMUX1308` 8:1 multiplexers, `78/80 SK6812MINI-E` RGB LEDs, `0.96"` OLED, `AS5600` magnetic rotary encoder, and `SuperMini nRF52840`.
- **Van Gogh PCB Art + Detachable Top Plate:** Matte black solder mask with white silkscreen of *The Langlois Bridge at Arles* (1888); the 3D-printed magnetic top plate pops off to show the art.
- **Zephyr Firmware v0.4.6 + HTML Companion:** Per-key `0%–100%` calibration, Rapid Trigger, OLED layout HUD + Mirror Mode (one-handed alphabet), pressure-sensitive WASD mouse, and cross-OS Web Serial HTML configurator.
- **Open-Source Release:** Repo cleanup is in progress before publishing all CAD scripts, KiCad files, firmware, and Rev A errata (including the `Q1` LED MOSFET footprint fix for Rev B).
