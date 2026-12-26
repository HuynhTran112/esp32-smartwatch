# Subsystem Algorithm Flowcharts

These notes accompany the Draw.io diagrams in `docs/images/` and summarize how each sensor and route-tracking pipeline works in `components/sensors/`.

---

## 1. Motion and Optical Health Drivers

### 1.1. BMI270 6-Axis IMU Driver (`components/sensors/imu.c`)
![IMU Flowchart](./docs/images/1.8.2.IMU.drawio%20%286%29.png)

`hw_sens_task` initializes the BMI270 on `I2C_NUM_1` (`400 kHz`, address `0x68`), uploading the `8 KB` Bosch ASIC configuration array (`bmi270_config_file`) in `64-byte` bursts at boot and setting the accelerometer range to `+-4g` (`4096 LSB/g`). During operation it polls `6` raw acceleration bytes every `50 ms` (`20 Hz`), unpacks signed 16-bit little-endian axes, scales them to `g`, and feeds `(ax, ay, az)` into `imu_update_steps()`.

### 1.2. MAX30102 PPG Optical Sensor Driver (`components/sensors/heart_rate.c`)
![MAX30102 Flowchart](./docs/images/1.8.3.MAX30102.drawio%20%286%29.png)

Polled on `I2C_NUM_1` (`0x57`) every `100 ms` while the Health screen is open, running at `50 Hz` and `18-bit` ADC resolution via the `32`-sample internal FIFO. Every `1.5 s`, automatic gain control adjusts Red and IR LED drive currents (`0x20-0xE0` in `1.6 mA` steps) to keep the IR DC level inside `45,000-180,000` counts, and gates optical processing on wrist contact (`IR >= 12,000`).

### 1.3. Heart Rate Estimation
![Heart Rate Flowchart](./docs/images/1.8.3.2.Hearate.drawio%20%2811%29.png)

A cascaded IIR bandpass filter ($\alpha_{HP} = 0.061$, $\alpha_{LP} = 0.45$) strips baseline wander and high-frequency noise across a `200`-sample (`4 s`) window. Systolic peaks spaced at least `270 ms` apart are collected, and their inter-beat intervals are sorted to extract the median period before converting to BPM, preventing single motion spikes from skewing the reading.

### 1.4. SpO2 (Blood Oxygen Saturation) Estimation
![SpO2 Flowchart](./docs/images/1.8.3.1.SpO2.drawio%20%285%29.png)

AC amplitude and DC baseline are extracted from both Red (`660 nm`) and Infrared (`880 nm`) channels to compute the ratio of ratios:
$$R = \frac{AC_{\text{Red}} / DC_{\text{Red}}}{AC_{\text{IR}} / DC_{\text{IR}}}$$
$R$ (clamped to `[0.3, 0.6]`) is evaluated with Maxim's empirical quadratic curve ($SpO_2 = -45.060 R^2 + 30.354 R + 94.845$), then gated against signal quality (`SQI >= 15`) and IMU motion state (discarding SpO2 updates while running).

---

## 2. Step Counting and GNSS Route Logging

### 2.1. GNSS NMEA Parsing and Route Filtering (`components/sensors/gps_tracker.c`)
![GPS Flowchart](./docs/images/1.9.GPS_handle%20%282%29.drawio%20%287%29.png)

`gps_task` reads NMEA 0183 sentences from the GT-U8 module over `UART_NUM_1` (`9600 bps`, `4 KB` RX ring buffer) and parses `$GNRMC`/`$GPRMC`, `$GNGGA`/`$GPGGA`, and `$GNGSV` sentences with an empty-field-safe tokenizer (`gps_parser.c`). Fixes with `>= 4` satellites and `HDOP <= 5.0` pass through a `< 1.5 km/h` stationary drift lock, speed/turn-angle spike rejection, and weak-signal EMA smoothing before appending to the PSRAM track buffer and `/spiffs/current.tmp`.

### 2.2. Software Step Counter and Cadence Filter (`imu_update_steps`)
![Step Counter Flowchart](./docs/images/1.8.2.1.Step_counter.drawio%20%2814%29.png)

Computes orientation-independent 3D acceleration magnitude ($\sqrt{a_x^2 + a_y^2 + a_z^2}$), tracks static `1g` gravity via a low-pass filter ($\alpha = 0.08$), and passes dynamic acceleration through a hysteresis detector (`0.28g` trigger, `0.15g` release) with a `300-1500 ms` cadence window and a `2`-step warmup gate.

### 2.3. Workout Distance Accumulation
![Distance Flowchart](./docs/images/1.8.2.2.Distance_count.drawio%20%287%29.png)

Accumulates outdoor walking and cycling distance from validated GNSS segments once motion is confirmed (`3` consecutive fixes above `1.5 km/h`). Reacquisition after a signal dropout checks elapsed gap speed (`<= 3.0 m/s` walking, `<= 15.0 m/s` cycling) so tunnel or building dropouts start a new track segment instead of drawing a false straight-line jump.
