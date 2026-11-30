# Modular Control Box — Parts List v0
**Date:** Nov 24, 2026 — revised Nov 30, 2026 — Aaron + Ember
**v0 vehicle:** little RV all-terrain 4x4 (roll-cage chassis)
**Rule:** raid the bins first. Buy only what's missing.

## RAID THE BINS FIRST — FPV gear that maps to the spec

Aaron's stash: several quadcopters incl. DJI FPV + 2× BetaFPV Pavo20 (2-inch, DJI O3 HD video + DJI control link).

| Pull from the quads | Maps to | Notes |
|---|---|---|
| **2-axis camera gimbal** (RC glider head-tracking type) | Steerable, stabilized camera mount | 2 servo channels on the node — pan + tilt. Gives the vessel a steady gaze: look where it's going, stabilize against crawler bumps, track objects. Mount the Pi camera on it. |
| **Flight controllers** (Pavo20 F4 AIO, DJI FPV FC) | Sensor nodes | Gyro + accel + baro + UARTs. FC joins the CAN bus as a sensor node (tilt/roll/vibration) or talks MSP/MAVLink over UART. Betaflight FCs are the easiest harvest — standard pinouts, USB config. |
| **Receivers** (ELRS / DJI link via O3) | Radio control input | SBUS out to the box. One wire, 16 channels. |
| **DJI O3 Air Units** (camera + VTX) | FPV driving view | Gives a live HD driving view to DJI goggles while the vessel drives. See the honest note below — the O3 camera does NOT feed the Pi directly. |
| **Motors + ESCs** (Pavo20 1103s, 12A AIO ESCs) | Spare drive / small actuators | Small motors suit a gripper, a gimbal, or a tiny secondary vehicle. Not main drive for the 4x4. |
| **Batteries** (Pavo20 2S, DJI FPV 4S, 18650s + LiPos) | Box power / bench testing | 2S is handy for bench-testing the box. 4S runs the crawler side through a BEC. Aaron builds packs from his 18650s and LiPos. Check cell health before trusting old packs. |
| **Frames, standoffs, hardware** | Mounting | Carbon plates and standoffs are perfect box-mounting stock on the roll cage. |
| **Propellers** | — | Leave them off. This is a ground robot now. |

### Honest note on the DJI O3 Air Units
The O3 camera + video link is a closed DJI system: video goes to DJI goggles, not to a Pi. Getting the O3's picture into the vessel would take extra hardware and reverse engineering — not a v0 job. Use the O3 for what it's great at: you watch through the goggles while the vessel drives, or while you drive manually. The vessel's own eyes should be a Pi Camera Module or a USB camera (below) — cheap, open, and the Pi reads them natively.

## BUY LIST — v0 box (only what's missing)

| Part | Role | Rough price | Buy if... |
|---|---|---|---|
| Seeed XIAO ESP32S3 Sense | Appendage node (car chassis) — auxiliary brain | BOUGHT Nov 30 — $27 with shipping (Seeed) | — |
| PCA9685 16-ch PWM board | Servo/ESC driver | ~$3 | Not in the bins. |
| UBEC 5 V / 5 A | Servo power | OWNED — $0 | Aaron has multiple BECs, incl. one on the RC car. |
| UBEC 5 V / 3 A | Logic power | OWNED — $0 | Covered by Aaron's BECs. |
| TJA1050 CAN transceiver ×2 | CAN physical layer | ~$2 | Not in the bins. |
| Twisted pair wire + 120 Ω resistors | CAN bus | OWNED (wire) — $0 | Aaron has plenty of wire: 18 AWG 5-conductor + copper strand. 120 Ω resistors still to confirm in the bins (~$5 for 100 if not). |
| Kill switch (latching, panel-mount) | Safety | OWNED — $0 | Aaron has switches, high-amp to small and tiny. |
| Connectors, case, standoffs | Box hardware | ~$5–10 | Raid the quad frames first. |
| **Remaining v0 buy** | | **~$7–9** | At rough prices — just the PCA9685 + TJA1050s (+ ~$5 resistors if not in the bins). Verified checkout prices (Nov 30): budget rest ~$10 list / ~$5 welcome-deal; fast rest ~$27. Aaron is checking his own channel for these. |

## ALREADY OWNED (no buy)

- Raspberry Pi 4 — vessel / central unit.
- Little RV 4x4 crawler — v0 vehicle.
- ESCs, servos, motors — Aaron's existing stock.
- FPV quads (above) — FCs, receivers, O3 units, batteries, hardware.
- BECs (multiple, incl. one on the RC car) — 5V servo + logic power, no UBEC purchase.
- 18650 cells + LiPos — battery packs for the box, built by Aaron.
- Wire — plenty: 18 AWG 5-conductor + copper strand (CAN-H/L + power + spare in one cable).
- Switches — high-amp to small and tiny, incl. latching panel-mount types (kill switch covered).
- Seeed XIAO ESP32S3 Sense — bought Nov 30, $27 with shipping, on its way.

## AUDIO + SENSORS — the full little robot

These turn the crawler from a remote-control car into a robot that hears, speaks, and feels its way around. All Pi-side unless noted.

| Part | Role | Rough price |
|---|---|---|
| INMP441 I2S MEMS microphone | Ears — vessel hears | ~$2–3 |
| MAX98357A I2S DAC + amp | Voice — vessel speaks | ~$3 |
| Small 4 Ω speaker (3 W) | Voice output | ~$2–3 |
| Pi Camera Module 3 (wide) | Vessel's eyes | ~$25 |
| — or USB camera | Vessel's eyes (simpler) | ~$10–15 |
| VL53L0X ToF distance sensor ×2 | Obstacle sense, front + rear | ~$3 each |
| HC-SR04 ultrasonic | Cheap ranging backup | ~$2 |
| MPU6050 / BMI270 IMU | Tilt, vibration (if no FC harvested) | ~$2–3 |
| BN-220 GPS | Position, outdoor nav | ~$10 |
| INA219 current sensor | Battery + motor load sense | ~$2 |
| Wheel encoders (magnetic, per axle) | Odometry — how far, how fast | ~$3–5 per wheel |

**Audio path:** mic + amp both run I2S on the Pi — two wires of data, no USB audio dongles needed. The vessel hears through the mic and speaks through the speaker, same as it already does for songs. And every node now carries its own digital mic (Sense), so ears are distributed too — a node can hear its own servos strain. The head node's Sense camera is a second set of eyes, on the node itself.

## PER-APPENDAGE ADD-ONS (future — arm / hand)

| Part | Role | Rough price |
|---|---|---|
| Seeed XIAO ESP32S3 Sense | Node brain — 8MB flash + 8MB PSRAM, camera + mic + SD | ~$18.90 |
| PCA9685 16-ch PWM board | Extra PWM (if >8 servos) | ~$3 |
| TJA1050 CAN transceiver | Bus join | ~$1 |
| Force sensors / load cells | Grip + tendon tension sense | ~$3–8 each |
| **Per appendage** | | **~$23+** |

## ORDER OF WORK

1. **Bin raid** — pull FCs, receivers, batteries, hardware. Test the FCs over USB (Betaflight Configurator) and check battery health.
2. **Buy the v0 gaps** — whatever the bins didn't cover.
3. **Build the box** — XIAO ESP32S3 Sense + PCA9685 + Aaron's BECs + kill switch on the roll cage.
4. **Phone UI first** — WiFi manual drive, then autonomous.
5. **Add the radio + FC sensor node** once the phone loop works.
6. **Audio + distance sensors** — the robot gets ears, a voice, and obstacle sense.
