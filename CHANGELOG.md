# Changelog

All notable changes to Device Controller are documented in this file. Device Configurator has its own
[changelog](../configurator/CHANGELOG.md); the libraries it uses have theirs: the device drivers
([`:ble`](../ble/CHANGELOG.md)) and the device abstraction ([`:devices`](../devices/CHANGELOG.md)).

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2027-01-01

First version: controls several devices at once from widget screens.

### Added
- Profiles, each with its own devices and its own screens, separately for landscape and portrait. The orientation is switched with a button, not by turning the phone.
- Devices: DirMine, DirMine Arduino (ESP32; the same mine widgets, without battery), GoPro cameras (Open GoPro BLE), Acetech Bifrost tracers and USB (UVC) cameras. They reconnect by themselves. A GoPro can be switched off to sleep and back on.
- Widgets on a grid of square cells, each endpoint told apart by its own color:
  - *Status* (2×1) for any device: name, state, short details, battery gauge, signal strength (5 bars) and recording indicator.
  - 1×1 icon widgets: *Motion* (flashes for at least 5 s on motion), *Arm / disarm*, *Record* and *Power*.
  - *Trigger* (1×2): slide the knob up past 90 % and release to fire.
  - *Tracer / chrono* (1×1) for the Bifrost tracer: switches between tracer and chrono mode (blue), showing which is active. With the tracer and the flamer off, it stays in chrono mode.
  - *Magazine* (2×1): rounds left of the magazine size, with the rounds drawn as a bar that empties as you shoot; *Reload* (1×1) fills it again.
  - *Shot list* (3×2): the last shots with speed, rate of fire in rps and energy in joules.
  - *Camera preview* (4×3) for USB cameras.
- Device configuration from the Devices list (gear icon) for every device, with its name. For GoPro: video resolution, frame rate, auto power-off, LEDs and beeps, as far as the model has them. For DirMine: LED brightness, buzzer volume and the radio (Off or OOK), learning remote buttons and clearing the RF codes, and a link to Device Configurator for firmware updates and advanced settings. For DirMine Arduino: learning remote buttons and clearing the RF codes. For the Bifrost tracer also measurement unit (mps or fps), BB weight (standard weights 0.20–0.46 g, for the energy), magazine size, tracer on/off, flamer effect and a shot counter reset. The device stays connected while its configuration is open.
- The Status widget shows Illumination for the tracer, and in chrono mode (blue dot) the last measured speed in mps or fps (`---.-` before the first shot and 10 s after the last), the shot count and the rate of fire.
- Touching widgets of the same device are drawn as one widget, with rounded outer and inner corners.
- Widgets of a device that isn't available are dimmed, and their controls don't react.
- *Add widgets* picks several widgets, also of different devices, at once. In landscape the device and widget lists are side by side.
- Vibration on motion from any sensor and on a successful trigger, also with the phone on silent. It can be switched off and its strength set.
- Display settings per orientation: keep the screen on, show over the lock screen, and power saving when the proximity sensor is covered or the phone is tilted away (camera video stops meanwhile).
