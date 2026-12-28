# Changelog

[Русская версия](CHANGELOG.ru.md) · [Download the latest release](https://github.com/n1k0lay/xiaomi-camera-viewer-macos/releases/latest)

## [0.1.5](https://github.com/n1k0lay/xiaomi-camera-viewer-macos/releases/tag/v0.1.5) · 2026-12-28

- Home now stacks the two cameras by default. Choose Side by Side in the toolbar to see recent events below the feeds. The app remembers your choice.
- Full-screen controls fade in and out and stay visible while the pointer is over them. The AirPlay button matches the other controls.
- Experimental push-to-talk for C701 and Mi 360°. After granting microphone access, hold the button again and wait for the red indicator. Release to stop. Playback through the camera speakers has not yet been verified.
- Mi 360° now attempts to recover automatically if the picture shrinks into a corner against a green background.

## [0.1.4](https://github.com/n1k0lay/xiaomi-camera-viewer-macos/releases/tag/v0.1.4) · 2026-12-28

### Changed
- Mi Cameras now requires Apple Silicon (M1 or later) and macOS 15 or later. All six executables run natively on arm64. The DMG is about 22 MB, down from 43 MB.
- The updater now looks for the arm64 DMG. **Install 0.1.4 manually once** if you have an earlier build. Version 0.1.3 only recognizes the old filename.

### Included since 0.1.0

The following changes were developed in intermediate builds and first shipped publicly in 0.1.4.

- **0.1.3 · Added** a manual update check in Settings. The app checks the stable GitHub release, verifies the download and app signature, then restarts after you approve installation.
- **0.1.2 · Fixed** a mute button that could change appearance while playback stayed silent. Audio playback and the waveform now use the same samples.
- **0.1.1 · Added** full-screen viewing and display selection. Connect an AirPlay receiver as an extended Mac display to show one camera there. Press Esc to return.

## [0.1.0](https://github.com/n1k0lay/xiaomi-camera-viewer-macos/releases/tag/v0.1.0) · 2026-12-28

First stable release with Xiaomi Home sign-in, C701 and Mi 360° live video, floating windows, pan and tilt controls, sound indicators and event notifications.

## [0.1.0-beta.1](https://github.com/n1k0lay/xiaomi-camera-viewer-macos/releases/tag/v0.1.0-beta.1) · 2026-12-28

First public preview for macOS.
