# croft — repo open items

> Known work only — items whose shape is already decided, and which may therefore be
> proposed as work. Anything still an open question (decide / verify / investigate /
> reconcile) belongs in the backlog of record, `discovery/alpha/ROADMAP_TODO.md`,
> however small or operational it is. Tracking scheme: `CroftC/.claude/TRACKING.md`;
> the two piles and why: its § "Two piles". Cross-reference E-numbers where an item
> here implements a backlog row.

Client-side work local to this repo. Dated plans live in `plans/`; device-run evidence
in `ops/RUNBOOK-*.md`; environment history in `ops/JOURNAL.md`.

## Open

- [ ] **The foreground-service posture cannot be a `dataSync` service that runs all day.**
  Read 2026-12-22 (`ops/real-constraints/D4-platform-rules-reading.md`, § 1): at `targetSdk`
  35 a `dataSync` foreground service is limited to 6 hours in 24 while the app is in the
  background. Which service type the opt-in posture uses is decided in delivery-engine M4.3
  and the social-app plan's A5a, before either is built.
- [ ] **Timers inside the shared library stop while the phone sleeps.** Read 2026-12-22 (same
  file, § 5): Rust's `Instant` and tokio's timers read `CLOCK_MONOTONIC`, which does not
  count deep sleep. Any retry or hold interval timed in Rust fires late by the time slept.
  The pure cores take time from the shell; the transports' own timers are the ones affected.
  Observed on a phone by real-constraints MR.Pc; declared by spec-proposals M0.4.
- [ ] **A second group on a phone silently breaks the first (seen on hardware 2026-12-22).**
  The session holds one MLS group; "New group" replaces it. The phone that did it shows its
  next message as sent; the other phone refuses it with "Message group ID differs from the
  group's group ID" (`ops/RUNBOOK-s2-two-device-sealed-chat.md`, "The owner's baseline").
  The repair is the delivery-engine plan's M1.12 (more than one group per identity); that
  task takes this entry as its "before".
- [ ] **Two launches in quick succession crash the social app at start.**
  `FATAL EXCEPTION … redb database error: Database already open. Cannot acquire lock.`
  (same runbook entry; seen once on the Pixel when the activity was started twice within a
  few seconds). A second `SocialViewModel` opens the store while the first holds it.
- [ ] **The native library is not 16 KB page aligned.** Android 17 on the Pixel warns on a
  debuggable build, naming `libcroft_ffi.so`, `libjnidispatch.so` and
  `libandroidx.graphics.path.so` (same entry). Belongs with the release-path plan's first
  signed build: a release for current Pixels needs the alignment.
- [ ] **`make ffi-android` exits non-zero when only phones are attached**, because its load
  check wants an emulator, and the runbook's rung 1 does not say `make bindings` must run
  first in a fresh worktree (same entry). Both cost a build during the owner's visit.
