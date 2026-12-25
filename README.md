# nRF54L15 Development Board (v1.0)

A compact 4-layer development board for the **Nordic nRF54L15** SoC, integrating power management, USB-C connectivity, an on-board debugger, and a tuned 2.4 GHz PCB antenna.

[Key Features](#key-features) • [3D Views](#3d-views) • [RF Performance](#rf-performance) • [Documentation & Files](#documentation--files)

---

## Key Features

- **Main SoC:** [Nordic nRF54L15](https://www.nordicsemi.com/Products/nRF54L15) with dual crystals (`32 MHz` / `32.768 kHz`) and an on-board 2.4 GHz meander antenna.
- **Power Management:** [Nordic nPM1300](https://www.nordicsemi.com/Products/nPM1300) PMIC supporting USB-C and Li-Po battery input, battery charging, and I2C control.
- **On-Board Debugger:** [Nordic nRF52820](https://www.nordicsemi.com/Products/nRF52820) acting as a USB-to-SWD/UART bridge over USB-C, powered by a [TI TPS63900](https://www.ti.com/product/TPS63900) buck-boost converter.
- **Expansion & I/O:** Full GPIO breakout headers, dedicated SWD debug headers, user/reset buttons, user LED, and a `U.FL` connector for the debugger MCU.
- **PCB Design:** 4-layer board (`1.61 mm` thickness) designed in [KiCad](https://www.kicad.org/).

---

## 3D Views

| Top View | Bottom View |
| :---: | :---: |
| ![Top View](./nrf54_top.png) | ![Bottom View](./nrf54_bot.png) |

---

## RF Performance

The 2.4 GHz antenna matching network was simulated and optimized across the `2.0 – 3.0 GHz` sweep using **ADS** and **HFSS** for the BLE band (`2.400 – 2.4835 GHz`).

| Parameter | ADS (Optimized) | HFSS (3D EM) | Outcome |
| :--- | :---: | :---: | :--- |
| **Resonant Frequency** | `2.440 – 2.445 GHz` | `≈ 2.46 GHz` | Centered in BLE band |
| **`S11` (Antenna Port)** | `≈ −31 dB` | `≈ −36 dB` | Minimal reflection (`< 0.1%`) |
| **`S22` (Feed Port)** | `≈ −50 dB` | `≈ −28 dB` | Strong `50 Ω` match |
| **`S21` (Transmission)** | — | `≈ −0.2 dB` | Low loss (`~95%` power transfer) |

---

## Documentation & Files

- **Schematic:** [`nrf54-nrf54L15.kicad_sch`](./nrf54-nrf54L15.kicad_sch)
- **PCB Layers (PDF):** [PCB Stack-up & Layers (`nrf54L15-pcb.pdf`)](./nrf54L15-pcb.pdf)
- **RF Simulation (PDF):** [ADS & HFSS Report (`HFSS_report.pdf`)](./HFSS_report.pdf)
- **3D Renders:** [Top View (`nrf54_top.png`)](./nrf54_top.png) • [Bottom View (`nrf54_bot.png`)](./nrf54_bot.png)

---

## Author

Designed by **Trung Kien (Kien Hoang)** — Revision `v1.0`
