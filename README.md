# libROM — PS Vita Native Cheat Engine, Memory Workbench & Sanctuary Suite (`v1.0.2`)

> **Latest Release: [`v1.0.2`](../../releases/latest)** — **[Download Latest Release](../../releases/latest)** | **[Release Notes (`v1.0.2`)](release/RELEASE_NOTES_v1.0.2.md)** | **[Complete User Manual](release/LIBROM_USER_MANUAL.txt)**

**libROM** is a native 60 FPS PlayStation Vita in-game cheat engine & memory workbench (`librom.skprx` + `librom_ui.suprx`) paired with an all-in-one self-installing companion manager (**`libROM_Manager.vpk`**).

Built for both everyday players (**libROM Lite Mode**) and experienced tinkerers (**Full Pro Mode**), libROM combines fast ARM Core-2 memory searching, live gameplay telemetry HUDs, a full-height Hex & ARMv7 workbench, and **100 zero-lag animated backdrops** — with automatic on-device setup and built-in hardware safety guards.

---

## Release Package Contents (`v1.0.2`)

| File | Purpose |
| :--- | :--- |
| **`libROM_Manager.vpk`** *(Recommended)* | **All-in-One Sanctuary Manager & Auto-Installer** (`LROM00001`) — bundles both plugins (`librom.skprx` + `librom_ui.suprx`), verifies `ur0:tai/config.txt`, detects plugin conflicts, and includes the offline `.romdb`/`.psv` workshop, screenshot gallery, 2D hex diff editor & interactive **3D RAM Orrery** |
| **`libROM_v1.0.2.zip`** | Complete archive containing `libROM_Manager.vpk`, standalone `ur0_tai/` plugins, Install Guide, Complete User Manual, Release Notes, and `SHA256SUMS_v1.0.2.txt` |
| **`LIBROM_USER_MANUAL.txt`** | Complete step-by-step guide, tutorials, Rain & Wave Palette FX breakdown, and App/Plugin safety skip list |
| **`SHA256SUMS_v1.0.2.txt`** | Official SHA-256 verification checksums |

---

## Quick Installation (1-Tap On-Device — Recommended)

Both plugins are bundled directly inside **`libROM_Manager.vpk`** — no manual file copying or editing `config.txt` required!

1. **Install `libROM_Manager.vpk`** via VitaShell.
   *(Upgrading from `v1.0` / `v1.0.1`? Delete the old Sanctuary bubble first — your `ux0:data/libROM/` cheats and settings are never touched.)*
2. **Open `libROM Sanctuary Manager`** from LiveArea.
3. On first boot (or whenever an update or config issue is found), the **6-Point System Verification Gate** opens automatically:
   - Creates & verifies all `ux0:data/libROM/` folders automatically.
   - Compares installed `ur0:tai/` plugins byte-for-byte against `v1.0.2`.
   - Validates `ur0:tai/config.txt` under `*KERNEL` and `*ALL` without ever double-writing entries.
   - Warns if a stale `ux0:tai/config.txt` is overriding `ur0:tai/`.
   - **Conflict Radar:** Spots other active cheat plugins (VitaCheat, rinCheat, CWCheat) and offers a safe 2-tap `#` comment-out disabler (never deletes lines).
   - Auto-backs up `ur0:tai/config.txt.librom.bak`, with a built-in read-only `[R] VIEW CFG` viewer, 2-tap restore, and 2-tap clean uninstall.
4. Press **`X` (`INSTALL / REPAIR`)**, then press **`Triangle` (`REBOOT PS VITA`)** (2-tap confirm) so `*KERNEL` loads the new `v1.0.2` driver.
5. Launch any retail PS Vita game or native Vita homebrew and press **`L + R + START`**!

<details>
<summary><strong>Alternative: Manual Installation (Advanced Users)</strong></summary>

1. Copy `librom.skprx` and `librom_ui.suprx` into `ur0:tai/`.
2. Add the two lines to `ur0:tai/config.txt`:
   ```ini
   *KERNEL
   ur0:tai/librom.skprx

   *ALL
   ur0:tai/librom_ui.suprx
   ```
3. Install `libROM_Manager.vpk` via VitaShell and cold-reboot your PS Vita.

</details>

### Storage Layout (`ux0:data/libROM/` — Created Automatically)
```text
ux0:data/libROM/
├── global.cfg          # Optional manual Global UI Master Profile
├── db/                 # Per-game <TITLE_ID>.romdb & .psv cheat databases
├── dumps/              # Offline RAM dumps for Sanctuary 2D Hex / 3D Orrery
├── screenshots/        # Native 960x544 24-bit BMP captures (START + SELECT)
└── backups/            # Vault backups & exported readable .txt cheat sheets
```

