# Data — labelled sensor recordings

Accelerometer logs (x/y/z in m/s²) collected from the ADXL345 over I2C, streamed via ThingSpeak and exported as spreadsheets.

| File | Class | Notes |
|------|-------|-------|
| `crash.xlsx` | Crash | High-impact frontal/rear collision profile |
| `freefall.xlsx` | Freefall | Rollover / drop profile |
| `tumbling.xlsx` | Tumbling | Sustained chaotic motion after impact |
| `side_push.xlsx` | Side impact | Lateral force |
| `explosion.xlsx` | Sudden burst | Omnidirectional spike |
| `obstacles.xlsx` | Obstacles | Potholes / speed bumps (non-crash) |
| `normal_motion.xlsx` | Baseline | Normal driving |
| `dataset1.xlsx` | Early recording | 507 rows recorded in Feb 2024, used by `isolation_forest_3axis.py` |
| `combined_events.xlsx` | Combined | normal motion, obstacles, crash, side push, tumbling and explosion recordings concatenated (2,253 rows) |
| `op2.xlsx` | Model output | Anomalous rows flagged by Isolation Forest, with `anomaly_number`; used by `visualize_anomalies.py` |

## Columns

All files share the schema:

| Column | Unit |
|--------|------|
| `x_acceleration` | m/s² |
| `y_acceleration` | m/s² |
| `z_acceleration` | m/s² |

## Collection method

1. ADXL345 connected to an ESP32 Wi-Fi module, mounted on a remote-controlled bot
2. The bot was driven through simulated situations (pothole, speed bump, crash, etc.)
3. Live values streamed to ThingSpeak channel
4. Exported as `.xlsx` per event class

## License

Data released under MIT, same as code — see root LICENSE.
