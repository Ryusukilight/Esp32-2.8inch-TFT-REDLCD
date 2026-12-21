# 🎤 EBJRemote — SongHub Red LCD TFT (Single-File BIN)

Dual-mode (**Wi-Fi WebSocket + Bluetooth HID**) karaoke remote firmware for **SongHub**, featuring a **240×320 TFT Touchscreen UI (`TFT_eSPI` + `XPT2046_Touchscreen`)**, built-in AP/STA web portal (`EBJRemote`), Ed25519 device activation, and LittleFS-backed song-list lookup with binary index generation.

## 📦 Firmware Files
- `ESP32-C3-Songhub-RedLCD.bin` — ESP32-C3 build
- `ESP32-Wrover-Songhub-RedLCD.bin` — ESP32 WROVER / classic ESP32 build

## ⚡ Flashing (Download BIN + ESP32 Flasher — PC & Android)
1. Download the `.bin` for your board from this repository (`ESP32-C3-Songhub-RedLCD.bin` or `ESP32-Wrover-Songhub-RedLCD.bin`).
2. Connect your board via USB (on Android, use a data-capable OTG cable/adapter; on PC, install the USB-UART/CDC driver if needed).
3. **PC Flashing:** Open an ESP32 Flasher tool (such as ESP Flash Download Tool or `esptool`), select the downloaded `.bin`, set the offset to **`0x0`** (or **`0x10000`** if flashing app-only over an existing bootloader/partition table), and flash.
4. **Android Flashing:** Open an Android ESP32 Flasher app (such as a USB-OTG ESP32 flasher app), load the `.bin`, set the offset to **`0x0`** (or **`0x10000`** for app-only), and flash.

## 📄 Song List Converter & TSV Upload (`songs.tsv`)
1. **Convert XLS/XLSX to `songs.tsv`:** Open the converter page https://ryusukilight.github.io/SonghubRemote-DualBoot-C3-WROVER-4x5buttons/XLS_to_TSV_for_button_type.html, load your Excel file (`songhub_prebuilt_songlist.xls` / `.xlsx` with `NUMBER`, `TITLE`, and `ARTIST` columns), and download the sorted **`songs.tsv`**.
2. **Connect to the Remote AP:** Power on the board, connect your phone/PC to **`EBJRemote`** (`EBJ12345`), and open **`http://192.168.4.1`**.
3. **Upload via Web UI:** Under **Song List OTA Update**, select your `songs.tsv` file and click **Upload Song List**.
4. **Index Build:** The firmware writes `/songs.tsv` to LittleFS and automatically builds `/songs.idx` (sparse RAM anchor step `32`). You can also monitor upload/index status via Serial at `115200` baud.

## 🔌 Wiring (TFT & Touch — `VSPI` / `XPT2046`)
| Signal | Pin | Variable / Detail | Notes |
| :--- | :--- | :--- | :--- |
| Touch SCK | GPIO 18 | `touchSPI.begin(18, 19, 23, XPT2046_CS)` | `VSPI` Clock |
| Touch MISO | GPIO 19 | `touchSPI.begin(18, 19, 23, XPT2046_CS)` | `VSPI` MISO |
| Touch MOSI | GPIO 23 | `touchSPI.begin(18, 19, 23, XPT2046_CS)` | `VSPI` MOSI |
| Touch CS | GPIO 21 | `XPT2046_CS` | XPT2046 Chip Select |
| Touch IRQ | GPIO 36 | `XPT2046_IRQ` | XPT2046 Interrupt |
| Display | 240×320 | `TFT_eSPI` (`setRotation(0)`) | Configured via `User_Setup.h` |

> **Touch Calibration:** `ts.setRotation(2)`, raw coordinates mapped `200..3800` → `0..240` / `0..320`.

## 🖥️ Screens & Controls
- **Main (`SCREEN_MAIN`):** Scrolling idle banner (`"SONGHUB REMOTE"`), 6-digit padded code display, scrolling matched song info (`Title - Artist`), digits `0–9`, `NEXT`, `RESERVE`, `CANCEL`, `PLAY/PAUSE`, `SETTINGS`, `SOUNDPAD`.
- **Soundpad (`SCREEN_SOUNDPAD`):** `SOUND 1`–`SOUND 4` (`sbLaughId`, `sbBooId`, `sbClapId`, `sbNiceId`), `STOP`, `PLAY/PAUSE`, `NEXT`, `BGV`, `KEY -`/`+`, `TEMPO -`/`+`, `V+`/`V-`, `MELODY`, `<- REMOTE`.
- **Settings (`SCREEN_SETTINGS`):** `WIFI SETUP`, `HOST IP SETUP`, `REMOTE`, transport toggle (`MODE: WIFI` / `MODE: BLUETOOTH` saved to `cmd_mode`), current `SSID`, and `IP` (active Wi-Fi IP or `192.168.4.1`).
- **Wi-Fi Scan & On-Screen Keyboards:** Lists up to 5 scanned SSIDs (`SCREEN_WIFI_SCAN`), full `abc` / `ABC` / `123` keyboard (`SCREEN_PASS_ENTRY`), and numeric + `.` keypad for Host IP (`SCREEN_IP_ENTRY`).

## 🔐 Registration & Setup
1. Power on the board and connect to Wi-Fi AP **`EBJRemote`** (`EBJ12345`).
2. Open **`http://192.168.4.1`** in your browser.
3. Copy your **Device ID (HWID)** (16-hex eFuse MAC shown on the modal or `115200` Serial), send it to the developer for a v`88` key, enter **`OK88-...`**, and wait for reboot (`isActivated` saved in `Preferences` namespace `"songhub"`).
4. In the Web UI Settings, configure **Home Wi-Fi**, **SongHub Host IP/Port** (`48080`, `wsPath = "/"`), **Soundboard IDs** (`1..99`; defaults `3, 2, 1, 4`), or upload a sorted **`songs.tsv`**.
5. For **Bluetooth mode**, switch `MODE: BLUETOOTH` in TFT Settings and pair with **`SongHub Remote`**.

## 👨‍💻 Developer
**Electronicsbuilds by ArnelJr** — [Facebook Page](https://www.facebook.com/Arneljreasybuild) · [Support](https://www.facebook.com/ryusukilight) · [GitHub](https://github.com/Ryusukilight)
```[cite: 11, 12, 13]
