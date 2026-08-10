# Custodian — Design Document (Rev 2)

Asynchronous galaxy assembly for **Twilight Imperium: Fourth Edition**. Handles everything before the first tactical action: gathering players, rolling for speaker, competitive board building, and drafting factions/colors/seats. Not a play-the-game engine — the finished setup is exported for the table (or TTS). One host runs it on their PC; 6–8 players participate asynchronously over days, nudged by email/SMS.

This file is the implementation-facing version of the design. The human-readable rendered version (with diagrams) lives as a Claude artifact: https://claude.ai/code/artifact/bff5ecf3-8626-4cf2-b419-802f9b7ce458

**Trust model:** players are friends acting in good faith. No adversarial security, no impersonation defense. What IS required: durable per-player identity and state (turns, hands, picks) that survives device switches and cleared cookies.

## Non-goals (v1)

- Playing the actual game — no units, no strategy cards, no scoring.
- Accounts, passwords, OAuth, or admin UI beyond the host console.
- Real-time simultaneous play (async game; ~30s polling is plenty).
- Public matchmaking, discovery, rating, moderation. Multiple concurrent games ARE supported.

## Stack

| Layer | Choice | Notes |
|---|---|---|
| Framework | Next.js (App Router) + TypeScript | One process serves UI + API |
| State | SQLite via better-sqlite3 + Drizzle | Single file; transactional; trivially backed up |
| Liveness | SWR polling ~30s + refresh on focus | No SSE/WS in v1 |
| Validation | Zod on every mutation | Rules engine and API share schemas |
| Email | Resend (free: 3,000/mo, 100/day) | Behind `notify()` seam |
| SMS | Twilio Messaging | Behind same seam; best-effort channel (see A2P risk) |
| Rules data | Static JSON: tiles, factions, per-count layouts, Milty constraints | Correctable without code changes |

Do NOT use Twilio for email — Twilio retired the SendGrid free plan (May 2025); email starts ~$20/mo there. Resend covers our volume free. The `notify(player, message)` seam (~20 lines) keeps providers swappable in one file.

## Survival invariants (pinned — every change must preserve these)

1. **INV-1 — Event log is truth.** All game state is a pure projection of the append-only `events` table. Any cached column may be dropped and rebuilt by replay.
2. **INV-2 — The ping is the login.** Every outbound message contains the player's capability link. A player who has lost everything except one old email can always get back in.
3. **INV-3 — Playable with zero assets.** Every tile/faction/icon has a data-rendered fallback (hex + planet names + resource/influence pips + anomaly symbol). Missing art degrades to "less pretty," never "broken."
4. **INV-4 — Notifications are display, not control.** Turn state advances only through player/host actions. Delivery callbacks, bounces, provider outages can never mutate game state.
5. **INV-5 — Every action is idempotent-or-rejected.** Mutations carry `expectedSeq`; stale/duplicate submits get 409 + silent client refresh. Server-side token check is the security boundary (read-only UI is a courtesy).

## Game lifecycle

### Creation (host console)

One form: game name, mode (`rulebook` | `milty`), **player_count** (6–8), options:

- Seat method: `random` | `host` | `draft`, and if draft: timing `before_build` | `after_build` (**default after_build**)
- Faction draft style: `pure` | `draw_n` (with N, default 3; PoK-guarantee toggle)
- Keleres toggle (**default off**)
- Reminder cadence (default 24h)

Creates game in `open` status + a single shareable join link: `https://<host>/join/<slug>`. Host pastes it in the group chat once; everything else is self-serve.

### Status machine

| Status | Meaning | Transitions |
|---|---|---|
| `open` | Join link live; signups < player_count | → `active` automatically at N signups; → `cancelled` by host |
| `active` | Setup phases running | → `ready` when final phase completes |
| `ready` | Everything fixed; permanent read-only record | → `archived` by host |
| `archived` / `cancelled` | Read-only keepsake / dead links | terminal |

The Nth signup closes the join link and starts the game **in the same transaction** (prevents double-fire on simultaneous final signups): Mode A → speaker roll; Mode B → draft-order randomization.

### Finalization

