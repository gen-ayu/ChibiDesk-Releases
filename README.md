# ChibiDesk Releases

Official download and auto-updater distribution repository for **ChibiDesk**, a lightweight Windows desktop companion and live wallpaper application built with Tauri, Rust, and native Windows rendering.

This repository hosts public releases, changelogs, and signed updater manifests only.

---

## Download

| Channel | Link | Updates |
| --- | --- | --- |
| **Microsoft Store** *(recommended)* | [Get ChibiDesk on Microsoft Store](https://apps.microsoft.com/detail/9NRHRQXXHN8Z?hl=en-us&gl=IN&ocid=pdpshare) | Managed automatically by Microsoft Store |
| **Standalone Installer (x64)** | [Download Latest Release](https://github.com/gen-ayu/ChibiDesk-Releases/releases/latest) | Built-in signed auto-updater via `latest.json` |

### Release Assets Explained

Each standalone release includes three files—you only need to download the `.msi`:

| File | Purpose |
| --- | --- |
| `ChibiDesk_<version>_x64_en-US.msi` | Windows x64 standalone installer |
| `ChibiDesk_<version>_x64_en-US.msi.sig` | Minisign cryptographic signature used by the in-app updater |
| `latest.json` | Updater manifest read from `releases/latest/download/latest.json` |

> **Note:** GitHub automatically attaches `Source code (zip)` and `Source code (tar.gz)` links to every release. This repository contains no application source code, so those archives contain only `README.md`.

---

## What's Inside ChibiDesk

- **Native Desktop Overlays** — DirectComposition-backed overlay rendering designed for low background overhead.
- **Video Wallpapers** — Local video wallpaper playback powered by bundled `libmpv`.
- **8 Built-In Procedural Wallpapers** — Aurora Fjord, Koi, Lo-Fi Rain, Matrix, Nebula, Sakura, Synthwave, and Void.
- **6 Built-In Mascot Stickers** — Bundled transparent WebP stickers (5 animated + 1 static) with Negative Color support and persistent placement across restarts.
- **Lightweight Tray Workflow** — Dedicated tray settings flyout with clean WebView2 teardown on close and exit.
- **Hardened Asset Library** — Strict local media path validation and explicit external-link allowlisting.

---

## System Requirements

- **OS:** Windows 10 (version 1809 / build `17763` or later) or Windows 11
- **Architecture:** 64-bit (`x64`)
- **Runtime:** Microsoft Edge WebView2 Runtime *(pre-installed on Windows 11 and most up-to-date Windows 10 systems)*

---

## Installation

### Standalone `.msi`
1. Download `ChibiDesk_1.0.1_x64_en-US.msi` from the [v1.0.1 release](https://github.com/gen-ayu/ChibiDesk-Releases/releases/tag/v1.0.1) (or [Latest](https://github.com/gen-ayu/ChibiDesk-Releases/releases/latest)).
2. Run the installer and follow the setup prompts.
3. Launch **ChibiDesk** from the Start Menu or desktop.

> **Note on Windows SmartScreen:** The standalone `.msi` is signed with a Tauri updater key for update verification rather than a Windows Authenticode certificate, so Windows SmartScreen may show an unrecognized publisher warning on first run. Choose **More info → Run anyway** if you downloaded it directly from this repository, or install the Microsoft-signed build from the [Microsoft Store](https://apps.microsoft.com/detail/9NRHRQXXHN8Z?hl=en-us&gl=IN&ocid=pdpshare).

### Upgrading from Older Versions
Existing standalone installations automatically check:

```text
https://github.com/gen-ayu/ChibiDesk-Releases/releases/latest/download/latest.json
```

Before installing an update, ChibiDesk verifies the `.msi` against the public key embedded in the app. You can also run the latest `.msi` directly to upgrade in place.

---

## Version History

### v1.0.1 — December 26, 2026
Current release of ChibiDesk for Windows x64.

- Native DirectComposition overlays
- `libmpv` video wallpaper playback
- 6 built-in mascot stickers (5 animated + 1 static)
- Clean WebView2 tray teardown on close and exit
- Hardened filesystem/IPC containment and explicit allowlisted external-link handling
- Explorer recovery fixes and live tray-to-editor overlay sync
- Signed standalone updater manifest (`latest.json`)

**Standalone artifact:** `ChibiDesk_1.0.1_x64_en-US.msi` (`58.65 MB`, x64)

---

## Support & Community

- **Issues & Releases:** [github.com/gen-ayu/ChibiDesk-Releases](https://github.com/gen-ayu/ChibiDesk-Releases)
- **Community & Feedback:** [Discord](https://discord.gg/mna3gttyQ)

---

## Credits & Third-Party Notices

- **Ayush** — Lead Developer
- **ChibiDesign Team** — UI Design
- **Icons:** [Lucide Icons](https://lucide.dev/)

Built with open-source software and runtimes:
- [Tauri](https://tauri.app/)
- [windows-rs](https://github.com/microsoft/windows-rs)
- [Serde](https://serde.rs/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Vite](https://vite.dev/)
- `libmpv` & Microsoft Edge WebView2

---

## License

ChibiDesk is released under the [MIT License](https://opensource.org/licenses/MIT).
