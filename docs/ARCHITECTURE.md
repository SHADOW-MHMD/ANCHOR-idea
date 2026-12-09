# 🏗️ ANCHOR — Technical Architecture & Privacy Blueprint

This document details the system architecture, data flow, hardware-software boundaries, and privacy guarantees of the **ANCHOR** ecosystem.

---

## 1. High-Level System Flow

```text
[ Google Calendar / Keep Notes / Homework Photo ]
                       │
                       ▼  (HTTPS · Text / Image Extraction)
        [ Google Gemini 3.5 Flash Lite ]
        (Chaos-to-One Filter & 5-Min Shredder)
                       │
                       ▼  (Single Atomic Task)
        ┌──────────────────────────────┐
        │         ANCHOR DOCK          │
        │   Raspberry Pi Zero 2W       │
        ├──────────────────────────────┤
        │ • SG90 Servo (Phone Lock)    │
        │ • Waveshare 2.13" E-Paper    │
        │ • AS608 Fingerprint Start    │
        │ • Sensirion SCD40 (CO₂)      │
        │ • ESP32-CAM (Local MediaPipe)│
        └──────────────┬───────────────┘
                       │  BLE 5.0 (4-byte encrypted packets)
                       ▼
        ┌──────────────────────────────┐
        │       EVERYWHERE BAND        │
        │   Nordic nRF52840 (FreeRTOS) │
        ├──────────────────────────────┤
        │ • MAX30102 (Pulse / HRV PPG) │
        │ • MPU-6050 (6-Axis Drift)    │
        │ • Precision LRA Haptic Motor │
        └──────────────────────────────┘
```

---

## 2. Subsystem Breakdown

### A. ANCHOR Dock (Desk Unit)
- **Compute:** Raspberry Pi Zero 2W (Quad-Core 64-bit ARM CPU) orchestrating display updates, servo lock state, sensor polling, and BLE communication with the band.
- **Display:** Waveshare 2.13" E-Paper via SPI. Refreshes only when the active atomic task changes, eliminating blue light, animations, and notification badges.
- **Physical Friction:** An `SG90` micro servo drives a physical latch that encloses the smartphone inside the dock bay for the duration of the sprint.
- **Environmental Cognition:** A `Sensirion SCD40` photoacoustic NDIR sensor tracks room CO₂ levels. When CO₂ rises into fatigue thresholds, the dock prompts a 2-minute ventilation/stretch break.
- **Tactile Anchors:** A magnetic detachable fidget cube gives restless hands non-visual stimulation; a dedicated 1-tap crisis button immediately pauses the timer and starts a guided breathing cycle.

### B. Everywhere Band (28g Screenless Wearable)
- **MCU & OS:** `Nordic nRF52840` running **FreeRTOS** with aggressive sleep states for a **7-day battery life** on a `120mAh` LiPo cell (25-minute recharge).
- **Somatic Regulation:** `MAX30102` optical PPG monitors pulse and heart-rate variability (HRV). When anxiety spikes are detected (e.g., >100+ BPM sudden spike at rest), the LRA motor runs a **4-7-8 haptic breathing pacer** on the wrist.
- **Anti-Drift Loop:** `MPU-6050` 6-axis IMU detects prolonged stillness/zoning-out during study blocks and sends a subtle tactile tap to break time-blindness freeze.
- **Urgent Parent Call Bypass:** If a whitelisted parent contact calls while the phone is locked, the dock bridges audio as a hands-free speakerphone and notifies the band with a distinct vibration pattern.

### C. Gemini 3.5 Flash Lite AI Core
- **Chaos-to-One Filter:** Pulls messy calendar events, checklists, and notes, ranks by urgency + energy curve, and outputs **one** 5–15 minute micro-sprint.
- **Multimodal Homework Intake:** Users snap a photo of handwritten or printed homework sheets; Gemini extracts assignments and due dates without manual entry.
- **Zero Cost Tier:** Designed to operate within Gemini 3.5 Flash Lite's free tier (500 requests/day), keeping recurring software costs at `₹0/month`.

---

## 3. Bedroom Privacy Guarantees

1. **On-Device INT8 Inference:** Quantized MediaPipe perception runs locally on CPU (`ESP32-CAM` / `Raspberry Pi Zero 2W`). No cloud vision APIs are ever called for camera frames.
2. **Volatile RAM-Only Pipeline (<50ms):** Video frames live strictly in volatile RAM during inference and are overwritten/destroyed in under **50 milliseconds**. Nothing is written to SD storage.
3. **Physical Mechanical Shutter:** A spring-loaded physical shutter covers the camera lens whenever a study sprint is not active.
4. **Minimal BLE Telemetry:** Only 4-byte state packets (e.g., `PULSE_SPIKE`, `DRIFT_TAP`, `CALL_ALERT`) travel over encrypted BLE 5.0 between the band and dock.
