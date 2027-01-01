# Device Controller

Android app for controlling several airsoft devices at once from screens of widgets: mines, action cameras, tracers and USB cameras. It is meant mostly for landscape use, with the phone mounted or held during a game.

Device Controller doesn't update firmware or change advanced settings. [Device Configurator](https://github.com/mikisoft17/DeviceConfiguratorAndroidApp) does that for MIKIsoft devices.

## Supported devices

| Device | What the controller can do |
|---|---|
| **DirMine** (MIKIsoft, firmware *Alpha* / *Omega*) | Arm, disarm and trigger. Shows state, motion, battery and signal strength. Sets LED brightness, buzzer volume and the radio, learns remote buttons and clears RF codes. |
| **DirMine Arduino** (ESP32) | Arm, disarm and trigger. Shows state, motion and signal strength. Learns remote buttons and clears RF codes. |
| **GoPro** (Open GoPro BLE) | Start and stop recording. Shows recording time, time left, SD card, battery and alerts. Switches the camera off to sleep and back on. Sets resolution, frame rate, auto power-off, LEDs and beeps, as far as the model has them. |
| **Acetech Bifrost BT** tracer | Switches tracer and chrono mode and the tracer on or off, and selects the flamer effect. Shows shot speed, rate of fire, energy, shot counters, battery and signal strength. Resets the shot counter and counts a magazine. |
| **USB camera** (UVC) | Live preview over USB OTG. |

Devices reconnect by themselves. Android handles about 7 Bluetooth connections at once.

## Features

- **Profiles:** each profile is a complete setup with its own devices and screens. Profiles can be switched, renamed, duplicated and deleted.
- **Screens:** each profile has separate screens for landscape and portrait. You switch the orientation with a button, not by turning the phone. Swipe between screens.
- **Widgets:** widgets sit on a grid of square cells. Each device has its own color, and touching widgets of the same device join into one shape.
  - *Status*: name, state, battery, signal strength.
  - *Arm / disarm*, *Motion*, *Record*, *Power*.
  - *Trigger*: slide up past 90 % and release to fire.
  - *Tracer / chrono*, *Magazine*, *Reload*, *Shot list*.
  - *Camera preview*.
- **Unavailable devices:** widgets of a device that isn't available are dimmed and don't react. The Status widget says why.
- **Device configuration:** open it from the Devices list with the gear icon. It shows the device's name and the settings the device offers.
- **Vibration:** on motion and on a successful trigger, also with the phone on silent. Strength is adjustable.
- **Display:** these settings are separate for each orientation.
  - Keep the screen on.
  - Show over the lock screen.
  - Power saving: the screen goes dark while the proximity sensor is covered or the phone is tilted away.

## Requirements

- Android 10 (API 29) or newer, with Bluetooth LE. An ARM phone (practically all phones).
- USB cameras need USB OTG (host) support.
- **Permissions:**
  - *Nearby devices* (Bluetooth) on Android 12 and newer.
  - *Location* on Android 10–11, which Android requires for Bluetooth scanning there.
  - *Camera*, requested only once a profile contains a USB camera. Android requires it for USB cameras too.

## Installation

1. Download `DeviceController-<version>-release.apk` from the [Releases](https://github.com/mikisoft17/DeviceControllerAndroidApp/releases) page. Controller releases are tagged `controller-v<version>`.
2. Open it on the phone. Android asks to allow installing apps from this source (your browser or file manager); allow it.
3. Google Play Protect may warn that the app is from an unknown developer. Choose to install anyway.

Updates are installed the same way, over the existing app. The app doesn't check for updates itself.

Changes are listed in the [changelog](CHANGELOG.md).
