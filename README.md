# WhatsApp agent with an LLM in the loop — an engineering case study

A production WhatsApp assistant running unattended on a single GCP VM since November 2026, serving a real community: stickers and GIFs (including stickers with sound), media download from X/Twitter and TikTok, audio transcription and summarization, image description, game utilities, and a daily job that checks for new redeem codes and posts them at 09:00 BRT.

The code is private because it serves real users (phone numbers, group IDs and session material). This repository documents the engineering: the constraints, the architecture, the failure modes and the trade-offs. Excerpts available on request.

---

## 1. The constraint that shapes everything

WhatsApp has no official bot API for personal numbers. The practical options are:

| Option | Reality |
|---|---|
| WhatsApp Cloud API | Official and stable, but tied to a business number, template messages and per-conversation pricing — wrong fit for a community bot answering free-form commands |
| Unofficial multi-device libraries (Baileys) | Full protocol access, no per-message cost, but **no delivery guarantees, no SLA, session can be invalidated by the server, and the protocol is a moving target** |

I chose Baileys. That decision moves the entire engineering problem from "build features" to **"keep a fragile socket alive and never lose the session"** — which is where most of the work actually went.

The protocol being a moving target is not theoretical: WhatsApp periodically bumps the minimum WhatsApp Web client version and rejects stale handshakes with `405`. That failure looks exactly like a session problem and is not one — more in section 3.

## 2. Architecture

```
WhatsApp ──► Baileys socket ──► compact auth store (atomic, quarantined)
                                   │
                                   ▼
                        message filter (dedupe, history, decrypt)
                                   │
                 ┌─────────────────┼──────────────────┬──────────────────┐
                 ▼                 ▼                  ▼                  ▼
        sticker pipeline      audio pipeline      game data       auto-transcribe
     (ffmpeg webp/opus,   (Gemini Transcribe →   (game_data.json,  (configured groups,
      runtime proto patch,  Groq fallback,        caches, codes)    no command needed)
      quality ladder)       routing by duration)
                 │                 │                  │
                 └─────────────────┴──────────────────┘
                                   ▼
                        liveness probe (2 min) + heartbeat
                                   ▼
                     reconnect policy / watchdog (PM2)
```

One main process plus a second process for the watchdog. No database, no orchestrator — deliberate, because the operating budget is a single small VM (2 vCPUs, ~1 GB RAM) and the workload is bursty but small. The one queue that exists serializes ffmpeg work, because parallel conversions on 2 vCPUs is how you run out of RAM.

## 3. Reliability is the product

A bot that dies silently is worse than no bot: users assume it works and get no answer. Every failure mode below happened in production and shaped the stack.

**Layer 0 — the session is the single most expensive asset.** Losing it means asking a human to scan a QR code, a few times a day if things go wrong. The auth store therefore gets its own care:

- **Atomic writes with a per-type queue.** The original store shared one temp file (`arquivo.tmp`) across concurrent saves; two writers raced, one renamed a half-written file, and `keys-sender-key.json` ended up truncated at 4.7 MB. The bot went "connected but deaf" (hundreds of `Bad MAC` per hour) and every fix was incremental until a clean re-pair was needed. The store now writes to a unique temp file, serializes writes per key type, and **quarantines** any corrupt file (renames it with a timestamp and logs it) instead of silently starting empty.
- **One-time legacy import.** An earlier store kept 800+ per-key files that were re-imported on every boot, reintroducing stale pre-keys — fuel for `Bad MAC`. A marker file now makes the import run once.
- **Keep the library current.** The jump from `7.0.0-rc14` to `7.3.0` brought security fixes, the native `message-secret` key type and a built-in `CB:status` ACK that retired a manual workaround. Deprecated calls (`printQRInTerminal`, `useMultiFileAuthState` in helper scripts) were removed in the same pass; the compact store already persisted the new key type.
- **Daily backups, 7-day retention**, with a documented restore. A day of rollback is the difference between "restore a file" and "re-pair".
- **Reconnect cap.** Repeated handshakes during a block only make it worse; after `N` consecutive failures the bot writes `.precisa_parear` and stops. The watchdog reads that marker and does not restart.

