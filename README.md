# ⚓ ANCHOR

**Ambient Neuro-cognitive Chronometer for Hyperfocus & Overload Reduction**

> *"The last 20 years of technology were about trapping human attention. The real innovation for our generation is learning how to protect it."*

**ANCHOR** is an open-hardware & assistive AI concept designed by **Muhammed Mishal** (Class 9) to solve **executive dysfunction, task paralysis, and time blindness** for students and neurodivergent minds—without adding another distracting app to a glowing screen.

---

## 🧠 The Problem: The Focus App Paradox

More than **400 million people** worldwide live with ADHD (and **1 in 5** people are neurodivergent), representing over **$300B** in lost productivity annually. Yet every existing productivity tool (Notion, Forest, Todoist, phone timers) suffers from one fatal paradox:

> **To use a focus app, you already have to be focused.**

When willpower is forced to fight the exact same screen that delivers endless dopamine feeds, willpower loses every time. Neurodivergent brains don't need another notification-filled app—they need **physical friction** and **environmental scaffolding**.

---

## 🛠️ The ANCHOR Ecosystem (3 Core Pillars)

ANCHOR is not a medical cure—just like eyeglasses don't cure eyesight, ANCHOR is an **assistive cognitive tool** built from three synchronized components:

### 1. 🔒 The ANCHOR Dock (Desk Sanctuary)
A physical desk unit powered by a **Raspberry Pi Zero 2W** that removes phone distraction and screen overwhelm:
- **Physical Phone Lock:** An `SG90` micro servo physically latches your phone inside the dock until your study sprint finishes.
- **1-Task E-Ink Display:** A calm, zero-backlight `Waveshare 2.13"` e-paper display shows **literally ONE task at a time** (e.g., `Chemistry Homework · 15 mins`).
- **Frictionless Start:** An `AS608` fingerprint sensor starts your sprint with a single tap.
- **Room Air & CO₂ Monitoring:** A `Sensirion SCD40` photoacoustic NDIR CO₂ sensor detects stuffy bedroom air before cognitive fatigue hits.
- **Edge Burnout Perception:** An `ESP32-CAM` running quantized local MediaPipe models detects stress/fatigue and triggers gentle breaks.
- **Tactile & Safety Controls:** A detachable **Magnetic Fidget Cube** for restless hands and a **1-Tap Crisis Button** that pauses the session for a 2-minute guided breathwork reset.

### 2. ⌚ The Everywhere Band (Somatic Biofeedback)
Attention struggles don't stop when you step away from your desk. The **28g screenless wristband** runs FreeRTOS on a **Nordic nRF52840** with a **7-day battery**:
- **Anxiety & Panic Detection:** A `MAX30102` optical PPG pulse oximeter catches heart-rate spikes and triggers rhythmic **4-7-8 haptic breathing pulses** via a precision LRA motor.
- **Anti-Drift Motion Sensing:** An `MPU-6050` 6-axis gyro detects when you freeze or zone out staring at a wall and delivers a subtle physical tap to snap you back.
- **Parent Urgent Call Bypass:** Encrypted 4-byte BLE 5.0 packets let urgent parent calls vibrate the wrist with a distinct pattern—and the dock acts as a hands-free speakerphone so you never have to unlock your phone.

### 3. 🧠 Google Gemini 3.5 Flash Lite (The Chaos-to-One AI Engine)
Traditional planners dump 15 scary deadlines at once, causing instant brain freeze. ANCHOR uses **Gemini 3.5 Flash Lite** as an invisible background filter:
- **Chaos-to-One Filter:** Ingests Google Calendar, Tasks, and Keep notes, hiding the noise and feeding **only ONE atomic step** to the dock.
- **Photo Homework Intake:** Snap a photo of a messy assignment sheet—Gemini extracts tasks and deadlines automatically with zero typing.
- **Atomic Decomposition:** Breaks intimidating multi-hour projects into **5-minute micro-sprints** with immediate checkpoints.
- **Focus DNA & Energy Curves:** Schedules demanding work around your natural daily cognitive peaks rather than rigid timetables.

---

## 🔐 Privacy-by-Design (100% Bedroom Safe)

Placing a camera in a student's private bedroom requires strict, verifiable hardware and software guarantees:
1. **100% On-Device CPU Processing:** Quantized MediaPipe INT8 vision runs locally on the Raspberry Pi Zero / ESP32—no cloud video upload, no GPU required.
2. **Volatile RAM Destruction:** Every frame is processed in volatile RAM and destroyed in **under 50 milliseconds**. Zero frames touch disk.
3. **Physical Mechanical Shutter:** A spring-loaded physical cover snaps shut over the camera lens whenever you are not in an active docked sprint.
4. **Zero Cloud Telemetry:** Only tiny 4-byte Bluetooth Low Energy telemetry packets move between the band and dock.

---

## 💰 Affordability & Bill of Materials

Every component is off-the-shelf consumer hardware available from **Robu.in** or **Amazon India**, solderable on a student desk:

| Item / Tier | Cost (INR) | Notes |
| :--- | :--- | :--- |
| **ANCHOR Dock Raw BOM** | **₹5,520** | RPi Zero 2W, 2.13" E-Paper, ESP32-CAM, SCD40, SG90, AS608 |
| **Everywhere Band Raw BOM** | **₹2,030** | nRF52840, MAX30102, MPU-6050, LRA Motor, 120mAh LiPo, Silicone Strap |
| **Total Raw Parts Cost** | **₹7,550** | Full dual-device hardware ecosystem |
| **Solo Prototype Build** | **₹8,000 – ₹10,000** | Including enclosure, wiring, and misc consumables |
| **Bulk Production Estimate** | **< ₹4,500** | B2B component sourcing at volume |
| **AI Core & Subscriptions** | **₹0 / month** | Gemini 3.5 Flash Lite free tier (500 RPD), zero recurring paywalls |

See [`docs/BOM.md`](docs/BOM.md) for the complete itemized parts breakdown.

---

## 📁 Repository Contents

This repository contains the **concept documentation, architecture specs, slide decks, and pitch materials** for ANCHOR:

```text
ANCHOR-idea/
├── README.md                          # Project overview, architecture, BOM summary
├── docs/
│   ├── ARCHITECTURE.md                # Detailed hardware, AI pipeline & privacy spec
│   ├── BOM.md                         # Itemized Dock & Band Bill of Materials
│   ├── PITCH_SCRIPT.md                # Complete 8-slide speaker script & stage cues
│   └── YOUTUBE_CHAPTERS.md            # Video description & chapter timestamps
├── ppt/
│   ├── ANCHOR_Pitch_Deck.pptx         # Master 16:9 PowerPoint deck (with speaker notes)
│   ├── ANCHOR_Pitch_Deck.pdf          # 8-slide HD PDF export
│   └── ANCHOR_Speaker_Cue_2Pages.pdf  # Printable 2-page A4 speaker cue sheet
└── slides/
    ├── index.html                     # Offline animated interactive React slide deck
    ├── react.production.min.js        # Local React 18 bundle (for offline use)
    ├── react-dom.production.min.js    # Local ReactDOM 18 bundle (for offline use)
    └── slides_hd/                     # 1920x1080 rendered PNGs of all 8 slides
        ├── slide_01.png
        └── ... slide_08.png
```

---

## 🖥️ Viewing the Interactive Slides Locally

Open `slides/index.html` directly in any modern browser (works 100% offline). Use `Space` or `→` / `←` arrow keys to navigate slides, and `F11` for fullscreen.

---

## 👤 Author

**Muhammed Mishal** — Class 9 Student & Solo Innovator
