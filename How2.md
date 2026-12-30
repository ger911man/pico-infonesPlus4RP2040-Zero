# Pico-InfoNES+ on Waveshare RP2040-Zero (`HW_CONFIG=99`) + BlueRetro Wireless NES

Complete hardware wiring and firmware build guide for running **pico-infonesPlus** on a **Waveshare RP2040-Zero** with DVI-to-HDMI video/audio output, microSD storage, and a 2-player wireless **ESP32 BlueRetro** NES adapter.

---

## 1. Complete GPIO Pinout Table

### Video — Adafruit DVI Breakout Board (HDMI)
| RP2040-Zero Pin | Signal | DVI Breakout Pin | Notes |
| :--- | :--- | :--- | :--- |
| **`GP0`** | TMDS Clock `-` | `CK-` | Differential pair |
| **`GP1`** | TMDS Clock `+` | `CK+` | Differential pair |
| **`GP2`** | TMDS Data 0 `-` | `D0-` | Differential pair |
| **`GP3`** | TMDS Data 0 `+` | `D0+` | Differential pair |
| **`GP4`** | TMDS Data 1 `-` | `D1-` | Differential pair |
| **`GP5`** | TMDS Data 1 `+` | `D1+` | Differential pair |
| **`GP6`** | TMDS Data 2 `-` | `D2-` | Differential pair |
| **`GP7`** | TMDS Data 2 `+` | `D2+` | Differential pair |
| **`5V`** | HDMI 5V Power | `5V` | Required for active HDMI displays/adapters |
| **`GND`** | Ground | `GND` | Direct ground return |

---

### Storage — MicroSD Card Module (`spi1`)
| RP2040-Zero Pin | Signal | MicroSD Pin | Notes |
| :--- | :--- | :--- | :--- |
| **`GP8`** | `SPI1_RX` | `MISO` (`DO`) | |
| **`GP9`** | `SPI1_CSn` | `CS` | Chip Select |
| **`GP10`** | `SPI1_SCK` | `SCK` (`CLK`) | |
| **`GP11`** | `SPI1_TX` | `MOSI` (`DI`) | |
| **`3V3`** | 3.3 V Power | `VCC` | Use 3.3 V logic only |
| **`GND`** | Ground | `GND` | |

---

### Controllers — ESP32-WROOM-32 Running `BlueRetro_hw1_nes.bin`
Matches the official [BlueRetro FC / NES Core Pinout](https://github.com).

#### Player 1 (`NES_PIO = pio0`)
| RP2040-Zero Pin | Signal | ESP32-WROOM-32 GPIO | BlueRetro Signal |
| :--- | :--- | :--- | :--- |
| **`GP12`** | `NES_CLK` | **`GPIO 5`** | `P1_CUP` (Player 1 Clock) |
| **`GP13`** | `NES_LAT` | **`GPIO 32`** | `OUT0` (Shared Latch) |
| **`GP14`** | `NES_DATA` | **`GPIO 19`** | `P1_D0` (Player 1 Data) |

#### Player 2 (`NES_PIO_1 = pio1`)
| RP2040-Zero Pin | Signal | ESP32-WROOM-32 GPIO | BlueRetro Signal |
| :--- | :--- | :--- | :--- |
| **`GP15`** | `NES_CLK_1` | **`GPIO 18`** | `P2_CUP` (Player 2 Clock) |
| **`GP26`** | `NES_LAT_1` | **`GPIO 32`** | `OUT0` (Shared Latch with `GP13`) |
| **`GP27`** | `NES_DATA_1` | **`GPIO 22`** | `P2_D0` (Player 2 Data) |

#### Shared Power & Ground
| RP2040-Zero Pin | ESP32-WROOM-32 Pin | Notes |
| :--- | :--- | :--- |
| **`5V`** (or `3V3`) | **`VIN` / `5V`** (or `3V3`) | Power ESP32 from 5 V USB rail |
| **`GND`** | **`GND`** | **Mandatory** common signal ground |

---

## 2. Firmware Configuration Summary (`HW_CONFIG=99`)

1. **`pico_shared/BoardConfigs.cmake` (`HW_CONFIG EQUAL 99`)**:
    - `DVICONFIG = "dviConfig_RP2040Zero"` (`GP0..GP7`, `252 MHz` system clock, `VREG_VOLTAGE_1_30`)
    - `SD_SPI = "spi1"` (`MISO=8`, `CS=9`, `SCK=10`, `MOSI=11`)
    - Player 1 NES: `NES_CLK=12`, `NES_LAT=13`, `NES_DATA=14`, `NES_PIO="pio0"` (uses the 1 free state machine alongside PicoDVI on `pio0`, avoiding `SDCARD_PIO=pio1` contention)
    - Player 2 NES: `NES_CLK_1=15`, `NES_LAT_1=26`, `NES_DATA_1=27`, `NES_PIO_1="pio1"`
2. **`pico_shared/CMakeLists.txt`**:
    - Exposes `NES_PIN_CLK`, `NES_PIN_DATA`, `NES_PIN_LAT`, `NES_PIO` (and `_1` variants) via `target_compile_definitions(pico_shared INTERFACE ...)` so `FrensHelpers.cpp` and `menu.cpp` initialize both NES ports.
3. **`pico_shared/nespad.cpp`**:
    - Sets `sm_config_set_clkdiv_int_frac(&c, cpu_khz / 250, 0)` for `12 µs` Latch / `8 µs` Clock pulses compatible with ESP32 BlueRetro GPIO interrupts.

---

## 3. Build & Flash Instructions (CLion / CMake)

1. Select the **`Release`** profile in CLion (`-DHW_CONFIG=99`).
2. After any change to `BoardConfigs.cmake`, run **Tools → CMake → Reload CMake Project** so cached `NES_*` variables refresh in `CMakeCache.txt`.
3. Build **`piconesPlus`** (`cmake-build-release/piconesPlus.uf2`).
4. Hold **`BOOT`** on the RP2040-Zero while plugging in USB-C (or tap **`RESET`** while holding **`BOOT`**), then copy **`piconesPlus.uf2`** to the **`RPI-RP2`** mass-storage drive.
