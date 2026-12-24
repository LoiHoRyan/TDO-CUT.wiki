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
