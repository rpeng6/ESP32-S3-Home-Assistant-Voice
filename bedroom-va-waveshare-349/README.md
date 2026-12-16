# Bedroom VA — Waveshare ESP32-S3-Touch-LCD-3.49

Slim ESPHome voice satellite for the **Waveshare ESP32-S3-Touch-LCD-3.49-EN**
(SKU 32374 — Case A desktop stand, no battery): ESP32-S3R8 (16 MB flash, 8 MB PSRAM),
3.49″ 172×640 IPS capacitive touch, ES7210 mic ADC + ES8311 DAC on one I2S bus,
dual-microphone array.

## Files

| File | Purpose |
|---|---|
| `bedroom-va.yaml` | Device config: esp32/psram, packages include, `micro_wake_word` models, next-generation-voice pin |
| `slim/core.yaml` | Core: wifi/ota/api, clock switches + `Clock Style` select, fonts, background image, `voice_assistant` |
| `slim/hw.yaml` | Hardware: mipi_spi display, I2S audio (full duplex), speaker mixer/resamplers, `media_player` |
| `slim/pages.yaml` | Clock face page (Day / Night 7-segment + nebula themes): centered time, ROOM temp left, OUT temp + RAIN right, weekday strip + date on the bottom line |
| `slim/nebula_day.png` | Day-theme background, 640×172 RGB565 |
| `images/clock-day.png`, `images/clock-night.png` | Renders of the two clock-face themes (640×172, panel-native) |

## Clock face

| Day | Night |
|---|---|
| ![Day clock face](images/clock-day.png) | ![Night clock face](images/clock-night.png) |

Renders at the panel's native 640×172. Layout: big 7-segment time centered, ROOM
temperature on the left, outside temperature on the right with RAIN directly under it
when the weather entity's condition is rainy/hail; weekday strip bottom-left with the
date on the same line (right side). `Clock Show Seconds` is **off** by default
(minute repaint only).

## Secrets

Create a `secrets.yaml` beside `bedroom-va.yaml`:

```yaml
wifi_ssid: "your-ssid"
wifi_password: "your-password"
wifi_ap_password: "fallback-hotspot-password"
```

Also set in `bedroom-va.yaml` / `slim/core.yaml`:
- `weather_entity` substitution (device YAML) → your HA `weather.*` entity; its
  `temperature` attribute is the OUT temperature and its state drives the RAIN indicator
- `sensor.bedroom_temperature` (`slim/core.yaml`) → your HA room temperature sensor

## What this config does

- **Slim**: fork of the RealDeco `xiaozhi-esphome` config reduced to display, backlight
  and audio. Touchscreen, presence sensors, timers, weather, screensaver and sounds removed.
- **Next-generation voice (HA 2026.12)**: `micro_wake_word` `stop_after_detection: false`,
  `voice_assistant.wake_word_audio` (1500 ms buffer). Pins `api` / `micro_wake_word` /
  `voice_assistant` at ESPHome commit `92723c905c72b39a60a56bfc3f110284f0a72e6c`
  (delete the `external_components:` block once ESPHome ≥ 2026.12.0 ships it natively).
- **Wake words**: Okay Nabu (cutoff 0.62) and Hey Jarvis (0.85), both force-enabled at boot.
- **Clock face**: one page, two themes via `select.clock_style`
  (Day = nebula background + white 7-segment digits; Night = black + green 7-segment).
  Shows centered time, date, weekday strip, ROOM temperature (left), OUT temperature and a
  RAIN indicator (right, from the weather entity state: any `*rain*` condition or `hail`).
  Seconds are off by default → repaint only once a minute; the 5 s interval was dropped,
  and the temperature repaint fires only when the whole-degree value changes and never
  while a voice session is running.
- **No battery monitor**: the -EN board ships without a cell, so the battery ADC sensor,
  the battery percentage template and the `Show Battery Status` switch were removed.
- **Wake engine lifecycle**: `micro_wake_word` is stopped by the media_player
  `on_announcement`/`on_play` triggers and restarted unconditionally by its `on_idle`
  trigger (no `on_client_disconnected` stop — that caused a reconnect race that left
  MWW stopped).
- **Audio**: `full_duplex: true` on the shared I2S bus (mic + speaker run together),
  16 kHz mono speaker, `volume_max: 1.0`.

## Pins (Waveshare ESP32-S3-Touch-LCD-3.49)

| Function | Pin |
|---|---|
| I2C SCL / SDA (PCA9554, ES7210, ES8311) | GPIO48 / GPIO47 |
| Backlight (LEDC, inverted) | GPIO8 |
| Power hold (PCA9554 ch 6) | — |
| Speaker enable / switch (PCA9554 ch 7) | GPIO42 |
| I2S LRCLK / BCLK / MCLK | GPIO46 / GPIO15 / GPIO7 |
| I2S DIN (mic) / DOUT (speaker) | GPIO6 / GPIO45 |
| QSPI display clk / data | GPIO10 / GPIO11-14 |
| Battery ADC | GPIO4 — not used (no cell on the -EN model) |

⚠️ Waveshare discontinued the V1 board — units shipped since 2026‑06‑08 are **V2**
(PCB silkscreen “Rev1.1”): LCD_TE ↔ LCD_RESET and LCD_BL ↔ EXIO_INT were swapped.
The pin map above is the V1-style one used for this build.

## Build

ESPHome 2026.11.3 (tested on this device). From this folder:

```bash
esphome config bedroom-va.yaml
esphome compile bedroom-va.yaml
```
