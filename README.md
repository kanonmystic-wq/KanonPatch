# 🟦 KanonPatch

### Android APK Patcher & Signature Bypass Engine

**Patch. Modify. Take Control.**

An all-in-one Android APK modification toolkit.

---

## ✦ Overview

**KanonPatch** is an Android-based APK patching tool designed to bring advanced APK modification capabilities directly to your device — no PC required.

Built with multiple hooking and interception technologies, KanonPatch provides a unified environment for APK patching, payload injection, and signature verification research.

With **four independent engines**, KanonPatch offers different approaches to handling application protections, from standard Java-level verification to advanced native interception.

## ⚡ Core Features

### 01. Java / ART Engine

- Java-level signature verification bypass.
- `IPackageManager` proxy implementation.
- ARM64 & x86 architecture support.

### 02. ShadowHook Engine

- Native function hooking.
- File and memory map interception.
- Designed for light and standard application protections.
- ARM64 support.

### 03. Seccomp SVC Engine

- System call interception.
- BPF-based filtering.
- SIGSYS signal handler.
- File-level interception (Stage 1).
- ARM64 support.

### 04. StealthSVC Engine — NEW

- Fourth independent engine introduced in v1.2.0.
- Seccomp-based interception with additional stealth techniques.
- Advanced protection handling (Stage 2).
- Early startup hook injection.
- Original signature spoofing.
- Isolated execution path to avoid interfering with other engines.
- Designed as an alternative when standard SVC is unsuccessful.
- ARM64 support.

---

## 🚀 What's New in v1.2.0

A major update introducing a new engine, expanded protection compatibility, and important stability improvements.

**NEW — StealthSVC Engine**

The fourth independent engine joins Java / ART, ShadowHook, and Seccomp SVC, introducing an additional approach for applications with more aggressive protection mechanisms.

**Commercial Packer Support**

Expanded support for applications protected by commercial packers, including:

- SecNeo / Bangcle
- Alibaba / AliProtect
- Tencent Legu
- AppSealing
- Zimperium zDefend

**Engine Improvements**

- Isolated Engine Paths — each engine operates independently.
- Accurate Signature Spoofing — StealthSVC presents the original signature instead of the patched signature.
- Early Startup Hook Injection — hooks are applied earlier in the target application's startup process.
- Built-in Engine Guide Popup — an in-app reference to help users understand engine selection.

**Bug Fixes & Stability**

- Fixed `SIGABRT` launch crashes on protected applications.
- Fixed `resource not found` errors involving raw media assets, including `.mp3` files.
- Improved compatibility with protected applications.

---

## 🛡️ Supported Protections & Engine Guide

KanonPatch provides three native engine levels for different protection scenarios.

### 01. ShadowHook — Light / Standard

Designed for light and standard protection mechanisms.

Supported protections:

- 360 Jiagu (Qihoo)
- Baidu AppProtect
- Bangcle (SecShell)
- DexProtector (Standard / Non-RASP)
- DexGuard (DEX-level)
- Java signature checks via PackageManager

### 02. Seccomp SVC — Stage 1

File-level interception using Seccomp.

Supported protections:

- SecNeo (Bangcle)
- Alibaba / AliProtect
- Tencent Legu (VMP)
- Ijiami
- NetEase Yidun
- Naga (ChaosVMP)
- AppSealing
- Zimperium zDefend

### 03. StealthSVC — Stage 2

Advanced Seccomp + Stealth interception.

**Recommended only when standard SVC fails.**

Supported protections:

- SecNeo (Bangcle)
- Alibaba / AliProtect
- Tencent Legu (VMP)
- AppSealing
- Zimperium zDefend

*Compatibility depends on the application's protection implementation and device environment. The engine guide is informational only; it does not automatically scan applications or change engine selection.*

---

## 🎨 Interface & Experience

- Miku Cyberpunk-inspired interface.
- English / Indonesian language toggle.
- Built-in engine selection guide.
- Clean and intuitive navigation.
- Four independent engines with isolated execution paths.

---

## 🔧 Compatibility

| Requirement | Support |
|:---|:---|
| Minimum Android | Android 9+ |
| ARM64 | Native engines supported |
| x86 | Java / ART engine |
| PC Required | No |

*Native engine availability depends on device architecture.*

## 📥 Download

**Get the latest version of KanonPatch:**

### [⬇️ Download Latest Release](../../releases)

KanonPatch is completely free to use.

Development and maintenance will continue with a focus on expanding engine capabilities, improving compatibility, and delivering a more stable experience.

---

## 📱 Screenshots

| | |
|:---:|:---:|
| ![KanonPatch Screenshot 1](https://github.com/user-attachments/assets/ff3e0490-9a96-43ab-8396-6bbbe9be20e9) | ![KanonPatch Screenshot 2](https://github.com/user-attachments/assets/28dfcc52-9a88-451c-a256-2304c8291a99) |
| ![KanonPatch Screenshot 3](https://github.com/user-attachments/assets/59a3adca-7375-4042-9757-0921db204878) | ![KanonPatch Screenshot 4](https://github.com/user-attachments/assets/4aa6d7ea-edba-45a7-8289-ab98711cbd77) |
| ![KanonPatch Screenshot 5](https://github.com/user-attachments/assets/f4f15d2d-7baf-42cc-9d2d-0623f2b0d01b) | |

---

## ⚠️ Disclaimer

KanonPatch is provided for educational purposes and authorized security research only.

Users are responsible for ensuring that their activities comply with applicable laws and the terms of service of the applications they modify.

---

## 💬 Contact & Support

Have questions, suggestions, or want to support development?

- **Email:** [kanonmystic@gmail.com](mailto:kanonmystic@gmail.com)
- **Sociabuzz:** [Support Kanon](https://sociabuzz.com/kanonmystic)

---

<p align="center">
  <b>KanonPatch</b>
  <br>
  <sub>Made with passion by Kanon Mystic ♡</sub>
</p>
