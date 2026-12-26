# Subsystem Algorithm Flowcharts

This document accompanies the Draw.io subsystem flowcharts in `docs/images/` and summarizes how each sensor and tracking pipeline is implemented in the ESP32-S3 firmware (`components/sensors/`).

---

## 1. Motion and Optical Health Drivers

### 1.1. BMI270 6-Axis IMU Driver (`components/sensors/imu.c`)
![IMU Flowchart](./docs/images/1.8.2.IMU.drawio%20%286%29.png)

- **Implementation:** Initialized over shared `I2C_NUM_1` (`400 kHz`, address `0x68`) by `hw_sens_task` on Core 0. During boot, `imu_init()` uploads the `8 KB` Bosch ASIC microcode (`bmi270_config_file`) in `64-byte` bursts and configures the accelerometer to `+-4g` (`4096 LSB/g`). At runtime, `hw_sens_task` polls `6` raw acceleration bytes every `50 ms` (`20 Hz`), reconstructs signed 16-bit little-endian axes, scales them to `g`, and passes `(ax, ay, az)` into the software step detector.

### 1.2. MAX30102 PPG Optical Sensor Driver (`components/sensors/heart_rate.c`)
![MAX30102 Flowchart](./docs/images/1.8.3.MAX30102.drawio%20%286%29.png)

- **Implementation:** Polled over `I2C_NUM_1` (`400 kHz`, address `0x57`) every `100 ms` while the Health screen is active. Configured for `50 Hz` sampling at `18-bit` ADC resolution using the internal `32`-sample FIFO. Automatic gain control adjusts Red and IR LED drive currents (`0x20-0xE0` in `1.6 mA` steps every `1.5 s`) to keep the IR DC baseline within `45,000-180,000` counts across different skin tones and strap tightness, and gates processing on wrist-contact detection (`IR >= 12,000`).

### 1.3. Heart Rate Estimation
![Heart Rate Flowchart](./docs/images/1.8.3.2.Hearate.drawio%20%2811%29.png)

- **Implementation:** Removes the slow optical DC baseline and high-frequency noise with a cascaded software bandpass filter ($\alpha_{HP} = 0.061$, $\alpha_{LP} = 0.45$) over a `200`-sample (`4 s`) sliding window. Detects systolic peaks separated by at least `270 ms` and computes the median inter-beat interval (via insertion sort) to reject isolated motion spikes before converting to BPM.

### 1.4. SpO2 (Blood Oxygen Saturation) Estimation
![SpO2 Flowchart](./docs/images/1.8.3.1.SpO2.drawio%20%285%29.png)

- **Implementation:** Extracts AC RMS/peak-to-peak amplitude and DC baseline from both Red (`660 nm`) and Infrared (`880 nm`) channels to compute the ratio of ratios:
  $$R = \frac{AC_{Red} / DC_{Red}}{AC_{IR} / DC_{IR}}$$
  $R$ is mapped through an empirical calibration curve and cross-checked against a signal-quality threshold (`SQI >= 15`) and IMU motion classification (suppressing invalid SpO2 updates when running is detected).

---

## 2. Step Counting and GNSS Route Logging

### 2.1. GNSS NMEA Parsing and Route Filtering (`components/sensors/gps_tracker.c`)
![GPS Flowchart](./docs/images/1.9.GPS_handle%20%282%29.drawio%20%287%29.png)

- **Implementation:** `gps_task` reads raw NMEA 0183 sentences from the GT-U8 receiver over `UART_NUM_1` (`9600 bps`, `4 KB` RX ring buffer) and parses `$GNRMC`/`$GPRMC`, `$GNGGA`/`$GPGGA`, and `$GNGSV` frames using an empty-field-safe tokenizer (`gps_parser.c`). Valid fixes (`>= 4` satellites, `HDOP <= 5.0`) pass through a `< 1.5 km/h` stationary drift lock, segment speed/turn-angle spike rejection, and weak-signal EMA smoothing before appending to the PSRAM track buffer and flushing to `/spiffs/current.tmp`.

### 2.2. Software Step Counter and Cadence Filter (`imu_update_steps`)
![Step Counter Flowchart](./docs/images/1.8.2.1.Step_counter.drawio%20%2814%29.png)

- **Implementation:** Computes orientation-independent 3D acceleration magnitude ($\sqrt{a_x^2 + a_y^2 + a_z^2}$), tracks static `1g` gravity with an IIR low-pass filter ($\alpha = 0.08$), and feeds dynamic acceleration into a two-level hysteresis detector (`0.28g` trigger, `0.15g` re-arm) with a `300-1500 ms` cadence window and a `2`-step warmup gate to reject isolated wrist movements.

### 2.3. Workout Distance Accumulation
![Distance Flowchart](./docs/images/1.8.2.2.Distance_count.drawio%20%287%29.png)

- **Implementation:** Accumulates outdoor walking and cycling distance from filtered GNSS segments once moving state is confirmed (`3` consecutive fixes above `1.5 km/h`), while bounding reacquisition gaps (`<= 3.0 m/s` walking, `<= 15.0 m/s` cycling) so tunnel or building dropouts start a clean track segment instead of drawing false straight-line jumps.
