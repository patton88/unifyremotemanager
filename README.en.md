# UnifyRemoteManager

**Unified remote-connection auto-login manager (URM)** — one console for four remote tools: Radmin / RealVNC / MsTSC / RustDesk.

Portable (no installation) · Windows 64-bit · 15-day full-feature trial

[中文](README.md) | English

> This repository hosts the documentation and release page. The software itself is **closed-source commercial software** (see "License scope" at the end).

![Main window overview](docs/01-overview.png)

---

## What it is

URM is a **bulk connection manager and auto-login front end for servers**. It does not replace your remote clients — it sits alongside Radmin Viewer, RealVNC Viewer, MsTSC (Microsoft Remote Desktop) and RustDesk, and fills in what they lack: centralized multi-host management, automatic credential entry, remote auto-unlock of the Windows logon screen, and at-a-glance status.

Typical case: dozens of servers, three or four different remote tools, and every session means digging through notes, looking up an IP, typing a password, then unlocking a logon screen. URM collapses all of that into one list — double-click to connect.

---

## Highlights

| Feature | Details |
|---|---|
| Four tools, one list | Each entry is bound to a remote-tool type; URM launches the correct client automatically |
| One-click auto-login | Double-click an entry to connect and have credentials filled in — no keyboard input |
| Remote auto-unlock | After connecting, URM locates the remote logon password box and unlocks it, landing you on the desktop (not available in stock Radmin / RealVNC / RustDesk) |
| Lock-then-unlock | Optional LockThenUnlock flow that minimizes plaintext password exposure; one-click instant lock when you are done |
| Batch scanning | TCP reachability probe per IP + port (5 s timeout) — online/offline at a glance |
| Three views | List / icon / detail, plus a tree for grouped management |
| CSV storage | Records stored as standard CSV — bulk import/export, backup, migration |
| Fine-grained client options | MsTSC: custom RDP file, fullscreen mode, resolution, monitor, credential clearing. Radmin: private proxy and forced proxy |
| Encryption at rest | Passwords stored with AES-256-CBC; legacy RC4 data is upgraded once on startup |
| Themes and languages | Light / dark / auto; external language files, switchable without restart |

![Four remote tools in one manager](docs/02-clients.png)

![Auto-login and auto-unlock](docs/03-autologin.png)

![Batch scanning and status visualization](docs/04-scan.png)

![Data security and licensing](docs/05-security.png)

![Themes and languages](docs/06-theme.png)

---

## Download

Latest: **UnifyRemoteManager-v2.0-20261015.rar** (53,245,377 bytes / about 51 MB)

Pick the source for your region — **both serve the identical file**:

| Where you are | Recommended source |
|---|---|
| **Mainland China** | **Gitee releases** <https://gitee.com/patton88/unifyremotemanager/releases><br>Fast there; GitHub release assets are frequently throttled or interrupted on Chinese networks |
| Everywhere else | The assets on this repository's [Releases](../../releases) page |

China mirrors:

- Baidu Netdisk <https://pan.baidu.com/s/1HiRQhR-tabLEMwyKjlCzpg?pwd=ue78> code `ue78`
- Lanzou Cloud <https://wwbxj.lanzoul.com/i2bP24cvizlc?pwd=43n0> code `43n0`

Checksums (all three sources are the same file — verify after download):

```
MD5    40a54f06dc0994347dfff8da2fcb68f4
SHA256 AC1F6466424A9E5AB27FB8BB5930BAECD09C0CEFF72A96DB19178D5F762BC4DB
```

> The UI and in-app help are currently Chinese only. The program runs on non-Chinese Windows, but there is no English UI yet.

---

## Install and run

1. Extract to any folder (**not** under a managed `Program Files` directory, or record files may fail to write)
2. Run `UnifyRemoteManager.exe` — it requests administrator rights (accept the UAC prompt)
3. Supports 64-bit Windows 7 / 8 / 8.1 / 10 / 11 and the corresponding Windows Server editions
4. Remote clients must be installed separately; in-app help is available with **F1**

> **About RustDesk**: URM only launches RustDesk as an **external process** and contains none of
> its source code. The bundled RustDesk 1.4.1.83 enhanced build is derived from the official
> open-source code and is distributed under **AGPL-3.0**. Full source:
> <https://github.com/patton88/RustDesk_plugin01>

---

## Licensing and trial

- **15-day trial** with every feature enabled; remaining days are shown on the right side of the status bar
- Unlicensed, at most the **first 10 records** can be connected; after activation the limit is removed
- One operator PC = one machine code; once activated it can manage any number of target devices. **The license is perpetual and includes the v2.x series updates**
- To activate: license label on the right of the status bar → copy machine code → open <https://www.unifyrm.cn/> → submit the form → paste the activation code
- The license file is bound to the machine code of that PC; a new machine needs a new activation

> Pricing and promotions: see <https://www.unifyrm.cn/>.

---

## Changelog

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

The **documentation and screenshots** in this repository (the two README files and the `docs/` directory) are licensed under **Apache-2.0**.

**The software itself is not covered by that license.** UnifyRemoteManager is closed-source commercial software; the files inside the archive are governed by its end-user license agreement. Unauthorized redistribution, resale or commercial distribution is not permitted.

---

## Contact

- **Issues (preferred)**: this repository's [Issues](../../issues)
- Email: 153248043@qq.com
- QQ group (China only): 935846194
- Blog (Chinese): <https://www.cnblogs.com/ybmj/>
- Demo video (Chinese): <https://www.bilibili.com/video/BV1VFnP6HEU8>

---

<sub>China mirror of this repository (same docs and package): <https://gitee.com/patton88/unifyremotemanager></sub>
