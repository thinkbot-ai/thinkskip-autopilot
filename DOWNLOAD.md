# Download ThinkSkip

Direct download links for the **latest release (v1.0.1)**. Click any link below and the installer downloads instantly from GitHub's CDN — no login, no interstitial.

## Latest

| Platform | File | Size | SHA-256 |
|----------|------|------|---------|
| **Windows 10 / 11** (x64 — Intel & AMD) | [⬇ ThinkSkip_1.0.1_x64-setup.exe](https://github.com/thinkbot-ai/thinkskip-autopilot/releases/latest/download/ThinkSkip_1.0.1_x64-setup.exe) | 4.5 MB | `E5E4F9E6AA5141D6668369AF644472E1FE1DA0EBC7C6E1428DFC842FA8472E10` |
| **macOS** (Apple Silicon) | [⬇ ThinkSkip_1.0.0_aarch64.dmg](https://github.com/thinkbot-ai/thinkskip-autopilot/releases/download/v1.0.0/ThinkSkip_1.0.0_aarch64.dmg) *(v1.0.0 — v1.0.1 build coming soon)* | 7.1 MB | `3025EFBEA23D1FF154CB2F3F8416B9558686B0C053DF48D79D6801A743B182F2` |
| **Android** (phone / Google TV / Android TV) | [⬇ ThinkSkip-1.0.1.apk](https://github.com/thinkbot-ai/thinkskip-autopilot/releases/latest/download/ThinkSkip-1.0.1.apk) | 97.8 MB | `3CC64987C1D0E514BAC378D6E4EAEF15F2C6D56323970DA6FD0AD0A4EF4BC138` |

> ℹ️ **Always-latest URL** — `github.com/thinkbot-ai/thinkskip-autopilot/releases/latest` auto-redirects to the newest version. Bookmark it; the link never goes stale even when we ship v1.0.2+.

---

## Install quickly

### Windows
Double-click the `.exe`. Microsoft Defender SmartScreen appears → **"More info" → "Run anyway"**. One-time per device.

### macOS
Drag to Applications → first launch, **right-click → Open → Open**. Normal after that.

### Android
Allow "install from this source" when Chrome asks → tap Install → then **System Settings → Accessibility → ThinkSkip → turn ON**.

Full step-by-step with screenshots: see the [v1.0.1 release notes](https://github.com/thinkbot-ai/thinkskip-autopilot/releases/latest).

---

## Older versions

If you need an older release, browse all tagged releases:
**[All releases →](https://github.com/thinkbot-ai/thinkskip-autopilot/releases)**

---

## Verify your download

Compare the SHA-256 in the table above against the file you downloaded.

**Windows PowerShell**
```powershell
Get-FileHash .\ThinkSkip_1.0.1_x64-setup.exe -Algorithm SHA256
```

**macOS / Linux**
```bash
shasum -a 256 ThinkSkip_1.0.0_aarch64.dmg
```

**Android** (ADB installed)
```bash
sha256sum ThinkSkip-1.0.1.apk
```

If the hash matches the table, your download hasn't been tampered with.
