# ESP32-S3 Smartwatch (FreeRTOS + LVGL + BLE Companion App)

Touchscreen wearable built on a custom 2-layer **ESP32-S3** PCB (`16 MB` Flash, `2 MB` Quad PSRAM) running dual-core FreeRTOS (`ESP-IDF v5.2.2`) and `LVGL 8.4`, paired with a **Flutter** mobile app over BLE (`Bluedroid` GATT Server).

The watch tracks steps, heart rate, and SpO2 on-device, logs outdoor walking and cycling routes to SPIFFS via an on-board GNSS module, mirrors turn-by-turn Google Maps navigation from the phone, and downloads dual-bank firmware updates over on-demand Wi-Fi HTTPS.

## Hardware & Demo

| Front UI & 3D-Printed Case | Enclosure Profile |
| :---: | :---: |
| <img src="img/hinh2.jpg" alt="Smartwatch Front UI" width="420"> | <img src="img/hinh1.jpg" alt="Smartwatch Side Profile" width="420"> |

| Custom PCB — Top Layer | Custom PCB — Bottom Layer |
| :---: | :---: |
| <img src="img/mat_truoc.jpg" alt="PCB Top Layer" width="420"> | <img src="img/mat_sau.jpg" alt="PCB Bottom Layer" width="420"> |

<p align="center">
  <a href="https://youtu.be/B9uUKMm424g" target="_blank" rel="noopener noreferrer">
    <img src="https://img.youtube.com/vi/B9uUKMm424g/hqdefault.jpg" width="68%" alt="ESP32-S3 Smartwatch Demo Video">
  </a>
  <br>
  <a href="https://youtu.be/B9uUKMm424g">Watch hardware demo on YouTube</a>
</p>

## Bus Topology & Dual-Core Split

Putting capacitive touch on the same I2C bus as optical FIFO reads causes noticeable UI stutter whenever a sensor transaction retries or stalls. To avoid contention, the board separates high-rate UI traffic from background sensors across four physical buses, and pins tasks across the two Xtensa LX7 cores (`240 MHz`):

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/arch_hardware_dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="img/arch_hardware_light.svg">
    <img alt="ESP32-S3 Smartwatch Hardware and Bus Topology" src="img/arch_hardware_light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/arch_rtos_dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="img/arch_rtos_light.svg">
    <img alt="Dual-Core FreeRTOS SMP and IPC Architecture" src="img/arch_rtos_light.svg" width="100%">
  </picture>
</p>

- **Core 1 (`APP_CPU`)** runs LVGL (`Priority 6`) with dedicated access to `SPI2` (`40 MHz` GDMA) for the `240x284` ST7789 display and `I2C0` (`400 kHz`) for the CST816S touch controller. TLS handshakes during OTA or SPIFFS sector erases on Core 0 do not block frame rendering.
- **Core 0 (`PRO_CPU`)** owns the shared sensor bus `I2C1` (`hw_sens_task`), UART1 GNSS parsing (`gps_task`), Bluedroid BLE, and Wi-Fi HTTPS OTA. UI screens never query `I2C1` directly; they read mutex-guarded snapshots published by `hw_sens_task`.
- **RTC without an external IC:** An external `32.768 kHz` crystal feeds the ESP32-S3 RTC domain (`CONFIG_RTC_CLK_SRC_EXT_CRYS=y`) to keep time across deep sleep.

## Memory & Flash Layout

| Partition | Size | Usage (`partitions_custom.csv`) |
| :--- | :--- | :--- |
| `nvs` | `256 KB` | Settings, saved Wi-Fi credentials, activity index, offline HR/SpO2 cache |
| `otadata` + `phy_init` | `12 KB` | Active OTA slot selector & RF calibration |
| `ota_0` / `ota_1` | `2 x 3 MB` | Dual-bank application slots for rollback-safe HTTPS OTA |
| `storage` (SPIFFS) | `4 MB` | Recorded GNSS route logs (`/spiffs/current.tmp` and saved workouts) |

Static assets (`12 px`–`48 px` C fonts, icons, and the `8 KB` BMI270 microcode image) stay in Flash `.rodata` (DROM). Internal SRAM holds RTOS stacks, ISRs, and a reserved `32 KB` DMA pool (`CONFIG_SPIRAM_MALLOC_RESERVE_INTERNAL=32768`). The `2 MB` Quad PSRAM (`80 MHz`) holds Bluedroid dynamic buffers, in-memory GPS track points, and adaptive LVGL draw buffers (`watch_lvgl_port_init()` allocates `2 x 48`-line partial buffers in PSRAM when headroom allows, falling back to a single `1/10`-screen SRAM buffer if PSRAM is tight).

## Firmware Subsystems

Driver flowcharts are in [FLOWCHARTS.md](FLOWCHARTS.md).

