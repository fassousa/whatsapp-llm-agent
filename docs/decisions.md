# Decisions

Short ADRs for the choices that shaped the project. Each one lists the alternative I rejected and what it cost me.

---

## ADR-001 — Baileys over the official Cloud API

**Context.** The bot serves a community on a personal number, answering free-form commands in groups.

**Decision.** Use Baileys (unofficial, multi-device).

**Why.** The Cloud API requires a business number, template messages and per-conversation pricing — it cannot answer arbitrary commands in an existing community group. Baileys gives full protocol access at zero marginal cost.

**Consequences.** No delivery guarantees, no SLA, session can be invalidated at any time, and the account is exposed to platform policy. This is the root cause of most of the reliability work (probe, watchdog, reconnect state machine, version discovery, backups) — the architecture is, in large part, a compensation for this decision.

---

## ADR-002 — JSON state instead of a database

**Context.** Counters, caches and quotas need to survive restarts. The workload fits comfortably in memory.

**Decision.** JSON files with atomic writes; no database.

**Why.** One process, one VM, no operational budget. Adding Postgres would have doubled the infrastructure for state that is measured in kilobytes.

**Consequences.** No concurrent writers, no transactions, no queries. Moving to multi-process or multi-tenant means migrating state first. I would start with SQLite next time — same operational simplicity, real transactions.

---

## ADR-003 — Model fallback chain instead of a single model

**Context.** Audio transcription, image description and summarization, on a free-tier key.

**Decision.** Call models from an ordered chain, falling through on quota/availability errors, and surface the error in plain Portuguese when all fail.

**Why.** Free-tier quota is exhausted unpredictably; a hardcoded model turns a transient quota error into a broken feature. The fallback chain is ~20 lines and removed a whole class of failures.

**Consequences.** Slight behavioral variance between models; latency depends on which model answers. The chain was later specialized (see ADR-009) because a generic flash model is neither the cheapest nor the most available option for transcription.

---

## ADR-004 — PM2 + custom watchdog instead of an orchestrator

**Context.** The process must stay alive without human attention.

**Decision.** PM2 for process supervision plus a separate watchdog that checks an application-level heartbeat.

**Why.** PM2 restarts a *dead process*; it does not notice a *live process with a dead socket*. The heartbeat adds the only check that actually matters. Kubernetes would solve it, at a cost of infrastructure the project cannot justify.

**Consequences.** Two supervision mechanisms to reason about. The watchdog must be careful to distinguish "crashed" from "intentionally stopped", or it fights the operator. It also has to respect `.precisa_parear` (ADR-007).

---

## ADR-005 — Configuration as environment, not code

**Context.** The first version had owner numbers, guest IDs and group IDs hardcoded.

**Decision.** Move every deployment-specific value to `.env`, validated at startup (fail fast when `BOT_OWNERS` is empty).

**Why.** Three reasons, in order of importance: (1) hardcoded personal data makes the repository unpublishable; (2) config changes required a code edit and a full deploy; (3) nobody could audit who had access without reading the source.

**Consequences.** A bad `.env` is now a startup failure instead of a silent misconfiguration — which is the desired behavior for an authorization-critical setting. It also made this case study possible.

---

## ADR-006 — Prefix commands instead of natural language

**Context.** The bot lives in busy group chats where people talk constantly.

**Decision.** Every command requires the `!` prefix; natural-language triggers are not accepted for anything that writes or spends money.

**Why.** A bot that reacts to any message becomes noise, and an LLM-routed bot in a group chat is an unbounded cost and prompt-injection surface.

**Consequences.** Slightly worse UX for new users (mitigated by `!ajuda`). In exchange, the bot never speaks unless spoken to — the single most important property for staying welcome in a community.

---

## ADR-007 — Compact auth store with atomic writes, quarantine and backups

**Context.** The session is the most expensive asset: losing it means asking a human to scan a QR code. It was being corrupted in production.

**Decision.** Replace the multi-file auth state with a compact store (one file per key type) written via unique temp file + per-type write queue, quarantine corrupt files with a timestamp, import legacy per-key files exactly once, and keep a daily backup with 7-day retention. On repeated `401`, archive the session and require re-pairing; after N reconnect failures, write `.precisa_parear` and stop (the watchdog respects it).

