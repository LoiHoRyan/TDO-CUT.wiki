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
