![Version](https://img.shields.io/badge/Version-2.1-blue)
![Hardware](https://img.shields.io/badge/Hardware-Cardputer%20%7C%20ADV-orange)
![Platform](https://img.shields.io/badge/Platform-M5Stack-red)
![License](https://img.shields.io/badge/License-Proprietary-gray)
[![Boosty](https://img.shields.io/badge/Support-Boosty-orange)](https://boosty.to/zeloksa)

# 📡 WiFi CSI Radar (V2.1)

**Radar V2.1** is a Wi-Fi CSI (Channel State Information) sensing and security system built for the **M5Stack Cardputer** and **Cardputer ADV** (ESP32-S3). By analyzing multipath radio-wave reflections and Fresnel zone distortions across 16 to 32 OFDM subcarriers, it detects movement and changes in spatial presence inside rooms and through adjacent walls.

The firmware supports real-time motion detection, room mapping, experimental 2D spatial tracking, silent security monitoring, and remote control through a built-in Web UI.

No external antennas, cameras, or additional sensors are required.

**V2.1** introduces CSI reception monitoring, improved calibration reliability, adaptive network traffic, Web UI authentication, live diagnostics, and several improvements for long-term unattended operation.

[![Flash via M5Burner](https://img.shields.io/badge/Flash%20Firmware-M5Burner-red?style=for-the-badge)](https://burner.m5stack.com/)
[![Support](https://img.shields.io/badge/Support-Boosty-orange?style=for-the-badge)](https://boosty.to/zeloksa)

> [!IMPORTANT]
> **Source Code Status:** This project is proprietary. The source code is private.  
> **Distribution:** Precompiled firmware available through **[M5Burner Web Flasher](https://burner.m5stack.com/)** and **GitHub Releases**.

---

## ⚡ Technical Highlights

- **LAN-First Autonomous Injector (Core 0):** Adaptive UDP traffic generation with local gateway priority, automatic rate adjustment, and reduced network activity during standby. Supports operation without internet access on compatible local networks.
- **24/7 Non-Blocking Wi-Fi Watchdog:** Continuously monitors Wi-Fi connectivity and CSI availability. Automatically restores network communication, CSI capture, and Web UI operation after connection interruptions.
- **1D Sensing Core (Core 1):** Features a Frozen Static Baseline paired with a dual-loop spatial-temporal filter (fast EMA vs. 25Hz isochronous slow envelope) and a linear-quadratic energy scale.
- **CSI Data Validation:** Monitors incoming CSI data, detects interrupted reception, and prevents outdated measurements from being interpreted as current movement.
- **Guard Security Mode (`STATE_GUARD`):** Silent security monitoring with an 18-second exit and calibration period, screen auto-sleep (`15s`), wake-key swallowing, NVS Flash "Black Box" event logging, `.CSV` export, **Rain Mode (`[W]`)**, and **BMI270 IMU Anti-Tamper (`[M]`)**.
- **Through-Wall vs. In-Room Classifier:** Distinguishes possible movement behind walls (`WALL?`) from movement inside the monitored room (`IN-ROOM`) using subcarrier spread, Doppler impulse ratios, an AGC / Router Tx-Power Spike Rejector, Subcarrier Quality Weighting, and a Leaky Integrator with a live Coherence Bar (`0–100%`) and Confidence Percentage (`%`).
- **Room Area ($m^2$) Scaling (`[A]`):** Adapts Guard Mode Fresnel thresholds to the selected room size (`AUTO` from the mapped 2D polygon or manual presets from `2m²` to `45m²`).
- **Hybrid SLAM & 2D Spatial Tracking:** On-device room mapping, estimated wall dimensions, room area calculation, and 21 spatial reference profiles.
- **NVS Flash Persistence:** Room polygons (`map_nvs`), 21 spatial 2D profiles (`sp2d_nvs`), Guard security logs, and area presets (`guard_nvs`) are retained across reboots.
- **PIN-Protected Web-Terminal:** Local browser access using a temporary five-digit PIN displayed directly on the Cardputer. Includes live graphs, remote controls, diagnostics, room mapping, event history, and a built-in user manual.
- **Memory & Rendering Optimizations:** Optimized Web UI telemetry (`handleData`, `handleLogs`), static JSON buffers, trigonometric LUT wave rendering, and reduced unnecessary Flash writes.

---

## 🛠 Installation

### 🌐 M5Burner Web Flasher (Recommended)

You can flash WiFi CSI Radar directly from your browser without installing any additional software.

### [▶ Open M5Burner Web Flasher](https://burner.m5stack.com/)

1. Open **[burner.m5stack.com](https://burner.m5stack.com/)** using Google Chrome or Microsoft Edge.
2. Connect your **M5Stack Cardputer** or **Cardputer ADV** to your computer using a USB-C data cable.
3. Search for `WiFi CSI Radar` or `Zeloksa`.
4. Select firmware version **V2.1**.
5. Start the flashing process and select your device's serial port when prompted.
6. Wait for the installation to complete and restart the device.

### 📦 GitHub Releases (Manual Installation)

Alternatively, download the firmware from the **Releases** section of this repository.

Two firmware variants are available:

| File | Description |
| :--- | :--- |
| `WiFiCSIRadarV2.1.ino.bin` | Application firmware for compatible third-party launchers and existing partition layouts. |
| `WiFiCSIRadarV2.1.ino.merged.bin` | Complete firmware image including the bootloader, partition table, and application. |

> [!IMPORTANT]
> Use a USB-C cable that supports data transfer. Charging-only cables cannot be used for firmware installation.

### 📶 First Startup

1. Select your Wi-Fi network.
2. Enter your Wi-Fi password.
3. Wait for the connection to be established.
4. Select your preferred operating mode from the Main Menu.

Wi-Fi credentials are saved automatically and reused on subsequent boots.

Press `[I]` to open the built-in user manual or `[D]` inside a radar mode to access the Web-Terminal.

> [!NOTE]
> A 2.4 GHz Wi-Fi network is required. Internet access is optional. Actual CSI reception rates depend on your router, access point, and local network environment.

### Updating from V2.0

After installing V2.1:

- Close any previously opened Web-Terminal tabs.
- Reconnect using the new five-digit PIN.
- Recalibrate the radar before starting a new monitoring session.
- Check the new diagnostic counters to verify CSI reception.

---

## 🕹 Controls & Hotkeys

### 🌐 Global & Navigation Controls

| Key | Action |
| :--- | :--- |
| **`[ , ]` / `[ / ]`** | Navigate Main Menu Carousel (4 Modes) / Turn Manual Pages (`1/8..8/8`) |
| **`[ ENTER ]`** | Launch Selected Mode / Start & Stop Calibration / Hold (`1.2s`) to Reset Room Map |
| **`[ ESC ]`** | Close Current Screen / Return to Main Menu |
| **`[ I ]`** | Open On-Device Interactive User Manual (**8 Pages**) |
| **`[ D ]`** | Toggle Web-Terminal Server (`Port 80`) & Display IP Address and PIN |
| **`[ R ]`** | Quick-Switch between 1D Radar and 2D Spatial Mode |
| **`[ - ]` / `[ = ]`** | Speaker Volume Control (`0% – 100%`, default `30%`) |
| **`[ [ ]` / `[ ] ]`** | Hardware Display Brightness Control |
| **`[ DEL ]`** | Clear Saved Wi-Fi Credentials & Reboot from Main Menu |

### 🛡️ Guard Mode (`STATE_GUARD`) Exclusive Hotkeys

| Key | Action |
| :--- | :--- |
| **`[ ENTER ]`** | Arm Guard Mode (18s calibration) / Disarm |
| **`[ D ]`** | Enable or Disable Remote Web-Terminal Access |
| **`[ A ]`** | Cycle Room Area Preset: `AUTO` → `2` → `4` → `6` → `8` → `12` → `16` → `20` → `25` → `35` → `45 m²` |
| **`[ W ]`** | Toggle Rain Mode (filters wet windows and heavy rain interference) |
| **`[ M ]`** | Toggle IMU Tamper Sensor (movement, tilt, or pickup detection) |
| **`[ F ]`** | Toggle Log Filter: `VERDICT [ALL]` / `VERDICT [IN]` |
| **`[ T ]`** | Open Manual Clock Settings (`HH:MM`) |
| **`[ C ]`** | Clear Security Event Log |
| **`[ ; ]` / `[ . ]`** | Scroll Security Event Log Up / Down |

---

## 🌐 Web-Terminal

The built-in Web-Terminal allows you to operate the radar from a smartphone, tablet, or computer connected to the same Wi-Fi network.

No additional application is required.

### Connecting to the Web UI

1. Open a radar mode on the Cardputer.
2. Press **`[D]`** to enable the Web-Terminal.
3. The Cardputer will display its local IP address and a temporary **5-digit WEB PIN**.
4. Open your browser and type the displayed IP address.

Example:

`http://192.168.1.105`

5. Enter the five-digit PIN using the on-screen numeric keypad.
6. Press **CONNECT**.

Press `[ESC]` or `[ENTER]` on the Cardputer to close the PIN screen without disconnecting the Web-Terminal.

Press `[D]` again from the radar screen to disable web access.

A new PIN is generated each time the Web-Terminal is enabled.

### Available Web UI Functions

- Live 1D motion graph and detection status.
- Remote switching between 1D, 2D, and Guard Mode.
- Start and stop calibration.
- Arm and disarm Guard Mode.
- Adjust speaker volume.
- Configure room area presets, Rain Mode, and IMU Tamper detection.
- Start and stop room mapping.
- View mapped room geometry, wall dimensions, and estimated area.
- Train and reset 2D spatial profiles.
- View and filter security events.
- Export event history to `.CSV`.
- Automatic clock synchronization.
- Live CSI reception and processing diagnostics.
- Integrated **USER MANUAL** with eight expandable sections.

> [!TIP]
> In Guard Mode, a blinking `[D] ENABLE WEB UI` message appears while the Web-Terminal is disabled. Press `[D]` to enable remote access. The message disappears once the Web-Terminal is running.

---

## 📊 Live Diagnostics

V2.1 introduces additional diagnostic information at the top of the Web-Terminal.

Example:

`1D / ACTIVE | UDP TX 89/s | CSI RX 107/s`  
`RX 23055 | Q 23055 | DSP 23040 | DROP 0 | SKIP 15 | QMAX 17`

### Operating Status

| Status | Description |
| :--- | :--- |
| `ACTIVE` | Active scanning, calibration, or spatial training |
| `STANDBY` | Reduced network activity while waiting |
| `PAUSED` | CSI acquisition temporarily paused |
| `NO CSI` | No recent CSI measurements available |
| `CAL FAILED` | Calibration could not collect enough valid measurements |

### Network & Processing Statistics

| Indicator | Description |
| :--- | :--- |
| `UDP TX` | UDP packets transmitted per second |
| `CSI RX` | CSI measurements received per second |
| `RX` | Total received CSI measurements |
| `Q` | Total measurements successfully added to the processing queue |
| `DSP` | Total processed measurements |
| `DROP` | Measurements lost due to a full processing queue |
| `SKIP` | Outdated or invalid measurements excluded from processing |
| `QMAX` | Highest observed queue usage out of 100 |

### Radar Indicators

| Indicator | Description |
| :--- | :--- |
| `Sc` | Current motion score |
| `Hz` | CSI measurements processed per second |
| `Th` | Base detection threshold |
| `Vol` | Speaker volume |
| `Bat` | Estimated battery charge |
| `S / M / L / XL` | Relative motion intensity |
| `IN` | Number of logged in-room and tamper events |

### What is a normal Hz reading?

The reception rate depends on your router, Wi-Fi signal quality, surrounding network activity, and the selected operating mode.

Around **10 Hz** is common in standby. During active scanning, the rate usually increases considerably.

`CSI RX` may be higher than `UDP TX` because other Wi-Fi traffic can also produce CSI measurements.

A small number of skipped measurements is normal. If `DROP` keeps increasing or the radar frequently displays `NO CSI`, check your Wi-Fi connection and try a different router or device position.

> [!TIP]
> When comparing performance between different routers, check the `Hz`, `CSI RX`, and `DROP` indicators together. A higher UDP transmission rate alone does not guarantee better detection.

---

## 📖 Comprehensive User Manual

### 🎯 1. 1D Radar Mode: Omnidirectional High-Sensitivity Scanner

This mode operates as a sensitive radio tripwire that detects movement inside the room and, depending on construction materials and positioning, through adjacent walls.

1. **Positioning:** Place the Cardputer on a stable surface. Do not hold it in your hands during calibration or scanning.
2. **Start Calibration (`12s`):** Press `[ENTER]` or select **START CALIBRATION** in the Web UI.
   - **0–3s:** Stabilization delay. Step away from the device.
   - **3–9s:** Static multipath baseline training (`baseline_vector`).
   - **9–12s:** Noise floor profiling (`noise_ema`).
3. **The "Ghost" Rule:** Keep the monitored area still during calibration.
4. **Live Detection:** Movement produces expanding radar waves, relative intensity labels (`S`, `M`, `L`, `XL`), and pitch-scaled audio tones.
5. **Stop Scanning:** Press `[ENTER]` again or select **STOP RADAR** in the Web UI.

> [!NOTE]
> The size indicator represents the strength of the detected disturbance. It does not determine the physical size, height, or weight of a person.
>
> If calibration fails, check CSI reception and repeat the procedure.

---

### 🛡️ 2. Guard Security Mode: Silent Stealth Logger & Wall Filter

Designed for unattended room monitoring. Guard Mode operates silently during calibration, monitoring, and motion alerts.

1. **Clock Sync:** Upon entering Guard Mode, enter the current time (`HH:MM`) or press `[ESC]` to skip. Connecting to the Web UI automatically synchronizes the clock with your browser.
2. **Web-Terminal:** Press `[D]` to enable remote monitoring and access the security log from your smartphone.
3. **Arming & Exit Delay (`18s`):** Press `[ENTER]` or select **ARM GUARD**.
   - **18–9s (`LEAVE!`):** Walk out of the room and close the door.
   - **9–3s (`CAL`):** Records the empty room baseline.
   - **3–0s (`CAL`):** Measures the subcarrier noise floor, computes the Subcarrier Quality Mask, and locks the 3D gravity vector if IMU (`[M]`) is enabled.
4. **Calibration Validation:** Guard Mode checks that enough valid CSI measurements were received before completing calibration.
5. **Stealth Auto-Sleep:** After 15 seconds of keyboard inactivity, the screen turns off and rendering pauses to save battery. Press any key to wake the display. The first keypress is ignored by the controls to prevent accidental disarming.
6. **In-Room vs. Neighbor Classification:** The Coherence Bar (`0–100%`) appears in the Guard header and Web UI. It displays real-time Leaky Integrator energy (`evt_inroom_energy`) and helps distinguish nearby movement from possible activity behind walls.
7. **Event Coalescing & NVS Black Box:** Continuous movement is grouped into a single session with a 4-second cooldown. Each event records its start time, duration, peak intensity, verdict, and confidence percentage.

Up to **32 events** are stored in NVS Flash (`guard_nvs`) and can be exported to `.CSV` through the Web UI.

#### Event Verdicts

| Verdict | Description |
| :--- | :--- |
| `WALL?` | Possible movement behind a wall or outside the monitored area |
| `IN-ROOM` | Movement classified as likely occurring inside the room |
| `TAMPER` | Physical movement or tilt of the Cardputer detected by the IMU |

#### Rain Mode `[W]`

Useful near windows during heavy rain or changing weather conditions. Enable it if wet windows or rain produce repeated unwanted motion events.

#### IMU Anti-Tamper `[M]`

Monitors physical movement of the Cardputer using its onboard IMU. Picking up, tilting, or moving the device can generate a separate `TAMPER` event.

#### Event Log & CSV Export

The security log records:

- Event start time.
- Total event duration.
- Peak motion intensity.
- Detection verdict.
- Confidence percentage.

Press `[F]` to filter the event history or use `[;]` and `[.]` to scroll through recorded events.

Open the Web-Terminal and select **CSV** to download the event history.

Press `[C]` to clear the saved security log.

> [!TIP]
> **Drywall, Thin Walls & Small Rooms (WC) Tuning (`[A]` Key)**
>
> By default, Guard Mode uses `AUTO` area, calculated from your mapped 2D room polygon or `16m²` if no map is available.
>
> - For rooms with thin drywall partitions, try a smaller area preset such as `8m²` or `12m²`.
> - For bathrooms, WCs, corridors, and other small spaces, try `2m²`, `4m²`, or `6m²`.
> - Walk past the closed door and then enter the room. Compare both events before choosing the final setting.
>
> Wall thickness, furniture, router placement, and neighboring activity can affect the classification.

---

### 📍 3. Hybrid SLAM: Room Mapping

Uses the onboard BMI270 IMU to draw a scaled floor plan of your room and estimate its area in **$m^2$**.

1. Select **ROOM MAPPING** from the Main Menu or click **START ROOM MAPPING** directly inside the 2D or Guard Mode Web UI.
2. **Posture:** Hold the Cardputer flat against your chest, screen facing outward.
3. **The Walk:** Press `[ENTER]` and walk along the perimeter walls at a steady pace. Step firmly on your **HEEL**. Each detected step is confirmed by a short beep.
4. **Corners:** Stop at each corner, turn 90 degrees on the spot, and continue walking.
5. **Finish:** Press `[ENTER]` or click **STOP MAPPING** in the Web UI when you return to your starting point.

The geometry engine closes the room outline, calculates estimated wall lengths, saves the polygon to NVS Flash, and updates the `AUTO` room area for Guard Mode.

The mapped room can also be viewed directly inside the Guard Web-Terminal.

> [!NOTE]
> Pressing `[ESC]` to return to the Main Menu preserves your saved map.
>
> To erase the map, hold `[ENTER]` for **1.2 seconds** until the red `RESET` ring completes.
>
> Mapping accuracy depends on your walking pace, step length, and turning technique.

---

### 🗺️ 4. 2D Spatial Mode: Zone Profiling (Active Beta)

Estimates spatial position $(X, Y)$ inside your room using 32 subcarriers and 21 trained reference profiles.

1. Open **2D SPATIAL** using `[R]` or the Main Menu.
2. Press `[D]` to launch the Web UI and enter the five-digit PIN.
3. **Train Empty Room (Profile 20):** Click **TRAIN EMPTY** in the Web UI and leave the room for 7 seconds.
4. **Train Corners (Profiles 0–19):** For each corner (`TL`, `TR`, `BL`, `BR`), record the four cardinal directions (`⬆️`, `➡️`, `⬇️`, `⬅️` standing still) and the center rotation profile (`🔄` rotating slowly in place).
5. Repeat the procedure for all four corners.

All 21 profiles and noise masks are automatically saved to NVS Flash (`sp2d_nvs`). You do not need to retrain after rebooting the device.

> [!TIP]
> Keep the Cardputer and router in the same positions after training. Moving either device or making significant changes to the room may require recalibration.
>
> 2D Spatial Mode remains experimental. Accuracy varies between rooms and network configurations.

---

## 📚 Built-in User Manual

The on-device manual has been expanded from 6 to **8 pages**.

Press `[I]` on the Cardputer to open it. Use `[,]` and `[/]` to navigate between pages.

A more detailed version is available directly inside the Web-Terminal under **USER MANUAL**.

The Web UI manual includes eight expandable sections:

1. **Connect & Control**
2. **1D Motion Radar**
3. **Room Mapping**
4. **2D Position Training**
5. **Guard & Event Log**
6. **Room Size & Sensors**
7. **Rates & Counters**
8. **Losses & Motion Readings**

The manual is stored inside the firmware and remains available without internet access.

---

## 🔧 Troubleshooting

| Problem | Solution |
| :--- | :--- |
| Radar displays `NO CSI` | Check Wi-Fi reception, router availability, and network compatibility. |
| Calibration displays `CAL FAILED` | Wait for CSI reception to recover and restart calibration. |
| Hz stays around 10 | Check whether the radar is in `STANDBY` or `ACTIVE` mode. |
| Hz remains low during active scanning | Compare `UDP TX`, `CSI RX`, and `DROP` in the Web-Terminal. Try another router or access point. |
| Web UI does not open | Enable it with `[D]` and make sure both devices are connected to the same local network. |
| PIN is rejected | Enter the current five-digit PIN displayed on the Cardputer, including leading zeros. |
| Web controls do not respond after updating | Close the old browser tab, reopen the device IP address, and sign in again. |
| Too many `IN-ROOM` events | Adjust the room area preset using `[A]` and repeat calibration. |
| Guard screen turns black | Normal auto-sleep behavior. Press any key to wake it. |
| Incorrect 2D position | Repeat empty room and corner training without moving the Cardputer. |
| Need to change Wi-Fi networks | Press `[DEL]` in the Main Menu to clear saved credentials and reboot. |
| Browser cannot detect the Cardputer during flashing | Check the USB-C data cable, serial port permissions, and browser compatibility. |

---

## 🆕 V2.1 Changelog

### 📡 CSI Reception & Calibration (Core 1)

- **CSI Freshness Monitoring:** Added continuous monitoring of incoming CSI measurements.
- **NO CSI Detection:** Added a dedicated `NO CSI` status when valid CSI measurements are no longer available.
- **Calibration Validation:** Fixed an issue where calibration could complete successfully without receiving a single valid CSI packet.
- **Calibration Failure Handling:** Added `CAL FAILED` status for incomplete or invalid calibration sessions.
- **CSI Queue Monitoring:** Added processing statistics, queue usage monitoring, and detection of dropped measurements.
- **Improved Data Handling:** Prevents outdated measurements from previous operating modes or interrupted sessions from affecting current readings.

### 🚀 LAN-First UDP Injector & Wi-Fi Watchdog (Core 0)

- **Adaptive UDP Generator:** Reworked packet generation to reduce unnecessary network traffic while maintaining sufficient CSI reception for motion detection.
- **Dynamic Network Load:** Added separate operating states (`ACTIVE`, `STANDBY`, `PAUSED`) with reduced network activity during idle periods.
- **Wi-Fi Recovery:** Improved automatic reconnection after router restarts, temporary signal loss, and network interruptions.
- **CSI Capture Recovery:** Restores CSI acquisition when Wi-Fi remains connected but CSI reception stops.
- **WebServer Recovery:** Improved Web-Terminal availability after Wi-Fi reconnection and network configuration changes.

### 🌐 Web-Terminal Security & Mobile Interface

- **PIN Authentication:** Added a temporary five-digit numeric PIN to protect Web UI access and remote control commands.
- **Dynamic PIN Generation:** A new access PIN is generated each time the Web-Terminal is enabled using `[D]`.
- **Large PIN Display:** Increased PIN visibility on the Cardputer screen.
- **Mobile Numeric Keypad:** Added a dedicated on-screen numeric keypad, larger input field, and step-by-step connection instructions.
- **Remote Control Fixes:** Fixed unresponsive mode-switching buttons and calibration controls in modern browsers.
- **Command Feedback:** Added visible error messages when a requested operation cannot be completed.
- **Web UI Optimization:** Reduced unnecessary data transfers and improved communication between the browser and the Cardputer.

### 📊 Live CSI Diagnostics & Telemetry

- Added separate `UDP TX` and `CSI RX` counters.
- Added total received (`RX`), queued (`Q`), and processed (`DSP`) measurement counters.
- Added `DROP`, `SKIP`, and `QMAX` diagnostics.
- Added real-time indication of the selected radar mode and current acquisition state.
- Added detailed explanations of diagnostic indicators inside the user manual.

### 🛡️ Guard Security Mode (`STATE_GUARD`) & NVS Event Logger

- **Web UI Reminder:** Added a blinking `[D] ENABLE WEB UI` message on the Cardputer display while remote access is disabled.
- **JSON Event Log Fix:** Fixed incomplete or truncated Web UI event history when the security log reaches its maximum capacity.
- **Extended Event Duration:** Improved handling of long-running motion events and duration counter overflow.
- **NVS Flash Optimization:** Reduced unnecessary Flash writes during extended monitoring sessions.
- **Event Persistence:** Improved event handling when changing operating modes or ending an active monitoring session.
- **CSV Export Reliability:** Improved access to complete event history through the Web-Terminal.

### ⚙️ Power Management, Rendering & System Stability

- **Charging Detection Fix:** Fixed unintended radar shutdowns caused by incorrect charging state detection.
- **1D Animation Optimization:** Reduced mathematical overhead in `draw1DMode()` while preserving the original radar wave animation.
- **Counter Overflow Handling:** Improved reliability of long-running counters and event duration tracking.
- **WebServer Buffer Management:** Improved JSON response handling and buffer boundary checks.
- **Long-Term Operation:** Improved stability during extended monitoring, Wi-Fi interruptions, and power state changes.

### 📖 Interface & Documentation

- Expanded the on-device interactive manual from 6 to 8 pages.
- Added a dedicated `USER MANUAL` section inside the Web-Terminal with eight expandable chapters.
- Added explanations for network statistics, processing counters, and motion indicators.
- Updated connection instructions, error messages, and operating status indicators.
- Updated firmware and Web-Terminal version labels to V2.1.

---

## 📦 V2.0 Changelog

### 🚀 RF Injector & Networking (Core 0)

- **LAN-First Hybrid Injection Engine:** Added RFC-compliant `lan_dns_query` targeting the local gateway (`:53` and UDP `:33434..33437`).
- **Adaptive Rate Control:** Introduced dynamic `ping_delay` (`2..10ms`) with 4-tick socket draining to reduce lwIP mutex contention.
- **Non-Blocking Wi-Fi Watchdog:** Added automatic background reconnection after router interruptions.

### 🛡️ Guard Security System (`STATE_GUARD`)

- **New 4th Main Menu Mode:** Added Guard Mode with a custom procedural vector shield HUD.
- **Silent Stealth Operation:** Muted the hardware speaker during Guard calibration, monitoring, and motion alerts.
- **18s Exit Grace Calibration:** 9s exit countdown (`LEAVE!`) + 6s baseline training + 3s noise floor and subcarrier quality profiling.
- **Screen Auto-Sleep & Wake Key Swallowing:** Display turns off after 15s idle. The wake keypress is ignored by the controls to prevent accidental commands.
- **Leaky Integrator & Room Area ($m^2$) Scaling:** Addressed through-wall false promotions ("7-second neighbor bug"). Added `AUTO` polygon area calculation and 10 manual presets (`2..45 m²`) via `[A]` and Web UI.
- **AGC Spike Rejector & Subcarrier Quality Mask:** Suppresses common-mode router Tx-power jumps and down-weights noisy subcarriers during calibration.
- **Live Coherence Bar & Confidence `%`:** Added real-time `0–100%` in-room energy bar on both the Cardputer HUD and Web UI, plus per-event confidence percentages (`WALL? 92%`, `IN-ROOM 96%`, `TAMPER 100%`).
- **Rain Mode (`[W]`) & IMU Tamper (`[M]`):** Added dielectric drift compensation for heavy rain and 8Hz 3D accelerometer/gyroscope anti-tamper monitoring.
- **NVS Event Logger, Offline RTC & CSV Export:** 32-event coalesced ring buffer in NVS Flash, manual `[T]` clock, automatic browser time sync, threat filter `[F]`, and one-click `.CSV` export.

### 💾 NVS Persistence, Zero-Heap & CPU Optimizations (Core 1)

- **Full NVS Storage for 2D & SLAM:** Room polygons (`map_nvs`) and all 21 2D spatial profiles (`sp2d_nvs`) persist across reboots. Fixed an `[ESC]` bug that previously cleared mapped points.
- **Room Map Integration in Guard Web UI:** View mapped room polygons, wall dimensions, and estimated area directly inside the Guard Web-Terminal, or start/stop room mapping without leaving Guard Mode.
- **Heap Fragmentation Improvements:** Introduced static `snprintf` buffers (`json_buf`, `log_buf`) and `pollBusy` request gating in JS.
- **Math & Rendering Optimizations:** Moved 32-subcarrier 2D projection to the 25Hz timer, added a 46-point trigonometric LUT in `draw1DMode()`, and expanded the on-device Manual `[I]` to 6 pages.

---

## 💬 Feedback & Suggestions

If you find a bug or have an idea for the next release:

1. Open the **Issues** tab at the top of this repository.
2. Click **New Issue** and describe your setup.

For troubleshooting, please include:

- Cardputer model (Standard or ADV).
- Firmware version.
- Router or access point model.
- Selected operating mode.
- Room size and wall type, if relevant.
- A screenshot of the Web-Terminal diagnostics.

Please keep your Wi-Fi password and Web PIN out of screenshots.

## ☕ Support the Project

If this project has been useful for your security setup, hardware testing, or research, you can support further development here:

[![Support on Boosty](https://img.shields.io/badge/Support%20on-Boosty-orange?style=for-the-badge)](https://boosty.to/zeloksa)

**[https://boosty.to/zeloksa](https://boosty.to/zeloksa)**

---

*Created by Zeloksa. Optimized for M5Stack Cardputer & Cardputer ADV.*
