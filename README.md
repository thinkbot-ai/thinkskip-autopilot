# ThinkSkip

**The Skip Ad button, on autopilot.**

---

## Download

| Platform | File | Size |
|----------|------|------|
| **Windows 10 / 11** (x64 — Intel & AMD) | [ThinkSkip_1.0.4_x64-setup.exe](https://github.com/thinkbot-ai/thinkskip-autopilot/releases/download/v1.0.4/ThinkSkip_1.0.4_x64-setup.exe) | ~5 MB |
| **macOS** (Apple Silicon) | [ThinkSkip_1.0.4_aarch64.dmg](https://github.com/thinkbot-ai/thinkskip-autopilot/releases/download/v1.0.4/ThinkSkip_1.0.4_aarch64.dmg) | ~12 MB |
| **Android** (phone / Google TV / Android TV) | [ThinkSkip-1.0.5.apk](https://github.com/thinkbot-ai/thinkskip-autopilot/releases/download/v1.0.5/ThinkSkip-1.0.5.apk) | ~103 MB |

Always current: **[/releases/latest](https://github.com/thinkbot-ai/thinkskip-autopilot/releases/latest)**

---

## Install

### Windows
Double-click the `.exe`. If Microsoft Defender SmartScreen appears, click **"More info" → "Run anyway"**.

### macOS
Drag to Applications. First launch: right-click **ThinkSkip → Open → Open** on the Gatekeeper dialog.

### Android
Allow "install from this source" when prompted → **Install** → open ThinkSkip and follow the first-run tutorial (one tap to the right system setting).

---

## Verify your download

Every binary ships with a published SHA-256 so you can confirm the file hasn't been tampered with. Download the matching `.sha256` next to each binary on the [releases page](https://github.com/thinkbot-ai/thinkskip-autopilot/releases/latest), or grab the combined `SHA256SUMS.txt` and run:

- **Windows (PowerShell)**: `Get-FileHash ThinkSkip_1.0.4_x64-setup.exe -Algorithm SHA256`
- **macOS**: `shasum -a 256 ThinkSkip_1.0.4_aarch64.dmg`
- **Linux / Android (adb)**: `sha256sum ThinkSkip-1.0.5.apk`
- **All three in one shot**: `sha256sum -c SHA256SUMS.txt`

Compare the printed hash against the published value. Equal → safe to run. Different → re-download.

---

## Report an issue

[Open an issue](https://github.com/thinkbot-ai/thinkskip-autopilot/issues/new)
