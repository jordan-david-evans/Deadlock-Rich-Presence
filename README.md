<div align="center">

<img src="assets/deadlock_logo.png" width="110" alt="Deadlock Discord Rich Presence Logo" />

# Deadlock Discord Rich Presence (Deadlock RPC)

**Free, VAC-safe Discord Rich Presence for Valve's [Deadlock](https://store.steampowered.com/app/1422450/Deadlock/) on Windows & Linux.**

Show your live Deadlock status on your Discord profile — including your current hero portrait, hideout flavour text, game mode (Standard 6v6, Ranked, Street Brawl 4v4, Sandbox), party size, and match timer. Automatically syncs with every new Deadlock hero update with zero manual setup.

[![Download Latest Release](https://img.shields.io/badge/Download-Windows%20%7C%20Linux-2b3137?style=for-the-badge&logo=steam&logoColor=white)](https://github.com/jordan-david-evans/Deadlock-Rich-Presence/releases/latest)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776ab?style=for-the-badge&logo=python&logoColor=white)](#from-source)
[![Heroes](https://img.shields.io/badge/Heroes-100%25%20Auto--Synced-8b5cf6?style=for-the-badge&logo=discord&logoColor=white)](#how-it-works)
[![License](https://img.shields.io/badge/License-GPL--3.0-16a34a?style=for-the-badge)](LICENSE)

[Features](#features) · [Discord Preview](#discord-profile-preview) · [Install](#how-to-install-deadlock-rpc-windows--linux) · [How It Works](#how-it-works) · [FAQ](#frequently-asked-questions) · [Configuration](#configuration)

<br />

<img src="https://assets-bucket.deadlock-api.com/assets-api-res/images/heroes/baba_card.png" width="72" alt="Deadlock Baba hero portrait card" />
<img src="https://assets-bucket.deadlock-api.com/assets-api-res/images/heroes/nurse_card.png" width="72" alt="Deadlock Nurse Harrow hero portrait card" />
<img src="https://assets-bucket.deadlock-api.com/assets-api-res/images/heroes/artist_card.png" width="72" alt="Deadlock Violet hero portrait card" />
<img src="https://assets-bucket.deadlock-api.com/assets-api-res/images/heroes/chessmaster_card.png" width="72" alt="Deadlock Solomon hero portrait card" />
<img src="https://assets-bucket.deadlock-api.com/assets-api-res/images/heroes/ratking_card.png" width="72" alt="Deadlock Rat King hero portrait card" />
<img src="https://assets-bucket.deadlock-api.com/assets-api-res/images/heroes/unicorn_card.png" width="72" alt="Deadlock Celeste hero portrait card" />
<img src="https://assets-bucket.deadlock-api.com/assets-api-res/images/heroes/familiar_card.png" width="72" alt="Deadlock Rem hero portrait card" />
<img src="https://assets-bucket.deadlock-api.com/assets-api-res/images/heroes/werewolf_card.png" width="72" alt="Deadlock Silver hero portrait card" />

<sub><i>Hero portraits and names are fetched live from the Deadlock API — newly released Deadlock heroes work automatically on patch day.</i></sub>

</div>

---

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Auto-Synced Deadlock Heroes & Portraits</h3>
      Pulls hero names, hideout flavour text, model aliases, and high-resolution hero card portraits directly from <code>api.deadlock-api.com</code>. Every new character works automatically without waiting for app updates or manual Discord asset uploads.
    </td>
    <td width="50%" valign="top">
      <h3>Hybrid Log + Live Match API Fallback</h3>
      Tails Deadlock's <code>console.log</code> for instant (&lt;1s) updates across Hideout, Queue, Sandbox, and Matches — and automatically falls back to <code>/v1/matches/active</code> if Deadlock is launched without <code>-condebug</code>.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Zero-Wait Patch Support</h3>
      Detects newly added heroes in real time and refreshes hero metadata in the background without restarting. Also includes a one-click <b>Refresh Hero Data</b> button in the system tray.
    </td>
    <td width="50%" valign="top">
      <h3>VAC-Safe, Auto-Reconnecting & Cross-Platform</h3>
      Never reads or injects into game memory. Runs quietly in the system tray on Windows and Linux (Proton / Steam Deck), auto-reconnects if Discord restarts, and includes an offline fallback for all playable heroes.
    </td>
  </tr>
</table>

### Supported Deadlock Modes & Statuses
Shows live Discord Rich Presence for **Main Menu**, **Hideout** (with unique per-hero flavour text), **Party Hideout** (real party size up to 6), **Matchmaking Queue** (with live queue timer), **Standard (6v6)**, **Ranked (6v6)**, **Placement Matches**, **Street Brawl (4v4)**, **Hero Labs**, **Sandbox Training** (live hero swapping), **Bot Matches**, **Private Lobbies**, **Post-Match**, and **Spectating**.

---

## Discord Profile Preview

<div align="center">
<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/1d872c8d-a10f-4807-89ea-3f5327471e4b" height="135" alt="Deadlock Discord Rich Presence Hideout status" /><br />
      <sub><b>Hideout</b> — Hero-specific flavour text</sub>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/bb411785-66f4-43ce-8c9e-d979f6ca7e96" height="135" alt="Deadlock Discord Rich Presence Sandbox mode status" /><br />
      <sub><b>Sandbox</b> — Live hero swapping</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/52f40fe4-fd2a-4abf-b404-280c84a50d8e" height="135" alt="Deadlock Discord Rich Presence Street Brawl match status" /><br />
      <sub><b>In Match</b> — Mode, hero, party & timer</sub>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/112f40b9-d8d4-40f2-afa1-9f950a7ab438" height="135" alt="Deadlock Discord Rich Presence Spectating match status" /><br />
      <sub><b>Spectating</b> — Broadcast detection</sub>
    </td>
  </tr>
</table>
</div>

---

## How to Install Deadlock RPC (Windows & Linux)

### Pre-Built Release (No Coding Required)

| Platform | Steps |
| --- | --- |
| **Windows** | 1. Download `DeadlockRPC-windows-x86_64.zip` from the [Latest Release](https://github.com/jordan-david-evans/Deadlock-Rich-Presence/releases/latest)<br />2. Extract the zip and double-click `DeadlockRPC.exe` (runs in your system tray) |
| **Linux / Proton** | 1. Download `DeadlockRPC-linux-x86_64.zip` from the [Latest Release](https://github.com/jordan-david-evans/Deadlock-Rich-Presence/releases/latest)<br />2. Extract, `chmod +x DeadlockRPC`, and run `./DeadlockRPC` |

> [!TIP]
> **Recommended — add `-condebug` to Steam Launch Options:**
> Steam → right-click **Deadlock** → **Properties** → **Launch Options** → add `-condebug` (e.g. `-console -condebug`).
> This enables instant updates for **Hideout, Queue, Sandbox, Bot Matches, Private Lobbies, and Live Matches**.

> [!NOTE]
> **Running without `-condebug`?**
> DeadlockRPC automatically detects your signed-in Steam account and falls back to polling `api.deadlock-api.com/v1/matches/active` every 20 seconds so live public matches still appear on Discord. Once `console.log` is detected, it seamlessly switches back to local tracking.

### From Source

Requires **Python 3.10+**.

```bash
git clone https://github.com/jordan-david-evans/Deadlock-Rich-Presence.git
cd Deadlock-Rich-Presence
pip install -r requirements.txt
python src/main.py
```

<details>
<summary><b>Build standalone executable & run tests</b></summary>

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

## Frequently Asked Questions

**Is Deadlock Discord Rich Presence VAC-safe?**
Yes. It never reads process memory, injects DLLs, or modifies game files — it only reads Valve's standard `console.log` text output (enabled by `-condebug`) and public Deadlock API endpoints.

**Does it work with new Deadlock heroes after game updates?**
Yes. Hero names, hideout text, internal model aliases, and portrait URLs are fetched dynamically from the Deadlock API. If a brand-new hero appears right after a patch, DeadlockRPC automatically refreshes hero data in the background.

**Do I have to add `-condebug` to Steam launch options?**
Adding `-condebug` is strongly recommended so you get instant updates in the Hideout, Queue, and Sandbox. However, if you skip it, the built-in `/v1/matches/active` API fallback still detects your live public matches automatically.

**Why does Windows SmartScreen or my antivirus warn about `DeadlockRPC.exe`?**
The executable is an unsigned open-source Python app bundled with PyInstaller, which occasionally triggers false positives. You can inspect all source files in `src/`, run directly with Python, or build your own executable via `python build.py`.

---

## Configuration

Edit `config.json` next to `DeadlockRPC.exe` (or `src/config.json` when running from source):

| Option | Default | Description |
| --- | --- | --- |
| `launch_game` | `true` | Launch Deadlock via Steam on startup (automatically skipped if Deadlock is already running). |
| `hero_image_mode` | `"url"` | `"url"` uses live HTTPS portrait URLs; `"asset"` uses legacy Discord asset keys. |
| `hero_api_urls` | `["https://api.deadlock-api.com/v1/assets/heroes?language=english"]` | Endpoints for dynamic hero metadata. |
| `active_match_fallback` | `true` | Enable `/v1/matches/active` fallback when `console.log` is unavailable. |
| `active_match_poll_interval_seconds` | `20` | Polling interval (seconds) for the active-match fallback. |
| `steam_account_id` | `""` | Optional Steam3 / SteamID64 / `[U:1:...]` override (auto-detected from Steam if blank). |

---

## Credits & License

- **Original Project**: Forked from and built upon [Jelloge/Deadlock-Rich-Presence](https://github.com/Jelloge/Deadlock-Rich-Presence).
- **Live Data**: Hero metadata, portraits, and active match fallback powered by [Deadlock API](https://deadlock-api.com/).
- **License**: [GPL-3.0](LICENSE)
