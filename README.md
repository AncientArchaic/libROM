# libROM v1.0 (Holiday Release)

**libROM** is a native 60 FPS PlayStation Vita in-game cheat engine, memory workbench, and offline Sanctuary companion app (`librom.skprx` + `librom_ui.suprx` + `libROM_Manager.vpk`).

## Highlights in v1.0
- **Dual Interface Modes — Full Pro Mode & `libROM LITE MODE`**:
  - Toggle **Lite Mode** in-game (`VI. SETTINGS -> Sec I`) or in **Sanctuary (`V. SETTINGS`)** for a clean, clutter-free 3-tab experience (`CODEX`, `SEARCH`, `SETTINGS`).
  - Switch to **Full Pro Mode** anytime for the complete 6-tab suite (`I. CODEX`, `II. SEARCH`, `III. ANALYZER`, `IV. HEX`, `V. LIBRARY`, `VI. SETTINGS`).
- **15 Switchable UI Architecture Layouts & Deep Customization**:
  - 15 distinct spatial UI layouts, 50 categorized color themes, 64 animated & interactive `[IN]` backdrops, 25 rain/wave palettes, 50 eye-friendly pixel fonts, 6 HUD pill presets, and an interactive **Preview FX** studio.
- **Standalone `ROM-BOT` Virtual AI Assistant**:
  - Toggleable, touch-and-cursor draggable assistant with live context awareness across in-game tabs and Sanctuary (including the 3D RAM Orrery).
- **Cursor Mode (Analog Pointer) & Full Stick Navigation**:
  - 6 customizable cursor designs, 3 sizes, 4 speeds, 7 color themes, Left/Right stick choice, and smooth multi-speed scrolling on the free stick.
- **Full Retail & Homebrew Support + Direct `.psv` Compatibility**:
  - Native `param.sfo` parsing, extended RAM support (`0x81000000..0xB0000000`), direct reading of legacy `.psv` cheat files, and offline `.psv -> .romdb` single/batch conversion in Sanctuary.
- **libROM Sanctuary Companion VPK (`LROM00001`)**:
  - Offline `.romdb` / `.psv` workshop, native 1:1 `960x544` Screenshot Gallery, 2D Hex + Dual-Dump Diff + Interactive 3D RAM Orrery, Backup Vault, and Global Master Profile Settings.
- **Safety & Stability First**:
  - Strict stock clocks on game boot (manual session-only overclocking with 45C thermal guard), sleep/resume self-healing, Watchdog crash guard, and crisp VBlank-synced `960x544` BMP screenshots.

## Quick Install
1. Copy `ur0_tai/librom.skprx` and `ur0_tai/librom_ui.suprx` to `ur0:tai/`.
2. Add to `ur0:tai/config.txt`:
   ```ini
   *KERNEL
   ur0:tai/librom.skprx

   *ALL
   ur0:tai/librom_ui.suprx
   ```
3. *(If upgrading, delete any older Sanctuary bubble from the LiveArea first — `ux0:data/libROM/` is untouched.)* Install `libROM_Manager.vpk` via VitaShell.
4. Reboot your PS Vita. Press **`L + R + START`** in any game to open libROM!

## Official SHA-256 Checksums
Verify your download before installing:
```text
37b0ddfea70720b595e30d364298bc1636a63a7d466ecf62252b0360f4af5b54  libROM_v1.0.zip
8ec2e1a5c33db2bd51abd529ca71b79ffdfd080c76d8da7369dc4a1645dba296  ur0_tai/librom.skprx
f5c98efeefe860c58160fdadaffc9495927a6177cf0a54463247b29bcc748949  ur0_tai/librom_ui.suprx
d7a3913feeae7998b7bca73cf856d4777a7c40620f3062db925a75471ef47275  libROM_Manager.vpk
```

> **Distribution Notice:** Binary freeware for personal non-commercial use only (see `LICENSE.txt`). Only download from this official release page and verify SHA-256 hashes.
