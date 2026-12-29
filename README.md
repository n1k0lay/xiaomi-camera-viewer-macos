<p align="center"><img src="assets/icon.png" width="104" alt="Mi Cameras"></p>

# Xiaomi Camera Viewer for Mac

[Русская версия](README.ru.md) · macOS 15+ · Apple Silicon (M1+) · **v0.1.8** · [Changelog](CHANGELOG.md) · [Website](https://n1k0lay.github.io/xiaomi-camera-viewer-macos/)

Watch your Xiaomi C701 and Mi 360° cameras side by side on macOS. Keep one or both live feeds in floating windows while you work, see when the room gets loud even with audio muted, and pan or tilt the cameras from your Mac.

<p align="center"><a href="https://github.com/n1k0lay/xiaomi-camera-viewer-macos/releases/download/v0.1.8/MiCameras-0.1.8-arm64.dmg"><img alt="Download for Mac" src="https://img.shields.io/badge/Download%20for%20Mac-DMG%20%C2%B7%2022%20MB-ef741d?style=for-the-badge&logo=apple&logoColor=white"></a></p>

![Xiaomi C701 and Mi 360° on macOS](assets/home.png)

*Demo dashboard with AI-generated rooms and fictional events. The app interface is in Russian.*

**Камеры Mi** is an independent Mac app for Xiaomi Home (Mi Home) users. It is not affiliated with Xiaomi.

## Download and install

1. [Download the arm64 DMG](https://github.com/n1k0lay/xiaomi-camera-viewer-macos/releases/download/v0.1.8/MiCameras-0.1.8-arm64.dmg) for Apple Silicon (M1 or later). Requires macOS 15 or later.
2. Drag **Камеры Mi** to Applications, eject the disk image, then launch the app.
3. The app is locally signed and has not been notarized by Apple. If macOS cannot verify the developer, check the source of your download and follow [Apple’s instructions](https://support.apple.com/en-us/102445) if you trust the app.
4. Connect your Mac to the cameras’ local network, allow local network access and sign in with the same account and home region you use in Xiaomi Home.

go2rtc and FFmpeg are bundled. The app saves your Xiaomi session in macOS Keychain. It does not save your password.

## Supported Xiaomi cameras

| Camera | Model ID | Live resolution tested |
| --- | --- | --- |
| Xiaomi Smart Camera C701 | `chuangmi.camera.079ae2` | 3840 × 2160 (4K) |
| Mi 360° | `chuangmi.camera.029a02` | 2304 × 1296 |

The app currently selects one camera per supported model. Check the model ID, since several Xiaomi cameras share a retail name.

## Monitoring while you work

- The audio waveform in floating windows uses less CPU. Video stays at its original resolution, so expanding the window keeps the camera connected. Network usage stays the same.
- If video falls behind after a pause or network interruption, the player automatically skips ahead to a more recent frame. Playback speed and resolution stay the same.
- Home now stacks the two cameras by default. Choose Side by Side in the toolbar to see recent events below the feeds. The app remembers your choice.
- Camera cards group pop-out, AirPlay and full screen at the top right. Pan and tilt, microphone and sound sit at the bottom right.
- Full-screen controls fade in place and stay visible while the pointer is over them.
- Experimental push-to-talk for C701 and Mi 360°. After granting microphone access, hold the button again and wait for the red indicator. Release to stop. Playback through the camera speakers has not yet been verified.
- **Picture-in-picture windows** keep one or both cameras above other apps. Drag a window to the side to tuck it away.
- Drag an edge or corner to resize a floating window while preserving the video aspect ratio. The cursor shows the resize direction. Drag the center to move the window.
- At every floating window size, controls and camera names hide when the pointer leaves. In the narrowest windows, hovering reveals only the buttons.
- **Sound indicators** show changes in volume even when playback is muted.
- **Pan and tilt controls** let you adjust each camera without reaching for your phone.
- **Event history and notifications** use the Xiaomi Home event log. With notifications enabled, the app checks every 20 seconds while running. Alerts can be delayed.
- **Menu bar status** shows whether video is streaming. Closing the main window keeps monitoring active. Press ⌘Q to quit.

## Updates

Fixed restart after updates. Starting with 0.1.8, the app closes its camera sessions and exits before the new version opens its window.

Your previous version handles the upgrade to 0.1.8. If its window stays open after installation, quit with ⌘Q and reopen Камеры Mi from Applications.

On 0.1.4 or later, open Settings → Check for Updates (Настройки → Проверить обновления). For older versions, download the DMG and replace the app manually.

## First launch

Gatekeeper may ask you to confirm the locally signed app. Local network access is required for video and camera controls. Xiaomi may request a verification code or CAPTCHA. macOS Keychain protects the saved session. Notifications and launch at login are optional.

## Components

[go2rtc 1.11.0](https://github.com/AlexxIT/go2rtc) · [FFmpeg 9.1](https://ffmpeg.org/) (LGPL 2.1+) · [FFmpeg source & build script](https://github.com/n1k0lay/xiaomi-camera-viewer-macos/releases/download/v0.1.8/FFmpeg-9.1-source.tar.gz) · [Third-party notices](THIRD-PARTY-NOTICES.txt)
