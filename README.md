<div align="center">

<img src="assets/deadlock_logo.png" width="110" alt="Deadlock Logo" />

# Deadlock Rich Presence

**Live, zero-maintenance Discord Rich Presence for Valve's [Deadlock](https://store.steampowered.com/app/1422450/Deadlock/).**

Automatically syncs hero names, portraits, hideout flavour text, and aliases from the live Deadlock API — so every new hero works on day one without manual updates.

[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-2b3137?style=for-the-badge&logo=steam&logoColor=white)](https://github.com/jordan-david-evans/Deadlock-Rich-Presence/releases/latest)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776ab?style=for-the-badge&logo=python&logoColor=white)](#from-source)
[![Heroes](https://img.shields.io/badge/Heroes-100%25%20Dynamic-8b5cf6?style=for-the-badge&logo=discord&logoColor=white)](#how-it-works)
[![License](https://img.shields.io/badge/License-GPL--3.0-16a34a?style=for-the-badge)](LICENSE)

[Features](#features) · [Preview](#preview) · [Install](#install) · [How It Works](#how-it-works) · [Configuration](#configuration)

<br />

<img src="https://assets-bucket.deadlock-api.com/assets-api-res/images/heroes/baba_card.png" width="72" alt="Baba" />
<img src="https://assets-bucket.deadlock-api.com/assets-api-res/images/heroes/nurse_card.png" width="72" alt="Nurse Harrow" />
<img src="https://assets-bucket.deadlock-api.com/assets-api-res/images/heroes/artist_card.png" width="72" alt="Violet" />
<img src="https://assets-bucket.deadlock-api.com/assets-api-res/images/heroes/chessmaster_card.png" width="72" alt="Solomon" />
<img src="https://assets-bucket.deadlock-api.com/assets-api-res/images/heroes/ratking_card.png" width="72" alt="Rat King" />
<img src="https://assets-bucket.deadlock-api.com/assets-api-res/images/heroes/unicorn_card.png" width="72" alt="Celeste" />
<img src="https://assets-bucket.deadlock-api.com/assets-api-res/images/heroes/familiar_card.png" width="72" alt="Rem" />
<img src="https://assets-bucket.deadlock-api.com/assets-api-res/images/heroes/werewolf_card.png" width="72" alt="Silver" />

<sub><i>Portraits fetched live from Deadlock API — new heroes appear automatically on patch day.</i></sub>

</div>

---

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Auto-Synced Heroes & Portraits</h3>
      Pulls hero names, hideout flavour text, VMDL aliases, and high-res card portraits directly from <code>api.deadlock-api.com</code>. No Discord Developer Portal uploads required when Valve adds new characters.
    </td>
    <td width="50%" valign="top">
      <h3>Hybrid Log + Live API Fallback</h3>
      Tails <code>console.log</code> for instant (&lt;1s) updates across Hideout, Queue, Sandbox, and Matches — and automatically falls back to <code>/v1/matches/active</code> if Deadlock is launched without <code>-condebug</code>.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Zero-Wait Patch Support</h3>
      Detects unrecognized heroes in real time and refreshes hero metadata in the background without restarting. Also includes a one-click <b>Refresh Hero Data</b> option in the system tray.
    </td>
    <td width="50%" valign="top">
      <h3>VAC-Safe, Offline-Ready & Cross-Platform</h3>
      Never reads or injects into game memory. Ships with an embedded fallback for all 44 playable heroes and runs quietly in the tray on Windows and Linux (Proton).
    </td>
  </tr>
</table>

---

## Preview

<div align="center">
<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/1d872c8d-a10f-4807-89ea-3f5327471e4b" height="135" alt="Hideout" /><br />
      <sub><b>Hideout</b> — Hero-specific flavour text</sub>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/bb411785-66f4-43ce-8c9e-d979f6ca7e96" height="135" alt="Sandbox" /><br />
      <sub><b>Sandbox</b> — Live hero swapping</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/52f40fe4-fd2a-4abf-b404-280c84a50d8e" height="135" alt="Street Brawl" /><br />
      <sub><b>In Match</b> — Mode, hero, party & timer</sub>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/112f40b9-d8d4-40f2-afa1-9f950a7ab438" height="135" alt="Spectating" /><br />
      <sub><b>Spectating</b> — Broadcast detection</sub>
    </td>
  </tr>
</table>
</div>

---

## Install

### Pre-Built Release (Recommended)

| Platform | Steps |
| --- | --- |
| **Windows** | 1. Download `DeadlockRPC-windows-x86_64.zip` from [Latest Release](https://github.com/jordan-david-evans/Deadlock-Rich-Presence/releases/latest)<br />2. Extract and run `DeadlockRPC.exe` (minimizes to system tray) |
| **Linux** | 1. Download `DeadlockRPC-linux-x86_64.zip` from [Latest Release](https://github.com/jordan-david-evans/Deadlock-Rich-Presence/releases/latest)<br />2. Extract, `chmod +x DeadlockRPC`, and run `./DeadlockRPC` |

> [!TIP]
> **Best experience — add `-condebug` to Steam Launch Options:**
> Steam → right-click **Deadlock** → **Properties** → **Launch Options** → add `-condebug` (e.g. `-console -condebug`).
> This enables instant updates for **Hideout, Queue, Sandbox, Bot Matches, Private Lobbies, and Matches**.

> [!NOTE]
> **Running without `-condebug`?**
> DeadlockRPC automatically detects your signed-in Steam account and falls back to polling `api.deadlock-api.com/v1/matches/active` every 20 seconds so live public matches still show on Discord. As soon as `console.log` is detected, it seamlessly switches back to local tracking.

### From Source

Requires **Python 3.10+**.

```bash
git clone https://github.com/jordan-david-evans/Deadlock-Rich-Presence.git
cd Deadlock-Rich-Presence
pip install -r requirements.txt
python src/main.py
```

<details>
<summary><b>Build standalone binary & run tests</b></summary>

```bash
# Run unit & integration tests
python -m unittest discover -s tests -v

# Build standalone executable (dist/DeadlockRPC.exe or dist/DeadlockRPC)
pip install pyinstaller
python build.py
```

</details>

---

## How It Works

```mermaid
flowchart LR
    Game["Deadlock"] -->|"-condebug"| Log["console.log\n(Instant Local Tracker)"]
    Game -.->|"No -condebug"| Steam["Steam Account ID\n(Registry / loginusers.vdf)"]
    Steam -.-> ActiveAPI["Deadlock API\n/v1/matches/active"]
    HeroAPI["Deadlock API\n/v1/assets/heroes"] --> Store["HeroDataStore\n(24h Cache + Auto-Refresh)"]
    Log --> State["GameState"]
    ActiveAPI -.-> State
    Store --> State
    State --> Discord["Discord Rich Presence\n(Name · Portrait URL · Mode · Timer)"]
```

- **Local Log Watcher** (`src/console_log.py`) parses Deadlock's `console.log` for real-time phase, hero, map, mode, and party transitions.
- **Dynamic Hero Store** (`src/hero_data.py`) fetches hero names, hideout text, direct portrait URLs, numeric IDs, and VMDL model folder aliases from `api.deadlock-api.com/v1/assets/heroes`.
- **Active Match Fallback** (`src/active_match.py`) polls `api.deadlock-api.com/v1/matches/active` whenever `console.log` isn't available and yields immediately once it is.

---

## Configuration

Edit `src/config.json` (or `config.json` next to the executable) to customize behavior:

| Option | Default | Description |
| --- | --- | --- |
| `launch_game` | `true` | Launch Deadlock via Steam on startup (`false` if you launch it manually). |
| `hero_image_mode` | `"url"` | `"url"` uses live HTTPS portrait URLs; `"asset"` uses legacy Discord asset keys. |
| `hero_api_urls` | `["https://api.deadlock-api.com/v1/assets/heroes?language=english"]` | Endpoints for dynamic hero metadata. |
| `active_match_fallback` | `true` | Enable `/v1/matches/active` fallback when `console.log` is unavailable. |
| `active_match_poll_interval_seconds` | `20` | Polling interval (seconds) for the active-match fallback. |
| `steam_account_id` | `""` | Optional Steam3 / SteamID64 / `[U:1:...]` override (auto-detected if blank). |

---

## Credits & Disclaimer

- **Antivirus notice**: PyInstaller-bundled executables can occasionally trigger false positives. You can inspect the source, run directly with Python, or build your own binary via `python build.py`.
- **Credits**: Forked from [Jelloge/Deadlock-Rich-Presence](https://github.com/Jelloge/Deadlock-Rich-Presence). Live hero & match data powered by [Deadlock API](https://deadlock-api.com/).
- **License**: [GPL-3.0](LICENSE)
