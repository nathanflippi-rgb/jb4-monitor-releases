# Advanced Logging Companion – downloads

This repository holds **downloadable builds only**. **There is no source code in this repository** — just this README and the compiled apps on the Releases page.

> **Disclaimer.** **Advanced Logging Companion** is an independent app. It is **not affiliated with, endorsed by, or associated with BMS (Burger Motorsports/JB4), Dragy, or Fuel-It.** Any issues or bugs must be reported with the in-app **Report an issue** button or by emailing nathanflippo662@gmail.com, not to those companies.

**Found a bug?** Use **Report an issue** in the app (Settings → About) or email [nathanflippo662@gmail.com](mailto:nathanflippo662@gmail.com). You can also open a GitHub Issue on this repo.

## Downloads (latest)

| Platform | Version | Release page | Direct download |
|---|---|---|---|
| Android | 0.6.9 | [v0.6.9-android](https://github.com/nathanflippi-rgb/jb4-monitor-releases/releases/tag/v0.6.9-android) | [AdvancedLoggingCompanion-0.6.9.apk](https://github.com/nathanflippi-rgb/jb4-monitor-releases/releases/download/v0.6.9-android/AdvancedLoggingCompanion-0.6.9.apk) |
| iPhone (Advanced Logging Companion) | 0.6.10 | [v0.6.10-ios](https://github.com/nathanflippi-rgb/jb4-monitor-releases/releases/tag/v0.6.10-ios) | [AdvancedLoggingCompanion-0.6.10.ipa](https://github.com/nathanflippi-rgb/jb4-monitor-releases/releases/download/v0.6.10-ios/AdvancedLoggingCompanion-0.6.10.ipa) |

All releases: https://github.com/nathanflippi-rgb/jb4-monitor-releases/releases

Android 0.6.9 (**Advanced Logging Companion**) makes the Map gauge show the current map on the **JB4 Pro** adapter (the app now asks the Pro for the active map every ~5 s and after a map change). Nothing changes for the older Connect Kits or SPP adapters. Same signing key as 0.6.8, so it installs over it and keeps layouts. v0.6.8 stays available until 0.6.9 is tested.

iPhone 0.6.10 fixes the map buttons on the JB4 screen: the confirm is now inline (Switch / Cancel), a "Map n sent" message appears, and every map tap is logged. v0.6.9 and v0.6.8 stay available until it is tested.

Android 0.6.8 / 0.6.9 (**Advanced Logging Companion**) is built with **R8 minify + obfuscate + resource shrink** (harder to decompile). N Performance is now a built-in gauge layout in the layout picker (read-only; copy it to customize) instead of a bottom tab. The meth-not-spraying flag checks that the trims and the IAT both drop once meth hits 100% at WOT, and says which one failed. Updating over 0.6.7 keeps layouts. Same signing key as 0.6.7, so it installs over it. Debug/dev builds are separate and unminified.

iPhone 0.6.8 keeps the Swift reflection metadata SwiftUI needs to draw the first screen. 0.6.2 through 0.6.7 stripped that metadata and opened to a black screen. The IPA has an ad-hoc signature so a sideload tool can re-sign it.

> **iPhone users:** the IPA is **not on the App Store and cannot be installed by tapping it in Safari.** It is **unsigned**, so iOS will refuse to open it until you **sign and install it yourself** with a free Apple ID using a sideload tool (ESign, Feather, AltStore, Sideloadly, or TrollStore). See [Install → iPhone](#iphone-unsigned-ipa-ios-15-or-newer) below.
> **Android users:** just download the APK and open it — no signing needed (see [Install → Android](#android-apk-sideload-android-80-or-newer)).

SHA-256 of the current files:
- `AdvancedLoggingCompanion-0.6.9.apk` — `2eda1e1504d0db265069b6cf6b5fe22124171b8e5d289dca328995fc6c332b9e`
- `AdvancedLoggingCompanion-0.6.10.ipa` — `a82e5968f13c656fab19b8c4667607c407f82788d031b4ec62f8f910fe4b87ad`
- `AdvancedLoggingCompanion-0.6.8.apk` — `e42a4a3c7d92cdf22e9b283e1212885a460ada09b6bbf24b4b3762ca88c168d8`
- `AdvancedLoggingCompanion-0.6.8.ipa` — `9656cb0de1c97d5388e3b7c94312e5e1b91c08265fe85b1622a29030eaa11371`

## What the app is

**Advanced Logging Companion** is a live-data gauge, logging and tuning companion for a car running a **JB4** tuner (built and tested around a 2022 Genesis G70 3.3T). It talks to your JB4's Bluetooth adapter directly over Bluetooth. **No JB4 account, login or licence is used or needed.**

## What it connects to

| Device | Android 0.6.9 | iPhone 0.6.10 | Notes |
|---|---|---|---|
| **JB4 Connect Kit** (legacy BLE adapter: R3, R3.6/R3.7, R3.8) | Yes | Yes | Auto-detects the kit generation, PIN (default 1234), auto-reconnect. |
| **JB4 Pro adapter** (advertises as `JB4PRO`) | Yes | Yes | Separate **Connect JB4 Pro** button. **Anything that writes to the JB4 is OFF by default on the Pro** until you tick **Allow writes on JB4 Pro**. |
| **Classic Bluetooth (SPP) JB4 adapters** | Yes | No | iPhones only allow Bluetooth LE for apps, so this can't exist on iOS. |
| **Fuel-It! ethanol analyzer** (Bluetooth) | Yes | Yes | Ethanol % and fuel temperature, with PIN verification and a shareable hex log. Read-only; the app never changes the analyzer's PIN, output mode, calibration or firmware. |
| **CANflex** (BMS flex-fuel kit, Bluetooth) | Yes | Yes | Read-only: ethanol % and fuel pressure, plus a probe/diagnostic screen. |
| **Dragy** GPS (Bluetooth) and generic BLE GPS / phone GPS | Yes | Yes | Used for speed in the timer and dyno ("prefer Dragy" option). Implemented from the Dragy's published Bluetooth behaviour; it is a speed source only. |

Bluetooth permissions are requested on first launch (Android: "Nearby devices"; iPhone: Bluetooth).

## What it can do

**Gauges and dashboard**
- Free-form, editable gauge dashboard: drag, resize, add/duplicate/remove gauges, multiple layouts (separate landscape layout), tab bar you can show/hide/reorder, auto-lock, gauge smoothing.
- 12 gauge styles (dials, bars, digital, sparkline, OEM-style sport/comfort, JB4 graph/dial, G70 dial/bar/MID), colours, warning zones, peak hold, units (speed, temperature, boost, AFR/λ, vacuum).
- Live channels from the JB4 (boost, RPM, speed, AFR, timing, etc.), plus **Ethanol %** and **Fuel Temp** when a Fuel-It! or CANflex is connected.
- Demo mode that simulates a drive, so you can try the app with no car.

**Logging and graphs**
- One-tap logging and armed **auto-log** (pedal trigger, pre/post roll, minimum speed, maximum length), 5/10/20 Hz, CSV files you can share.
- Live graph with freeze, zoom/pan and cursor readout; log replay with channel selection, peaks and export (CSV/PNG); issue-event markers (IAT, lean, knock, timing, boost drop/overshoot/under-target, wastegate, etc.).
- Import JB4 Mobile CSV logs and overlay them on your own logs.
- Raw hex log of every Bluetooth byte for troubleshooting.

**JB4 control** (these write to your tuner — see the safety note below)
- Map switching (maps 0–8), fault code read/clear, board/firmware info.
- **Auto-read from JB4 on connect** (optional checkbox under Read from JB4): loads Map 6 / user adjustments and E85/WMI after each successful connect.
- **Read from JB4**: reads the board's live settings first; nothing can be written until a full successful read.
- **Map 6 Custom and user-adjustment editor** (boost, fuel and duty tables, settings toggles, user adjustments) and an **E85 / WMI editor** (methanol, external output, ethanol options, methanol prime). Each write makes an automatic backup first, shows a diff, requires an "engine off, ignition on" confirmation, then reads back and verifies. Profiles save/load as files.
- Firmware screen can list and download/verify JB4 firmware. **Flashing firmware is disabled** in both apps.

**Performance tools**
- Performance timer (0–60, 0–100, 0–130, 60–130, ⅛ and ¼ mile, splits, history).
- Dyno: by-pull and live, with your own vehicle setup, JB4 log import and export.

**Other**
- Saved setups you can share between the Android and iPhone apps, orientation lock, keep-screen-on, full screen, splash screen, and a one-time "not affiliated" notice on first launch.
- Android only: a foreground service keeps the connection and logging alive with the screen off; logs are also copied to Downloads/JB4Monitor. On iPhone, background logging is best-effort, so keep the app open for a guaranteed log.


## Custom gauges

You can email a photo, screenshot, or sketch of the gauge layout you want and get back a setup file to import on your phone or AI box. Gauge setups can be exported and imported, so every device can use the same custom layout.

1. Email [nathanflippo662@gmail.com](mailto:nathanflippo662@gmail.com?subject=%5BCustom%20Gauge%5D) with a subject that **starts with** `[Custom Gauge]`, for example `[Custom Gauge] G70 landscape boost layout`.
2. Attach the photo, screenshot, or sketch, and in the email say:
   - which device it’s for (phone portrait, phone landscape, AI box / Carlinkit, or iPhone)
   - what you want on each gauge (boost, AFR, IAT, and so on)
   - what you connect (JB4, Dragy, Fuel-It, CANflex)
3. You’ll get a `.jb4setup` import file back by email. If you already have a setup you don’t want to lose, attach your exported `.jb4setup` file too and the new layout can be added into it.

**How to import**

- **Android:** open the attachment and choose Advanced Logging Companion, or go to **Settings** (the tab or the ⚙ button) → **Setups: save / load / share / import…** → **Import setup file…**, then tap **Load**. Loading first saves your current setup as an Auto-backup, then restarts the app.
- **iPhone:** go to **Settings** → **Setups: save / load / share / import…** → **Import setup file…**, then tap **Load**. You can also open **Setups (export / import)…** from the dashboard. Save your current setup first — the iPhone app does not auto-backup before loading.

Loading a setup replaces your current settings and layouts, which is why the backup step matters. To copy a layout you already made, use **Share** on that setup and import the file on your other device the same way.

## Safety

Writing to a tuner can affect how your engine runs. Only use the write features if you understand them, with the car parked, engine off and ignition on. Save a backup profile first. Writes to the JB4 Pro adapter are off until you turn them on and are less proven than the legacy Connect Kit. Use at your own risk.

## Install

### Android (APK sideload, Android 8.0 or newer)
1. On your phone, open the Android direct-download link above (or the Releases page) and download `AdvancedLoggingCompanion-0.6.9.apk`.
2. Open the file. If asked, allow your browser or file manager to **install unknown apps**.
3. Tap **Install**, then open the app and allow Bluetooth ("Nearby devices") and notifications.

Newer APKs from this page install over older ones (same signing key). If Android refuses an update, uninstall first (this clears app data).

### iPhone (unsigned IPA, iOS 15 or newer)

**You cannot install this app from the App Store, and you cannot install the IPA just by downloading or tapping it in Safari.** The IPA carries an ad-hoc signature so a sideload tool can re-sign it. iOS still only runs it after you sign it with a certificate you control. A free Apple ID is enough.

1. Download `AdvancedLoggingCompanion-0.6.10.ipa` from the iPhone direct-download link above (or the [Releases page](https://github.com/nathanflippi-rgb/jb4-monitor-releases/releases)). On the iPhone, save it to the Files app.
2. Install a sideload/signing tool and use it to sign and install the IPA with your free Apple ID:
   - **AltStore** or **Sideloadly** (signs with your Apple ID from a computer; AltStore can then refresh it automatically while the computer is on the same Wi-Fi)
   - **ESign** or **Feather** (on-device signers; you sign with your own certificate, or an Apple ID/developer certificate you set up in the tool)
   - **TrollStore** (only on iOS versions it supports; installs permanently without an Apple ID)
3. On first launch, tap **Allow** for Bluetooth. If iOS says the developer isn't trusted, go to Settings → General → VPN & Device Management and trust your own Apple ID profile.

**Free Apple ID limit:** apps signed with a free Apple ID (free Apple Developer account) normally **expire after about 7 days** and stop opening until you **re-sign / renew** them (AltStore can auto-refresh; others need you to sign again). A free Apple ID is also limited to about 3 sideloaded apps at a time. Paid Apple Developer accounts last about a year. TrollStore installs do not expire. Your app data and logs normally stay when you re-sign the same app.

## Source code

**No source code is published here or in the releases.** This repository only contains builds and this README.
