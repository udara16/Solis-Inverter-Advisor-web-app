# Solis S6 Hybrid Inverter Advisor

**WIHASO Innovation (Pvt) Ltd.** | *Developed by Udara Dissanayaka*

An interactive, lightweight, single-page technical reference web application designed for solar installers, engineers, and technicians working with the **Solis S6-EH1P(3-8)K-L-PLUS** Single Phase Hybrid Inverter Series.

## ✨ Features

- **Inverter Specifications Lookup:** Quick access to DC/PV max power, MPPT voltage ranges, input currents, battery charge/discharge limits, AC output ratings, and passthrough currents for all models (`3K`, `3.6K`, `4.6K`, `5K`, `6K`, and `8K`).
- **Wiring & Pinout Quick Guide:** Clean reference table covering:
  - CT Sensor (`COM3` 12-Pin Block)
  - Lithium BMS CAN communication (`RJ45` EIA/TIA 568B)
  - Smart Meter & 3rd-party `RS485` (Modbus RTU)
  - Battery, PV, and AC cable/breaker recommendations
  - Generator dry-contact (`G-V`) terminals
- **Fault & Alarm Troubleshooter:** Instant real-time search for common error codes (such as `CAN Fail`, `BatName-FAIL`, `NO-Battery`, `OV-G-V01`, `Over-Load`, and `ARC-FAULT`) with clear troubleshooting suggestions.
- **Mobile-Friendly & Zero Dependencies:** Built as a single `index.html` file (HTML, CSS, JavaScript) for fast loading on any device—even on slow field connections.

## 🚀 Deployment (GitHub Pages)

This app is designed to be hosted easily via **GitHub Pages**:

1. Upload `index.html` and `README.md` to your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Branch**, select `main` and `/ (root)`.
4. Click **Save** and access your live web app via the generated GitHub Pages URL.

## 🛠️ Supported Models

- `S6-EH1P3K-L-PLUS` (3kW)
- `S6-EH1P3.6K-L-PLUS` (3.6kW)
- `S6-EH1P4.6K-L-PLUS` (4.6kW)
- `S6-EH1P5K-L-PLUS` (5kW)
- `S6-EH1P6K-L-PLUS` (6kW)
- `S6-EH1P8K-L-PLUS` (8kW)

## 📚 Technical Reference

All specifications, wiring pinouts, and fault codes in this application are based on the **Solis S6-EH1P(3-8)K-L-PLUS User Manual (Version 1.0, Release Date: 08/2024)**.

> *Note: Always verify on-site conditions and follow local electrical standards and the latest official manufacturer documentation before installation or servicing.*

---

© **WIHASO Innovation (Pvt) Ltd.** — Developed by **Udara Dissanayaka**
