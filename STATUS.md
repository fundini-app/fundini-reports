# STATUS.md — Current State

> Quick reference. Updated frequently.

## Last Updated: 2026-04-21 7:10 PM PT (10:10 PM ET)

## System Health — All Green | QA 5/5 ✅
- **OpenClaw Gateway:** ✅ Running (v2026.4.15)
- **Hermes (VPS):** ✅ Healthy (restarted 4:50 PM PT with patches)
- **Relay (iMessage↔Hermes):** ✅ Running
- **BlueBubbles:** ✅ Running (HTTP 200)
- **WhatsApp Bridge:** ✅ Running on VPS
- **fundini.io:** ✅ Up (200)
- **bot.fundini.io:** ✅ Up (upload works)
- **SMS (Twilio):** ✅ Working
- **Email:** ✅ Working (smtp.gmail.com)
- **QMD Memory Search:** ✅ Working
- **Memory Wiki:** ✅ Enabled (isolated mode)
- **QA Tests:** ✅ 5/5 passing (fixed 4:50-5:10 PM PT)

## Live Dashboard
- **https://fundini.io/status.html** — mobile-first, auto-refreshing, with Test Now button

## Active Work
- Architecture guide fully implemented
- All channels operational and tested
- Obsidian vault syncing to GitHub every 15 min
- Waiting: Kevin to connect live application email feed
- Waiting: GoHighLevel API key + location ID from Kevin
- Waiting: Whitney stips for Green Lightning

## Cron Jobs (active)
- Email Monitor (every 15m) — gpt-4.1-mini
- QA merchant flow (3x daily) — Sonnet
- Merchant flow healthcheck (every 3h) — Sonnet
- Pipeline dashboard (3x daily) — Sonnet
- Morning/Afternoon Standups — Sonnet
- Vault auto-sync (every 15 min) — crontab, no LLM cost

## Blocked On Kevin
- GoHighLevel integration (API key + location ID)
- Connect live application email feed
