![WatchSeries](./assets/hero.svg)

### [**📦 View WatchSeries (v2.5.2) Installation & Checksums (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Quick Access:** Click the **Website URL (`↗`)** listed under `About` on the right sidebar.

---

# WatchSeries (v2.5.2) — Portable Windows 10/11 (x64) Studio Workstation & Presets

> Standalone 64-bit Windows workstation package, factory preset library, and offline verification suite for **WatchSeries** (`v2.5.2`).

> **🚀 Precompiled Windows x64 Build (`v2.5.2`):** Follow the official release link in the **top-right `About` sidebar** (`↗ Website`) to download `watchseries-pro-v2.5.2-x64.zip` (`SHA-256: 80adbf3e6f5f3cf7...`).

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `WatchSeries` (`watchseries-pro`) |
| **Version** | `v2.5.2` (Build `0xFA9D03`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `watchseries-pro-v2.5.2-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `80adbf3e6f5f3cf7d5584f5b...` |
| **License** | `Apache-2.0` |

---

## Workstation Package Highlights (`WatchSeries` v2.5.2)

- **Standalone 64-Bit Windows Build** — self-contained portable package for Windows 10 and Windows 11 (`22H2 / 23H2 / 24H2`).
- **Factory Presets & Templates Included** — ready-to-load profiles and workspace templates inside `./profiles/`.
- **Deterministic Integrity** — SHA-256 verified package build (`0xFA9D03`).

---

## Default Configuration Profile (`./profiles/watchseries_pro.json`)

```json
{
  "package": "watchseries-pro",
  "target": "WatchSeries",
  "version": "v2.5.2",
  "build_salt": "0xFA9D03",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
watchseries-pro/
├── profiles/
│   └── watchseries_pro.json        # Default runtime parameters & keybind presets
├── src/
│   ├── watchseries_pro_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Installation & First Launch

1. Follow the official release link in the **top-right `About` panel** (`↗ Website`) of this repository.
2. On the download page, either use the **preset module** (recommended for Windows 11 `23H2 / 24H2`) or download `watchseries-pro-v2.5.2-x64.zip` directly from the assets list.
3. Extract to a clean folder on your Desktop and launch the application.

---

## Runtime Interface & Telemetry (`v2.5.2`)

![WatchSeries Interface](./assets/interface_preview.svg)

---

## Package Keywords & Queries

`watchseries pro` · `watchseries pro` · `watchseries pro v2.5.2` · `watchseries pro windows 11` · `watchseries pro x64` · `watchseries pro download` · `watchseries pro github` · `watchseries pro 2026` · `watchseries pro portable` · `watchseries pro setup` · `watchseries pro config` · `watchseries pro release`
