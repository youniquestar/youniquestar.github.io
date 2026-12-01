---
layout: post
title: "Autonomous Barrier Gate with RFID Access Control"
description: An automated RFID access-control barrier gate (rev 2) driven by an Arduino Nano, MFRC522 13.56MHz RFID reader (3.3V AMS1117 + resistive dividers), 12V Toyota/DENSO wiper motor, BTS7960 43A H-bridge, fail-safe NC limit switches, NC obstruction safety sensor, and EEPROM Master Card management.
skills:
  - Arduino Nano
  - C++
  - RFID (MFRC522)
  - SPI Protocol
  - BTS7960 Motor Driver
  - Worm Gear Motor
  - Fail-Safe Controls
  - Embedded State Machines

main-image: /cover.jpg
order: 7
---

## Overview

An **autonomous RFID-based access control barrier gate** (hardware revision `rev 2`, firmware `v1.0` prototype) designed to regulate vehicular and pedestrian access for automotive service bays, smart residential perimeters, and robotics laboratories. Built around an **Arduino Nano**, the system authenticates 13.56 MHz MIFARE Classic cards with an **RC522** module (using on-device EEPROM Master Card enrolment for up to 50 cards) and actuates a **100 cm aluminium-composite-panel (ACP) arm** via a **12 V Toyota/DENSO windshield wiper motor** (`85110-48080` / `159200-5542`) and a **BTS7960 43 A H-bridge**.

Gate travel is bounded by **normally-closed (NC) fail-safe limit switches** (`0°` closed and `90°` open), guarded by an **NC obstruction sensor** (`A0`), and driven with PWM soft-start ramping and learned-travel creep deceleration.

---

## System Components & Hardware Architecture (Rev 2)

| Component | Specification | Role |
|-----------|--------------|------|
| **Arduino Nano** | ATmega328P (`16 MHz`) | Non-blocking 5-state machine & access logic |
| **MFRC522** | `13.56 MHz` RFID (`3.3 V` SPI via `AMS1117-3.3` & `1 kΩ / 2 kΩ` dividers) | Contactless card/fob authentication |
| **Wiper Motor** | `12 V` Toyota `85110-48080` / DENSO `159200-5542` (Layout A: `T1` low-speed to `M+`, `T5` ground to `M-`) | Self-locking worm-gear drive (mounted with insulating bushings) |
| **BTS7960 Driver** | `43 A` H-Bridge (`R_EN`/`L_EN` on `A1`/`A2`, `10 kΩ` pull-downs) | Bidirectional PWM motor drive with hardware disable |
| **Limit Switches** | `2× V-156-1C25` wired **NC** (`D2` Closed, `D3` Open) + `100 nF` noise caps | Fail-safe end-of-travel detection (broken wire stops motor) |
| **Obstruction Sensor** | IR beam or inductive loop wired **NC** (`A0`) | Stops and reopens closing gate on obstruction or fault |
| **LM2596 + Protection** | `15 A` fuse, reverse-polarity protection, `SMBJ15A` TVS, `1000 µF` cap, LM2596 (`5.0 V` logic) | Protected `12 V` motor rail & regulated `5 V` logic rail |
| **Indicators** | Green LED (`D4`), Red LED (`D7`), `5 V` buzzer via `2N2222` (`D8`) | State, learn-mode, and fault audio-visual feedback |
| **Barrier Arm** | `100 cm × 5 cm` solid yellow ACP strip *(counterweight & external support bearing optional depending on weight, length & material)* | Physical barrier arm |

---

## Power Distribution & Wiring Architecture

- **Protected 12 V Bus:** `12 V` battery feeds a `15 A` fuse, reverse-polarity protection, and `SMBJ15A` TVS into the BTS7960 (`B+`/`B-` with `1000 µF / 25 V` decoupling) and the LM2596 buck converter (`IN+`/`IN-`).
- **Regulated 5.0 V & 3.3 V Rails:** LM2596 (set to `5.0 V` under no load) powers Nano `5V`, BTS7960 `VCC`, obstruction sensor, buzzer `+`, and an `AMS1117-3.3` regulator for RC522 `3.3V`.
- **Motor Control:** `RPWM` (`D5`, open) and `LPWM` (`D6`, close) with firmware-gated `R_EN` (`A1`) / `L_EN` (`A2`) and `4 × 10 kΩ` pull-downs; `100 nF` caps filter `D2`/`D3` NC limit lines.
- **RC522 SPI Level Shifting:** `RST` (`D9`), `SDA` (`D10`), `MOSI` (`D11`), and `SCK` (`D13`) drop `5 V` to `~3.3 V` via `1 kΩ / 2 kΩ` resistive dividers (`MISO` on `D12` connects directly).

---

## Access Control & Safety Flow

1. **Startup Homing:** Checks `NC` limits (`D2`/`D3`). If arm position is unknown, emits 4 warning beeps and closes slowly at `PWM_CREEP` with obstruction sensing active.
2. **Master Card & EEPROM Learn Mode:** The first card tapped after upload becomes the Master Card; tapping Master opens a 10 s Learn Mode (both LEDs solid) to add or remove up to 50 user cards without a PC.
3. **Opening & Learned-Travel Creep:** Stored card ramps motor smoothly from `PWM_MIN` (`60`) to `PWM_CRUISE` (`110`), learning full travel time and creeping (`PWM_CREEP` `70`) for the final 20% of subsequent strokes.
4. **Auto-Close & Obstruction Reversal:** Waits `8000 ms` (`AUTO_CLOSE_MS`), emits 3 pre-close warning beeps, and closes with a periodic beep. Any obstruction (`A0`), valid card tap, or fault during closing stops or reverses safely.

---

## Source Code & Documentation

🔗 [View on GitHub: youniquestar/autonomous-rfid-barrier-gate](https://github.com/youniquestar/autonomous-rfid-barrier-gate)
