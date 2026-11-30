<p align="center">
  <img src="https://github.com/user-attachments/assets/6d562252-a7e6-44ab-bfeb-8a753469b117" width="700" alt="Deadlock Rich Presence">
</p>

<h1 align="center">Deadlock Rich Presence — Dynamic Edition</h1>

<p align="center">
  <a href="https://github.com/qwertyquerty/pypresence">
    <img src="https://img.shields.io/badge/using-pypresence-00bb88?style=flat-square&logo=discord" alt="Using pypresence">
  </a>
  <img src="https://img.shields.io/badge/platform-Windows%20%26%20Linux-lightgrey?style=flat-square" alt="Windows and Linux">
  <img src="https://img.shields.io/badge/heroes-100%25%20Dynamic%20API-8b5cf6?style=flat-square" alt="100% Dynamic Hero API">
  <a href="https://github.com/jordan-david-evans/Deadlock-Rich-Presence/releases/latest">
    <img src="https://img.shields.io/github/downloads/jordan-david-evans/Deadlock-Rich-Presence/total?style=flat-square" alt="Downloads">
  </a>
  <img src="https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square" alt="GPL-3.0 License">
</p>

<p align="center">
  Future-proof Discord Rich Presence for Valve's
  <a href="https://store.steampowered.com/app/1422450/Deadlock/">Deadlock</a>.
  Dynamically fetches hero names, hideout flavour text, VMDL model aliases, and live hero portraits directly from the Deadlock API — with automatic live-match API fallback when <code>-condebug</code> isn't enabled.
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/bb411785-66f4-43ce-8c9e-d979f6ca7e96" height="135" alt="Hideout presence">
  <img src="https://github.com/user-attachments/assets/1d872c8d-a10f-4807-89ea-3f5327471e4b" height="135" alt="Sandbox presence">
  <img src="https://github.com/user-attachments/assets/52f40fe4-fd2a-4abf-b404-280c84a50d8e" height="135" alt="Match presence">
  <img src="https://github.com/user-attachments/assets/112f40b9-d8d4-40f2-afa1-9f950a7ab438" height="135" alt="Party presence">
</p>

---

## Key Features

- **Zero-Maintenance New Hero Support**: Fetches hero metadata from `api.deadlock-api.com/v1/assets/heroes` and passes each hero's direct HTTPS portrait URL (`icon_hero_card`) straight to Discord Rich Presence — no manual Discord Developer Portal asset uploads required when Valve adds new heroes.
- **Automatic VMDL Alias Discovery**: Automatically maps internal model folder names (e.g. `abrams` → `atlas`, `archer` → `orion`, `digger` → `krill`, `doorman_v2` → `doorman`) directly from the API's `models` data.
- **Zero-Wait Patch Refresh**: If a brand-new hero appears in `console.log` or an active match right after a Deadlock update, the app automatically refreshes hero data in the background and updates Discord immediately. You can also trigger **Refresh Hero Data** anytime from the system tray.
- **Hybrid Detection (`-condebug` + Live Match API Fallback)**:
  - **Primary (`console.log`)**: Instant (<1s) local tracking for Main Menu, Hideout (with hero-specific flavour text), Queue, Sandbox, Bot Matches, Private Lobbies, Spectating, Party Size, and Silver's wolf form swap.
  - **Automatic Fallback (`/v1/matches/active`)**: If Deadlock is running without `-condebug`, the app auto-detects your Steam account ID and polls the Deadlock Live Match API so public matches still show your hero, portrait, game mode, and real match timer. Automatically yields back to `console.log` whenever `-condebug` is active.
- **Offline-Safe**: Ships with an up-to-date embedded fallback dataset for all 44 playable heroes and a schema-versioned local cache (`cache/heroes.json`, 24h TTL).
- **VAC-Safe & Lightweight**: Never touches game memory or injects into Deadlock. Runs quietly in the system tray on Windows and Linux (Proton).

---

## Installation

