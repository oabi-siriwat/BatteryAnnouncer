# BatteryAnnouncer

* Author: Oabi Siriwat
* NVDA compatibility: 2023.1 and later

BatteryAnnouncer is a powerful NVDA add-on that provides in-depth hardware battery diagnostics. It reads directly from your system to give you details such as Cycle Count, Battery Health (degradation), Chemistry, and charging status. 

## Features
* Calculates actual **Battery Health** percentage.
* Option to convert `mWh` to `Wh`, and announce `Wh` as `WattHour`.
* **System Charging Status**: Instantly know if your device is plugged in or on battery.
* Fully customizable reporting: choose exactly which details you want to hear and in what order via the NVDA Settings dialog.
* Supports copying the report to the clipboard and viewing it in a custom text window.
* **Auto-Update Check**: The add-on silently checks for updates in the background on startup, and provides a direct download/installation prompt if a new version is found. You can also manually check for updates via the settings panel.

## Default Commands
The add-on uses the standard battery shortcut with enhanced features based on how many times you press it:
* **NVDA+Shift+B (Pressed once):** Speaks standard battery status and time remaining.
* **NVDA+Shift+B (Pressed twice quickly):** Announces the BatteryAnnouncer report.
* **NVDA+Shift+B (Pressed three times quickly):** Copies the BatteryAnnouncer report to the clipboard.

## Customizing Input Gestures
You can easily change the default commands or add new single-keystroke shortcuts for specific actions. 
Go to **NVDA Menu -> Preferences -> Input gestures**, and expand the **BatteryAnnouncer** category. From there, you can assign custom keys to the following actions:
* Announces BatteryAnnouncer directly (Single keystroke option).
* Shows BatteryAnnouncer in a text window (Opens a dialog with a Close button).
* Copies BatteryAnnouncer to the clipboard (Single keystroke option).
* Announces the system charging status.

## Settings
Go to **NVDA Menu -> Preferences -> Settings -> BatteryAnnouncer** to configure the add-on. You can reorder the reported items, select/deselect all items, toggle options like reading Wh as WattHour or announcing cycle count context, and manually check for updates.

## Changelog
### v1.2
* Minor bug fixes and logic improvements.
* Simplified charging status terminology (Plugged in / Unplugged).
* Battery health percentage is now rounded to a whole number for cleaner reading.

### v1.1
* Renamed add-on to BatteryAnnouncer.
* Added auto-update.
* Added system charging status detection.
* Fixed text window UI and UI formatting bugs.