On last phase completion: broadcast final summary; ready page becomes permanent record (rendered galaxy, seats, factions, colors, map string, full game log). Nothing mutable except archiving.

### Concurrency across games

Games are independent rows in one SQLite file. Same email in two games = two unrelated player rows with different tokens. Host dashboard lists games by status.

## Identity & access

- **Signup:** join link → form: name, email (required), phone (optional), channel pref (`email`|`sms`|`both`). Registers player, mints capability token, sends magic link via chosen channels: `https://<host>/g/<slug>/p/<token>`
- **Email = identity** (unique per game). Resubmitting same email = re-send existing link (idempotent; doubles as lost-link recovery). Wrong email = fresh signup; host can remove stray rows while `open`.
- **Link = key.** Bearer token; embedded in every notification. No cookies required (optional localStorage bookmark only speeds return visits). Host can regenerate a player's token (old link dies).
- All durable player state server-side: tile hands, drawn factions, pending choices, turn history.
- Any game link grants read-only view of the table; only your own token enables actions.

## Phase flow

```
                    ┌─ Mode A: Speaker roll → [Seat draft?] → Map building → [Seat draft?] → Faction draft ─┐
Signups (fill to N) ┤                          (before_build)                 (after_build, default)         ├→ Ready
                    └─ Mode B: Generate slices → Snake draft ×3 → Auto-build map ───────────────────────────┘
```

- Exactly one player (or host) holds the action within a phase (except simultaneous draw-N picks).
- Mode B has no speaker roll: seat 1 is drafted and carries the speaker token; draft order is randomized automatically at lobby-fill.
- Speaker-first ordering matches the official rules (LRR Complete Setup step 1 determines speaker before board creation).

## Mode A — rulebook board building

