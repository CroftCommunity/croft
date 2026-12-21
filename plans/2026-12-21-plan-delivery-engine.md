# The delivery engine — late messages, the offline queue, reconciliation, and finding the peer again

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. This is one plan of a family; it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestones M1, M2 and M4.
**Waits on:** the test rig's exit (MH); the spec proposals for the status words (M0.1) and follow rules (M0.3); the release path (M0.5) for M2.6; the identity-and-pairing plan (M3) for M4.6.
**Standing principle (first line of every milestone):** all with local authority, REQUIRING no
central authority or processing, BUT able to leverage it when desired.
**Evidence:** every Success and Exit states `tag (fidelity rung, stand-ins)` in the spec's A.9
terms (plan decision 23). **Paths:** paths are relative to this repository (croft) unless they start `alpha/` or `beta/`, which are in discovery; `§` and `P2:` cite the Drystone spec in discovery `beta/drystone-spec/`.

## Problem Statement

Today a send is fire-and-forget into gossip. If the peer is away the message is gone, and the
sender's screen still says it was sent. The client refuses any record that arrives late
(`core/social-tree-core/src/update.rs:1422-1431`, fatal at `ffi/src/session.rs:1014`), keeps no
past MLS epochs, has no carriage for MLS commits, has no reconciler, holds one group per
identity, and cannot find its peer again after a restart or an address change. The parent plan's
Problem Statement has the full list with citations.

## Approach

One acceptance rule under several delivery techniques. The client accepts a late chat record
when its signature verifies and the slot is empty; governance keeps strict order. A robust
offline queue holds the author's signed plaintext record, never sealed bytes, with owner-declared
bounds. History reconciliation between two trusted clients is the complete mechanism; a push
re-sealed under the current epoch fits a short wake window. Status is reported in the words of
the spec-proposals plan. Then the same on real copies, on two phones, and in the real world.

## Reasoning

Parent plan decisions 14–17, 20, 24, 25, 29, 32. The owner: *"these deliveries … are eventually
consistent, we can only deliver if both devices overlap for online and reachable, and fine, then
we have to make the offline queuing and handling robust … it could be several techniques
depending on the need."* MLS cannot be the mechanism for anything outside the current epoch;
that is what history convergence is for.

### M1 — The delivery core

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** A client that accepts what arrives late, a robust offline queue, two delivery
techniques feeding one acceptance rule, and honest status words, proven on the rig at T1 and T2.

**Grounding.**
- HAVE: `core/chat-core` Intent/Effect/update/project with `Effect::Send` fire-and-forget
  (`model.rs:150-159`); `core/social-tree-core` fold, replay in `merge_cmp` order, projections
  (`horizon`, `completeness_ahead`, `head_ack`), envelope v2 with `author_device` and `lamport`;
  `ports/store-redb` with `local.rs` declared as "local truth: facts this device holds that are
  never folded and never sent" (l.1-7) — the outbox's natural home; time is a parameter in
  `call-core` (`camp.rs:41-44`) and `SystemTime`/`Instant` are clippy-banned in cores, enforced by
  the `core-purity` CI job; `LamportSource` is the only time-like port. Discovery:
  `drystone-convergence/src/simulation.rs:10-44` Node model (deliver / reconcile_from / fold, no
  clock, no scheduler); `CISS/src/clock.rs` SimClock; seeded-RNG patterns (`ap-ambassador`,
  `lineage-core/rng.rs`); proptest with committed regressions in `fold_pins`, `fold_derived`,
  `tests_stage7`. Governance tests already cover mutual expulsion, CONTESTED projection,
  `Resolution`, removal kind (`fold_pins.rs:280,333,382`; `removal_kind.rs`; croft-chat
  `contested_projection.rs:175-418`); `drystone-convergence/tests/stage4.rs` ceilings G/H/I/K.
- PLANNED: nothing. No outbox row in any TODO, plan or ROADMAP; "outbox" in discovery means the
  atproto write-outbox of an unrelated spike. The thesis harness (deterministic clock + RNG,
  bit-reproducible gate) was specified, never built in Rust. Stage 3 adversarial scheduler:
  specified only (`drystone-convergence/RESULTS.md:232-236`).
- SPEC SAYS: §6.6.1 D-self one sentence; §6.8.4 payload classes decide what is held at all
  ("the selector never guesses"); §11.9:2344-2366 delivery MUST NOT be relied on for order; §6.6.4
  dedup on byte-identical seals; §7.6 fork MUSTs (hard-stop, never auto-resolve, both-membership
  permanent); §6.6.5 / §6.8.1 the two convergence invariants, `Verified`.
