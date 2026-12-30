# Mini IDM Turbo Pro

![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-blue?logo=windows)
![Version](https://img.shields.io/badge/Version-v1.1-green)
![License](https://img.shields.io/badge/License-Freeware-lightgrey)

**Mini IDM Turbo Pro** is a lightweight, fast, and free Windows download manager built to accelerate everyday file downloads and simplify media grabbing from popular websites—all in one clean desktop interface with zero ads or bundleware.

---

## 🎯 What It Does

Mini IDM Turbo Pro acts as a reliable replacement for basic browser downloaders. Instead of downloading files through a single slow connection, it splits direct file downloads into multiple segments in parallel using **`aria2c`**, helping you reach faster, more stable speeds with pause and resume support.

For online videos and audio, it integrates **`yt-dlp`** and **`FFmpeg`** directly into the app, allowing you to grab and merge media from popular platforms without relying on sketchy third-party converter websites.

---

## ✨ Key Features

### ⚡ Fast Segmented Downloading
- **Multi-Connection Engine:** Uses `aria2c` JSON-RPC to split direct downloads into multiple simultaneous segments for maximum speed.
- **Pause & Resume Support:** Safely pause large downloads and resume them later without starting over.
- **Speed Limiter:** Built-in bandwidth limiter so you can cap download speeds and keep your internet smooth for browsing, streaming, or gaming.

### 🎬 Built-in Media & Video Downloader
- **Automatic Merging:** Uses `FFmpeg` in the background to combine separate video and audio streams cleanly into ready-to-play files.

#### Supported Sites
- **YouTube** (`youtube.com`, `youtu.be`)
- **Twitter / X** (`twitter.com`, `x.com`)
- **TikTok** (`tiktok.com`, `vt.tiktok.com`)
- **Instagram** (`instagram.com`, `instagr.am`)
- **Facebook** (`facebook.com`, `fb.watch`)
- **Vimeo** (`vimeo.com`)
- **Reddit** (`reddit.com`, `v.redd.it`)
- **Dailymotion** (`dailymotion.com`, `dai.ly`)
- **Twitch** (`twitch.tv`, `clips.twitch.tv`)
- **Pinterest** (`pinterest.com`, `pin.it`)
- **SoundCloud** (`soundcloud.com`)

> **Note:** DRM-protected sites are not supported.

### 🖥️ Smart Desktop Workflow
- **Local Integration Server:** Runs a lightweight local server (port `9666`) for smooth link handling and integration.
- **System Tray Support:** Minimize the app to the Windows system tray to keep downloads running quietly in the background without cluttering your taskbar.
- **History & Settings Persistence:** Automatically remembers your completed download history and custom preferences across sessions.
- **Clean, Ad-Free Interface:** Lightweight desktop UI with no pop-ups, no toolbars, and no hidden software bundled in the installer.

---

## 📸 Screenshots

<img width="1058" height="579" alt="Screenshot_36" src="https://github.com/user-attachments/assets/f003c32f-ab52-486c-9e8a-17a4a60201b4" />
<img width="1056" height="568" alt="Screenshot_38" src="https://github.com/user-attachments/assets/c5102c16-7794-4281-bfbc-555d3a36ae7c" />


---

## ⬇️ Download

Get the latest Windows installer from the **Releases** page:

- **[Download Mini IDM Turbo Pro v1.1 (Windows Installer)](https://github.com/cheesekeju/mini-idm-turbo-pro/releases/latest)**

### System Requirements
- **OS:** Windows 10 or Windows 11 (64-bit)
- **Storage:** ~150 MB free disk space
- **Internet:** Active connection required for downloading files and media

---

## 🔐 File Verification & Security

Because this software is distributed as freeware without a commercial EV code-signing certificate, Windows SmartScreen or some antivirus programs may display an unrecognized-app warning on first run. You can verify the installer integrity using the **VirusTotal** scan link and **SHA-256 checksum** provided alongside the file on the Releases page.

**Verify on Windows (Command Prompt):**
```cmd
certutil -hashfile MiniIDM_TurboPro_Setup_v1.1.exe SHA256
```

| File Name | SHA-256 Checksum | VirusTotal |
| :--- | :--- | :--- |
| `MiniIDM_TurboPro_Setup_v1.1.exe` | `9c42e8525e50a17d03e31bc14010ea09e74fccb4036b5de37b8486d900ebe7ea` | [View Scan Report](https://www.virustotal.com/gui/file/9c42e8525e50a17d03e31bc14010ea09e74fccb4036b5de37b8486d900ebe7ea) |


## 📝 Changelog

### v1.1 (December 2026)
- Expanded built-in media downloader support (11 major video & audio platforms).
- General improvements and bug fixes.

### v1.0 (December 2026)
- Initial public release.
- Multi-threaded segmented downloading via `aria2c`.
- Built-in media downloader powered by `yt-dlp` and `FFmpeg`.
- Bandwidth limiter, download history, settings persistence, and system tray support.

---

## 💬 Support & License

- **Bug Reports & Feedback:** Open an issue in the **Issues** tab on this repository.
- **Support Development:** If you find this tool useful, you can support future updates via the **Support Dev** button inside the app.
- **Privacy:** Runs locally on your computer and does not collect, track, or upload personal browsing data.
- **License:** **Freeware (Closed Source)**. Free to download and use; redistribution with modifications or bundling with adware is prohibited.
