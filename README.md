# BatteryAnnouncer

[อ่านภาษาไทย](README.th.md)

* Author: Oabi Siriwat
* NVDA compatibility: 2024.1 and later

BatteryAnnouncer is a powerful NVDA add-on that provides in-depth hardware battery diagnostics. It reads directly from your system to give you details such as Cycle Count, Battery Health (degradation), Chemistry, and charging status. 

## Features
* Calculates actual **Battery Health** percentage.
* Option to convert `mWh` to `Wh`, and announce `Wh` as `WattHour`.
* **System Charging Status**: Instantly know if your device is plugged in or on battery.
* Fully customizable reporting: choose exactly which details you want to hear and in what order via the NVDA Settings dialog.
* In a computer with more than one battery, every battery is reported, with its number before its details.
* Supports copying the report to the clipboard and viewing it in a custom text window.
* **Auto-Update Check**: The add-on silently checks for updates in the background on startup, and provides a direct download/installation prompt if a new version is found. You can also manually check for updates via the settings panel. Before an update is installed, a window shows what is new in that version.

## Default Commands
The add-on uses the standard battery shortcut with enhanced features based on how many times you press it:
* **NVDA+Shift+B (Pressed once):** Speaks standard battery status and time remaining.
* **NVDA+Shift+B (Pressed twice quickly):** Announces the BatteryAnnouncer report.
* **NVDA+Shift+B (Pressed three times quickly):** Copies the BatteryAnnouncer report to the clipboard.

## Customizing Input Gestures
You can easily change the default commands or add new single-keystroke shortcuts for specific actions. 
Go to **NVDA Menu -> Preferences -> Input gestures**, and expand the **BatteryAnnouncer** category. From there, you can assign custom keys to the following actions:
* Announces BatteryAnnouncer directly (Single keystroke option).
* Shows BatteryAnnouncer in a text window (Opens a window; Escape or the Close button closes it).
* Copies BatteryAnnouncer to the clipboard (Single keystroke option).
* Announces the system charging status.

## Settings
Go to **NVDA Menu -> Preferences -> Settings -> BatteryAnnouncer** to configure the add-on. You can reorder the reported items (the Move Up and Move Down buttons say the new position, or that the item is already at the top or bottom), select/deselect all items, toggle options like reading Wh as WattHour or announcing cycle count context, and manually check for updates.

## Changelog
### v1.6
* Bug fixes.

### v1.5
* New: in a computer with more than one battery, every battery is reported.
* Bug fixes.

### v1.4
* Before an update is installed, a window shows what is new in that version.
* Added the Thai translation.

### v1.3
* The Move Up and Move Down buttons in the settings now say the new position of the item, for example "Cycle Count, 2 of 8". On the first item, Move Up says "Already at the top"; on the last item, Move Down says "Already at the bottom".

### v1.2
* Minor bug fixes and logic improvements.
* Simplified charging status terminology (Plugged in / Unplugged).
* Battery health percentage is now rounded to a whole number for cleaner reading.

### v1.1
* Renamed add-on to BatteryAnnouncer.
* Added auto-update.
* Added system charging status detection.
* Fixed text window UI and UI formatting bugs.