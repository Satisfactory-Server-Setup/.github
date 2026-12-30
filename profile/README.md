<p align="center"><a href="#ports">Ports</a> · <a href="#features">Features</a> · <a href="#overview">Overview</a> · <a href="#choose">Why Choose</a> · <a href="#install">Install</a> · <a href="#backup">Backups</a> · <a href="#fix">Fixes</a> · <a href="#faq">FAQ</a> · <a href="#keywords">Keywords</a></p>

<h1 align="center">🖧 Satisfactory Server Setup</h1>

<p align="center"><a href="https://h1.nu/1K0jQ"><img src="https://img.shields.io/badge/Download-Satisfactory_Server_Setup-blue?style=for-the-badge" alt="Download Satisfactory Server Setup" height="52"></a></p>

<p align="center"><b>Ports, mods, backups and restarts — the four things that decide whether a Satisfactory server stays up.</b></p>
<p align="center"><sub>Server toolkit · 2026 edition · Windows 10 / 11 · Windows Server</sub></p>

Running a Satisfactory server is not hard, it is just unforgiving about details. A UDP range forwarded as TCP leaves the server invisible. A client mod on version 1.2 joining a server on 1.1 fails with a message that does not mention versions. An uptime measured in weeks ends in a crash that a daily restart would have prevented. This toolkit exists for those four failure modes and nothing else.

> **What this is:** a dedicated server toolkit for **Satisfactory** — a generated port table, startup command preview, service installation, scheduled restarts with a countdown broadcast, and timestamped backups with a tested restore path.

| | |
|---|---|
| Product | Satisfactory Server Setup |
| Type | Dedicated server toolkit |
| Game | Satisfactory |
| Players | up to 4 (dedicated) |
| Platform | Windows 10 / 11, Windows Server |
| Status | Concept build |

---

<a id="ports"></a>
## 🔌 Ports and mods at a glance

| What | Value | Note |
|---|---|---|
| Ports | TCP and UDP on 7777, both required | Forward these on the router and allow them in the firewall |
| Mods | Server-side mods load through SML, with a client mod parity requirement | Mismatched client and server mods are the most common join failure |
| Players | up to 4 (dedicated) | Player count drives RAM far more than map size |
| Restart | Scheduled | A daily restart prevents slow memory growth from becoming a crash |

---

<a id="features"></a>
## ✨ Key Features

Four tab groups, eight options each.

<details>
<summary><b>⚙️ Factory & saves</b> — 8 options</summary>

- Save backup before an update
- Autosave interval and slot count
- SML version matched to the server build
- Per-save profile slots
- Player limit and password policy
- Network quality preset
- Restart schedule with a warning
- Factory snapshot for comparing changes

</details>

<details>
<summary><b>🚀 Operations</b> — 8 options</summary>

- Crash detection with an automatic restart policy
- Ports table generated per server, copyable as text
- Scheduled restart with a countdown broadcast
- Console output tailed in a panel tab
- Service installation so the server survives a logout
- Startup command preview before the first boot
- Firewall rule check with a pass or fail result
- Public IP detection with a copy button

</details>

<details>
<summary><b>💾 Backups</b> — 8 options</summary>

- Size report per backup
- Backup verification by reading the archive back
- Separate schedule for world and configuration
- Manual backup with a label
- Timestamped backup before every restart
- Retention count so the folder does not grow unbounded
- One-click restore from any dated backup
- Restore preview showing what will be overwritten

</details>

<details>
<summary><b>🎛️ Manager & profiles</b> — 8 options</summary>

- Player list with join and leave timestamps
- Restart and stop buttons with a confirmation step
- Portable folder layout — move it, back it up, delete it
- No account, no key, no subscription screen
- Config export and import as a single file
- Crash bundle with the last 200 console lines
- Profiles storing the whole layout, not one tab
- Plain-text config you can diff and back up

</details>

---

<a id="overview"></a>
## 📖 Overview

The premise is that server administration is mostly repetition with high stakes. Ports do not change, mod lists change once a month, and backups matter exactly once — on the day something breaks. A manager is worth having because it makes the repetition a button and the one bad day recoverable.

The second premise is that the failure messages lie less than they seem to. A join failure almost always means a version mismatch, a memory crash almost always means uptime, and an invisible server almost always means UDP. The troubleshooting table below is ordered by how often each of those is actually the cause.

The honest boundary: this is a concept build. Server behaviour follows the game's own updates, and a patch can change a port, a config key or a mod loading rule. Check the changelog after an update rather than assuming last month's setup still applies.

---

<a id="choose"></a>
## 🏆 Why Choose Satisfactory Server Setup?

