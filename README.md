# Lumière Flow — Beta Install Guide

**Version:** v1.6.0-beta · **Platform:** macOS (Apple Silicon + Intel)
**Contact / feedback:** support@throughthelens.media or [GitHub Issues](https://github.com/ThroughTheLensMedia/lumiere-flow/issues)

---

## Why You're Here

You're testing Lumière Flow before its public release — a local-first photo & video workflow app for professional photographers (ingest → cull → tag → deliver). Your job: use it on real work and tell us what's confusing, broken, or missing.

Because this is a beta and **not an official App Store app**, two things are different:
- macOS will warn you on first launch (the app isn't Apple-notarized yet) — the fix is a one-time right-click → Open, covered below.
- Updates arrive automatically inside the app — no re-downloading.

---

## Before You Install

Lumière Flow requires three command-line tools. Install them once with [Homebrew](https://brew.sh):

```bash
brew install postgresql@16 exiftool rclone
```

> If you don't have Homebrew: paste `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` into Terminal and follow the prompts.

**rclone is optional** — only needed if you plan to use Google Drive delivery or NAS archiving. You can skip it and add it later.

---

## Install the App

1. Download **Lumiere Flow.app** from the GitHub release page.
2. Drag it to your **Applications** folder.
3. **First launch — Gatekeeper warning:** macOS will block the app because it isn't notarized yet (notarization is coming post-beta).

   **To open it:**
   - Right-click `Lumiere Flow.app` → **Open** → click **Open** in the dialog.
   - You only need to do this once. After the first open, it launches normally.

   Alternatively, run this in Terminal:
   ```bash
   xattr -cr /Applications/Lumiere\ Flow.app
   ```

---

## First Launch

The app starts a local web server and opens in your default browser at `http://localhost:3000`.

A **setup wizard** will appear. It walks you through configuration, then a quick beta orientation (your workflow order + how to send feedback). The config steps:

### Step 1 — Working Drive
Choose where Lumière stores your photos and exports.
- If you have an external SSD (e.g., a 1TB Crucial), select it. Lumière will create a `LumiereFlow/` folder on it.
- If you're on a laptop without an external drive, choose **"Use home folder"** — it creates `~/LumiereFlow/` instead.

### Step 2 — Password
Set a local admin password. This protects the app when others are on your machine. You can leave it blank if you're the only user.

### Step 3 — Gemini AI Key *(optional)*
AI features (auto-cull, subject tagging, bib detection, expression scoring) require a free Google Gemini API key.

To get one:
1. Go to [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Click **Create API key**
3. Copy and paste it into the setup wizard

You can skip this step and add the key later under **Settings → AI Configuration**.

### Step 4 — Beta orientation
Two quick info screens: the recommended workflow order and how to send feedback. You can revisit them any time via **Beta Guide** in the sidebar.

---

## Your First Session — Do These In Order

The app works best when each step feeds the next. Don't skip ahead.

1. **Install & open** the app (Gatekeeper right-click → Open, above).
2. **Complete the setup wizard** — working drive, password, Gemini key.
3. **Ingest a small test set first** — one SD card or a folder of 50–100 photos. Confirm thumbnails appear in the Library.
4. **Cull in the Review Queue** — approve/reject with the keyboard shortcuts below. Try Auto-Cull or Pre-Cull on a burst set.
5. **Tag & organize** — run Smart Scan for AI tags, assign a project, set your IPTC defaults in Settings.
6. **Export** — hand off approved shots to Lightroom with an export preset, or send a client gallery.
7. **Send feedback** — sidebar → **Send Feedback**, or email **support@throughthelens.media**. Attach `~/Library/Logs/LumiereFlow/api.log` if something broke.

Once that loop works on a test set, run it on a real shoot.

---

## Core Workflow

```
Ingest (SD card / SSD / drag-drop)
  → Review Queue (approve / reject / star)
  → AI Smart Scan (optional — tags subjects, detects blur)
  → Export → Lightroom or Luminar Neo
  → Deliver to client (Google Drive or client gallery)
```

**Keyboard shortcuts in Review Queue:**

| Key | Action |
|-----|--------|
| `A` | Approve |
| `R` | Reject |
| `H` | Hero |
| `D` | Deliverable |
| `1`–`5` | Star rating |
| `← →` or `J` `K` | Navigate |
| `Q` | Quick Cull mode |
| `?` | Show all shortcuts |

---

## Known Issues (Beta)

| # | Issue | Workaround |
|---|-------|-----------|
| KI-4 | App is unsigned — Gatekeeper warning on first launch | Right-click → Open (one time only) |

---

## Where Files Live

| Path | What's there |
|------|-------------|
| `~/Library/Application Support/LumiereFlow/` | App config, PostgreSQL database |
| `/Volumes/<your-drive>/LumiereFlow/uploads/` | Ingested photos |
| `/Volumes/<your-drive>/LumiereFlow/thumbnails/` | Generated previews |
| `/Volumes/<your-drive>/LumiereFlow/exports/` | Lightroom / Luminar export folders |
| `~/.lumiereflow/config.env` | API keys, path overrides |

---

## Giving Feedback

Easiest: click **Send Feedback** in the app sidebar — it opens an email to **support@throughthelens.media** with the app version prefilled. You can also file at [GitHub Issues](https://github.com/ThroughTheLensMedia/lumiere-flow/issues).

When reporting a bug, include:
- What you were doing
- What you expected vs. what happened
- Any error messages visible in the app
- The log file: `~/Library/Logs/LumiereFlow/api.log` (Settings → Help & Feedback → Reveal, or Finder → Go → Go to Folder)
