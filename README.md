<p align="center">
  <img src="https://github.com/user-attachments/assets/6d562252-a7e6-44ab-bfeb-8a753469b117" width="700" alt="Deadlock Rich Presence">
</p>

<h1 align="center">Deadlock Rich Presence</h1>

<p align="center">
  <a href="https://github.com/qwertyquerty/pypresence">
    <img src="https://img.shields.io/badge/using-pypresence-00bb88?style=flat-square&logo=discord" alt="Using pypresence">
  </a>
  <img src="https://img.shields.io/badge/platform-Windows%20%26%20Linux-lightgrey?style=flat-square" alt="Windows and Linux">
  <img src="https://img.shields.io/badge/heroes-auto--synced-8b5cf6?style=flat-square" alt="Auto-synced heroes">
  <a href="https://github.com/jordan-david-evans/Deadlock-Rich-Presence/releases/latest">
    <img src="https://img.shields.io/github/downloads/jordan-david-evans/Deadlock-Rich-Presence/total?style=flat-square" alt="Downloads">
  </a>
  <img src="https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square" alt="GPL-3.0 License">
</p>

<p align="center">
  Live Discord Rich Presence for Valve's <a href="https://store.steampowered.com/app/1422450/Deadlock/">Deadlock</a>.<br>
  Shows your current hero, portrait, game mode, party size, hideout status, and match timer — automatically staying up to date with every new hero Valve releases.
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/bb411785-66f4-43ce-8c9e-d979f6ca7e96" height="140" alt="Sandbox presence">
  <img src="https://github.com/user-attachments/assets/1d872c8d-a10f-4807-89ea-3f5327471e4b" height="140" alt="Hideout presence"><br>
  <img src="https://github.com/user-attachments/assets/52f40fe4-fd2a-4abf-b404-280c84a50d8e" height="140" alt="Street Brawl presence">
  <img src="https://github.com/user-attachments/assets/112f40b9-d8d4-40f2-afa1-9f950a7ab438" height="140" alt="Spectating presence">
</p>

---

## What's New in This Fork

- **Works with every hero update automatically** — Hero names, portraits, hideout flavour text, and internal aliases are pulled straight from the live [Deadlock API](https://deadlock-api.com/). No waiting for manual app updates or Discord asset uploads when new heroes drop.
- **Instant refresh on new patches** — If a brand-new hero shows up in-game, the app automatically refreshes hero data in the background (or anytime via **Refresh Hero Data** in the system tray).
- **Live Match API fallback** — If Deadlock is launched without `-condebug`, the app automatically falls back to the Deadlock Live Match API using your Steam account so public matches still appear on Discord.
- **Full game-state coverage** — Tracks Main Menu, Hideout, Queue, Standard (6v6), Ranked, Street Brawl (4v4), Sandbox, Bot Matches, Private Lobbies, Spectating, and Party Size.
- **100% VAC-safe & lightweight** — Never touches game memory. Runs quietly in the system tray on Windows and Linux (Proton), with an offline fallback built in.

---

## Quick Start

### Windows
1. Download **DeadlockRPC-windows-x86_64.zip** from the [latest release](https://github.com/jordan-david-evans/Deadlock-Rich-Presence/releases/latest).
2. Extract and run **DeadlockRPC.exe** — it will sit in your system tray.

### Linux
1. Download **DeadlockRPC-linux-x86_64.zip** from the [latest release](https://github.com/jordan-david-evans/Deadlock-Rich-Presence/releases/latest).
2. Extract and run:
```bash
unzip DeadlockRPC-linux-x86_64.zip
cd DeadlockRPC
chmod +x DeadlockRPC
./DeadlockRPC
```

### Recommended: Enable `-condebug` in Steam
For instant updates across **every** state (including Hideout, Queue, and Sandbox), add `-condebug` to Deadlock's Steam Launch Options:

1. Right-click **Deadlock** in Steam → **Properties** → **General** → **Launch Options**
2. Add `-condebug` (e.g. `-console -condebug`)

<img width="460" alt="Steam launch options" src="https://github.com/user-attachments/assets/21aaf748-3f15-41de-9479-d48b3b8eba6d" />

> **No `-condebug`?** No problem — the app will automatically fall back to polling active public matches via the Deadlock API while Deadlock is running, and seamlessly switch back to `console.log` whenever `-condebug` is enabled.

---

## Running from Source

Requires Python 3.10+.

```bash
git clone https://github.com/jordan-david-evans/Deadlock-Rich-Presence.git
cd Deadlock-Rich-Presence
pip install -r requirements.txt
cd src
python main.py
```

<details>
<summary>Building a standalone executable & running tests</summary>

Build a single-file binary (`dist/DeadlockRPC.exe` on Windows, `dist/DeadlockRPC` on Linux):
```bash
pip install pyinstaller
python build.py
```

Run the test suite:
```bash
python -m unittest discover -s tests -v
```

</details>

<details>
<summary>Configuration options (<code>src/config.json</code>)</summary>

| Setting | Default | Description |
| --- | --- | --- |
| `launch_game` | `true` | Automatically launch Deadlock via Steam on startup. Set to `false` if you launch the game yourself. |
| `hero_image_mode` | `"url"` | `"url"` loads dynamic portrait URLs from the Deadlock API; `"asset"` uses legacy Discord asset keys. |
| `active_match_fallback` | `true` | Falls back to `/v1/matches/active` when `console.log` isn't available. |
| `active_match_poll_interval_seconds` | `20` | How often (in seconds) the fallback API checks for an active match. |
| `steam_account_id` | `""` | Optional Steam3 / SteamID64 override for the API fallback (auto-detected from Steam by default). |

</details>

<details>
<summary>How it works under the hood</summary>

- **Hero Sync (`src/hero_data.py`)**: Fetches hero names, hideout flavour text, portrait URLs, numeric IDs, and VMDL model folder aliases from `api.deadlock-api.com/v1/assets/heroes` and caches them locally for 24 hours.
- **Log Watcher (`src/console_log.py`)**: Tails Deadlock's `game/citadel/console.log` in real time to detect heroes, modes, maps, and party size without reading process memory.
- **API Fallback (`src/active_match.py`)**: Reads your signed-in Steam account ID from the Windows Registry or `loginusers.vdf` and polls `api.deadlock-api.com/v1/matches/active` whenever `console.log` is unavailable.

</details>

---

## Notes & Credits

- **Antivirus**: PyInstaller executables can occasionally trigger false positives. You can always inspect the code and run directly from source or build locally with `python build.py`.
- **Credits**: Forked from [Jelloge/Deadlock-Rich-Presence](https://github.com/Jelloge/Deadlock-Rich-Presence). Hero and match data powered by [Deadlock API](https://deadlock-api.com/).
