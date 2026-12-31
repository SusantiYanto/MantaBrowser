<div align="center">

<img src="docs/images/hero-banner.jpg" alt="Manta Browser v0.2.0 — Native New Tab, Inline Custom Color Studio & Layout-Preserving Focus Mode" width="100%" />

<br />

[![Latest Release](https://img.shields.io/github/v/release/SusantiYanto/MantaBrowser?style=for-the-badge&logo=github&label=Release&color=F4F4F6&labelColor=18181C)](https://github.com/SusantiYanto/MantaBrowser/releases/latest)
[![Platforms](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20(1%3A1%20Parity)-E4E4EA?style=for-the-badge&labelColor=18181C)](https://susantiyanto.github.io/MantaBrowser/)
[![AI Ready](https://img.shields.io/badge/AI%20Bridge-Native%20MCP%20(21%20Tools)-F4F4F6?style=for-the-badge&labelColor=18181C)](#-built-in-ai-agent-bridge--mcp-server)
[![License](https://img.shields.io/badge/Freeware-All%20Rights%20Reserved-9C9CA8?style=for-the-badge&labelColor=18181C)](LICENSE)

<p>
  <strong>Private by design. Encrypted locally. Built for speed &amp; AI workflows.</strong><br />
  A minimalist, ultra-lightweight desktop web browser with <strong>1:1 Windows &amp; Linux parity</strong> — combining <strong>Zero Telemetry</strong>, <strong>Encrypted Local Profiles</strong>, <strong>Hard-Locked Zero-Cache Mode</strong>, <strong>Native uBlock Origin</strong>, <strong>Built-in Tor</strong>, <strong>~10–15 MB idle RAM</strong>, and a <strong>Built-in AI Agent Bridge (MCP)</strong>.
</p>

<p>
  <a href="https://susantiyanto.github.io/MantaBrowser/"><strong>⬇ Download Manta v0.2.0</strong></a> ·
  <a href="#-whats-new-in-v020"><strong>🚀 What's New</strong></a> ·
  <a href="#-visual-showcase"><strong>🖼️ Showcase</strong></a> ·
  <a href="#-built-in-ai-agent-bridge--mcp-server"><strong>🤖 AI Bridge &amp; MCP</strong></a> ·
  <a href="#-complete-feature-overview"><strong>✦ All Features</strong></a> ·
  <a href="#-downloads-v020"><strong>📦 Installers</strong></a>
</p>

</div>

---

## 🚀 What's New in v0.2.0

- **🐧 Full 1:1 Linux &amp; Windows Parity:** Linux now ships with the exact same **Pure Native Rust New Tab** (GTK3 + Cairo, **0 CEF renderer processes** until you navigate), inline password autofill + Manta Save Password popup, all layouts + Auto-Hide sidebar, Download Pause/Resume, automatic 10-minute Idle Deep Sleep + `malloc_trim`, and crisp monochrome SVG chrome.
- **🎨 Inline 2D Custom Color Spectrum (New Tab):** Pick any dark-tint theme color live directly inside the floating New Tab Appearance dock — no more jumping to Settings.
- **🎯 Layout-Preserving Focus Mode:** Toggle **Focus** ON to hide every bar for a 100% viewport while **keeping your chosen layout** (*Classic*, *Vertical*, *Single*, or *Compact*). Hover the top or left edge (or press `Ctrl+L`) to reveal your exact layout on demand.
- **📥 One-Click Browser Importer &amp; `All Bookmarks`:** Automatically detects installed browsers (**Chrome, Edge, Brave, Opera, Vivaldi, Firefox** + HTML/CSV) and imports Bookmarks in exact order, History, and Contacts — with imported bookmark folders organized cleanly under the far-right **`All Bookmarks`** double-ribbon menu.
- **⚡ Faster, Cleaner Daily Browsing:** Instant typing on New Tab (auto-focused address bar), borderless monochrome Tab Groups with enlarged subtle color dots, cleaner Omnibox suggestions, fullscreen 5-step First-Run Onboarding, and rock-solid zero-zombie clean shutdown on both Windows &amp; Linux.

---

## 🖼️ Visual Showcase

### Multitasking — Single Sidebar, Persistent Tab Groups &amp; Split View
<p align="center">
  <img src="docs/images/preview-workspace.jpg" alt="Manta Browser v0.2.0 — Single Sidebar, Borderless Tab Groups, Now-Playing Media Bar & Side-by-Side Split View" width="100%" />
</p>

### Developer &amp; Privacy Control — Docked F12 DevTools, Zero-Cache &amp; AI MCP
<p align="center">
  <img src="docs/images/preview-devtools.jpg" alt="Manta Browser v0.2.0 — Natively Docked F12 DevTools, Site Security & Privacy Shields, and Localhost AI MCP Bridge" width="100%" />
</p>

---

## ✨ Why Manta?

Most browsers force you to choose between **privacy**, **low memory usage**, and **modern productivity**. Manta brings all of them together in one calm, monochrome desktop browser:

1. **🛡️ Truly Private &amp; Local-First (Not Just Incognito):**
   No forced accounts, no cloud tracking, and zero telemetry. Even in everyday **Profile Mode**, every profile is **100% isolated** (separate cookies, cache, bookmarks, history, tab groups, session, contacts, and passwords) — with local encryption (**Windows DPAPI + AES-256-GCM** on Windows, **AES-256-GCM** on Linux) and portable **`.mantaprofile`** encrypted export/import between Windows and Linux.
2. **👻 Dedicated Zero-Cache Mode (`0 MB` Disk Footprint):**
   Need a trace-free session without closing your active profile? Click **Open Zero-Cache Window** right on New Tab. Disk cache is hard-locked to `0 MB`, Anti-Fingerprint protection defaults to `Strict`, history/session/password capture are locked OFF, and temporary runtime files are wiped automatically on exit.
3. **🤖 Native AI Agent Bridge &amp; Built-in MCP Server (`manta-mcp`):**
   Connect **Claude Desktop, Cursor, Antigravity, Hermes, OpenBot**, or any MCP-compatible AI agent directly to Manta with **21 native browser-automation tools** — secured on `127.0.0.1` with a random 32-byte Bearer token and an instant **0 ms `AI: OFF` kill switch**.
4. **⚡ Ultra-Low RAM Architecture:**
   Starts at **~10–15 MB idle RAM** with a **Pure Native Rust New Tab** (Windows &amp; Linux) and lazy engine boot. Includes **Lazy Session Restore** (`0 MB` inactive tabs), **Auto-Sleep Idle Tabs** (`Unload 0 MB` or `Suspend`), configurable **Memory Limit** (`512 MB – 4 GB`), **Disk Cache Limit**, and **Idle Deep Sleep**.
5. **🚫 Built-in Network Protection (No Extensions Needed):**
   Ships with a native **uBlock Origin** engine (offline bundled EasyList/EasyPrivacy + cosmetic filtering + 1-click updates), **Cloudflare `1.1.1.1` Encrypted DNS (DoH)** with automatic failover, custom HTTP/SOCKS5 proxy support, and 1-click **New Tor Window** powered by an embedded **Arti Tor** engine (`manta-tor`).
6. **🖤 Calm Monochrome Craft &amp; Power Tools:**
   Switch seamlessly between **4 Layouts** (*Classic*, *Vertical*, *Single Sidebar*, *Compact*) + independent **Focus Mode**, organize with **Workspaces** and borderless **Persistent Tab Groups**, work side-by-side with **Split View** (`Ctrl+Alt+S`), inspect with **Natively Docked F12 DevTools**, and control background audio from the **Now-Playing Media Bar**.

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

| Category | What's Built In (1:1 Windows &amp; Linux) |
| :--- | :--- |
| **🛡️ Privacy &amp; Local Security** | Zero telemetry &amp; zero accounts · **100% Isolated Local Profiles** · **Encrypted Password Vault** (Windows DPAPI + AES-256-GCM / Linux AES-256-GCM) with **Shadow-DOM Inline Autofill**, Manta Save Password popup &amp; Strong Password Generator · **Contacts Autofill Vault** · **`.mantaprofile` Encrypted Export/Import** (portable Win ↔ Linux backup) · **Per-Site Shields &amp; Permissions (`🔒`)** · **Per-Website Cache &amp; Cookie Inspector** with Shift-click batch deletion. |
| **👻 Zero-Cache Mode** | 1-click **Open Zero-Cache Window** (`--no-profile`) directly from New Tab without closing your profile · Disk Cache hard-locked to `0 MB` · Anti-Fingerprint protection locked to `Balanced / Strict / Maximum` (`Off` disabled) · History, session restore &amp; password capture locked OFF · Automatic temp folder purge on exit. |
| **🌐 Network &amp; Anonymity** | **Native uBlock Origin** (offline EasyList/EasyPrivacy + cosmetic filters + scriptlets + 1-click live updates) · **Cloudflare `1.1.1.1` Encrypted DNS (DoH)** with automatic failover · Custom **HTTP / SOCKS5 Proxy** · **Built-in Tor Mode (`--tor`)** via embedded **Arti Tor** (`manta-tor`) with fail-closed routing. |
| **⚡ Performance &amp; RAM** | **Pure Native Rust New Tab** on both Windows &amp; Linux (`~10–15 MB` idle RAM, 0 engine processes until navigation) · **Lazy Session Restore** (`0 MB` inactive tabs) · **Auto-Sleep Idle Tabs** (`5m – 60m`, `Unload 0 MB` or `Suspend`) · **Memory Limit** (`512 MB – 4 GB`) · **Disk Cache Limit** · **Idle Deep Sleep** + working-set trim / `malloc_trim` · **Zero-Zombie Clean Shutdown**. |
| **🎨 Layouts &amp; Visual Craft** | **4 Core Layouts + Independent Focus Mode:** `Classic`, `Vertical Sidebar` (`Expanded` / `Auto-Hide` / `Compact`), `Single Sidebar`, `Compact`, plus **Focus** (auto-hides all bars while preserving your chosen layout) · **9 Dark Themes + Inline 2D Custom Color Spectrum** · **Live Color Contrast Slider** · **Custom New Tab Wallpapers** &amp; subtle **Dot-Grid** canvas · **Fullscreen 5-Step First-Run Onboarding (`manta://welcome`)**. |
| **🗂️ Tabs, Bookmarks &amp; Migration** | **One-Click Browser Importer** (Chrome, Edge, Brave, Opera, Vivaldi, Firefox, HTML/CSV) · Imported folders neatly accessible in far-right **`All Bookmarks`** double-ribbon menu · **Workspaces** (up to 9 spaces, 16 monochrome icons) · **Borderless Persistent Tab Groups** (drag-to-group, dormant saved tabs) · **Cross-Window Tab Drag &amp; Merge** · **Now-Playing Media Bar + Album Art** · **Smart Omnibox** (`Tab` inline autocomplete + 9 search engines) · **Download Manager with Pause/Resume (`Ctrl+J`)** &amp; **History with Favicons &amp; Shift-Select (`Ctrl+H`)**. |
| **🧩 Developer &amp; Power Tools** | **Side-by-Side Split View (`Ctrl+Alt+S`)** with paired tab indicators &amp; swap/resize · **Natively Docked F12 / Inspect DevTools** (merged right pane with Pop Out &amp; Close) · **Responsive Mobile Device Emulation** (`iPhone 15`, `Pixel 8`, `iPad Mini`, `Desktop HD`, Rotate) · **Built-in Local File Viewer** (PDF, images, audio, video, JSON, CSV) · **Right-Click Page Tools** (*View Page Source*, *Save Page as HTML*, *Save Full-Page PNG Screenshot*, *Inspect*) · **Custom Keyboard Shortcuts Editor**. |

---

## 📊 At-a-Glance Comparison

| Capability | **Manta Browser v0.2.0** | Chrome / Edge | Brave | Zen / Arc |
| :--- | :---: | :---: | :---: | :---: |
| **Zero Telemetry &amp; No Account Required** | **Yes (100% Local)** | No | Partial | Partial / No |
| **Hard-Locked Zero-Cache Window (`0 MB` Disk)** | **Yes** | No | No | No |
| **Built-in AI Agent Bridge &amp; Native MCP (21 Tools)** | **Yes (Native)** | No | No | No |
| **Native uBlock Origin + Built-in Tor (Arti)** | **Yes** | No | Shields + Tor | Extension only |
| **Pure Native Rust New Tab (`~10–15 MB` Idle RAM)** | **Yes (Win + Linux)** | ~250–500 MB | ~200–400 MB | ~350–600 MB |
| **4 Layouts + Layout-Preserving Focus + Split View + Docked F12** | **Yes** | Partial | Partial | Partial |
| **Portable Encrypted Win ↔ Linux `.mantaprofile`** | **Yes** | Cloud Sync | Sync Chain | Cloud / Sync |

---

## 📦 Downloads (v0.2.0)

Visit the [**Manta Download Website**](https://susantiyanto.github.io/MantaBrowser/) (auto-detects your OS) or download directly from [**GitHub Releases (v0.2.0)**](https://github.com/SusantiYanto/MantaBrowser/releases/latest):

### 🪟 Windows (Windows 10 &amp; Windows 11, x64)
| Package | File | Description |
| :--- | :--- | :--- |
| **Windows Installer (Recommended)** | `MantaBrowser-Setup-v0.2.0-win64.exe` | Official installer — per-user install (no admin required), Default Browser registration, WebView2 check, &amp; clean uninstaller |
| **Windows Portable** | `MantaBrowser-v0.2.0-win64-portable.zip` | Extract and run `manta.exe` directly (`portable.flag` included) |

### 🐧 Linux (`x86_64` — All Major Distributions)
| Distribution / Format | File | Install / Run Command |
| :--- | :--- | :--- |
| **Universal Linux (AppImage)** | `MantaBrowser-v0.2.0-linux-x86_64.AppImage` | `chmod +x MantaBrowser-*.AppImage && ./MantaBrowser-*.AppImage` |
| **Ubuntu / Debian / Mint / Pop!_OS / Kali** | `manta-browser_0.2.0_amd64.deb` | `sudo apt install ./manta-browser_0.2.0_amd64.deb` |
| **Fedora / Nobara / RHEL / openSUSE** | `manta-browser-0.2.0-1.x86_64.rpm` | `sudo dnf install ./manta-browser-0.2.0-1.x86_64.rpm` |
| **Arch / Manjaro / Manual** | `MantaBrowser-v0.2.0-linux-x86_64.tar.gz` | `tar -xzf MantaBrowser-*.tar.gz && cd manta-linux-x86_64 && ./install.sh` |

> 🔐 **Integrity Verification:** Verify every download against `SHA256SUMS.txt` on the Releases page (`sha256sum -c SHA256SUMS.txt`).
>
> 🪟 **Windows SmartScreen Note:** Because this release is not yet commercially code-signed, Windows SmartScreen may show a prompt on first install — click **More info → Run anyway** after verifying `SHA256SUMS.txt`.

---

## ⌨️ Keyboard Shortcuts &amp; CLI

### Essential Shortcuts *(fully customizable in `manta://settings/shortcuts`)*

| Shortcut | Action |
| :---: | :--- |
| `Ctrl + T` / `Ctrl + W` | New tab (instant typing ready) / Close tab |
| `Ctrl + Shift + T` | Reopen closed tab |
| `Ctrl + L` + `Tab` | Reveal bar &amp; focus address bar + inline autocomplete |
| `Ctrl + Shift + L` | Cycle layout (`Classic` · `Vertical` · `Single` · `Compact`) |
| `Ctrl + Alt + S` | Toggle side-by-side Split View |
| `F12` / `Ctrl + Shift + I` | Toggle Natively Docked DevTools / Inspect |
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
