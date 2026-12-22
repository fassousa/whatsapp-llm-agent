# Architecture

## Components

| Component | Responsibility | Failure if missing |
|---|---|---|
| `bot.js` | Socket lifecycle, router, handlers, scheduler, queue wiring | nothing works |
| `lib/authStore.js` | Compact auth store: unique tmp + per-type write queue, corrupt-file quarantine, one-time legacy import; generic per-type buckets also persist `message-secret` (Baileys 7.2+) | truncated `keys-*.json`, "connected but deaf" |
| `lib/waVersion.js` | Live WhatsApp Web version discovery (two Baileys helpers diverge) + known-good list + env override | `405` on every connect, no QR offered |
| `lib/mediaGuard.js` | Video size pre-check, dual quota, serial task queue with priority/cancel/EWMA | OOM on 2 vCPUs; one user monopolizes the VM |
| `lib/stickerVideo.js` | WebP conversion, quality ladder, duration control | stickers over the size ceiling or cut at the wrong time |
| `lib/audioSticker.js` | Runtime protobuf patch for the sound-sticker layout (fields 26/134 still absent from Baileys 7.3.0) | sound stickers impossible on Baileys 7.3.0 |
| `lib/audioProvedor.js` | Route audio by duration (Gemini vs Groq) | short audio pays Groq's 10 s minimum |
| `lib/groq.js` | Groq Whisper client (multipart, size limit, timeout) | no external fallback when Gemini is 503 |
| `lib/geminiUso.js` | Token/second accounting and cost estimate (`!consumo`) | cost is invisible |
| `lib/autoAudio.js` | Decision + formatting for automatic transcription in configured groups | noisy or missing transcriptions |
| `lib/twitterMedia.js` | Resolve + download X/Twitter media with 15 MB limit; shared download helper accepts extra headers (used by TikTok) | no `!dl`/`!fig`/`!som` from X links |
| `lib/tiktokMedia.js` | Resolve TikTok links (full/short/mobile/embed) via page JSON + page cookies; smaller bitrate variant fallback for the 15 MB limit; shared by `!dl`, `!fig` and `!som` | no TikTok in download, sticker or sound-sticker commands |
| `lib/downloadMode.js` | `DOWNLOAD_MODE` enum (`off`/`owner`/`groups`/`all`) and the download/group-gate decision | ad-hoc release or removal of `!dl` |
| `lib/alerta.js` | In-memory failure counting, burst compaction, alert decision | noisy alerts or none at all |
| `lib/dedupe.js` | Prevents processing the same message twice after reconnect | duplicate replies |
| `lib/resets.js` | Domain date math (weekly/fortnightly resets) | wrong countdowns |
| `lib/codigos.js`, `lib/codigosMulti.js` | Redeem codes: fetch, order (newest first), cache, format | stale or wrong-ordered codes |
| `lib/participants.js`, `lib/grupoEventos.js` | Welcome/farewell messages | missing greetings |
| `lib/reconnectPolicy.js` | Backoff and cap per status code | reconnect storms / lost sessions |
| `lib/probe.js` | Liveness decision (fetchStatus) | silent hangs |
| `watchdog.js` | External supervision with heartbeat; respects `.precisa_parear` | silent death goes unnoticed |
| `game_data.json` | Versioned domain data (patch, banners, events) | stale answers |

## Message flow

```
1. Baileys emits messages.upsert
2. Filter: dedupe, history cutoff, decrypt state, content presence
3. Auto-transcribe check (configured groups only)
4. Extract: text, media type, quoted message, sender candidates (LID/JID/9th digit)
5. Parse: prefix "!" required, normalize alias → canonical command
6. Authorize: public | admin | owner (sticker/sound/download open in allowed groups); `DOWNLOAD_MODE` decides owner-only/all-groups overrides and `off` removes download commands from the parser
7. Handle:
   a. media → size check → serial queue → convert / download / route by duration
   b. text  → static answer, cached domain data, or formatted report
8. Reply (quoted when applicable)
9. Update counters and caches (atomic write; usage file debounced)
```

Every step that can fail is wrapped: a handler error logs and returns, it never takes the socket down. Logic worth testing lives in `lib/`; `bot.js` is glue (linted with `no-undef`).

## Reconnect state machine

```
connected ──disconnect(code)──► classify(code)
                                  │
        ┌─────────────┬───────────┼────────────────┬───────────────────┐
        ▼             ▼           ▼                ▼                   ▼
   401 loggedOut  515 restart  428 / 500 / other   405 stale version   attempts > cap
   archive after  reconnect    backoff (500: ≥60s,  discover live      write .precisa_parear
   2nd 401; stop  ~1s          30s→30min)           version, reconnect and stop; watchdog
                                                     with new version   respects it
```

State (`attempts`, last status) is persisted in `.reconnect_state.json` so a process restart does not reset the backoff into a hot loop.

The `401` handling is deliberately two-strike: an isolated `401` right after pairing is a race with `515` and does not mean the session died. Only a second `401` within two minutes archives the session and asks for a new QR.

