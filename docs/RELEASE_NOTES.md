## Manta Browser v0.1.0 — Private, Local-First, AI-Ready Desktop Web Browser

**Manta Browser** is a lightweight, monochrome desktop web browser for **Windows** and **Linux** — combining **Zero Telemetry**, **Encrypted Local Profiles**, **Zero-Cache Mode**, **Built-in AI Agent Bridge & Native MCP Server (21 Tools)**, **Native uBlock Origin**, **Built-in Tor**, and **~10–15 MB idle RAM**.

### Key Highlights
- **Privacy-First & 100% Local:** Zero accounts, zero telemetry, locally encrypted Password & Contacts Vault (Windows DPAPI + AES-256-GCM / Linux AES-256-GCM) with Shadow-DOM inline autofill, per-site shields & cookie/cache inspector, plus portable `.mantaprofile` cross-platform encrypted export/import.
- **Hard-Locked Zero-Cache Mode:** Open a `New Zero-Cache Window` alongside your daily profile with `0 MB` disk cache locked, strict anti-fingerprint defaults, and automatic temp cleanup on exit.
- **Built-in AI Agent Bridge & MCP Server (`manta-mcp`):** 21 native MCP tools for Claude Desktop, Cursor, Antigravity, Hermes & OpenBot — strictly bound to `127.0.0.1` with a random 32-byte Bearer token and instant 0 ms `AI: OFF` kill switch.
- **Native uBlock Origin, DoH & Built-in Tor:** Offline bundled EasyList/EasyPrivacy ad & tracker blocker with 1-click updates, Cloudflare `1.1.1.1` Encrypted DNS (DoH), custom HTTP/SOCKS5 proxy, and embedded Arti Tor (`manta-tor`).
- **Ultra-Low RAM Engineering:** Native New Tab surface (`~10–15 MB` idle on Windows), Lazy Session Restore, Auto-Sleep Idle Tabs (`0 MB` unload), Memory Limit (`512 MB – 4 GB`), Disk Cache Limit, and Idle Deep Sleep.
- **Power-User Workspace:** 5 Layouts (`Horizontal`, `Vertical`, `Single`, `Compact`, `Zen`), 9 dark themes + Custom Hex + Mica/Acrylic, Workspaces (16 icons), persistent Tab Groups, Bookmark Folders, side-by-side Split View (`Ctrl+Alt+S`), natively Docked F12 DevTools, Responsive Device Emulation, Dual Save-As (HTML & Full-Page PNG Screenshot), Built-in Local File Viewer, Sidebar Now-Playing Media Bar, and 4-Step First-Run Onboarding (`manta://welcome`).

### Release Packages Included
- **Windows (x64):** Official Installer (`MantaBrowser-Setup-v0.1.0-win64.exe`) and Portable ZIP (`MantaBrowser-v0.1.0-win64-portable.zip`)
- **Linux (x86_64 — All Distros):** Universal `.AppImage`, Debian/Ubuntu/Mint `.deb`, Fedora/RHEL/openSUSE `.rpm`, and Portable `.tar.gz` + `install.sh` (bundled Chromium 158)
- **Checksums:** `SHA256SUMS.txt` (`sha256sum -c SHA256SUMS.txt`)

> **Windows SmartScreen:** Because this release is not yet commercially code-signed, click **More info → Run anyway** on first install after verifying `SHA256SUMS.txt`.
