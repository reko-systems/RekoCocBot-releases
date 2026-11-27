<p align="center">
  <img src="assets/banner.svg" alt="RekoCocBot – Clash of Clans Bot für MuMu Player" width="100%">
</p>

<p align="center">
  <a href="https://github.com/reko-systems/RekoCocBot-releases/releases/latest"><img alt="Neueste Version" src="https://img.shields.io/github/v/release/reko-systems/RekoCocBot-releases?style=for-the-badge&label=Version&color=f5c242&labelColor=1d1f2b"></a>
  <a href="https://github.com/reko-systems/RekoCocBot-releases/releases"><img alt="Downloads gesamt" src="https://img.shields.io/github/downloads/reko-systems/RekoCocBot-releases/total?style=for-the-badge&label=Downloads&color=3fb950&labelColor=1d1f2b"></a>
  <a href="https://github.com/reko-systems/RekoCocBot-releases/releases/latest"><img alt="Veröffentlicht" src="https://img.shields.io/github/release-date/reko-systems/RekoCocBot-releases?style=for-the-badge&label=Ver%C3%B6ffentlicht&color=58a6ff&labelColor=1d1f2b"></a>
</p>
<p align="center">
  <img alt="Windows 10/11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=flat-square&logo=windows&logoColor=white">
  <img alt="MuMu Player 12" src="https://img.shields.io/badge/MuMu%20Player-12-34c759?style=flat-square">
  <img alt="1600x900" src="https://img.shields.io/badge/Aufl%C3%B6sung-1600%C3%97900-8b949e?style=flat-square">
  <img alt="Spiel auf Englisch" src="https://img.shields.io/badge/Spielsprache-English-8b949e?style=flat-square">
  <img alt="Ohne Admin-Rechte" src="https://img.shields.io/badge/Admin--Rechte-nicht%20n%C3%B6tig-8b949e?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/reko-systems/RekoCocBot-releases/releases/latest">
    <img alt="Jetzt herunterladen" src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20%20Jetzt%20herunterladen-RekoCocBot--Setup.exe-f5c242?style=for-the-badge&labelColor=1d1f2b">
  </a>
</p>

---

## ✨ Was RekoCocBot kann

<table>
<tr>
<td width="50%" valign="top">

### ⚔️ Angreifen & Farmen
- **Hauptdorf & Bauarbeiterbasis**, automatischer Wechsel nach N Angriffen oder vollen Lagern
- **Suche mit Mindestbeute** für Gold, Elixier und Dunkles Elixier – einzeln, „irgendeine“ oder „alle“, Schwellen sinken auf Wunsch schrittweise
- **Einsatzzone wird pro Basis erkannt** – Truppen landen am Kartenrand, nie im roten Bereich
- **Helden, Clan-Burg & Belagerung**, Fähigkeit pro Held nach X Sekunden
- **Zauber** im Muster vor den Truppen, Rage & Freeze überlappen nicht
- **Ranked-Modus**, auf Wunsch nur mit voller Clan-Burg

</td>
<td width="50%" valign="top">

### 🏳️ Clever aufgeben
- Eigene Regeln für **Farm, Ranked und Bauarbeiterbasis**
- Nach **Beute** (Rest-% oder Stillstand), **Schaden** (Ziel-% oder Stillstand) oder **Timer**
- Mindestdauer pro Kampf
- Nicht genutzte Zauber bleiben erhalten

### 🛡️ Clan
- **Auto-Spenden**, sobald eine Anfrage im Chat auftaucht
- **Clanspiele**: passende Aufgabe wählen und starten
- **Clan-Hauptstadt**: Raid-Angriffe und Hauptstadtgold

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏰 Dorf
- **Sammeln**: Rohstoff-Blasen, Schatzkammer, Beutewagen
- **Uhrturm-Boost** – nur wenn er gratis ist
- **Mauer-Upgrades** mit Reserve, „Upgrade More“ für viele Mauern auf einmal
- Spiel startet neu und verbindet sich selbst nach Verbindungsabbrüchen

</td>
<td width="50%" valign="top">

