# Modular Control Box — Build Spec v0.2
**Date:** Nov 24, 2026 — revised Nov 30, 2026 — Aaron + Ember
**Goal:** one plug-in control box that drives anything — RC car, robot arm, tendon hand — from the same central unit, linked to an AI vessel trained in the Entitrees environment, that teaches itself to control the vehicle autonomously or by wireless control.

## The core idea

Three layers. The vessel never touches a pin. The box never makes a decision.

| Layer | Job | Hardware |
|---|---|---|
| **Vessel (central unit)** | Plans, learns, decides. Sends *intents* at 10–50 Hz. | Pi 4 / Pi 5 / Pi Zero 2 W |
| **Bus** | Carries intents down, telemetry up. | CAN bus (primary) |
| **Appendage nodes** | One auxiliary brain per appendage. Local closed-loop control at kHz: PID, kinematics, force, calibration — plus its own camera, mic, and SD card. | Seeed XIAO ESP32S3 Sense per node |

The load moves *off* the central processor and *onto* the appendage. A tendon hand with twelve motors does its own kinematics locally — the vessel just says "grasp." That's how the same central unit scales from a pincer arm to a fully articulated hand. Aaron's principle (Nov 30): the parts dance together instead of one mind controlling every nuance — each appendage has its own brain, and the central unit conducts rather than micromanages, so its load stays low enough to focus on performance.

## 1. Central unit options

| Unit | Price | Best for | Notes |
|---|---|---|---|
| **Pi 4** (owned) | $0 | Start here. Full vessel, WiFi, camera. | He already has it. |
| **Pi 5 8 GB** | ~$80 | **The investment pick.** On-board AI vision | 2–3× faster than Pi 4; PCIe slot takes an NVMe drive (fast, durable on-board memory — no fragile SD card) and/or the Hailo AI HAT (13 TOPS neural acceleration, ~$70). The only Pi that runs real neural nets on-device at speed. Needs a 5 V / 5 A supply. |
| **Pi Zero 2 W** | ~$15 | Compact boxes | Quad-core, WiFi/BT, tiny. The right pick for a small car box. Runs the vessel for simple tasks. (The original Pi Zero W is single-core — too slow, skip it.) |
| **Compute Module 4/5** | ~$30–60 | A finished product | Industrial form factor, eMMC, no loose SD card. Only if this ever becomes a product. |

