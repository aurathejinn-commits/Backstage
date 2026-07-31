# Deployment Guide

This guide covers deploying the Backstage shock server to Railway and wiring it up to the local CLI.

## Prerequisites

- A [Railway](https://railway.app) account (free tier is sufficient)
- Your Backstage repo pushed to GitHub (private or public — both work)
- Python 3.11+ and the local venv set up

---

## 1. Generate an ARM_SECRET

This secret authenticates your local CLI to the Railway server. Generate a strong random value:

```powershell
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Save the output — you will need it in both Railway and your local `.env`.

---

## 2. Deploy to Railway

## 3. Set the root directory and environment variables

### 3a. Create a new project

1. Go to [railway.app](https://railway.app) and log in
2. Click **New Project → Deploy from GitHub repo**
3. Authorise Railway to access your GitHub account if prompted
4. Select your `Backstage` repository

### 3b. Set the root directory

Railway will try to run the project from the repo root. You need to point it at `server/` instead:

1. Click the service that was created
2. Go to **Settings → Source**
3. Set **Root Directory** to `server`
4. Railway will redeploy automatically

### 3c. Set the environment variable

1. In the service, go to **Variables**
2. Add: `ARM_SECRET` = the value you generated in step 1
3. Railway will redeploy

### 3d. Generate a public domain

1. In the service, go to **Settings → Networking**
2. Click **Generate Domain**
3. Copy the domain — it will look like `backstage-production.up.railway.app`

### 3e. Verify the deployment

```powershell
curl https://backstage-production.up.railway.app/health
# Expected: {"status":"ok"}
```

If you see a 502 or connection error, check the **Deployments** tab in Railway for build/start errors.

---

## 4. Configure the local CLI

Edit your local `.env` file:

```env
RAILWAY_URL=https://backstage-production.up.railway.app
ARM_SECRET=<same value as Railway>
```

---

## 5. Set up the channel token

The viewer entry URL format is `https://<your-domain>/shock/<channel_token>`. You can pin this URL in your YouTube chat and reuse it across streams.

First, get the URL the server generated on startup:

```powershell
python cli.py get-url
```

This URL is valid but ephemeral — it will change if Railway restarts `CHANNEL_TOKEN` isn't set. To make it permanent:

1. Copy the token from the URL (the UUID after `/shock/`)
2. In Railway → **Variables** → add `CHANNEL_TOKEN = <the UUID>`
3. Railway will redeploy; `python cli.py get-url` will now return the same URL after any restart

To invalidate an old URL (e.g. between streams or if it was shared too broadly):

```powershell
python cli.py rotate-token
# Prints the new URL — update your pinned link
# Update CHANNEL_TOKEN in Railway to the new value to persist it
```

---

## 6. Test end-to-end

```powershell
.\venv\Scripts\Activate.ps1
python cli.py shock-button --max-intensity 40 --duration 1000 --label "Test"
```

The terminal will print a URL. Open it in a browser — you should see the intensity slider and ZAP button. Click it, and the shock should fire locally.

---

## Redeployment

Any push to the connected GitHub branch triggers an automatic redeploy. No manual steps needed.

Since the slot store is in-memory, any redeploy will expire all currently armed slots. Slots in active use (already printed in chat) will show "expired" to viewers after a redeploy. Keep this in mind during streams — avoid deploying while a shock-button is live.

---

## Railway free tier limits

Railway's free tier includes $5/month of usage credit. The shock server is extremely lightweight (no database, no background jobs) and will comfortably stay within free limits under normal streaming use.

---

## Environment variables reference

| Variable | Where | Description |
|---|---|---|
| `ARM_SECRET` | Railway + local `.env` | Shared secret for arming slots and managing tokens |
| `CHANNEL_TOKEN` | Railway (optional, recommended) | Persists the viewer entry URL across restarts; generate once with `rotate-token` and set here |
| `RAILWAY_PUBLIC_DOMAIN` | Set automatically by Railway | Used by the server to construct viewer URLs |
| `PUBLIC_URL` | Optional, local `.env` | Override base URL (useful for local testing) |

The Railway server does **not** need PiShock credentials. All PiShock calls happen locally.

---

## Local testing (without Railway)

You can run the server locally to test the viewer page before deploying:

```powershell
.\venv\Scripts\Activate.ps1
pip install fastapi uvicorn[standard] requests python-dotenv pydantic
cd server
copy .env.example .env
# Edit .env: set ARM_SECRET=test
$env:ARM_SECRET="test"; uvicorn main:app --reload
```

Then in a second terminal:

```powershell
# In local .env:
# RAILWAY_URL=http://localhost:8000
# ARM_SECRET=test
python cli.py shock-button --max-intensity 50 --duration 1000
```

Open the printed URL in a browser to test the viewer page. Note: shocks will fire for real if your PiShock credentials are configured.
