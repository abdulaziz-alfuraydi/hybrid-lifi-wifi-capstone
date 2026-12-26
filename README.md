# Hybrid Li-Fi / Wi-Fi Secure Communication System (Senior Design Capstone)

**Author:** Abdulaziz Mohammed Alfuraydi — B.Sc. Electrical Engineering (Communications & Electronics), Majmaah University (Expected Jan 2027)  
**Stack:** `MATLAB` · `Python (NumPy, SciPy)` · `ESP32 / ESP-IDF (FreeRTOS C)` · `CRC-16` · `Wi-Fi / UDP`

![Hybrid Li-Fi / Wi-Fi Architecture Boundary](docs/hybrid_lifi_wifi_architecture.svg)

---

## 1. System Overview & Architecture Boundary

Indoor optical wireless (**Li-Fi**) provides physical-layer spatial confinement and RF-interference immunity, while **Wi-Fi** guarantees continuity during line-of-sight blockage. To maintain strict engineering verification discipline, the capstone separates **analytical/simulation modeling** from **embedded firmware architecture**:

- **Simulation Track (`MATLAB` & `Python`):** 3-D Lambertian direct-LOS indoor optical channel modeling and transimpedance amplifier (`TIA`) receiver noise/SNR trade-off screening grounded in manufacturer datasheets.
- **Embedded Track (`ESP32` / `FreeRTOS C`):** Access-point and terminal firmware implementing dual-UART optical modulation/uplink interfaces, GPIO synchronization control, `CRC-16` framed backhaul, and automatic `Wi-Fi / UDP` fallback.

---

## 2. Technical Summary & Reproducible Baselines

| Component | Tools & Inputs | Key Engineering Scope |
| :--- | :--- | :--- |
| **Indoor Optical Channel Model** | `MATLAB` (`6.0 × 6.0 × 3.35 m` room, 4 ceiling LEDs, `0.85 m` receiver plane) | Deterministic direct-LOS irradiance and channel DC gain map (`H_total = 2.27e-7`, `P_r = 6.82e-8 W` at center). |
| **Receiver TIA Noise / SNR Screening** | `Python (NumPy/SciPy)`, `OPT101` & `Hamamatsu S5971 + OPA380` datasheets | Automated consistency checks and closed-loop spectral TIA trade-off analysis across **`682` parametric cases** and `66` inverse design targets. |
| **Embedded Firmware Architecture** | `ESP32`, `ESP-IDF`, `FreeRTOS C`, `Python` MAC helper | Dual-UART optical modulation/uplink drivers, GPIO boost/sync control, `CRC-16` framed packet protocol, and `Wi-Fi / UDP` handover fallback. |

*Note: Simulation screening results are kept strictly distinct from physical hardware bench measurements. Full firmware/hardware source release is subject to university capstone IP clearance.*

---

## 3. Relevant Technical Standards & References

- **IEEE Std 802.11bb-2023** (incorporated into **IEEE Std 802.11-2024**) — Light Communications physical and MAC layer amendment.
- **Ghassemlooy, Popoola & Rajbhandari** — *Optical Wireless Communications: System and Channel Modelling with MATLAB* (CRC Press).
- **TI `OPT101` & Hamamatsu `S5971` Datasheets** — Referenced directly for responsivity, junction capacitance, and noise figures.
- ***Mastering the FreeRTOS Real Time Kernel*** — Real-time task scheduling and queue synchronization design patterns.
