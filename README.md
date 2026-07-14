<div align="center">

<img src="assets/logo.png" width="110" alt="WinDominate logo - free all-in-one portable Windows toolbox">

# WinDominate

### Take Control of Windows.

**The modern portable Windows toolbox for Windows 10 and 11.**

File converter, auto clicker, VPN, LAN file sharing, installer builder, disk cleaner, app uninstaller and more - in a single portable Windows app that runs from any folder or USB stick.

![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)
![x64](https://img.shields.io/badge/arch-x64-blue)
![Portable](https://img.shields.io/badge/portable-no%20install-success)
![Privacy](https://img.shields.io/badge/telemetry-none-success)
![Free](https://img.shields.io/badge/price-free-brightgreen)

[Download](#-download) | [Screenshots](#-screenshots) | [Tools](#-whats-inside) | [FAQ](#-faq)

<img src="assets/screenshots/01-home.png" width="850" alt="WinDominate home screen - all-in-one Windows toolbox with file converter, auto clicker, VPN, LAN file sharing, installer builder, disk cleanup and uninstaller">

</div>

---

## ⭐ Why WinDominate

Tired of installing ten different utilities, each with its own installer, updater and tray icon? **WinDominate** merges the essential Windows power tools into one clean, dark Fluent app:

- 🚀 **Truly portable** - unzip and run. No installer, no .NET runtime, no admin rights, no registry pollution.
- 🔒 **Private by design** - 100% offline, no accounts, no telemetry, no cloud. Your files never leave your PC.
- 🎨 **One beautiful UI** - a single dark Fluent shell with a navigation rail, Mica backdrop on Windows 11, consistent design in every tool.
- 🧰 **Nine real tools** - not stubs or web wrappers. Every module is a fully working engine bundled into the app.
- 💾 **USB-stick friendly** - carry it anywhere; settings live in `%AppData%\WinDominate`, nothing is left behind on other machines.

If WinDominate saves you time, **give it a star** ⭐ - it helps others find it.

## 📥 Download

1. Download **`WinDominate-Portable-win-x64.zip`** from the [latest release](../../releases/latest).
2. Unzip it anywhere - Desktop, `C:\Tools`, or a USB drive.
3. Double-click **`WinDominate.exe`**. Done.

Works on **Windows 10 (1809+) and Windows 11**, x64. Nothing to install: the runtime is bundled and precompiled for fast cold starts. The only elevation prompt you will ever see is the VPN's one-time tunnel driver setup.

## 🧰 What's inside

| Tool | What it does |
|------|--------------|
| 🔄 **Converter** | Convert images, audio, video, archives and data files with precise size and quality control. Batch file conversion powered by a bundled FFmpeg engine. |
| 🖱️ **Task Automation** | Auto clicker and macro recorder: clicks, mouse drags, key presses, editable per-step delays, loops by count or duration, global hotkeys. |
| ⏻ **Shutdown Timer** | Schedule shutdown, restart or sleep with a live countdown and cancel window. |
| 🛡️ **Premium VPN** | Encrypted VPN client with worldwide locations. Activate with a license key; configs are held in memory only - never written to disk. |
| 📡 **File Share** | Direct PC-to-PC file transfer over your LAN with automatic peer discovery. No cloud, no size limits. |
| 💽 **LAN Drives** | Dual-pane network file manager: browse another PC's drives and copy files both ways. AES-GCM encrypted, password protected, transfer queue with pause/resume, thumbnails, whole-drive copy. |
| 📦 **Installer Build** | Turn any app folder into a professional single-file `setup.exe` with shortcuts and an uninstaller. |
| 🧹 **Disk Cleanup** | Scan and remove temp files, caches, logs and other reclaimable junk by category. |
| 🗑️ **Uninstall Apps** | List installed programs, run their uninstallers and sweep leftover files and registry entries - with restore point and registry backup. |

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

**100% offline by design.** No accounts, no telemetry, no analytics, no cloud. Conversions run in isolated temp folders that are deleted afterwards. File Share and LAN Drives traffic never leaves your local network. VPN traffic is end-to-end encrypted. Everything the app stores lives under `%AppData%\WinDominate` - delete that folder and the app folder, and WinDominate is completely gone.

## ❓ FAQ

**Is WinDominate really portable?**
Yes. Unzip and run - no installer, no runtime to install, no admin rights needed. Delete the folder and it is gone.

**Does it work on Windows 10?**
Yes, Windows 10 version 1809 or newer, and all Windows 11 versions (x64).

**Windows SmartScreen warns me on first run. Why?**
The build is a new, unsigned release, so SmartScreen has not seen it yet. Click "More info" and then "Run anyway". The zip you download from the Releases page is the exact build published here.

**Is my data uploaded anywhere?**
No. All tools work offline. File transfers are LAN-only and encrypted. The only network features are the ones you explicitly use (VPN, File Share, LAN Drives).

**Why does the VPN ask for administrator permission?**
Installing the WireGuard tunnel driver requires elevation once. Nothing else in WinDominate needs admin rights.

**Can I put it on a USB stick?**
Absolutely - that is exactly what it is built for.

---

<div align="center">

**WinDominate** - developed by [Orion Hridoy](https://facebook.com/orion.hridoy)

*file converter | video converter | audio converter | image converter | auto clicker | macro recorder | mouse automation | shutdown timer | VPN client | LAN file sharing | PC to PC file transfer | network file manager | setup.exe creator | installer maker | disk cleaner | junk file remover | app uninstaller | portable apps | free Windows tools | Windows 10 | Windows 11*

</div>
