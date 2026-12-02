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
- **Home village & builder base**, switches automatically after N attacks and/or when storages are full
- **Ranked Battle** (incl. the *Confirm Attack* dialog), optionally **only with a full Clan Castle** – falls back to normal farming when no ranked attacks are left
- **Search with minimum loot** for gold, elixir and dark elixir – each switchable, "any" or "all", thresholds of full storages ignored, lowered step by step, max. searches
- **Loot boost events (2x / 3x)** recognised – thresholds compare against the multiplied loot
- **Deploy zone detected per base** from the red border – troops land at the edge, never in the red area; missed troops are placed again further out
- **Uses everything in the battle bar**: troops (air in a line, ground spread), squads, heroes, Clan Castle, siege machines (incl. Sky Wagon), with a "never use" list
- **Hero abilities per hero** after X seconds (or never), siege machine released after X seconds
- **Spells** in a pattern ahead of the troops – Rage & Freeze don't overlap, Totem/Freeze delayed towards the centre
- **Builder base battles**: hero/troop abilities when charged, second village, cards that come back are placed again
- **Battle speed-up** to 4x when the game offers it

</td>
<td width="50%" valign="top">

### 🏳️ Smart surrender
- Separate rules for **farming, ranked and builder base**
- By **loot** (remaining % or no progress), **damage** (target % or no progress) or **timer**
- **Minimum duration** per battle, unused spells are kept
- Never surrenders early while a **Clan Games** damage/stars/destroy challenge runs

### 🛡️ Clan
- **Auto-donate** as soon as a request shows up – troops & spells recognised by icon, adaptive taps, **standby mode** (only donate)
- **Request Clan Castle troops** before attacking (never the gem "Request Now!")
- **Clan Games**: reads score & time left, starts only **doable** main-village challenges (damage, stars, wins, destroy, loot), deletes unsuitable ones, preferred / avoided words from a list
- **Clan Capital**: Raid Weekend attacks on the weakest district, **capital gold contributed** to running upgrades – or to the **Capital Treasury** once everything is maxed

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏰 Village
- **Collecting**: resource bubbles (one tap per kind), **treasury** (only above a minimum amount), **loot cart** (also with an active Loot Cart Lolly), reward popups, free gifts and event reward chests
- **Clock Tower boost** – only when it is free
- **Wall upgrades** via builder suggestions with gold / elixir, "Upgrade More" for many walls at once, optionally only with full storages
- **Building & hero upgrades** with idle builders – suggested first or cheapest first, gold / elixir / dark elixir switchable
- **Laboratory research** with an idle lab
- **Hero pet upgrades** with an idle Pet House
- **Wish lists** in priority order and **"never upgrade / never research"** pickers for every building, hero, troop and spell
- **One shared reserve** for walls, buildings, research and pets
- **Magic Snacks**: uses all 9 snacks from the Temporary Storage at the right moment (Builder Bite only while builders work, Study Soup while research runs, battle snacks right before an attack, nothing while the extra loot would be lost)

</td>
<td width="50%" valign="top">

### ⏰ Schedule & profiles
- **Work and rest times** with random variation, or **24/7**; remaining time survives a restart
- **Quiet hours**: a fixed daily pause, e.g. 23:00–07:00
- Finishes the battle when work ends, **closes the game while resting**, quits when all storages are full (then rest / stop / standby), **skip rest** with one click
- **Several profiles** = several MuMu instances, all at the same time – start / pause / stop each, "Start all", "Stop all", arrange windows
- **Copy settings** between profiles, **export / import** as JSON
- **Tray icon** with every profile's state, start / pause / stop from the tray
- **🙈 Background mode**: hides MuMu and the Multi-Instance Manager while the bot keeps farming
- **Real live view** of the game (~6 fps) right in the dashboard
- **Statistics**: session / today / 7 / 30 days / all time – loot, loot per hour, searches, surrender rate, upgrades, snacks, charts per day and hour, recent attacks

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
| 🚀 Start to first attack | **~40 s** incl. donating, treasury and Clan Games |

### 🔒 Safe
- **Gem guard** in front of every button: anything that would cost gems is never tapped
- **Never** presses "Okay" in the quit-game dialog, **never** "Cancel" on buildings (= cancel upgrade), **never** "Finish Now", never uses magic hammers or books
- Always answers risky dialogs (gems, buying, stopping an upgrade …) with the safe option
- **Plausibility checks** on your own resources – misread numbers never trigger upgrades or wrong statistics
- **Setup check** before every start (read-only): MuMu version, resolution, DPI, frame rate, CPU / RAM, button size, game language
- **Self-rescue**: closes unknown windows, zooms out and finds its way home; reconnects after "Connection lost" and waits out server problems

### 🧭 Easy to use
- **English or German** interface, hover help on every setting
- **📖 Setup guide** in the app: download MuMu, create instances, apply the recommended MuMu settings with one click
- **One click on ▶ Start**: starts the MuMu instance, connects and begins – a short **tour** on the first start
- **🧰 Support data**: one ZIP with logs, screenshots and system info for troubleshooting
- **Automatic updates** – no sign-in needed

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
| Zoom | zoom all the way out in the village once (**Ctrl + mouse wheel**) – the game remembers it |

## 🔄 Updates

RekoCocBot checks for a new version at start and every 30 minutes and installs it by itself – running profiles are stopped, the setup installs over the old version and restarts the bot.
Sidebar → **🔄** shows the version and checks by hand. **No sign-in needed.**

Settings, profiles, logs, statistics and learned icons live in `%LOCALAPPDATA%\RekoCocBot` and are kept on updates and when uninstalling.

## ❓ FAQ

<details>
<summary><b>Do I need Python or anything else?</b></summary>

No. Only Windows 10/11 and MuMu Player 12 with Clash of Clans.
</details>

<details>
<summary><b>Can I play myself in the meantime?</b></summary>

Pause or stop the profile first – otherwise the bot keeps tapping in the same MuMu instance. Quiet hours pause it automatically at fixed times.
</details>

<details>
<summary><b>Can I use my PC while the bot runs?</b></summary>

Yes: **🙈 Background** hides the MuMu window and the Multi-Instance Manager from the screen and taskbar, the bot keeps working. **🪟 Foreground** brings them back.
</details>

<details>
<summary><b>Several accounts at once?</b></summary>

Yes: one MuMu instance per account, one profile per instance. All profiles run in parallel; "＋ Add profile" can even create the instance for you.
</details>

<details>
<summary><b>Does it spend gems?</b></summary>

No. Every button is checked for a gem price first, gem dialogs are closed, and magic items are never used.
</details>

<details>
<summary><b>Where are the logs?</b></summary>

`%LOCALAPPDATA%\RekoCocBot\logs\cocbot.log` – or right in the dashboard. **🧰 Support data** (next to the language selector) packs everything into one ZIP.
</details>

---

> [!WARNING]
> Bots violate Supercell's terms of service. Accounts can be banned – **use at your own risk**.
> RekoCocBot is not affiliated with Supercell. "Clash of Clans" is a trademark of Supercell Oy.

<p align="center"><sub>This repository only holds the installers and release notes. All versions and changes: <a href="https://github.com/reko-systems/RekoCocBot-releases/releases">Releases</a></sub></p>
