# ESP32-S3 Healthcare Smartwatch with GPS Tracking

[![ESP-IDF](https://img.shields.io/badge/ESP--IDF-v5.2.2-blue.svg)](https://docs.espressif.com/projects/esp-idf/en/v5.2.2/esp32s3/index.html)
[![RTOS](https://img.shields.io/badge/RTOS-FreeRTOS%20SMP-orange.svg)](#dual-core-freertos-design)
[![LVGL](https://img.shields.io/badge/LVGL-v8.4.0-green.svg)](https://docs.lvgl.io/8.4/)
[![BLE](https://img.shields.io/badge/BLE-Bluedroid%20GATT-purple.svg)](#ble-sync-and-on-demand-wi-fi-ota)
[![Flutter](https://img.shields.io/badge/Companion%20App-Flutter%203.x-02569B.svg)](#getting-started)

A touchscreen smartwatch built on the ESP32-S3 (`16 MB` Flash, `2 MB` Quad PSRAM) running dual-core FreeRTOS and LVGL 8.4, paired over BLE with a Flutter mobile app. On the wrist, it measures heart rate, SpO2, and step cadence, records outdoor walking and cycling routes to SPIFFS with an on-board GNSS receiver, displays turn-by-turn Google Maps directions pushed from the phone, and pulls dual-bank firmware updates over HTTPS when Wi-Fi is switched on.

---

## Table of Contents

- [Demo and Hardware Prototype](#demo-and-hardware-prototype)
- [Hardware and Bus Topology](#hardware-and-bus-topology)
- [Dual-Core FreeRTOS Design](#dual-core-freertos-design)
- [Flash Partitioning and Memory Layout](#flash-partitioning-and-memory-layout)
- [On-Device Sensor Processing](#on-device-sensor-processing)
- [BLE Sync and On-Demand Wi-Fi OTA](#ble-sync-and-on-demand-wi-fi-ota)
- [Power Management and Fault Recovery](#power-management-and-fault-recovery)
- [Hardware Pinout](#hardware-pinout)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Author](#author)

---

## Demo and Hardware Prototype

### Assembled Prototype
| Front UI and 3D-Printed Enclosure | Side Profile |
| :---: | :---: |
| <img src="img/hinh2.jpg" alt="Smartwatch Front LVGL Menu UI" width="430"> | <img src="img/hinh1.jpg" alt="Smartwatch Enclosure Side Profile" width="430"> |

### Custom 2-Layer PCB Layout
| Top Layer | Bottom Layer |
| :---: | :---: |
| <img src="img/mat_truoc.jpg" alt="Custom Smartwatch PCB Top Layer" width="430"> | <img src="img/mat_sau.jpg" alt="Custom Smartwatch PCB Bottom Layer" width="430"> |

### Video Demonstration
<p align="center">
  <a href="https://youtu.be/B9uUKMm424g" target="_blank" rel="noopener noreferrer">
    <img src="https://img.youtube.com/vi/B9uUKMm424g/hqdefault.jpg" width="72%" alt="ESP32-S3 Smartwatch Video Demo">
  </a>
  <br>
  <em>Full hardware demonstration on YouTube: <a href="https://youtu.be/B9uUKMm424g" target="_blank" rel="noopener noreferrer">https://youtu.be/B9uUKMm424g</a></em>
</p>

---

## Hardware and Bus Topology

Early wearable prototypes often put the touch controller and all I2C sensors on one shared bus, which makes swipe gestures stutter whenever an optical FIFO burst or sensor retry holds the line. On this PCB, peripherals are separated across four physical interfaces:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/arch_hardware_dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="img/arch_hardware_light.svg">
    <img alt="ESP32-S3 Smartwatch Hardware and Isolated Bus Architecture" src="img/arch_hardware_light.svg" width="100%">
  </picture>
</p>

The `1.83"` ST7789 IPS panel (`240 x 284`, RGB565) runs on `SPI2` at `40 MHz` with GDMA (`queue depth = 10`), and the CST816S touch IC (`0x15`) gets `I2C_NUM_0` (`400 kHz`) to itself. The three slower sensors — BMI270 IMU (`0x68`), MAX30102 pulse oximeter (`0x57`), and MAX17048G fuel gauge (`0x36`) — share `I2C_NUM_1` (`400 kHz`) under a single polling task. The GT-U8 GNSS receiver streams NMEA 0183 sentences into `UART1` (`9600 bps`, `4 KB` RX ring buffer). Wall-clock time across deep-sleep cycles comes from an external `32.768 kHz` crystal wired directly to the ESP32-S3 RTC domain (`CONFIG_RTC_CLK_SRC_EXT_CRYS=y`), saving the board area and quiescent draw of a standalone I2C RTC chip.

---

## Dual-Core FreeRTOS Design

UI rendering is pinned to **Core 1 (`APP_CPU`)**, while sensor polling, NMEA parsing, SPIFFS writes, and the wireless stacks run on **Core 0 (`PRO_CPU`)**.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/arch_rtos_dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="img/arch_rtos_light.svg">
    <img alt="Dual-Core FreeRTOS SMP and IPC Architecture" src="img/arch_rtos_light.svg" width="100%">
  </picture>
</p>

Keeping LVGL (`Priority 6`, `8 KB` stack) on Core 1 means a slow TLS handshake during OTA or a flash sector erase in SPIFFS on Core 0 never drops display frames. On Core 0, UI screens never touch `I2C_NUM_1` directly; `hw_sens_task` (`Priority 2`) is the sole bus owner and publishes readings into mutex-guarded structs (`hardware_i2c_sensor_get_*`), avoiding cross-core bus collisions and priority inversion.

Shutdown is also decoupled from the GUI thread. When the user taps "Power Off" in the shutdown dialog, the LVGL callback signals `ui_sleep` (`Priority 5`, Core 1) rather than halting hardware inline, so LVGL releases its port lock cleanly before sensors and the display power down.

---

## Flash Partitioning and Memory Layout

### Custom 16 MB Flash Partition Table (`partitions_custom.csv`)

| Partition | Type / SubType | Size | Role |
| :--- | :--- | :--- | :--- |
| `nvs` | `data / nvs` | `256 KB` (`0x40000`) | User settings, saved Wi-Fi credentials, activity index, offline health cache |
| `otadata` | `data / ota` | `8 KB` (`0x2000`) | Active dual-bank boot slot selector |
| `phy_init` | `data / phy` | `4 KB` (`0x1000`) | RF calibration data |
| `ota_0` | `app / ota_0` | `3 MB` (`0x300000`) | Primary firmware slot |
| `ota_1` | `app / ota_1` | `3 MB` (`0x300000`) | Secondary firmware slot for rollback-safe OTA |
| `storage` | `data / spiffs` | `4 MB` (`0x400000`) | GNSS workout track files (`/spiffs/current.tmp` and saved sessions) |

### How Flash, Internal SRAM, and PSRAM Are Divided

Pre-compiled UI icons, custom LVGL fonts (`12 px` to `48 px`), and the `8 KB` Bosch BMI270 microcode blob (`bmi270_config_file`) are declared `const` and stay in Flash `.rodata` (DROM XIP) instead of eating RAM. Internal SRAM is kept for FreeRTOS task stacks, interrupt handlers, `portMUX_TYPE` spinlocks, allocations `<= 32 B`, and a reserved `32 KB` internal DMA pool (`CONFIG_SPIRAM_MALLOC_RESERVE_INTERNAL=32768`) so SPI and radio DMA descriptors never fail allocation under load.

The `2 MB` Quad PSRAM (`80 MHz`) absorbs Bluedroid dynamic buffers (`CONFIG_BT_ALLOCATION_FROM_SPIRAM_FIRST=y`), in-memory GPS track points, and the LVGL draw buffers. At boot, `watch_lvgl_port_init()` checks free PSRAM before committing to a buffer layout: with at least `111,616 B` (`~109 KiB`) free, it allocates double `48`-line partial buffers (`2 x 23,040 B`) in PSRAM with an `8 ms` refresh period; if PSRAM headroom is tighter, it drops to a single `48`-line PSRAM buffer (`12 ms`) or a `1/10`-screen buffer (`13,632 B`) in internal SRAM (`16 ms`).

---

## On-Device Sensor Processing

Subsystem flowcharts for each driver are available in [FLOWCHARTS.md](FLOWCHARTS.md).

### Step & Cadence Detection (`BMI270`, ~5% error)
The BMI270 has no ROM firmware of its own, so `imu_init()` uploads the `8 KB` Bosch ASIC configuration image in `64-byte` I2C chunks at boot and sets the accelerometer range to `+-4g` (`4096 LSB/g`). Every `50 ms` (`20 Hz`), `imu_update_steps()` computes the 3D acceleration vector magnitude ($\sqrt{a_x^2 + a_y^2 + a_z^2}$) so wrist angle does not matter, strips static `1g` gravity with a first-order IIR low-pass filter ($\alpha = 0.08$), and runs the dynamic residual through a hysteresis detector (`0.28g` trigger, `0.15g` release, `300-1500 ms` cadence window). Requiring a `2`-step rhythmic warmup filters out isolated arm gestures, and step rates `>= 145 SPM` classify the user as running. Against manual step counts, error stays around `5%`.

### Heart Rate & SpO2 (`MAX30102`, ~5% error at rest)
While the Health screen is open, `hw_sens_task` drains the MAX30102's `32`-sample `18-bit` FIFO every `100 ms` (`50 Hz` sample rate). An automatic gain loop steps Red and IR LED currents between `0x20` and `0xE0` (`1.6 mA` per step every `1.5 s`) to hold the IR DC baseline inside `45k-180k` counts across loose or tight strap fits, gating measurements on wrist contact (`IR >= 12,000`).

Heart rate is extracted from a `200`-sample (`4 s`) bandpass-filtered window ($\alpha_{HP} = 0.061$, $\alpha_{LP} = 0.45$) by sorting inter-peak intervals (`>= 270 ms` apart) and taking the median to ignore isolated motion spikes. SpO2 uses the Red/IR AC-to-DC ratio $R = (AC_{\text{Red}}/DC_{\text{Red}}) / (AC_{\text{IR}}/DC_{\text{IR}})$ evaluated through Maxim's quadratic calibration curve ($-45.060 R^2 + 30.354 R + 94.845$). Because wrist running corrupts optical AC amplitude, the driver suppresses SpO2 updates whenever the IMU reports `WATCH_MOTION_RUNNING`, and writes `0x00` (hardware shutdown) as soon as the user exits the Health screen. Resting readings match a fingertip pulse oximeter within roughly `5%`.

### Outdoor GNSS Route Logging (`GT-U8`, ~1% open-sky / ~5% multipath error)
`gps_parser.c` uses a custom tokenizer that preserves empty comma-delimited fields in incomplete `$GNRMC`, `$GNGGA`, and `$GNGSV` sentences (where standard `strtok()` misaligns columns before a 3D fix). Fixes must have `>= 4` satellites and `HDOP <= 5.0`. To stop accumulated distance from creeping upward while standing at a traffic light, `gps_tracker.c` locks position below `1.5 km/h` (`3` moving / `5` stationary confirmation fixes), rejects multipath jumps exceeding `25 m/s` or sharp impossible turn angles, and applies weak-signal EMA smoothing ($\alpha = 0.15$). Accepted points flush to `/spiffs/current.tmp` while keeping a `128 KB` SPIFFS free-space reserve. Open-sky route distance tracks within `~1%` (`~5%` under urban multipath).

### Battery Monitoring (`MAX17048G`)
Polled every `5 s` on `I2C_NUM_1` for cell voltage (`78.125 uV/LSB`) and ModelGauge state-of-charge (`SOC%`), feeding the status bar and BLE telemetry.

---

## BLE Sync and On-Demand Wi-Fi OTA

The watch exposes a custom **ESP-IDF Bluedroid GATT Server** (`Service: 12345678-1234-1234-1234-123456789abc`, `Characteristic: abcd1234-ab12-cd34-ef56-123456789abc`) with **LE Secure Connections MITM pairing (static passkey `123456`)** and a `512-byte` local MTU. Application frames carry a `*XXXX` `CRC-16-CCITT` (`0x1021`) trailer so corrupted payloads are caught before parsing.

- **Live Telemetry & Offline Cache:** `ble_tel` pushes `TEL|...` packets every `2 s` during active workouts and every `30 s` when idle. If the phone was out of range during a heart-rate check, saved NVS records flush automatically as `HTH|hr|spo2|ts` (`100 ms` apart) upon reconnection and clear once sent.
- **Navigation HUD & Route Streaming:** Incoming `NAV|...` packets render Google Maps turn arrows, street names, and distance-to-turn on the watch with `200 Hz` PWM haptic cues. Completed SPIFFS workout tracks stream to Flutter in small chunks via `ble_track_send` with an end-to-end `CRC-32` check, avoiding large heap allocations.
- **Hybrid BLE-Triggered Wi-Fi HTTPS OTA:** Leaving Wi-Fi associated all day would drain a `300 mAh` cell quickly, so Wi-Fi stays off during normal wear. To update firmware, the Flutter app sends the binary URL over BLE (`OTA_URL|...`). `watch_ota_task` brings up Wi-Fi STA in Modem Sleep (`20 s` association timeout), verifies TLS against `esp_crt_bundle`, streams the image into the inactive `3 MB` slot (`ota_0` or `ota_1`), reports `OTA_STAT|R|<pct>` progress over BLE, and reboots into the new partition.

---

## Power Management and Fault Recovery

### Deep Sleep and Pocket-Bump Filter
Holding the power key (`GPIO 1`) for `1.5 s` opens a shutdown confirmation prompt. Before calling `esp_deep_sleep_start()`, `ui_sleep` stops GNSS, puts MAX30102 and BMI270 into standby/suspend, turns off the ST7789 panel, latches `GPIO 12` (vibrator) low via `gpio_hold_en()` so the motor cannot buzz during sleep, and enables **`EXT1` wakeup on `GPIO 1` only** (touch wakeup is left off in deep sleep to avoid false triggers against clothing). When `EXT1` wakes the chip, `app_main()` checks that `GPIO 1` stays held low for **`75 x 20 ms = 1.5 s`** before initializing SPI or the backlight; brief accidental bumps return straight to deep sleep.

### Screen Timeout and Double-Tap Wake
While the watch is awake with its backlight timed out, `custom_touch_read_cb()` intercepts touch events so stray taps do not click hidden widgets, waking the screen on either a **`100-500 ms` double-tap** (when Quick Wake is enabled) or a short button press (`50-1500 ms`, `500 ms` debounce).

### Reactive 9-Clock I2C Recovery & UI Watchdog
If a voltage dip leaves an `I2C1` slave holding `SDA` low mid-byte, `hardware_i2c_sensor_i2c_recover_stuck_bus()` uninstalls the I2C driver, reconfigures `GPIO 19` (`SDA`) and `GPIO 8` (`SCL`) as open-drain outputs, bit-bangs up to `9` clock pulses on `SCL` to clear the stuck shift register, and re-initializes the bus (throttled by a `30 s` cooldown so an unplugged sensor does not spam recovery). Separately, a `10 s` periodic `esp_timer` (`ui_guard`) checks the Core 1 render timestamp and triggers `esp_restart()` if LVGL ever stalls for more than `30 s`.

---

## Hardware Pinout

<details>
<summary><b>Expand ESP32-S3 GPIO Pinout Table (from <code>components/drivers/board_config.h</code>)</b></summary>

| Peripheral | Signal | ESP32-S3 GPIO | Bus / Configuration |
| :--- | :--- | :--- | :--- |
| **ST7789 TFT (`240x284`)** | `SCLK` / `MOSI` | `GPIO 40` / `GPIO 39` | `SPI2_HOST` (`40 MHz` GDMA) |
| | `RST` / `DC` / `CS` | `GPIO 38` / `42` / `41` | Panel control lines |
| | `BLK` | `GPIO 2` | `LEDC_CHANNEL_0` PWM (`5 kHz`, `8-bit`, `RC_FAST_CLK`) |
| **CST816S Touch (`0x15`)** | `SDA` / `SCL` | `GPIO 48` / `GPIO 47` | `I2C_NUM_0` (`400 kHz`, internal pull-up) |
| | `INT` / `RST` | `GPIO 14` / `GPIO 21` | Active-Low touch IRQ / Reset |
| **Shared Sensor Bus** | `SDA` / `SCL` | `GPIO 19` / `GPIO 8` | `I2C_NUM_1` (`400 kHz`: `BMI270`, `MAX30102`, `MAX17048G`) |
| | `IMU_INT` / `HR_INT` / `BAT_ALRT` | `GPIO 20` / `13` / `11` | Sensor interrupt & low-battery alert lines |
| **GT-U8 GNSS** | `UART_TX` / `UART_RX` | `GPIO 5` / `GPIO 6` | `UART_NUM_1` (`9600 bps`, TX -> GPS RX, RX <- GPS TX) |
| | `PPS` | `GPIO 4` | Pulse-Per-Second input |
| **Haptics & Key** | `VIB` | `GPIO 12` | `LEDC_CHANNEL_1` PWM (`200 Hz`, held LOW in deep sleep) |
| | `PWR_KEY` | `GPIO 1` | Active-Low Power / Wakeup Button (`EXT1`) |

</details>

---

## Getting Started

### Prerequisites
- **Hardware:** ESP32-S3 module with **16 MB Flash and 2 MB Quad PSRAM** (`ESP32-S3-WROOM-1-N16R2` or custom PCB) and `32.768 kHz` external crystal.
- **Firmware Toolchain:** [ESP-IDF v5.2.2](https://docs.espressif.com/projects/esp-idf/en/v5.2.2/esp32s3/get-started/index.html) (`lvgl/lvgl 8.4.0` and `espressif/esp_lvgl_port 2.7.2` versions are locked in `dependencies.lock`).
- **Mobile Toolchain:** Flutter SDK `3.x`.

### 1. Build and Flash Firmware
```bash
git clone https://github.com/HuynhTran112/esp32-smartwatch.git
cd esp32-smartwatch

idf.py set-target esp32s3
idf.py build
idf.py -p COM3 flash monitor   # Replace COM3 with your serial port (e.g. /dev/ttyACM0)
```

### 2. Extract and Run the Companion Flutter App
```bash
tar -xf app.rar                # Built-in bsdtar on Windows 10/11, macOS, and Linux (or 7-Zip / WinRAR)
cd app
flutter pub get
flutter run
```

---

## Project Structure

```text
esp32-smartwatch/
├── CMakeLists.txt              # Top-level ESP-IDF project definition
├── partitions_custom.csv       # 16 MB Flash layout (NVS, dual 3 MB OTA slots, 4 MB SPIFFS)
├── sdkconfig                   # ESP32-S3 240 MHz, 16 MB Flash, 2 MB Quad PSRAM, Bluedroid config
├── dependencies.lock           # Locked ESP-IDF v5.2.2 & LVGL v8.4.0 component versions
├── FLOWCHARTS.md               # Subsystem algorithm flowcharts (IMU, PPG, SpO2, GNSS)
├── main/
│   ├── app_main.c              # EXT1 1.5 s wakeup filter, SPI2 LCD, PSRAM LVGL init, UI watchdog
│   └── Kconfig.projbuild       # Custom menuconfig options (BLE passkey, OTA URL, heap monitor)
├── components/
│   ├── assets/                 # Flash .rodata icons and custom LVGL fonts (12 px - 48 px)
│   ├── bluetooth/              # Bluedroid GATT Server, MITM pairing, CRC-16/32 framing, Maps HUD
│   ├── drivers/                # board_config.h GPIO map and 200 Hz LEDC vibration motor driver
│   ├── network/                # Spinlock-guarded Wi-Fi STA state machine & HTTPS OTA service
│   ├── sensors/                # Single-owner I2C1 task, 9-clock recovery, BMI270, MAX30102, MAX17048G, GT-U8
│   ├── services/               # NVS settings/offline health cache & SPIFFS workout route logger
│   └── ui/                     # LVGL screens, edge-swipe navigation, double-tap wake, deferred sleep
└── app.rar                     # Flutter companion mobile app source archive
```

---

## Author

- **Trần Huỳnh** — Bachelor of Engineering in Computer Engineering Technology, Ho Chi Minh City University of Technology and Education (HCMUTE)
- **Email:** [huynhtran30112004@gmail.com](mailto:huynhtran30112004@gmail.com)
- **GitHub:** [github.com/HuynhTran112](https://github.com/HuynhTran112)
