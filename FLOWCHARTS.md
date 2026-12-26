# Sensor & GNSS Flowcharts

Reference notes for the Draw.io diagrams in `docs/images/`, matching the C implementation under `components/sensors/`.

## 1. Motion & Optical Health

### 1.1. BMI270 Driver (`imu.c`)
![IMU Flowchart](./docs/images/1.8.2.IMU.drawio%20%286%29.png)

Initialized on `I2C1` (`400 kHz`, `0x68`) by `hw_sens_task`. `imu_init()` uploads the `8 KB` Bosch microcode blob in `64-byte` transfers and configures `+-4g` range (`4096 LSB/g`). At runtime, `hw_sens_task` reads `6` raw accelerometer bytes every `50 ms` (`20 Hz`) and passes `(ax, ay, az)` to `imu_update_steps()`.

### 1.2. MAX30102 Driver (`heart_rate.c`)
![MAX30102 Flowchart](./docs/images/1.8.3.MAX30102.drawio%20%286%29.png)

Polled on `I2C1` (`0x57`) every `100 ms` while the Health screen is open (`50 Hz` sample rate, `18-bit` ADC, `32`-sample FIFO). Automatic gain control steps Red/IR LED currents (`0x20–0xE0`) every `1.5 s` to keep IR DC counts inside `45k–180k`, gating processing on wrist contact (`IR >= 12,000`).

### 1.3. Heart Rate Calculation
![Heart Rate Flowchart](./docs/images/1.8.3.2.Hearate.drawio%20%2811%29.png)

Bandpass-filters a `200`-sample (`4 s`) sliding window, detects peaks spaced at least `270 ms` apart, sorts the inter-beat intervals, and converts the median interval to BPM so isolated motion spikes do not skew the output.

### 1.4. SpO2 Calculation
![SpO2 Flowchart](./docs/images/1.8.3.1.SpO2.drawio%20%285%29.png)

Computes `R = (AC_red / DC_red) / (AC_ir / DC_ir)` from Red (`660 nm`) and IR (`880 nm`) channels, clamps `R` to `[0.3, 0.6]`, and evaluates `SpO2 = -45.060 * R^2 + 30.354 * R + 94.845`. Updates are discarded if signal quality is low or if the IMU classifies current motion as running.

## 2. Step Counting & GNSS Tracking

### 2.1. NMEA Parsing & Route Filtering (`gps_tracker.c`)
![GPS Flowchart](./docs/images/1.9.GPS_handle%20%282%29.drawio%20%287%29.png)

Reads `$GNRMC`, `$GNGGA`, and `$GNGSV` sentences over `UART1` (`9600 bps`, `4 KB` RX buffer) using an empty-field-safe tokenizer (`gps_parser.c`). Fixes with `>= 4` satellites and `HDOP <= 5.0` pass through a `< 1.5 km/h` stationary drift lock, speed/turn spike filters, and weak-signal EMA smoothing before appending to PSRAM and `/spiffs/current.tmp`.

### 2.2. Step & Cadence Detector (`imu_update_steps`)
![Step Counter Flowchart](./docs/images/1.8.2.1.Step_counter.drawio%20%2814%29.png)

Computes 3D vector magnitude `sqrt(ax^2 + ay^2 + az^2)`, removes `1g` static gravity via a first-order low-pass filter (`alpha = 0.08`), and applies hysteresis (`0.28g` arm / `0.15g` release) within a `300–1500 ms` cadence window (`2`-step warmup).

### 2.3. Workout Distance Accumulation
![Distance Flowchart](./docs/images/1.8.2.2.Distance_count.drawio%20%287%29.png)

Accumulates outdoor distance once motion is confirmed (`3` consecutive fixes above `1.5 km/h`). After a tunnel or building dropout, gap speed is checked (`<= 3.0 m/s` walking, `<= 15.0 m/s` cycling) so unrealistic jumps start a new track segment rather than drawing a straight line across obstacles.
