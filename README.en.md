# UnifyRemoteManager

**Unified remote-connection auto-login manager (URM)** — one console for seven remote tools: Radmin / RealVNC / MsTSC / TigerVNC / TightVNC / UltraVNC / RustDesk.

Portable (no installation) · Windows 64-bit · 15-day full-feature trial

[中文](README.md) | English

> This repository hosts the documentation and release page. The software itself is **closed-source commercial software** (see "License scope" at the end).

![Main window overview](docs/01-overview.png)

---

## What it is

URM is a **bulk connection manager and auto-login front end for servers**. It does not replace your remote clients — it sits alongside Radmin Viewer, RealVNC Viewer, MsTSC (Microsoft Remote Desktop), TigerVNC, TightVNC, UltraVNC and RustDesk, and fills in what they lack: centralized multi-host management, automatic credential entry, remote auto-unlock of the Windows logon screen, and at-a-glance status.

Typical case: dozens of servers, four or five different remote tools, and every session means digging through notes, looking up an IP, typing a password, then unlocking a logon screen. URM collapses all of that into one list — double-click to connect.

---

## Highlights

| Feature | Details |
|---|---|
| Seven tools, one list | Each entry is bound to a remote-tool type; URM launches the correct client automatically |
| One-click auto-login | Double-click an entry to connect and have credentials filled in — no keyboard input |
| Remote auto-unlock | After connecting, URM locates the remote logon password box and unlocks it, landing you on the desktop (not available in stock Radmin / RealVNC / RustDesk) |
| Auto-connect on startup | Add frequent servers to an auto-connect list; their windows open automatically after login |
| Auto-reconnect on drop | Reconnects automatically with 1/2/4/8/16/32/60 s backoff, switchable per machine |
| One-click window layout | Cascade / tile across all monitors without crossing bezels; session overview panel |
| Lock-then-unlock | Optional LockThenUnlock flow that minimizes plaintext password exposure; one-click instant lock when you are done |
| Batch scanning | TCP reachability probe per IP + port (5 s timeout) — online/offline at a glance |
| Three views | List / icon / detail, plus a tree for grouped management |
| CSV storage | Records stored as standard CSV — bulk import/export, backup, migration |
| Fine-grained client options | MsTSC: custom RDP file, fullscreen mode, resolution, monitor, credential clearing. Radmin: private proxy and forced proxy |
| Encryption at rest | Passwords stored with AES-256-CBC; legacy RC4 data is upgraded once on startup |
| Themes and languages | Light / dark / auto; external language files, switchable without restart |

![Seven remote tools in one manager](docs/02-clients.png)

![Auto-login and auto-unlock](docs/03-autologin.png)

![Batch scanning and status visualization](docs/04-scan.png)

![Data security and licensing](docs/05-security.png)

![Themes and languages](docs/06-theme.png)

---

## Download

Latest: **UnifyRemoteManager-v3.0.0.1-20261215.rar** (60,483,394 bytes / about 58 MB)

Pick the source for your region — **both serve the identical file**:

| Where you are | Recommended source |
|---|---|
| **Mainland China** | **Gitee releases** <https://gitee.com/patton88/unifyremotemanager/releases><br>Fast there; GitHub release assets are frequently throttled or interrupted on Chinese networks |
| Everywhere else | The assets on this repository's [Releases](../../releases) page |

Checksums (verify after download):

```
MD5    6db8d26974f1d1afffcb57b922bb46fa
SHA256 eff7f58c68b60706c1a8f44af0d29efa659954fc3b95336dc3010cdd51cccff2
```

> The UI and in-app help are currently Chinese only. The program runs on non-Chinese Windows, but there is no English UI yet.

---

## Install and run

1. Extract to any folder (**not** under a managed `Program Files` directory, or record files may fail to write)
2. Run `UnifyRemoteManager.exe` — it requests administrator rights (accept the UAC prompt)
3. Supports 64-bit Windows 7 / 8 / 8.1 / 10 / 11 and the corresponding Windows Server editions
4. Remote clients must be installed separately; in-app help is available with **F1**

> **About RustDesk**: URM only launches RustDesk as an **external process** and contains none of
> its source code. The bundled RustDesk enhanced build is derived from the official
> open-source code and is distributed under **AGPL-3.0**. Full source:
> <https://github.com/patton88/RustDesk_plugin01>

---

## Licensing and trial

- **15-day full-feature trial**; remaining days are shown on the right side of the status bar
- **After the trial, staying unlicensed enters a free tier**: the first 10 records and basic features (add/edit/delete records, import/export, single scan, theme switching, session overview, etc.) remain usable — no forced payment
- After activation: unlimited records, auto-connect (up to 12 entries), window layout, auto-unlock, batch scanning, private/forced proxy, and all other features
- One operator PC = one machine code; once activated it can manage any number of target devices. **The license is perpetual and includes the v3.x series updates**
- **Existing users**: v2.0 activated users can **upgrade to v3.0 for free**
- To activate: license label on the right of the status bar → copy machine code → open <https://www.unifyrm.cn/> → submit the form → paste the activation code
- The license file is bound to the machine code of that PC; a new machine needs a new activation

> Pricing and promotions: see <https://www.unifyrm.cn/>.

---

## Changelog

### v3.0 (2026-12-15)

Major revamp. Seven remote tools in one manager (TigerVNC / TightVNC / UltraVNC added),
auto-connect on startup, auto-reconnect on drop, multi-window cascade and tile, session overview;
a free tier after the trial (first 10 records + basic features); v2 users upgrade free.

### v2.0 (2026-10-15)

First public release. Four remote tools in one manager, auto-login, remote auto-unlock, batch scanning,
three views, AES-256-CBC encrypted storage, three themes and multi-language support.

---

## Disclaimer

This program is a companion utility for remote-administration clients and is intended for legitimate
remote operations only. Users are responsible for complying with applicable laws and regulations.
Any unauthorized access or illegal use is prohibited, and the user bears all consequences arising
from such use.

---

## License scope

**The software itself is closed-source commercial software.** The files inside the archive are governed by its end-user license agreement (EULA). Unauthorized redistribution, resale or commercial distribution is not permitted.

---

## Contact

- **Issues (preferred)**: this repository's [Issues](../../issues)
- Email: 153248043@qq.com
- QQ group (China only): 935846194
- Website: <https://www.unifyrm.cn/>
- Gitee download (docs and updates): <https://gitee.com/patton88/unifyremotemanager>
- Demo video (Chinese): <https://www.bilibili.com/video/BV1VFnP6HEU8>

---

<sub>China mirror of this repository (same docs and package): <https://gitee.com/patton88/unifyremotemanager></sub>
