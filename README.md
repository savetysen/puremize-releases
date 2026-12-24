<div align="center">

# Puremize

**Lightweight, Anti-Cheat Safe Windows System Optimizer & Game Launcher**

[![Latest Release](https://img.shields.io/github/v/release/savetysen/puremize-releases?style=for-the-badge&color=a855f7)](https://github.com/savetysen/puremize-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D6?style=for-the-badge&logo=windows)](https://github.com/savetysen/puremize-releases/releases/latest)
[![License](https://img.shields.io/badge/Distribution-Freeware-22c55e?style=for-the-badge)](#)

*Built with Rust & Tauri for ultra-low RAM usage, zero background bloat, and safe hardware-aware PC tuning.*

[Download Latest (v1.3.0)](https://github.com/savetysen/puremize-releases/releases/latest) • [Changelog](https://github.com/savetysen/puremize-releases/releases)

</div>

---

## Overview

**Puremize** is a minimalist, high-efficiency Windows optimization utility designed for gamers, laptops, and everyday power users. Unlike generic tweaking scripts that blindly apply risky registry edits, Puremize analyzes your actual hardware, installed games, and workflow **100% offline**—applying only what is safe and effective for your specific machine.

## Key Features

### Smart Optimization
* **100% Offline Behavioral & Hardware Profiling:** Detects Laptop vs. Desktop, RAM capacity, GPU vendor, active Anti-Cheat services (e.g., Riot Vanguard), Steam playtime, and developer/creator tools in under a second—with zero background daemons.
* **Transparent Safety Guards:** Automatically skips heat-heavy tweaks on laptops and avoids breaking Riot Vanguard, Bluetooth devices, or work tools, clearly explaining why each item was skipped.
* **Smart Power Plan Generator:** Evaluates your setup and automatically generates & activates a tailored `Puremize Smart` Windows power plan balancing responsiveness and thermals.
* **Automatic Restore Point:** Built-in one-click System Restore Point creation before applying changes so you can roll back anytime.

### Game Library & Pre-Launch Booster
* **Auto Steam Scan & Custom `.exe` Support:** Manage and launch all your games from one clean interface.
* **Pre-Launch Optimizations:** Automatically applies safe boosts when launching a game (0.5ms System Timer, NVIDIA `.nip` competitive profile, DNS flush, temporary Wallpaper Engine pause) and restores everything when you exit.
* **Auto Pre-Launch Sync:** Smart Optimization automatically configures the safest pre-launch switches for your hardware.

### System & Hardware Tools
* **Real-Time Dashboard:** Monitor CPU, RAM, Disk, Network, and GPU usage & thermals (with built-in Stuck-Sensor Guard for laptops).
* **NVIDIA & System Driver Manager:** Fetch official WHQL Game Ready drivers (up to the last 15 versions) and check Windows Update driver status.
* **Network & DNS Switcher:** Benchmark DNS latency, switch DNS providers, and run one-click network repairs.
* **Debloater & Startup Manager:** Clean up unwanted pre-installed apps, junk files, and startup bloat.
* **Discord Rich Presence:** Optional live status display on your Discord profile.

---

## Safety & Performance First

* **100% Anti-Cheat Safe:** Puremize does **not** bundle any vulnerable kernel drivers (no WinRing0) and respects Riot Vanguard, Easy Anti-Cheat, and BattlEye.
* **Zero Background Overhead:** No telemetry, no cloud tracking, and no idle background services. Minimizing Puremize automatically pauses UI polling and trims working-set memory.
* **Modern Dark Glass UI:** Clean, distraction-free interface supporting Dark, Glass, and Light themes with bilingual (EN/TH) support.

---

## Download & Installation

1. Go to the **[Latest Release](https://github.com/savetysen/puremize-releases/releases/latest)** page.
2. Download `Puremize_1.3.0_x64-setup.exe`.
3. Run the installer and launch **Puremize** (Administrator privileges are requested automatically to apply system optimizations).
4. *(Recommended)* Open the **Performance** tab and click **Smart Optimize** for a safe, one-click setup tailored to your PC.

> **Auto-Updater:** Puremize checks for new releases silently on startup and lets you update directly inside the app.

---

## System Requirements

* **OS:** Windows 10 or Windows 11 (64-bit)
* **Runtime:** Microsoft Edge WebView2 Runtime (pre-installed on Windows 11 and modern Windows 10)
* **Privileges:** Administrator access (required for power plans, registry tweaks, and restore points)

---

## Disclaimer

This repository hosts official compiled releases and auto-updater manifests for Puremize. Always create a System Restore Point (enabled by default in Smart Optimize) before modifying system settings.
