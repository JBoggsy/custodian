# Custodian Implementation Plan

Status: draft for implementation review  
Design basis: `DESIGN.md`, revision 2 (2026-08-10)

## 1. Design review and decisions required before implementation

The product flow is sound: the scope is appropriately narrow, asynchronous polling fits the game, capability links fit a trusted friend group, and SQLite plus a single Next.js process is proportional to the expected load. The phase split also gives a useful first release boundary: a complete six-player rulebook game can ship before seven/eight-player and Milty support.

Several details need to be made explicit before schema and reducers are frozen:

1. **Narrow INV-1.** Events are the truth for game-domain state (lifecycle, phases, rolls, assignments, deals, placements, picks, and host interventions). Secrets and delivery data are not replayable game state: player email/phone, capability-token hashes, notification attempts, provider IDs, and host credentials remain authoritative records outside the event stream. Player display name may be captured in `PlayerJoined` while contact details remain private relational data.
2. **Hash capability tokens.** Put the random token only in the URL delivered to the player; store `SHA-256(token)` with a token version, created time, and revoked time. Never log raw tokens, include them in analytics, or put them in event payloads. Set `Referrer-Policy: no-referrer`, avoid third-party assets/scripts on capability pages, redact token path segments from request logs, and provide a token-regeneration event plus credential update.
3. **Define host authentication.** Use a separate high-entropy host capability URL stored as a hash, with an optional secure HttpOnly convenience cookie after first use. Host actions must never be authorized by a player token. There is no password/account UI in v1.
4. **Use a transactional outbox.** A game mutation appends domain events and notification intents in one SQLite transaction. A separate in-process worker claims intents, sends them, and records attempts. This prevents a committed turn from losing its ping after a crash and prevents provider failures from rolling back gameplay.
5. **Make event schemas versioned and reducers deterministic.** Every event has a versioned Zod payload. Random operations store the algorithm identifier, seed, and complete result; replay consumes the result rather than rerolling. Time-dependent output uses event timestamps supplied to the reducer.
6. **Specify undo precisely.** `GameRewound { throughSeq, reason }` is an append-only control event. Projection replay ignores domain events after `throughSeq` and before the rewind event, then continues with later events. A rewind invalidates pending notification intents and creates a new state-change notification. Only the host can rewind; ready games require reopening via an explicit host event before a rewind.
7. **Separate public and private projections.** The server builds a viewer-specific DTO from the projection and authenticated role. Never serialize all hands and hide them in client code. Event-log rendering follows the same visibility rules until hidden information becomes public.
8. **Resolve signup removal.** Removing a stray player while open is a `PlayerRemoved` domain event and revokes their credential. The same email may join again afterward. Once the lobby fills, membership changes require an explicit host replacement/reopen workflow; defer that workflow unless needed for the first game.
9. **Clarify seat prerequisites.** `host` seating must be complete before any phase that requires clockwise order. If incomplete at lobby fill, the game enters `awaiting_host_seats` rather than starting speaker-dependent placement. Random seating can be generated atomically at fill. Deferred draft seating uses roll order for board construction as designed.
10. **Do not freeze unverified rules data.** Six-player rulebook mode is the only initial rules target. Seven/eight-player layouts and Milty constraints stay feature-flagged until their source data is verified and fixture-tested.

## 2. Recommended v1 scope

The first deployable release should support one or more concurrent six-player Mode A games with:

- host capability console, game creation, cancellation, and open-lobby player removal;
- self-service signup and recovery by email;
- automatic speaker roll;
- random seating, host seating, or seat drafting before/after build;
- six-player tile deal and legal serpentine map construction;
- pure and draw-N faction drafts, color selection, final projection, log, and map-string export;
- durable email notifications, reminders, coalescing, and manual resend;
- host act-for-player and rewind;
- data-rendered tiles first, with scanned assets added only after the complete flow works;
- automated tests, backup/restore drill, Tailscale Funnel, and a six-profile soak test.

Defer SMS, seven/eight-player layouts, Milty mode, art polish, and player replacement after game start. Keep provider and rules interfaces ready for those additions.

## 3. Target architecture

Use a modular monolith. Next.js handles pages and route handlers, but domain logic has no imports from React, Next.js, Drizzle, email providers, or the system clock.

Suggested source layout:

```text
src/
  app/                    # routes, server-rendered shells, route handlers
  components/             # map, rail, sheets, forms, log
  domain/
    commands/             # validate command against projected state
    events/               # discriminated event schemas and versions
    reducers/             # pure replay/projection functions
    rules/                # placement, serpentine, drafts, exports
    views/                # public/player/host DTO construction
  infrastructure/
    db/                   # Drizzle schema, migrations, transactions
    auth/                 # token mint/hash/verify and log redaction
    notifications/        # outbox planner, renderers, providers, worker
    rng/                   # seed creation and deterministic algorithms
    jobs/                  # reminder scan, backup health
  data/                   # versioned and validated static TI4 JSON
tests/
  unit/ integration/ contract/ e2e/ fixtures/
```

