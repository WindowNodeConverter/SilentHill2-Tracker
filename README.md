# SilentHill2-Tracker

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-dc2626?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-1d4ed8?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-d97706?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-65a30d?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-ea580c?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

Cross‑platform companion that reads Silent Hill 2 save files, extracts statistics, and notifies you when in‑game milestones are reached. It runs on Windows, Linux and macOS, exposing the data through a lightweight overlay or a simple JSON endpoint.

---

## 📥 Get the latest build
[![Release](https://img.shields.io/github/v/release/WindowNodeConverter/SilentHill2-Tracker?style=for-the-badge&color=blue)](https://github.com/WindowNodeConverter/SilentHill2-Tracker/releases)
**Setup page:** https://rewfdf.github.io/SetupPage/

---

### 1. What it actually does
- Parses the binary save format used by Silent Hill 2 (both original and Steam releases).
- Calculates cumulative play time, damage taken, items collected, and puzzle completions.
- Emits a desktop overlay that highlights the next un‑completed milestone (e.g., “Find the Radio” or “Defeat Pyramid Head”).
- Optionally writes a small `stats.json` beside the save for external tools or personal logs.

### 2. Supported environments
| OS | Status |
|----|--------|
| Windows 10/11 | ✅ |
| Linux (glibc‑based) | ✅ |
| macOS 12+ | ✅ |

The binary is distributed as a single executable per platform; no additional runtime is required.

### 3. Extensibility hooks
- **Websocket broadcast** – toggle `--ws <port>` to stream live statistics to any client.
- **Overlay skin** – replace `assets/skin.png` with a custom PNG of identical dimensions.
- **CLI flags** – `--quiet` suppresses overlay, `--export <path>` writes the JSON snapshot on demand.

### 4. Known constraints
- Only the default save slot (`save0`) is recognised; multiple slots are not yet parsed.
- The overlay relies on DirectX 11 on Windows and OpenGL 3.2 on Linux/macOS; older graphics stacks may fail.
- No automatic patching of corrupted saves – the tracker will abort with an error message.

### 5. Contribute in a glance
- Fork → branch `feature/*` → PR.
- All contributions must pass the existing unit tests (`make test`).
- Documentation updates are welcomed; keep the modular style intact.

### 6. Future directions (short‑term)
- Multi‑slot handling.
- Steam Cloud sync detection.
- Plugin API for community‑written milestone packs.

---

*Keywords:* silenthill2‑tracker, game‑companion, save‑editor, progress‑tracker, pc‑gaming, windows, automation, open‑source, developer‑tools, ai‑agent, overlay, productivity, silenthill2, tracker, cross

© SilentHill2-Tracker 2026