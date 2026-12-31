## Manta Browser v0.2.0 — Full Windows & Linux Parity, Inline Custom Color, Focus Mode & Browser Importer

**Manta Browser v0.2.0** delivers full 1:1 feature and design parity across **Windows** and **Linux**, a **Pure Native Rust New Tab** on both platforms (`~10–15 MB` idle RAM), live **Inline 2D Custom Color**, **Layout-Preserving Focus Mode**, a **One-Click Browser Importer**, and hardened **Zero-Zombie Clean Shutdown**.

### What's New in v0.2.0
- **Full 1:1 Linux & Windows Parity:** Linux now runs the exact same **Pure Native Rust New Tab** (GTK3 + Cairo, 0 CEF renderer processes until navigation), inline Password Autofill + Manta Save Password popup, all 4 core layouts + Auto-Hide sidebar + Focus Mode, Download Pause/Resume, automatic 10-minute Idle Deep Sleep + `malloc_trim`, and monochrome SVG toolbar icons.
- **Inline 2D Custom Color Spectrum (New Tab):** Click the rainbow Custom Color swatch inside the New Tab Appearance dock to pick any dark-tint color live with `#RRGGBB` readout — right on New Tab without redirecting to Settings.
- **Layout-Preserving Focus Mode:** Renamed from *Zen Focus* to **Focus**. Turning Focus ON hides all bars for a 100% viewport while **preserving your chosen layout** (*Classic*, *Vertical*, *Single*, or *Compact*). Hover the top or left edge (or press `Ctrl+L`) to reveal your exact layout on demand.
- **One-Click Browser Importer & `All Bookmarks`:** Automatically detects installed browsers (**Chrome, Edge, Brave, Opera, Vivaldi, Firefox** + HTML/CSV) and imports Bookmarks in exact order, History, and Contacts — placing imported folders neatly under the far-right **`All Bookmarks`** double-ribbon menu.
- **Polished Everyday Experience:** Instant typing on New Tab (auto-focused address bar), fullscreen 5-step First-Run Onboarding with live Contrast & Default Browser setup, borderless Tab Groups with enlarged subtle color dots, cleaner Omnibox suggestions, and zero-header overflow Bookmarks popup.
- **Zero-Zombie Clean Shutdown (Windows & Linux):** Hardened window close & message-loop teardown guarantees `manta` exits immediately with zero lingering headless processes on both Windows and Linux.

### Core Platform Capabilities Included
- **100% Isolated Encrypted Profiles & Hard-Locked Zero-Cache Mode** (`0 MB` disk cache, strict anti-fingerprint defaults, `.mantaprofile` cross-platform encrypted export/import).
- **Built-in AI Agent Bridge & Native MCP Server (`manta-mcp`, 21 Tools)** bound strictly to `127.0.0.1` with 32-byte random Bearer auth and 0 ms `AI: OFF` kill switch.
- **Native uBlock Origin, Cloudflare `1.1.1.1` DoH, Custom HTTP/SOCKS5 Proxy & Embedded Arti Tor (`manta-tor`)**.
- **Side-by-Side Split View (`Ctrl+Alt+S`), Natively Docked F12 DevTools, Responsive Mobile Emulation, Workspaces & Now-Playing Media Bar**.

### Release Packages Included
- **Windows (x64):** Official Installer (`MantaBrowser-Setup-v0.2.0-win64.exe`) and Portable ZIP (`MantaBrowser-v0.2.0-win64-portable.zip`)
- **Linux (x86_64 — All Distros):** Universal `.AppImage`, Debian/Ubuntu/Mint `.deb`, Fedora/RHEL/openSUSE `.rpm`, and Portable `.tar.gz` + `install.sh` (bundled Chromium 158)
- **Checksums:** `SHA256SUMS.txt` (`sha256sum -c SHA256SUMS.txt`)

> **Windows SmartScreen:** Because this release is not yet commercially code-signed, click **More info → Run anyway** on first install after verifying `SHA256SUMS.txt`.
