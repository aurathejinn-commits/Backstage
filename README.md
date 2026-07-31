# Backstage

Stream control tools for live shock-content creators. Backstage integrates with [PiShock](https://pishock.com) and [OBS Studio](https://obsproject.com) to let you hand out viewer-triggered shock controls directly from your terminal.

## Features

- **OBS overlays** — armed/claimed/shock sources toggle in sync with actual API calls
- **Shock button** — arm a viewer URL from the terminal; viewer picks intensity within your bounds; shock fires locally

## Requirements

- Python 3.11+
- PiShock account and device
- OBS Studio with WebSocket Server plugin (optional)
- Railway account for the shock-button server (optional)

## Quick start

```powershell
# 1. Clone and create a virtual environment
git clone https://github.com/yourname/Backstage
cd Backstage
python -m venv venv
.\venv\Scripts\Activate.ps1

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure credentials
copy .env.example .env
# Edit .env with your PiShock username, API key, and share code

# 4. (Optional) Configure OBS overlays
copy config.toml.example config.toml
# Edit config.toml with your OBS WebSocket password and scene/source names

# 5. Arm a shock button
python cli.py shock-button
```

## Commands

### `shock-button`

Arms a one-time viewer URL on the Railway server and waits for a claim. The viewer picks an intensity within your set bounds; the shock is fired locally. Press any key to cancel and expire the link.

OBS sources transition through three states: `Shock Armed` (link is live, waiting for a grab) → `Shock Claimed` (viewer has grabbed the control and is in the confirm window) → `Shock Alert` (shock firing).

```
python cli.py shock-button
    [--max-intensity PCT]   maximum intensity the viewer can choose  (default: 100)
    [--duration MS]         shock duration in milliseconds           (default: 2000)
    [--timeout SECS]        seconds before the link auto-expires, 0 = no timeout (default: 120)
    [--label TEXT]          text shown on the viewer page
    [--poll-interval SECS]
    [--no-obs]
```

Requires `RAILWAY_URL` and `ARM_SECRET` in `.env`. See [docs/deployment.md](docs/deployment.md).

### `rotate-token`

Rotates the channel token on Railway, invalidating the old viewer URL and printing a fresh one to pin in chat.

```
python cli.py rotate-token
```

### `get-url`

Prints the current viewer URL without rotating it. Useful after a Railway restart when `CHANNEL_TOKEN` is not set.

```
python cli.py get-url
```

### `link create` / `link watch` / `link create-and-watch`

Manages PiShock Links API entries. Kept for reference — the `shock-button` command is preferred.

## Configuration

### `.env`

| Variable | Description |
|---|---|
| `PISHOCK_USERNAME` | Your PiShock username |
| `PISHOCK_API_KEY` | Your PiShock API key |
| `PISHOCK_SHARE_CODE` | Share code from the PiShock app |
| `RAILWAY_URL` | Public URL of your deployed Railway server |
| `ARM_SECRET` | Shared secret for arming tokens (must match Railway env var) || `CHANNEL_TOKEN` | (Optional) Persist the viewer URL across Railway restarts — run `rotate-token` or `get-url` to retrieve if unset |

### `config.toml`

```toml
[random_shock]
min_duration  = 1
max_duration  = 2
min_intensity = 20
max_intensity = 40
min_cooldown  = 5
max_cooldown  = 10

[obs]
host         = "localhost"
port         = 4455
password     = "your_obs_websocket_password"
scene        = "YourSceneName"
armed_source   = "Shock Armed"    # shown while link is live, waiting for a viewer
claimed_source = "Shock Claimed"  # shown when viewer has the page open before pressing the button
shock_source   = "Shock Alert"    # shown for the exact duration of each shock
```

## OBS setup

1. In OBS: **Tools → WebSocket Server Settings** → enable, set a password
2. Create three image sources in your scene (hidden by default):
   - `Shock Armed` — shown while a shock link is live and waiting for any viewer to grab it
   - `Shock Claimed` — shown after a viewer grabs the control but before they confirm the shock
   - `Shock Alert` — shown for the exact duration of each shock being fired
3. Fill in the `[obs]` section of `config.toml`

## Security

- The Railway server holds **no PiShock credentials** and never calls PiShock directly
- `ARM_SECRET` is required to arm tokens — viewers cannot create their own links
- Viewer intensity is clamped server-side to your configured bounds before the shock is fired
- Token URLs use UUID4 (128-bit entropy) — unguessable by brute force

See [docs/design.md](docs/design.md) for the full architecture.