**Layer 1 — reconnect logic inside the process.** Baileys reports disconnect reasons as status codes, and the correct response differs per code:

| Code | Meaning | Response |
|---|---|---|
| `515` | restart required to finish pairing | reconnect in ~1 s — waiting 30–60 s here lets a freshly paired session expire and turn into `401` |
| `500` | bad session, server still cleaning the stream | wait at least 60 s |
| `428` | connection closed, often transient | exponential backoff, capped at 30 min |
| `401` | logged out | do **not** loop; require a new pairing |
| `405` | connection failure — **stale WhatsApp Web version** | discover the current version live and reconnect |

The `405` case is worth a paragraph. On a Friday evening the bot dropped and every reconnect failed in under a second, before a QR was even offered. Testing with a **brand-new empty session also returned 405**, which ruled out the account and pointed at the client. The cause: Baileys exposes two version helpers and they diverge — `fetchLatestWaWebVersion()` asks WhatsApp live and returned `2.3000.1056670190`, while `fetchLatestBaileysVersion()` reads a file in the repository and returned `2.3000.1043857760`, which the server had just started rejecting. The bot now queries both on every start, picks the highest, and keeps a known-good list and an env override as fallbacks. The same resolver was applied to the pairing scripts — otherwise the next QR would have been dead on arrival.

**Layer 2 — liveness probe.** The socket can stay "open" while the account is unreachable. Every 2 minutes the process calls `fetchStatus` with a timeout; after 3 consecutive failures it forces a controlled reconnect. This converts a silent hang into a recoverable event.

**Layer 3 — external watchdog.** A separate PM2 process checks every 60 seconds that (a) the bot process exists, (b) it is online according to PM2, and (c) a `.heartbeat` file is fresh (under 5 minutes). It restarts at most once per 5 minutes, respects an intentional `pm2 stop`, respects `.precisa_parear`, and sends an optional Telegram alert.

The layers are independent on purpose: a bug in the reconnect path cannot disable the probe, and a bug in the probe cannot disable the watchdog.

**Two failure modes where the socket is alive but useless:**

- *Deaf after history sync.* After a reconnect, WhatsApp pushed ~800 old messages (`append`); processing the burst left the connection mute — socket open, `fetchStatus` OK, heartbeat fresh, zero new messages, and `!ping` unanswered. The bot uses no history, so history sync is now disabled (`shouldSyncHistoryMessage: false`).
- *Bad MAC floods.* A message with no session can test dozens of old sessions, producing hundreds of log lines even when it recovers in a second. Failures are now counted **in memory** (immune to log rotation) and the alert only fires when the failure is real — a dedicated alert in the chat is reserved for `Bad MAC`, the signature of a broken session.

## 4. The media pipeline

WhatsApp users send whatever they have. The bot must normalize before it can do anything useful:

