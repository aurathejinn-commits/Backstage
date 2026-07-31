# Design Document

## Overview

Backstage is a stream control toolkit for shock-content creators. It provides a CLI for running random shock loops against a PiShock device, OBS overlay control synced to shock events, and a viewer-triggered shock button system backed by a lightweight Railway server.

---

## Architecture

### Components

```
┌─────────────────────────────────────────────────────┐
│                  Streamer's machine                 │
│                                                     │
│  cli.py ──── pishock_client.py ────────────────────► PiShock API
│     │                                               │
│     └──── obs_client.py ──────────────────────────► OBS WebSocket
│     │                                               │
│     └──── HTTP polls ─────────────────────────────► Railway server
└─────────────────────────────────────────────────────┘
                                │
                          viewer URL
                                │
                         ┌──────▼──────┐
                         │   Browser   │
                         │  (viewer)   │
                         └──────┬──────┘
                                │ POST /shock/{token}/claim
                         ┌──────▼──────┐
                         │   Railway   │
                         │   server    │
                         └─────────────┘
```

### Key principle: credentials stay local

The Railway server holds **no PiShock credentials**. It is a pure relay:
- Accepts arm requests from the local CLI (authenticated by `ARM_SECRET`)
- Serves the viewer-facing shock button page
- Records `claimed` state + viewer-chosen intensity
- The local CLI polls for `claimed`, then fires PiShock directly

This means all shock calls originate from the streamer's machine. The Railway server cannot fire a shock on its own.

---

## Module breakdown

### `cli.py`

Entry point. Defines all CLI commands using Click. Loads `config.toml` at import time for default values. All business logic is delegated to other modules.

Commands:
- `shock-button` — arms a Railway slot, polls for claim, fires shock locally
- `rotate-token` — rotates the channel token on Railway; old viewer URL stops working immediately
- `get-url` — retrieves the current viewer URL without rotating (useful after a server restart)
- `link create` / `link watch` / `link create-and-watch` — PiShock Links API wrappers (legacy path)

### `worker.py`

Reserved for future worker loops.

### `pishock_client.py`

Handles PiShock authentication and shocker resolution. `get_shocker()` reads credentials from `.env`, fetches the account's `UserId`, claims the share code if needed, and resolves it to an integer shocker ID. Returns a `Shocker` instance with `shock()` and `headers` / `shocker_id` properties.

Auth headers used: `X-PiShock-Username`, `X-PiShock-Api-Key`, `X-PiShock-UserId`.

### `obs_client.py`

Wraps `obsws_python.ReqClient` (OBS WebSocket v5). Provides `show_source()` and `hide_source()` against a named scene. Caches scene item IDs. Degrades gracefully if OBS is unavailable or the password is wrong — the shock loop continues uninterrupted.

### `link_watcher.py`

Polls `GET /Links/{code}` on the PiShock API to detect viewer activations via `LastUsed` timestamp changes or `RemainingActivations` decrements. Shows the OBS shock overlay for `MaxDuration` ms on activation. Kept for reference; `shock-button` is the preferred path.

### `server/main.py`

FastAPI application deployed on Railway. In-memory slot state (`dict` protected by an `asyncio.Lock`). No database — state is short-lived and loss on restart is acceptable.

Viewers connect via Server-Sent Events (SSE) and receive real-time state updates. A single permanent URL serves all viewers; no per-session redirect is used.