**Why.** A shared temp file (`arquivo.tmp`) let two writes race: one renamed a half-written file, the other failed with `ENOENT`. Result: `keys-sender-key.json` truncated at 4.7 MB, hundreds of `Bad MAC` per hour, bot "connected but deaf". A legacy import that ran on every boot kept reintroducing stale pre-keys. Each of those was invisible until it had already cost a re-pairing.

**Consequences.** More code and more state to understand (backup, quarantine, marker, cap). The upside: a corrupt file is now preserved and logged instead of silently discarded, and a block no longer turns into 40+ handshakes that make the block worse.

---

## ADR-008 — Live WhatsApp Web version discovery

**Context.** A Friday evening outage: every reconnect failed with `405` in under a second, even with a brand-new empty session — so it was not the account, it was the client.

**Decision.** On every start, query both Baileys helpers (`fetchLatestWaWebVersion()` — live — and `fetchLatestBaileysVersion()` — a static file), take the highest version, and keep a known-good list and an env override as fallbacks. Apply the same resolver to the pairing scripts.

**Why.** The two helpers diverge: the live one returned `2.3000.1056670190`, the static one returned `2.3000.1043857760` — which WhatsApp had just started rejecting. Trusting the static helper (the default) turns a server-side bump into a total outage.

**Consequences.** One extra boot-time network call and a list that still needs updating eventually (the env override is the escape hatch). Testing with a fresh session and with newer candidate versions is what proved the diagnosis — worth keeping as a runbook step.

---

## ADR-009 — Dedicated transcription model + Groq fallback + duration routing

**Context.** Transcription used a generic flash model chain; it returned `503 high demand` often, and the model had no special ASR quality.

**Decision.** Try dedicated ASR models first (`gemini-transcribe-1`, then `gemini-3.5-transcribe`), fall back to the flash chain and then to **Groq Whisper** (free tier, ~30 req/min). Route by duration: short audio (< 10 s) goes to Gemini; long audio goes to Groq. Account tokens (Gemini) and seconds (Groq) in `!consumo`.

**Why.** Purpose-built ASR is more accurate and had its own quota bucket; the generic flash model was literally returning 503 during testing. And Groq bills a **10 s minimum per call**, so sending a 3 s voice note to Groq wastes 3.3× of its quota — the routing rule came from reading the price tables.

**Consequences.** Two providers to monitor and a routing rule to maintain. Fallbacks make the failure surface explicit instead of a silent "transcription failed". A hard daily budget cap is still missing.

---

## ADR-010 — Runtime protobuf patch for sound stickers

**Context.** WhatsApp shipped sound stickers in beta. The layout needs `StickerMessage.audioMessage` (field 26) and `Message.audioStickerMessage` (field 134), which do not exist in Baileys 7.3.0 either (the project was on 7.0.0-rc14 when this was written).

**Decision.** Patch the generated protobuf encoder at runtime (idempotent) to append both fields and send via `relayMessage`, with Ogg Opus audio produced by ffmpeg.

**Why.** Forking the library or switching to a third-party fork would put the whole bot at risk for an experimental feature. The message is E2E-encrypted, so the server cannot reject the layout. Recipients on older clients still see a normal sticker without audio.

**Consequences.** Depends on an internal API of a beta feature; a WhatsApp change can break it (and an old client silently drops the sound). Mitigated by the command being flagged and isolated in one module.

---

## ADR-011 — Single-SSH tar deploy with conditional restart and hash gate

**Context.** Deploys took 1–2 minutes (~17 gcloud calls) and restarted the bot every time — each restart is a new WhatsApp handshake.

**Decision.** Package everything into one tar, stream it over a single `gcloud compute ssh` call (`tar xzf -`), verify the extracted `bot.js` hash, and restart only when the content hash changed.

**Why.** Speed (now 7–12 s) and, more importantly, not restarting the session unnecessarily. The hash gate exists because a tar over stdin once truncated mid-stream; refusing to restart on mismatch turns a possible half-deploy into a safe failure.

**Consequences.** A slightly more clever deploy script to maintain, and a one-time verification cost. The previous version stays in the repo as `deploy-v1.sh.bak`.

---

