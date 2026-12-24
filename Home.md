<img width="72" height="72" align="left" alt="TDOCUT Logo" src="https://github.com/user-attachments/assets/5aed6702-6218-402e-8bd9-b22f4cc6c730" />

# TDOCUT Studio Wiki

Welcome to the official documentation for **TDOCUT Studio** — a cross-platform, multi-track video editing studio available on both **Web App** and **Windows Desktop**.

- **Official Website:** https://tdocut.vercel.app
- **Source Repository:** https://github.com/LoiHoRyan/TDO-CUT
- **Legal:** [Terms of Service](https://tdocut.vercel.app/terms) · [Privacy Policy](https://tdocut.vercel.app/privacy)

<br clear="left"/>

---

## 1. Key Features

- **Multi-Track Timeline:** Supports Video (`V1`), Overlay/PIP (`V2`, `V3`...), Stickers, Text/Subtitles (`T1`, `T2`...), Audio (`A1`, `A2`...), and 3D VFX tracks with track lock, solo, mute, visibility toggle, magnetic snapping (`N`), and gap compaction.
- **Color Grading & Visual Effects:** 3-way Color Wheels (Lift / Gamma / Gain), selective HSL grading, `.cube` 3D LUT looks, Film Grain, stabilization crop, Chroma Key with green spill suppression, smart background cutout, and Before/After split view.
- **Audio & AI Subtitles:** `-14 / -16 / -23 LUFS` loudness normalization, 3-band EQ, dialogue Auto-Ducking, Whisper speech-to-text captions, bilingual translation, neural TTS voiceovers (`/api/tts`), and `.srt` / `.vtt` / `.ass` / `.sbv` / `.edl` / `.xml` / YouTube Chapters exports.
- **High-Efficiency Video Export:** WebCodecs encoding with direct-to-disk streaming (`FileSystemWritableFileStreamTarget` on Web, Direct Disk Stream on Windows Desktop) and hardware GPU acceleration (`NVENC`, `QSV`, `AMF`) via FFmpeg.

---

## 2. Windows Desktop Installation & Storage Architecture

The standalone Windows Desktop installer (`TDOCUT_Setup.exe`) uses **User-mode installation** (no Administrator / UAC prompt required):

- **Application Directory:** `%LocalAppData%\Programs\TDOCUT\`
- **WebView2 Profile, Session & Cache:** `%LocalAppData%\TDOCUT\UserData\`
- **Projects, Media & Default Video Exports:** `%UserProfile%\Videos\TDOCUT\`
- **Google OAuth on Desktop:** Handled via custom `tdocut://` protocol deep link returning session tokens cleanly to the Desktop app.

> **Local-First Persistence:** On Windows Desktop, all projects and imported videos are stored directly on your computer and survive software updates. Projects sync to Neon Cloud DB only when you manually click Sync/Upload in **Cloud Space**.

---

## 3. Essential Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Space` / `K` | Play / Pause |
| `J` / `L` | Shuttle Reverse / Forward |
| `B` or `Ctrl + B` | Split clip at playhead |
| `Q` / `W` | Ripple Trim Start (`Q`) / End (`W`) |
| `Alt + ←` / `Alt + →` | Frame Nudge backward / forward |
| `N` / `P` | Toggle Snapping (`N`) / Preview mode (`P`) |
| `Ctrl + C` / `Ctrl + X` / `Ctrl + V` | Copy / Cut / Paste clips |
| `Ctrl + Z` / `Ctrl + Y` | Undo / Redo |
| `Delete` / `Backspace` | Delete selected clip(s) |

---

## 4. Development & Self-Hosting

### Local Development
```bash
npm install --legacy-peer-deps
npm run lint
npm test
npm run dev
```

### Build Standalone Windows Installer (`release/TDOCUT_Setup.exe`)
```powershell
powershell -ExecutionPolicy Bypass -File scripts/build-windows-installer.ps1 -RequireInstallerCompiler
```

### Docker Compose (App + PostgreSQL + FFmpeg)
```bash
cp .env.example .env
docker compose up -d --build
```

---

## 5. Technical Documentation

- [Architecture Overview](https://github.com/LoiHoRyan/TDO-CUT/blob/main/docs/ARCHITECTURE.md)
- [Vercel & Neon Deployment Guide](https://github.com/LoiHoRyan/TDO-CUT/blob/main/docs/VERCEL_NEON_DEPLOY.md)
- [Export Pipeline & Presets](https://github.com/LoiHoRyan/TDO-CUT/blob/main/docs/EXPORT_PIPELINE.md)
- [Audio Mastering & Color Grading](https://github.com/LoiHoRyan/TDO-CUT/blob/main/docs/AUDIO_AND_COLOR.md)
- [Keyboard Shortcuts Reference](https://github.com/LoiHoRyan/TDO-CUT/blob/main/docs/KEYBOARD_SHORTCUTS.md)
- [Native Engines (C++20 / C# .NET / Python)](https://github.com/LoiHoRyan/TDO-CUT/blob/main/docs/NATIVE_ENGINES.md)
- [MCP Timeline Server](https://github.com/LoiHoRyan/TDO-CUT/blob/main/docs/MCP_PROTOCOL.md)
- [EULA](https://github.com/LoiHoRyan/TDO-CUT/blob/main/EULA.txt) · [Third-Party Licenses](https://github.com/LoiHoRyan/TDO-CUT/blob/main/THIRD_PARTY_LICENSES.txt)