- **Stickers:** validate the WebP container, inject EXIF metadata (pack name + author), convert images and short videos to a **square center crop** — the earlier transparent padding rendered as black bars on animated WebP. Video is cut at up to 20 s and kept in sync with its audio: the same duration is used to cut the video, cut the audio (Ogg Opus, 48 kHz mono) and fill `audioMessage.seconds`; the sticker and the sound therefore end together.
- **Size ceiling.** Animated stickers must fit under ~900 KB. A single encode at 20 fps is often too big, so the converter walks a **quality ladder** (fps × libwebp quality), estimates the right rung from the first attempt (no re-encoding the whole ladder), and only shortens the duration if the lightest rung still does not fit. Measured on a real 16.6 s clip: `compression_level 6 → 17 s / 1927 KB`, `level 4 → 10 s / 1940 KB`; the default is now 4 — same size, 40% less CPU.
- **Stickers with sound (beta WhatsApp feature).** The feature uses two protobuf fields that do not exist in Baileys 7.3.0 either: `StickerMessage.audioMessage` (field 26) and `Message.audioStickerMessage` (field 134). Instead of forking the library, the bot **patches the generated encoder at runtime** to append both fields and sends via `relayMessage`. Recipients on older clients get a normal sticker without audio; a WhatsApp change can break the patch until it is updated. It is E2E-encrypted, so the server cannot reject the layout.
- **X/Twitter and TikTok media.** fxtwitter/vxtwitter resolve X posts; TikTok is resolved by reading the video page's embedded JSON and replaying the page's own cookies to the CDN (without them the media URL returns 403). Both share a 15 MB ceiling, the serial queue and the conversion path; photo posts and oversized files get specific messages. TikTok needs no new dependency but depends on the page shape, so it can break when TikTok changes; only public videos are supported. The download command (`!dl`, `!download`, `!baixar`, `!video`) and the sticker/sound commands (`!fig`, `!som`) accept both.
- **Audio:** download the voice note, route it by duration, and return text. Short audio goes to Gemini (no minimum), long audio to Groq Whisper (which bills a 10 s minimum per call and has its own free quota) — a routing rule born from reading the price tables, not from guessing. `transcribe` and `summarize` are separate modes; a 4-minute audio summarized is cheaper and more useful than a wall of transcription.
- **Images:** describe, not classify — the prompt is tuned for "what is in this image, in Portuguese, for a chat context".
- **Quoted messages:** commands often arrive as a reply to the target media, so sender and media resolution must walk the quoted-message tree.
- **Queue and quotas.** Media work runs through a serial queue with queue-position feedback (`⏳ 2 na frente, ~30s`), admin priority and cancellation (`!fila cancelar`). Per-user quotas (3 stickers / 5 min, 2 sound stickers / 5 min) keep one user from monopolizing the VM.

## 5. Cost control

LLM calls are the only marginal cost — and on free tiers, quota is the real currency.

1. **Expensive paths are owner-only** (transcription, summarization, image description), with a small allowlist of private-chat guests. Groups never trigger them by default.
2. **Dedicated ASR first.** Gemini Transcribe 1 (December 2026) is purpose-built for speech, prices ~37% below its predecessor on the paid tier, has its own quota bucket — and the generic flash model it replaced was returning `503 high demand` at the time. The chain is `gemini-transcribe-1 → gemini-3.5-transcribe → flash`, with **Groq Whisper** as an external free fallback.
3. **Model fallback instead of failure.** The call tries a list of models in order, cools down unavailable ones for 10 minutes and surfaces quota errors to the user in plain language.
4. **Usage is visible.** `!consumo` shows requests, audio minutes, tokens per model, Groq seconds billed (with its 10 s minimum) and an estimated paid-plan cost in dollars and reais. On the free tier the cost is zero; the limit is quota.
5. **Automatic transcription in one low-volume test group**, with a per-group rate limit — a way to evaluate the API quality without opening the faucet in the busy groups.

Still missing: a hard daily budget cap. The `/consumo` command and cooldowns make usage visible, but a runaway loop would be limited by the providers' quotas, not by the bot.

## 6. Security model

A WhatsApp bot is an account with a phone number; the threat model is unauthorized use of that account and its data.

- **Two authorization primitives only:** owner list and group allowlist. Anywhere else, the bot is silent — it does not answer, react or log message content.
- **A single enum for download scope.** The download commands are the one feature whose audience is intentionally configurable: `DOWNLOAD_MODE` (`off` / `owner` / `groups` / `all`, default `groups`) plus a download-only group allowlist. Broad access is a deliberate config change, not a code edit; `all` still leaves private chats owner-only, and `off` removes the commands from the parser.
- **Sender resolution across ID variants.** WhatsApp now exposes LID and JID identifiers, and Brazilian numbers have an optional ninth digit. Authorization resolves the sender across all candidate IDs *before* deciding — the usual hole in WhatsApp bots is comparing a single ID.
- **It never leaves a group.** The bot runs on the owner's number, so a `groupLeave` call would remove the owner from the group. Non-authorized groups stay silent; there is no code path that removes participants, and a test asserts it.
- **Secrets and session material never leave the machine.** `.env` and `auth_info*` are gitignored; session keys are redacted from logs before being written.
- **Configuration is data, not code.** Phone numbers, group IDs and guest lists are environment variables; the repository contains no personal data.

