# IoT Crash Detection & Emergency Response System

> **Best Final-Year Project (BE, 2024), team project** — Real-time vehicle crash detection on an Arduino with automatic GPS emergency SMS alerts. Crash thresholds were set from offline Isolation Forest analysis of recorded accelerometer data.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Platform](https://img.shields.io/badge/platform-Arduino-blue)
![Language](https://img.shields.io/badge/language-Python%20%7C%20C%2B%2B-green)
![Status](https://img.shields.io/badge/status-Research%20prototype-orange)

---

## Overview

A low-cost embedded system that detects vehicle accidents in real time using an ADXL345 3-axis accelerometer and fixed per-axis thresholds, and automatically sends the vehicle's GPS location to a configured emergency contact via SMS over the SIM800C GSM module.

**Team final-year project at KLS Gogte Institute of Technology, Belagavi (2023–2024)**, awarded **Best Final-Year Project**. The thresholds used by the firmware were chosen by running an Isolation Forest over accelerometer recordings of simulated events and looking at where the anomalies fell. The Isolation Forest runs offline in Python; it does not run on the device.

## Key features

- Threshold-based detection on the device: if any axis leaves its range, the buzzer sounds and an SMS is sent
- Offline Isolation Forest analysis of recorded data, used to choose those thresholds
- Real-time SMS over GSM with GPS coordinates
- Recordings of several simulated events: crash, freefall, tumbling, side push, explosion, obstacles, normal motion
- Modular firmware: ADXL, SIM800, GPS each tested independently before integration
- Sensor data logged to spreadsheets for offline ML analysis

## Architecture

```
+----------------+        +-----------+        +------------+
| ADXL345 (I2C)  | -----> | Arduino   | -----> | Buzzer     |
+----------------+        |   Uno     |        +------------+
                          |           |
+----------------+        |           |        +------------+
| Neo-6M / GPS   | -----> |           | -----> | SIM800C    | ---> SMS w/ GPS
+----------------+        |           |        | (GSM)      |
                          +-----------+        +------------+
                                |
                                v
                       sensor logs (xlsx)
                                |
                                v
                       Isolation Forest (Python)
                                |
                                v
                       Anomaly characterisation
```

## Repository structure

```
iot-crash-detection/
├── firmware/
│   ├── main/main.ino                       # Integrated ADXL + GSM + GPS
│   └── modules/                            # Subsystem test sketches
│       ├── adxl_sim800.ino                 # ADXL + SIM800 only
│       ├── adxl_sim800_basic.ino           # Bare ADXL+SIM800
│       ├── gps_test.ino                    # GPS standalone
│       └── sim800_test.ino                 # SIM800 standalone
├── ml/
│   ├── isolation_forest_single_axis.py    # IF on single axis (x_accel)
│   ├── isolation_forest_3axis.py          # IF on x/y/z combined
│   └── visualize_anomalies.py             # Anomaly visualisation
├── data/                                   # Labelled sensor recordings (xlsx)
│   ├── crash.xlsx
│   ├── freefall.xlsx
│   ├── normal_motion.xlsx
│   ├── obstacles.xlsx
│   ├── tumbling.xlsx
│   ├── explosion.xlsx
│   ├── side_push.xlsx
│   ├── dataset1.xlsx                       # Early 507-row recording (Feb 2024), used by the 3-axis script
│   ├── combined_events.xlsx                # Per-event recordings concatenated (2,253 rows)
│   └── op2.xlsx                            # Anomalies output, used by visualize_anomalies.py
├── docs/                                   # Reports + IEEE paper draft + poster
├── images/                                 # Prototype + circuit photos
└── results/                                # Plots
```

## Hardware

| Component | Purpose |
|-----------|---------|
| Arduino Uno | MCU |
| ADXL345 | 3-axis accelerometer (I2C) |
| SIM800C | GSM module — sends SMS |
| Neo-6M / TinyGPS+ | GPS location |
| Buzzer | Audible alert |
| ESP32 (test bot) | Simulated crash bot for data collection |

## Firmware setup

1. Install **Arduino IDE** (1.8+ or 2.x)
2. Install libraries via Library Manager:
   - `Adafruit ADXL345`
   - `Adafruit Unified Sensor`
   - `TinyGPS++`
   - `SoftwareSerial` (built-in)
3. Open `firmware/main/main.ino`
4. **Configure your emergency contact**: search for `<YOUR_PHONE_NUMBER>` and `<OWNER_NAME>` / `<VEHICLE_PLATE>` placeholders and replace with your values
5. Wire as per circuit diagram (`images/circuit_diagram.jpg`)
6. Upload to Arduino Uno

### Accelerometer thresholds (defaults)

| Axis | Min | Max |
|------|-----|-----|
| X | -8 | 8 |
| Y | -8 | 8 |
| Z | 4 | 15 |

Tuning: collect baseline driving data, recompute via `ml/isolation_forest_3axis.py`.

## ML pipeline

```bash
cd ml
pip install pandas scikit-learn matplotlib openpyxl
python isolation_forest_3axis.py
```

### Data labels

| File | Event class |
|------|-------------|
| `crash.xlsx` | High-impact frontal/rear collision |
| `freefall.xlsx` | Free-fall (rollover) signature |
| `tumbling.xlsx` | Sustained chaotic motion |
| `side_push.xlsx` | Lateral impact |
| `explosion.xlsx` | Sudden, omnidirectional spike |
| `obstacles.xlsx` | Pothole / speed bump |
| `normal_motion.xlsx` | Baseline driving |

### Model

- **Algorithm:** Isolation Forest (sklearn)
- **Features:** x/y/z linear acceleration (m/s²)
- **Contamination:** 0.04 (single-axis) / 0.05 (3-axis)
- **Estimators:** 100 trees
- **Why this model:** unsupervised, no need for labelled crashes (rare), low compute footprint, fast inference

## Results

Anomaly plots are in `results/`. Looking at the recordings, one or more axes spike sharply during abnormal events such as a crash or side impact, and those values were used to set the threshold boundaries in the firmware. No formal accuracy or false-positive comparison was carried out.

## Documents

- `docs/project_report.pdf` — full project report
- `docs/ieee_paper_draft.docx` — IEEE paper draft (2024)
- `docs/poster.pdf` — final presentation poster

## Limitations & future work

- Threshold tuning currently empirical — could use Bayesian optimisation
- IF runs offline; on-device inference (TFLite Micro) would enable real-time ML gating
- Single SMS recipient — multi-contact + cloud relay needed for production
- No driver-state inputs (heart rate, dashcam) — fusion would lift recall
- Try transformer-based time-series anomaly detection (the area of Nachiket's later MSc dissertation)

## Authors

Final-Year Project team, Department of Information Science & Engineering, **KLS Gogte Institute of Technology, Belagavi** (2023–2024):

- **S Aditya Vardhan**
- **Basavraj R Duganavar**
- **Chinmay Chinchanikar**
- **Nachiket Magadum** ([@NachiketMagadum](https://github.com/NachiketMagadum))

**Faculty guide:** Dr. Harish H. Kenchannavar

See [AUTHORS.md](AUTHORS.md) for full credits and contributor details.

## License

MIT — see [LICENSE](LICENSE).

## Citation

If this project helps your research, please cite:

```bibtex
@misc{magadum2024iotcrash,
  author = {Magadum, Nachiket and others},
  title  = {IoT Crash Detection \& Emergency Response System},
  year   = {2024},
  url    = {https://github.com/NachiketMagadum/iot-crash-detection},
  note   = {Final-Year Project, Gogte Institute of Technology}
}
```
