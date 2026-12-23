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
### TDOCUT Studio Wiki
- [Home](Home)
- [Windows Desktop Guide](Desktop-Guide)
- [AI & Export Guide](AI-And-Export-Guide)
- [FAQ](FAQ)

---
### Quick Links
- [Launch Web App](https://tdocut.vercel.app)
- [Repository Docs](https://github.com/LoiHoRyan/TDO-CUT/tree/main/docs)
- [Terms of Service](https://tdocut.vercel.app/terms)
- [Privacy Policy](https://tdocut.vercel.app/privacy)
# Windows Desktop Installation & User Guide

**TDOCUT Desktop** runs as a standalone native C# .NET + WebView2 application paired with an embedded local FFmpeg, Python, and C++20 processing engine.

## 1. Per-User Installation (No Admin / UAC Required)
1. Download and launch `TDOCUT_Setup.exe`.
2. Choose installer language (**English** or **Vietnamese**).
3. Review `EULA.txt` and choose the installation path (defaults to `%LocalAppData%\Programs\TDOCUT`).
4. Keep the Desktop shortcut and `tdocut://` protocol options checked for seamless Google OAuth sign-in.

## 2. Persistent Storage Layout (Safe Across Updates)
TDOCUT separates application binaries from user data:
- **App Binaries:** `%LocalAppData%\Programs\TDOCUT\`
- **Auth Session & WebView2 Data:** `%LocalAppData%\TDOCUT\UserData\`
- **Project Manifests (`.tdocut.json`):** `%UserProfile%\Videos\TDOCUT\Projects\`
- **Local Media Cache:** `%UserProfile%\Videos\TDOCUT\Media\`
- **Default Export Output:** `%UserProfile%\Videos\TDOCUT\Exports\`

> Upgrading via a newer `TDOCUT_Setup.exe` preserves all existing projects, imported videos, and login sessions.

## 3. Local-First Workflow & Manual Cloud Sync
- **Local-First on Desktop:** Creating, editing, importing media, and deleting drafts stay strictly on your local Windows drive for instant performance and offline reliability—without automatically pushing every edit to Neon DB.
- **Manual Cloud Sync:** When you want to back up or transfer a project to another device, sign in, open **Cloud Space**, and explicitly click **Sync Now** or **Pull from Cloud**.

## 4. Instant Media Import & HEVC Compatibility
- Standard `H.264`, `VP8`, `VP9`, and `AV1` (`yuv420p` / `yuvj420p`) clips load immediately into the Media Pool without transcoding.
- Clips using codecs unsupported by WebView2 (such as 10-bit `HEVC/H.265` or `ProRes`) appear immediately in the Media Pool with a **Transcoding...** badge while local FFmpeg converts them in the background to browser-safe `H.264`.
- When opening a synced project on another device without the local files, click **Relink** on any flagged clip or media card to re-attach the source media.
# AI Tools & Video Export Pipeline

## 1. AI Captions, Translation & Voiceovers
- **Speech-to-Text & Bilingual Subtitles:** Generate captions via browser-side Whisper (`@huggingface/transformers`) or `/api/transcribe`, and translate with `/api/translate`. Original and translated subtitles are automatically placed on separate non-overlapping text tracks.
- **Neural Text-to-Speech (TTS):** Synthesize natural voiceovers via `/api/tts` (Edge Neural Voices) and insert them directly onto audio tracks with automatic background music ducking.
- **TDOCUT AI Assistant:** Edit clips, trim segments, insert text/stickers, and configure export subtitles via natural language commands.

## 2. Multi-Track Routing Rules
- `V1`: Main video track (contiguously packed when Magnetic Snap `N` is enabled).
- `V2`, `V3`, `V4`...: Overlay, PIP, **Stickers**, and **3D VFX** tracks (adding multiple stickers at the same timestamp automatically allocates the next free overlay row instead of overlapping or routing to Text `T` tracks).
- `T1`, `T2`...: Text overlays, primary captions, and translated captions.
- `A1`, `A2`...: Music, TTS narration, and SFX tracks.

## 3. Low-Memory Direct-to-Disk Video Export
- **Web App (Chrome / Edge):** Uses `FileSystemWritableFileStreamTarget` (`window.showSaveFilePicker`) with WebCodecs (`VideoEncoder` / `AudioEncoder`) and `mp4-muxer` (`fastStart: false` streaming mode) to write MP4 chunks directly to disk without buffering the entire output in RAM.
- **Windows Desktop:** Writes directly into `%UserProfile%\Videos\TDOCUT\Exports\` (or your chosen folder) and supports hardware-accelerated FFmpeg encoders (`h264_nvenc`, `hevc_nvenc`, `h264_qsv`, `h264_amf`).
- **Companion Formats:** Export `.srt`, `.vtt`, `.ass`, `.sbv`, `.edl` (CMX 3600), `.xml` (FCPXML), YouTube Chapters, and animated GIFs.
# Frequently Asked Questions (FAQ)

### 1. Why doesn't the Desktop app auto-upload every edit to Neon DB like the Web App?
The Windows Desktop app is **local-first** so large project files and high-bitrate videos save instantaneously to `%UserProfile%\Videos\TDOCUT\` without network latency or cloud size limits. You can still upload or pull projects anytime using the manual sync buttons in **Cloud Space**.

### 2. How does Google Sign-In work on Windows Desktop?
Clicking **Continue with Google** opens your default browser at `https://tdocut.vercel.app`. After authentication completes, the `tdocut://` custom protocol hands the session back to the Desktop app and persists it under `%LocalAppData%\TDOCUT\UserData\`.

### 3. Will installing a new `TDOCUT_Setup.exe` overwrite my saved projects?
No. Setup only updates binaries in `%LocalAppData%\Programs\TDOCUT\`. Your UserData (`%LocalAppData%\TDOCUT\UserData\`) and Projects/Media/Exports (`%UserProfile%\Videos\TDOCUT\`) remain untouched.

### 4. What are the Guest Mode vs Signed-In limits on the Web App?
- **Guest Mode:** Stores up to 2 local browser drafts and limits export resolution to `720p`.
- **Signed-In (Free):** Unlocks Neon Cloud DB sync on Web, removes the export watermark, and enables `1080p / 2K / 4K` exports.

### 5. Where can I report bugs or request features?
- Official Website: https://tdocut.vercel.app
- GitHub Issues: https://github.com/LoiHoRyan/TDO-CUT/issues