Endpoints:

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/health` | none | Liveness check |
| `POST` | `/arm` | `ARM_SECRET` in body | Arm the slot; returns viewer entry URL |
| `GET` | `/arm/status` | `ARM_SECRET` query param | Poll for state + claimed intensity |
| `DELETE` | `/arm` | `ARM_SECRET` query param | Cancel the current `armed` or `grabbed` slot |
| `POST` | `/channel-token/rotate` | `ARM_SECRET` in body | Generate a new channel token; old URL stops working immediately |
| `GET` | `/channel-token/current` | `ARM_SECRET` query param | Return the current viewer entry URL |
| `GET` | `/shock/{channel_token}/events` | none | SSE stream; emits current state immediately then live updates |
| `GET` | `/shock/{channel_token}` | none | Permanent viewer page; state is SSE-driven after load |
| `POST` | `/shock/{channel_token}/grab` | none | Atomically transitions `armed → grabbed`; broadcasts to all viewers |
| `POST` | `/shock/{channel_token}/claim` | none | Viewer submits intensity; only succeeds from `grabbed` state |

---

## Channel token

The viewer entry URL is `<server>/shock/<channel_token>`. The channel token is a persistent secret that is independent of per-arm session tokens and is valid across multiple `shock-button` sessions.

- Pin `<server>/shock/<channel_token>` in your YouTube chat once; it remains valid until you explicitly rotate it
- `python cli.py rotate-token` generates a new token immediately; the old pinned URL returns a 404 gone-page
- Set `CHANNEL_TOKEN=<value>` in Railway env vars to survive restarts; without it a new ephemeral token is generated on each restart and `python cli.py get-url` recovers the current value
- Wrong tokens receive the same gone-page as an inactive slot to avoid revealing whether the server is a Backstage instance

## Slot lifecycle

```
         POST /arm
              │
           "armed" ──── first viewer POSTs /grab ────► "grabbed"
              │                                              │
         DELETE /arm                             viewer POSTs /claim
              │                                              │
         "cancelled"                                   "claimed"

         (armed or grabbed, if timeout_seconds set)
              │
           "expired"
```

- `armed`: slot is live; all viewers see "Claim control!" and can attempt a grab
- `grabbed`: the first viewer to POST `/grab` wins this state; all other viewers are immediately disabled via SSE broadcast; only the grabber may call `/claim`
- `claimed`: viewer submitted their intensity; CLI will fire the shock
- `cancelled`: CLI cancelled before claim; all viewer pages update via SSE
- `expired`: `timeout_seconds` elapsed without a claim; all viewer pages update via SSE

Both `/grab` and `/claim` are race-safe: state transitions happen atomically inside the `asyncio.Lock`. Intensity is clamped to `[min_intensity, max_intensity]` server-side.

---

## OBS overlay lifecycle

### `shock-button`

```
arm ──► show armed_source
  poll:
    grabbed ──► hide armed_source ──► show claimed_source
    claimed ──► hide claimed_source ──► show shock_source
                ──► shock() ──► [duration] ──► hide shock_source
cancel / timeout (before grabbed) ──► hide armed_source
cancel / timeout (after grabbed)  ──► hide claimed_source
```

- `armed_source` is visible while the slot is live and no viewer has grabbed it yet
- `claimed_source` is visible once a viewer has grabbed the control and is about to confirm — this is the brief "locked in" window before the shock fires
- `shock_source` is visible for exactly the shock duration

---

## Security model

| Threat | Mitigation |
|---|---|
| Random user arms a token | `POST /arm` requires `ARM_SECRET` in request body |
| Viewer exceeds intensity bounds | Server clamps `claimed_intensity` to `[min_intensity, max_intensity]` before storing |
| Two viewers both reach the confirm screen simultaneously | `/grab` is an atomic `armed → grabbed` transition inside `asyncio.Lock`; only the first caller wins and all others receive `{won: false}` immediately |
| Viewer spams grab/claim on an already-grabbed slot | State checks are inside the lock; non-`grabbed` state returns `{won: false}` with a message |
| Stale URL from a previous stream used to snipe a new session | Rotate the channel token between streams; old URL returns 404 |
| PiShock credentials exposed | Never sent to Railway; only exist in local `.env` |
| Replay attack on a used slot | State machine is one-way: `claimed`/`cancelled` slots reject further claims |

---

## Future directions

### Lottery mode
Instead of first-click-wins, collect all claimants during a window, then have the CLI pick a winner randomly. The server would need a `lottery` state and a `claimants` list.

### Tip unlock
A tip webhook (StreamElements, Ko-fi, etc.) POSTs to Railway with a shared webhook secret. Railway arms a token automatically and the viewer URL is printed/announced by the local CLI. The CLI would need a long-poll or SSE endpoint to receive the arm notification.

### Persistent token store
Replace the in-memory dict with SQLite (via `aiosqlite`) so tokens survive Railway restarts. Only needed if streams run very long or if Railway's free tier causes frequent cold starts.

### Multiple shockers
`get_shocker()` currently resolves a single share code. Supporting multiple shockers would require iterating shares and selecting by name or ID, then allowing `shock-button` to target a specific shocker by name.