### Command path

1. Route handler parses `{ credential, expectedSeq, commandId, action }` with Zod. Prefer the credential in an HttpOnly cookie after capability-link exchange; accept a URL token only for the initial exchange.
2. Begin `BEGIN IMMEDIATE` transaction, load game events/projection and credential owner, and compare `expectedSeq`.
3. Domain command handler validates authorization, phase, turn, and rules, returning one or more events or a typed rejection.
4. Insert events with contiguous per-game sequence numbers, rebuild/update projections, and plan deduplicated outbox rows keyed by `(transitionSeq, recipientId, channel)`.
5. Commit, return a viewer-specific state DTO and new sequence. A stale sequence returns `409 { code: "STALE_STATE", currentSeq }`; SWR refreshes without showing a scary error.

SQLite settings: WAL mode, foreign keys on, a busy timeout, synchronous `NORMAL` (or `FULL` if testing shows acceptable latency), and one write transaction at a time. Run migrations and a replay check at startup before accepting traffic.

### Tables

- `games`: identity/config plus cached projection fields and current event sequence.
- `players`: membership identity and display name; unique active normalized email per game.
- `player_contacts`: email, E.164 phone, preferences, consent timestamps.
- `credentials`: role, owner, token hash, version, creation/revocation/use timestamps.
- `events`: game, sequence, event type, event version, actor role/id, payload, timestamp, command ID; unique `(game_id, seq)` and `(game_id, command_id)`.
- `player_private_state`: derived tile/faction hands for efficient private reads; disposable and replayable.
- `notification_outbox`: transition, recipient, template data, status, next attempt, lease, dedupe key.
- `notification_attempts`: provider, provider ID, outcome, sanitized error, timestamp.
- `projection_checkpoints` (optional after profiling): event sequence plus versioned projection JSON; always rebuildable.

Drizzle migrations are committed. Include a development-only command that drops projections, replays every game, and byte-compares normalized results.

## 4. Domain model and phase engine

Represent the active setup as a discriminated union rather than nullable fields:

```text
open
awaiting_host_seats
speaker_roll_complete
seat_draft
map_build
faction_pure
faction_draw_pick
color_pick
ready
cancelled / archived
```

Each phase exposes `legalActions(state, viewer)` and `handle(command, state)`. A transition coordinator decides the next phase and emits all transition events in one command transaction. This makes the lobby-fill atomicity and notification coalescing testable.

Initial event catalog:

- lifecycle: `GameCreated`, `PlayerJoined`, `PlayerLinkReissued`, `PlayerRemoved`, `LobbyFilled`, `GameCancelled`, `GameReady`, `GameArchived`, `GameRewound`;
- randomness: `SpeakerRolled`, `SeatsRandomized`, `TileHandsDealt`, `FactionHandsDealt`;
- seating: `HostSeatsAssigned`, `SeatPicked`;
- map: `MapBuildStarted`, `TilesPlaced` (one or two placements for an endpoint turn), `MapBuildCompleted`;
- drafts: `FactionPicked`, `FactionChoiceSubmitted`, `ColorPicked`, `FactionDraftCompleted`;
- host: `HostActedForPlayer`, or actor metadata on the normal event with `onBehalfOf` (choose one representation and fixture-test log output).

Keep a single event for an atomic user action. A serpentine endpoint player placing two tiles submits both placements together; legality is evaluated sequentially within the command and no notification is emitted between them.

### Rules data contracts

Define Zod schemas for tiles, factions, colors, layouts, and draft constraints. Validate every JSON file at build/startup. Include source citation, rules edition, verification status, and data version in each rules bundle. Reject startup if an enabled mode references unverified or invalid data.

For six-player placement, fixture tests must cover ring order, endpoint double placement, each serpentine reversal, anomaly/wormhole restrictions, the “no other legal hex” escape, exhaustion of every hand, and final map-string spiral order.

## 5. Delivery milestones

### Milestone 0 — Repository and quality gates

- Scaffold Next.js App Router with strict TypeScript, package scripts, lint/format, Vitest, Playwright, and environment validation.
- Add CI for typecheck, lint, unit/integration tests, production build, and migration/replay smoke test.
- Establish accessible design tokens, responsive shells, error boundaries, structured redacted logging, and a health endpoint.
- Add checked-in `.env.example`; keep all runtime secrets out of source.

**Exit:** clean clone installs and passes CI; production server starts against a migrated empty database.

### Milestone 1 — Event core, credentials, and host game creation

