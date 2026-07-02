# Lumière Flow — Beta Install Guide

**Version:** v1.5.1-dev · **Platform:** macOS (Apple Silicon + Intel)
**Contact / feedback:** [GitHub Issues](https://github.com/ThroughTheLensMedia/lumiere-flow/issues)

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

A **setup wizard** will appear. It has four steps:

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

### Step 4 — Done
The app finishes first-launch setup and opens the Library. Setup takes about 10–15 seconds (database initialization).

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
| KI-1 | Side-by-side compare view is built but not fully tested | Avoid for now |
| KI-2 | Library can feel sluggish with 5,000+ assets (no virtualized grid yet) | Use project filters to narrow the view |
| KI-3 | Orphaned tag cleanup button visible but not wired up | Ignore — no data loss |
| KI-4 | App is unsigned — Gatekeeper warning on first launch | Right-click → Open (one time only) |
| KI-5 | AI decisions don't show confidence scores | Review AI results manually |
| KI-6 | No IPTC batch editor (caption, copyright, creator) | Edit metadata in Lightroom after handoff |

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

Please report bugs and feature requests at:
**https://github.com/ThroughTheLensMedia/lumiere-flow/issues**

When filing a bug, include:
- What you were doing
- What you expected vs. what happened
- Any error messages visible in the app
- macOS version + whether you're on Apple Silicon or Intel
