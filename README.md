# Puremize

[![Latest Release](https://img.shields.io/github/v/release/savetysen/puremize-releases?style=for-the-badge&color=a855f7)](https://github.com/savetysen/puremize-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D6?style=for-the-badge&logo=windows)](https://github.com/savetysen/puremize-releases/releases/latest)
[![Open Source](https://img.shields.io/badge/Open%20Source-100%25-22c55e?style=for-the-badge)](#)

A lightweight, **open-source** Windows optimizer and game launcher built with Rust & Tauri.

I built Puremize because most Windows optimizers are closed-source black boxes that bloat your system with background services, blindly break things like Riot Vanguard or laptop thermals, or eat way too much RAM just sitting open. Puremize is transparent, runs **100% offline**, and has zero telemetry.

👉 **[Download Latest Release (v1.3.0)](https://github.com/savetysen/puremize-releases/releases/latest)**

---

## What it does

- **Smart Optimization:** Scans your hardware (laptop vs. desktop, GPU, RAM), installed Steam games, and active anti-cheats locally. It automatically skips tweaks that would overheat laptops or break Riot Vanguard, and tells you why.
- **Custom Power Plans:** Generates and switches to a `Puremize Smart` power plan based on your machine so you don't have to mess with `powercfg` manually.
- **Game Library & Pre-Launch Boost:** Auto-scans Steam games (or add any `.exe`). Applies temporary boosts when you launch a game (0.5ms timer, NVIDIA `.nip` profile, DNS flush, pause Wallpaper Engine) and reverts them when you close it.
- **System Tools:** Real-time hardware monitor, NVIDIA WHQL driver fetcher (last 15 versions), DNS ping benchmark/switcher, debloater, and startup manager.
- **Restore Points:** Creates a Windows System Restore Point before touching anything, so you can always roll back.
- **Discord RPC:** Optional status display on Discord.

## Why it's safe & lightweight

- **No kernel drivers:** Doesn't bundle WinRing0 or any vulnerable drivers. Safe to use alongside Riot Vanguard, EAC, and BattlEye.
- **Low RAM footprint:** Built with Tauri/Rust. Pauses polling and trims working-set memory automatically when minimized.
- **No background bloat:** Doesn't install hidden services or track your data.

## Tested On

Puremize is primarily developed and daily-driven on:
- **Laptop:** MSI Cyborg 15 A13V
- **CPU:** 13th Gen Intel Core i7-13620H
- **GPU:** NVIDIA GeForce RTX 4060 Laptop GPU (8GB, 45W TGP) + Intel UHD Graphics
- **RAM:** 16GB DDR5
- **Storage:** 512GB NVMe SSD (Micron 2400E)
- **OS:** Windows 11 Pro (Tiny11 + SynergyOS)

> **Note on performance:** Results will vary depending on your specific PC or laptop hardware, thermal headroom, and current Windows setup (stock Windows vs. custom/debloated builds like Tiny11/SynergyOS). Some tweaks may give a noticeable boost on one machine while making little difference on another—that's why Smart Optimization and System Restore Points are built in.

> **Note on performance:** Results will vary depending on your specific PC or laptop hardware, thermal headroom, and current Windows state. Some tweaks may give a noticeable boost on one setup while making little difference on another—that's why Smart Optimization and System Restore Points are built in.

## Install

1. Grab `Puremize_1.3.0_x64-setup.exe` from the [Releases](https://github.com/savetysen/puremize-releases/releases/latest) page.
2. Run the installer and open Puremize (it will ask for Admin rights to apply system tweaks).
3. Head to **Performance** and hit **Smart Optimize** if you want a quick, safe baseline setup.

*Note: Puremize has a built-in auto-updater, so you won't need to manually re-download future releases.*

## Requirements

- Windows 10 / 11 (64-bit)
- Microsoft Edge WebView2 (already pre-installed on Windows 11 and most Windows 10 builds)
- Administrator privileges

## Notes

This repo only hosts the compiled releases and auto-updater files for Puremize. Always keep System Restore Point enabled before applying tweaks.