### Windows
1. Download **DeadlockRPC-windows-x86_64.zip** from the [latest release](https://github.com/jordan-david-evans/Deadlock-Rich-Presence/releases/latest).
2. Extract and run **DeadlockRPC.exe** — it will appear in your system tray.

### Linux
1. Download **DeadlockRPC-linux-x86_64.zip** from the [latest release](https://github.com/jordan-david-evans/Deadlock-Rich-Presence/releases/latest).
2. Extract and run:
```bash
unzip DeadlockRPC-linux-x86_64.zip
cd DeadlockRPC
chmod +x DeadlockRPC
./DeadlockRPC
```

### Recommended Steam Launch Option
By default, DeadlockRPC launches Deadlock via Steam with `-condebug`. For the most reliable instant tracking (including Hideout, Queue, and Sandbox), add `-condebug` to Deadlock's Steam Launch Options manually:

1. Right-click **Deadlock** in Steam → **Properties** → **General** → **Launch Options**
2. Add `-condebug` (e.g. `-console -condebug`)

<img width="480" height="119" alt="Steam launch options" src="https://github.com/user-attachments/assets/21aaf748-3f15-41de-9479-d48b3b8eba6d" />

*(If you don't add `-condebug`, the automatic `/v1/matches/active` API fallback will still display live public matches.)*

<details>
<summary>Running from source & building binaries</summary>

Requires Python 3.10+.

```bash
git clone https://github.com/jordan-david-evans/Deadlock-Rich-Presence.git
cd Deadlock-Rich-Presence
pip install -r requirements.txt
cd src
python main.py
```

Run tests:
```bash
python -m unittest discover -s tests -v
```

Build a standalone executable:
```bash
pip install pyinstaller
python build.py
```
Output: `dist/DeadlockRPC.exe` (Windows) or `dist/DeadlockRPC` (Linux).

</details>

---

## Configuration (`src/config.json`)

| Key | Default | Description |
| --- | --- | --- |
| `launch_game` | `true` | Automatically launch Deadlock via Steam with `-condebug` on startup (`false` if you manage launch options yourself). |
| `hero_api_urls` | `["https://api.deadlock-api.com/v1/assets/heroes?language=english"]` | Endpoints used to dynamically fetch hero names, portraits, hideout text, and VMDL aliases. |
| `hero_image_mode` | `"url"` | `"url"` uses dynamic HTTPS portrait URLs from the API (works for all new heroes); `"asset"` uses legacy Discord Developer Portal asset keys. |
| `active_match_fallback` | `true` | Enables `/v1/matches/active` polling when `console.log` is unavailable. |
| `active_match_poll_interval_seconds` | `20` | Polling interval (in seconds) for the API fallback. |
| `steam_account_id` | `""` | Optional Steam3 ID, SteamID64, or `[U:1:...]` override for the API fallback (auto-detected from Steam when empty). |

---

## How It Works

1. **Dynamic Hero Store (`src/hero_data.py`)**: Pulls live hero metadata, portrait URLs, numeric hero IDs, and VMDL model paths from `api.deadlock-api.com/v1/assets/heroes`, caching them locally and refreshing on-demand whenever an unseen hero appears.
2. **Local Log Watcher (`src/console_log.py`)**: Tails Deadlock's `game/citadel/console.log` to detect game phase, hero, party size, map, and match mode in real time without touching game memory.
3. **Active Match Fallback (`src/active_match.py`)**: Auto-detects your Steam account ID from the Windows Registry or `loginusers.vdf` and queries `api.deadlock-api.com/v1/matches/active` whenever `console.log` isn't present.

---

## Disclaimer

Antivirus software may occasionally flag PyInstaller-packaged executables as false positives. If you prefer, you can inspect the source and run directly with Python or build your own binary via `python build.py`.

---

## Credits

Forked from and built upon [Jelloge/Deadlock-Rich-Presence](https://github.com/Jelloge/Deadlock-Rich-Presence). Hero and live match data powered by [Deadlock API](https://deadlock-api.com/).