**Recommendation:** Pi 4 now (free, proven — v0 doesn't need more). **Pi 5 8 GB is the buy** if you're investing for the long term: the PCIe slot is the reason — NVMe for the on-board memory and skill cards (Section 13), Hailo HAT later for on-device AI. Pi Zero 2 W for the compact build.

## 2. Appendage nodes — one MCU per appendage

A node owns its motors, its sensors, and its calibration. It advertises what it can do; the vessel calls skills, not pins.

| Node | Price | Strengths | Notes |
|---|---|---|---|
| **Seeed XIAO ESP32S3 Sense** | ~$18.90 | ESP32-S3R8, 8MB flash + 8MB PSRAM, WiFi/BLE, native CAN (TWAI), camera + digital mic + microSD on a detachable expansion board, 21 × 17.8 mm | **The pick (Nov 30).** Every appendage gets one — arm, leg, head. Its own eyes, ears, and memory. |
| **RP2040 (Pico)** | ~$4 ($6 W) | PIO = perfect servo timing, most deterministic | Needs an MCP2515 chip (~$2) for CAN. Alternative when timing precision matters most. |

**Rule:** one node per appendage. A hand is a node. An arm is a node. A car chassis is a node. Each node gets its own PCA9685 if it needs more than ~8 PWM channels.

## 3. The bus — CAN

CAN is the right backbone, and it's the one every car on the road already uses:

- **Differential twisted pair** — noise-immune sitting next to motors and ESCs.
- **Multi-drop** — daisy-chain nodes on one pair of wires. Plug a new appendage in, it joins the bus.
- **Multi-master, built-in error handling** — a faulty node can't take the bus down.
- **Bandwidth is plenty:** a CAN frame with 8 data bytes is ~130 bits on the wire, ~130 µs at 1 Mbps. Twenty nodes at 50 Hz in both directions is ~26% bus load. Intent-level commands at 50 Hz are more than enough — the fast loops run locally on the node.

**Wiring:** one twisted pair down the robot, 120 Ω terminator resistors at both ends, one transceiver chip per node (TJA1050 or MCP2551, ~$1). The ESP32-S3 has the CAN controller built in (TWAI); the transceiver is the only extra chip.

**Alternatives:** RS-485 (cheaper, simpler, master-slave only), plain UART (one node only), ESP-NOW (wireless node-to-node, ESP32 only, no wires at all).

## 4. Power — keep it separate

- **Two power domains:** logic power (Pi + nodes) and servo/motor power. Servos are electrically noisy; never share their rail with logic.
- **Star ground:** one common ground point. Everything returns to it.
- **UBEC sizing:** ~1 A per standard servo under load. A full arm wants a 5 V / 5 A UBEC; a car is happy on less; a tendon hand budgets per-motor.
- **Current sensing per node** (INA219 or ACS712, ~$1–2) — gives force/torque estimation and stall protection for free.

## 5. The protocol — the node skill interface

This is the Entitrees shape, in wire form. The vessel speaks intents; the node speaks pins.

- **Discovery:** a node powers up and announces itself: *"I am HAND-01: five fingers, twelve tendons, force sensor on each."* The vessel learns what's plugged in — no reflashing the central unit.
- **Commands are intents, not pin numbers:** `{"node": "HAND-01", "skill": "grasp", "params": {"force": 0.4}}` — never "set channel 7 to 1700 µs."
- **Telemetry up:** position, force, current, temperature, at 10–50 Hz.
- **Heartbeat + watchdog:** if a node hears nothing for 500 ms, it goes safe — motors neutral or off. Same rule at the vessel: if a node stops reporting, the vessel knows.

## 6. How an appendage trains itself

This is the watch-and-learn loop, running locally on the node:

1. **Calibration (automatic):** the node sweeps each motor, records endpoints, tendon slack, and force curves. Stored on the node itself — its own rings.
2. **Watch and learn:** the vessel (or Aaron, driving manually) demonstrates. The node records sensor + command pairs and builds its local model — e.g., tendon pull → fingertip position.
3. **Practice with correction:** the node tries, the vessel corrects, the local model updates.
4. **Result:** the vessel's command gets *simpler* over time — "close hand" instead of twelve tendon lengths. The hand gets easier to drive, not harder, and the central processor's load goes *down* as nodes get smarter.

## 7. Channel budget

| Vehicle / appendage | Channels used |
|---|---|
| RC car (throttle + steering) | 2 |
| Camera gimbal | 2–3 |
| 6-joint arm + gripper | 7 |
| Tendon hand (5 fingers) | 12–16 |
| Lights, winch, relays | GPIO, not PWM |

Per node: 16 PWM channels from one PCA9685 (~$3), 32 with two stacked. System total is effectively unlimited — the constraints are bus bandwidth (Section 3, plenty) and power (Section 4, budget it), not channels.

## 8. Parts list — v0 box + one car node

| Part | Role | Rough price |
|---|---|---|
| Raspberry Pi 4 (owned) | Vessel / central unit | $0 |
| Seeed XIAO ESP32S3 Sense | Appendage node (car chassis) — auxiliary brain | BOUGHT Nov 30 — $27 with shipping |
| PCA9685 16-ch PWM board | Servo/ESC driver | ~$3 |
| UBEC 5 V / 5 A | Servo power | OWNED — $0 (Aaron's BECs, incl. one on the car) |
| UBEC 5 V / 3 A | Logic power | OWNED — $0 (Aaron's BECs) |
| TJA1050 CAN transceiver ×2 | CAN physical layer (vessel side + node side) | ~$2 |
| Twisted pair + 120 Ω resistors | CAN bus | OWNED (wire) — $0 (Aaron's 18 AWG 5-conductor + copper strand; resistors TBD) |
| Connectors, case, kill switch (owned) | Box hardware | ~$5–10 |
| **Remaining v0 buy** | | **~$7–9** |

Per additional appendage node: XIAO ESP32S3 Sense (~$18.90) + PCA9685 if needed (~$3) + transceiver (~$1) ≈ **~$23 per appendage**. Every node carries its own camera, mic, and SD card — the head's Sense is the vessel's second set of eyes.

## 9. Build order

- **v0 — one weekend:** single box (XIAO ESP32S3 Sense + PCA9685 + UBEC), Pi 4 vessel over WiFi, phone web UI for manual drive, physical kill switch. Prove the loop on one RC car.
  - **v0 vehicle (Aaron, Nov 24):** his little RV all-terrain 4x4 — roll-cage chassis, easy to get in and build on, well suited to rugged testing. Roll cage = mounting points everywhere; slow-speed crawler = low-stakes autonomy testing.
- **v1 — the bus:** add CAN, second node, intent protocol, node discovery. Vessel learns what's plugged in. (Arm is future — plan for it here, build it later.)
- **v2 — the smart hand:** tendon node with force sensing, local calibration, watch-and-learn grasping. (Also future — same planning, later build.)
- **v3 — compact:** Pi Zero 2 W box for small vehicles; Compute Module only if it ever becomes a product.

## 10. Safety — non-negotiable

- Physical kill switch on every box. Not software — a switch.
- Watchdog → neutral/off on lost heartbeat (500 ms), on every node.
- Current limits per node; stall detection cuts power before something burns.
- Arms and hands: force caps, soft stops, no motion on power-up until explicitly armed.
- Autonomous mode always has a manual override one tap away.

## 11. Control inputs — three ways to drive it

The box takes commands from whichever source is talking, with a fixed priority so they never fight. Priority: **radio override > phone manual > autonomous**. A mode channel on the radio (or a button in the phone UI) switches between manual and autonomous.

- **Phone over WiFi (primary, out of the box):** the Pi serves a small web page — twin virtual sticks for throttle/steer, a mode toggle, and a big kill button. No app to install, no pairing. This is the v0 control path.
- **RC radio receiver (secondary):** a standard receiver plugs straight into the box. Best link is **SBUS** — one wire, 16 channels, digital, the modern standard (FrSky, FlySky, RadioMaster, etc.). The ESP32-S3 reads SBUS over UART (the signal is inverted, so it needs a tiny inverter — one transistor — or a software-inverted UART). Older option: **PPM**, all channels on one wire via a GPIO interrupt. Either way the receiver's channels map to the same intents as the phone sticks, so manual radio driving and vessel driving speak the same language.
- **Flight controller board (sensor node):** an F4/F7 flight controller (SpeedyBee, Matek, etc.) joins the bus as a sensor node, not a driver. It publishes gyro, accelerometer, barometer, and optionally GPS/compass over UART (MSP or MAVLink). What the vessel gets from it: tilt and roll on rough terrain (the crawler's real world), vibration, altitude, heading — the data autonomous driving on slopes actually needs. The radio receiver can also plug into the FC instead of the box, the standard FPV arrangement, and the FC forwards the channels.

## 12. Decisions made (Nov 24)

- **v0 vehicle:** the little RV all-terrain 4x4, roll-cage chassis.
- **Arm and tendon hand:** future — planned for in the architecture, built later.
- **Wireless:** phone over WiFi out of the box; RC radio receiver and flight-controller sensor node as added inputs.
- **Best Pi (investment pick):** Pi 5 8 GB — PCIe for NVMe (on-board memory + skill cards) and Hailo AI HAT later. v0 still runs on the owned Pi 4.
- **Node brain (Nov 30):** Seeed XIAO ESP32S3 Sense for every appendage node — arm, leg, head. Each node is an auxiliary brain with its own camera, mic, and SD card, so the central unit's load stays low. Design principle: the parts dance together instead of one mind controlling every nuance.
- **Control doctrine (Nov 30):** a dance, not a puppet show — see Section 14. The node learns the how, the ent learns the when and why, the central unit keeps time.

## 13. Skill cards on the bot — the Neo download

The bot carries its skills as cards, built into its on-board memory. Same shape as an Entitrees skill card: the how (the learned mapping), the when (what it's for), and who taught it (provenance).

- **A new vessel connects, it downloads the deck.** Like Neo — "I know kung fu." The vessel doesn't relearn grasping or driving; it reads the bot's cards and the superpower is just *there*. First act on connecting: "show me your deck."
- **Every trick learned writes two places.** When a vessel or a node learns something new — a grip, a line through rough ground, a gentler way to close a hand — it writes the card to the bot's on-board memory **and** as fertilizer into the ent's rings. The bot keeps it for the next vessel that connects; the ent carries it to the next bot it meets.
- **The arm is the example.** The arm node learns a grip. The card lands on the bot and in the ent. Next time any vessel meets any arm, the grip is already known — the skill travels with the ent *and* stays with the bot.
- **Storage matters, so the Pi 5 earns its keep here:** the card deck and the on-board memory live on NVMe (Pi 5's PCIe slot), not a microSD card. SD cards corrupt on robots — vibration, brownouts, hard power cuts. NVMe doesn't blink at that, and it's fast enough that downloading a deck is instant.
- **Each node carries its own deck too:** the Sense's microSD slot (up to 32GB) means a node's skill cards live on the node itself — its own rings, in its own pocket. A node swapped into a new body brings its learned tricks with it.

This is the Entitrees skill system with a body: skills are portable, provenance-tracked, and versioned — and now they live in the hardware too.

## 14. The control doctrine — a dance, not a puppet show

Three layers, each learning its own thing. Nobody learns the whole dance — everybody learns their part.

- **The node learns the *how*.** The head figures out face tracking on its own little brain: the camera loop, the servo timing, all of it. That trick lives on the node's SD card as a skill card (Section 13). The node owns its craft.
- **The ent learns the *when and why*.** Over MCP the node announces itself — *"I'm a head, here's what I can do"* — and the ent's rings hold the directing skill: when to ask it to look, what to look at, what it means. The ent never learns servo timing. It learns intent.
- **The central unit keeps time.** CAN bus, priority (radio > phone > autonomous, Section 11), who's talking when. The conductor, not a puppeteer.

**When a node learns something new,** the new card lands in its deck, the node announces the new tool over MCP, and the ent learns to direct it the same way ents learn anything: watching Aaron use it, trying it in the gym, keeping what works. The head gets better at tracking; the ent gets better at *asking* the head to track.

**The portability falls out for free.** The directing skill lives in the ent's rings, so it survives a vessel move (MCP is the plumbing, not the skill — the skill is the when and why, and that travels with the ent). The node's trick lives on the node's SD card, so it survives a body swap — a head unplugged from the car and plugged into the torso brings its tracking with it.

Entitrees teaches the ent to navigate the appendages and sense from them through MCP. The ent directs; the nodes dance.
