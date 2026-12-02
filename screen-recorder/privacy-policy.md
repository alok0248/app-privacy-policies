# Privacy Policy — Screen Recorder

**Effective date:** December 2, 2026
**App:** Screen Recorder (package `com.screenrecorder.pro`)
**Developer:** Alok (`alok0248`)
**Contact:** alok0248@users.noreply.github.com

This privacy policy applies to the Android application "Screen Recorder" (the "App"). By installing or using the App you agree to this policy.

## Summary

- Screen Recorder runs **entirely on your device**. Recordings, screenshots, and settings are stored locally on your phone and are never uploaded to us.
- The App has **no user accounts**, no cloud sync, and no analytics or advertising SDKs.
- The App collects **no personal information** and transmits nothing to the developer.
- Permissions are requested only to perform recording/screenshot features you trigger.

## Data the App handles

| Data | Where it lives | Shared with anyone? |
|---|---|---|
| Screen recordings (video) | Device storage (Movies/ScreenRecorder or chosen folder) | No — only you, via Android's share sheet if you choose |
| Screenshots | Device storage (Pictures/ScreenRecorder or chosen folder) | No |
| App settings (resolution, bitrate, codec, theme, etc.) | On-device SharedPreferences | No |
| Recording metadata (duration, file path) | On-device only | No |

The App does **not** collect, store, or transmit names, email addresses, phone numbers, location, contacts, or any identifiers. There is no account system and no server operated by us.

## Permissions and why they are needed

- **RECORD_AUDIO** — captures microphone audio when you enable the "record audio" option in a recording. Audio is written into the recording file on your device only.
- **FOREGROUND_SERVICE / FOREGROUND_SERVICE_MEDIA_PROJECTION / FOREGROUND_SERVICE_DATA_SYNC** — keeps the recording/screenshot service alive in the foreground while you record, as required by Android for screen capture.
- **POST_NOTIFICATIONS** — shows the persistent recording notification with stop/pause controls (Android 13+).
- **SYSTEM_ALERT_WINDOW** ("display over other apps") — draws the floating control bubble ("floatie") so you can stop/pause a recording without leaving the app you are recording.
- **WAKE_LOCK** — keeps the CPU awake during a recording so frames are not dropped.
- **RECEIVE_BOOT_COMPLETED** — restores scheduled/quick-settings tile state after a reboot (no auto-recording).
- **READ_MEDIA_VIDEO / READ_MEDIA_IMAGES** (Android 13+) and legacy **READ/WRITE_EXTERNAL_STORAGE** (older Android) — lets you browse, play, and manage recordings/screenshots you created, and save output files.
- **Microphone feature** is declared optional (`android:required="false"`); the App works without a microphone.

## Third-party services

The App does not integrate any third-party analytics, advertising, crash-reporting, or tracking SDK. The only third-party code is the standard AndroidX / Jetpack / Media3 / Coil / Kotlin libraries shipped with the App, which run locally and do not send data to us.

## Children's privacy

The App is not directed to children under 13 and does not knowingly collect data from them. If you believe a child has provided data, contact us and we will assist.

## Data retention and deletion

Because all data stays on your device, you control retention: delete recordings/screenshots from your gallery or file manager, or uninstall the App (which removes settings). Uninstalling removes on-device settings; recordings you saved to shared storage remain until you delete them.

## Security

Recordings are written to standard Android media storage protected by your device's lock screen and OS permissions. No data is transmitted, so there is no network attack surface from the App.

## Changes to this policy

We may update this policy. The effective date above will change and the new version will be posted at the same URL. Continued use after an update constitutes acceptance.

## Contact

Questions about this policy: open an issue at https://github.com/alok0248/app-privacy-policies or email alok0248@users.noreply.github.com.