- **Step Counter (`BMI270`):** Loads the `8 KB` Bosch ASIC config in `64-byte` I2C bursts at boot and samples `+-4g` acceleration at `20 Hz`. Orientation-independent 3D magnitude (`sqrt(ax^2 + ay^2 + az^2)`) is low-pass filtered to strip `1g` gravity, then passed through a two-level hysteresis detector with a `2`-step cadence warmup and walking/running classification (`>= 145 SPM`). Step error is ~`5%` against manual counts.
- **Heart Rate & SpO2 (`MAX30102`):** Polls the `32`-sample `18-bit` FIFO at `50 Hz` with automatic LED current gain control to keep the IR baseline within range across different strap fits. BPM is computed from the median inter-peak interval of a `4 s` bandpass-filtered window; SpO2 uses the Red/IR AC-to-DC ratio `R` fitted to a quadratic calibration curve. SpO2 updates are suppressed when the IMU detects running, and the sensor powers down (`0x00`) whenever the user leaves the Health screen (~`5%` resting error vs. a fingertip oximeter).
- **GNSS Route Logger (`GT-U8`):** Custom empty-field-safe NMEA parser (`$GNRMC`, `$GNGGA`, `$GNGSV`) gated on `>= 4` satellites and `HDOP <= 5.0`. Locks coordinates below `1.5 km/h` to stop stationary drift, filters urban multipath jumps via speed and turn-angle bounds, and flushes tracks to SPIFFS (~`1%` distance error under open sky, ~`5%` under multipath noise).
- **BLE Protocol & On-Demand Wi-Fi OTA:** Bluedroid GATT Server with LE Secure Connections MITM passkey (`123456`), `MTU 512`, and `CRC-16-CCITT` (`*XXXX`) frame checks. Streams live telemetry (`2 s` in workout / `30 s` idle), flushes offline NVS health records on reconnect, mirrors Google Maps directions (`NAV|...`), and streams SPIFFS route files in chunks (`CRC-32` verified). Wi-Fi stays off during normal use and only starts when Flutter sends an HTTPS firmware URL over BLE (`OTA_URL|...`).
- **Power & Fault Recovery:** Holding `GPIO 1` for `1.5 s` triggers a deferred shutdown task (`ui_sleep`) that suspends sensors, turns off the LCD, latches the vibrator pin low (`gpio_hold_en`), and enters deep sleep with `EXT1` wakeup on `GPIO 1` only. On wakeup, `app_main()` requires a continuous `1.5 s` button hold before powering the display to ignore accidental pocket presses. At runtime, a `100–500 ms` capacitive double-tap wakes the backlight, a `9`-clock `SCL` bit-bang routine (`30 s` cooldown) clears stuck `I2C1` slaves, and a `10 s / 30 s` heartbeat timer restarts the MCU if LVGL stalls.

## Pinout

<details>
<summary>ESP32-S3 GPIO Map (<code>components/drivers/board_config.h</code>)</summary>

| Peripheral | Signals | ESP32-S3 GPIOs | Notes |
| :--- | :--- | :--- | :--- |
| **ST7789 LCD** | `SCLK, MOSI, RST, DC, CS, BLK` | `40, 39, 38, 42, 41, 2` | `SPI2` `40 MHz` GDMA; `GPIO 2` = `5 kHz` LEDC PWM |
| **CST816S Touch** | `SDA, SCL, INT, RST` | `48, 47, 14, 21` | Dedicated `I2C0` @ `400 kHz` (`0x15`) |
| **Sensor Bus** | `SDA, SCL, IMU_INT, HR_INT, BAT_ALRT` | `19, 8, 20, 13, 11` | Shared `I2C1` @ `400 kHz` (`0x68`, `0x57`, `0x36`) |
| **GT-U8 GNSS** | `TX, RX, PPS` | `5, 6, 4` | `UART1` @ `9600 bps` (`TX 5 -> GPS RX`, `RX 6 <- GPS TX`) |
| **Haptics & Key** | `VIB, PWR_KEY` | `12, 1` | `GPIO 12` = `200 Hz` LEDC; `GPIO 1` = Active-Low / `EXT1` |

</details>

## Build & Flash

Requires **ESP-IDF v5.2.2** (`N16R2` target: `16 MB` Flash + `2 MB` Quad PSRAM) and **Flutter 3.x**.

```bash
# 1. Firmware
idf.py set-target esp32s3
idf.py build
idf.py -p COM3 flash monitor

# 2. Companion App
tar -xf app.rar
cd app && flutter pub get && flutter run
```

## Repository Layout

```text
├── main/app_main.c             # EXT1 1.5 s wake filter, SPI2 LCD, PSRAM LVGL init, UI watchdog
├── partitions_custom.csv       # 16 MB partition table (NVS, dual 3 MB OTA, 4 MB SPIFFS)
├── components/
│   ├── assets/                 # Flash .rodata icons and custom LVGL fonts (12 px - 48 px)
│   ├── bluetooth/              # Bluedroid GATT Server, MITM passkey, CRC framing, Maps HUD
│   ├── drivers/                # board_config.h pin map & 200 Hz PWM vibration driver
│   ├── network/                # Spinlock-guarded Wi-Fi STA & HTTPS OTA service
│   ├── sensors/                # Single-owner I2C1 task, 9-clock recovery, BMI270, MAX30102, MAX17048G, GT-U8
│   ├── services/               # NVS config/offline health cache & SPIFFS track logger
│   └── ui/                     # LVGL screens, edge-swipe back gesture, double-tap wake, sleep task
├── FLOWCHARTS.md               # Sensor & GNSS algorithm flowcharts
└── app.rar                     # Flutter companion app source archive
```
