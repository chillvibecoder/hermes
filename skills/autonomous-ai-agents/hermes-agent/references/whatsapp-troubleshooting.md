# WhatsApp Gateway Troubleshooting

This reference covers the Hermes WhatsApp gateway (Baileys-based Node.js bridge) — common failure modes, diagnostic steps, and one-shot fixes gleaned from real migrations and breakages.

## Architecture at a Glance

- **Python side**: `gateway/platforms/whatsapp.py` → spawns Node bridge, talks to it over HTTP on `localhost:3000`
- **Node side**: `scripts/whatsapp-bridge/bridge.js` (Baileys + Express) → holds the WhatsApp Web connection, prints a QR code on first run, stores auth in `~/.hermes/whatsapp/session/`
- **Config sources**: `~/.hermes/config.yaml` (`whatsapp:` block) and `~/.hermes/.env` (`WHATSAPP_*` env vars). The Python adapter reads both; the Node bridge only reads env vars passed from the Python side.

## First-Line Diagnostics

```bash
# 1. Is the gateway actually running?
hermes gateway status

# 2. Python-side errors
tail -50 ~/.hermes/logs/gateway.log | grep -i whatsapp

# 3. Bridge-side errors and QR code
tail -50 ~/.hermes/whatsapp/bridge.log

# 4. Is port 3000 already taken?
lsof -i :3000
```

## Symptom: "ignored, reason: allowlist_mismatch"

Root causes, in order of likelihood:

### A. Masked / invalid phone number in env var

If you migrated from OpenClaw or set the value by hand, a masked number like `+852****2915` is passed **literally** to the bridge. It will never match any real sender ID.

**Fix:**
```bash
# In ~/.hermes/.env — use the RAW digits, no masking, no country-code plus
WHATSAPP_ALLOWED_USERS=85267582915
```

The bridge normalizes identifiers by stripping `+` and `@…` suffixes, but it does NOT expand asterisk masks. If you want an open bot, explicitly set `WHATSAPP_ALLOWED_USERS=*`.

### B. Number correct but LID mapping missing

In bot mode the bridge resolves both phone numbers and WhatsApp LIDs (anonymized IDs) via files in `~/.hermes/whatsapp/session/lid-mapping-*.json`. If these files are stale or from a different device link, the resolver chain breaks.

**Fix:** wipe and re-link:
```bash
hermes gateway stop
mv ~/.hermes/whatsapp/session ~/.hermes/whatsapp/session.bak.$(date +%s)
mkdir -p ~/.hermes/whatsapp/session
hermes gateway start
# Then scan the fresh QR code in bridge.log
```

### C. Config/env drift

The Python adapter reads `WHATSAPP_ALLOWED_USERS` from env **before** `config.yaml`. Check BOTH places:

```bash
grep WHATSAPP ~/.hermes/.env
grep -A 8 "^whatsapp:" ~/.hermes/config.yaml
```

Recommended canonical config (config.yaml):
```yaml
whatsapp:
  enabled: true
  allow_from:
  - '85267582915'
  dm_policy: allowlist
  group_policy: allowlist
  require_mention: false
```

## Symptom: "No session found to decrypt message" (group chats)

This is a Baileys session corruption symptom. The Signal group-cipher state gets out of sync when the bridge restarts too often or crashes mid-sync.

**Fix:** Same as above — full session wipe + re-scan QR code. There is no reliable way to recover the cipher state incrementally.

## Symptom: QR Code Keeps Re-appearing / Never Stays Connected

Likely causes:
1. **Double bridge process** — another Node bridge is already on port 3000; the new one fails silently. Check with `lsof -i :3000`, kill the stale `node bridge.js` process, then restart gateway.
2. **Empty / corrupt session dir** — if `session/` exists but has no valid `creds.json`, Baileys treats it as a first run and keeps asking for QR.
3. **Multi-device unpairing** — the phone was unlinked from WhatsApp Web. The bridge must be re-paired.

## Symptom: "Poll error: Cannot connect to host 127.0.0.1:3000"

The Python adapter cannot reach the Node bridge. Usually because:
- Bridge crashed (check `bridge.log` for stack traces)
- Bridge is still starting up (give it 5–10 seconds)
- Node modules missing or outdated (run `npm install` inside `scripts/whatsapp-bridge/`)

## OpenClaw Migration Residue

If the user previously ran OpenClaw, check for these stale artifacts AFTER running `hermes claw migrate`:

- `terminal.cwd` in `config.yaml` still pointing to `~/.openclaw/workspace` — change to the real home/working directory
- Masked phone numbers in `.env` copied from OpenClaw's settings
- Duplicate `WHATSAPP_ENABLED=true` entries

```bash
# One-shot audit
hermes claw migrate --dry-run
grep "openclaw" ~/.hermes/config.yaml
grep "openclaw" ~/.hermes/.env
```

## Quick Reset Script

If all else fails, this sequence returns WhatsApp to a known-clean state:

```bash
hermes gateway stop
kill -9 $(lsof -ti :3000) 2>/dev/null
mv ~/.hermes/whatsapp/session ~/.hermes/whatsapp/session.bak.$(date +%s)
mkdir -p ~/.hermes/whatsapp/session
> ~/.hermes/whatsapp/bridge.log
hermes gateway start
sleep 5
tail -f ~/.hermes/whatsapp/bridge.log
# ^C after scanning QR code
```

## Key Files and Paths

| File / Dir | Purpose |
|---|---|
| `~/.hermes/.env` | Env vars: `WHATSAPP_ENABLED`, `WHATSAPP_MODE`, `WHATSAPP_ALLOWED_USERS` |
| `~/.hermes/config.yaml` | Structured `whatsapp:` block (allow_from, dm_policy, group_policy, require_mention) |
| `~/.hermes/whatsapp/session/` | Baileys auth state, LID mappings, bridge.pid |
| `~/.hermes/whatsapp/bridge.log` | Node bridge stdout/stderr (QR code, errors, allowlist hits/misses) |
| `~/.hermes/logs/gateway.log` | Python adapter logs (connection, poll errors, double-run detection) |
| `scripts/whatsapp-bridge/bridge.js` | Source of the Node bridge |
| `scripts/whatsapp-bridge/allowlist.js` | `normalizeWhatsAppIdentifier`, `matchesAllowedUser` logic |