---

## Core Feature Highlights (`v1.0.2`)

### I. Codex, Time-Machine & Waypoint Book
- **Real Game Titles & Region Detection:** Automatically reads the real PS Vita game title, serial ID, and region across retail games and native homebrews.
- **Per-Game `.romdb` & Direct `.psv` Support:** Stores cheats, collapsible folders, pointer chains (`L1`–`L4`), HUD pins, bookmarks, and per-game UI settings. UI tweaks never auto-overwrite `.romdb` until you save manually.
- **4 KB RAM Time-Machine & 1-Bit Flag Isolator:** Snapshot any 4 KB RAM slice before testing changes, isolate single-bit flips, toggle bits live, or rewind safely.
- **User-Bound Waypoint / Teleport Book:** Bind discovered player XYZ coordinates, save up to 6 named waypoints (`W1`–`W6`), nudge `+Y`/`-Y`, and undo any warp with `Triangle`.
- **Multi-Line `$CODE` VM:** Supports direct writes, button gates (`$C201`), slide loops (`$4200`), and pointer chains with plain-English line tooltips.

### II. ARM Core-2 Search Engine & Visual Auto-PTR
- **Dedicated Core-2 4 KB Scanning:** Runs scans off-core on ARM Core 2 for fast results and smooth gameplay, with zero idle FPS cost when switching tabs.
- **Types & Conditions:** `U8`, `U16`, `U32`, `FLOAT`, `OMNI`, and `TEXT`, plus `EXACT`, `UNKNOWN`, `INCREASED`, `DECREASED`, `UNCHANGED`, `DELTA`, `UNDO PASS`, **3-Step 3D XYZ Finder**, and clean **Auto-PTR Session Close**.
- **Focused Search → Hex Spotlight & Module Badges:** Tapping any result spotlights only that exact address in Hex View (clears when you leave), and optional color-coded **Module Source Tags** (`EBOOT S1`, `SUPRX S1`, `HEAP`, etc.) label Search results, Struct Siblings, and Analyzer hits.

### III. Analyzer Studio & Upgraded Module Reader
- **Core-2 Live Radar & `[BTN-SYNC]`:** Starts in 0% CPU standby, fingerprints changing RAM (`[HP/ST]`, `[AMMO]`, `[XYZ]`, `[COOL]`, `[FLAG]`, `[PTR]`), and binds any Vita button to catch values that mutate right when you press it.
- **Struct Dissector & 4-Channel Live Scope:** Inspect 256-byte entity structs and plot up to 4 live waveforms side-by-side.
- **Upgraded Module Reader & 3rd-Party Plugin Shield:** Lists up to 48 loaded modules with real filenames, sorts game modules to the top, and greys out/locks 3rd-party plugins (`libROM`, `PSVshell`, `Lolita`, `VitaGrafix`, `reVita`, etc.) at the bottom — blocking them across Search, Analyzer, and Hex View so you can never accidentally crash your Vita by editing a plugin.

### IV. Full-Height Hex View & Reversible ARMv7 Patcher
- **Dynamic Full-Height Hex (8–16 Rows):** Automatically fills the workspace height with zero wasted black space across all layouts and text sizes.
- **Module Source Pill Tag:** Shows a color-coded module pill right beside the highlighted address's module name and decoded ARMv7 opcode (and in the right-hand `DECODE` drawer).
- **Hex Pattern Find & `*FOLLOW` Pointer Builder:** Search forward up to 4 MB right inside Hex View (`FIND HEX` / `FIND TXT` / `NEXT >>`) without losing Search tab hits, follow pointers up to 4 levels deep, and export finished chains straight to Codex with **`+PTR CHT`**.
- **Reversible ARMv7 Patch Workbench:** Snapshots original `SEG0` instructions before patching (`ARM NOP`, `Thumb NOP`, `MOV R0, #1`, `BX LR`) so any patch can be reverted in one tap.

