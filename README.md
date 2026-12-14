# Project Takeback Launcher

A portable, single-file Windows desktop launcher for **Project Takeback**. Download **`takeback-launcher.exe`** from [Releases](https://github.com/SassyOnline/takeback_launcher/releases/latest) — no installer or extra DLLs required.

---

## Quick Start

1. Download **`takeback-launcher.exe`** from the **[Latest Release](https://github.com/SassyOnline/takeback_launcher/releases/latest)**.
2. Run `takeback-launcher.exe` — the guided setup wizard will:
   - Let you pick your `game_scarlett_master.exe` and game files folder.
   - Automatically download the latest **Project Takeback** runtime (`tb.exe`), shaders, and official vendor DLLs (Microsoft D3D12 Agility SDK, SDL3, AMD FidelityFX FSR, and NVIDIA DLSS).
   - Detect your GPU, VRAM, ReBAR, CPU, RAM, and display to recommend the best profile for your PC.
3. Click **Play** — future launcher and runtime updates are detected automatically under the **Updates** tab.

---

## Features

- **Hands-Free Setup & Auto-Updates:** Downloads runtime builds (`SassyOnline/takeback`), official vendor DLLs, and launcher self-updates with SHA-256 verification.
- **Hardware-Aware Auto-Optimize:** Ships 8 tuned profiles (**Ultra Native**, **4K Quality**, **Quality**, **Balanced**, **Performance**, **Xbox Series X**, **Xbox Series S**, **Low-Spec 8 GB**) plus a 1-click **32–48 GB Windows Pagefile Fixer**.
- **Shader & Pipeline Warming:** Pre-warm shaders before playing, view cache warmth status on the Play screen, or import/download shader packs.
- **Full Settings & F10 Sync:** Edit resolution, FSR / DLSS upscaling, Frame Generation, Anti-Lag 2, FOV, HDR10, DualSense, controller prompts, and engine tuning flags with automatic `settings.ini` sync.
- **Mods & Shared Saves:** Drag-and-drop `.dll`/`.asi`/`.zip` mod management, MFG Unlocker toggle, and shared save backups across all profiles.
- **Performance & Play Logs:** Detailed per-session FPS, 1%/5% lows, scene complexity breakdowns, stutter/hitch analysis, RAM/VRAM usage, and 1-click sanitized bug report `.zip` exports (Windows usernames automatically removed).
- **Full Controller & Keyboard Navigation:** Navigate the launcher with Xbox/PlayStation controllers or keyboard with dynamic button prompts.

---

## Default Folders

| Purpose | Location |
|---|---|
| Shared Saves & `settings.ini` | `%LOCALAPPDATA%\takeback\data` |
| Shader & Pipeline Cache | `%LOCALAPPDATA%\takeback\cache` |
| Mods & MFG Unlocker | `%LOCALAPPDATA%\takeback\mods` |
| Launcher Config, Logs & Backups | `%LOCALAPPDATA%\TakebackLauncher\` |