- PRACTICALS VS PROTOCOL: the local fold is not delivery (`session.rs:770-775`); the protocol
  needs the sender's states (M0.1) before the core can model them. "Retries when Bob returns"
  presumes a sender awake to notice (`docs/PLATFORM-POSTURE.md:69-71`): the core must express
  the schedule as data the shell can honour or report that it cannot (M4 measures how much).

**Tasks.** In this order; the first five are structural prerequisites (plan decision 24), each
RED-first.
- [ ] **M1.9 The acceptance rule for a late record (plan decision 14; first task).** *Probe:*
  RED-first on the fold: a dataplane record below its device's high-water mark is accepted when
  its signature verifies and that slot is empty; governance facts keep strict order. Decide the
  reconciliation key in the same task: `(group, device, lamport)` or a per-group sequence, since
  one counter per device across groups leaves gaps a reconciler cannot tell from loss. The
  session stops treating the refusal as fatal for dataplane records (`ffi/src/session.rs:1014`).
  Record the divergence in SPEC-DIVERGENCE-REGISTER until it lands. *Success:* message 6 then
  message 5 both fold, in T1 and T2; a replayed 5 into a full slot is refused; a governance fact
  out of order is still refused; mutation audit on the rule; `Verified (rung A, loopback)`.
  *Gates:* MH exit.
- [ ] **M1.10 The MLS probe.** *Probe:* one test before `Hold` is shaped: seal, advance the epoch
  and the ratchet, open late and out of order; record what opens. This turns "the epoch window"
  from a library default the review saw reported (out-of-order tolerance 5, forward distance
  1000, past epochs 0 at openmls 0.8.1) into a recorded fact. *Success:* a table in the Review
  Log; `Verified (rung A)`. *Gates:* none.
- [ ] **M1.11 Carriage for MLS commits and key refresh.** *Probe:* ordinary commits have no way to
  travel (`invite` returns only the Welcome; the gossip frame has three kinds; `open` rejects
  non-application messages). Design and build it, including how a returning client drains the
  commits it missed with no meer (§11.6:2160: "a mechanism no experiment has exercised") and the
  24 h refresh cadence. *Success:* a client absent across N refreshes returns and reads new
  traffic, T1 and T2. *Gates:* M1.10.
- [ ] **M1.12 More than one group per identity.** *Probe:* the client holds one MLS group and one
  iroh endpoint per identity (`keylayer-openmls/src/lib.rs:64-71,596-599`;
  `ffi/src/link.rs:91-113`); the ladder needs a pair, a device-Group and a group of seven at
  once. Also: the 4096-byte gossip ceiling with no fetcher for larger records
  (`record.rs:13-27`), and the session's hard-coded `Standing::Seated` / `fork: None`
  (`ffi/src/session.rs:463,476`), which keeps any fork off every screen. *Success:* one client in
  three groups at once in T2; an oversized record is fetched or refused with a reason; a
  contested state reaches the projection. *Gates:* M1.9.
- [ ] **M1.13 History reconciliation between two clients (was M2.3; plan decisions 15, 26).**
  *Probe:* this is a new two-party wire protocol, not a port: the discovery reconciler is one
  function holding both peers' data. Its own probe first, then a Negentropy-style
  one-dimensional reconciler over M1.9's key, run on connect and on `NeighborUp`; every record
  accepted only on its own signature and fold (§6.6.5); history only, never governance. How
  reconciled records are protected on the wire between the two clients is decided here and
  recorded. The wire fingerprint is `[gates-release]` (Appendix B). *Success:* a ring sibling a
  simulated week behind catches up shipping only the divergence; a tampered record from a sibling
  is rejected; `Verified (rung A, loopback)` — the first earning of §6.6.5 and §6.8.1 on a real
  stack (plan decision 22), with P2:822 and P2:824 added to the application pass's retag list.
  *Gates:* M1.9, M1.12.