### ⏰ Zeitplan & Profile
- **Arbeits- und Ruhezeiten** mit Zufallsabweichung oder **24/7**
- Restzeit überlebt einen Neustart
- **Mehrere Profile** = mehrere MuMu-Instanzen, alle gleichzeitig
- **Statistik**: Beute pro Stunde, Tage, Diagramme, letzte Angriffe

</td>
</tr>
</table>

### ⚡ Schnell
| | |
|---|---|
| 📸 Screenshot | **~60 ms** direkt aus dem Emulator (MuMu-IPC) |
| 👆 Tap | **~25 ms** |
| 🔍 Bildschirm erkennen | **2–40 ms** über gelernte Button-Bilder, Texterkennung nur im Zweifel |
| 📊 Beute / Schaden / Timer im Kampf | **~70 ms** in einem gebündelten Durchgang |

### 🔒 Sicher
- Drückt **nie** „Okay“ im Spiel-beenden-Dialog, **nie** „Cancel“ an Gebäuden (= Upgrade abbrechen) und **nie** „Finish Now“
- Beantwortet riskante Dialoge (Juwelen, Kaufen, Upgrade stoppen …) immer mit der sicheren Option
- **Einrichtungs-Check** vor jedem Start (nur lesend): MuMu-Version, Auflösung, DPI, Bildrate, Spielsprache

---

## 📥 Installieren

1. **[Neueste Version herunterladen](https://github.com/reko-systems/RekoCocBot-releases/releases/latest)** → `RekoCocBot-Setup-x.y.z.exe`
2. Setup ausführen – **keine Admin-Rechte, kein Python** nötig
3. RekoCocBot starten, unter **Gerät** „Instanzen suchen“ und „🩺 Einrichtung prüfen“

> [!TIP]
> Windows SmartScreen meldet unbekannte Programme? → **Weitere Informationen** → **Trotzdem ausführen**.

### MuMu einrichten

| Einstellung | Wert |
|---|---|
| Emulator | **MuMu Player 12** |
| Auflösung | **1600 × 900** (Tablet), **240 DPI** |
| Bildrate | **60 FPS**, „Bildrate dynamisch anpassen“ aus |
| Leistung | mind. **2 CPU / 3 GB RAM** |
| Spielsprache | **Englisch** |

## 🔄 Updates

RekoCocBot sucht beim Start nach einer neuen Version und installiert sie auf Wunsch selbst – laufende Profile werden gestoppt, das Setup installiert drüber und startet den Bot neu.
Seitenleiste → **🔄 Updates** zeigt die Version und prüft von Hand. **Keine Anmeldung nötig.**

Einstellungen, Profile, Logs und gelernte Icons liegen in `%LOCALAPPDATA%\RekoCocBot` und bleiben bei Updates und beim Deinstallieren erhalten.

## ❓ FAQ

<details>
<summary><b>Brauche ich Python oder sonst etwas?</b></summary>

Nein. Nur Windows 10/11 und MuMu Player 12 mit Clash of Clans.
</details>

<details>
<summary><b>Kann ich nebenbei selbst spielen?</b></summary>

Pausiere oder stoppe das Profil vorher – der Bot tippt sonst in derselben MuMu-Instanz mit.
</details>

<details>
<summary><b>Mehrere Accounts gleichzeitig?</b></summary>

Ja: eine MuMu-Instanz pro Account, ein Profil pro Instanz. Alle Profile laufen parallel.
</details>

<details>
<summary><b>Wo finde ich die Logs?</b></summary>

`%LOCALAPPDATA%\RekoCocBot\logs\cocbot.log` – oder direkt im Dashboard.
</details>

---

> [!WARNING]
> Bots verstoßen gegen die Nutzungsbedingungen von Supercell. Accounts können gesperrt werden – **Nutzung auf eigenes Risiko**.
> RekoCocBot steht in keiner Verbindung zu Supercell. „Clash of Clans“ ist eine Marke von Supercell Oy.

<p align="center"><sub>Hier liegen nur die Installer und Release-Notizen. Alle Versionen: <a href="https://github.com/reko-systems/RekoCocBot-releases/releases">Releases</a></sub></p>