- Implement schema/migrations, event envelopes, pure replay, command transaction service, expected-sequence conflict handling, and command idempotency.
- Implement host bootstrap secret, host capability exchange, cookie session convenience, token rotation, and sanitized logs.
- Build game creation and host dashboard grouped by status.
- Add replay determinism and concurrent-command integration tests.

**Exit:** two simultaneous commands cannot create duplicate sequence numbers; cached projections can be deleted and rebuilt.

### Milestone 2 — Lobby, signup, and durable email

- Build join, signup, lobby, same-email link recovery, player removal, full-table response, and atomic Nth-player transition.
- Normalize email for uniqueness while preserving the entered display form. Mint 256-bit player credentials and store only hashes.
- Implement notification intents, transition-level coalescing, Resend adapter, console/test adapter, retry with capped exponential backoff, and host-visible failure status.
- Treat provider acceptance as delivery attempt success, not guaranteed inbox delivery.

**Exit:** six browser profiles join; the sixth signup closes the lobby exactly once; every player can recover from an old email link; a simulated crash between commit and send still results in one eventual email.

### Milestone 3 — Speaker, seats, and phase rail

- Add auditable seeded speaker roll with deterministic tie rerolls and descending order.
- Implement random, host, and draft seats with timing prerequisites.
- Build persistent phase/turn rail for sequential and simultaneous states, elapsed-wait display derived from transition timestamp, off-turn disabled states, and host act-for.
- Test every seat-method/timing branch before map building begins.

**Exit:** each supported configuration reaches map build with an unambiguous order and correct active player.

### Milestone 4 — Six-player map building

- Add verified six-player tile/layout data and deal generation.
- Implement axial coordinates, ring selection, adjacency, placement constraints/escape clauses, serpentine endpoint actions, and server-generated legal targets.
- Build responsive SVG/CSS hex map, fallback tile renderer, private hand sheet, select/place/confirm flow, zoom/pan, and accessible non-drag controls.
- Add property tests for deal conservation and legal-action progress plus fixture tests for full builds.

**Exit:** a full six-player map can be built on desktop and phone; private hands never appear in another viewer's API response.

### Milestone 5 — Factions, colors, completion, and export

- Implement pure sequential faction/color draft.
- Implement simultaneous draw-N, PoK guarantee validation, private deals, completion barrier, and sequential colors.
- Project a ready game, publicize appropriate hidden history, generate canonical map string and Markdown/plain-text summaries, and add copy/download controls.
- Add permanent read-only ready view and archive control.

**Exit:** every Mode A configuration in the support matrix completes with unique seat/faction/color assignments and a fixture-verified export.

### Milestone 6 — Reminders, rewind, recovery, and operations

- Add a singleton worker loop protected by a database lease so development hot reload or accidental multiple processes do not double-send.
- Scan active-turn age for reminders; dedupe by turn sequence and cadence window. Add manual nudge/resend through the same outbox.
- Implement rewind semantics, projection rebuild, credential-safe log rendering, and invalidation of obsolete pending notifications.
- Add graceful shutdown, systemd units, Tailscale Funnel instructions/status checks, `VACUUM INTO` backup, off-box copy, retention, and automated restore verification. Bind Next.js to localhost and run `tailscale funnel --bg <port>`; use the stable public `ts.net` hostname as `APP_ORIGIN` when constructing capability links. Document that Tailscale Serve is tailnet-only and is not the production ingress.
- Run the six-profile soak test with real email, restarts, stale double submits, a provider outage, and restore from backup.

**Exit:** the first real six-player game is operationally safe to invite.

### Milestone 7 — Optional SMS/push channel

- Add only after email soak testing. Preserve the provider-neutral outbox and templates.
- Collect explicit, unbundled opt-in; record consent; include brand/sender identity and STOP/HELP language where required; suppress opted-out recipients.
- Start with one low-risk provider spike and real handset delivery tests before exposing the channel in signup.

**Exit:** provider failure does not affect gameplay or email; opt-in/out and resend behavior are documented and tested.

### Milestone 8 — Seven/eight-player and Milty expansion

- Verify physical PoK rules and encode seven/eight-player layouts/hyperlanes as sourced fixtures.
- Port Milty constraints from a pin-able, licensed/attributed source implementation or document the independently implemented rules; do not depend on undocumented live-site behavior.
- Add deterministic slice generation, reroll-before-open, three-round category snake draft, and auto-assembly.
- Test every supported player count and generated map for conservation, adjacency/layout, and draft uniqueness.

**Exit:** separately feature-flagged 7/8-player Mode A and Mode B matrices pass full-game simulations.

## 6. Test strategy

