# GleisMon — Semaphore System

> Railway switch position monitoring system based on LoRa wireless technology.

---

## What is this?

An autonomous monitoring system for railway switches. Each switch is equipped with sensor nodes that continuously track rail position. The data is transmitted wirelessly to trackside semaphores, which display the current switch state to train operators.

```
        [ RAILWAY SWITCH ]

   Node ──────────────── Node
    │                     │
  Sem 1               Sem 3
    │                     │
    └──────── Sem 2 ───────┘
```

---

## System Overview

| Component | Role |
|-----------|------|
| **Sensor Node** | Monitors rail position via 3 sensors (majority logic) |
| **Semaphore** | Displays switch state as green/red blinking signal |
| **Relay Station** | Collects all node data, forwards to operator |
| **Operator Device** | Central monitoring + manual override via mobile browser |

---

## Semaphore Logic

| Node A | Node B | Sem 1 | Sem 2 | Sem 3 |
|--------|--------|-------|-------|-------|
| FREE | LOCKED | 🟢 | 🟢 | 🔴 |
| LOCKED | FREE | 🟢 | 🔴 | 🟢 |
| both same | — | 🚨 | 🚨 | 🚨 |
| offline | — | 🚨 | 🚨 | 🚨 |

### Signal patterns
- 🟢 **Green** — correct switch position: 2s pause + 2 × 100ms flash
- 🔴 **Red** — other valid position: 2s pause + 2 × 100ms flash
- 🚨 **Alarm** — fault or offline: continuous 100ms ON / 100ms OFF

---

## Hardware

| Device | Board | Radio |
|--------|-------|-------|
| Sensor Node (V2) | Heltec WiFi LoRa 32 V2 | SX1276 |
| Sensor Node (V3) | Heltec WiFi LoRa 32 V3 | SX1262 |
| Semaphore | Heltec WiFi LoRa 32 V2 | SX1276 |
| Relay Station | Heltec WiFi LoRa 32 V4 + L76K GPS | SX1262 |
| Operator Device | Heltec WiFi LoRa 32 V3 | SX1262 |

---

## Radio Protocol

| Channel | Frequency | SF | Purpose |
|---------|-----------|-----|---------|
| A | 868.0 MHz | SF7 | Nodes ↔ Semaphores |
| B | 869.5 MHz | SF10 | Relay ↔ Operator |

---

## Key Features

- **Majority logic** — switch is LOCKED only when 2 of 3 sensors agree
- **Fault detection** — single sensor disagreement triggers ErrorID warning
- **Watchdog** — node silent >10s triggers OFFLINE alarm on semaphore
- **Relay + GPS** — central relay on high ground with GPS timestamp and anti-theft position tracking
- **Operator override** — force switch direction for configurable duration via mobile browser
- **Scalable** — supports 100+ switches, each semaphore listens only to its assigned nodes
- **Collision-tolerant** — simple fire-and-forget on Channel A, low duty cycle

---

## Project Status

| Module | Status |
|--------|--------|
| Node 05 firmware | ✅ Done |
| Semaphore 1/2/3 firmware | ✅ Done |
| Node 06 firmware | 🔧 In progress |
| Relay firmware | 🔧 In progress |
| Operator device + Web UI | 🔧 In progress |

---

*Source code is maintained in a private repository.*
