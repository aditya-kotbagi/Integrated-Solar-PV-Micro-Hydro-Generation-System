# Integrated Solar PV and Canal-Based Micro Hydro Power Generation System

A B.E. Major Project (Group No. 13) designed to provide continuous, self-sustained electricity for agricultural irrigation and rural off-grid loads by combining daytime solar photovoltaic (PV) generation with kinetic energy harvested from flowing canal water.

---

## 📌 Project Overview
Rural irrigation systems often face erratic grid electricity and seasonal solar limitations (nighttime and cloudy weather). This hybrid system integrates two complementary renewable sources into a common **12 V, 9 Ah battery bank** to power a **12 V DC submersible water pump** (70 W, 5.8–6 A):
* **Solar PV Pathway:** A 10 W solar panel ($V_{oc} = 22.9\text{ V}$, $I_{sc} = 0.587\text{ A}$) connected through an MPPT charge controller (10 V–24 V input, up to 10 A output) optimizes daytime battery charging.
* **Canal Micro-Hydro Pathway:** A Pelton wheel turbine (10 buckets spaced at $36^\circ$, ~1 m head) coupled with a 12 V, 50 W Permanent Magnet DC (PMDC) generator and XL6009 DC–DC step-up boost converter converts low-head canal water flow into supplementary DC power.

---

## 🛠️ Hardware Components & Specifications
| Component | Specification |
| :--- | :--- |
| **Solar PV Panel** | 12 V nominal, 10 W ($V_{mp} = 19.41\text{ V}$, $I_{mp} = 0.53\text{ A}$) |
| **MPPT Charge Controller** | 10 V – 24 V input range, up to 10 A output (up to 84 W at 12 V) |
| **Micro-Hydro Turbine** | Pelton wheel, 14 cm diameter, 10 buckets, 1 m head, 10–12 mm nozzle |
| **Generator** | Permanent Magnet DC (PMDC) Generator, 12 V, 50 W |
| **DC–DC Boost Converter** | XL6009 step-up module (3 V–32 V input, 5 V–38 V output, up to 4 A peak) |
| **Battery Storage** | 12 V, 9 Ah rechargeable battery (~1.55 hrs continuous pump backup) |
| **Load** | 12 V DC Submersible Water Pump (5.8 A, ~70 W, 38 mm body diameter) |
| **Hydraulic Setup** | 50-liter water tank, PVC piping, and flow control valves |

---

## 📊 Key Experimental Results
* **Solar Panel Voltage:** Measured **19.17 V** (without battery connected) and **13.32 V** (under battery charging load).
* **Turbine Runner Speed:** Increased from **48.8 RPM** (without pressure) to **88.6 RPM** (with pressurized water jet).
* **PMDC Generator Output:** Generated **21.8 V** at ~88.6 RPM (up to **29.1 V** peak open-circuit voltage).
* **Hydraulic Design Sizing:** At 20–30 LPM flow rate and 1 m head, ideal jet velocity reached **4.43 m/s** using a **10–12 mm** nozzle diameter.

---

## 📂 Repository Structure
* `docs/` — Complete B.E. Project Report (`REPORT_WITH_PHOTO GROUP 13.pdf`) and Final Phase Presentation (`final_ppt_integrated_solar_pv.pptx`).
* `diagrams/` — System block diagram (Fig. 3.1) and hardware wiring diagram (Fig. 3.10).
* `images/` — Experimental setup photos (50L tank, Pelton turbine, solar panel, and multimeter readings).
* `calculations/` — Flow rate, nozzle sizing, battery runtime, and hydraulic power calculations.

---

## 👥 Team & Institution (Group No. 13)
* **Team Members:** Aditya M. Kotbagi (2BU22EE001), Darshan M. Hidakal (2BU22EE013), Harsha M. Goudar (2BU22EE016), Santosh P. Kundargi (2BU22EE021)
* **Project Guide:** Prof. Mallikarjun Bhagawati, Assistant Professor, Dept. of EEE
* **Institution:** S. G. Balekundri Institute of Technology (SGBIT), Belagavi (VTU) — AY 2025–26
