# ESP32 Karaoke Remote — LCD-3 TFT + Web UI (v13.2)

Dual-mode (Wi-Fi WebSocket + Bluetooth HID) karaoke controller firmware for **SongHub**, featuring a 240×320 TFT touchscreen UI (`TFT_eSPI` + `XPT2046_Touchscreen`), a built-in AP/STA configuration web portal (`EBJRemote`), Ed25519 device activation, and LittleFS-backed song-list lookup with binary index generation.

## Repository Files

- `ESP32_DualMode_RedLCD_2.ino` — Main firmware: TFT/touch UI, BLE keyboard/media helpers, non-blocking WebSocket client queue, LittleFS `/songs.tsv` + `/songs.idx` indexing/search, Ed25519 key verification, Wi-Fi STA state machine, and main `setup()`/`loop()`.
- `html.h` — Embedded `PROGMEM` HTML/CSS/JS Web UI (`EBJRemote`) for Wi-Fi scanning/saving, SongHub host config, soundboard IDs, OTA `songs.tsv` upload, and device registration.
- `server.h` — `WebServer` route handlers (`/`, `/activate`, `/scan`, `/saveconfig`, `/savesb`, `/savewifi`, `/uploadsongs`) and `StaState` definitions.

## Hardware & Pinout (From Code)

- **Display:** `TFT_eSPI` configured for 240×320 (`setRotation(0)`).
- **Touch (`XPT2046_Touchscreen` on `VSPI`):**
  - `XPT2046_CS`: GPIO `21`
  - `XPT2046_IRQ`: GPIO `36`
  - `touchSPI.begin(18, 19, 23, XPT2046_CS)` (SCK `18`, MISO `19`, MOSI `23`)
  - Touch rotation: `2`, mapped `200..3800` → `0..240` / `0..320`.
- **Serial Debug:** `115200` baud (`DEBUG_MODE = true`).

## Libraries Required

- `WiFi.h`, `WebServer.h`, `Preferences.h`, `LittleFS.h`, `SPI.h`, `esp_task_wdt.h` (ESP32 core)
- `WebSocketsClient.h` (`WEBSOCKETS_MAX_DATA_SIZE` set to `250000`)
- `ArduinoJson.h`
- `Crypto.h` / `Ed25519.h`
- `BleKeyboard.h` (device name `"SongHub Remote"`, manufacturer `"ArnelJr"`, battery `100`)
- `TFT_eSPI.h`
- `XPT2046_Touchscreen.h`

## Screens & Controls

### TFT Screens
- **Main (`SCREEN_MAIN`):** Scrolling idle banner (`"SONGHUB REMOTE"`), 6-digit padded code display, scrolling matched song info (`Title - Artist`), digits `0–9`, `NEXT`, `RESERVE`, `CANCEL`, `PLAY/PAUSE`, `SETTINGS`, `SOUNDPAD`.
- **Soundpad (`SCREEN_SOUNDPAD`):** `SOUND 1`–`SOUND 4` (mapped to `sbLaughId`, `sbBooId`, `sbClapId`, `sbNiceId`), `STOP`, `PLAY/PAUSE`, `NEXT`, `BGV`, `KEY -`/`+`, `TEMPO -`/`+`, `V+`/`V-`, `MELODY`, `<- REMOTE`.
- **Settings (`SCREEN_SETTINGS`):** `WIFI SETUP`, `HOST IP SETUP`, `REMOTE`, transport toggle (`MODE: WIFI` / `MODE: BLUETOOTH` saved to `Preferences` key `cmd_mode`), current `SSID`, and `IP` (connected STA IP or `192.168.4.1`).
- **Wi-Fi Scan (`SCREEN_WIFI_SCAN`):** Lists up to 5 scanned SSIDs on-screen.
- **Password Entry (`SCREEN_PASS_ENTRY`):** On-screen keyboard (`abc`, `ABC`, `123`/symbols, `SPC`, `DEL`, `SAVE`).
- **Host IP Entry (`SCREEN_IP_ENTRY`):** Numeric + `.` keypad for `hostIp`.

### Transport Behavior
- **Wi-Fi mode (`cmdMode == 0`, default):** Queues up to 8 JSON commands and sends over WebSocket to `hostIp:hostPort` (`48080`, `wsPath = "/"`), e.g. `reserve`, `insert`, `play_pause`, `stop`, `next`, `bgv`, `melody`, `key`, `tempo`, `volume`, `sb_play`, `toggle_mode`.
- **Bluetooth mode (`cmdMode == 1`):** Sends BLE keyboard/media reports (digits, backspace, `KEY_RETURN` with `150ms` pre-delay / `50ms` release on `R`, `KEY_F2`–`KEY_F9`, media play/pause/stop/next/prev, volume).

## Web UI & Endpoints

1. Connect to AP **`EBJRemote`** (password: **`EBJ12345`**).
2. Open **`http://192.168.4.1`**.
3. **Activation (`REG_VERSION = "88"`):** Copy the **Device ID (HWID)** (16-hex eFuse MAC) from the modal, enter an `OK88-...` key verified with Ed25519 against `PUBLIC_KEY_HEX`, and wait for restart (`isActivated` stored in `Preferences` namespace `"songhub"`).
4. **Configuration:**
   - `/savewifi` — saves `home_ssid` / `home_pass` and starts STA connection (15s attempt timeout, 30s retry on failure).
   - `/saveconfig` — saves `host_ip` and `host_port`.
   - `/savesb` — saves soundboard IDs `sb_l`, `sb_o`, `sb_a`, `sb_i` (`1..99`; defaults `3, 2, 1, 4`).
   - `/scan` — returns JSON array of scanned Wi-Fi SSIDs and RSSI.
   - `/uploadsongs` — client sorts tab-separated lines by numeric code and uploads to LittleFS `/songs.tsv`, then builds `/songs.idx` (sparse RAM anchor step `32`).

## Changes Noted in v13.2 Header

- Display IP switched to active Wi-Fi IP or `192.168.4.1`.
- BLE `RESERVE` key timing adjusted in `handleKeyAction()`.[cite: 11, 12, 13]