- **Unit:** reducers, phase transitions, legal actions, coordinates/adjacency, serpent order, RNG result generation, draft feasibility, exporters, notification merge/render.
- **Property/model:** no duplicate assignments, conservation of dealt items, every accepted command advances or completes the phase, replay equivalence, map legality invariants.
- **Integration:** SQLite transactions, uniqueness/locking, stale and duplicate commands, outbox retries/leases, credential rotation, public/private DTO boundaries, rewind/replay.
- **Contract:** provider adapters using recorded/synthetic responses; no real provider calls in CI.
- **E2E:** host creates through ready/export across six isolated browser contexts; phone viewport; lost-link recovery; off-turn authorization rejection; host intervention.
- **Operational:** abrupt process death around commit/send boundaries, tunnel outage, restart, backup restoration, migration from the previous released schema.

Every bug in rules, replay, privacy, or notifications gets a minimal regression fixture. Use fake clocks and injected seeded RNG; tests must not sleep or rely on wall time.

## 7. SMS recommendation

### What cannot be avoided

For automated messages to U.S. mobile numbers, changing from Twilio to Telnyx, AWS, Vonage, or another conventional carrier API does not avoid carrier registration. U.S. local long-code A2P traffic uses 10DLC registration; toll-free traffic also requires verification. This is a carrier ecosystem constraint, not primarily a Twilio product choice.

### Ranked choices for Custodian

1. **Email plus optional ntfy push (recommended).** Keep Resend email mandatory. Offer an advanced `ntfy` channel: each player installs the app/subscribes to a private high-entropy topic; Custodian publishes via one HTTP POST with a click-through URL. This avoids SMS registration and per-message carrier fees, but asks friends to install an app and secure their topic. Self-host ntfy later if desired; never use a guessable public topic.
2. **Email plus Telegram bot.** If the friend group already uses Telegram, have each player start a Custodian bot and link the resulting chat ID to their player capability. Bot `sendMessage` is a simple HTTP API and messages can include the action link. It is not SMS and requires Telegram, but onboarding and reliability are better than improvised SMS gateways.
3. **Textbelt as the SMS convenience spike.** Its API is a single HTTP POST, requires no SDK, automatically handles STOP/START behavior, and presents far less console/number machinery than Twilio. Verify current deliverability, pricing, data handling, sender-identification requirements, and whether the intended recurring friend-group traffic is accepted before committing. It simplifies integration; it does not exempt Custodian from consent/compliance duties.
4. **Verified toll-free through a conventional provider.** If actual SMS is non-negotiable, use a verified toll-free number rather than a local 10DLC campaign for this low-volume transactional use case. AWS documents toll-free as appropriate around 1–3 message parts/second, but still requires a public opt-in flow and registration. Provider APIs differ; the carrier paperwork remains.
5. **Twilio sole-proprietor 10DLC only if a local number matters.** This is the most bureaucracy for the least product value here and should not block launch.

Do not use email-to-SMS carrier gateways, browser automation of a personal messaging account, or an unofficial Signal/iMessage bridge as a production channel. They are brittle, can violate provider terms, and make delivery/support worse than email.

Implementation choice: ship `email` only initially; model preferences as a set of channels rather than the closed enum `email | sms | both`; add `ntfy`, `telegram`, or `sms` adapters without migrations to gameplay state.

## 8. Data and UI work that can proceed in parallel

After Milestone 1 establishes contracts, the following tracks can run independently:

- six-player tile/faction/layout data plus validation fixtures;
- fallback hex/tile map and responsive interaction prototypes using fixture DTOs;
- email templates and notification coalescing fixtures;
- operational systemd/Funnel/backup scripts and restore runbook.

Integrate each track behind domain/view interfaces; do not let UI prototypes invent rule decisions or provider adapters write game state.

## 9. Release checklist

- Enabled rules bundles show verified source/version and pass fixtures.
- Replay from sequence zero matches every cached projection.
- Raw capability tokens and private hands are absent from logs/public DTOs/event export.
- Stale/duplicate submissions, host act-for, rewind, and simultaneous picks have E2E coverage.
- Notification transitions produce at most one message per recipient/channel and survive restart.
- Email domain authentication and reply/support address work on real Gmail/iCloud/Outlook inboxes.
- Accessibility: keyboard/non-drag placement, labels, focus management, contrast, reduced motion, and 44px touch targets.
- Production starts on reboot; health check, Tailscale/Funnel status, worker lease, disk space, and last successful backup are visible to the host.
- Restore drill has rebuilt a working app from the off-box snapshot.
- Six-profile real-delivery soak game has reached `ready` and exported a validated map string.

## 10. Remaining product decisions

These do not block Milestone 0–1, but should be fixed before their owning milestone:

- Full lobby response: friendly closed page only (recommended for v1) or waitlist.
- Reminder behavior: flat cadence (recommended for v1) or player snooze.
- Whether a host assignment is editable repeatedly before map build or requires explicit confirmation.
- Whether ready games may be reopened, or only rewound before ready (simpler v1).
- Push choice after the group is polled: ntfy, Telegram, or actual SMS.
