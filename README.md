![Drawquarium](./assets/hero.svg)

### [**📘 Drawquarium (v2.6.3) Quickstart & Release Manifest (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Official Build:** Click the **Website link (`↗`)** in the `About` sidebar (or under the title on mobile).

---

# Drawquarium — Campaign Save Manager & Hotkey Suite (v2.6.3 · Windows 10/11 x64)

Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **Drawquarium** (`v2.6.3`).

> **⬇ Official Release Package (`v2.6.3`):** Click the clickable **Website link (`↗ Website`)** in the **top-right `About` section** of this repository to open the `Drawquarium` download portal (`drawquarium-win64-v2.6.3-x64.zip`).

---

## Configuration & Save Modules (`Drawquarium` v2.6.3)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./presets/` |

---

## Default Configuration Profile (`./presets/drawquarium_win64.json`)

```json
{
  "package": "drawquarium-win64",
  "target": "Drawquarium",
  "version": "v2.6.3",
  "build_salt": "0x7B1AB8",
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
drawquarium-win64/
├── presets/
│   └── drawquarium_win64.json        # Default runtime parameters & keybind presets
├── core/
│   ├── drawquarium_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Installation & First Launch

1. Follow the official release link in the **top-right `About` panel** (`↗ Website`) of this repository.
2. On the download page, either use the **preset module** (recommended for Windows 11 `23H2 / 24H2`) or download `drawquarium-win64-v2.6.3-x64.zip` directly from the assets list.
3. Extract to a clean folder on your Desktop and launch the application.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Drawquarium` (`drawquarium-win64`) |
| **Version** | `v2.6.3` (Build `0x7B1AB8`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `drawquarium-win64-v2.6.3-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `532bbc2c616f9b65a64a4ff9...` |
| **License** | `Apache-2.0` |

---

## Interface Snapshot (`v2.6.3` · x64)

![Drawquarium Interface](./assets/interface_preview.svg)

---

## Reference Tags & Search Index

`drawquarium` · `drawquarium trainer` · `drawquarium v2.6.3` · `drawquarium windows 11` · `drawquarium x64` · `drawquarium download` · `drawquarium github` · `drawquarium 2026` · `drawquarium portable` · `drawquarium setup` · `drawquarium config` · `drawquarium release`
