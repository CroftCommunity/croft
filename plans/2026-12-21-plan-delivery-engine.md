# The delivery engine — late messages, the offline queue, reconciliation, and finding the peer again

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. Pass 1 and its gap-analysis step done 2026-12-21, with a cross-plan re-check and the owner's walk answers applied the same day; next Pass 2. This is one plan of a family; it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision. The family
is twelve plans: the parent, nine children, the people plan and the persona-identity plan.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestones M1, M2 and M4.
**Waits on:** the parent plan ACCEPTED, for every task and discovery task here (the owner's answer of 2026-12-21, "12": looking may start, building waits; the looking that may start is the real-constraints plan's witnessed run and reading tasks, none of it this plan's; Open Questions 15); the test rig's exit (MH), which by the owner's answer is the rig with the invariants checkable today (Open Questions 16); the real-constraints results (MR.2, MR.4, MR.5); the spec proposals for the status words (M0.1) and follow rules (M0.3); the persona-identity plan's IF.4 walk for the ring work (M1.15a, M1.5a; Open Questions 3); the release path (M0.5) for M2.6; the social-app plan's A3 for M2.6 and A5a for M4.7; the people plan's PP.1b through A3; the identity-and-pairing plan (M3.7) for M4.6. Nothing here waits on the helpers plan: the relay-dependent cellular leg moved into M5 (Open Questions 4).
**Standing principle (first line of every milestone):** all with local authority, REQUIRING no
central authority or processing, BUT able to leverage it when desired.
**Evidence:** every Success and Exit states `tag (fidelity rung, stand-ins)` in the spec's A.9
terms (plan decision 23). **Paths:** paths are relative to this repository (croft) unless they start `alpha/` or `beta/`, which are in discovery; `§` and `P2:` cite the Drystone spec in discovery `beta/drystone-spec/`.

## Problem Statement

Today a send is fire-and-forget into gossip. If the peer is away the message is gone, and the
sender's screen still says it was sent. The client refuses any record that arrives late
(`core/social-tree-core/src/update.rs:1422-1431`; refused and dropped on the swarm path,
`ffi/src/session.rs:838-850`, and classed as fatal for a record accept, `:1014`), keeps no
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

## Verified Assumptions

Checked 2026-12-21 against the croft worktree at `739c50a` (branch `claude/drystone-apply`;
`origin/main` `97c41eb`) and discovery `origin/main` `1c3be6b`, by reading the named lines.
Base refreshed the same day: croft `origin/main` is `a5a154f` and the worktree HEAD `9053ca0`;
`git diff --stat 97c41eb a5a154f` and `git diff --stat 739c50a HEAD` in the worktree show changes
under `plans/` only, so every cited code line stands. Discovery `origin/main` is still `1c3be6b`.
The family's plan work is carried by the open PRs croft #39 and discovery #89.
Anything not listed here is unverified and is carried by a discovery task or an open question.

1. **The late-record refusal is one check in the core.** `core/social-tree-core/src/update.rs:1422-1431`
   returns `FoldError::LamportViolation` when `env.lamport <= ctx.last_device_lamport`, for every
   assertion type, before the governance checks. `FoldContext` is at `update.rs:1312-1325`; its
   only slot notion, `SlotOccupancy` (`update.rs:1300`), is for the governance log.
2. **`FoldContext` is built in five places**, so any new field touches all of them:
   `ports/store-redb/src/fold_derived.rs:399` (live fold) and `:1159` (rebuild, which already
   passes `last_device_lamport: None`, "admitted on arrival; replay re-orders across devices"),
   `core/social-tree-core/tests/fold_pins.rs:59`, `core/social-tree-core/tests/common/mod.rs:57`,
   `ports/keylayer-openmls/tests/fold_harness/mod.rs:58`.
3. **The device index has no group in its key.** `AUTH_ASSERTIONS_BY_DEVICE` is
   `DeviceId(32) || lamport(8)` (`ports/store-redb/src/tables.rs:100-109`); the session keeps one
   `next_lamport` per device across every group (`ffi/src/session.rs:95,163,366,380`). This is
   the fact behind M1.9's key decision.
4. **Two tests pin today's refusal and must be restated, not deleted:**
   `ports/store-redb/src/tests_stage7.rs:1055-1105` (`adversarial_lamport_collision`) and
   `ffi/src/session.rs:1064` (`every_fold_refusal_is_fatal_today`).
5. **Where the refusal bites.** On the swarm path `Session::receive_sealed`
   (`ffi/src/session.rs:823-857`) a refused envelope is logged, reported as `Ok(false)` and
   dropped. On the record path `Session::accept_record` (`ffi/src/session.rs:705`, refusal at
   `:740-748`) any refusal aborts the whole accept; `fold_refusal_is_fatal`
   (`ffi/src/session.rs:1009-1022`, `LamportViolation` at `:1014`) classifies every refusal as
   fatal and is asserted only there (`:745`).
6. **A send is fire-and-forget.** `Intent::SendMessage` (`core/chat-core/src/model.rs:137`)
   yields `Effect::Send` (`model.rs:149-159`, emitted at `core/chat-core/src/update.rs:50-66`);
   `Session::perform` authors and folds it (`ffi/src/session.rs:324-342`); `send_sealed`
   (`:785`) seals the last authored envelope; the shell broadcasts it
   (`android/social/src/main/java/ing/croft/social/SocialSurface.kt:88`).
7. **The session and the link are separate FFI objects joined only in the shell.**
   `ChatSession` (`ffi/src/lib.rs:464-571`) and `GossipLink` (`ffi/src/link.rs:76-113`; the plan's
   "`Link`") never reference each other; Kotlin joins them at `SocialSurface.kt:88,177-178,204`.
   `neighbour_count` lives on the transport (`ports/transport-iroh/src/transport.rs:324`), and
   `NeighborUp` is handled only there (`transport.rs:253`).
8. **The frame has three kinds**: `ArtifactKind::{Welcome=1, Sealed=2, Record=3}`
   (`ports/transport-iroh/src/frame.rs:41-77`), mirrored as `ArtifactBox` (`ffi/src/link.rs:51`,
   mapped at `:221-223`) and matched in Kotlin (`SocialSurface.kt:204`,
   `android/social/src/test/java/ing/croft/social/GossipWiringTest.kt:104-106`).
9. **`open` refuses anything but an application message**
   (`ports/keylayer-openmls/src/lib.rs:398-417`). A commit-processing path exists for admission
   only: `KeyLayer::stage_commit` (`lib.rs:435`, trait at
   `core/social-tree-core/src/ports/keylayer.rs:67`) and `merge_staged_commit` (`lib.rs:505`).
   `Session::invite` returns only the Welcome (`ffi/src/session.rs:898`).
10. **One MLS group per key layer, though the store can list several.** `group: Option<MlsGroup>`
    (`ports/keylayer-openmls/src/lib.rs:64-71`); `load_group` takes the first stored id
    (`lib.rs:596-599`) of `stored_group_ids` (`lib.rs:580`). The group config sets no sender-ratchet
    or past-epoch values (`lib.rs:50-56`), so the library defaults apply; what they are is M1.10's
    question, not an assumption here. openmls is pinned `=0.8.1`
    (`ports/keylayer-openmls/Cargo.toml:15`).
11. **One endpoint, one topic, port 0, relay off.** `GossipTransport::start` binds with
    `RelayMode::Disabled` (`ports/transport-iroh/src/transport.rs:191-195`); iroh `1.1`,
    iroh-gossip `0.101` (`ports/transport-iroh/Cargo.toml:35-36`).
12. **An oversized record is decoded and refused today; there is no fetcher**
    (`ports/transport-iroh/src/record.rs:13-27`; the offer type is `RecordOffer`, `record.rs:52`).
13. **Standing and fork are hard-coded** at `ffi/src/session.rs:463` (`Standing::Seated`) and
    `:476` (`fork: None`).
14. **Local truth has a home and one table.** `ports/store-redb/src/local.rs:1-7`;
    `LOCAL_GROUP_TITLES` (`ports/store-redb/src/tables.rs:214`). No hold, peer or port table exists.
15. **`rebuild` exists** (`ports/store-redb/src/fold_derived.rs:983`); nothing named
    `verify_integrity` does (0 hits outside this plan).
16. **Time is a parameter in cores.** `core/call-core/src/camp.rs:41-44`; clippy bans
    `SystemTime`/`Instant` in `call-core` and `social-tree-core` (`clippy.toml` in each); there is
    no `core/chat-core/clippy.toml` (the test-rig plan's M1.2 adds it).
17. **The social app has no lifecycle code and no service.** Endpoint closes only in `onCleared`
    (`android/social/src/main/java/ing/croft/social/SocialActivity.kt:164`); zero `<service>` in
    either manifest; permissions `INTERNET` and `ACCESS_NETWORK_STATE`
    (`android/social/src/main/AndroidManifest.xml:22-23`); no mDNS crate in any `Cargo.toml`.
18. **The swarm does not survive a restart** (`ops/RUNBOOK-s2-two-device-sealed-chat.md:275-278`).
19. **Mutation tooling is installed**: `cargo mutants --version` prints `cargo-mutants 27.1.0`
    under the pinned 1.97.1 toolchain. It is not part of `make gate` (0 hits in `Makefile`, CI).
20. **The repo's gate** is `make gate` (`Makefile:73-77`): `verify`, `cargo test --workspace`,
    the Kotlin bindings, `./gradlew testDebugUnitTest`. The only `schedule:` trigger today is in
    `.github/workflows/security.yml:24-25`.
21. **Spec citations opened and confirmed** in discovery
    `beta/drystone-spec/part-2-certifiable-design.md`: §11.9 heading at 2344, commit ordering at
    2354; §11.6 at 2148 with the quoted sentence on line 2160 and the hot-N ceiling on 2181; §6.7
    P-push at 782; P2:754, P2:822, P2:824 as quoted; section headings 6.5.1 (694), 6.6.1 (722),
    6.6.4 (756), 6.6.5 (760), 6.8.1 (808), 6.8.4 (844), 6.9.2 (894), 6.10.4 (936), 6.11.2 (958).
    True-up T-6-12 at `proposed-changes-2026-10-implementation-trueup.md:107,778,1225`.
22. **What does not exist yet and is assumed by tasks below**: `harness/` (0 files), `bin/croft-peer`
    (only `bin/croft-arc`), any ring or device-Group type in `core/`, `ports/` or `ffi/` (0 hits
    for `device.group|DeviceGroup|self.ring`), any release workflow. Each is built by a named
    sibling task, and each dependent field below cites a discovery task.

Not observed live: every failure behaviour of iroh-gossip, openmls and Android named in the
Grounding blocks is taken from source, runbooks or the earlier review sweeps, not re-run here.

## Documentation Impact

Reverse search run 2026-12-21 over croft (excluding `target/`, `build/`, `plans/`), croft
`plans/`, and discovery `alpha/plans` + `beta/drystone-spec`; counts are files with a hit.
`outbox` 0 / 2 / 7; `Hold\b` 1 / 2 / 6; `lapsed` 6 / 2 / 10 (croft hits are prose, "silently
lapsed", no type); `verify_integrity` 0 / 1 / 0; `croft-peer` 0 / 3 / 2; `reconcil` 12 / 4 / 46;
`negentropy|rbsr` 0 / 1 / 17; `mdns|NsdManager` 0 / 1 / 8; `take-back` 0 / 3 / 2;
`primary.device` 0 / 1 / 4; `re-sealed` 0 / 1 / 4; `croft-social-v` 0 / 4 / 1;
`ArtifactKind::Commit|key refresh` 0 / 1 / 4; `Offer\b` 7 / 1 / 1 (all `RecordOffer` and the
record offer); `PairingRecord` 0 / 1 / 1.

- `core/social-tree-core/WIRE-REGISTER.md` — the reconciliation key and any changed index
  (M1.9b), the commit frame kind (M1.11a), the reconciliation wire fingerprint (M1.13d), the
  `Hold` table and its version byte (M1.8).
- discovery `alpha/experiments/SPEC-DIVERGENCE-REGISTER.md` — the late-record divergence row,
  filed in M1.9a and closed in M1.9c. A discovery PR of its own.
- `docs/ENFORCEMENT-SCENARIOS.md` — new rows for every refusal this plan adds: a full slot, a
  queue at its bound (M1.3d), a removed peer (M2.7b). The file's walker today covers
  `call-core` and the calling app only (`RUST:` pins are relative to `core/call-core`); whether
  it widens or the social side gets its own matrix is D10.
- `docs/PLATFORM-POSTURE.md` — the posture strings and the measured table (M4.3b). The same
  file's Measured tables are where the real-constraints plan records its results, and D3 reads
  them there.
- `ops/RUNBOOK-s2-two-device-sealed-chat.md` — line 275-278 ("the swarm does not survive a
  restart") becomes false at M2.1 and is rewritten there; rungs 8-10 (M4.2), the hotspot rung
  (M4.8), the multi-day rung (M4.5), seven on the desk (M4.6); the first release run (M2.6).
- `CLAUDE.md` (croft) — the status paragraph says sealed chat needs a re-exchanged pairing code
  after restart and that rung 7 is not built; updated in the task that makes each false (M2.1;
  M1.5e for the departure-against-ban half only, and the paragraph keeps saying that dormancy,
  re-entry and any token return not run are not built), in the same commit (gate G2).
- `CHANGELOG.md` — `[Unreleased]` entries written on the branch by M1.16, M2.1, M2.7, M2.6,
  M4.3a, M4.7 (workspace `CHANGELOGS.md`).
- `TODO.md` — rows for M1, M2, M4 as each opens (parent task M0.7); the E128 and
  backgrounded-phone rows (`TODO.md:31-37`) are touched by MH.8 and M4.3, not here.
- `ffi/src/session.rs` doc comments at `:766-777` ("an acknowledgement that this transport will
  never send") become false at M1.15c and are rewritten there.
- `ports/transport-iroh/src/record.rs:13-27` module doc ("there is no fetcher") — M1.12d, only
  if D6 finds a fetcher is needed.
- discovery `beta/drystone-spec/` retag list — P2:822 and P2:824 are added by the application
  pass, which is work of the `drystone-apply` feature and sits outside the twelve plans of the
  family (the spec-proposals plan writes proposals and has no task that applies them; the parent
  names the pass). Not by this plan; M1.13d supplies the evidence line.
- New files: an ADR for commit carriage (M1.11a), one for the two-party reconciliation protocol
  (M1.13a), one for the peer driver (M1.3c). No number is named here: each takes the next free number at write time. `docs/adr` holds
  0001-0004 today and ADR-0005 belongs to the ACCEPTED session-state plan (`core/account-core`).
- `.claude/DEPLOYED.md` (CroftC) — generated, never hand-edited; regenerated at M2.6 and M4.7.
- `.claude/SHARED-CODE.md` (CroftC) — a register row and a TODO if M1.13a ports the reconciler
  from discovery `alpha/experiments/croft-chat/croft-chat/src/anti_entropy.rs` instead of writing
  it fresh (D7 decides); the row is written by M1.13a, the task that makes the copy.
- croft `README.md:87`, `CLAUDE.md:74`, `android/settings.gradle.kts:25`,
  `android/social/build.gradle.kts:1` — "dev-only" stops being true at the first social release;
  corrected in M2.6a (handed over by the release-path plan's Documentation Impact).

## Delivery shape

- **Worktree.** `worktrees/drystone-apply` is the planning claim. The build takes its own
  worktree, `worktrees/delivery-engine/croft` on `claude/delivery-engine`, created when M1.9a
  starts (decided by agent; no worktree was named before).
- **PRs.** One PR per lettered part or unsplit task, each a merge commit into croft `main`
  (`gh pr merge --merge --subject 'land: …'`), opened without asking, merged on the owner's word.
  Discovery edits (the register row, retag evidence) are separate discovery PRs.
- **Merge order.** The order of the task list. Nothing in M2 merges before the M1 exit; nothing
  in M4 before `croft-social-v0.1.0`.
- **Gates.** Local: `make gate` with
  `PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"` (bare `cargo` on this
  laptop is Homebrew's). CI: `core-purity`, `ports-and-ffi`, `shell-apple`, `gate`,
  `security / deps`, `security / secrets`, plus the test-rig plan's all-helpers-off gate once
  MH.6 lands. A new dependency (an mDNS crate at M2.1b) goes through `SUPPLY-CHAIN.md` first.
- **Mutation audits** (M1.9c, M1.3e) run in a detached scratch worktree with no shared
  `CARGO_TARGET_DIR`, after the green state is committed.
- **Device runs** (M2.6, M2.7d, all of M4): a `testbed--<resource>` claim, then
  `bash .claude/bin/device-queue.sh --have samsung`; re-sign-in is step 0; never
  `adb install -r` over a released APK. The Pixel is borrowed and is the only cellular device.
- **Releases** (M2.6, M4.7) are external writes: the release-path plan's dry-run tag first, in
  the form `croft-social-dry-v<versionName>-rc.<N>` (N counting up, never reused), then the real
  tag, then the APK's certificate digest read back before anyone installs.
- **Calendar.** M4.5's real-time run needs dates the owner agrees. M4.4 needs the borrowed
  Pixel; its relay leg is no longer in this plan (Open Questions 4).
- **Unattended jobs.** The scale sweep (M1.6) runs on the scheduled trigger MH.6 adds, in CI.
- **Rollback.** Before M2.6 nothing is published: revert the merge commit. The `Hold` table and
  any index change are versioned (M1.8), so a store written by a newer build is refused by an
  older one with words, never opened as empty. After a release, rollback is a new release; an
  installed APK is not downgraded in place.

## Concurrency Map

All tasks sequential: each task reads what the one before it wrote, and `ffi/src/session.rs` is
in the write-set of most parts of M1 and M2. The one qualified exception is M1.10, which writes a single
new test file and may be done at any point before M1.11.

## Phases

The milestones and tasks below are this plan's phases. A task is a phase; a lettered part
(M1.9a) is a phase split out of a task whose honest write-set is over three files. Each carries
a *Phase fields* block added in Pass 1. Scenario names are fixed here; where a scenario's file
path and command depend on the harness the test-rig plan builds, the field cites D1.
Discovery tasks D1-D11 here are this plan's; another plan's are cited with its name ("test-rig
D3").

**Scenario events the rig cannot yet execute.** The test-rig plan's rule is that a missing
event executor is built by the task that first needs it. This plan owns the executors its own
tasks introduce: the part that adds a scenario also adds, in the harness crate, any executor
that scenario needs and D1 lists as missing, and counts it in its write-set (splitting if that
passes three files).

**Who owns what in `android/social`** (one rule, stated identically in every plan of the family
that writes the module): The social-app plan owns layout, wording and composables. The sibling
task owns the engine call, the FFI surface and the journey test. Where both touch one Kotlin
file, the sibling's wiring lands first and the social-app task follows. Here that covers M1.16,
M2.7c and M4.3a.

### Phase 0 — Discovery (no production code)

Each item is run at the point named, its answer written into Verified Assumptions, and the
tasks that cite it re-read before they start.

- [ ] **D1: Where does a scenario live and how is one run at T1 and at T2?** *When:* at MH
  exit. *Probe:* read `harness/` and its `HARNESS.md` as the test-rig plan left them; record the
  directory, the naming rule, the command for one scenario at each tier, the name of the
  all-helpers-off gate, and (from test-rig D1) which scenario events have no executor yet. *Success:* every scenario named in this plan has a path and a command.
  *Disposition:* throwaway (reading only).
- [ ] **D2: What exactly are the status words?** *When:* after the spec-proposals plan's M0.1
  is walked and the application pass (the `drystone-apply` feature's, outside the family) has
  applied it. *Probe:* read the applied proposals document; list the set of status
  values, the evidence each requires, and the primary-device fact's shape. *Success:* a closed
  list the `chat-core` status type matches one to one; any word in this plan that is not on it
  is corrected. *Disposition:* throwaway.
- [ ] **D3: What did MR measure?** *When:* at MR exit, and re-read at M1.3c, M2.1b and M4.8.
  *Probe:* read the real-constraints plan's results where it records them, the Measured tables
  in `docs/PLATFORM-POSTURE.md` (with `ops/RUNBOOK-real-constraints.md` for the runs behind
  them): the wake model (MR.1, MR.3), the connect-and-sync window (MR.2), background behaviour
  of local announcement (MR.4), the hotspot (MR.5).
  *Success:* numbers with their postures, written here. *Disposition:* throwaway.
- [ ] **D4: Who keeps the commits an absent client missed, and in what order are they drained?**
  *When:* inside M1.11, before M1.11d. *Probe:* with M1.10's table in hand, write the design:
  where commits are retained (a store table, and whose), for how long, and how a returning
  client asks for them when no meer exists. *Success:* an ADR section a test can be written
  against; the retention-duty question stays out of scope as the plan says. *Disposition:*
  promote (the design becomes M1.11d).
- [ ] **D5: Can one iroh endpoint carry several gossip topics, and one stream protocol beside
  gossip?** *When:* before M1.12b. *Probe:* read iroh-gossip 0.101 and iroh 1.1 source in the
  cargo registry for multi-topic subscribe and for adding an ALPN to a running endpoint; a
  loopback test if the source is not conclusive. *Success:* yes or no for each, with file:line.
  *Disposition:* keep-as-fixture if a test is written.
- [ ] **D6: How big is a group record at N=3 and N=7?** *When:* before M1.12d. *Probe:* extend
  the existing `ffi/examples/measure_artifacts.rs` run to seven members; compare with the
  4096-byte ceiling. *Success:* two numbers; if seven fits, M1.12d is a pinned refusal and no
  fetcher is written. *Disposition:* keep-as-fixture.
- [ ] **D7: The reconciliation protocol's own probe** (the task text's "its own probe first").
  *When:* first step of M1.13. *Probe:* read discovery `beta/impl/drystone-design/rbsr-construction.md`
  and `alpha/experiments/croft-chat/croft-chat/src/anti_entropy.rs`; decide where the pure
  reconciler lives (recommendation: a module of `social-tree-core`, which owns the fold and the
  key), what carries the rounds (a two-party stream per D5), and how the bytes are protected.
  *Success:* an ADR; the write-sets of M1.13a-c confirmed or corrected. *Disposition:* promote.
- [ ] **D8: How is one persona with several clients represented in the client today?** *When:*
  before M1.15a and M1.5a. *Probe:* read the credential resolver path
  (`ports/store-redb/src/fold_derived.rs:285-290`) and the applied M0.1 text; state whether the
  ring needs a new fact type before the identity-and-pairing plan's M3.1 or can be expressed with what
  exists. The persona-identity plan runs this probe once as its IF.D2 and this plan cites the
  result as "persona-identity IF.D2"; D8 is run here only if IF.D2 has not been when M1.15a is
  reached, and then its answer is handed to that plan. *Success:* a yes/no and the type named.
  *Disposition:* throwaway.
- [ ] **D9: A stable port and local announcement, as the libraries actually offer them.**
  *When:* before M2.1. *Probe:* read iroh 1.1's endpoint builder for binding a fixed port and
  what happens when it is taken; evaluate a Rust mDNS crate against Android's own NSD (which
  needs a shell-side port and a multicast permission), using D3's background finding.
  *Success:* the bind call named; the announcement mechanism chosen with its reason and, if a
  crate, its `SUPPLY-CHAIN.md` check. *Disposition:* throwaway.
- [ ] **D10: Where do the social side's refusals get pinned?** *When:* before M1.3d. *Probe:*
  read `docs/ENFORCEMENT-SCENARIOS.md` and its two walkers. *Success:* either the matrix widens
  with a third pin kind or a social matrix file is named. *Disposition:* throwaway.
- [ ] **D11: What does `android/social` look like when M1.16 starts?** *When:* before M1.16.
  *Probe:* read the module as the social-app plan's A1 left it (or did not). *Success:* the
  Kotlin files and the journey test M1.16, M2.7c and M4.3a write to, by name. *Disposition:*
  throwaway.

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

**Tasks.** In this order; the first five (M1.9 to M1.13) are structural prerequisites (plan
decision 24), each RED-first. Decision 24's group also names M1.16; it sits later in the list
because it depends on M1.3 and M1.15, and it is still a prerequisite of the first phone run.
- [ ] **M1.9 The acceptance rule for a late record (plan decision 14; first task).** *Probe:*
  RED-first on the fold: a dataplane record below its device's high-water mark is accepted when
  its signature verifies and that slot is empty; governance facts keep strict order. Decide the
  reconciliation key in the same task: `(group, device, lamport)` or a per-group sequence, since
  one counter per device across groups leaves gaps a reconciler cannot tell from loss. The
  session stops treating the refusal as fatal for dataplane records (`ffi/src/session.rs:1014`).
  Record the divergence in SPEC-DIVERGENCE-REGISTER until it lands. *Success:* message 6 then
  message 5 both fold, in T1 and T2; a replayed 5 into a full slot is refused; a governance fact
  out of order is still refused; mutation audit on the rule; `Verified (rung A, loopback)`.
  *Gates:* MH exit, meaning the rig with the invariants checkable today (no duplicate delivery,
  fold determinism); the invariants about code M1 builds are added by the M1 tasks that build
  it (Open Questions 16, answered).
  *Phase fields (Pass 1).* Split in three; the honest write-set is over three files.
  - **M1.9a The divergence row, filed first.** **Call chain:** none (a document). **Wiring
    test:** none; the check that it is connected is discovery's `build + broken-ref gate` and
    the row's own pointer to this task. **Depends on:** parent ACCEPTED (Open Questions 15, answered: building waits). **Write-set:** discovery
    `alpha/experiments/SPEC-DIVERGENCE-REGISTER.md`. **Risks:** the row outlives the fix; M1.9c
    closes it. **Done when:** the register names `update.rs:1422-1431` as diverging from §11.9
    (delivery must not be relied on for order); verification: the discovery PR's gate.
    **Validation:** narrow.
  - **M1.9b The rule and the key, in the core and the store.** **Call chain:**
    `Session::receive_sealed` (`ffi/src/session.rs:823`) → `self.fold.ingest` → the store's live
    fold, which assembles `FoldContext` (`ports/store-redb/src/fold_derived.rs:299-399`) →
    `social_tree_core::update::evaluate` (`update.rs:1373`) → the lamport check
    (`update.rs:1422-1431`), which becomes: governance facts as today; a dataplane record below
    the mark is admitted when its `(key)` slot is empty. **Wiring test:** in the store, through
    its public ingest: `a_late_dataplane_record_is_admitted_into_an_empty_slot` (RED today:
    `LamportViolation`), with `adversarial_lamport_collision` restated as "a second record for an
    occupied slot is refused" and `a_governance_fact_below_the_mark_is_still_refused`.
    **Depends on:** M1.9a; MH exit as the owner's answer defines it (the rig with the invariants
    checkable today; Open Questions 16). **Write-set:** (1) `FoldContext` and its five construction
    sites as one compile unit (Verified Assumptions 2: `update.rs`, `fold_derived.rs`,
    `fold_pins.rs`, `tests/common/mod.rs`, `keylayer-openmls/tests/fold_harness/mod.rs`);
    (2) `ports/store-redb/src/tests_stage7.rs`; (3) `core/social-tree-core/WIRE-REGISTER.md`
    for the key decision. If the key becomes per-group, `tables.rs` joins and this part splits
    again before it starts. **Risks:** the rebuild path already passes `None` for the mark
    (`fold_derived.rs:1159`), so live fold and rebuild may already disagree on a late record;
    the first RED test should show which. A slot test keyed on `(device, lamport)` alone cannot
    tell a gap from a record sent to another group (Verified Assumptions 3). **Done when:** a
    store that has device D's record 6 admits D's record 5 and refuses a different record 5;
    verification: `cargo test -p store-redb late_dataplane` and
    `cargo test -p social-tree-core --test fold_pins`. **Validation:** narrow.
  - **M1.9c The session stops dropping it; scenario; mutation audit.** **Call chain:** swarm
    frame → `GossipLink` → shell → `ChatSession::receive_sealed` (`ffi/src/lib.rs:549`) →
    `Session::receive_sealed` → timeline reload (`session.rs:852-855`); and `accept_record`
    (`session.rs:705`) with `fold_refusal_is_fatal` (`:1009`) no longer classing a dataplane
    lamport refusal as fatal. **Wiring test:** `ffi/tests/sealed_timeline_pins.rs`
    `message_six_then_five_both_land_in_the_timeline` (RED today: the second returns `false`);
    scenario `late-record` at T1 and T2 with its inverted twin (path per D1). **Depends on:**
    M1.9b; D1. **Write-set:** `ffi/src/session.rs` (with its inline test
    `every_fold_refusal_is_fatal_today`, restated); `ffi/tests/sealed_timeline_pins.rs`; the
    scenario file (D1). The register row is closed in the same discovery PR that records the
    result. **Risks:** a late record changes a timeline a person has already read; the projection
    must place it by `merge_cmp`, not append it. **Done when:** two sessions exchange 6 then 5
    and both timelines show both, in order; a replayed 5 and an out-of-order governance fact are
    refused with words; verification:
    `cargo test -p croft-ffi --test sealed_timeline_pins` and the D1 command for `late-record`
    at both tiers; `cargo mutants -p social-tree-core -f core/social-tree-core/src/update.rs`
    with every survivor triaged in the Execution Log. **Validation:** moderate.
- [ ] **M1.10 The MLS probe.** *Probe:* one test before `Hold` is shaped: seal, advance the epoch
  and the ratchet, open late and out of order; record what opens. This turns "the epoch window"
  from a library default the review saw reported (out-of-order tolerance 5, forward distance
  1000, past epochs 0 at openmls 0.8.1) into a recorded fact. *Success:* a table in the Review
  Log; `Verified (rung A)`. *Gates:* none.
  *Phase fields (Pass 1).* **Call chain:** test → `OpenMlsKeyLayer::seal`
  (`ports/keylayer-openmls/src/lib.rs:379`) and `open` (`:398`) → openmls `process_message`. No
  production code changes. **Wiring test:** the probe is the test:
  `ports/keylayer-openmls/tests/epoch_window_probe.rs`, asserting what it observed so a library
  bump that changes the window fails. What catches the result being unconnected: M1.3 and M1.14
  cite the table by row. The same probe answers test-rig D3 ("what does a stale seal look like
  to the session"): one test file and one table serve both plans, whichever starts first writes
  it, and the other cites it. **Depends on:** nothing in code; the parent ACCEPTED (Open Questions 15, answered: a probe
  test is building, and building waits). **Write-set:**
  `ports/keylayer-openmls/tests/epoch_window_probe.rs` (new). **Risks:** the numbers the review
  reported are library defaults read from source, not run. **Done when:** the table (messages
  skipped, generations ahead, epochs back: opens or refuses) is in Verified Assumptions and the
  Execution Log; verification: `cargo test -p keylayer-openmls --test epoch_window_probe`.
  **Validation:** narrow. Decided by agent: the table goes to the Execution Log and Verified
  Assumptions, because the Review Log holds only the passes; the task's "Review Log" wording is
  read that way. *Disposition:* keep-as-fixture.
- [ ] **M1.11 Carriage for MLS commits and key refresh.** *Probe:* ordinary commits have no way to
  travel (`invite` returns only the Welcome; the gossip frame has three kinds; `open` rejects
  non-application messages). Design and build it, including how a returning client drains the
  commits it missed with no meer (§11.6:2160: "a mechanism no experiment has exercised") and the
  24 h refresh cadence. *Success:* a client absent across N refreshes returns and reads new
  traffic, T1 and T2. *Gates:* M1.10.
  *Phase fields (Pass 1).* Split in four.
  - **M1.11a The design and the frame kind.** **Call chain:** `frame::encode`/`decode`
    (`ports/transport-iroh/src/frame.rs:98,122`) gains a fourth `ArtifactKind`; `ArtifactBox`
    (`ffi/src/link.rs:51,221-223`) mirrors it. **Wiring test:**
    `ports/transport-iroh/tests/frame_pins.rs` round trip for the new kind, RED today
    (`UnknownKind`). **Depends on:** M1.10. **Write-set:** `ports/transport-iroh/src/frame.rs`
    with `tests/frame_pins.rs` and `ffi/src/link.rs` (the mirror is test-enforced, one unit);
    the ADR for commit carriage; `core/social-tree-core/WIRE-REGISTER.md`. **Risks:** an older
    build refuses the new kind with `UnknownKind`; say so in the ADR. **Done when:** a commit
    frame round-trips and an old decoder's refusal is pinned; verification:
    `cargo test -p transport-iroh --test frame_pins`. **Validation:** narrow.
  - **M1.11b The key layer makes and takes ordinary commits.** **Call chain:**
    `Session` → `OpenMlsKeyLayer` new commit and refresh methods beside `stage_commit`
    (`lib.rs:435`) and `merge_staged_commit` (`:505`), which serve admission only today.
    **Wiring test:** `ports/keylayer-openmls/tests/loopback_e2e.rs`
    `a_key_refresh_by_one_member_is_applied_by_the_other_and_traffic_still_opens`.
    **Depends on:** M1.11a. **Write-set:** `ports/keylayer-openmls/src/lib.rs`;
    `ports/keylayer-openmls/tests/loopback_e2e.rs`;
    `core/social-tree-core/src/ports/keylayer.rs` if the port grows. **Risks:** commit order is
    required (§11.9, line 2354) where history order is not. **Done when:** two key layers
    advance an epoch by a refresh and both open new traffic; verification:
    `cargo test -p keylayer-openmls --test loopback_e2e`. **Validation:** narrow.
  - **M1.11c Commits cross the session and the link.** **Call chain:** `GossipLink` receive →
    `ArtifactBox::Commit` → `ChatSession` → `Session` → key layer; and the reverse for sending.
    **Wiring test:** `ffi/tests/session_pins.rs`
    `a_refresh_on_one_session_reaches_the_other_through_the_frame`. **Depends on:** M1.11b.
    **Write-set:** `ffi/src/session.rs`; `ffi/src/lib.rs`; `ffi/tests/session_pins.rs`. The
    Kotlin `when` over `ArtifactBox` (`SocialSurface.kt:204`, `GossipWiringTest.kt:104-106`) must
    gain the arm in the same PR or the Android build breaks; it counts with `lib.rs` as the
    binding unit. **Risks:** four files if the Kotlin arm is not trivial; split then. **Done
    when:** a refresh on one session is applied on the other and the next sealed message opens;
    verification: `cargo test -p croft-ffi --test session_pins` and `make gate`.
    **Validation:** moderate.
  - **M1.11d The returning client drains what it missed; the 24 h cadence.** **Call chain,
    Write-set:** not answerable from today's code; D4 writes the design and this part's fields
    are filled from it before it starts. The cadence is data computed from a clock parameter
    (the test-rig plan's M1.2), never a timer in a core. **Wiring test:** scenario
    `absent-across-refreshes` at T1 and T2 (path per D1), RED until this part lands.
    **Depends on:** M1.11c; D4; D1. **Risks:** this is the mechanism the spec says no experiment
    has exercised; expect D4 to change the task. **Done when:** a client absent across N
    refreshes returns and reads new traffic at both tiers; verification: the D1 command.
    **Validation:** moderate.
- [ ] **M1.12 More than one group per identity.** *Probe:* the client holds one MLS group and one
  iroh endpoint per identity (`keylayer-openmls/src/lib.rs:64-71,596-599`;
  `ffi/src/link.rs:91-113`); the ladder needs a pair, a device-Group and a group of seven at
  once. Also: the 4096-byte gossip ceiling with no fetcher for larger records
  (`record.rs:13-27`), and the session's hard-coded `Standing::Seated` / `fork: None`
  (`ffi/src/session.rs:463,476`), which keeps any fork off every screen. *Success:* one client in
  three groups at once in T2; an oversized record is fetched or refused with a reason; a
  contested state reaches the projection. *Gates:* M1.9.
  *Phase fields (Pass 1).* Split in five.
  - **M1.12a Several MLS groups in one key layer.** **Call chain:** `Session::open`
    (`ffi/src/session.rs:127`) → `OpenMlsKeyLayer::load_group` (`lib.rs:596`), which today takes
    the first stored id; `group: Option<MlsGroup>` (`lib.rs:64-71`) becomes a map keyed by group
    id, and `seal`/`open` take the group. **Wiring test:**
    `ports/keylayer-openmls/tests/restart_pins.rs`
    `three_groups_survive_a_restart_and_each_opens_its_own_traffic`. **Depends on:** M1.9.
    **Write-set:** `ports/keylayer-openmls/src/lib.rs`; `tests/restart_pins.rs`;
    `core/social-tree-core/src/ports/keylayer.rs` if the port's signatures change. **Risks:**
    every caller of `seal`/`open` changes; the compiler lists them. **Done when:** as the test
    name says; verification: `cargo test -p keylayer-openmls --test restart_pins`.
    **Validation:** narrow.
  - **M1.12b Several topics on one endpoint.** **Call chain:** `GossipLink::start`
    (`ffi/src/link.rs:91-113`) → `GossipTransport::start` (`transport.rs:112-195`), one topic
    today. **Wiring test:** `ports/transport-iroh/tests/loopback_gossip.rs`
    `one_endpoint_carries_two_topics_without_cross_delivery`. **Depends on:** D5. **Write-set:**
    `ports/transport-iroh/src/transport.rs`; `ffi/src/link.rs`;
    `ports/transport-iroh/tests/loopback_gossip.rs`. **Risks:** if D5 says no, this becomes one
    endpoint per group and the stable-port work in M2.1 changes with it. **Done when:** as the
    test name says; verification: `cargo test -p transport-iroh --test loopback_gossip`.
    **Validation:** narrow.
  - **M1.12c The session routes by group.** **Call chain:** `ChatSession::receive_sealed` →
    `Session` → the key layer and fold for that frame's group. **Wiring test:**
    `ffi/tests/session_pins.rs` `one_session_in_three_groups_keeps_three_timelines`; scenario
    `three-groups` at T2 (D1); T2 only, the stated reason plan decision 31 asks for being that
    several topics on one endpoint is transport behaviour the in-process tier does not model.
    **Depends on:** M1.12a, M1.12b; D1. **Write-set:**
    `ffi/src/session.rs`; `ffi/tests/session_pins.rs`; the scenario file. **Risks:** the frame
    carries no group id today; if routing needs one, the frame changes and M1.11a's register
    entry is revised. **Done when:** one client sits in a pair, a ring and a group of seven at
    once at T2; verification: the D1 command and `cargo test -p croft-ffi --test session_pins`.
    **Validation:** moderate.
  - **M1.12d A record over the ceiling.** **Call chain:** `Session::read_record` /
    `accept_record` (`session.rs:595,705`) → `transport_iroh::record` (`record.rs:52`).
    **Wiring test:** `ports/transport-iroh/tests/record_pins.rs`, a seven-member record: fetched,
    or refused with the sentence a person reads. **Depends on:** D6. **Write-set:** decided by
    D6: if seven fits, `tests/record_pins.rs` only; if not, `record.rs`, `session.rs` and the
    test, with a fetcher. **Risks:** a fetcher is a new wire exchange; it would need its own
    ADR. **Done when:** a seven-member group forms, or is refused with the reason;
    verification: `cargo test -p transport-iroh --test record_pins`. **Validation:** narrow.
  - **M1.12e A contested state reaches the screen's data.** **Call chain:** `Session::snapshot`
    (`session.rs:423-478`) → `chat_core::project` → `ChatView`; `Standing::Seated` (`:463`) and
    `fork: None` (`:476`) are replaced by what the fold's projection reports. **Wiring test:**
    `ffi/tests/session_pins.rs` `a_mutual_expulsion_reaches_the_view_as_contested`.
    **Depends on:** M1.12c. **Write-set:** `ffi/src/session.rs`;
    `core/chat-core/src/project.rs`; `ffi/tests/session_pins.rs`. **Risks:** the Android
    renderer (`Rendering.kt`) has never drawn a fork; M1.16 or the social-app plan's A2 must.
    **Done when:** a fold holding a CONTESTED entry yields a view that says so; verification:
    `cargo test -p croft-ffi --test session_pins`. **Validation:** narrow.
- [ ] **M1.13 History reconciliation between two clients (was M2.3; plan decisions 15, 22).**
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
  *Phase fields (Pass 1).* Split in four; D7 runs first and may correct these.
  - **M1.13a The pure reconciler over M1.9's key.** **Call chain:** none into a shell yet; the
    functions are called by M1.13c. **Wiring test:** none in this part, said plainly: it is a
    pure module with property tests (two sets, any divergence, converge shipping only the
    difference), and M1.13c's test is what proves it is called. **Depends on:** M1.9, M1.12; D7.
    **Write-set:** the reconciler module and its test, at the path D7 names; the ADR.
    **Risks:** built and unwired if M1.13c slips; the two parts land in consecutive PRs.
    **Done when:** the property test passes and fails when the fingerprint is weakened;
    verification: the test command D7 names. **Validation:** narrow.
  - **M1.13b The two-party carriage and its protection.** **Call chain:** `GossipTransport`
    (`transport.rs`) gains a stream beside gossip on the same endpoint (per D5), under the
    test-rig plan's transport seam (MH.3). **Wiring test:**
    `ports/transport-iroh/tests/loopback_gossip.rs`
    `two_endpoints_exchange_reconciliation_rounds_on_their_own_stream`. **Depends on:** M1.13a;
    D5; MH.3. **Write-set:** `ports/transport-iroh/src/transport.rs`; the loopback test;
    `core/social-tree-core/WIRE-REGISTER.md` (the fingerprint, `[gates-release]`). **Risks:**
    how the rounds are protected between two clients is decided here; an unprotected stream
    leaks which records each side holds. **Done when:** rounds cross between two endpoints and a
    stranger's stream is refused; verification: `cargo test -p transport-iroh`.
    **Validation:** moderate.
  - **M1.13c Reconcile on connect and on `NeighborUp`; accept on signature and fold only.**
    **Call chain:** `Event::NeighborUp` (`transport.rs:253`) → the peer driver (M1.3c's decision;
    until it exists, the session's caller) → reconciler → each returned record through
    `fold.ingest` exactly as a swarm record. **Wiring test:** `ffi/tests/session_pins.rs`
    `a_sibling_a_week_behind_catches_up_and_a_tampered_record_is_refused`. **Depends on:**
    M1.13b. **Write-set:** `ffi/src/session.rs`; `ffi/src/link.rs`; `ffi/tests/session_pins.rs`.
    **Risks:** governance must never ride this path (history only); the test offers a governance
    fact and asserts refusal. **Done when:** as the test name says, and the real pull is timed
    against the connect-and-sync window the real-constraints plan's MR.2 measured with a
    stand-in (one artifact each way): the time of a real reconciliation of a small range is
    recorded beside MR.2's number (D3), and if it does not fit the window the offer session's
    time box in M1.3c is revisited before M1.14; verification:
    `cargo test -p croft-ffi --test session_pins`. **Validation:** moderate.
  - **M1.13d The scenario, the ring-convergence invariant, and the evidence line.**
    **Changes:** the scenario; and, because M1.13 is the task that builds what it checks, the
    rig's ring-convergence invariant with its must-catch fixture (the owner's answer of
    2026-12-21, Open Questions 16): after reconciliation every client of one persona holds the
    same history, and a fixture in which one sibling is left a record short is caught.
    **Call chain:** scenario runner → peers → M1.13c; every scenario run → the rig's checker
    (test-rig MH.2) → the new invariant. **Wiring test:** scenario `ring-sibling-week-behind`
    at T1 and T2 with its inverted twin (D1); in the rig's invariant test file, one must-catch
    and one must-pass for ring convergence, RED until the invariant is added. **Depends on:**
    M1.13c; D1; test-rig MH.2 (the checker it joins). **Write-set:** the scenario file; the
    rig's checker with its invariant test (`harness/src/invariants.rs` and
    `harness/tests/invariants.rs` as the test-rig plan names them, one unit, confirmed by D1);
    the evidence line handed to the application pass for the retag list (a discovery PR; the
    pass is the `drystone-apply` feature's, not a task of the spec-proposals plan).
    **Risks:** a ring needs more than one client of one persona in a scenario; if D8 and the
    persona-identity plan's IF.4 put the ring type behind M1.15a, the scenario and the invariant
    use whatever M1.13 itself treats as a sibling, and say so. **Done when:** the scenario
    ships only the divergence (bytes asserted) at both tiers, and the must-catch fixture fails
    the run; verification: the D1 command and the rig's invariant test command (D1).
    **Validation:** moderate; `Verified (rung A, loopback)` is claimed only from T2.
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
  *Phase fields (Pass 1).* Split in five; M1.3e is in two steps since the walk answers.
  - **M1.3a Statuses and the hold in `chat-core`.** **Call chain:** `ChatSession::dispatch`
    (`ffi/src/lib.rs:479`) → `Session::dispatch` (`session.rs:263`) → `chat_core::update`
    (`update.rs:50`): `Intent::SendMessage` yields a held line and a hold effect in place of the
    bare `Effect::Send`. **Wiring test:** `ffi/tests/session_pins.rs`
    `a_send_with_no_peer_shows_held_not_sent` (RED today: no status exists). **Depends on:**
    M1.9, M1.10; D2. **Write-set:** `core/chat-core/src/model.rs`; `core/chat-core/src/update.rs`;
    `core/chat-core/src/view.rs`. **Risks:** the status type must be D2's closed list exactly;
    a status with no evidence behind it is the defect this plan exists to remove. **Done
    when:** the view of a fresh send reads `held`; verification:
    `cargo test -p chat-core` and `cargo test -p croft-ffi --test session_pins held`.
    **Validation:** narrow.
  - **M1.3b The `Hold` table.** **Call chain:** `Session::perform` (`session.rs:324`) →
    `store_redb::local` (new hold functions) → a new table in `tables.rs`. **Wiring test:**
    `ports/store-redb/tests/db_pins.rs`
    `a_hold_written_before_a_kill_is_read_back_after_reopen`. **Depends on:** M1.3a.
    **Write-set:** `ports/store-redb/src/local.rs`; `ports/store-redb/src/tables.rs`;
    `ports/store-redb/tests/db_pins.rs`. **Risks:** the row holds the signed plaintext
    envelope's hash and schedule, never sealed bytes; the envelope itself is already durable
    (`session.rs:371`). **Done when:** as the test name says; verification:
    `cargo test -p store-redb --test db_pins`. **Validation:** narrow.
  - **M1.3c The offer loop, written once.** **Call chain:** shell tick (time passed in) → peer
    driver → `Session` (what is due, from disk) → `GossipLink` (offer) → status change.
    **Wiring test:** `a_held_message_is_offered_when_a_neighbour_appears_and_not_before`, in the
    driver's own test file. **Depends on:** M1.3b; test-rig M2.2 (the binary it moves); D3 for the window.
    **Write-set:** the driver crate (manifest and source, one unit); `ffi/src/lib.rs` (its
    export) with `croft-peer`'s main moved onto the driver (the two callers of the driver, one
    unit; split as M1.3c-ii if the move is not mechanical); its test. *Decided by
    agent:* the loop lives in a Rust-side driver that owns both the session and the link, on the
    pattern of `ports/call-session`, because the two are joined only in Kotlin today (Verified
    Assumptions 7) and the loop would otherwise be written once per shell; recorded as an ADR.
    The test-rig plan builds `croft-peer` at M2.2 directly on the session and the link; this
    part moves `croft-peer` onto the driver, so the binary and the phone run one loop. Both
    plans say both halves (Open Questions 12, settled). **Risks:** the largest
    structural addition in M1. **Done when:** as the test name says, with the next offer time
    computed from the persisted last-exchange time after a restart; verification: the driver's
    `cargo test`. **Validation:** moderate.
  - **M1.3d Bounds, the refusal at a bound, and `lapsed`.** **Call chain:**
    `chat_core::update` on `SendMessage` at a bound → a refusal the view words; on window end →
    `lapsed` on the author's line. **Wiring test:** `ffi/tests/session_pins.rs`
    `a_full_queue_refuses_with_the_stated_reason_and_drops_nothing`. **Depends on:** M1.3c; the
    owner's default bounds (Open Questions 1); D10. **Write-set:** `core/chat-core/src/update.rs`;
    `ffi/tests/session_pins.rs`; the enforcement matrix file D10 names. **Risks:** a silent drop
    at a bound. **Done when:** as the test name says, and a message past its hold window reads
    `lapsed`; verification: `cargo test -p croft-ffi --test session_pins`. **Validation:** narrow.
  - **M1.3e B+1 on the rig; the queue's invariants; mutation audit.** Two steps, in order.
    - **M1.3e-i The invariants about the queue join the rig's checker** (the owner's answer of
      2026-12-21, Open Questions 16: the task that builds the code an invariant checks adds the
      invariant and its must-catch fixture). **Changes:** two invariants, each with one
      must-catch and one must-pass fixture. (1) *Every held message comes to rest in exactly
      one resting state, never two, never none.* This replaces the rig's first wording,
      "delivered or lapsed, never both, never neither", which the status words do not support:
      under the spec-proposals plan's M0.1 a message also rests at `received on another of
      <persona>'s devices` and at a group count, so a two-word rule would fail honest runs. The
      set of resting states is read from D2's closed list, never written here; at this step it
      holds the resting words that M1.3 can produce, and M1.15d widens it. (2) *No status is
      shown without its evidence*, for the words M1.3 introduces. **Call chain:** every
      scenario run → the rig's checker (test-rig MH.2) → the two invariants. **Wiring test:**
      the rig's invariant test file: a fixture whose held message ends with no resting state,
      one that ends with two, and one whose view shows a status with no evidence behind it are
      each caught; RED until the invariants are added. **Depends on:** M1.3d; D1, D2; test-rig
      MH.2. **Write-set:** the rig's checker with its invariant test
      (`harness/src/invariants.rs` and `harness/tests/invariants.rs` as the test-rig plan names
      them, one unit, confirmed by D1). **Risks:** a message still inside its hold window when
      a scenario ends is not at rest; the invariant is checked at the scenario's declared end
      of time, and a scenario that ends early says so. **Done when:** the three fixtures fail
      the run and the must-pass fixtures pass; verification: the rig's invariant test command
      (D1). **Validation:** narrow.
    - **M1.3e-ii The scenarios and the audit.** **Wiring test:** scenarios `pair-absence-year`
      (held 365 simulated days under D3's wake model, delivered on return or lapsed with the
      author told), `queue-survives-kill`, `queue-full`, each with an inverted twin, at T1 and
      T2 (D1). **Depends on:** M1.3e-i; D1, D3. **Write-set:** the scenario files (three; if
      D1's layout makes them more, split). **Done when:** all pass and all twins fail, under
      the checker of M1.3e-i; verification: the D1 commands, and
      `cargo mutants -p chat-core -f core/chat-core/src/update.rs` with survivors triaged.
      **Validation:** moderate; delivery `Verified (rung A, loopback)` from T2, the year
      `Modeled`.
- [ ] **M1.14 The re-sealed push.** *Probe:* a second delivery technique beside reconciliation:
  when a peer appears, the held record is sealed under the **current** epoch and pushed once.
  It feeds the same acceptance rule (M1.9) and the same statuses. The delivery layer is a small
  set of techniques selected by need, declared on the profile (M0.4). *Success:* a push inside a
  single short wake window delivers where a multi-round reconciliation would not have finished;
  a push and a later reconciliation of the same record deliver it exactly once. *Gates:* M1.3.
  *Phase fields (Pass 1).* **Call chain:** `NeighborUp` → peer driver (M1.3c) → `Session`:
  the held envelope is sealed under the current epoch (`seal`, `session.rs:541`) and offered
  once; the receiver's path is `receive_sealed` and M1.9's rule, unchanged. **Wiring test:**
  `ffi/tests/sealed_timeline_pins.rs`
  `a_held_record_sealed_before_an_epoch_change_is_pushed_under_the_new_epoch_and_delivered_once`;
  scenario `push-then-reconcile` (D1). **Depends on:** M1.3; M1.10's table; M1.13 for the
  exactly-once half; D1. **Write-set (M1.14a, the code):** the driver source; `ffi/src/session.rs`;
  `ffi/tests/sealed_timeline_pins.rs`. **M1.14b, the scenarios:** `push-then-reconcile`, and the
  test-rig plan's MH.1 stale-seal scenario re-pointed, not deleted: before this task it asserts
  "a stale seal is an undelivered message"; after it, a record held across an epoch change is
  re-sealed and delivered, and a seal that really is stale is still refused. This plan owns that
  re-pointing; **Depends on:** M1.14a, test-rig MH.1, D1; **Write-set:** the two scenario files. **Risks:** exactly-once rests on
  M1.9's slot rule, not on dedup. **Done when:** a push inside one short window delivers, and a
  later reconciliation of the same record adds nothing; verification:
  `cargo test -p croft-ffi --test sealed_timeline_pins` and the D1 command.
  **Validation:** moderate.
- [ ] **M1.15 Acknowledgement and the primary-device rule.** *Probe:* build M0.1's evidence: the
  primary-device fact and opt-in in the ring; a non-primary acknowledgement shown as its own
  status; the primary's implicit acknowledgement on its next connection to the author; the
  per-member count for a group. *Success:* a scenario where only the author's own tablet has the
  message never reads `delivered to <persona>`; one where only the recipient's tablet has it reads
  `received on another of <persona>'s devices`; the count is right at seven with two absent. (The
  words are the spec-proposals plan's M0.1, pending its walk; D2 confirms them.) *Gates:* M1.13, M0.1.
  *Phase fields (Pass 1).* Split in three, with a fourth part (M1.15d) added by the walk
  answers.
  - **M1.15a The primary-device fact and the opt-in.** **Call chain, Write-set:** not answerable
    today: no ring type exists in the client (Verified Assumptions 22) and the fact's shape is
    M0.1's. D8 and D2 fill these. What a ring is before signed credentials exist, and whether
    the primary-device fact is written into the spec and who states it, are design questions of
    the persona-identity plan (its IF.4; its questions 12 and 13), walked there. **Wiring test:** `ffi/tests/session_pins.rs`
    `a_ring_names_one_primary_and_a_second_claim_is_refused_or_supersedes`, RED until built.
    **Depends on:** M1.13; D2, D8 (persona-identity IF.D2); the persona-identity plan's IF.4 walked
    (its question 12). **Risks:** if D8 finds the ring needs the identity-and-pairing plan's
    M3.1 first, this part and M1.5a move behind it and the milestone order is the owner's to
    change (Open Questions 3, which is the persona-identity plan's question 12 and is answered
    there). **Done when:** a view names which of a persona's clients is
    primary; verification: `cargo test -p croft-ffi --test session_pins primary`.
    **Validation:** narrow.
  - **M1.15b Acknowledgement and the statuses built on it.** **Call chain:** receiver's
    `receive_sealed` → an acknowledgement record → author's fold → `chat_core::project` → status.
    **Wiring test:** `ffi/tests/session_pins.rs`
    `only_the_authors_own_tablet_has_it_never_reads_delivered` and
    `only_the_recipients_tablet_has_it_reads_received_on_another_device`. **Depends on:** M1.15a.
    **Write-set:** `core/chat-core/src/project.rs`; `ffi/src/session.rs`;
    `ffi/tests/session_pins.rs`; the acknowledgement's own type joins per D2 and splits this
    part if it is a new assertion type. **Risks:** an acknowledgement is itself a record that
    can be late or lost; status must degrade to the weaker word, never the stronger.
    **Done when:** as the two test names say; verification:
    `cargo test -p croft-ffi --test session_pins`. **Validation:** narrow.
  - **M1.15c The primary's implicit acknowledgement on connect; the group count.** **Call
    chain:** connection to the author → reconciliation start (M1.13c) carries the primary's
    high-water mark → author's status; `project` counts per member. **Wiring test:** scenario
    `seven-two-absent-count` and `primary-returns-implicit-ack` at T1 and T2 (D1).
    **Depends on:** M1.15b; D1. **Write-set:** `ffi/src/session.rs` (and its doc comment at
    `:766-777`, now false); `core/chat-core/src/project.rs`; the scenario files. **Done when:**
    the count reads five of seven with two absent; verification: the D1 commands.
    **Validation:** moderate.
  - **M1.15d The rig's invariants widened to the acknowledgement words** (added 2026-12-21 by
    the owner's answer, Open Questions 16). **Changes:** the two invariants of M1.3e-i now
    cover every status M1.15 built: the resting set gains the acknowledgement-based resting
    words on D2's list, and "no status without its evidence" checks each of them against the
    acknowledgement, the primary-device fact or the implicit acknowledgement it rests on.
    **Call chain:** every scenario run → the rig's checker → the widened invariants.
    **Wiring test:** the rig's invariant test file: a fixture that shows
    `delivered to <persona>` when only a non-primary device acknowledged is caught, and so is
    a count of five with four acknowledgements; RED until widened. **Depends on:** M1.15c; D1,
    D2. **Write-set:** the rig's checker with its invariant test (one unit, as in M1.3e-i).
    **Risks:** the stronger word shown on the weaker evidence is the exact defect M1.15 exists
    to prevent; the fixture must reach it through the view, not by building a view by hand.
    **Done when:** both fixtures fail the run and the scenarios of M1.15c pass under the
    widened checker; verification: the rig's invariant test command (D1). **Validation:**
    narrow.
- [ ] **M1.4 The three-state send surfaced, honestly.** *Probe:* `neighbour_count` becomes an
  input to `Offer`; swarm-empty is a state the shell must show (true-up decision 21). Gossip's
  active view is about five, so at seven a neighbour is not the recipient; `offered` says only
  what M0.1 lets it say. *Success:* a scenario with zero neighbours never reaches `offered`.
  *Gates:* M1.3.
  *Phase fields (Pass 1; split in two when the walk answers were applied).* **Call chain:**
  `GossipTransport::neighbour_count`
  (`transport.rs:324`) → peer driver → an intent carrying the count → `chat_core::update` →
  `offered` only when the count is above zero. **Wiring test:** the driver's test
  `with_zero_neighbours_a_held_message_never_reads_offered`; scenario `zero-neighbours` (D1).
  **Depends on:** M1.3. **Write-set (M1.4a, the code):** `core/chat-core/src/model.rs`;
  `core/chat-core/src/update.rs`; the driver's test. **M1.4b, the scenario and the
  invariant:** the `zero-neighbours` scenario file (named above but in no write-set until
  now), and the `offered` case of "no status without its evidence" with its must-catch fixture
  in the rig's checker (one unit, as in M1.3e-i; the owner's answer, Open Questions 16): a view
  that reads `offered` with a neighbour count of zero is caught. **Depends on (M1.4b):** M1.4a;
  D1. **Risks:** the name `Offer` already means
  a record offer in the transport (`RecordOffer`, `record.rs:52`). *Decided by agent:* the
  chat-core state and effect are named for the held message (`OfferHeld`), because two
  `Offer`s one crate apart will be confused. **Done when:** as the test name says;
  verification: the driver's `cargo test` and `cargo test -p chat-core`. **Validation:** narrow.
- [ ] **M1.16 The queue wired through `ffi` into `android/social`, with status strings.**
  *Probe:* no first-draft task did this. Minimal text status beside each message in M0.1's
  words, before any phone run; visual design later (the social-app plan). *Success:* a JVM journey test
  shows `held` then `delivered to <persona>` on the Android surface (M0.1's words, pending its
  walk). *Gates:* M1.3, M1.15.
  *Phase fields (Pass 1).* **Call chain:** `SocialActivity` → `SocialSurface`
  (`android/social/src/main/java/ing/croft/social/SocialSurface.kt`) → generated bindings →
  `ChatSession::view` (`ffi/src/lib.rs:485`) → the status on each line → `Rendering.kt`.
  **Wiring test:** `android/social/src/test/java/ing/croft/social/SocialJourneyTest.kt`
  `` `a message reads held, then delivered` ``, RED until the binding carries the status.
  **Depends on:** M1.3, M1.15; D11. **Write-set:** `ffi/src/lib.rs` (the view type);
  `Rendering.kt` with `SocialSurface.kt` (per D11); `SocialJourneyTest.kt`. **Risks:** the
  social-app plan rebuilds this module in place (its A1) and its A2 draws the same words. By
  the ownership rule in § Phases, M1.16 owns the binding, the status reaching `SocialSurface`
  and the journey test, and lands first; A2 owns how the words are laid out and follows (Open
  Questions 13, settled). D11 names the files as A1 left them. **Done when:** the JVM journey shows
  `held` then `delivered to <persona>`, in exactly the words D2 records; verification: `make bindings` then
  `cd android && ./gradlew :social:testDebugUnitTest --tests '*SocialJourneyTest*'`, then
  `make gate`. **Validation:** moderate; `CHANGELOG.md` `[Unreleased]` in the same PR.
- [ ] **M1.5 Self ring and group in T1 and T2 (B+2 … B+6, and the departure-against-ban half
  of B+7).** *Probe:* N=3 one persona (ring), N=7
  distinct personae. Governance: mutual expulsion → CONTESTED → fork projected as two lineages →
  each seat's follow rule (as walked in M0.3) picks one; the scenario asserts that bystanders
  see both and the subject is not offered "both"; departure against ban. Dormancy (proposed by
  a member's own clock and effected as a Group act, plan decision 21) and re-entry with a peer
  serving the group's state are not in M1: the owner moved them to later work on 2026-12-21
  (Open Questions 5), and their tasks are written when that work is scheduled. *Success:* every
  rung named here has a scenario passing and an inverted-invariant scenario failing, at T1 and
  at T2; the fork scenario ends with John in exactly the lineage his rule names. *Gates:* M1.12, M1.13,
  M0.3.
  *Phase fields (Pass 1).* Split by rung; every part is scenarios only, at T1 and T2, each
  with an inverted twin, paths and commands per D1. No production code is expected for a, b, c and e; a
  scenario that cannot pass without one stops and adds a task. M1.5d is the known exception: a
  seat's follow rule does not exist in code and no task builds it until M0.3 is walked (Open
  Questions 17).
  - **M1.5a B+2, the ring** (`ring-three-clients`, `ring-week-off`). **Depends on:** M1.13,
    M1.15; D8.
  - **M1.5b B+3 and B+4, seven form and three of seven are present** (`seven-form`,
    `three-of-seven`). **Depends on:** M1.12. B+3's persona-bound invite is the identity-and-pairing plan's
    M3.7; here formation uses today's invite, and the scenario says so.
  - **M1.5c B+5, partition and heal** (`four-three-split`). **Depends on:** MH.4.
  - **M1.5d B+6, mutual expulsion to fork to follow rule** (`mutual-expulsion-fork`, asserting
    bystanders see both lineages, the subject is not offered "both", and John ends in exactly
    the lineage his rule names). **Depends on:** M1.12e; the spec-proposals plan's M0.3, and the rule task that
    walk adds to this plan (Open Questions 17); without it the scenario can show the fork and
    both lineages but not "John ends in the lineage his rule names".
  - **M1.5e The departure-against-ban half of B+7** (`departure-vs-ban`): a member who leaves
    and a member who is banned end in different, named states, and neither is taken for the
    other. **Depends on:** M1.5d. Nothing here proposes or effects dormancy, and nothing
    re-enters: those two halves of B+7 left M1 by the owner's answer (Open Questions 5). Rung 7
    of the S2 runbook ("not built", croft `CLAUDE.md`) is the departure and token-return arc;
    if `departure-vs-ban` cannot pass without the token-return code, the standing rule of this
    task applies: the scenario stops and a task is added, with the owner told.
  **Call chain (all parts):** scenario runner → peers → the code of M1.9 to M1.15. **Wiring
  test:** the scenarios named. **Write-set:** the scenario files of each part (two or three).
  **Risks:** the largest scenario set in the plan; the departure half of B+7 may still hide
  unbuilt mechanism (token return). **Done
  when:** each rung passes and its twin fails at both tiers; verification: the D1 commands.
  **Validation:** moderate.
- [ ] **M1.6 Scale sweep in T1.** *Probe:* N ∈ {2, 3, 7, 14, 21}; 21 is the ceiling (the proxies
  table). Messages 10⁵; queue depth to its declared bound; 365 days. *Success:* a table in the
  Review Log; `Modeled`. *Disposition:* the scheduled sweep of MH.6, not a gate. *Gates:* M1.5.
  *Phase fields (Pass 1).* **Call chain:** the scheduled CI trigger (MH.6) → the T1 runner →
  the sweep scenario. **Wiring test:** none of its own; the check that it is connected is the
  scheduled run's log showing five N values. **Depends on:** M1.5; MH.6; D1. **Write-set:** the
  sweep scenario file; the results table in the Execution Log. **Risks:** a sweep nobody reads;
  the table is cited from the M1 exit. **Done when:** the table exists for N in {2, 3, 7, 14,
  21}; verification: the scheduled run's id recorded beside the table. **Validation:** narrow;
  `Modeled`. Not a gate.
- [ ] **M1.7 Diagnostics export and integrity replay** (decision 6 items 1, 2). *Probe:* a
  command that dumps store + queue + projections + versions; `rebuild` exposed as
  `verify_integrity`. *Success:* the export of any scenario re-imports and replays to the same
  projections. *Gates:* M1.3.
  *Phase fields (Pass 1).* Split in two.
  - **M1.7a `verify_integrity` and the export.** **Call chain:** a `croft-peer` subcommand (the
    test-rig plan's M2.2 binary) → `Session` → `store_redb::fold_derived::rebuild`
    (`fold_derived.rs:983`) compared with the live derived state; export writes store, queue,
    projections and versions. **Wiring test:** `ffi/tests/session_pins.rs`
    `verify_integrity_reports_a_derived_table_that_was_tampered_with`. **Depends on:** M1.3;
    test-rig M2.2, whose binary gains this subcommand here (the test-rig plan builds the binary
    without it). **Write-set:** `ffi/src/session.rs`; the `croft-peer` command file (path per
    M2.2);
    `ffi/tests/session_pins.rs`. **Risks:** an export holds private message text; it is written
    only where the person points it and the doc says so. **Done when:** as the test name says;
    verification: `cargo test -p croft-ffi --test session_pins verify_integrity`.
    **Validation:** narrow.
  - **M1.7b The round trip.** **Wiring test:** harness test `any-scenario-export-reimports`
    (D1): export after a scenario, import into a fresh store, same projections. **Depends on:**
    M1.7a; D1. **Write-set:** the importer in the harness; its test. The export format is defined by M1.7a
    and the importer is this plan's, living in the harness crate the test-rig plan builds (that
    plan defines no format and no importer). Parent decision 6 item 5 has no other carrier; the
    parent's index check records where it lands. **Done when:** the round
    trip holds for every scenario in the library; verification: the D1 command.
    **Validation:** narrow.
- [ ] **M1.8 Format versioning** (decision 6 item 3). *Probe:* the `Hold` table and its layout
  enter `WIRE-REGISTER.md` with a version byte; a fixture store is committed and opened by every
  later version's test. *Success:* the migration test exists before the second version does.
  *Gates:* M1.3.
  *Phase fields (Pass 1).* **Call chain:** `Db` open (`ports/store-redb/src/tables.rs`) →
  the `Hold` table's version byte → refusal with words on a newer layout. **Wiring test:**
  `ports/store-redb/tests/db_pins.rs` `the_committed_v1_fixture_store_opens_and_its_holds_read_back`.
  **Depends on:** M1.3. **Write-set:** `core/social-tree-core/WIRE-REGISTER.md`;
  `ports/store-redb/tests/db_pins.rs` with its committed fixture store (one unit);
  `ports/store-redb/src/local.rs` if the byte is not already written by M1.3b. **Risks:** a
  fixture generated by hand; it is written by the M1.3b build and committed, never edited.
  **Done when:** the fixture opens on the current build and a store stamped one version ahead is
  refused with a sentence; verification: `cargo test -p store-redb --test db_pins fixture`.
  **Validation:** narrow.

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

**Later work, moved out of M1 by the owner (2026-12-21, Open Questions 5).** Dormancy as a
Group act and re-entry with a peer serving the group's state, the two halves of rung B+7 that
no task here builds. No task is written for them now; they are written when the work is
scheduled, the parent's ladder and order table say where the rung is completed, and MC carries
the item to `TODO.md` if this plan closes first. Nothing in M1, M2 or M4 depends on either:
M2.4 runs B0 to B+5, and M4.6 B+3 to B+6.

**Exit.** B0–B+6, and the departure-against-ban half of B+7, at N up to 7 in T1 and T2 with
the helpers-off gate green; the rig's invariants for the queue, the status words and ring
convergence added by M1.13d, M1.3e-i, M1.15d and M1.4b, each with a must-catch that has failed
once; §6.6.5 / §6.8.1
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
  cross-process tests, N=2 loopback tests, `GossipLink` FFI object as the chat-peer surface
  (`ffi/src/link.rs:75-233`); `croft-arc` is a calling arc, not a chat peer. RBSR construction
  recommended and `Modeled` in discovery (`rbsr-construction.md`; `croft-chat/croft-chat/src/anti_entropy.rs`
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
  connect as the carriage-independent floor (true-up owner decision 23's model 3) regardless of whether a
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
  *Phase fields (Pass 1).* Split in four; D9 runs first.
  - **M2.1a A stable port and a persisted peer.** **Call chain:** `GossipLink::start`
    (`ffi/src/link.rs:91`) → `GossipTransport::start` (`transport.rs:112`), whose bind
    (`:191-195`) takes the persisted port; the peer's last card is kept in `store_redb::local`.
    **Wiring test:** `ports/transport-iroh/tests/loopback_gossip.rs`
    `a_restarted_endpoint_keeps_its_port_and_is_dialled_from_a_stored_card`. **Depends on:**
    M1.13; D9. **Write-set:** `ports/transport-iroh/src/transport.rs`;
    `ports/store-redb/src/local.rs`; the loopback test. **Risks:** the port is taken on restart;
    the refusal is worded and the fallback is a new port announced, never a silent bind. The
    people plan's PP.1b reads the persisted peers this part writes, and its PP-D1 records how
    a peer is keyed here; the key is chosen in this part and stated in its PR.
    **Done when:** as the test name says; verification:
    `cargo test -p transport-iroh --test loopback_gossip`. **Validation:** narrow.
  - **M2.1b Local announcement.** **Call chain, Write-set:** decided by D9 (a Rust crate under
    the transport, or Android NSD in the shell with a Rust-side seam for `croft-peer`).
    **Wiring test:** two processes on one host find each other with no card exchanged after
    restart; name fixed by D9. **Depends on:** M2.1a; MR.4 (D3); D9. **Risks:** a new
    dependency or a new Android permission; either goes to `SUPPLY-CHAIN.md` or the manifest
    with its reason. Nothing leaves the local network; the test asserts no relay or discovery
    host is contacted. **Done when:** as stated; verification: per D9. **Validation:** moderate.
  - **M2.1c Reconcile on `NeighborUp`; the floor said plainly.** **Call chain:** `NeighborUp`
    → driver → M1.13c; the view carries the no-path state when true (a state, not a status word; the
    sentence a person reads is the social-app plan's, A3 and A5a, and is not restated here). **Wiring test:** driver test
    `after_both_restart_the_held_message_is_delivered_without_re_pairing`. **Depends on:**
    M2.1b. **Write-set:** the driver source; its test;
    `ops/RUNBOOK-s2-two-device-sealed-chat.md` (lines 275-278, now false) with croft `CLAUDE.md`
    as one doc unit. **Done when:** as the test name says; verification: the driver's
    `cargo test`. **Validation:** moderate.
  - **M2.1d The scenarios.** `kill-both-restart`, `address-change-mid-conversation`, at T2 (D1),
    with inverted twins. T2 only, the stated reason plan decision 31 asks for: a process kill, a
    kept port and an address change are facts of real sockets, which T1 does not have. **Depends on:** M2.1c; D1. **Write-set:** two scenario files. **Done
    when:** both pass; verification: the D1 commands. **Validation:** moderate;
    `Verified (rung A, loopback)`.
- [ ] **M2.4 Faults at N=2 and 7.** *Probe:* B0–B+5 under each MH fault alone and combined,
  including the real 4|3 partition; dedup on the outermost sealed bytes before MLS (true-up
  decision 26), with the duplicate injected on receive so the new dedup, not gossip's, catches
  it. *Success:* every rung passes; `Verified (rung A, loopback; faults injected, not real
  networks)`. *Gates:* MH exit, M1.5.
  *Phase fields (Pass 1).* Split in three.
  - **M2.4a Dedup on the outermost sealed bytes, before MLS.** **Call chain:**
    `Session::receive_sealed` (`session.rs:823`) gains a seen-set check before `open_sealed`
    (`:824`). **Wiring test:** `ffi/tests/sealed_timeline_pins.rs`
    `the_same_sealed_bytes_twice_are_dropped_before_mls_and_reported_as_a_repeat`, with the
    duplicate handed to the session directly so gossip's own dedup cannot be what catches it.
    **Depends on:** M1.5. **Write-set:** `ffi/src/session.rs`;
    `ffi/tests/sealed_timeline_pins.rs`; `ports/store-redb/src/local.rs` if the seen-set must
    survive a restart (decide in the RED step and say why). **Done when:** as the test name
    says; verification: `cargo test -p croft-ffi --test sealed_timeline_pins`.
    **Validation:** narrow.
  - **M2.4b B0 to B+5 at N=2 under each fault alone and combined.** Scenarios only (D1), using
    the test-rig plan's faults. **Depends on:** M2.4a; MH exit. **Write-set:** the fault
    scenario files (split further if D1's layout needs more than three).
  - **M2.4c The same at N=7, with the real 4|3 partition.** **Depends on:** M2.4b; MH.4.
    **Write-set:** the scenario files.
  **Wiring test (b, c):** the scenarios. **Risks:** faults that never fire report green; each
  fault's must-catch scenario (the test-rig plan) is run in the same job. **Done when:** every
  rung passes under every fault; verification: the D1 commands. **Validation:** moderate;
  `Verified (rung A, loopback; faults injected, not real networks)`.
- [ ] **M2.5 The 7 / 14 / 21 sweep** (owner: "just to see what we see"). *Probe:* star and mesh
  bootstrap; `live_sent`, resync bytes, time to head convergence, time to full settle, with
  M1.13 in place. *Success:* a table against FANOUT-M1's; the N≈8 flag closed or re-filed.
  *Disposition:* record; nothing gates on it. *Gates:* MH.7, M1.13.
  *Phase fields (Pass 1).* **Call chain:** the seven-peer orchestrator (M2.2) at 7, 14, 21.
  **Wiring test:** none; a measurement. Connected by: the table is cited from the M2 exit and
  compared row by row with FANOUT-M1's. **Depends on:** MH.7, M1.13; D1. **Write-set:** the
  sweep configuration (D1); the results table in the Execution Log. **Risks:** the endpoint
  stall (MH.7) bounds the run; if it is recorded as a harness limit, 21 is not attempted and the
  table says so. **Done when:** the table exists with `live_sent`, resync bytes, time to head
  convergence and time to full settle, star and mesh; verification: the run command and its
  output file recorded. **Validation:** narrow; `Measured`, numbers only. Gates nothing.
- [ ] **M2.7 Local take-back, before the first release (plan decision 30).** *Probe:* the
  2026-09-08 rule: "Do not offer to
  share a capability that cannot be revoked, or say plainly that it cannot." A person removes a
  paired peer on their own phone; their client then stops accepting from that peer and stops
  reconciling with them. A local act, no server, built on the pairing the app has today so that
  no release offers pairing without it; M3.4's pairing record inherits it. Removal from a shared Group is a governance act
  and stays with B+6/B+7. *Success:* after take-back the removed peer's offers and reconciliation
  attempts are refused with a reason (ENFORCEMENT row), at T1, T2 and on the phones. *Gates:* M2.1.
  *Phase fields (Pass 1).* Split in four.
  - **M2.7a The local act and the refusal.** **Call chain:** `ChatSession` new remove-peer call
    → `Session` → `store_redb::local` (a removed-peers set) ; `receive_sealed` and the
    reconciliation start (M1.13c) check it first. **Wiring test:** `ffi/tests/session_pins.rs`
    `after_take_back_the_removed_peers_offer_and_reconciliation_are_refused_with_a_reason`.
    **Depends on:** M2.1 (the persisted peer it removes). **Write-set:** `ffi/src/session.rs`;
    `ports/store-redb/src/local.rs`; `ffi/tests/session_pins.rs`. **Risks:** two people in one
    MLS group: local take-back stops acceptance but the removed peer can still open traffic
    until a governance removal; the screen says which is which. The removed-peers set has a
    second reader: the people plan's PP.1b reads it, with M2.1a's persisted peers, to build
    the list of people (that plan is the home of the social graph for messaging, by the
    owner's answer of 2026-12-21; the connections plan stays parked as the calling-side
    rule). What the set is keyed on is recorded for that plan's PP-D1. **Done when:** as the
    test name says; verification: `cargo test -p croft-ffi --test session_pins take_back`.
    **Validation:** narrow.
  - **M2.7b The enforcement row.** **Write-set:** the matrix file D10 names, with its walker.
    **Wiring test:** the walker fails when the row's pin names a test that does not exist.
    **Depends on:** M2.7a; D10. **Done when:** the walker is green and goes red with the pin
    renamed. **Validation:** narrow.
  - **M2.7c The binding and the "remove" action.** **Call chain:** `SocialSurface` → binding →
    M2.7a. By the ownership rule in § Phases this part lands the engine call and the journey
    test first; the people plan's PP.1b supplies the list of people across the FFI, and the
    social-app plan's A3 then draws that list and its "remove" on it. **Wiring test:** a JVM journey
    `` `removing a paired person stops their messages` ``. **Depends on:** M2.7a; D11.
    **Write-set:** `ffi/src/lib.rs`; the Kotlin surface file and journey test D11 names.
  - **M2.7d Scenario and phones.** `take-back` at T1 and T2 (D1); on both phones as part of
    M2.6b's run, [device: android x2]. **Depends on:** M2.7c; the social-app plan's A3 (the
    people list a person taps "remove" in; A3 itself depends on M2.7a to c and on the people
    plan's PP.1b, which depends on M2.1 and M2.7a, so nothing circles back to this part); D1.
  **Done when (c, d):** on a phone, after "remove", the other phone's next message does not
  appear and its sender is told why it was refused. **Validation:** moderate.
- [ ] **M2.6 First release and the first two-phone absence run.** *Probe:* `social` built and
  signed by M0.5's workflow as `croft-social-v0.1.0`; `[Unreleased]` written on the branch;
  `DEPLOYED.md` regenerated. [device: android x2]. *Success:* both phones install from the
  release page and run B0, B+1 (one phone off for an hour, and by date change for three days)
  AND restart-and-recover (both apps force-stopped, relaunched, no re-pairing, the held message
  delivered) on one Wi-Fi, each state readable on screen and in `make logcat`; `Verified (rung
  A, two named devices, one Wi-Fi)`. *Gates:* M0.5, M2.1, M2.7, M1.16, MH.8.
  *Phase fields (Pass 1; split in two at the cross-plan re-check).*
  - **M2.6a Before the tag: the version and the "dev-only" wording.** **Changes:**
    `android/social/build.gradle.kts` `versionName` confirmed equal to the tag (it reads
    `0.1.0` today; the release-path plan's workflow refuses a tag that differs) and its line-1
    "dev-only" comment corrected, with `android/settings.gradle.kts:25` (the two Gradle files,
    one unit); croft `CLAUDE.md:74` and `README.md:87` (one doc unit); `CHANGELOG.md`. The
    release-path plan hands this wording over because this release is what makes it false.
    **Call chain / Wiring test:** none in code; the check is the release workflow's version
    refusal on M2.6b's dry-run tag (`croft-social-dry-v0.1.0-rc.<N>`). **Depends on:** M0.5; M2.7c. **Done when:** no file calls
    the social module dev-only and `versionName` equals the tag; verification:
    `grep -rn 'dev-only' README.md CLAUDE.md android/settings.gradle.kts android/social/build.gradle.kts`
    prints nothing, then `make gate`. **Validation:** narrow.
  - **M2.6b The release and the run.** The fields below.
  **Call chain:** the dry-run tag `croft-social-dry-v0.1.0-rc.<N>` (the release-path plan's
  form, `croft-social-dry-v<versionName>-rc.<N>`, N counting up and never reused), then tag
  `croft-social-v0.1.0` → the release-path
  plan's workflow → signed APK on the release page → both phones. **Wiring test:** none in
  code; the proof is the device run, recorded rung by rung in the runbook with dates, and the
  certificate digest read back from the published APK. **Depends on:** M2.6a; M0.5, M2.1, M2.7 (through M2.7d), M1.16,
  MH.8; the social-app plan's A3 on main; a `testbed--` claim and the device queue. The run's
  "before" is the real-constraints plan's MR.0 baseline entry (the owner-witnessed run of
  today's app): the runbook entry cites it and says what changed against it. **Write-set:**
  `CHANGELOG.md` (the release section); `ops/RUNBOOK-s2-two-device-sealed-chat.md` (the run); `.claude/DEPLOYED.md` is
  regenerated by its script, not edited. **Risks:** a first install on phones that carry a
  debug-signed social build needs an uninstall, which wipes app data; said before the run. The
  three-day absence is by date change; the hour is real. **Done when:** both phones installed
  from the release page run B0, B+1 (an hour off; three days by date change), restart-and-
  recover with no re-pairing, and local take-back, each state readable on screen and in
  `make logcat`; verification: the runbook entries and the workflow run id.
  **Validation:** external write (dry-run tag, then the real tag, then read-back) and broad.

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
- PLANNED: foreground service + push-to-wake "a later phase" (`croft/TODO.md:31-37`); WorkManager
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
`onCleared`. All tasks [device: android x2] with the TESTBED claim and device-queue step.
- [ ] **M4.2 Rung ladder on two phones, one Wi-Fi.** *Probe:* B0; B+1 with the far phone
  force-stopped for an hour, then in real airplane mode for an hour, then powered off and
  restarted; the held message delivered on return via M2.1 and M1.13. *Success:* S2 runbook
  extended with rungs 8–10, each DEVICE-VERIFIED with date. *Gates:* M2.6.
  *Phase fields (Pass 1).* **Call chain:** none new; the released app. **Wiring test:** none;
  runbook rungs 8, 9, 10 each DEVICE-VERIFIED with a date. **Depends on:** M2.6; claim and
  queue. **Write-set:** `ops/RUNBOOK-s2-two-device-sealed-chat.md`. **Risks:** real airplane
  mode "stays owed" in `TESTBED.md`; this is the run that pays it. **Done when:** a message held
  while the far phone was force-stopped, in airplane mode, and powered off is delivered on each
  return; verification: the three runbook entries with logcat excerpts. **Validation:** broad.
- [ ] **M4.8 The hotspot rung (plan decision 29; the owner's base case).** *Probe:* one phone as
  access point, mobile data off: pair, exchange, leave, each go home, rejoin; messages written
  in between flow on reconnection. The same failure as an address change, already a T2 scenario.
  *Success:* a runbook rung DEVICE-VERIFIED; `Verified (rung A, two named phones, no internet)`.
  *Gates:* M4.2, MR.5.
  *Phase fields (Pass 1).* **Call chain:** none new. **Wiring test:** none; a runbook rung.
  The matching laptop scenario is `address-change-mid-conversation` (M2.1d). **Depends on:**
  M4.2, MR.5 (D3). **Write-set:** `ops/RUNBOOK-s2-two-device-sealed-chat.md`. **Risks:** local
  announcement on a phone's own hotspot may behave differently from a router (MR.5 says).
  **Done when:** the rung is DEVICE-VERIFIED with mobile data off on both phones;
  verification: the runbook entry. **Validation:** broad;
  `Verified (rung A, two named phones, no internet)`.
- [ ] **M4.3 Android's limits, confirmed on the built app.** *Probe:* MR.1 and MR.6 measured the
  platform; this confirms the built app behaves as the wake model predicted under default,
  exemption granted, and a foreground service behind a setting (the user's choice). *Success:*
  the honest product string for each posture; `PLATFORM-POSTURE.md` updated; `Measured (rung A,
  two OEMs)`. §6.7 is not re-tagged from this table, which measures a different claim.
  *Gates:* MH.8, M2.6.
  *Phase fields (Pass 1).* Split in two: the task confirms three postures, and nothing in
  the family builds the third.
  - **M4.3a The posture mechanism.** A battery-exemption request and a foreground service
    behind a setting, in the social app. **Call chain:** the setting (the social-app plan's A5a
    owns the screen; by the ownership rule in § Phases the service, its wiring and its test land
    here first) → a service declared in `android/social/src/main/AndroidManifest.xml` →
    the peer driver kept alive. **Wiring test:** a JVM test that the setting off starts no
    service and requests no exemption; on, it does. **Depends on:** M2.6; the owner's word
    (Open Questions 2); D11. **Write-set:** the manifest; the service class; its test (names per
    D11). **Risks:** a `foregroundServiceType` and a permission the published app must justify;
    `docs/PLATFORM-POSTURE.md` leaves this as an owner's question today.
  - **M4.3b The measurement on the built app.** **Wiring test:** none; a measurement on two
    OEMs. **Depends on:** M4.3a, MH.8. **Write-set:** `docs/PLATFORM-POSTURE.md`; the runbook.
    **Done when:** the three posture rows are measured on both phones and each has its product
    string; verification: the table with dates and the logcat counters of MH.8.
  **Validation:** broad; `Measured (rung A, two OEMs)`. §6.7 is not re-tagged from this.
- [ ] **M4.4 The cellular leg with no helper (plan decision 20; the relay leg is run in M5).**
  *Probe:* Pixel on LTE, Samsung on Wi-Fi, no helper (expected: no path; an interface address
  does not route across carrier NAT). Plan decision 20 declares two legs; this task runs the
  one that needs no relay. The second, our relay as a meeting point only with messages direct,
  needs relay code the helpers plan's M5.1 builds, and by the owner's answer of 2026-12-21 it
  moved into M5, beside M5.1, where the helpers plan carries it as its M5.1f with its own
  fields (Open Questions 4); M5.1f reads this task's result beside its own. n0's discovery service is not tested. [device: android=pixel]. *Success:* the
  measurement recorded; the no-path sentence (the social-app plan's, "no path to this person
  right now") shown only when true; `Measured (rung A, one carrier)`. *Gates:* M4.2.
  *Phase fields (Pass 1; narrowed to one leg when the walk answers were applied).* **Call
  chain:** none new; the released app. **Wiring test:** none; one measurement. **Depends on:**
  M4.2; the Pixel (borrowed, the only cellular device); claim and queue. Nothing of the
  helpers plan. **Write-set:** the runbook; the no-helper leg's row on the profile is the
  helpers plan's (its M5.3, "profile rows per helper"), which cites this run. **Risks:** the
  expected result is "no path"; the screen must say so only when it is true. A path found
  where none was expected is a finding to record with the carrier's address facts, not a pass.
  **Done when:** the leg is recorded with carrier and date; verification: the runbook entry.
  **Validation:** broad; `Measured (rung A, one carrier)`.
- [ ] **M4.5 The multi-day hold.** *Probe:* by date change with automatic time off, the Samsung
  holds for the Pixel across three simulated days in minutes, with a real power-off and restart
  to prove the queue survives a reboot. One real-time run confirms the fast variant, on dates
  the owner agrees (the Pixel is borrowed). *Success:* `Measured` for the real days; the year
  stays `Modeled`. *Gates:* M4.2.
  *Phase fields (Pass 1).* **Call chain:** none new. **Wiring test:** none; a runbook rung.
  The laptop twin is `pair-absence-year` (M1.3e). **Depends on:** M4.2; dates the owner agrees
  for the real-time run (Open Questions 6). **Write-set:** the runbook. **Risks:** a date
  change with automatic time off also moves certificate and token clocks on the phone; the run
  notes anything else that broke. **Done when:** a held message survives three date-changed
  days and a real power cycle, and one real-time run agrees; verification: the runbook
  entries. **Validation:** broad; `Measured` for real days, the year stays `Modeled`.
- [ ] **M4.6 Seven on the desk.** *Probe:* two phones + five `croft-peer` processes; B+3
  formation by QR (phones) and persisted cards (peers); B+4 with the phones absent; B+5 with the
  laptop peers split by MH.4; B+6 fork shown on both screens with each phone's follow rule.
  *Success:* `Verified (rung A; two phones and five headless laptop peers, named as such)`.
  *Gates:* M4.2, M2.5, M3.7.
  *Phase fields (Pass 1).* **Call chain:** none new. **Wiring test:** none; a runbook rung
  over two phones and five `croft-peer` processes. **Depends on:** M4.2, M2.5, the identity-and-pairing
  plan's M3.7 (the QR invite); claim and queue. **Write-set:** the runbook; the orchestrator
  configuration for five peers (D1). **Risks:** five laptop peers and two phones share one
  Wi-Fi; the partition (MH.4) separates laptop peers only. "B+6 fork shown on both screens with
  each phone's follow rule" needs a follow rule in the engine and a fork screen in the app, and
  neither has a builder until M0.3 is walked (Open Questions 17). **Done when:** B+3 to B+6 are shown
  with the fork on both phone screens, each following its own rule; verification: the runbook
  entry. **Validation:** broad;
  `Verified (rung A; two phones and five headless laptop peers, named as such)`.
- [ ] **M4.7 Release** `croft-social-v0.3.0` with the posture setting.
  *Phase fields (Pass 1).* **Call chain:** tag `croft-social-v0.3.0` → the release
  workflow → release page. **Wiring test:** none; the digest read-back and an install on both
  phones. **Depends on:** M4.2 to M4.6 (the task listed no gates; these are its real ones; none of them
  waits on the helpers plan since M4.4's relay leg moved into M5); the
  social-app plan's A5a (the posture setting's screen; A5b, the helper surfaces, belongs to the
  helpers plan's release and is not needed here); the
  identity-and-pairing plan's `croft-social-v0.2.0` (M3.6) published first, since the tags are in order.
  The dry-run tag `croft-social-dry-v0.3.0-rc.<N>` goes first, in the release-path plan's form.
  **Write-set:** `CHANGELOG.md`; `android/social/build.gradle.kts` (`versionName` to `0.3.0`,
  which the release workflow checks against the tag); the runbook. `.claude/DEPLOYED.md` is
  regenerated, not edited. **Done when:**
  both phones run the published v0.3.0 with the posture setting; verification: the workflow run
  id and the runbook entry. **Validation:** external write and broad.

**What we expect to learn or settle.** How long a held message waits on a phone with no helper
under each posture, by OEM. How often the no-helper cellular leg finds no path (expected:
always, until both phones share a network). What the honest product strings are.

**Questions this milestone is expected to raise.** Whether the spec should state a minimum
dial-home cadence (recommendation: no number; the profile declares, the client reports what it
achieved). Whether a foreground service is a helper (recommendation: no, it is the device's own
resource).

**Exit.** Rungs 8–10 and the hotspot rung green on both phones; the posture strings; the
no-helper cellular leg measured (the relay leg is the helpers plan's, in M5); the multi-day hold; seven on the desk; `croft-social-v0.3.0`.

### Close-out (always the last task)

- [ ] **MC Close-out.** After M4.7, or earlier if the owner stops the plan. *Changes:* an
  Outcome Summary at the top of this file (what each milestone's exit actually showed, with its
  tag, rung and stand-ins); Status rewritten; deferred work moved to `TODO.md` or the parent's
  open questions by name (dormancy and re-entry, moved out of M1 on 2026-12-21, among it if
  still unscheduled); the divergence-register row confirmed closed; `WIRE-REGISTER.md`
  entries confirmed present for every format this plan added; the worktree removed; the parent's family table State cell for this plan updated;
  and a
  Discoveries list, each item answering "which pass should have caught this?". **Write-set:**
  this file; `TODO.md`; the parent plan's Learnings (a discovery PR). **Done when:** a reader
  of this file alone can say what runs, at which rung, and what was not run.

## Open Questions

Owner-owned, to be walked one per message by the main session:

1. **PHASE-GATED (M1.3d).** What are the default bounds of the offline queue: how many held
   messages, how many bytes, how many per peer per hour? The plan already says these are the
   owner's, informed by MR; they cannot be set before MR reports.
2. **PHASE-GATED (M4.3a).** May the social app ship a foreground service and a battery-exemption
   request behind a setting that is off by default? M4.3 and M4.7 assume it; no task built it
   and `docs/PLATFORM-POSTURE.md` leaves it as the owner's question.
3. **PHASE-GATED (M1.15a, M1.5a); open, and walked in the persona-identity plan.** If D8 finds
   that a persona's ring cannot be expressed before
   the identity-and-pairing plan's M3.1, does the ring work in M1 move behind M3, or does M1 build a
   minimal ring fact of its own? This changes the milestone order (parent decision 40). This
   is the same question as question 12 of the persona-identity plan (discovery
   `alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md`, task IF.4, with the fact
   from its IF.D2); it was walk item P1-7 and is asked once, there. The answer is copied here
   when given.
4. **ANSWERED 2026-12-21 (walk item P1-6), verbatim: "Accept all as recommended".** The
   question was a cycle: leg 2 of the cellular run needs the helpers plan's relay path (M5.1),
   M4.7 depended on M4.4, and the helpers plan gates M5.1 on M4.7. The recommendation the
   owner accepted: that leg moves into M5, beside the relay work; M4.4 keeps the leg that needs
   no relay; M4.7 no longer waits on M5. Applied to M4.4, M4.7, the M4 Exit, the header and
   Delivery shape.
5. **ANSWERED 2026-12-21 (walk item P1-5), verbatim: "Accept all as recommended".** The
   question: the M1 exit claimed B+7 (departure against ban, dormancy, re-entry with a peer
   serving the group's state) and no task builds dormancy or re-entry. The recommendation the
   owner accepted: split the rung. Departure against ban stays in M1; dormancy and re-entry
   move out of M1 to later work, with tasks written when scheduled; M1's exit claims B0 to B+6
   plus the departure-against-ban half of B+7. Applied to M1.5, M1.5e, the M1 Exit and a
   "Later work" paragraph in M1.
6. **PHASE-GATED (M4.5).** Which dates may the borrowed Pixel be held for the real-time
   multi-day run?
7. **PHASE-GATED (M1.5d).** A held message to a group that has forked: offered to which
   lineage? Recommendation carried from the plan: the one the author's own rule follows.
8. **ADVISORY.** Should the author be able to re-arm a `lapsed` message?
9. **ADVISORY.** Should the spec state a minimum dial-home cadence? Recommendation carried: no
   number; the profile declares, the client reports what it achieved.
10. **ADVISORY.** Is a foreground service a helper? Recommendation carried: no, it is the
    device's own resource.
11. **ADVISORY.** What does the spec say about discovery where a platform has no local
    announcement in the background? Recommendation carried: persisted address plus
    pull-on-connect is the floor every profile must have.

15. **ANSWERED 2026-12-21 (walk item P1-1), verbatim: "12".** The question: which work may
    start before the parent plan is ACCEPTED. Option 12 as put: looking may start, building
    waits; the looking is the witnessed run of today's app and the phone measurements that need
    no new probe app, all of it the real-constraints plan's. For this plan: every task and
    every discovery task waits on the parent ACCEPTED, M1.10 included (a probe test is a file
    in the tree). Applied to the header, M1.9a and M1.10.
16. **ANSWERED 2026-12-21 (walk item P1-8), verbatim: "Accept all as recommended".** The
    question: M1.9 gates on the test rig's exit, and that exit asked for a must-catch for
    every invariant, some of them about code M1 builds. The recommendation the owner accepted:
    the test rig finishes with the invariants checkable today; each M1 task that builds code an
    invariant checks adds that invariant and its must-catch fixture in the same task; M1 gates
    on MH's exit so defined. Applied here: M1.9's gate; ring convergence in M1.13d; the
    held-message invariant and "no status without its evidence" in M1.3e-i, widened in M1.15d
    and M1.4b; the M1 Exit.
17. **PHASE-GATED (before M1.5d and M4.6).** The follow rules and the fork screen have no
    builder. The spec-proposals plan's M0.3 hands them to "M1.5 and the social-app plan's fork
    surface"; M1.5 here is scenarios only, and the social-app plan has no task that changes the
    fork screen. After the M0.3 walk this plan gains the rule task and the social-app plan the
    screen task. No task is invented before that walk.

Between plans, for the main session to settle (not the owner's unless it says so):

12. **Settled 2026-12-21 (cross-plan re-check; decided by agent, for override).** The test-rig
    plan builds `croft-peer` at M2.2 on the session and link directly; this plan moves it onto
    the Rust peer driver at M1.3c. M1.7a adds the diagnostics subcommand to the same binary.
    Both plans now say both halves.
13. **Settled 2026-12-21 (cross-plan re-check; decided by agent, for override).** One ownership
    rule for `android/social`, stated in § Phases and identically in the sibling plans: the
    social-app plan owns layout, wording and composables; the sibling task owns the engine
    call, the FFI surface and the journey test; where both touch one Kotlin file the sibling's
    wiring lands first. It covers M1.16, M2.7c and M4.3a here.
14. **Settled 2026-12-21 (cross-plan re-check).** ADR numbers: ADR-0005 belongs to the ACCEPTED
    session-state plan, not the helpers plan as this line first said. No plan of the family names
    an ADR number or a numbered filename; each takes the next free number at write time.

Decided by agent (listed for override):

- The M1.10 table goes to the Execution Log and Verified Assumptions, because the Review Log
  holds only passes.
- The offer loop lives in a Rust-side peer driver, because the session and link are joined only
  in Kotlin today; recorded as an ADR at M1.3c.
- The chat-core state for a held message being offered is named `OfferHeld`, because
  `RecordOffer` already exists in the transport.
- M1.9's divergence row is filed first (M1.9a), because the divergence exists today.
- `FoldContext` and its five construction sites count as one write-set entry, because they
  cannot compile apart. Pass 2 should attack this.
- Scenario names are fixed in this plan; their paths wait for D1, because the harness does not
  exist.
- The header's "Waits on" names MR, because tasks already gated on it (it named M5.1 too until
  the relay leg left this plan on 2026-12-21).
- (Walk answers applied, 2026-12-21, each for override.) The invariants M1 owes the rig are
  placed by what each task builds: ring convergence in M1.13d; the held-message invariant and
  "no status without its evidence" in M1.3e-i, because M1.3 is where a status first exists;
  widened in M1.15d (a new lettered part) and M1.4b, because adding the rig's checker files to
  M1.15c or M1.4 took either past three files.
- The held-message invariant is worded "exactly one resting state", with the resting set read
  from D2's list, because the rig's "delivered or lapsed" excludes two resting states the
  status words have.
- M1.10 waits on the parent ACCEPTED, because a new test file is building, not looking.
- (Cross-plan re-check, rulings of the main session, each for override.) Dependencies on the
  social-app plan are by lettered part: A3 depends on M2.7a to c, M2.7d and M2.6 depend on A3;
  M4.7 depends on A5a only, because A5 as one task put M4.7 behind the helpers plan and the
  helpers plan behind M4.7.
- One ownership rule for `android/social` (§ Phases), because two plans each said the other
  owned the Kotlin.
- No ADR number is named, because ADR-0005 is the session-state plan's.
- The spec-proposals plan's M0.1 is the authority for status words; screen sentences that are
  not status words are the social-app plan's and are cited, not restated, because three
  spellings of one sentence had already appeared.
- This plan owns the executors its scenarios need, the `croft-peer` subcommand of M1.7a, the
  export importer of M1.7b, and the re-pointing of the test-rig's stale-seal scenario (M1.14b),
  because the test-rig plan names each as "the plan that first needs it".
- M2.6 is split into M2.6a (version and "dev-only" wording) and M2.6b (release and run),
  because the hand-overs from the release-path plan took its write-set past three files.
- The build's worktree is `worktrees/delivery-engine`, because none was named.

## Review Log

### Pass 1: Gap-analysis step — 2026-12-21

Run in the session that wrote this plan, after compaction; not a fresh context (owner's choice,
flow item 3).

Reverse search terms: `outbox`, `Hold\b`, `lapsed`, `verify_integrity`, `croft-peer`, `reconcil`,
`negentropy|rbsr`, `mdns|NsdManager`, `take-back`, `primary.device`, `re-sealed`,
`croft-social-v`, `ArtifactKind::Commit|key refresh`, `fn rebuild`, `Offer\b`, `PairingRecord`,
`last_device_lamport`, `LamportViolation`, `fold_refusal_is_fatal`, `ArtifactBox`,
`NeighborUp|neighbour_count`, `device.group|DeviceGroup|self.ring`; over croft (code, docs,
plans), discovery `alpha/plans` and `beta/drystone-spec`, and the family's sibling plans; hit
counts are in Documentation Impact and Verified Assumptions. Base: croft `origin/main`
`97c41eb`, worktree HEAD `739c50a`; discovery `origin/main` and HEAD `1c3be6b`. Neighbours: no
open PR touches the files named here except croft #38 (the social-app plan, plans only); sibling
forks were editing the other family plans during this pass.

**Found:**
- No Verified Assumptions, Documentation Impact, Delivery shape, Concurrency Map, close-out,
  Open Questions section, Review Log, Execution Log or Next pass; no task had a call chain,
  wiring test or write-set.
- The harness, `croft-peer`, any ring type and any release workflow do not exist, so every
  scenario-tier wiring test, and several write-sets, cannot be named from code. Eleven
  discovery tasks (D1-D11) carry them.
- The session and the link are separate FFI objects joined only in Kotlin; the plan's offer
  loop had no place to live that both the phone and `croft-peer` would share.
- M4.3 confirmed a foreground-service posture that no task in the family builds.
- M4.4 leg 2 gates on M5.1's ADR but needs M5.1's code, and M5 follows M4.
- The M1 exit claims B+7, whose mechanisms (dormancy, re-entry with a peer serving) no task
  builds.
- `FoldContext` is constructed in five places; two existing tests pin the refusal M1.9 removes.
- The rebuild path already passes no lamport mark, so live fold and rebuild may already
  disagree on a late record.
- The device index and the session's counter have no group in them; a `(device, lamport)` slot
  cannot tell a gap from a record sent to another group.
- A commit-processing path exists in the key layer for admission (`stage_commit`); M1.11's
  claim holds at the transport and session, not at the key layer.
- `Offer` collides with `RecordOffer`. ADR 0005 is reserved by the helpers plan.
- M4.7 listed no gates. "Waits on" omitted MR and M5.1.
- The enforcement matrix's walker covers `call-core` and the calling app only.

**Concurrency:**
- No map existed. Written as one line: sequential, with M1.10 free to run early.

**Changed:**
- Status line; "Waits on" (MR, M5.1 added).
- Problem Statement: the late record is refused and dropped on the swarm path and aborts a
  record accept; "fatal at `session.rs:1014`" was the classification, not the swarm behaviour.
- M2 grounding: `Link` is `GossipLink` (`ffi/src/link.rs:76`); the reconciler source is at
  `croft-chat/croft-chat/src/anti_entropy.rs`.
- M4 grounding: the foreground-service line is `TODO.md:31-37`, not `25-31`.
- M1.16: "the UI plan" is the social-app plan.
- Added the six required sections, Phase 0 (D1-D11), a *Phase fields* block on every task, the
  close-out task, and this log.
- Splits, ids kept: M1.9 a-c, M1.11 a-d, M1.12 a-e, M1.13 a-d, M1.3 a-e, M1.15 a-c, M1.5 a-e,
  M1.7 a-b, M2.1 a-d, M2.4 a-c, M2.7 a-d, M4.3 a-b. M4.3a is new work (the posture mechanism).
- Hedges resolved or converted: "fetched or refused" is D6; "its own probe first" is D7; "the
  default values are put to the owner" is Open Questions 1; "on dates the owner agrees" is 6.

**Confirmed:**
- Every croft file:line the plan cites was opened and matches, apart from the four corrected
  above; the spec line citations match (Verified Assumptions 21).
- Release tags are in order across the family: v0.1.0 (M2.6), v0.2.0 (identity M3.6), v0.3.0
  (M4.7), v0.4.0 (helpers M5.4).
- Every sibling task id this plan gates on exists (MH.3, MH.4, MH.6, MH.7, MH.8, M2.2, MR.2,
  MR.4, MR.5, M0.1, M0.3, M0.5, M3.4, M3.7, M5.1).
- No dependency cycle inside the plan.

**Not done in this pass:** no test, build or device run (analysis only); iroh, iroh-gossip and
openmls behaviour was not read from library source (D5, D9, M1.10 carry it); the discovery
experiment paths under M1's Grounding other than the five opened were not re-opened.

### Pass 1: Gap-analysis step, cross-plan re-check — 2026-12-21

Run in the session that wrote this plan (a fork of it), not a fresh context. Input: the fresh
agent's cross-plan agreement check, worktree `grounding/review-2/K-cross-plan-agreement-check.md`
(findings 1-28). Every finding naming this plan was opened here and on the other side (siblings
read-only, cited by task id because they were being edited at the same time).

**Found (confirmed):**
- 2: M4.3a and M4.7 leaned on social-app A5 as one task, which also carries the helper surfaces.
- 3: M4.4 leg 2 needs M5.1's code; M4.7 depends on M4.4; the helpers plan gates M5.1 on M4.7.
- 4: M1.9 gates on the whole MH exit, which needs invariants about code M1 builds.
- 5: "the identity plan" was used here for the identity-and-pairing plan (six places).
- 6: the header omitted the parent's ACCEPTED; M1.9a named it; M1.10 named nothing.
- 7: this plan said the helpers plan reserves ADR 0005; the session-state plan holds it.
- 8: M2.6's gates did not name social-app A3; M2.7c read as needing A3's screen first.
- 9: Open Questions 13 left ownership of the `android/social` Kotlin unsettled.
- 11: "received on another device", a bare `delivered`, and two spellings of the no-path sentence.
- 12: M1.5 said "no production code is expected" while M1.5d and M4.6 need a follow rule and a
  fork screen nobody builds.
- 13 (item 5), 16: M1.7b puts an importer in the harness and M1.7a a subcommand on `croft-peer`,
  neither stated as a hand-off.
- 14: the retag list was attributed to "the application pass (spec-proposals plan)"; that plan
  has no such task.
- 15: M4.4 gave the profile rows to the spec-proposals plan; the helpers plan's M5.3 owns them.
- 17: no line here took MR.2's re-timing, MR.0's baseline, the "dev-only" wording, test-rig D3's
  shared probe, or the stale-seal scenario's re-pointing.
- 19: five wrong Open Questions numbers (M1.3c, Delivery shape and M4.4, M1.16, M1.5e, M4.5).
- 20: M4.7 named no version file.
- 21: the executors "built by the task that first needs it" were claimed by no task here.
- 22: "decision 23's model 3" is the true-up's owner decision 23; M1.13 cited plan decision 26
  (the rig) where 22 (the ring's tags) is meant.
- 23: decision 24's group names M1.16 as well as the first five.
- 24: M2.1d and M1.12c run at T2 only with no stated reason (plan decision 31 asks for one).
- 26: no build worktree was named. 18, in part: M2.7d carried no device tag.

**Refuted or no change here:**
- 10: this plan's "§6.7 is not re-tagged from this table" stands. No parent decision row says
  otherwise (row 22 is about the ring's tags); the parent's line is the side to correct.
- 11, in part: test function names that abbreviate a status (`..._received_on_another_device`)
  are identifiers, not status words, and stay.

**Left for the owner (stated and tagged, not resolved):** 3 (Open Questions 4, walk item P1-6);
4 (Open Questions 16, P1-8); 6 (Open Questions 15, P1-1); 12 (Open Questions 17, after the M0.3
walk).

**Concurrency:** no change; still sequential.

**Changed:**
- Header "Waits on"; the sibling's name throughout; ADR wording in Documentation Impact and
  Open Questions 14; the application pass named as the `drystone-apply` feature's work.
- § Phases gains three standing notes: cross-plan discovery cites, executors, and the
  `android/social` ownership rule. D1 lists missing executors.
- M1.9a/b, M1.10, M1.13 header and M1.13c, M1.3c, M1.15, M1.16, M1.5 preamble and M1.5d,
  M1.12c, M1.14 (now a and b), M1.7a/b, M2.1c/d, M2.7c/d, M2.6 (now a and b), M4.3a, M4.4, M4.5,
  M4.6, M4.7, MC.
- Open Questions: 4 restated as a cycle; 12, 13, 14 settled; 15, 16, 17 added. Question
  numbers kept; new ones appended so no cite moved.
- Documentation Impact: SHARED-CODE row, the "dev-only" files.

**Confirmed:**
- Release tag order, the task ids of every sibling gate, and plan-decision citations other than
  the two corrected.
- Row 24's group, row 31's rule and true-up owner decisions 15, 21, 23, 26 were read on
  2026-12-21 and match what the corrected lines now say.

**Could not settle:** whether "T1 and T2 or a stated reason" is also owed by scenario-free
tasks (M1.10, M1.8); left for Pass 2.

### Pass 1: Gap-analysis step, walk answers applied — 2026-12-21

Run by a fresh agent applying the owner's recorded answers, not by the session that wrote the
plan. Source: the workspace ledger `worktrees/drystone-apply/ROADMAP-DECISIONS.md`, sections
"The Pass 1 walk: answers", "The Pass 1 walk: the last four items", "Pass 2, carried items for
other plans", and the two DRAFTED notes (people plan; persona-identity plan). Siblings read
only, cited by task id; other agents were editing them at the same time. Base: croft
`origin/main` `a5a154f`, worktree HEAD `9053ca0`; discovery `origin/main` `1c3be6b`.

**Found:**
- P1-1, answered "12": looking may start, building waits. Nothing in this plan is looking.
  M1.10 had no dependency and Open Questions 15 was open.
- P1-2, answered "I think 5 and that includes 4 potentially?": the people plan (croft
  `plans/2026-12-21-plan-people.md`) is the home of the social graph for messaging; its PP.1b
  reads M2.1's persisted peers and M2.7a's removed set, and its PP-D1 asks how each is keyed.
  Nothing here said the set has a second reader.
- P1-3, answered "8": the persona-identity plan exists (discovery
  `alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md`). Its question 12 is this
  plan's Open Questions 3 (walk item P1-7), and its IF.D2 runs D8's probe.
- P1-5, P1-6 and P1-8, answered together, "Accept all as recommended": the B+7 split, the
  relay leg into M5, and the rig's staged exit with M1 adding the invariants it builds for.
- Carried items: four device tags sat inside code spans, where the workspace's queue script
  skips them; no release task named the dry-run tag form; D3 read "the real-constraints plan's
  results" with no home named; the rig's "delivered or lapsed, never both, never neither"
  leaves out two resting states of the status words.
- The `zero-neighbours` scenario (M1.4) was named as a wiring test and sat in no write-set.
- Stale base facts: croft `origin/main` `97c41eb`; "the ten plans of the family".

**Changed:**
- Header: Status; "Waits on" (parent ACCEPTED for every task; MH's exit as the owner defined
  it; persona-identity IF.4; the people plan through A3; M5.1 removed); the family count.
- Verified Assumptions: the base refreshed, with the two diffs that show only `plans/` moved.
- M1.9 gate, M1.9a, M1.9b, M1.10: dependencies restated against the answers.
- Invariants owed to the rig, each with a must-catch, placed in the task that builds what is
  checked: ring convergence in M1.13d; the held-message invariant, reworded to "exactly one
  resting state" over D2's list, and "no status without its evidence" in M1.3e-i (M1.3e is now
  two steps); both widened in M1.15d (a new lettered part) and for `offered` in M1.4b (M1.4 is
  now a and b, and M1.4b also takes the `zero-neighbours` scenario file).
- M1.5 title and probe, M1.5e, M1.5 Risks, the M1 Exit: B0 to B+6 plus the
  departure-against-ban half of B+7. Dormancy and re-entry are recorded as later work in M1
  and in MC, with no task written.
- M4.4 is the no-helper leg only (title, probe, success, gates, fields); M4.7's dependency
  note; the M4 Exit; Delivery shape's calendar line.
- M2.1a and M2.7a name the people plan's PP.1b and PP-D1; M2.7c and M2.7d name PP.1b beside A3.
- D8 and M1.15a point at persona-identity IF.D2, IF.4 and its questions 12 and 13.
- The dry-run tag form in Delivery shape, M2.6a, M2.6b and M4.7. Device tags written bare in
  M2.7d, M2.6, the M4 task preamble and M4.4. D3 and Documentation Impact name the Measured
  tables in `docs/PLATFORM-POSTURE.md`. Documentation Impact: croft `CLAUDE.md` at M1.5e covers
  the departure half only; twelve plans.
- Open Questions 4, 5, 15, 16 marked ANSWERED with the quote; 3 kept open and pointed at the
  persona-identity plan. Four "Decided by agent" lines added.

**Gap-analysis step re-run on the changed parts:**
- Dependencies: M1.13d, M1.3e-i, M1.15d and M1.4b each depend on test-rig MH.2 (the checker)
  and on the part before them; MH.2 depends on nothing of M1 under the staged exit. M4.7 has
  no path to M5. A3 depends on M2.7a to c and PP.1b; PP.1 gates on M2.1 and M2.7a; M2.7d
  depends on A3. No cycle found.
- Write-sets: M1.13d three (scenario; checker with its test as one unit; the evidence line);
  M1.3e-i one; M1.3e-ii three; M1.15d one; M1.4a three; M1.4b two. M4.4 one.
- Moved work: a search of this file for `dormancy` and `re-entry` finds them only in M1.5's
  statement that they left, the Later work paragraph, MC and the Open Questions; no task,
  exit or scenario depends on either.
- Reverse search: `invariants.rs` has 0 hits in croft outside `plans/` (the harness does not
  exist, Verified Assumptions 22), so the checker's path is the test-rig plan's and D1's.

**Confirmed:**
- The eight-word status list is not restated here; resting states are read from D2.
- Plan decision 20's two legs stand; only where the second is run changed.
- Release tags stay in order; the dry-run form matches the release-path plan's Delivery shape.
- Concurrency: unchanged, sequential.

**Differs from a sibling, reported to the main session:** the test-rig plan's hand-over table
(MH.2) names M1.3 for the held-message invariant, M1.15 for "no status without its evidence"
and M1.5a for ring convergence, and says it is corrected to this plan's ids. The ids here are
M1.3e-i (both of the first two, for the words M1.3 makes), M1.15d and M1.4b (widening), and
M1.13d for ring convergence, because `ring-sibling-week-behind` is the first scenario that
runs a ring on the rig and it comes before M1.5a.

**Not settled here, reported to the main session:** the test-rig plan says the integrity
replay "joins this checker when that task lands, by that task" (M1.7a); M1.7a's write-set is
already three files and does not name the checker. Left for Pass 2 as a risk target. The
helpers plan carries the relay leg as its M5.1f (read 2026-12-21); the parent's ladder must say where B+7 is completed, which is not this file's to write.

## Execution Log

Empty. Nothing is started.

## Next pass

Paste: `/phase-plan pass2 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-delivery-engine.md`

- **Plan:** the path above. **Pass file:** `skills/phase-plan/pass2.md`.
- **Base:** croft `origin/main` `a5a154f` (re-check: `git -C <croft worktree> rev-parse
  origin/main`); discovery `origin/main` `1c3be6b`. **Branch / worktree:**
  `claude/drystone-apply`, `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft`.
  The plan work is on the open PRs croft #39 and discovery #89. The family is twelve plans.
- **Commit OK:** none standing. The main session commits; push and PR without asking; merge on
  the owner's word.
- **Locked decisions:** parent plan decisions 14-17, 20, 24, 25, 29, 30, 32 (the acceptance
  rule; signed plaintext in the queue; two techniques; the status words and the primary-device
  default; two cellular legs; the prerequisites first; stable port plus local announcement; the
  hotspot rung; take-back before the first release; bounds). Task ids are kept; parts are
  lettered. The owner's walk answers of 2026-12-21: building waits on the parent ACCEPTED
  ("12"); the people plan is the home of the graph; M1 ends at B+6 plus the
  departure-against-ban half of B+7; the relay cellular leg is run in M5; the rig exits with
  the invariants checkable today and M1's tasks add the rest.
- **Open items:** Open Questions 1-3, 6-11 and 17 (4, 5, 15, 16 answered; 12-14 settled);
  D1-D11. Question 3 is walked in the persona-identity plan as its question 12.
- **Risk targets for Pass 2, in order:** (1) M1.9b: is one "empty slot" rule sound when the
  slot key has no group, and do live fold and rebuild agree; (2) the peer driver (M1.3c): is it
  the right seam, and does it leave the test-rig's `croft-peer` coherent; (3) M1.11d and D4: a
  returning client draining missed commits with no meer; (4) the `FoldContext` unit counted as
  one write-set entry; (5) whether `departure-vs-ban` (M1.5e) can pass without the token-return
  code, and whether the four invariant parts (M1.13d, M1.3e-i, M1.15d, M1.4b) each have a
  must-catch that reaches the checker through a scenario run; also M1.7a's integrity replay,
  which the test-rig plan says joins the checker and no write-set here names; (6) M1.15 with no
  ring type in the client;
  (7) whether any wiring test named here would pass with its feature unwired; (8) the
  cross-plan rulings of 2026-12-21 (part-level dependencies on the social-app plan, the
  `android/social` ownership rule, M2.6a/b), which no fresh reader has seen.
- **Pass 2 deliverable:** three lens reviews (outcome and failure walk; outward consistency
  with the parent and siblings; facts against code), every claim re-checked by the main
  session, findings folded in, and a `Pass 2: Independent review` entry. **Done when:** no
  BLOCKER stands unanswered and the owner's questions are walked.