## Liveness probe and silence detector

```
every PROBE_INTERVAL_MS (default 120s):
  fetchStatus(target) with PROBE_TIMEOUT_MS (default 20s)
    ok        → failures = 0
    timeout   → failures++
    failures ≥ PROBE_MAX_FAILURES (3) → controlled reconnect, failures = 0

  if last messages.upsert > SILENCE_ALERT_MS (default 30 min) while socket open:
    log [PROBE] "sem mensagens há Xmin ..." (warning only; night hours are quiet)
```

The probe never restarts the process — that is the watchdog's job. Separation keeps responsibilities testable.

## Watchdog

```
every 60s:
  .precisa_parear exists? → do NOT restart, log "escaneie o QR", return
  pm2 describe bot → is it online?
  .heartbeat mtime  → is it fresh (< WATCHDOG_STALE_MS, default 5 min)?
  if not, and last restart > 5 min ago, and not intentionally stopped:
     pm2 restart bot  (+ optional Telegram alert)
```

`WATCHDOG_DRY_RUN=1` and `node watchdog.js --check` exist so the logic can be exercised without touching production.

## Persistence

| File | Content | Why a file |
|---|---|---|
| `auth_info/keys-*.json` | Compact session, pre-key, sender-key, app-state, LID-mapping, identity-key and `message-secret` stores (Baileys 7.2+) | Baileys state; must survive restarts |
| `backups/auth_info-*.tar.gz` | Daily backup, 7-day retention | rollback a day instead of re-pairing |
| `data/gemini_uso.json` | Gemini tokens, Groq seconds per model | `!consumo` survives restarts |
| `.reconnect_state.json` | attempts, last status | avoid hot-loop after crash |
| `.precisa_parear` | marker with reason/time | stop reconnecting during a block |
| `.heartbeat` | last success timestamp | cheap liveness signal for the watchdog |
| `codes_cache.json`, `data/codigos_multi_cache.json` | redeem codes + discovery dates | ordering by date, no duplicate alerts |
| `data/metas.json` | curated stat goals per character | `!guia` quality |

All writes are atomic (write unique temp + rename, serialized per store) so a `kill -9` cannot leave a half-written JSON that breaks startup. Corrupt files are quarantined with a timestamp instead of being silently replaced.

## Failure modes and mitigations

| Failure | Symptom | Mitigation |
|---|---|---|
| Session invalidated | `401` on connect | stop and require re-pairing; never loop |
| Stale WhatsApp Web version | `405` at handshake, no QR, even with a fresh auth | live version discovery (`fetchLatestWaWebVersion`), fallback list, env override |
| Auth store corrupted | truncated `keys-sender-key.json`, "connected but deaf" | unique temp + per-type write queue, quarantine, one-time legacy import, daily backups |
| Deaf after reconnect | socket open, `fetchStatus` OK, zero new messages | disable history sync; silence detector warns; reconnect |
| Socket half-open | no messages, process alive | probe → controlled reconnect |
| Reconnect storm | dozens of handshakes in an hour | exponential backoff up to 30 min + cap → `.precisa_parear` |
| Process wedged | PM2 says online, no heartbeat | watchdog restart |
| Bad MAC burst | hundreds of log lines, possibly no real failure | in-memory counting per window; alert only on threshold; dedicated `Bad MAC` alert |
| Duplicate delivery after reconnect | same command answered twice | dedupe by message ID |
| Model quota exhausted | handler throws | fallback chain + duration routing + user-facing message |
| Sound sticker unsupported client | sticker without audio | documented; recipients need an updated client |
| TikTok page shape changes | `!dl`/`!fig`/`!som` cannot resolve a TikTok link | parser isolated in `lib/tiktokMedia.js` and fixture-tested; blocked/removed/photo posts get explicit messages; no external downloader dependency |
| Bad deploy | syntax error or undefined variable in prod | ESLint `no-undef`, `node --check`, JSON validation; hash gate before restart |
| Log leak | session keys in logs | redaction before write |

## Observability

- Every log line has an ISO timestamp and a subsystem tag (`[PROBE]`, `[WA]`, `[CONEXÃO]`, `[GEMINI]`, `[GROQ]`, `[AUTO-AUDIO]`, `[FIGURINHA]`, `[AUDIO]`, `[BAIXAR]`).
- `[WA] Handshake: <version>` shows which WhatsApp Web version was used — the first line to look at when a `405` appears.
- `[LENTO] comando "x" levou Nms` flags slow commands; `[LATÊNCIA] ping` splits preparation from send.
- `!status` exposes RAM, CPU, network, uptime and usage counters from inside the chat — the cheapest possible dashboard for a bot whose operator is also a user.
- `!consumo` exposes LLM usage and estimated cost.
- Health is observable from four places: PM2, the heartbeat file, the chat itself, and the silence/decrypt alerts. If all are silent, the watchdog alerts.