- [ ] **Invite shows nothing on the inviting phone** (the owner, 2026-12-22: "tapping invite
  seems to show nothing on the samsung"). The social-app plan's A2 owns the surface; this is
  its witnessed "before".
- [x] **`security / deps` was red on main (11 blocking on 2026-10-27, 28 by 2026-12-21).**
  Cleared 2026-12-21 for croft, ahead of the workspace-wide pass (croft-stack `TODO.md` § Open,
  "Advisory triage, workspace-wide", which still owes the other repos): 15 packages fixed by
  targeted `cargo update -p`, 18 advisories under re-verified exceptions in `osv-scanner.toml`
  expiring **2027-03-21**. Two are compiled into the app and argued unreachable, not fixed:
  crypto-bigint 0.5.5 (RUSTSEC-2026-0387) and curve25519-dalek 4.1.3 (RUSTSEC-2026-0620).
  **They retire with openmls 0.10, NOT 0.9** (measured 2026-12-21, see the openmls item
  below). Owner, 2026-12-21: leave the library for now; no release candidate in the MLS layer.
- [ ] **Re-review `osv-scanner.toml` before 2027-03-21**, or the gate goes red again on that
  date, as it did on 2026-11-29. The advisory feed moves daily; a green scan is a dated fact.
- [x] **Phone-to-phone over our port on BOTH sides.** D3.3 (2026-09-21) was device-verified
  on the Pixel in both directions against `croft-arc` on the laptop (runbook §17); the
  Samsung was pattern-locked and carried the CI-signed v0.5.0, so putting the D3 build on
  it was a fresh install (key wiped → `self` re-published, browser sign-in). RUN the same
  evening once the owner unlocked it: both directions connected direct, endings verbatim,
  no relay line for either phone (runbook §17). [device done 2026-09-21: android x2]
- [ ] **A backgrounded phone is not callable, and the caller only learns it after 20 s.**
  Surfaced by the §17 two-phone run: the Pixel had been backgrounded, its endpoint was shut
  down (the iroh Android guidance the app follows — no foreground service), and the
  Samsung's dial timed out with "no answer within 20s". Honest on both screens, but the
  product question — stay callable while backgrounded — is a foreground service plus
  push-to-wake, a later phase. Recorded so the next device run foregrounds the callee
  first. (since 2026-09-21) [device: android x2]
- [x] **A relayed call over our port.** RUN 2026-09-23 (runbook §17, last block): the Pixel
  on LTE, the Samsung on Wi-Fi, both directions — connected `relayed relay:https://relay.croft.ing:8443/`
  on both sides, then holepunched to direct across the carrier NAT within ~5 s, endings
  verbatim, no relay line during the call. A call that STAYS relayed was not observed;
  the relayed path is exercised and reported. [device done 2026-09-23: android x2]
- [ ] **The Pixel re-makes its relay connection every few minutes; the Samsung never does.**
  Recorded 2026-09-23 as "the camp flaps on LTE"; READ from the relay journal 2026-09-28
  and RUN twice the same night (§17, "The flap, measured" / "The flap, RUN"): at rest on
  the house Wi-Fi, foregrounded, the Pixel dropped and re-made its relay connection seven
  times in 31 min and twice in the next 20, half-second gaps, lifetimes 16 s–13 min; the
  Samsung held one connection per session. Detached ~1–2% of the time; a call in a gap is
  delayed, not lost. **The reason is still unnamed**, and the instruments have been
  measured against it: the 5 s attach probe sees none of the gaps; the port's transition
  log (`drainRelayTransitions`, landed with the run) times every drop but the watcher it
  reads skips intermediate values, so the drop's reason is overwritten by `Connecting`
  before it can be read — the only reason caught was `ECONNABORTED` on a reconnect dial,
  a link-level shape. Next: iroh's own WARN line names it, which needs a tracing sink to
  logcat on Android (E128, now with a dated need; `tracing-subscriber` writer into
  liblog, no new crate); run this again with it, reading the Pixel's Wi-Fi roam log
  beside it — the two phones sat on different BSSIDs of one SSID. Whether it is worth
  fixing is decided after the reason is read. (since 2026-09-23) [device: android=pixel]

- [x] **A dial drops the caller's camp — reachability lost on every Connect.** FIXED 2026-09-08; **DEVICE-VERIFIED 2026-09-14** (runbook §16). [device done 2026-09-14: android x2]

  **The fix:** the relay auth token belongs to the endpoint, so changing it costs
  a `stop()`/`start()`. `rebindWithToken` swapped unconditionally, and the
  tokenless dial path called `rebindWithToken(null)` over a live camping pass — a
  strict downgrade that enforce refuses by definition. `DialAdmission.rebind` is
  now a pure decision (`RebindPolicyTest`, 5 rows): a dial never lowers
  admission. Two adjacent faults fixed with it — a failed rebind returned `null`
  and the dial proceeded against a dead endpoint (both call sites now stop and
  say so), and the resulting refusal rendered as `dial failed: null`.

  **The device run is DONE (2026-09-14).** The closing condition was written in
  advance and met exactly: a phone dialled without losing its camp, and the relay
  journal carried one line in total from the Connect tap through the connected
  call and the hang-up. The call connected — the first in this arc — and the E129
  endings read verbatim on both screens. Runbook §16.

  Three findings came with it, none of them the fix: OAuth sessions did not
  survive **six days** idle (§15.2 measured ~11), so re-sign-in is step 0 of every
  device run rather than a contingency; `adb install -r` over the released APK
  **cleared app data and with it the persisted iroh secret key**, giving the phone
  a new endpoint id that its published record no longer named — silent
  unreachability under enforce, repaired by re-publishing `rkey=self`; and a piped
  `gradlew … | tail` reported exit 0 over a failed build, the exact shape
  VERIFICATION.md names.
  Found on hardware 2026-09-08 under enforcement (`ops/RUNBOOK-two-device-call-test.md`
  §15.3). One Connect tap tears down the caller's camped relay connection — the relay
  logs `actor errored "Stream terminated, exiting"` and a `usage` close one second
  after the tap — and the phone then re-attaches. **The re-attach is not reliable:**
  observed recovering with its pass in 4 s, and on the first dial going **tokenless**,
  refused ~20 times with `no_token` over four minutes, recovering only on a full app
  restart. The never-dialled callee held one admitted connection for 14 minutes in the
  same window, so this is the dial path, not the network or the relay.

  Under open mode this was invisible (a tokenless re-attach was admitted anyway); under
  enforce it costs real reachability. Fix before v0.5.0 can be called complete under
  enforcement. The dial should reuse the camped connection, or at minimum re-present the
  cached pass on the re-attach it causes.

- [x] **`dial failed: null` — a refusal with no words.** FIXED 2026-09-08. Observed 2026-09-08 (§15.3).
  `docs/ENFORCEMENT-SCENARIOS.md` Dial posture requires "MUST REFUSE — never dials,
  words on screen"; `null` is not words, and the matrix walk cannot catch it because the
  mapping it pins is correct — the message never arrives. Same shape as the P7 S1 uniffi
  finding (a fieldless error variant crossing FFI with an empty `message`); check that
  cause first. The call never connected this run, so everything below it is unproven.

- [ ] **A dead OAuth refresh token still reads `Signed in`.** [device: android]
  Observed 2026-09-08 (§15.2): after ~10 days idle the refresh token was invalid
  (`invalid_grant` from `bsky.social/oauth/token`), camp setup never ran, and the phone
  was unreachable under enforce — while the account card said `Signed in` with the right
  DID. The camp line was honest ("NOT camped … calls cannot reach this device"); the two
  lines contradict each other and only one is actionable. It also refutes the prepared
  step-0 check ("shows the handle field instead of Signed in") — that cannot see this
  state. Planned: `plans/2026-09-28-plan-session-state.md` (ACCEPTED 2026-10-26; E135(b)
  reframed 2026-09-28 as client session state, not wording).

- [ ] **Schedule the OAuth refresh so an idle phone keeps its session (E113).** (since 2026-09-25)
  [device: android]
  Planned with the session state: `plans/2026-09-28-plan-session-state.md` (ACCEPTED
  2026-10-26) — the scheduled refresh is a transition on the same state.
  `AuthManager.freshAccessToken()` refreshes on-foreground only (M4b), so an app that is
  not opened for days never refreshes, and a refresh token has a lifetime: dead after
  ~10 days idle (§15.2, `invalid_grant`), dead after 6 days (§16, re-sign-in became step 0
  of every device run), alive after 7 (§17, 2026-09-21: "access token stale; refreshing"
  → "session refreshed"), dead after 5 and alive after 3 (§17, 2026-09-28: the Pixel
  `"Session expired"` then `"Invalid refresh token"`, the Samsung refreshed). The
  lifetime is therefore NOT established by idle days alone —
  measure it before choosing a period: the PDS's refresh-token lifetime and inactivity
  rule for a public client, from its OAuth metadata and one deliberate idle soak. Then a
  periodic refresh (WorkManager) inside that window, decision rules in the core first.
  Elevated from roadmap E113 by the triage queue (row 6, 2026-09-14); a roadmap row is
  never proposable as work, this row is. Pairs with the E135(b) row above: the refresh
  that does die must then read as dead, not `Signed in`.

- [ ] **Adopt openmls 0.10 / openmls_rust_crypto 0.7 WHEN FINAL — the target changed 2026-12-21.** [device: android]
  Measured by resolving each line in a scratch project and scanning it: 0.9.2 / 0.6.0
  still resolves p256 0.13.2 → crypto-bigint 0.5.5 and ed25519-dalek 2.2.0 →
  curve25519-dalek 4.1.3, so it retires nine exception ids and leaves the two that are
  compiled into the app. 0.10.0-rc.3 / 0.7.0-rc.3 resolves p256 0.14.0, crypto-bigint
  0.7.12, curve25519-dalek 5.1.0 only, and scans with one unmaintained notice. The owner
  chose not to run a release candidate in the MLS layer, and not to do 0.9 as a stepping
  stone. Re-check crates.io for the final 0.10 at the 2027-03-21 exception review at the
  latest. What follows is the original 0.9 entry, kept for its version chain and its
  re-validation obligation, which applies to 0.10 unchanged.
  *(Original title: Adopt openmls 0.9.0 / openmls_rust_crypto 0.6.0 — ordinary work, not urgent.)*
  Our pins are exact and deliberate (`=0.8.1`, `=0.5.1`, "the exact versions the
  experiments resolved"). The 0.9 line landed 2026-08-25 and brings `hpke-rs` 0.7.0,
  which pins `libcrux-sha3 =0.0.10` and retires most of `osv-scanner.toml`.

  **Why this is not an emergency** — settled 2026-08-29, see the next item. The upgrade
  is worth doing on its own merits (staying on a maintained MLS line, and shedding a
  file of exceptions), but it is an MLS stack change on a client that shipped four days
  ago, so it carries a device re-validation obligation: §12 rungs against staging
  enforce, then §13 on production. It should be planned, not slipped in.

  Version chain, measured, so nobody re-derives it:
  ```
  libcrux-sha3 0.0.10  <- hpke-rs 0.7.0  <- openmls_rust_crypto 0.6.0  <- openmls_traits 0.6.0  <- openmls 0.9.0
  ```
  There is no shorter path. `hpke-rs 0.6.1` requires `libcrux-sha3 ^0.0.8`, and under
  cargo's semver rules a `^0.0.x` requirement admits **only** `0.0.x` — so 0.0.10
  cannot be reached from anywhere in the 0.6 line, with or without `cargo update`.

## Settled

- [x] **The seven libcrux/unmaintained advisories are all unreachable in the shipped
  APK — recorded, not fixed (2026-08-29).** Found by the workspace supply-chain sweep;
  the initial report called them urgent on the strength of CVSS 8.2 plus crate-level
  reachability. Reading each advisory's own `[affected.functions]` and checking call
  sites changed the answer. Every one carries CVSS 4.0 `VC:N/VI:N/VA:H` — **no
  confidentiality impact, no integrity impact**, availability only. They are panic and
  correctness bugs, not key-compromise bugs.

  | advisory | crate | why it does not reach us |
  |---|---|---|
  | RUSTSEC-2026-0207 | libcrux-sha3 0.0.8 | affects incremental `Shake*Xof::squeeze`; hpke-rs calls one-shot `shake256::<32>/<64>` (kem.rs:154,158) |
  | RUSTSEC-2026-0208 | libcrux-sha3 0.0.8 | AVX2 → x86-64; the APK is **arm64-v8a only** |
  | RUSTSEC-2026-0212 | libcrux-secrets 0.0.5 | affects `Select::select`/`Swap::swap`; **zero call sites** in libcrux-traits or libcrux-sha3, which use only the `U8` newtype |
  | RUSTSEC-2026-0209/0210/0211 | libcrux-aesgcm 0.0.7 | unenabled optional dep via `hpke-rs-libcrux`; in the lock, in **no resolved tree on any target** |
  | RUSTSEC-2026-0124 | libcrux-chacha20poly1305 0.0.7 | same |
  | RUSTSEC-2026-0173 · RUSTSEC-2024-0384 | proc-macro-error2 · instant | unmaintained-crate notices; build-time or transitive, no fix to apply here |

  Each is a dated, reasoned, expiring entry in `osv-scanner.toml` (expiry 2026-11-29),
  per `CroftC/.claude/SUPPLY-CHAIN.md` rule 9. `osv-scanner scan source -L Cargo.lock`
  reports **No issues found** with it and 9 vulnerabilities without.

  **Two conditions that invalidate this analysis, stated because an exception that
  silently stops applying is worse than none:**
  1. **Shipping any x86_64 artifact** — a desktop shell, an emulator-targeted build —
     makes RUSTSEC-2026-0208's AVX2 path executable. Re-check on adding a target, not
     only at the expiry date.
  2. **Enabling the `hpke-rs-libcrux` feature** pulls the whole libcrux-aead tree in
     for real, and four exceptions above stop being true.

- [x] **`connect/android` needs the Gradle dependency locking this repo got.** Tracked
  in `connect/TODO.md` (landed 2026-08-29); noted here because the two Android builds
  are siblings and the fix is the same three lines.

## Device queue — a note for the next session in this repo (2026-08-30)

The device-testing needs in this file are **registered in the workspace device queue**
(`CroftC/.claude/TESTBED.md` § The device queue; `CroftC/.claude/DEVICE-QUEUE.md` is
generated from the `[device: …]` tags). Nothing here was removed or reworded: a tag was
appended to the line that records each need, or a pointer bullet was added below where the
need sits inside a longer item. Going forward:

- a new item that needs a phone carries a tag — `[device: android]`, `[device: android x2, ios]`,
  `[device: android=samsung]` when the check is about that unit (tokens: TESTBED's table);
- a run that fulfils one turns its tag into `[device done YYYY-MM-DD: …]` in the same commit as
  the evidence;
- when you next touch an item registered by a pointer bullet, fold the tag into the item and
  drop the pointer — the pointer is scaffolding for the migration, not the shape.

`bash CroftC/.claude/bin/device-queue.sh --have samsung` shows what a phone in hand can seat.
