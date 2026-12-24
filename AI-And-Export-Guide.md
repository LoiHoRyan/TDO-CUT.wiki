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
