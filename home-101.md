# ⚡ Welcome to Arc Tracker Wiki

> **Arc Tracker** is a high-performance, 100% offline-first discipline and habit tracking ecosystem designed for the **Winter Arc** and **Summer Arc** challenges. Built with **Tauri 2.0**, **Vite**, and high-contrast glassmorphic interfaces for **Windows**, **macOS**, **Android**, and **iOS**.

---

## 🚀 Quick Navigation

- [📥 Download & Installation](#-download--installation)
  - [Android (.apk)](#android-apk)
  - [Windows & macOS Desktop](#windows--macos-desktop)
  - [iOS (iPhone & iPad)](#ios-iphone--ipad)
  - [Web Version](#web-version)
- [✨ Core Features](#-core-features)
  - [Daily RPG Habit Grading (S to F Ranks)](#daily-rpg-habit-grading-s-to-f-ranks)
  - [Continuous Background Screen Time Engine](#continuous-background-screen-time-engine)
  - [App Lockouts & YouTube Distraction Filter](#app-lockouts--youtube-distraction-filter)
  - [Hardware Profiler & 60 FPS Smooth Mode](#hardware-profiler--60-fps-smooth-mode)
  - [Cloud Sync & Data Migration](#cloud-sync--data-migration)
- [🔒 Privacy & Security Architecture](#-privacy--security-architecture)
- [🛠️ Developer Quickstart](#️-developer-quickstart)

---

## 📥 Download & Installation

### Android (.apk)
1. Head over to **[GitHub Releases](https://github.com/mayank-pixel-cell/mayank/releases)** or check the latest artifacts under **[Actions](https://github.com/mayank-pixel-cell/mayank/actions)**.
2. Download `Arc-Tracker-release-signed.apk`.
3. Open the downloaded file on your Android device and install.
   *(If prompted by Google Play Protect, select **"More details" ➔ "Install anyway"** as the package is open-source and self-signed).*

### Windows & macOS Desktop
- **Windows**: Download `Arc.Tracker_x64-setup.exe` (or `.msi`) from [Releases](https://github.com/mayank-pixel-cell/mayank/releases) and launch the installer.
- **macOS**: Download `Arc.Tracker_aarch64.dmg`, open it, and drag Arc Tracker into your `Applications` folder.

### iOS (iPhone & iPad)
Arc Tracker runs as a zero-install, full-screen offline Progressive Web App (PWA):
1. Open the [Web App URL](https://mayank-pixel-cell.github.io/mayank/) in **Safari**.
2. Tap the **Share** button (box with an upward arrow) at the bottom.
3. Select **"Add to Home Screen"** and tap **Add**.
4. Arc Tracker launches full-screen without Safari browser bars with local IndexedDB storage.

### Web Version
Launch instantly in your browser at: **`https://mayank-pixel-cell.github.io/mayank/`**

---

## ✨ Core Features

### Daily RPG Habit Grading (S to F Ranks)
Track your consistency with real-time RPG grading based on daily completion:

| Grade | Completion Rate | Discipline Tier | Visual Indicator |
| :---: | :---: | :---: | :---: |
| **S** | 100% | Legendary Discipline | Emerald Neon Glow |
| **A** | 80% – 99% | Elite Momentum | Cyan / Teal Accent |
| **B** | 60% – 79% | Solid Progress | Blue Accent |
| **C** | 40% – 59% | At Risk | Amber Warning |
| **F** | < 40% | Critical Deficit | Crimson Alert |

- **Spider / Radar Chart**: Real-time visualization across Physical, Mental, Focus, and Lifestyle pillars.
- **365-Day Activity Heatmap**: Visual GitHub-style commitment map for year-long tracking.

### Continuous Background Screen Time Engine
- **Unthrottled Background Tracking**: Background Web Worker keeps counting even when the app is minimized.
- **Closed-App Session Reconciliation**: Detects elapsed time when the application is reopened.
- **Hardware Sleep Watchdog**: Automatically halts tracking when the device lid is shut or entering sleep mode.
- **Native OS Bridge**: Pulls system hardware counters (`GetTickCount64` on Windows / boot-time on macOS) via Tauri 2.0.

### App Lockouts & YouTube Distraction Filter
- **Focus Time Lockouts**: Automatically restricts high-dopamine apps during deep work and Pomodoro intervals.
- **YouTube Distraction Guard**: Blocks doom-scrolling and entertainment channels while keeping educational programming (`Chai aur Code`, `FreeCodeCamp`, `MIT OCW`, `GateSmashers`, etc.) accessible.
- **Website Blocker**: Blocks distracting websites in Chrome and desktop browsers during Focus Mode.
- **Anti-Impulse Strict Mode**: Prevents easy dismissals with mandatory commitment phrases (`UNBREAKABLE`).

### Hardware Profiler & 60 FPS Smooth Mode
- **Low-Spec Optimization**: Automatically detects hardware capabilities and disables heavy particle animations on lower-end devices to maintain a smooth 60 FPS experience.
- **Live Frame Rate Audit**: Built-in frametime diagnostic tool to check real-time device performance.

### Cloud Sync & Data Migration
- **Google Drive AppData Sync**: Seamless cross-device synchronization stored privately in your personal Google Drive `appDataFolder` (`arc_tracker_cloud_sync.json`).
- **Non-Destructive Union Merger**: Prevents data loss when combining logs from phone, tablet, and PC.
- **Encrypted Local JSON Backups**: One-click manual export and restore anytime in Settings.

---

## 🔒 Privacy & Security Architecture

Arc Tracker is built on **air-gapped privacy principles**:
- **Zero Third-Party Telemetry**: No trackers, no ad beacons, no remote centralized user databases.
- **Local-First Storage**: Multi-tier storage with `@tauri-apps/plugin-store` and IndexedDB (`arc_tracker_db`).
- **In-App PIN Keypad**: 4-digit security code protecting habits and private notes from unauthorized eyes on shared devices.
- **Legal Compliance**: Review the full [Privacy Policy](https://mayank-pixel-cell.github.io/mayank/privacy-policy.html) and [Terms of Service](https://mayank-pixel-cell.github.io/mayank/terms-and-conditions.html).

---

## 🛠️ Developer Quickstart

```bash
# Clone the repository
git clone https://github.com/mayank-pixel-cell/mayank.git
cd mayank

# Install dependencies
npm install

# Start local development server
npm run dev

# Run desktop app via Tauri
npm run launch:tauri

# Build production bundle
npm run build
```