# Modular Vessel

**One brain, many bodies.**

A modular robot vessel system. One central brain — an AI entity (an "ent") running on a Raspberry Pi, calling hardware through MCP tools — a CAN bus spine, swappable bodies, and plug-in appendage modules that each carry their own little brain.

## The principle

The parts dance together instead of one mind controlling every nuance. Each arm, leg, and head runs its own local brain, so the central unit conducts rather than micromanages — and its load stays low enough to focus on performance.

## How it works

1. **The Brain** — an ent (a seed identity) on a Pi vessel, speaking intents. MCP servers are the plumbing: tools the brain calls, not skills the ent keeps.
2. **The Bus** — CAN twisted pair (primary) plus WiFi/ESP-NOW. Intents go down at 10–50 Hz, telemetry comes back up. 120 Ω terminators, one transceiver per node.
3. **The Bodies** — the brain moves between vessels: an RC crawler (v0), a cat quadruped, a torso. One brain, many bodies.
4. **The Nodes** — every appendage is a smart node: a Seeed XIAO ESP32S3 Sense (~$13.90) with 8 MB flash + 8 MB PSRAM, its own camera, microphone, and microSD card. It runs its own closed loops locally — grip force, aim, balance — and announces itself on the bus: *"I'm a grabber arm — here are my tools."*
5. **The Dock** — one standard connection per appendage: mechanical mount + power (5 V logic + servo rail) + data (CAN). Plug in, it announces, the brain learns its skills.

## The vessels

| Vessel | Character |
|---|---|
| **RC Car** — 1/24 crawler | Race day: laser tag, rover, camera car. 5 docks: nose, roof, 2× side, rear. |
| **Cat** — quadruped | Four leg nodes + head node. |
| **Torso** — humanoid torso | Bench helper, presenter, lab hand. |

## The appendage library

Every appendage is one smart node. It uses 1 dock and brings its own Sense brain.

### Fun

| Appendage | Cost | Tools |
|---|---|---|
| IR Laser Blaster | $26 | `laser.fire()` · `laser.set_mode()` |
| Hit Sensor Vest | $22 | `hits.listen()` · `hits.score()` |
| Light & Sound Fin | $24 | `fin.show(pattern)` · `fin.play(sound)` |
| Camera Turret — FPV | $28 | `turret.look(pan, tilt)` · `cam.snap()` |

### Work

| Appendage | Cost | Tools |
|---|---|---|
| Sample Grabber Arm | $42 | `arm.move_to()` · `gripper.grip(force)` |
| Tool-Changer Hand | $38 | `hand.swap(tool)` · `hand.use()` |
| Cargo Bed / Tow Hitch | $20 | `cargo.weight()` · `hitch.lock()` |
| Work Lamp + Magnifier Mast | $21 | `lamp.aim()` · `lamp.set(level)` |

### Research

| Appendage | Cost | Tools |
|---|---|---|
| Sense Head | $18 | `head.track()` · `mic.listen()` · `cam.see()` |
| Environment Probe | $25 | `probe.read()` · `probe.log(interval)` |
| Soil & Sample Probe | $27 | `soil.read()` · `tray.collect(slot)` |
| ToF Scanner Turret | $34 | `scan.sweep()` · `scan.map()` |

## Signal flow

1. **Intent** — the brain decides: "grab that sample."
2. **MCP call** — the brain calls the node's tool: `grabber.grip(target)`.
3. **CAN broadcast** — the call rides the vessel bus. Every node hears it; only the grabber answers.
4. **Node dances** — the node runs its local loop and reports back.
5. **Telemetry** — "Got it, 40 g, no slip." The conductor adjusts the choreography for the whole body.

## Skill cards

Every trick learned writes two places: the bot's on-board memory and the ent's rings. A node's learned skills ride on its own SD card — unplug a trained grabber arm, plug it into a different body, and it brings its skills with it. Like Neo: "I know kung fu."

## Status

- v0.2 spec + parts list + blueprint flow chart — done.
- v0 build: one brain (Pi 4), one car, one blaster. Not built yet.
- Next rev: dock pinout detail, cat gait node sync, laser-tag rules card.

**Start small: one brain, one car, one blaster.**

## Files

- `blueprint.html` — the interactive blueprint. Open it in a browser: pick a vessel, build a loadout, watch the docks, nodes, and cost add up.
- `docs/spec.md` — the full build spec (v0.2).
- `docs/parts-list.md` — the parts list with prices.

## How to help

If you build hardware, write firmware, want to test a node, or just have an appendage idea, open an issue. The project is early, the spec is open, and the first build is a laser-tag RC car — a good place to start.