Rules verified **verbatim** against the FFG Living Rules Reference v1.1, Complete Setup step 6
(https://images-cdn.fantasyflightgames.com/filer_public/3a/fc/3afce41b-b757-4dc8-b005-3a5efffd0fad/ti4_living_rules_reference_v1_1.pdf).

### Tile deal

Split system tiles by backing (blue = planet systems; red = anomalies/empty), shuffle each pile facedown, deal as private hands:

| Players | Blue each | Red each | Galaxy | Extras | Source |
|---|---|---|---|---|---|
| 6 | 3 | 2 | 3 rings | — | LRR **(verified)** |
| 7 | 4 | 2 | 4 rings + hyperlanes | Speaker places 2 fixed tiles adjacent to Mecatol per setup diagram | PoK rulebook — **community transcription, MUST verify against physical rulebook before freezing layout JSON** |
| 8 | 4 | 2 | 4 rings + hyperlanes | Hyperlane config per setup diagram | Same verification flag |

Per-count layouts (hex positions, home positions, hyperlanes, speaker-placed extras) are **static JSON config** — cheap to correct.

### Placement procedure (LRR, exact)

1. Home positions are fixed (green-backed) at their per-count board positions before tile placement; players attach home systems at the end.
2. Starting with the **speaker**, proceeding clockwise, each player places one tile faceup in the first ring. After the last player places their first tile, they immediately place a **second**; order then reverses (counterclockwise) until it reaches the speaker, who places two; reverses again — **serpentine** until all dealt tiles are placed. (The two ends of each pass place twice back-to-back = one async turn.)
3. **Ring fill:** each ring must be complete before any tile goes in the next ring.
4. **Anomaly spacing:** anomaly systems cannot be adjacent to each other — unless no other option.
5. **Wormhole spacing:** systems with the same wormhole type cannot be adjacent — unless no other option.

Legality of the escape clauses is **computed, not judged**: placing tile `t` at hex `h` is legal iff it violates no constraint, OR every open hex in the current ring violates a constraint for `t`. Server enforces; UI highlights legal hexes.

### Turn order without seats

"Clockwise" requires seats. If seats exist (method random/host, or draft with `before_build`): literal clockwise-from-speaker seat order. If seat draft is deferred (`after_build`, default): order = speaker first, then **descending roll results** from the speaker roll. Same serpentine either way.

### Turn UX

Ping → link opens table view → hand below map (facedown to others) → pick tile, legal hexes highlight → drop, confirm → server records event, advances serpentine pointer, pings next player. Under a minute on a phone.

## Mode B — Milty draft

- Slices: player count (host may add +1–2). Each slice = 3 blue + 2 red tiles.
- Slice shape relative to home (axial coords, home at (0,3), Mecatol at (0,0)): Left (−1,3), Front-Left (−1,2), Front (0,2), Right (1,2), Front-Front (0,1). Composition: 1× ring-1, 2× ring-2, 2× ring-3 tiles.
- Generation constraints: **port miltydraft.com's numbers wholesale** (optimal resource/influence bands per slice, ≤1 Alpha and ≤1 Beta wormhole per slice, legendaries spread). https://milty.shenanigans.be/
- Faction pool: player count + host-configured extras from base + PoK (+ Keleres if toggled).
- Host can reroll slices before opening the draft.
- **Snake draft, 3 rounds:** randomized order; round 1 forward, round 2 reversed, round 3 forward. Each pick = one of {faction, slice, seat}; each player ends with one of each. Seat 1 carries the speaker token.
- On close: auto-assemble galaxy (each slice rotated into its seat's wedge, Mecatol center, hyperlanes per player count) → `ready`. No separate speaker roll or faction phase.

## Speaker roll & faction drafting (Mode A)

### Speaker roll

- Automatic at lobby-fill, same transaction as the Nth signup.
- Each player: d10 result, ties rerolled. High roll = speaker. Full descending ordering retained as pre-seat turn order.
- RNG seed stored in the roll event (auditable).
- **One combined announcement** to everyone: results + what's next. The active player's copy carries their call-to-action inline. NO separate your-turn ping following a broadcast — see notification coalescing.

### Faction draft styles

| | Pure draft | Draw N, pick 1 |
|---|---|---|
| Procedure | Speaker picks any faction **and color**; then clockwise (seat order), each picks from remainder | All players dealt private hand of N random factions simultaneously, pick 1; colors afterward in speaker order |
| Turns | Sequential, speaker first | Parallel; phase completes when all picked |
| Options | Pool: base / +PoK / +Keleres (default off) | N (default 3), PoK guarantee toggle, same pool toggles |

**PoK guarantee ("draw N with guarantee"):** deal each hand 1 faction from the shuffled expansion subset first, then N−1 from the remaining combined pool. Feasibility (UI enforces, greys out invalid combos with the reason):

- Seeds: `players ≤ expansion_subset_size`. PoK = 7 factions → 8-player games need Keleres on (Codex III faction, requires PoK; counts as 8th seed) or guarantee off.
- Totals: `players × N ≤ pool_size` (24 base+PoK; 25 with Keleres). 8 players cap N at 3; 6 players allow N ≤ 4.

## Seats, colors, log, export

### Seats (Mode A)

| Method | How | When |
|---|---|---|
| `random` | Shuffled at speaker-roll time, announced with it | — |
| `host` | Host drag-assigns on seat wheel | Any time before the phase that needs them |
| `draft` | Players pick open seats one at a time, speaker first then descending roll order | Config: `before_build` or `after_build` (default) |

Seats map players → home positions and define clockwise order for faction draft and color picks. Mode B: seats drafted in the snake.

### Colors

8 plastic colors. Picked during faction draft (pure) or in speaker order after (draw-N). Sequential server-side — collisions impossible.

### Game log

Human-readable timeline projected from the event log: placements ("Dana placed Nebula (42) at ring 2, pos 5"), rolls with seeds, draft picks (hidden info redacted until public). Drawer on table view while running; permanent on ready page. One-click export as plain text / Markdown.

### Export

Ready page + standard **map string** (space-separated tile IDs, ring-spiral order — compatible with KeeganW map generator and TTS importers). "Copy setup summary" → text block: map string, speaker, player → seat/faction/color, log link.

## Notifications

Channels per player pref (`email`/`sms`/`both`). Every message contains the player's magic link + one-line summary.

| Trigger | Recipients | Message |
|---|---|---|
| Signup accepted | New player | "You're in — this link is your seat, bookmark it. [link]" |
| Lobby fills → roll | All (one combined msg) | Roll results + who's up; active player's copy has CTA inline |
| Turn becomes yours | Active player | "Your turn to place (2 tiles) — [link]" |
| Reminder (default 24h, host-tunable) | Active player | "Still your turn — [link]" |
| Phase completes | All | "Map complete — faction draft next. [link]" |
| Game ready | All | Final summary + read-only link + log |

**Coalescing rule (enforced in the notifier, not by trigger authors):** per state transition, each recipient gets AT MOST one message. Broadcast + turn-start for the same person = one merged message, never two pings back-to-back.

**Risk — US A2P 10DLC:** SMS registration takes days–weeks, monthly fees. Email is the REQUIRED channel; SMS is best-effort and attaches later without schema changes. Try toll-free verification first. Never block launch on SMS.

## UI

### Direction

Near-black void, star-dust texture, real tile art on the hex grid, thin gold rail for phase/turn status. Minimal chrome — the map is the interface; panels slide over it. Trajan-style small-caps display for phase titles, clean sans for function. Phones first-class: pinch-zoom map, bottom-sheet action panel.

### Turn-order rail (required)

Always visible on the table view: all players in the current phase's order — speaker (crowned) first, then descending roll order, or seat order once seats exist — active player highlighted with elapsed wait ("Dana · 26h"), finished turns dimmed. Serpentine phases show a direction arrow that flips at reversals. Simultaneous phases (draw-N) show who has/hasn't acted instead of an order. Nobody should ever ask "who are we waiting on, when am I up?"

### Spectating / off-turn

Visiting off-turn is always allowed, always read-only: live board, phase, rail visible; action controls rendered disabled with the reason ("Waiting on Dana to place"). Server validates every action against the active player's token regardless (INV-5) — the disabled UI is courtesy, not security.

### Screens

| Screen | Who | Job |
|---|---|---|
| Host console | Host | Create game, copy join link, watch signups, remove strays, resend links, nudge / act-for / undo |
| Join / signup | New player | Name, email, phone, channel → sends magic link |
| Lobby | All | Signup progress ("4 of 6 seated"), seat wheel (Mode A), options recap |
| Table | All | Map, phase status, turn-order rail, history drawer; read-only off-turn |
| Turn panel | Active player | Hand + legal placements, or draft choices; single confirm |
| Ready / export | All | Final galaxy, seats, factions, colors, map string, log, copy-summary |

### Assets

Tile scans / faction icons vendored (not hotlinked) from https://github.com/KeeganW/ti4 — keyed by official tile number, same IDs as map strings. Private, non-commercial, invite-only use. INV-3: full data-rendered fallback must exist for everything.

## Architecture & data model

One Next.js app + one SQLite file on the host PC, reached publicly via Tailscale Funnel. No queues, no Redis. The job is un-breakable and restorable, not scalable. Funnel is required rather than Tailscale Serve because players should not need to join the host's tailnet.

```
players (phones/laptops)
   │ HTTPS
   ▼
Tailscale Funnel (public HTTPS relay; hides home IP)
   ▼
Next.js app ── appends events ──> SQLite (events.db, nightly backup)
   │
   └─> notifier loop ──> Resend (email) / Twilio (SMS)
            └── messages carry the magic link back to players
```

### Tables

| Table | Key columns | Notes |
|---|---|---|
| `games` | id, slug, name, mode, status, player_count, options(json), phase, active_player, event_seq | status per lifecycle; phase/active derived from events, cached |
| `players` | id, game_id, name, email, phone, channel_pref, token, seat, faction, color | email = identity (unique per game); token = capability secret |
| `events` | id, game_id, seq, actor, type, payload(json), created_at | Append-only. Source of truth (INV-1) |
| `hands` | player_id, kind(`tiles`\|`factions`), contents(json) | Private; only revealed slices sent to other clients |
| `notifications` | id, player_id, trigger, channel, status, sent_at | Delivery log for host console |

### Mutations & concurrency

Every mutation: `POST /api/g/:game/act` with `{token, expectedSeq, action}`. Server transaction: verify token owns current turn AND `expectedSeq == games.event_seq` → append event → bump counter. Stale/duplicate → 409, client silently refreshes. **Undo:** host rewinds last k events via a compensating event (never a delete).

## Failure modes

| Failure | Effect | Handling |
|---|---|---|
| Email mistyped at signup | Link never arrives | Signup page: "sent to x@y — didn't get it?" + resubmit (same email re-sends same link); wrong email = fresh signup; host removes strays while `open` |
| Ping undelivered (spam, dead number) | Turn stalls silently | Rail shows "waiting on Dana — 26h"; 24h auto-reminder; host resend-via-other-channel + copy-link buttons |
| Player goes dark mid-draft | Game blocks | Host: nudge, act-for-player (event-log attribution), or randomize their pick |
| Two devices submit same turn | Double action | Impossible past seq check (INV-5) |
| Host PC reboots / Funnel drops | Site briefly down | Fine (async). Tailscale + app run as system services; Funnel is configured in background mode; state is on disk per event |
| SQLite corrupted / disk dies | Total loss w/o backup | Nightly `VACUUM INTO` snapshot shipped off-box (Litestream or cron+rclone); worst case < 1 day of a weeks-long process |
| Twilio A2P lags | No SMS at launch | Email is required channel; SMS attaches later |
| Link leaked/lost | Wrong person could act | Host regenerates token (one click, old link dead) |
| Rules bug mid-build (e.g. 7p layout wrong) | Board partially invalid | Fix static JSON, host rewinds to divergence, replay resumes. 7/8p data MUST be verified before first real 7/8p game |

## Deployment & ops

- Host PC: `next start` under systemd, Node 22, localhost only.
- Ingress: Tailscale Funnel forwarding the stable public `https://<machine>.<tailnet>.ts.net` hostname to the localhost-only Next.js port (no inbound ports; home IP hidden). Tailscale Serve is not sufficient because it is tailnet-only. Funnel does not support a custom domain, so the generated `ts.net` hostname is the canonical origin in v1.
- Secrets: `.env` (Resend/Twilio keys), never committed.
- Backups: nightly SQLite snapshot to cloud storage.
- **Soak test before inviting the group:** one full 6-player game solo across 6 browser profiles with REAL email/SMS deliveries — spam filtering and carrier link-rewriting can't be validated by mocks.

## Build order (each line shippable)

1. Core: games, signup page + magic links, event log, lobby with auto-start at N — email delivery included (signup depends on it).
2. Mode A (6p): auto speaker roll, board building, both faction drafts, seats, export + readable log. **First real game possible here.**
3. Turn pings + reminders + coalescing.
4. 7p/8p layouts (after physical-rulebook verification) + Mode B Milty draft.
5. SMS, host undo console, polish, tile art everywhere.

## Open questions

- Lobby-full behavior for late clickers: friendly "table's full" page with host contact, or waitlist in case of pre-roll drops?
- Reminders: flat 24h, or per-player snooze ("traveling until Sunday")?

## Sources

- TI4 Living Rules Reference v1.1 (board-creation rules verified verbatim): https://images-cdn.fantasyflightgames.com/filer_public/3a/fc/3afce41b-b757-4dc8-b005-3a5efffd0fad/ti4_living_rules_reference_v1_1.pdf
- Community rules transcription (7/8p counts — pending physical verification): https://ti4rules.github.io/board/
- Milty draft: https://milty.shenanigans.be/ and https://tidraft.com/
- Assets + map strings: https://github.com/KeeganW/ti4
- Twilio SendGrid free-plan retirement: https://www.twilio.com/en-us/changelog/changes-coming-to-sendgrid-s-free-plans
- Resend free tier: https://resend.com/blog/new-free-tier

## Appendix — revision history

- **Rev 2 (2026-08-10):** self-serve signup via shared join link, email as per-game identity; speaker roll moved before seating/build, automatic at lobby-fill, single combined announcement; seat-draft timing configurable (default after build); lifecycle section added; readable/exportable log promoted to feature; Keleres default off; Milty adopts miltydraft.com constraints; email stays Resend (Twilio retired SendGrid free plan May 2025); turn-order rail + explicit read-only spectating added.
- **Rev 1 (2026-08-10):** initial design; host-entered contacts; speaker roll after board building behind official/house toggle (removed in rev 2).

Twilight Imperium is © Fantasy Flight Games. Custodian is a private, non-commercial table aid.
