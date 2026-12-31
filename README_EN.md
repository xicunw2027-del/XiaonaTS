<div align="center">

<img src="assets/ic_launcher_app.png" alt="XiaonaTS Logo" width="96" height="96" />

# XiaonaTS — Lightweight Offline Voice Wake Assistant for Android Car Headunits

**Offline wake-word (`你好小娜`) → Hands-free Amap Auto (高德地图车机版) navigation for TS18 / FYT / legacy Android 7.0+ headunits.**

[![Latest Release](https://img.shields.io/github/v/release/xicunw2027-del/XiaonaTS?color=0066FF&style=flat-square)](https://github.com/xicunw2027-del/XiaonaTS/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/xicunw2027-del/XiaonaTS/total?color=16C767&style=flat-square)](https://github.com/xicunw2027-del/XiaonaTS/releases)
[![Android 7.0+](https://img.shields.io/badge/Android-7.0%2B%20(API%2024%2B)-3DDC84?style=flat-square)](https://github.com/xicunw2027-del/XiaonaTS/releases/latest)

[简体中文](README.md) | **English** | [Official Website](https://donen.cn/XiaonaTS/) | [Changelog](CHANGELOG.md)

</div>

---

## Overview

**XiaonaTS (小娜语音助手)** is a compact (~13–14 MB), free voice wake-word assistant purpose-built for aftermarket Android car headunits (**TS18, TS10, FYT UIS7862 / UIS8581, Dingwei, Zhangxun**, and legacy 4-core Android 7.0+ headunits) paired with **Amap Auto (高德地图车机版)**.

> **Notice**: This is the official public release & documentation repository. Only compiled APK binaries and guides are distributed here; source code is closed.

## Key Features

- **Offline Wake-Word Engine**: Local ONNX wake-word detection (`你好小娜`) with low CPU usage and zero dependency on missing OEM speech services.
- **Hands-Free Amap Auto Control**: Search destinations, select results by voice (`第一个` / `第二个` / `第三个`) to launch direct coordinate navigation without touching the screen.
- **Rich Navigation Voice Commands**: Go home (`回家`), go to work (`去公司`), add nearest gas station along route (`沿途加油站`), clear waypoints (`删除途经点`), refresh route (`刷新路线`), start/stop navigation.
- **Multi-Amap Detection**: Automatically detects multiple installed Amap variants and lets you pick the target navigation app.
- **Dual-ABI & Android 7.0+ Support**: Separate `arm64-v8a` (64-bit) and `armeabi-v7a` (32-bit) builds, boot auto-start, mic-conflict auto-retry, and customizable floating wake button (`Small / Medium / Large`).
- **Built-in HTTPS Auto-Updater**: Automatic SHA-256 verified updates over HTTPS.

## Download (`v0.1.77-map`)

- **64-bit (`arm64-v8a`, recommended for most 8-core headunits)**: [Download APK](https://github.com/xicunw2027-del/XiaonaTS/releases/latest/download/XiaonaTS-v0.1.77-map-arm64-v8a.apk)
- **32-bit (`armeabi-v7a`, for older 4-core / Android 7 headunits)**: [Download APK](https://github.com/xicunw2027-del/XiaonaTS/releases/latest/download/XiaonaTS-v0.1.77-map-armeabi-v7a.apk)
- **Official Mirror**: [https://donen.cn/XiaonaTS/](https://donen.cn/XiaonaTS/)

## Documentation & Support

- Chinese User Guide & Troubleshooting: [docs/GUIDE.md](docs/GUIDE.md)
- Report Headunit Compatibility / Bugs: [GitHub Issues](https://github.com/xicunw2027-del/XiaonaTS/issues)
- Contact: QQ `6477078`