- [ ] **M1.3 The robust offline queue in chat-core and store-redb (plan decisions 15, 32).**
  *Probe:* RED-first on M0.1's statuses. `Intent::SendMessage` yields `held` and a `Hold` record
  in `local.rs` holding the author's **signed plaintext record**, never sealed bytes (the
  envelope is already durable and indexed, `session.rs:371`), with payload class, hold schedule,
  hold window, attempts, and a persisted last-successful-exchange time from which the next offer
  is computed from disk (sweep G row 5). The offer session is time-boxed to what MR.2 measured.
  **Bounds, owner-declared with defaults:** hold depth, bytes, per-peer rate; the default values
  are put to the owner when this task is written, informed by MR. At a bound the author is told;
  nothing is dropped silently. `lapsed` surfaces to the author. Payload class decides retention.
  *Success:* B+1 at N=2 in T1 and T2: a message held across 365 simulated days under MR's wake
  model, delivered on the peer's return or lapsed with the author told; the queue survives kill
  and restart; a full queue refuses with the stated reason; mutation audit on the state machine;
  `Verified (rung A, loopback)` for delivery, `Modeled` for the year (simulated time).
  *Gates:* M1.9, M1.10, M0.1.
- [ ] **M1.14 The re-sealed push.** *Probe:* a second delivery technique beside reconciliation:
  when a peer appears, the held record is sealed under the **current** epoch and pushed once.
  It feeds the same acceptance rule (M1.9) and the same statuses. The delivery layer is a small
  set of techniques selected by need, declared on the profile (M0.4). *Success:* a push inside a
  single short wake window delivers where a multi-round reconciliation would not have finished;
  a push and a later reconciliation of the same record deliver it exactly once. *Gates:* M1.3.
- [ ] **M1.15 Acknowledgement and the primary-device rule.** *Probe:* build M0.1's evidence: the
  primary-device fact and opt-in in the ring; a non-primary acknowledgement shown as its own
  status; the primary's implicit acknowledgement on its next connection to the author; the
  per-member count for a group. *Success:* a scenario where only the author's own tablet has the
  message never reads delivered; one where only the recipient's tablet has it reads "received on
  another device"; the count is right at seven with two absent. *Gates:* M1.13, M0.1.
- [ ] **M1.4 The three-state send surfaced, honestly.** *Probe:* `neighbour_count` becomes an
  input to `Offer`; swarm-empty is a state the shell must show (true-up decision 21). Gossip's
  active view is about five, so at seven a neighbour is not the recipient; `offered` says only
  what M0.1 lets it say. *Success:* a scenario with zero neighbours never reaches `offered`.
  *Gates:* M1.3.
- [ ] **M1.16 The queue wired through `ffi` into `android/social`, with status strings.**
  *Probe:* no first-draft task did this. Minimal text status beside each message in M0.1's
  words, before any phone run; visual design later (the UI plan). *Success:* a JVM journey test
  shows `held` then `delivered` on the Android surface. *Gates:* M1.3, M1.15.
- [ ] **M1.5 Self ring and group in T1 and T2 (B+2 … B+7).** *Probe:* N=3 one persona (ring), N=7
  distinct personae. Governance: mutual expulsion → CONTESTED → fork projected as two lineages →
  each seat's follow rule (as walked in M0.3) picks one; the scenario asserts that bystanders
  see both and the subject is not offered "both"; departure vs ban; dormancy proposed by a
  member's own clock and effected as a Group act (plan decision 21); re-entry. *Success:* every
  rung has a scenario passing and an inverted-invariant scenario failing, at T1 and at T2; the
  fork scenario ends with John in exactly the lineage his rule names. *Gates:* M1.12, M1.13,
  M0.3.
- [ ] **M1.6 Scale sweep in T1.** *Probe:* N ∈ {2, 3, 7, 14, 21}; 21 is the ceiling (the proxies
  table). Messages 10⁵; queue depth to its declared bound; 365 days. *Success:* a table in the
  Review Log; `Modeled`. *Disposition:* the scheduled sweep of MH.6, not a gate. *Gates:* M1.5.
- [ ] **M1.7 Diagnostics export and integrity replay** (decision 6 items 1, 2). *Probe:* a
  command that dumps store + queue + projections + versions; `rebuild` exposed as
  `verify_integrity`. *Success:* the export of any scenario re-imports and replays to the same
  projections. *Gates:* M1.3.
- [ ] **M1.8 Format versioning** (decision 6 item 3). *Probe:* the `Hold` table and its layout
  enter `WIRE-REGISTER.md` with a version byte; a fixture store is committed and opened by every
  later version's test. *Success:* the migration test exists before the second version does.
  *Gates:* M1.3.

