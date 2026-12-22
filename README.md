# Agentic Token Pricing — Auto-Updating Tracker

Fully automated. Every Monday 06:44 UTC the agent searches the web for new model
releases / price changes, updates `models.json` and emails you what changed. The
AI Bubble Dashboard reads `models.json` from this repo and shows the prices; the
GitHub Pages pricing page was retired on 22/12/2026. **Blended costs are computed in
Python — never by the LLM —** so the math is always correct. The LLM only extracts raw facts (names, prices, context).

> **Structure:** the workflow lives at `.github/workflows/check.yml`. Keep that
> path exactly — GitHub Actions only discovers workflows under `.github/workflows/`.

## Files

| File | Role |
|---|---|
| `models.json` | Source of truth — raw facts only |
| `check.py` | Weekly agent: web search → extract facts → merge → email |
| `.github/workflows/check.yml` | Cron + commit; on a push, serves `privacy.html` on Pages |
| `privacy.html` | Privacy policy of the Daily Macro Gmail app (Google's consent screen links to it); the only page Pages serves |

## One-time setup (~15 min)

### 1. Create the repo
- New GitHub repo (public is fine; private also works with Pages on paid, or keep public).
- Upload all files preserving the `.github/workflows/` folder structure.

### 2. Anthropic API key
- console.anthropic.com → API Keys → Create Key.
- Add credit (this runs ~once/week, cost is cents per run).

### 3. Gmail app-password
- Your Google account needs 2-Step Verification ON.
- myaccount.google.com → Security → 2-Step Verification → App passwords.
- Generate one for "Mail". Copy the 16-char string (no spaces).

### 4. Repo secrets
Settings → Secrets and variables → Actions → New repository secret. Add:

| Secret | Value |
|---|---|
| `ANTHROPIC_API_KEY` | your API key |
| `GMAIL_USER` | your.address@gmail.com |
| `GMAIL_APP_PASSWORD` | the 16-char app password |
| `MAIL_TO` | where to send the alert (can be the same gmail) |
| `DASHBOARD_URL` | the dashboard page linked from the weekly email |

### 5. GitHub Pages (privacy page only)
- Settings → Pages → Build and deployment → Source: **GitHub Actions**.
- A push that changes `privacy.html` or the workflow redeploys it.

### 6. Test it
- Actions tab → "weekly-token-pricing" → Run workflow (manual trigger).
- You should get an email within a few minutes and a commit of `models.json` if anything changed.

## DST note
GitHub cron is UTC and ignores daylight saving. `44 6 * * 1` (Monday 06:44 UTC) =
**08:44 in summer (CEST)**, 07:44 in winter (CET). Tuned so the summer slot is
exactly 08:44 local; the winter run lands an hour earlier. If you want a fixed
local time year-round you'd need two cron lines gated by month — or just accept
the 1-hour seasonal drift.

The `:44` is deliberate: GitHub's scheduler is best-effort and the on-the-hour
(`:00`) slots are heavily congested, so they are frequently delayed by tens of
minutes and occasionally skipped entirely. An odd minute off the hour is far
more punctual.

## Editing manually
Edit `models.json` and commit. The dashboard picks it up on its next pull.

## Cost guardrail
One Opus run with web search per week. If you want to cut cost, switch `MODEL`
in `check.py` to `claude-sonnet-4-6`.
