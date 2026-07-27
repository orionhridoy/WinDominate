<div align="center">

<img src="assets/logo.png" width="110" alt="WinDominate logo - free all-in-one portable Windows toolbox with Android companion app">

# WinDominate

### Take Control of Windows. Now on Android too.

**The modern portable Windows toolbox for Windows 10 and 11 - with a free Android companion app.**

File converter, auto clicker, VPN, LAN file sharing, installer builder, disk cleaner, app uninstaller and more - in a single portable Windows app that runs from any folder or USB stick. Pair it with the Android app to send files, browse your PC's drives and use the same VPN from your phone.

![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)
![Android 8+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![x64](https://img.shields.io/badge/arch-x64-blue)
![Portable](https://img.shields.io/badge/portable-no%20install-success)
![Privacy](https://img.shields.io/badge/telemetry-none-success)
![Free](https://img.shields.io/badge/price-free-brightgreen)

[Download](#-download) | [Windows tools](#-whats-inside-windows) | [Android app](#-whats-inside-android) | [Screenshots](#-screenshots) | [FAQ](#-faq)

<img src="assets/screenshots/01-home.png" width="850" alt="WinDominate home screen - all-in-one Windows toolbox with file converter, auto clicker, VPN, LAN file sharing, installer builder, disk cleanup and uninstaller">

</div>

---

## ⭐ Why WinDominate

Tired of installing ten different utilities, each with its own installer, updater and tray icon? **WinDominate** merges the essential Windows power tools into one clean, dark Fluent app - and the Android app puts the network tools in your pocket:

- 🚀 **Truly portable** - unzip and run. No installer, no .NET runtime, no admin rights, no registry pollution.
- 🔒 **Private by design** - 100% offline, no accounts, no telemetry, no cloud. Your files never leave your PC.
- 🎨 **One beautiful UI** - a dark Fluent shell on Windows, a Material 3 app on Android, consistent design in every tool.
- 🧰 **Nine real tools** - not stubs or web wrappers. Every module is a fully working engine bundled into the app.
- 📱 **Phone ↔ PC** - the Android app talks to the desktop app directly over your own Wi-Fi. No middleman server.
- 💾 **USB-stick friendly** - carry it anywhere; settings live in `%AppData%\WinDominate`, nothing is left behind on other machines.

If WinDominate saves you time, **give it a star** ⭐ - it helps others find it.

## 📥 Download

### 🪟 Windows

1. Download **`WinDominate-Portable-win-x64.zip`** from the [latest release](../../releases/latest).
2. Unzip it anywhere - Desktop, `C:\Tools`, or a USB drive.
3. Double-click **`WinDominate.exe`**. Done.

Works on **Windows 10 (1809+) and Windows 11**, x64. Nothing to install: the runtime is bundled and precompiled for fast cold starts. The only elevation prompt you will ever see is the VPN's one-time tunnel driver setup.

### 🤖 Android

1. Download **`WinDominate.apk`** from the [latest release](../../releases/latest).
2. Open it on your phone and allow installing from this source when Android asks.
3. Launch **WinDominate**. Done.

Works on **Android 8.0 (Oreo) and newer**, phones, tablets and foldables. Around 15 MB, no ads, no accounts, no tracking.

## 🧰 What's inside (Windows)

| Tool | What it does |
|------|--------------|
| 🔄 **Converter** | Convert images, audio, video, archives and data files with precise size and quality control. Batch file conversion powered by a bundled FFmpeg engine. |
| 🖱️ **Task Automation** | Auto clicker and macro recorder: clicks, mouse drags, key presses, editable per-step delays, loops by count or duration, global hotkeys. |
| ⏻ **Shutdown Timer** | Schedule shutdown, restart or sleep with a live countdown and cancel window. |
| 🛡️ **Premium VPN** | Encrypted VPN client with worldwide locations. Activate with a license key; configs are held in memory only - never written to disk. |
| 📡 **File Share** | Direct PC-to-PC and PC-to-phone file transfer over your LAN with automatic peer discovery. No cloud, no size limits. |
| 💽 **LAN Drives** | Dual-pane network file manager: browse another PC's drives and copy files both ways. AES-GCM encrypted, password protected, transfer queue with pause/resume, thumbnails, whole-drive copy. |
| 📦 **Installer Build** | Turn any app folder into a professional single-file `setup.exe` with shortcuts and an uninstaller. |
| 🧹 **Disk Cleanup** | Scan and remove temp files, caches, logs and other reclaimable junk by category. |
| 🗑️ **Uninstall Apps** | List installed programs, run their uninstallers and sweep leftover files and registry entries - with restore point and registry backup. |

## 📱 What's inside (Android)

| Tool | What it does |
|------|--------------|
| 📡 **Share** | Send and receive files with your PC or another phone over Wi-Fi. Devices find each other automatically; incoming files are sorted into Pictures, Movies, Music or Download. |
| 💽 **PC Drives** | Browse the drives of any PC running WinDominate. Download, upload, rename, delete and create folders - all end-to-end encrypted and password protected. |
| ✨ **Convert** | Convert images (JPEG, PNG, WebP) with quality and size control, and transcode audio/video with your phone's hardware encoder - no giant codec download. |
| 🛡️ **VPN** | The same Nova VPN, same license key, same server list as the desktop app - running on the official WireGuard engine. |
| ⚙️ **Settings** | System / Light / Dark / **AMOLED** themes, Android 12+ dynamic colour, hidden-file visibility, delete confirmation and keep-screen-awake during transfers. |

The Android app is built entirely with **Jetpack Compose** and **Material 3**: rounded cards, spring animations, a bottom bar on phones that becomes a navigation rail on tablets and foldables, and a proper adaptive light/dark/AMOLED theme.

## 🔗 Better together

| Together they do this | How |
|---|---|
| **Phone → PC file transfer** | Both apps broadcast on the same LAN discovery channel and appear in each other's device list within seconds. |
| **PC → phone file transfer** | Send from the desktop File Share page; the phone receives automatically and files land in the right gallery folder. |
| **Browse your PC from bed** | The phone's PC Drives tab is a full client for the desktop's LAN Drives share - password protected, AES-256-GCM encrypted, with optional per-device approval. |
| **One VPN license** | Activate on the PC, activate on the phone with the same key. Server configs are fetched on demand and never written to storage on either device. |

Everything runs on **your own network**. There is no WinDominate account, no relay server and no cloud storage anywhere in the chain.

## ⚖️ Windows vs Android

| Feature | 🪟 Windows | 🤖 Android |
|---|:---:|:---:|
| File Share (LAN transfer) | ✅ | ✅ |
| LAN Drives / PC Drives | ✅ host + client | ✅ client |
| Premium VPN | ✅ | ✅ |
| Converter | ✅ images, audio, video, archives, data | ✅ images, audio, video |
| Task Automation (auto clicker) | ✅ | ➖ |
| Shutdown Timer | ✅ | ➖ |
| Installer Build (`setup.exe`) | ✅ | ➖ |
| Disk Cleanup | ✅ | ➖ |
| Uninstall Apps | ✅ | ➖ |

➖ = not applicable on Android (these are Windows-only capabilities).

## 📸 Screenshots

| | |
|:---:|:---:|
| ![File converter for Windows - convert images, audio, video with quality and target size control](assets/screenshots/02-converter.png) | ![Auto clicker and macro recorder for Windows with per-step delays and global hotkeys](assets/screenshots/03-task-automation.png) |
| **Converter** | **Task Automation** |
| ![VPN client for Windows with worldwide server locations](assets/screenshots/05-premium-vpn.png) | ![LAN file sharing - direct PC to PC file transfer over local network](assets/screenshots/06-file-share.png) |
| **Premium VPN** | **File Share** |
| ![Encrypted dual-pane network file manager - browse another PC's drives over LAN](assets/screenshots/07-lan-drives.png) | ![Setup.exe creator - turn any app folder into a professional installer](assets/screenshots/08-installer-build.png) |
| **LAN Drives** | **Installer Build** |
| ![Disk cleaner for Windows - remove temp files, caches and junk safely](assets/screenshots/09-disk-cleanup.png) | ![App uninstaller with leftover file and registry cleanup](assets/screenshots/10-uninstall-apps.png) |
| **Disk Cleanup** | **Uninstall Apps** |

<details>
<summary><b>More screenshots</b> (Shutdown Timer, Settings)</summary>
<br>

![Shutdown timer for Windows - schedule shutdown, restart or sleep with countdown](assets/screenshots/04-shutdown-timer.png)

![WinDominate settings - license, startup, minimize to tray and privacy options](assets/screenshots/11-settings.png)

</details>

## 🔒 Privacy

**100% offline by design.** No accounts, no telemetry, no analytics, no cloud - on either platform.

- Conversions run in isolated temp folders that are deleted afterwards.
- File Share and LAN Drives traffic never leaves your local network.
- VPN traffic is end-to-end encrypted, and server configs are held in memory only - never written to disk.
- On Windows, everything the app stores lives under `%AppData%\WinDominate` - delete that folder and the app folder, and WinDominate is completely gone.
- On Android, saved PC passwords and the VPN license are sealed with AES-256-GCM by a key that never leaves the phone's hardware keystore, and are excluded from cloud backup.

## ❓ FAQ

**Is WinDominate really portable?**
Yes. Unzip and run - no installer, no runtime to install, no admin rights needed. Delete the folder and it is gone.

**Does it work on Windows 10?**
Yes, Windows 10 version 1809 or newer, and all Windows 11 versions (x64).

**Windows SmartScreen warns me on first run. Why?**
The build is a new, unsigned release, so SmartScreen has not seen it yet. Click "More info" and then "Run anyway". The zip you download from the Releases page is the exact build published here.

**Is my data uploaded anywhere?**
No. All tools work offline. File transfers are LAN-only. The only network features are the ones you explicitly use (VPN, File Share, LAN Drives).

**Why does the VPN ask for administrator permission?**
Installing the WireGuard tunnel driver requires elevation once. Nothing else in WinDominate needs admin rights.

**Can I put it on a USB stick?**
Absolutely - that is exactly what it is built for.

**Do I need the PC app to use the Android app?**
Only for Share and PC Drives, which talk to a PC. Convert and VPN work on the phone by themselves.

**Why is the Android app not on Google Play?**
It is distributed here as a direct APK so it stays free, ad-free and unrestricted. Download it from the Releases page and allow installing from this source when Android asks.

**Why does the Android app ask for VPN permission?**
Android requires explicit consent before any app can route traffic through a tunnel. You are asked once, by the system, the first time you connect.

**My phone and PC cannot see each other. What now?**
Make sure both are on the same Wi-Fi, then check Windows Firewall - the desktop File Share page has a one-click **Fix network access** button. Router "AP isolation" and guest networks also block device-to-device traffic, and a Windows network profile set to *Public* stops discovery regardless of firewall rules.

**Which Android versions are supported?**
Android 8.0 (Oreo) through the latest release, on phones, tablets and foldables, in portrait or landscape.

---

<div align="center">

**WinDominate** - developed by [Orion Hridoy](https://facebook.com/orion.hridoy)

*file converter | video converter | audio converter | image converter | auto clicker | macro recorder | mouse automation | shutdown timer | VPN client | WireGuard VPN | LAN file sharing | PC to PC file transfer | phone to PC file transfer | android file transfer | network file manager | setup.exe creator | installer maker | disk cleaner | junk file remover | app uninstaller | portable apps | free Windows tools | android toolbox | Material 3 | Windows 10 | Windows 11 | Android*

</div>
