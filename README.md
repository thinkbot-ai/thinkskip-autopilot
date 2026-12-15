# ThinkSkip

**The Skip Ad button, on autopilot.**

ThinkSkip auto-clicks YouTube's "Skip Ad" button the moment it appears — on Windows, macOS, and Android. No extensions, no injected scripts, no network calls.

> **Private by design** — ThinkSkip only watches the UI accessibility tree. It never reads your browsing history, injects code into pages, or talks to a server.

---

## Download

Grab the latest release for your platform:

| Platform | File | Size |
|----------|------|------|
| **Windows 10 / 11** (x64 — Intel & AMD) | [ThinkSkip_1.0.0_x64-setup.exe](https://github.com/thinkbot-ai/thinkskip-autopilot/releases/latest/download/ThinkSkip_1.0.0_x64-setup.exe) *(recommended)* <br> or [ThinkSkip_1.0.0_x64_en-US.msi](https://github.com/thinkbot-ai/thinkskip-autopilot/releases/latest/download/ThinkSkip_1.0.0_x64_en-US.msi) *(for IT/GPO deployment)* | ~5 MB |
| **macOS** (Apple Silicon) | [ThinkSkip_1.0.0_aarch64.dmg](https://github.com/thinkbot-ai/thinkskip-autopilot/releases/latest/download/ThinkSkip_1.0.0_aarch64.dmg) | ~7 MB |
| **Android** (phone / Google TV / Android TV) | [ThinkSkip-1.0.0.apk](https://github.com/thinkbot-ai/thinkskip-autopilot/releases/latest/download/ThinkSkip-1.0.0.apk) | ~98 MB |

Always current: **[/releases/latest](https://github.com/thinkbot-ai/thinkskip-autopilot/releases/latest)**

---

## What it does

- **Auto-skip YouTube ads** on all three platforms the moment the Skip Ad button becomes clickable (~100 ms latency).
- **Browsers (beta, Android only)** — also works for YouTube in Chrome, Edge, Brave, Firefox, Samsung Internet, Opera, Vivaldi, and DuckDuckGo. URL guard ensures only `youtube.com` pages are touched.
- **Custom websites** — add your own per-site rules in the Websites tab.
- **Activity log** — every skip is recorded with timestamp, source, and latency. Exportable to CSV.
- **Auto-update** — daily 11 PM nightly check + install (opt-in).

---

## Install

### Windows
Double-click the MSI. Microsoft Defender SmartScreen will appear: click **More info → Run anyway**. Normal for unsigned installers — once installed, future updates arrive silently through the in-app updater.

### macOS
1. Download the DMG, double-click, drag ThinkSkip to Applications.
2. **First launch only**: right-click `ThinkSkip` in Applications → **Open** → **Open** again on the Gatekeeper dialog.
3. Double-click works normally after that.

### Android
1. Download the APK. Chrome will ask to allow "install from this source" — tap **Allow**.
2. Tap **Install** when PackageInstaller appears.
3. Open ThinkSkip → **System Settings → Accessibility → ThinkSkip → turn ON**.

Full details: see the [latest release notes](https://github.com/thinkbot-ai/thinkskip-autopilot/releases/latest).

---

## Website

Full landing page with OS auto-detect, screenshots, and FAQ:
**[thinkbot-ai.github.io/thinkskip-autopilot](https://thinkbot-ai.github.io/thinkskip-autopilot)**

---

## Report a bug

Something not working? [Open an issue](https://github.com/thinkbot-ai/thinkskip-autopilot/issues/new).

---

<sub>
Built with Tauri 2 (desktop) and React Native 0.76 (Android). Ed25519-signed updates verified in-app. Source code is maintained privately; binaries + website are published here.
</sub>
