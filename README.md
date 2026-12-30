<div align="center">

<img src="docs/images/hero-banner.jpg" alt="Manta Browser v0.1.0 — Private, Local-First, AI-Ready Desktop Web Browser" width="100%" />

<br />

[![Latest Release](https://img.shields.io/github/v/release/SusantiYanto/MantaBrowser?style=for-the-badge&logo=github&label=Release&color=F4F4F6&labelColor=18181C)](https://github.com/SusantiYanto/MantaBrowser/releases/latest)
[![Platforms](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-E4E4EA?style=for-the-badge&labelColor=18181C)](https://susantiyanto.github.io/MantaBrowser/)
[![AI Ready](https://img.shields.io/badge/AI%20Bridge-Native%20MCP%20(21%20Tools)-F4F4F6?style=for-the-badge&labelColor=18181C)](#-built-in-ai-agent-bridge--mcp-server)
[![License](https://img.shields.io/badge/Freeware-All%20Rights%20Reserved-9C9CA8?style=for-the-badge&labelColor=18181C)](LICENSE)

<p>
  <strong>Private by design. Encrypted locally. Built for speed &amp; AI workflows.</strong><br />
  A minimalist, ultra-lightweight desktop web browser for <strong>Windows</strong> and <strong>Linux</strong> — combining <strong>Zero Telemetry</strong>, <strong>Encrypted Local Profiles</strong>, <strong>Zero-Cache Mode</strong>, <strong>Native uBlock Origin</strong>, <strong>Built-in Tor</strong>, <strong>~10–15 MB idle RAM</strong>, and a <strong>Built-in AI Agent Bridge (MCP)</strong>.
</p>

<p>
  <a href="https://susantiyanto.github.io/MantaBrowser/"><strong>⬇ Download Manta v0.1.0</strong></a> ·
  <a href="#-why-manta"><strong>✨ Why Manta?</strong></a> ·
  <a href="#-built-in-ai-agent-bridge--mcp-server"><strong>🤖 AI Bridge &amp; MCP</strong></a> ·
  <a href="#-complete-feature-overview"><strong>✦ All Features</strong></a> ·
  <a href="#-downloads-v010"><strong>📦 Installers</strong></a> ·
  <a href="#-keyboard-shortcuts--cli"><strong>⌨️ Shortcuts &amp; CLI</strong></a>
</p>

</div>

---

## ✨ Why Manta?

Most browsers force you to choose between **privacy**, **low memory usage**, and **modern productivity**. Manta brings all of them together in one calm, monochrome desktop browser:

1. **🛡️ Truly Private &amp; Local-First (Not Just Incognito):**
   No forced accounts, no cloud tracking, and zero telemetry. Even in everyday **Profile Mode**, your bookmarks, history, tab groups, contacts, and passwords stay strictly on your device — with local encryption (**Windows DPAPI + AES-256-GCM** on Windows, **AES-256-GCM** on Linux) and portable **`.mantaprofile`** encrypted export/import between Windows and Linux.
2. **👻 Dedicated Zero-Cache Mode (`0 MB` Disk Footprint):**
   Need a clean, trace-free session without closing your active profile? Click **New Zero-Cache Window**. Disk cache is hard-locked to `0 MB`, Anti-Fingerprint protection defaults to `Strict`, session restore &amp; password capture are locked off, and temporary runtime files are wiped automatically on exit.
3. **🤖 Native AI Agent Bridge &amp; Built-in MCP Server (`manta-mcp`):**
   Connect **Claude Desktop, Cursor, Antigravity, Hermes, OpenBot**, or any MCP-compatible AI agent directly to Manta with **21 native browser-automation tools** — secured on `127.0.0.1` with a random 32-byte Bearer token and an instant **0 ms `AI: OFF` kill switch**.
4. **⚡ Ultra-Low RAM Architecture:**
   Starts at **~10–15 MB idle RAM** on Windows with a native New Tab surface and lazy engine boot. Includes **Lazy Session Restore** (`0 MB` for inactive tabs until clicked), **Auto-Sleep Idle Tabs** (`Unload 0 MB` or `Suspend`), configurable **Memory Limit** (`512 MB – 4 GB`), **Disk Cache Limit** (`0 MB – 1 GB`), and **Idle Deep Sleep**.
5. **🚫 Built-in Network Protection (No Extensions Needed):**
   Ships with a native **uBlock Origin** engine (offline bundled EasyList/EasyPrivacy + cosmetic filtering + 1-click updates), **Cloudflare `1.1.1.1` Encrypted DNS (DoH)** with automatic failover, custom HTTP/SOCKS5 proxy support, and 1-click **New Tor Window** powered by an embedded **Arti Tor** engine (`manta-tor`).
6. **🖤 Distraction-Free Productivity &amp; Power-User Chrome:**
   Switch between **5 layouts** (*Horizontal*, *Vertical*, *Single Sidebar*, *Compact*, *Zen Auto-Hide*), organize with **Workspaces** (16 icons) and **Persistent Tab Groups**, work side-by-side with **Split View** (`Ctrl+Alt+S`), inspect with **Natively Docked F12 DevTools**, and control background music from the sidebar **Now-Playing Media Bar**.

---

## 🖼️ Visual Showcase

<p align="center">
  <img src="docs/images/preview-appearance.jpg" alt="Manta Browser — Appearance, Layouts & Live Preview" width="100%" />
</p>

<p align="center">
  <img src="docs/images/preview-modes.jpg" alt="Manta Browser — Encrypted Local Profile vs Zero-Cache Mode" width="100%" />
</p>

---

## 🤖 Built-in AI Agent Bridge &amp; MCP Server

Manta is one of the first desktop browsers with a **native, zero-setup Model Context Protocol (MCP) server** (`manta-mcp`) and a **Local Agent Bridge** built directly into the browser — no Playwright installs, no Chrome debugging flags, and no cloud relay required.

### Two Seamless Workflows
- **Isolated Auto-Spawn Mode:** When your AI client calls a browser tool and no window has `AI: ON`, Manta automatically spawns a clean detached browser window for the agent.
- **Live Collaboration Mode (`AI: ON`):** Toggle **AI Bridge: ON** inside your active Manta window to collaborate side-by-side with your AI agent on logged-in pages — then click **`AI: OFF`** to instantly close the local port and revoke access in **0 ms**.

### Strict Localhost Security
- Binds strictly to **`127.0.0.1`** on an ephemeral local port (never exposed to LAN/internet).
- Generates a fresh **cryptographically random 32-byte Bearer token** per session (constant-time verification).
- Bounded concurrent connections and automatic cleanup when the window closes or `AI: OFF` is toggled.

### Quick Setup for Claude Desktop / Cursor / Antigravity
Add `manta-mcp` (installed alongside `manta`) to your MCP client configuration:

```json
{
  "mcpServers": {
    "manta-browser": {
      "command": "manta-mcp",
      "args": []
    }
  }
}
```

### 21 Built-in MCP Tools
| Category | Available Tools |
| :--- | :--- |
| **Windows &amp; Tabs** | `list_windows`, `select_window`, `list_tabs`, `new_tab`, `switch_tab`, `close_tab` |
| **Navigation** | `navigate`, `back`, `forward`, `reload` |
| **Page Inspection &amp; Interaction** | `snapshot` *(clean DOM/accessibility map)*, `click`, `type`, `press_key`, `scroll`, `eval_js` |
| **Capture &amp; Debugging** | `screenshot`, `print_to_pdf`, `get_console_logs` |
| **Privacy Controls** | `toggle_ublock`, `toggle_tor` |

---

## ✦ Complete Feature Overview

| Category | What's Built In |
| :--- | :--- |
| **🛡️ Privacy &amp; Local Security** | Zero telemetry &amp; zero accounts · **Encrypted Password Vault** (Windows DPAPI + AES-256-GCM / Linux AES-256-GCM) with **Shadow-DOM Inline Autofill** &amp; Strong Password Generator · **Contacts Autofill Vault** · **`.mantaprofile` Encrypted Export/Import** (portable Windows ↔ Linux backup) · **Per-Site Shields &amp; Permissions (`🔒`)** (Camera, Mic, Location, Notifications, Sound, Popups, Per-Site uBlock &amp; Fingerprint override) · **Per-Website Cache &amp; Cookie Inspector** with Shift-click batch deletion. |
| **👻 Zero-Cache Mode** | 1-click **New Zero-Cache Window** (`--no-profile`) alongside your daily profile · Disk Cache hard-locked to `0 MB` · Anti-Fingerprint protection locked to `Balanced / Strict / Maximum` (`Off` disabled) · Session restore &amp; password capture locked OFF · Automatic temp folder purge on exit. |
| **🌐 Network &amp; Anonymity** | **Native uBlock Origin** (offline EasyList/EasyPrivacy + cosmetic filters + scriptlets + 1-click live updates) · **Cloudflare `1.1.1.1` Encrypted DNS (DoH)** with automatic failover · Custom **HTTP / SOCKS5 Proxy** · **Built-in Tor Mode (`--tor`)** via embedded **Arti Tor** (`manta-tor`) with fail-closed routing. |
| **⚡ Performance &amp; RAM** | Native lightweight New Tab (`~10–15 MB` idle RAM on Windows) · **Lazy Session Restore** (`0 MB` inactive tabs) · **Auto-Sleep Idle Tabs** (`5m / 10m / 15m / 30m / 60m`, `Unload 0 MB` or `Suspend`) · **Memory Limit** (`Off / 512 MB / 1 GB / 2 GB / 4 GB`) · **Disk Cache Limit** (`Zero-Cache / 128 MB – 1 GB`) · **Idle Deep Sleep** when minimized. |
| **🎨 Layouts &amp; Visual Craft** | **5 Layouts:** `Horizontal (Classic)`, `Vertical Sidebar`, `Single Sidebar`, `Compact`, and `Zen Auto-Hide` · **9 Dark Themes + Custom Hex** (`Obsidian`, `Midnight`, `Nordic`, `Forest`, `Rosewood`, `Amber`, `Crimson`, `Amethyst`, `Graphite`) · **Surface Contrast Slider** · **Windows 11 Mica / Frosted Acrylic / Solid** surfaces · **Custom New Tab Wallpapers** &amp; subtle **Dot-Grid** canvas · **4-Step First-Run Onboarding (`manta://welcome`)**. |
| **🗂️ Tabs, Media &amp; Files** | **Workspaces** (up to 9 spaces, 16 monochrome icons, background audio indicator) · **Persistent Tab Groups** (monochrome open/closed folder, static color rail, drag-to-group, dormant saved tabs) · **Bookmark Folders** · **Cross-Window Tab Drag &amp; Merge** · **Sidebar Now-Playing Media Bar + Album Art** (controls background tabs/workspaces) · **Smart Omnibox** (`Tab` inline URL autocomplete + 9 search engines: Google, DuckDuckGo, Brave, Startpage, Perplexity, Ecosia, Qwant, Bing, Yahoo) · **Built-in Local File Viewer** (PDF, images, audio, video, JSON, CSV, text) · **Download Manager (`Ctrl+J`)** &amp; **History with Favicons &amp; Shift-Select (`Ctrl+H`)**. |
| **🧩 Developer &amp; Power Tools** | **Side-by-Side Split View (`Ctrl+Alt+S`)** with paired tab indicators &amp; swap/resize · **Natively Docked F12 / Inspect DevTools** (merged right pane with Pop Out &amp; Close) · **Responsive Mobile Device Emulation** (`iPhone 15`, `Pixel 8`, `iPad Mini`, `Desktop HD`, Rotate) · **Right-Click Page Tools** (*View Page Source*, *Save Page as HTML*, *Save Full-Page Top-to-Bottom Screenshot PNG*, *Inspect*) · **Custom Keyboard Shortcuts Editor (`manta://settings/shortcuts`)**. |

---

## 📊 At-a-Glance Comparison

| Capability | **Manta Browser** | Chrome / Edge | Brave | Zen / Arc |
| :--- | :---: | :---: | :---: | :---: |
| **Zero Telemetry &amp; No Account Required** | **Yes** | No | Partial | Partial / No |
| **Hard-Locked Zero-Cache Window (`0 MB` Disk)** | **Yes** | No | No | No |
| **Built-in AI Agent Bridge &amp; Native MCP (21 Tools)** | **Yes** | No | No | No |
| **Native uBlock Origin Built In** | **Yes** | No | Built-in Shields | Extension |
| **Built-in Tor Window** | **Yes (Arti)** | No | Yes | No |
| **Idle RAM (Windows New Tab / Deep Sleep)** | **~10–15 MB** | ~250–500 MB | ~200–400 MB | ~350–600 MB |
| **5 Layouts + Workspaces + Split View + Docked F12** | **Yes** | Partial | Partial | Yes |
| **Portable `.mantaprofile` Win ↔ Linux Backup** | **Yes** | Cloud Sync | Sync Chain | Cloud / Sync |

---

## 📦 Downloads (v0.1.0)

Visit the [**Manta Download Website**](https://susantiyanto.github.io/MantaBrowser/) (auto-detects your OS) or download directly from [**GitHub Releases (v0.1.0)**](https://github.com/SusantiYanto/MantaBrowser/releases/latest):

### 🪟 Windows (Windows 10 &amp; Windows 11, x64)
| Package | File | Description |
| :--- | :--- | :--- |
| **Windows Installer (Recommended)** | `MantaBrowser-Setup-v0.1.0-win64.exe` | Official installer (`~8.2 MB`) — per-user install (no admin required), Default Browser registration, WebView2 check, &amp; clean uninstaller |
| **Windows Portable** | `MantaBrowser-v0.1.0-win64-portable.zip` | Extract and run `manta.exe` directly (`portable.flag` included) |

### 🐧 Linux (`x86_64` — All Major Distributions)
| Distribution / Format | File | Install / Run Command |
| :--- | :--- | :--- |
| **Universal Linux (AppImage)** | `MantaBrowser-v0.1.0-linux-x86_64.AppImage` | `chmod +x MantaBrowser-*.AppImage && ./MantaBrowser-*.AppImage` |
| **Ubuntu / Debian / Mint / Pop!_OS / Kali** | `manta-browser_0.1.0_amd64.deb` | `sudo apt install ./manta-browser_0.1.0_amd64.deb` |
| **Fedora / Nobara / RHEL / openSUSE** | `manta-browser-0.1.0-1.x86_64.rpm` | `sudo dnf install ./manta-browser-0.1.0-1.x86_64.rpm` |
| **Arch / Manjaro / Manual** | `MantaBrowser-v0.1.0-linux-x86_64.tar.gz` | `tar -xzf MantaBrowser-*.tar.gz && cd manta-linux-x86_64 && ./install.sh` |

> 🔐 **Integrity Verification:** Verify every download against `SHA256SUMS.txt` on the Releases page (`sha256sum -c SHA256SUMS.txt`).
>
> 🪟 **Windows SmartScreen Note:** Because this release is not yet commercially code-signed, Windows SmartScreen may show a prompt on first install — click **More info → Run anyway** after verifying `SHA256SUMS.txt`.

---

## ⌨️ Keyboard Shortcuts &amp; CLI

### Essential Shortcuts *(fully customizable in `manta://settings/shortcuts`)*

| Shortcut | Action |
| :---: | :--- |
| `Ctrl + T` / `Ctrl + W` | New tab / Close tab |
| `Ctrl + Shift + T` | Reopen closed tab |
| `Ctrl + L` + `Tab` | Focus address bar + inline autocomplete |
| `Ctrl + Alt + S` | Toggle side-by-side Split View |
| `F12` / `Ctrl + Shift + I` | Toggle Docked DevTools / Inspect |
| `Ctrl + Alt + ← / →` | Switch previous / next Workspace |
| `Ctrl + Shift + 1..9` | Jump directly to Workspace 1–9 |
| `Ctrl + Shift + B` | Toggle Bookmarks Bar |
| `Ctrl + Shift + S` | Capture Full-Page Screenshot (PNG) |
| `Ctrl + H` / `Ctrl + J` / `Ctrl + ,` | History / Downloads / Settings |

### CLI Flags

```bash
manta                           # Launch Manta Browser (default profile or first-run onboarding)
manta --no-profile              # Launch an isolated Zero-Cache Window (0 MB disk cache)
manta --tor                     # Launch a fail-closed Tor Window (embedded Arti Tor)
manta --profile <name>          # Launch with a specific local encrypted profile
manta --agent-auto              # Launch with Local AI Agent Bridge active
manta-mcp                       # Run the built-in MCP Server (JSON-RPC 2.0 over stdio)
manta manta://welcome           # Re-open First-Run Onboarding anytime
manta https://example.com       # Open URL directly
```

---

## License

<div align="center">
  <sub>&copy; 2026 <strong>Manta Browser</strong> · Freeware · <a href="LICENSE">All Rights Reserved</a></sub>
</div>
