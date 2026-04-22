# System Architecture — Fundini

## Two-Agent Design (Security Boundary)

**Admin (OpenClaw)** — Mac Mini (:18789)
- Kevin via Discord — full access
- NEVER send admin messages via iMessage/SMS/WhatsApp

**Merchant (Hermes)** — VPS 5.161.46.109:8644
- Merchants via WhatsApp/iMessage — sandboxed
- No admin access, firewall locked to Mac Mini IP (69.194.3.221) only

## Message Flow
- **iMessage:** BlueBubbles (Mac Mini:1234) → Relay (:18790) → Hermes (VPS:8644) → back
- **WhatsApp:** Hermes (VPS:8644) directly
- **Kevin:** Discord → OpenClaw (admin)

## Hermes Details
- Config: /root/.hermes/config.yaml
- SOUL: /root/.hermes/SOUL.md
- Model: claude-sonnet-4-6
- Secret: fundini-imessage-relay-2026
- Pipeline: intake → research → bank statements → underwriting → funder submission → stip relay → funded
- Tools: /root/fundini-tools/

## Relay
- Script: `tools/imessage-relay.js`
- LaunchAgent: io.fundini.imessage-relay
- ⚠️ DO NOT KILL — critical BB↔Hermes bridge
- Has `stripThinking()` filter for chain-of-thought leaks

## BlueBubbles
- Mac Mini port 1234
- BB webhook → localhost:18790 (relay), NOT 18789

## SSH Access
- **Hermes VPS:** `ssh -i ~/.ssh/fundini_vps root@5.161.46.109`
- **Site VPS:** `ssh -i ~/.ssh/fundini_vps root@178.156.238.183`
- Deploy site: `bash tools/deploy.sh`

## Sites
- **fundini.io** — 178.156.238.183 (nginx /var/www/fundini/)
- **bot.fundini.io** — 5.161.46.109:3001 (pm2: fundini-upload)
- Old chatbot widget DEAD — do NOT restore bot.fundini.io/chat-widget.js

## QA Dashboard
- **URL:** https://bot.fundini.io/qa/ (login: kevin / fundini2026)
- Test reports: `qa/tests/` | Merchant logs: `qa/merchant-logs/`
- Cron: 3x daily at 9am, 2pm, 8pm PT
- 5 scenarios: happy path, email option, vague merchant, prompt injection, voice mention
- Auto-deploys to bot.fundini.io after each run, alerts #fundini-ceo on failure

## Technical
- Voice messages: Whisper (tiny model) at /Users/cloud/Library/Python/3.9/bin/whisper
- ffmpeg via homebrew | Platform: OpenClaw on macOS arm64
- OpenClaw model fallbacks: gpt-4.1-mini, claude-sonnet-4-6
- Memory: QMD local search (installed 2026-04-21), Memory Wiki (isolated mode)
- Exec security: full (no approval prompts — Kevin directive)

## Paperclip — Agent Orchestration
- Dashboard: http://127.0.0.1:3100 | Service: com.fundini.paperclip (launchd)
- Company ID: 94d4a3ec-95f2-4105-97dc-184c078a06c2 (prefix: FUN)
- Org: CEO → QA, Email Watcher, Deal Tracker, Hermes Monitor, DevOps
- Orchestration layer only — does NOT replace Hermes/relay/OpenClaw