### Live Draggable Gameplay Telemetry HUDs & ROM-BOT Assistant
- **Analyzer Telemetry HUD:** Watch up to **6 live addresses** over gameplay with color flashes, `BTN-SYNC` kick tracking, and 1-tap unpin/clear.
- **Mini-Search Telemetry HUD:** Search and filter values over gameplay with an explicit **`PAUSE / PLAY`** toggle (never auto-pauses), quick steppers, live top-hit preview, and full **`RESET`**.
- **ROM-BOT (Test Feature — libROM Assistant):** Smooth wall-clock response timing, **`MUTE`** toggle, enlarged **`X`** close button, Hunt Wizard live cheat verification, **5 custom avatars**, Live Gameplay mode, and floating speech bubbles with a silhouette aura when minimized.
- **Touch-Shielded Drag & Non-Overlap Protection:** Drag HUDs and ROM-BOT freely without sending touches to your game, with automatic collision boundaries against pills and Aura Dock Bar.

### VI. Settings, 100 Zero-Lag Backdrops & OLED Readability
- **16 UI Layouts (incl. Layout #16 `Aura Dock Bar`)**, **3 UI Interface Modes** (*Classic Table*, *Big-Card Console*, *Focus Split-Reader*), and **3 Workspace Modes** (*Signature*, *Wide Focus*, *Fullscreen*).
- **6 UI Text Sizes** including **`OLED CRISP`** (razor-sharp native 1:1 OLED text with zero pixel stretching), **Custom UI Highlight (7 Modes)**, **50 Color Themes**, **50 Font Styles**, **OLED PlayStation Button Icons**, and **7 Cursor Designs** (including the animated **3D Astral Orb**).
- **100 Zero-Lag Backdrops (`48` Classic + `52` `[IN]` + `NONE`) & 30 Rain Palettes:** 100% pure write-only 60 FPS rendering with unified `L/R` reactions on every `[IN]` world.
- **Built-In Safety Guards:**
  - **Sleep / Resume Memory Card Safe-Guard:** Releases pause and guards `ux0:` during wake-up so SD2Vita and Memory Cards remount cleanly without *"Memory Card Removed"* errors.
  - **Smart App Auto-Skip:** Automatically stays unloaded in LiveArea, Vita OS system apps, and utility/manager VPKs (VitaShell, Adrenaline, PKGi, VitaDB Downloader, AutoPlugin, VitaDeploy, Sanctuary, etc.).
  - **100% Stock Clocks on Boot:** Never alters CPU/GPU/Bus/XBAR clocks unless manually enabled in-session (protected by a `45.0°C` thermal guard), plus Watchdog crash-loop protection and instant Kill Switch.

### Sanctuary Manager VPK (`libROM_Manager.vpk`)
- **Boot Verification Gate** + **5 Offline Tabs** (`.romdb`/`.psv` Cheat Workshop & Batch Converter, Fullscreen Screenshot Gallery, Dual-Dump Diff + 2D Byte Editor + **3D RAM Orrery / DIVE Editor**, Backup Vault, and Settings / Plugin Installer), all updated with rounded PlayStation button icons.

---

## Default Controls

| Input | Action |
| :--- | :--- |
| **`L + R + START`** | Open / Close libROM overlay in-game (customizable in Settings) |
| **`L + R + SELECT`** | Expand / Minimize Gameplay Mini-Search HUD |
| **`START + SELECT`** | Capture native 960×544 BMP screenshot (or exit Sanctuary) |
| **`L` / `R`** | Switch tabs (`I. CODEX` – `VI. SETTINGS` / Sanctuary `I` – `V`) |
| **`Cross (X)`** | Toggle / Confirm / Poke / Cursor Click / Open Tab |
| **`Square`** | Edit Cheat / Add to Codex / Save `.romdb` (Settings) |
| **`Triangle`** | Freeze Hit / Pin to HUD / Live Verify / Aim Analyzer |
| **`Circle (O)`** | Back / Cancel (Hold `O` in Codex to Safe-Delete to Trash) |
| **`Select`** | Codex Options / 8B↔16B Hex Toggle / Live FX Preview |

---

## SHA-256 Checksums (`v1.0.2`)

```text
85e1fd6eae66d497aefe8db73abc297dbe50c155dcc78e1ecd26da48e8c4ac22  libROM_v1.0.2.zip
cd74f14c16541188ef0b57e1693654a01841b931fa7c557dfe3781566eb5a333  libROM_v1.0.2/libROM_Manager.vpk
0e24bcd9c19d7e3061d29adb40c25a2a1d0e04823fc07e55bb5dea45a0216189  libROM_v1.0.2/ur0_tai/librom.skprx
4f1f9ff973a542c68855d75b6ff981e9ec507b8e13ce489ae77d664ff04c3a58  libROM_v1.0.2/ur0_tai/librom_ui.suprx
4d17225f8553e9bb50019f810d1493a19390eb71d015bf7384e9be1739c6e9da  LIBROM_USER_MANUAL.txt
```