## ADR-012 — Download access as an enum; TikTok via page JSON and page cookies

**Context.** The download commands (`!dl`, `!download`, `!baixar`, `!video`) were opened group by group, and each new group or restriction meant a code change. The owner also wanted to download from TikTok, which had no supported extractor in the stack.

**Decision.** Replace ad-hoc releases with `DOWNLOAD_MODE` (`off` / `owner` / `groups` / `all`, default `groups`) plus a download-only group allowlist (`DOWNLOAD_GROUPS`). Implement TikTok extraction in `lib/tiktokMedia.js`: follow the link, parse the video page's embedded JSON, extract `playAddr`/`bitrateInfo`, capture the page's own cookies and replay them with `Referer`/browser UA to download; fall back to a smaller bitrate variant when the primary exceeds the 15 MB limit. Photo posts and blocked/removed videos return explicit messages. The same resolver is wired into `!fig` and `!som`, so a TikTok link can become a sticker or a sticker with sound. The existing external-download helper accepts extra headers so TikTok reuses the same size guard and queue.

**Why.** Access control is configuration, not code: `off` removes the commands from the parser, `owner` restricts to the owner anywhere, `groups` keeps the old behaviour, `all` opens every group while DMs remain owner-only. TikTok needed no new dependency or subprocess: the page fetch and cookie replay were enough, and the CDN rejects the media URL without the page's cookies. Adding `yt-dlp` would have brought a second runtime and a binary to patch on a 1 GB VM.

**Consequences.** TikTok depends on the page shape and public availability; when TikTok changes the page, the fixture-tested parser is the one place to fix. `all` increases the groups the socket filter receives, so the filter is explicitly loosened only in `owner`/`all` modes. Keeping the code in a module means the link handlers (`!dl`, `!fig`, `!som`) only choose a resolver and keep the same limits, queue and reactions.

---

## ADR-013 — Stay on the Baileys stable line; upgrade to 7.3.0 and delete deprecated APIs

**Context.** The bot was on `7.0.0-rc14` (July 2026) while Baileys shipped stable 7.0.0 through 7.3.0 in December 2026, including critical libsignal security fixes (7.0.2), deprecations (`useMultiFileAuthState`, `keys.transaction`, unkeyed mutexes) and the native `CB:status` ACK listener that the bot had been faking in `lib/statusAck.js`.

**Decision.** Move to `7.3.0` (lockfile-pinned), remove `printQRInTerminal`, move helper scripts to the compact auth store, and delete the `CB:status` workaround. Keep the compact custom auth store; it accepts `message-secret` (new in 7.2) without schema changes, and a test covers it. Keep the opt-in `AUTH_STORE=multi` rollback that still uses the deprecated helper; it is not the default. No new feature (voice calls, buttons, SQLite auth) was adopted as part of the upgrade.

**Why.** Staying on an eight-month-old release candidate meant missing security fixes and protocol fixes (resend handling, LID session mapping, message secrets) while carrying a workaround that the library now owns. The public API was preserved across 7.x; the upgrade was mostly dependency validation and deleting obsolete code.

**Consequences.** The reconnect policy was re-checked against 7.2's stream error mapping (401/403/411 remain terminal; a missing code now maps to transient 408). The stable line moves quickly (daily releases), so the lockfile pins the tested version and upgrades are deliberate. `useSqliteAuthState` is now the library's recommended store; migrating is possible later (migration helpers exist), but the compact store carries the atomic-write/quarantine/backup guarantees earned in production.

---

## What I would change if I rebuilt it

1. **SQLite instead of JSON** — same footprint, real consistency.
2. **A queue for model calls** — media is queued; LLM calls are still synchronous in the handler.
3. **Tests on the authorization matrix** — the highest-risk code currently has the least coverage.
4. **A plugin boundary for domain commands** — the game layer should be a module, not a section of `bot.js`.
5. **Lint and move logic out of the entrypoint from day one** — three runtime "X is not defined" failures in one week came from a 2,000-line file that neither `node --check` nor the tests could reach. ESLint `no-undef` + testable modules (`lib/`) is now the rule.
6. **A startup self-test** that verifies the handshake version and the proto patch and fails loudly — turns protocol drift from a debugging session into a status line.