**What we expect to learn or settle.** How far "inside the epoch window" reaches in practice.
Whether one acceptance rule serves both techniques without a special case. What `delivered`
costs to detect when the primary is rarely the device that receives first.

**Questions this milestone is expected to raise.** The default bounds (to the owner at M1.3). A
held message to a forked group: offered to which lineage? Recommendation: the lineage the
author's own rule follows. Should `lapsed` be re-armable by the author?

**Out of scope here, with the reason (plan decision 32).** A member flooding a small swarm: the
per-peer rate bound is the only defence in this plan; anything stronger is governance. Who is
obliged to retain history and commits for absent members, and for how long: D-peer is opt-in per
member (P2:754); recommendation, any present member serves what it holds, and the profile says
so; an open question for the spec, not a task here.

**Exit.** B0–B+7 at N up to 7 in T1 and T2 with the helpers-off gate green; §6.6.5 / §6.8.1
`Verified (rung A, loopback, one host)`; the year `Modeled`; export/replay round trip; mutation
audits on the acceptance rule and the queue with survivors triaged. No release.

### M2 — Real copies, finding the peer again, first release

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** The same scenarios over croft's real iroh gossip between processes on one laptop, with
faults; peers survive a restart and find each other again; the first social APK on GitHub.

**Grounding.**
- HAVE: the 2026-07 loopback testbed (`alpha/experiments/croft-chat/`, frozen, iroh 1.0.0 vs
  croft's 1.1.0; bash scripts portable): same-host recipe (`RUN.md`), X2 fault injection = kill -9
  only, FANOUT-M1 at N=2/4/8/16 with the N≈8 settle flag and its diagnosis (hub re-flood on
  `NeighborUp` ≈ O(N²); RBSR named as the fix). croft: `transport-iroh` with `SwarmLock` for
  cross-process tests, N=2 loopback tests, `Link` FFI object as the chat-peer surface
  (`ffi/src/link.rs:75-233`); `croft-arc` is a calling arc, not a chat peer. RBSR construction
  recommended and `Modeled` in discovery (`rbsr-construction.md`; `croft-chat/src/anti_entropy.rs`
  RUN-09/12); absent in croft. Dedup: croft opens MLS before deduping, "masked today by
  iroh-gossip's message-id dedup" (true-up T-6-12; `session.rs:823-845`).
- PLANNED: nothing names fault injection or 7/14/21 processes. X2 backlog: "A4/M2 return-backfill".
- SPEC SAYS: §6.5.1 C-direct; §6.10.4 gossip best-effort, absent nodes get nothing; §6.6.4 dedup
  on seals; §11.9 order tolerance for history, order required for commits (2354-2358); hot-N
  ~1500 "Load-bearing, unearned" (§11.6:2181). §6.11.2 Mode 2 assumes mDNS discovery (§6.9.2).
- PRACTICALS VS PROTOCOL: gossip's message-id dedup means a rejoining node never receives earlier
  frames (X2 GAP: 1 of 815), so "outbox survives restart" is impossible without sync-on-connect;
  the swarm does not survive a restart and nothing rediscovers the peer (S2 l.276-278), which the
  spec's Mode 2 hides behind mDNS the client does not have. The protocol must define pull-on-
  connect as the carriage-independent floor (decision 23's model 3) regardless of whether a
  platform offers mDNS.

**Tasks.**
- [ ] **M2.1 Finding the peer again (plan decision 25).** *Probe:* a persisted dial card is stale
  on restart today (no bind address; iroh binds port 0) and on any address change (true-up
  decision 15). Each client keeps a stable port across restarts and announces itself on the
  local network (mDNS/NSD: no server, nothing leaves the network), as MR.4 found it to behave in
  the background. On `NeighborUp`, reconcile (M1.13). The floor is stated plainly in the profile
  and on the screen: on different networks with no helper, the pair waits until it shares one,
  or a declared helper finds the peer. *Success:* kill -9 both peers, restart, B0 resumes without
  re-pairing; an address change mid-conversation (the MH event) recovers; the held message from
  B+1 is delivered after the peer's restart; `Verified (rung A, loopback)`. *Gates:* M1.13, MR.4.
- [ ] **M2.4 Faults at N=2 and 7.** *Probe:* B0–B+5 under each MH fault alone and combined,
  including the real 4|3 partition; dedup on the outermost sealed bytes before MLS (true-up
  decision 26), with the duplicate injected on receive so the new dedup, not gossip's, catches
  it. *Success:* every rung passes; `Verified (rung A, loopback; faults injected, not real
  networks)`. *Gates:* MH exit, M1.5.
- [ ] **M2.5 The 7 / 14 / 21 sweep** (owner: "just to see what we see"). *Probe:* star and mesh
  bootstrap; `live_sent`, resync bytes, time to head convergence, time to full settle, with
  M1.13 in place. *Success:* a table against FANOUT-M1's; the N≈8 flag closed or re-filed.
  *Disposition:* record; nothing gates on it. *Gates:* MH.7, M1.13.
- [ ] **M2.7 Local take-back, before the first release (plan decision 30).** *Probe:* the
  2026-09-08 rule: "Do not offer to
  share a capability that cannot be revoked, or say plainly that it cannot." A person removes a
  paired peer on their own phone; their client then stops accepting from that peer and stops
  reconciling with them. A local act, no server, built on the pairing the app has today so that
  no release offers pairing without it; M3.4's pairing record inherits it. Removal from a shared Group is a governance act
  and stays with B+6/B+7. *Success:* after take-back the removed peer's offers and reconciliation
  attempts are refused with a reason (ENFORCEMENT row), at T1, T2 and on the phones. *Gates:* M2.1.
- [ ] **M2.6 First release and the first two-phone absence run.** *Probe:* `social` built and
  signed by M0.5's workflow as `croft-social-v0.1.0`; `[Unreleased]` written on the branch;
  `DEPLOYED.md` regenerated. `[device: android x2]`. *Success:* both phones install from the
  release page and run B0, B+1 (one phone off for an hour, and by date change for three days)
  AND restart-and-recover (both apps force-stopped, relaunched, no re-pairing, the held message
  delivered) on one Wi-Fi, each state readable on screen and in `make logcat`; `Verified (rung
  A, two named devices, one Wi-Fi)`. *Gates:* M0.5, M2.1, M2.7, M1.16, MH.8.

**What we expect to learn or settle.** Whether range reconciliation closes the N≈8 settle gap.
Whether a stable port plus local announcement is enough on one Wi-Fi after a restart.

**Questions this milestone is expected to raise.** What the spec says about discovery when a
platform has no local announcement in the background (recommendation: §6.9.2 lists mDNS as one
realization; persisted address plus pull-on-connect is the floor every profile MUST have).

**Exit.** B0–B+5 at N=7 over real sockets under faults including partition, `Verified (rung A,
loopback)`; the 7/14/21 table (`Measured`, numbers only); `croft-social-v0.1.0` installed from
the release page with restart-and-recover and local take-back shown on both phones.

### M4 — Phones in the real world

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** The base case on the registered devices under real absence, with Android's practical
limits measured and the protocol's expectations stated regardless of them.

**Grounding.**
- HAVE: Samsung SM-S947U1 (standing, no SIM) and Pixel 9 Pro (borrowed, the only cellular);
  re-sign-in step 0; never `adb install -r` over the released APK; claims and the device queue
  (`TESTBED.md:12-19, 39-52, 121-168`); real airplane mode "stays owed" (l.100-102). S2 runbook
  rungs 1–6 green; rung 6 proved force-stop + relaunch keeps the far device's history. Call
  runbook §17: the client is foreground-only by design, endpoint shut down on `onStop`
  (`MainViewModel.kt:315-333`); a backgrounded Pixel is honestly "NOT camped"; Pixel on LTE
  holepunched direct both ways within ~5 s, a stay-relayed case never observed (l.1029-1067); the
  relay flap asymmetry (Pixel reconnects, Samsung never; iroh's Android netwatch is a no-op); E128
  no tracing subscriber on Android. No `<service>` in any manifest; INTERNET only; no mDNS crate.
- PLANNED: foreground service + push-to-wake "a later phase" (`croft/TODO.md:25-31`); WorkManager
  refresh rejected for the session case (`plan-session-state.md:215-222`); foreground service out
  of that plan's scope ("stop and ask"). Nothing on Doze, battery exclusion, NSD, Bluetooth, hotspot.
- SPEC SAYS: §6.7:782-798 a backgrounded mobile OS forbids a live connection and only a push can
  wake; wake is a "conditional accommodation", P-none poll "always suffices"; no dial-home cadence
  number anywhere; §6.7's `Verified` on a backgrounded device presenting identical history is
  unearned (true-up l.277-278). §11.6 hours of absence are phase-1 "absent but seated". Part 1
  §2.4 bare node MUST.
- PRACTICALS VS PROTOCOL: `docs/PLATFORM-POSTURE.md:67-96` already names Doze, app-standby, OEM
  killers with per-OEM variance, FCM as the wake path, and leaves push as "an unresolved owner
  values question". The owner 2026-11-29: *"what if we say exclude this app from battery saving …
  what are the practical limits? We want to know both."* The protocol defines the hold schedule
  and the pull-on-connect floor; Android decides how often the client is awake to honour them; a
  desktop or a Linux phone may honour them fully. Nothing in the tree records App Standby buckets,
  `foregroundServiceType`, `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`, or Wi-Fi Aware.

**Tasks.** Grounding note: the lifecycle the first draft cited (`MainViewModel.kt:315-333`) is
the calling app's; the social app has no lifecycle code and its endpoint closes only in
`onCleared`. All tasks `[device: android x2]` with the TESTBED claim and device-queue step.
- [ ] **M4.2 Rung ladder on two phones, one Wi-Fi.** *Probe:* B0; B+1 with the far phone
  force-stopped for an hour, then in real airplane mode for an hour, then powered off and
  restarted; the held message delivered on return via M2.1 and M1.13. *Success:* S2 runbook
  extended with rungs 8–10, each DEVICE-VERIFIED with date. *Gates:* M2.6.
- [ ] **M4.8 The hotspot rung (plan decision 29; the owner's base case).** *Probe:* one phone as
  access point, mobile data off: pair, exchange, leave, each go home, rejoin; messages written
  in between flow on reconnection. The same failure as an address change, already a T2 scenario.
  *Success:* a runbook rung DEVICE-VERIFIED; `Verified (rung A, two named phones, no internet)`.
  *Gates:* M4.2, MR.5.
- [ ] **M4.3 Android's limits, confirmed on the built app.** *Probe:* MR.1 and MR.6 measured the
  platform; this confirms the built app behaves as the wake model predicted under default,
  exemption granted, and a foreground service behind a setting (the user's choice). *Success:*
  the honest product string for each posture; `PLATFORM-POSTURE.md` updated; `Measured (rung A,
  two OEMs)`. §6.7 is not re-tagged from this table, which measures a different claim.
  *Gates:* MH.8, M2.6.
- [ ] **M4.4 The cellular leg, two declared legs (plan decision 20).** *Probe:* Pixel on LTE,
  Samsung on Wi-Fi. Leg 1: no helper (expected: no path; an interface address does not route
  across carrier NAT). Leg 2: our relay as a meeting point only, messages direct. Each leg is a
  helper row on the profile. n0's discovery service is not tested. `[device: android=pixel]`.
  *Success:* both measurements recorded; "no path to this persona" shown only when true;
  `Measured (rung A, one carrier)`. *Gates:* M4.2; leg 2 needs M5.1's ADR.
- [ ] **M4.5 The multi-day hold.** *Probe:* by date change with automatic time off, the Samsung
  holds for the Pixel across three simulated days in minutes, with a real power-off and restart
  to prove the queue survives a reboot. One real-time run confirms the fast variant, on dates
  the owner agrees (the Pixel is borrowed). *Success:* `Measured` for the real days; the year
  stays `Modeled`. *Gates:* M4.2.
- [ ] **M4.6 Seven on the desk.** *Probe:* two phones + five `croft-peer` processes; B+3
  formation by QR (phones) and persisted cards (peers); B+4 with the phones absent; B+5 with the
  laptop peers split by MH.4; B+6 fork shown on both screens with each phone's follow rule.
  *Success:* `Verified (rung A; two phones and five headless laptop peers, named as such)`.
  *Gates:* M4.2, M2.5, M3.7.
- [ ] **M4.7 Release** `croft-social-v0.3.0` with the posture setting.

**What we expect to learn or settle.** How long a held message waits on a phone with no helper
under each posture, by OEM. How often the no-helper cellular leg finds no path (expected:
always, until both phones share a network). What the honest product strings are.

**Questions this milestone is expected to raise.** Whether the spec should state a minimum
dial-home cadence (recommendation: no number; the profile declares, the client reports what it
achieved). Whether a foreground service is a helper (recommendation: no, it is the device's own
resource).

**Exit.** Rungs 8–10 and the hotspot rung green on both phones; the posture strings; both
cellular legs measured; the multi-day hold; seven on the desk; `croft-social-v0.3.0`.