## 7. Deployment

```
deploy.sh ──► package everything locally into one tar
          ──► one SSH call: tar over stdin → extract → verify sha256(bot.js)
          ──► restart bot + watchdog ONLY if content changed and hash matches
```

Three things shaped this:

- **Speed.** The first deploy was ~10 `scp` calls + ~7 `ssh` calls (each opens a tunnel and resolves metadata): 1–2 minutes. Now it is one tar streamed over a single SSH call and a local extraction: **7–12 seconds**.
- **Conditional restart.** Every restart is a new WhatsApp handshake, and a restart storm is how a session gets invalidated. The deploy compares a content hash and prints "Nada mudou: sem restart (sessão do WhatsApp preservada)" when nothing changed.
- **Integrity gate.** Streaming a tar over stdin once truncated the gzip stream mid-way (all files were extracted, but the tar reported an error). The deploy now verifies the extracted `bot.js` hash against the local one and **refuses to restart** if it differs.

Validation before deploy: **ESLint with `no-undef` as an error**, `node --check` on the entrypoints, a JSON validation of `game_data.json`, and the test suite (273 tests) — all in CI too.

`no-undef` is not decoration: three separate runtime failures in one week ("`DURACAO_FIGURINHA_S` is not defined", "`duracaoFinalVideo` is not defined", "`sticker` is not defined") came from refactors that moved a declaration or missed a destructuring. Neither `node --check` nor the tests caught them; the code is syntactically valid and only fails at runtime. Lint catches them at commit time. One of the lint warnings also exposed a real bug: the most-used `!fig` branch was not passing user/chat to the queue, so `!fila cancelar` silently did not work there.

Logs are rotated by `pm2-logrotate` (20 MB, 7 files, daily) and every line carries an ISO timestamp.

## 8. What I would do differently

- **State in a database from day one.** JSON-on-disk was right for a single process; it makes multi-tenant or multi-process deployments impossible. SQLite would have kept the operational simplicity with real transactions.
- **Tests on the router, not just the pure helpers.** The pure modules have tests; the authorization matrix — the part where a bug is a security bug — does not. The same gap appears in orchestration: variable-scope bugs lived in the 2,000-line entrypoint, where nothing could reach them until ESLint was added. The fix that stuck was moving logic into testable modules (`lib/`) and treating the entrypoint as glue.
- **Queue the expensive calls.** Media work is queued; LLM calls are still synchronous inside the handler. A queue with a per-user budget would decouple latency and cost from user behavior.
- **Pin the moving parts.** The WhatsApp Web version drift and the sound-sticker layout are two examples of protocol-level breakage that no amount of application tests prevents. A startup self-test that verifies the handshake version and the proto patch, and fails loudly (instead of silently degrading), would turn debugging sessions into a status line.
- **Keep the domain layer out of the engine.** Game-specific commands and data are entangled with generic features; a plugin boundary would have made both cleaner.

## 9. Stack

`Node.js 20 (ESM)` · `Baileys 7.3.0` · `Gemini (gemini-transcribe-1 + flash chain)` · `Groq Whisper (fallback)` · `ffmpeg (libwebp, libopus)` · `axios` · `pino` · `PM2` · `GCP Compute Engine (e2-micro)` · `bash` tooling · `ESLint` · `node --test` + GitHub Actions CI

---

*Related: [butler-bot](https://github.com/fassousa/butler-bot) (private) — the implementation. Architecture details in [docs/architecture.md](docs/architecture.md); decisions in [docs/decisions.md](docs/decisions.md).*