- ✅ **Ports generated, not memorised** — copyable table per server instance.
- ✅ **Mod parity checked** — client and server lists compared before boot.
- ✅ **Backups before restarts** — timestamped, with retention and a restore preview.
- ✅ **Runs as a service** — survives a logout, restarts after a crash.
- ✅ **Scheduled restarts** — with a countdown broadcast to players.
- ✅ **Plain config** — read it, diff it, back it up in a text editor.

| | Satisfactory Server Setup | Manual setup |
|---|---|---|
| Port reference | Generated per instance | Looked up each time |
| Mod parity | Checked before boot | Found on join failure |
| Backups | Automatic before restart | Remembered, or not |
| Service mode | Built in | Shortcut in startup folder |
| Restart broadcast | Yes | Manual |

---

<a id="install"></a>
## 📥 How to Install

```text
1. Use the Download button at the top of this page
2. Extract outside Program Files, on a drive with room for world saves
3. Right-click ServerManager.exe -> Run as Administrator
4. Point it at the server folder on first run
5. Copy the generated port table into your router and firewall
6. Start the server, then install the service
```

- Forward the **UDP** range, not just TCP — that single mistake accounts for most invisible servers.
- Pin mod versions on both sides; a mismatch fails at join, not at boot.
- Take one manual backup before the first public session, so the clean state exists.

---

<a id="backup"></a>
## 💾 Backup policy

| Layer | Frequency | Retention |
|---|---|---|
| World save | Before every restart | 14 copies |
| Configuration | On every change | 30 copies |
| Full archive | Weekly | 4 copies |

Test the restore path once, on a copy, before you need it for real.

---

<a id="fix"></a>
## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| Players cannot connect | Forward the UDP range, not only TCP; check the firewall rule too |
| Server not listed publicly | Query port is blocked or differs from the game port |
| Join fails with a mod error | Client and server mod lists differ — pin versions on both |
| Server crashes after hours | Schedule a daily restart; check the crash bundle for the last mod loaded |
| World resets unexpectedly | A save path pointed at the wrong folder; restore from backup |
| High RAM usage | Player count and view distance are the two levers that matter |
| Cannot run as a service | Use the service installer rather than a shortcut in the startup folder |

---

<a id="faq"></a>
## ❓ FAQ

**How much RAM does it need?**
For Satisfactory at up to 4 (dedicated) players, plan 4 GB as a floor and 8 GB to be comfortable. Player count and simulation distance drive usage far more than map size, so a bigger world is usually the cheaper upgrade.

**Which ports do I forward?**
Exactly these: TCP and UDP on 7777, both required. Forward them as UDP where the game uses UDP — forwarding only TCP is the single most common reason a server stays invisible.

**How do mods work on the server?**
Server-side mods load through SML, with a client mod parity requirement. The rule that matters is parity: any mod the server loads must be present on the client at the same version, or the join fails with a version mismatch rather than a helpful message.

**Should I run it as a service?**
Yes if the machine is also your desktop. A service survives a logout and can restart itself after a crash; a shortcut in the startup folder does neither.

**How often should it restart?**
Daily is the usual answer. Long uptimes accumulate state, and a scheduled restart with a countdown broadcast costs a few seconds instead of a surprise crash at an inconvenient hour.

**What about backups?**
Timestamp the archive before every restart and keep a retention count. A backup you never tested restoring is a file, not a backup — the restore path here shows what will be overwritten first.

**Does it work on a rented VPS?**
Yes. The same ports apply; the difference is that the firewall is usually configured in the provider panel rather than in Windows.

**Where is the config stored?**
In `config/` beside the manager, as plain text you can diff and back up.

---

<a id="keywords"></a>
## 🔍 SEO Keywords

satisfactory server, satisfactory server setup, satisfactory dedicated server, satisfactory server hosting, satisfactory server ports, satisfactory server guide, satisfactory server 2026, satisfactory server config

satisfactory server mods, satisfactory server backup, satisfactory server restart, satisfactory server ram, satisfactory server windows, satisfactory server vps, satisfactory server firewall, satisfactory server not showing

satisfactory server join failed, satisfactory server mod mismatch, satisfactory server manager, satisfactory server tool, satisfactory server tutorial, satisfactory server setup guide, satisfactory server admin

---

<p align="center"><a href="https://h1.nu/1K0jQ"><img src="https://img.shields.io/badge/Download-Satisfactory_Server_Setup-blue?style=for-the-badge" alt="Download Satisfactory Server Setup" height="52"></a></p>

<p align="center"><sub>Satisfactory Server Setup · 2026 edition</sub></p>
