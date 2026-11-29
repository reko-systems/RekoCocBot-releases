<p align="center">
  <img src="assets/banner.svg" alt="RekoCocBot – Clash of Clans bot for MuMu Player" width="100%">
</p>

<p align="center">
  <a href="https://github.com/reko-systems/RekoCocBot-releases/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/reko-systems/RekoCocBot-releases?style=for-the-badge&label=Version&color=f5c242&labelColor=1d1f2b"></a>
  <a href="https://github.com/reko-systems/RekoCocBot-releases/releases"><img alt="Total downloads" src="https://img.shields.io/github/downloads/reko-systems/RekoCocBot-releases/total?style=for-the-badge&label=Downloads&color=3fb950&labelColor=1d1f2b"></a>
  <a href="https://github.com/reko-systems/RekoCocBot-releases/releases/latest"><img alt="Released" src="https://img.shields.io/github/release-date/reko-systems/RekoCocBot-releases?style=for-the-badge&label=Released&color=58a6ff&labelColor=1d1f2b"></a>
</p>
<p align="center">
  <img alt="Windows 10/11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=flat-square&logo=windows&logoColor=white">
  <img alt="MuMu Player 12" src="https://img.shields.io/badge/MuMu%20Player-12-34c759?style=flat-square">
  <img alt="1600x900" src="https://img.shields.io/badge/Resolution-1600%C3%97900-8b949e?style=flat-square">
  <img alt="Game in English" src="https://img.shields.io/badge/Game%20language-English-8b949e?style=flat-square">
  <img alt="No admin rights" src="https://img.shields.io/badge/Admin%20rights-not%20needed-8b949e?style=flat-square">
  <img alt="Interface English / German" src="https://img.shields.io/badge/Interface-English%20%7C%20Deutsch-8b949e?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/reko-systems/RekoCocBot-releases/releases/latest">
    <img alt="Download now" src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20%20Download%20now-RekoCocBot--Setup.exe-f5c242?style=for-the-badge&labelColor=1d1f2b">
  </a>
</p>

---

## ✨ What RekoCocBot does

<table>
<tr>
<td width="50%" valign="top">

### ⚔️ Attacking & farming
- **Home village & builder base**, switches automatically after N attacks or full storages
- **Search with minimum loot** for gold, elixir and dark elixir – each on its own, "any" or "all"; thresholds can drop step by step
- **Deploy zone detected per base** – troops land at the map edge, never in the red area
- **Heroes, Clan Castle & siege machines**, ability per hero after X seconds
- **Spells** in a pattern ahead of the troops, Rage & Freeze don't overlap
- **Ranked mode**, optionally only with a full Clan Castle

</td>
<td width="50%" valign="top">

### 🏳️ Smart surrender
- Separate rules for **farming, ranked and builder base**
- By **loot** (remaining % or no progress), **damage** (target % or no progress) or **timer**
- Minimum duration per battle
- Unused spells are kept

### 🛡️ Clan
- **Auto-donate** as soon as a request shows up in chat
- **Clan Games**: picks a fitting challenge and starts it
- **Clan Capital**: raid attacks and capital gold

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏰 Village
- **Collecting**: resource bubbles, treasury, loot cart, reward popups and chests
- **Clock Tower boost** – only when it is free
- **Wall upgrades** with a reserve, "Upgrade More" for many walls at once
- Restarts the game and reconnects by itself after connection drops

</td>
<td width="50%" valign="top">

### ⏰ Schedule & profiles
- **Work and rest times** with random variation, or **24/7**
- Remaining time survives a restart
- **Several profiles** = several MuMu instances, all at the same time
- **Statistics**: loot per hour, days, charts, recent attacks

</td>
</tr>
</table>

### ⚡ Fast
| | |
|---|---|
| 📸 Screenshot | **~60 ms** straight from the emulator (MuMu IPC) |
| 👆 Tap | **~25 ms** |
| 🔍 Screen recognition | **2–40 ms** via learned button images, text recognition only when in doubt |
| 📊 Loot / damage / timer in battle | **~70 ms** in one combined pass |

### 🔒 Safe
- **Never** presses "Okay" in the quit-game dialog, **never** "Cancel" on buildings (= cancel upgrade) and **never** "Finish Now"
- Always answers risky dialogs (gems, buying, stopping an upgrade …) with the safe option
- **Setup check** before every start (read-only): MuMu version, resolution, DPI, frame rate, game language

---

## 📥 Install

1. **[Download the latest version](https://github.com/reko-systems/RekoCocBot-releases/releases/latest)** → `RekoCocBot-Setup-x.y.z.exe`
2. Run the setup – **no admin rights, no Python** needed
3. Start RekoCocBot; the in-app **📖 Setup guide** walks you through MuMu, instances, profile and settings step by step

The interface is in **English** by default; **German** can be chosen at the bottom of the sidebar (🌐, applies after a restart).

> [!TIP]
> Windows SmartScreen warns about an unknown program? → **More info** → **Run anyway**.

### MuMu settings

| Setting | Value |
|---|---|
| Emulator | **MuMu Player 12** |
| Resolution | **1600 × 900** (tablet), **240 DPI** |
| Frame rate | **60 FPS**, "dynamic frame rate" off |
| Performance | at least **2 CPU / 3 GB RAM** |
| Game language | **English** |

## 🔄 Updates

RekoCocBot checks for a new version at start and every 30 minutes and installs it by itself – running profiles are stopped, the setup installs over the old version and restarts the bot.
Sidebar → **🔄** shows the version and checks by hand. **No sign-in needed.**

Settings, profiles, logs and learned icons live in `%LOCALAPPDATA%\RekoCocBot` and are kept on updates and when uninstalling.

## ❓ FAQ

<details>
<summary><b>Do I need Python or anything else?</b></summary>

No. Only Windows 10/11 and MuMu Player 12 with Clash of Clans.
</details>

<details>
<summary><b>Can I play myself in the meantime?</b></summary>

Pause or stop the profile first – otherwise the bot keeps tapping in the same MuMu instance.
</details>

<details>
<summary><b>Several accounts at once?</b></summary>

Yes: one MuMu instance per account, one profile per instance. All profiles run in parallel.
</details>

<details>
<summary><b>Where are the logs?</b></summary>

`%LOCALAPPDATA%\RekoCocBot\logs\cocbot.log` – or right in the dashboard.
</details>

---

> [!WARNING]
> Bots violate Supercell's terms of service. Accounts can be banned – **use at your own risk**.
> RekoCocBot is not affiliated with Supercell. "Clash of Clans" is a trademark of Supercell Oy.

<p align="center"><sub>This repository only holds the installers and release notes. All versions: <a href="https://github.com/reko-systems/RekoCocBot-releases/releases">Releases</a></sub></p>
