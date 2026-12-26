# ESP32-S3 Healthcare Smartwatch with GPS Tracking

[![ESP-IDF](https://img.shields.io/badge/ESP--IDF-v5.2.2-blue.svg)](https://docs.espressif.com/projects/esp-idf/en/v5.2.2/esp32s3/index.html)
[![RTOS](https://img.shields.io/badge/RTOS-FreeRTOS%20SMP-orange.svg)](#dual-core-freertos-architecture)
[![LVGL](https://img.shields.io/badge/LVGL-v8.4.0-green.svg)](https://docs.lvgl.io/8.4/)
[![BLE](https://img.shields.io/badge/BLE-Bluedroid%20GATT-purple.svg)](#ble-protocol-and-hybrid-wi-fi-ota)
[![Flutter](https://img.shields.io/badge/Companion%20App-Flutter%203.x-02569B.svg)](#getting-started)

Touchscreen wearable built around an **ESP32-S3 (16 MB Flash, 2 MB Quad PSRAM)** running **dual-core FreeRTOS** and **LVGL 8.4**, paired with a **Flutter** Android/iOS companion app over **Bluetooth Low Energy (Bluedroid GATT Server)**. The watch measures heart rate, SpO2, and step count on-device, logs outdoor walking and cycling routes with an on-board GNSS receiver to SPIFFS, mirrors Google Maps turn-by-turn directions from the phone, and downloads dual-bank firmware updates over on-demand Wi-Fi HTTPS.

---

## Table of Contents

- [Demo and Hardware Prototype](#demo-and-hardware-prototype)
- [Hardware and Bus Architecture](#hardware-and-bus-architecture)
- [Dual-Core FreeRTOS Architecture](#dual-core-freertos-architecture)
- [Flash Partitioning and Memory Layout](#flash-partitioning-and-memory-layout)
- [Sensor Algorithms and Validation](#sensor-algorithms-and-validation)
- [BLE Protocol and Hybrid Wi-Fi OTA](#ble-protocol-and-hybrid-wi-fi-ota)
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
  <em>Watch full hardware demonstration on YouTube: <a href="https://youtu.be/B9uUKMm424g" target="_blank" rel="noopener noreferrer">https://youtu.be/B9uUKMm424g</a></em>
</p>

---

## Hardware and Bus Architecture

Peripherals are split across four physical buses so high-rate display transfers and sensor FIFO reads do not block capacitive touch input:

- **SPI2 (`40 MHz`, GDMA):** Drives the `1.83"` ST7789 IPS panel (`240 x 284`, RGB565) with hardware DMA transfers (`queue depth = 10`).
- **I2C Port 0 (`400 kHz`, Dedicated UI Bus):** Connects exclusively to the CST816S touch controller (`0x15`) so touch polling on Core 1 never waits behind multi-byte sensor transactions.
- **I2C Port 1 (`400 kHz`, Shared Sensor Bus):** Connects the BMI270 6-axis IMU (`0x68`), MAX30102 optical PPG sensor (`0x57`), and MAX17048G battery fuel gauge (`0x36`), serialized by a single owner task on Core 0.
- **UART1 (`9600 bps`, `4 KB` RX Ring Buffer):** Streams raw NMEA 0183 sentences from the GT-U8 GNSS module.
- **RTC Timekeeping:** Uses an external `32.768 kHz` crystal wired directly to the ESP32-S3 RTC domain (`CONFIG_RTC_CLK_SRC_EXT_CRYS=y`), keeping wall-clock time across deep-sleep cycles without an external I2C RTC chip.

```mermaid
flowchart LR
    subgraph MCU["ESP32-S3 (Dual-Core Xtensa LX7 @ 240 MHz)"]
        C1["Core 1 (APP_CPU)<br/>LVGL UI & Touch"]
        C0["Core 0 (PRO_CPU)<br/>Sensors, GNSS, BLE, Wi-Fi OTA"]
        MEM["16 MB Flash + 2 MB Quad PSRAM (80 MHz)<br/>32.768 kHz External RTC Crystal"]
    end

    subgraph UI_BUS["Display, Touch & Haptics"]
        LCD["ST7789 1.83-inch TFT<br/>240x284 RGB565"]
        BLK["LCD Backlight<br/>LEDC PWM 5 kHz (GPIO 2)"]
        TP["CST816S Touch<br/>Addr 0x15 (INT GPIO 14)"]
        VIB["Coin Vibration Motor<br/>LEDC PWM 200 Hz (GPIO 12)"]
        BTN["Power Button<br/>Active-Low / EXT1 Wake (GPIO 1)"]
    end

    subgraph SENS_BUS["Shared I2C1 Sensor Bus & GNSS"]
        IMU["BMI270 6-Axis IMU<br/>Addr 0x68"]
        PPG["MAX30102 HR / SpO2<br/>Addr 0x57"]
        BAT["MAX17048G Fuel Gauge<br/>Addr 0x36 + 3.7V 300 mAh Li-Po"]
        GPS["GT-U8 GNSS Module<br/>NMEA 0183 + PPS (GPIO 4)"]
    end

    subgraph RADIO["2.4 GHz Radio"]
        APP["Flutter Mobile App<br/>Telemetry, Maps HUD, OTA Trigger"]
        HTTPS["HTTPS Firmware Server<br/>Dual-Bank Binary"]
    end

    C1 -->|"SPI2 @ 40 MHz (GDMA)"| LCD
    C1 -->|"LEDC Ch0"| BLK
    C1 <-->|"I2C0 @ 400 kHz"| TP
    C0 -->|"LEDC Ch1"| VIB
    BTN -->|"GPIO 1"| C0

    C0 <-->|"I2C1 @ 400 kHz"| IMU
    C0 <-->|"I2C1 @ 400 kHz"| PPG
    C0 <-->|"I2C1 @ 400 kHz"| BAT
    GPS -->|"UART1 @ 9600 bps"| C0

    C0 <-->|"BLE GATT (Bluedroid)"| APP
    HTTPS -->|"On-Demand Wi-Fi STA"| C0
```

---

## Dual-Core FreeRTOS Architecture

The firmware pins real-time UI rendering to **Core 1** and isolates all blocking I/O, sensor DSP, filesystem writes, and wireless stacks on **Core 0**:

```mermaid
flowchart TB
    subgraph CORE0["Core 0 (PRO_CPU) — Peripherals, DSP & Connectivity"]
        HWT["hw_sens_task (Prio 2, 4 KB)<br/>Centralized I2C1 Polling & Bus Recovery<br/>IMU: 50 ms | PPG: 100 ms | Battery: 5 s | Key: 50 ms"]
        GPST["gps_task (Prio 3, 6 KB) & gps_ctrl (Prio 2, 3 KB)<br/>UART1 NMEA Parser, Static-Drift Lock, SPIFFS Track Log"]
        BLET["Bluedroid Stack + ble_control (Prio 2, 4 KB)<br/>ble_tel (Prio 1, 4 KB) & ble_track_send (Prio 1, 4 KB)"]
        OTAT["watch_ota_task (Prio 3, 8 KB)<br/>On-Demand Wi-Fi STA & esp_https_ota Dual-Bank Writer"]
    end

    subgraph IPC["Thread-Safe Cross-Core Synchronization"]
        MUT["FreeRTOS Mutexes & Spinlocks (portMUX_TYPE)<br/>Sensor Snapshots, GPS Metrics, Wi-Fi State, SPIFFS"]
        QUE["FreeRTOS Queues<br/>Haptic Pulses, GPS Control, BLE Track Stream"]
        LVLOCK["lvgl_port_lock()<br/>Guarded Popup, Navigation & Shutdown UI Updates"]
    end

    subgraph CORE1["Core 1 (APP_CPU) — Graphics, Gestures & Power State"]
        LVT["LVGL Render Task (Prio 6, 8 KB)<br/>8 ms Tick | 2x 48-Line PSRAM Partial Buffers<br/>CST816S Gestures & Double-Tap Wake"]
        SLPT["ui_sleep (Prio 5, 4 KB)<br/>Deferred Sensor Shutdown & EXT1 Deep-Sleep Entry"]
        WDT["ui_guard esp_timer (10 s Period)<br/>Triggers esp_restart() on >30 s UI Heartbeat Stall"]
    end

    HWT --> MUT
    GPST --> MUT
    BLET <--> MUT
    BLET --> QUE
    HWT --> LVLOCK
    BLET --> LVLOCK
    OTAT --> BLET

    MUT --> LVT
    QUE --> GPST
    LVLOCK --> LVT
    LVT --> SLPT
    WDT -.->|"Monitors Heartbeat"| LVT
```

### Why Tasks Are Split This Way
1. **Jitter-Free Touch and Scrolling on Core 1:** The LVGL task runs at Priority `6` on Core 1 with dedicated `SPI2` GDMA and `I2C0` touch access. Heavy Wi-Fi TLS handshakes, SPIFFS flash sector erases, or `I2C1` retries on Core 0 never stall frame rendering.
2. **Single-Owner `I2C1` Serialization (`hw_sens_task`):** Rather than letting UI screens query sensors directly across cores, `hw_sens_task` owns `I2C_NUM_1` on Core 0 and publishes latest readings into mutex-guarded snapshots (`hardware_i2c_sensor_get_*`). This prevents multi-master bus collisions and priority inversion.
3. **Deferred Sleep Execution (`ui_sleep`):** Confirming shutdown inside an LVGL button callback signals `ui_sleep` instead of halting hardware in-place, letting LVGL release its mutex cleanly before sensors and the ST7789 panel power down.

---

## Flash Partitioning and Memory Layout

### Custom 16 MB Flash Partition Table (`partitions_custom.csv`)

| Partition | Type / SubType | Size | Purpose |
| :--- | :--- | :--- | :--- |
| `nvs` | `data / nvs` | `256 KB` (`0x40000`) | User settings, saved Wi-Fi credentials, activity index, offline health records |
| `otadata` | `data / ota` | `8 KB` (`0x2000`) | Active dual-bank boot slot selector |
| `phy_init` | `data / phy` | `4 KB` (`0x1000`) | RF calibration data |
| `ota_0` | `app / ota_0` | `3 MB` (`0x300000`) | Primary firmware slot |
| `ota_1` | `app / ota_1` | `3 MB` (`0x300000`) | Secondary firmware slot for fail-safe rollback |
| `storage` | `data / spiffs` | `4 MB` (`0x400000`) | GNSS workout route logs (`/spiffs/current.tmp` and saved sessions) |

### Flash `.rodata` vs Internal SRAM vs 2 MB Quad PSRAM
- **Flash `.rodata` (DROM XIP):** Stores `const` pre-compiled LVGL bitmap icons, custom C font glyphs (`font_12.c` through `font_48.c`), and the `8 KB` Bosch BMI270 microcode array (`bmi270_config_file`) without consuming RAM.
- **Internal SRAM:** Holds all FreeRTOS task stacks, ISR handlers, `portMUX_TYPE` critical-section state, small allocations (`<= 32 B`), and a mandatory `32 KB` internal DMA reserve (`CONFIG_SPIRAM_MALLOC_RESERVE_INTERNAL=32768`) so SPI and wireless DMA descriptors never starve.
- **2 MB Quad PSRAM (`80 MHz`, `MALLOC_CAP_SPIRAM`):** Holds dynamic Bluedroid allocations (`CONFIG_BT_ALLOCATION_FROM_SPIRAM_FIRST=y`), in-memory GNSS track points, and the **adaptive LVGL display buffers**:
  - At boot, `watch_lvgl_port_init()` inspects free PSRAM. When sufficient headroom is available (`>= 111.6 KB`), it allocates **double 48-line partial buffers (`2 x 23,040 B`)** in PSRAM and lowers the LVGL refresh period to `8 ms`.
  - If PSRAM is low, it degrades cleanly to a single `48`-line PSRAM buffer (`12 ms` period) or a `1/10`-screen single buffer (`13,632 B`) in internal SRAM (`16 ms` period).

---

## Sensor Algorithms and Validation

Detailed Draw.io subsystem flowcharts are documented in [FLOWCHARTS.md](FLOWCHARTS.md).

| Subsystem | Hardware & Sampling | On-Device Processing Pipeline | Field Validation |
| :--- | :--- | :--- | :--- |
| **Step & Cadence Counter** | `BMI270` (`I2C1 @ 400 kHz`), `+-4g` (`4096 LSB/g`), polled every `50 ms` (`20 Hz`) | Uploads `8 KB` Bosch ASIC microcode in `64 B` chunks at boot; computes 3D Signal Vector Magnitude ($\sqrt{a_x^2 + a_y^2 + a_z^2}$), removes `1g` static gravity via IIR low-pass ($\alpha = 0.08$), applies dual-threshold hysteresis (`0.28g` arm / `0.15g` release, `300-1500 ms` cadence window, `2`-step warmup), and classifies walking vs running (`>= 145 SPM`). | **~5% step error** against manual step counts |
| **Heart Rate & SpO2** | `MAX30102` (`I2C1 @ 400 kHz`), `50 Hz` sample rate, `18-bit` ADC, `32`-sample FIFO polled every `100 ms` | Runs automatic LED current gain control (`0x20-0xE0` in `1.6 mA` steps to keep IR DC between `45k` and `180k` counts), IIR bandpass filtering, peak detection with median beat-interval estimation, and Beer-Lambert ratio-of-ratios $R$ for SpO2. Suppresses SpO2 output during running motion (`WATCH_MOTION_RUNNING`) and enters hardware shutdown (`0x00`) when leaving the Health screen. | **~5% HR / SpO2 error** at rest compared with a fingertip pulse oximeter |
| **Outdoor GNSS Tracker** | `GT-U8` (`UART1 @ 9600 bps`, `4 KB` RX ring buffer) | Custom empty-field-safe NMEA parser (`$GNRMC`, `$GNGGA`, `$GNGSV`); requires `>= 4` satellites and `HDOP <= 5.0`, applies `< 1.5 km/h` stationary drift lock (`3` moving / `5` stationary confirmation fixes), rejects urban multipath spikes via turn-angle and segment-speed bounds (`25 m/s` cap), smooths weak fixes with EMA ($\alpha = 0.15$), and flushes tracks to SPIFFS while keeping a `128 KB` filesystem safety reserve. | **~1% distance error** under open sky; **~5% error** under multipath noise |
| **Battery Fuel Gauge** | `MAX17048G` (`I2C1 @ 400 kHz`), polled every `5 s` | Reads cell voltage (`78.125 uV/LSB`) and ModelGauge state-of-charge (`SOC%`) for status-bar rendering, BLE telemetry, and low-battery shutdown protection. | Direct hardware ModelGauge SOC readout |

---

## BLE Protocol and Hybrid Wi-Fi OTA

The watch runs a custom **ESP-IDF Bluedroid GATT Server** (`Service UUID: 12345678-1234-1234-1234-123456789abc`, `Characteristic UUID: abcd1234-ab12-cd34-ef56-123456789abc`) secured with **LE Secure Connections MITM pairing (static passkey `123456`)** and payloads up to `512 B`:

- **Adaptive Live Telemetry (`TEL|...`):** Streams step count, GNSS distance, speed, battery SOC, HR, SpO2, active sport mode, fix status, coordinates, satellite count, HDOP, and average $C/N_0$ every **`2 s` during active workouts** and every **`30 s` while idle**.
- **Offline Health Cache Sync (`HTH|...`):** Measurements saved to NVS while disconnected are flushed automatically (`100 ms` pacing per record) as soon as BLE reconnects, then cleared from NVS upon acknowledgment.
- **Google Maps Turn-by-Turn Mirroring (`NAV|...`) & Notifications:** Mirrors maneuver direction, distance-to-turn, street names, and smartphone app notifications onto the watch screen with configurable `200 Hz` PWM haptic alerts.
- **Chunked SPIFFS Route Sync:** Streams recorded workout tracks from `/spiffs` to the Flutter app via a dedicated worker task (`ble_track_send`) without allocating full route files on the heap.
- **Power-Aware Wi-Fi HTTPS OTA (`OTA_URL|...` -> `OTA_STAT|...`):**
  1. Wi-Fi stays powered off during normal daily wear.
  2. The Flutter app pushes the firmware HTTPS URL over BLE.
  3. `watch_ota_task` starts Wi-Fi STA in Modem Sleep (`20 s` association/DHCP timeout), validates TLS via `esp_crt_bundle`, streams the binary into the inactive `3 MB` OTA slot (`ota_0` or `ota_1`), reports live progress percentages (`OTA_STAT|R|<pct>`) back over BLE, and reboots into the updated partition.

---

## Power Management and Fault Recovery

- **Deep Sleep and Two-Stage Pocket-Bump Filter:** Holding the power button (`GPIO 1`) for `1.5 s` opens a shutdown confirmation dialog. Before calling `esp_deep_sleep_start()`, the firmware stops GNSS, puts MAX30102 and BMI270 into standby/suspend, turns off the ST7789 panel, latches `GPIO 12` (vibrator) low with `gpio_hold_en()`, and enables **`EXT1` wakeup on `GPIO 1` only** (touch wakeup is disabled in deep sleep to prevent false wakeups). On `EXT1` wakeup, `app_main()` samples `GPIO 1` for **`75 x 20 ms = 1.5 s`** before initializing SPI or the backlight; short accidental presses drop immediately back to deep sleep.
- **Runtime Screen Timeout and Double-Tap Wake:** During active operation, turning off the backlight enters a low-power screen-off state. `custom_touch_read_cb()` suppresses widget clicks while dark and wakes the backlight on either a **`100-500 ms` capacitive double-tap** (when Quick Wake is enabled) or a short power-button press (`50-1500 ms` with `500 ms` debounce).
- **Reactive 9-Clock `I2C1` Stuck-Bus Recovery:** If an I2C slave holds `SDA` low mid-byte after a brownout or transient glitch, `hardware_i2c_sensor_i2c_recover_stuck_bus()` tears down the I2C master driver, switches `SDA` (`GPIO 19`) and `SCL` (`GPIO 8`) to open-drain GPIO, bit-bangs up to `9` clock pulses on `SCL` to flush the stuck shift register, and re-initializes `I2C_NUM_1` (throttled by a `30 s` cooldown).
- **LVGL Heartbeat Watchdog (`ui_guard`):** A periodic `10 s` `esp_timer` checks the timestamp of the last Core 1 UI frame update and invokes `esp_restart()` if the GUI thread stalls for more than `30 s`.

---

## Hardware Pinout

<details>
<summary><b>Expand ESP32-S3 GPIO Pinout Table (from <code>components/drivers/board_config.h</code>)</b></summary>

| Peripheral | Signal | ESP32-S3 GPIO | Bus / Configuration |
| :--- | :--- | :--- | :--- |
| **ST7789 TFT (`240x284`)** | `SCLK` | `GPIO 40` | `SPI2_HOST` Clock (`40 MHz`) |
| | `MOSI` | `GPIO 39` | `SPI2_HOST` Master Out Slave In |
| | `RST` | `GPIO 38` | Hardware Reset |
| | `DC` | `GPIO 42` | Data / Command Select |
| | `CS` | `GPIO 41` | Chip Select |
| | `BLK` | `GPIO 2` | `LEDC_CHANNEL_0` PWM (`5 kHz`, `8-bit`, `RC_FAST_CLK`) |
| **CST816S Touch (`0x15`)** | `SDA` | `GPIO 48` | `I2C_NUM_0` Data (`400 kHz`, internal pull-up) |
| | `SCL` | `GPIO 47` | `I2C_NUM_0` Clock (`400 kHz`, internal pull-up) |
| | `INT` | `GPIO 14` | Touch Interrupt (Active-Low) |
| | `RST` | `GPIO 21` | Touch Reset |
| **Shared Sensor Bus** | `SDA` | `GPIO 19` | `I2C_NUM_1` Data (`400 kHz`: `BMI270`, `MAX30102`, `MAX17048G`) |
| | `SCL` | `GPIO 8` | `I2C_NUM_1` Clock (`400 kHz`) |
| | `IMU_INT` | `GPIO 20` | BMI270 Interrupt Pin |
| | `HR_INT` | `GPIO 13` | MAX30102 Interrupt Pin |
| | `BAT_ALRT` | `GPIO 11` | MAX17048G Low-Battery Alert Pin |
| **GT-U8 GNSS** | `UART_TX` | `GPIO 5` | `UART_NUM_1` TX -> GNSS RX (`9600 bps`) |
| | `UART_RX` | `GPIO 6` | `UART_NUM_1` RX <- GNSS TX (`9600 bps`) |
| | `PPS` | `GPIO 4` | Pulse-Per-Second input |
| **Haptics & Key** | `VIB` | `GPIO 12` | `LEDC_CHANNEL_1` PWM (`200 Hz`, held LOW in deep sleep) |
| | `PWR_KEY` | `GPIO 1` | Active-Low Power / Wakeup Button (`EXT1`) |

</details>

---

## Getting Started

### Prerequisites
- **Hardware:** ESP32-S3 module with **16 MB Flash and 2 MB Quad PSRAM** (`ESP32-S3-WROOM-1-N16R2` or equivalent custom PCB) and `32.768 kHz` external crystal.
- **Firmware Toolchain:** [ESP-IDF v5.2.2](https://docs.espressif.com/projects/esp-idf/en/v5.2.2/esp32s3/get-started/index.html) (managed components `lvgl/lvgl 8.4.0`, `espressif/esp_lvgl_port 2.7.2`, `espressif/esp_lcd_touch_cst816s 1.1.1`, and `jbrilha/esp_lcd_st7789 1.0.2` are locked in `dependencies.lock`).
- **Mobile Toolchain:** Flutter SDK `3.x` (Android device with BLE & Notification Listener permissions recommended for notification/Maps mirroring).

### 1. Build and Flash Firmware
```bash
git clone https://github.com/HuynhTran112/esp32-smartwatch.git
cd esp32-smartwatch

idf.py set-target esp32s3
idf.py build
idf.py -p COM3 flash monitor   # Replace COM3 with your serial port (e.g. /dev/ttyACM0)
```

### 2. Extract and Run the Companion Flutter App
The Flutter companion project is archived in `app.rar` at the repository root:
```bash
tar -xf app.rar                # Built-in bsdtar on Windows 10/11, macOS, and Linux (or use 7-Zip / WinRAR)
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
│   ├── bluetooth/              # Bluedroid GATT Server, MITM pairing, Maps HUD & route chunking
│   ├── drivers/                # board_config.h GPIO map and 200 Hz LEDC vibration motor driver
│   ├── network/                # Spinlock-guarded Wi-Fi STA state machine & HTTPS OTA service
│   ├── sensors/                # Centralized I2C1 task, 9-clock recovery, BMI270, MAX30102, MAX17048G, GT-U8
│   ├── services/               # NVS settings/offline health cache & SPIFFS workout route logger
│   └── ui/                     # LVGL screens, edge-swipe navigation, double-tap wake, deferred sleep
└── app.rar                     # Flutter companion mobile app source archive
```

---

## Author

- **Trần Huỳnh** — Bachelor of Engineering in Computer Engineering Technology, Ho Chi Minh City University of Technology and Education (HCMUTE)
- **Email:** [huynhtran30112004@gmail.com](mailto:huynhtran30112004@gmail.com)
- **GitHub:** [github.com/HuynhTran112](https://github.com/HuynhTran112)
