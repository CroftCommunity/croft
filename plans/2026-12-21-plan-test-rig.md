# The test rig — a first-class harness for messaging with no centre

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. Pass 1 and its gap-analysis step done 2026-12-21,
the owner's walk answers (P1-1, P1-8) applied the same day; next Pass 2. This is one plan of a
family of twelve (the parent, nine children, the people plan and the persona-identity plan); it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestone MH; every later milestone runs on it. Owns task ids MH.1–MH.8 and, with their first-draft ids kept, M1.1, M1.2 and M2.2 (the parent's milestone numbers M1 and M2 are otherwise the delivery-engine plan's).
**Waits on:** the parent plan ACCEPTED (M0.6). The owner, 2026-12-21, on what may start before that (walk item P1-1, option 12, "looking may start, building waits"): "12". For this plan that means every task and every throwaway spike waits on ACCEPTED; the only work of the family that may start earlier is the real-constraints plan's witnessed run and its reading tasks. Takes the wake model's numbers from the real-constraints plan when they exist; does not wait for them.
**Gates:** the delivery-engine plan's M1 gates on this plan's Exit as § Exit now defines it (walk item P1-8): the rig exits with the invariants checkable today, and the rest arrive with the code they check.
**Standing principle (first line of every milestone):** all with local authority, REQUIRING no
central authority or processing, BUT able to leverage it when desired.
**Evidence:** every Success and Exit states `tag (fidelity rung, stand-ins)` in the spec's A.9
terms (plan decision 23). **Paths:** paths are relative to this repository (croft) unless they start `alpha/` or `beta/`, which are in discovery; `§` and `P2:` cite the Drystone spec in discovery `beta/drystone-spec/`.

## Problem Statement

croft has per-crate tests and N=2 loopback tests. It has no scenario format, no controlled
clock, no fault injection, no way to split a group, no multi-process harness and no check that
runs under every scenario. The first draft of the parent plan said every scenario would be
proven on the laptop before a phone saw it, and its task list did not do that: one scenario
skipped the real-copies tier, one never left simulation, one had no harness scenario, and the
planned fault layer sat above gossip where it could not separate anything (review M7, M12, M17).
A green result on that rig would have proved nothing about partition, stale seals, or the base
case surviving the arrival of helpers.

## Approach

Three tiers on one scenario format with the same invariants: T1 in-process with a wake-model
clock, seeded randomness and the real MLS key layer; T2 several real copies on one host over
real iroh gossip, with faults injected at a transport seam and partitions made at the network
level; T3 the registered phones plus laptop peers. Each fault and each invariant ships with a
scenario it must catch and one it must pass. The all-helpers-off library is a permanent CI gate.

## Reasoning

The owner (2026-12-21): *"extend the plan and build the test rig in a robust way as a first
class citizen"* (parent plan decisions 26, 31, 34, 36). Building it ahead of the delivery engine
means the first line of queue code is written against a rig that can already fail it. Real MLS
at T1 is what makes the stale-seal class of failure (review B2) visible in simulation.

## Verified Assumptions

Checked 2026-12-21 against the croft worktree at `739c50a` (plans-only ahead of `origin/main`
`97c41eb`) and the shared discovery checkout. Read-only; nothing was built or run for this pass.
Anything not listed here is unverified and is carried by a discovery task or an open question.
Base refreshed 2026-12-21 when the walk answers were applied: croft `origin/main` is now
`a5a154f` (croft PR 38 merged; the only change since `97c41eb` is the social-app plan file, so
no row below is touched) and discovery `origin/main` is `1c3be6b`. This plan's edits ride croft
PR 39; the discovery side of the family rides discovery PR 89.

| # | Fact | Evidence |
|---|---|---|
| V1 | `bin/` holds only `croft-arc`; there is no `croft-peer` and no `harness/` directory or `HARNESS.md`. | `ls bin` → `croft-arc`; `ls harness HARNESS.md` → no such file. Workspace members: root `Cargo.toml:8` (ten crates, none a harness). |
| V2 | The gate is `make gate`: `verify`, `cargo test --workspace`, the Kotlin bindings script, `./gradlew testDebugUnitTest`. A new workspace crate's tests therefore run in the gate with no workflow change. | `Makefile:73-77`; `.github/workflows/ci.yml` job `gate` runs `make gate`. |
| V3 | CI has four jobs in `ci.yml` (`gate`, `core-purity`, `ports-and-ffi`, `shell-apple`), triggered on `pull_request` and push to main. The only `schedule:` trigger in the repository is in `security.yml:24`. | `.github/workflows/ci.yml`; `grep -rn schedule .github` → one hit. |
| V4 | `core-purity` checks `chat-core` for wasm only. Its clippy and fmt steps cover `social-tree-core` and `call-core`, and only those two crates have a `clippy.toml` with the clock lints. `chat-core` has none. | `ci.yml` job `core-purity`; `find . -name clippy.toml` → `core/social-tree-core/clippy.toml`, `core/call-core/clippy.toml`. |
| V5 | `LamportSource` is a port trait in `social-tree-core`, with a mock beside it; no `Clock` or `Rng` trait exists anywhere in the workspace. | `core/social-tree-core/src/ports/mod.rs:108`, mocks from `:262`; `grep -rnE 'trait Clock\|trait Rng'` → 0 hits outside `plans/`. |
| V6 | `chat-core` reads no clock and no randomness today. | `grep -rnE 'SystemTime\|Instant::now\|rand::\|thread_rng\|OsRng' core/*/src` → 0 hits. |
| V7 | The in-process chat session already seals with real openmls: `croft_ffi::session::Session` holds an `OpenMlsKeyLayer` and exposes `open`, `create_group`, `invite`, `accept_invite`, `send_sealed`, `receive_sealed`, `open_sealed`, `mls_epoch`. `croft-ffi` builds as a `lib` as well as a `cdylib`, so a Rust crate can depend on it. | `ffi/src/session.rs:28-29, 76, 127, 215, 521, 785, 823, 865, 898, 980`; `ffi/Cargo.toml:20`. |
| V8 | A seal MLS cannot open comes back as `SessionError::Refused` with words ("an epoch this device cannot reach"); a fold refusal returns `Ok(false)`. Which of the two a seal from an older epoch produces is NOT verified (D3). | `ffi/src/session.rs:810-866`. |
| V9 | The surfaces the plan calls `Link` and `ChatSession` are `GossipLink` (`ffi/src/link.rs:76`, constructor `start(signing_key, group_id, peers)` at `:91`) and `ChatSession` (`ffi/src/lib.rs:456`, constructor `open(path, signing_key)`). | the cited lines. |
| V10 | There is no transport port: `transport-iroh` implements no core trait, as a recorded ADR-0003 deviation whose revisit trigger is a second transport. | `ports/transport-iroh/Cargo.toml:5-8`. |
| V11 | The social transport is built with `RelayMode::Disabled`, and it already observes `NeighborUp` / `NeighborDown`. | `ports/transport-iroh/src/transport.rs:191, 253, 257`. |
| V12 | About twenty live endpoints across several test processes stall swarm formation past 60 s; two explanations were refuted, the cause is unnamed, and tests serialize through `SwarmLock`. | `ports/transport-iroh/src/testing.rs:5-26, 59, 73`. |
| V13 | The locked gossip library is iroh-gossip 0.101.0. It remembers message ids for 90 s (cache 30 s). It ships a `simulator` feature, a `sim` binary and `tests/sim.rs`. | `Cargo.lock:2097-2098`; registry source `iroh-gossip-0.101.0/src/proto/plumtree.rs:325-326`; its `Cargo.toml:60, 83-85, 98-99`. |
| V14 | `croft-ffi` installs no `tracing` subscriber on Android: `tracing-subscriber` is a dev-dependency only, and the Android-only dependencies are `jni` and `iroh-dns`. The JNI context hook is bound to the calling app's package name and only the calling app calls it. | `ffi/Cargo.toml:57, 63-69`; `ffi/src/android.rs` (`Java_ing_croft_call_net_CroftAndroid_installContext`); `grep installContext android` → `android/app` only. |
| V15 | `make logcat` filters the calling app's tag only. | `Makefile:52-53` (`ing.croft.call:V`). |
| V16 | The prior art exists where the parent says: a seeded `Scenario` with a logical clock and deterministic RNG, and forage's scenario library. | discovery `alpha/Proofs/lineage-groups/crates/lineage-sim/src/lib.rs:35-52`; `forage/scenarios/` (ten files, `index.js` among them). |
| V17 | No status word of the delivery vocabulary exists in code yet: `held` / `lapsed` appear only as a local field name in two fold test helpers. | `grep -rnwE 'lapsed\|Lapsed\|held\|Held'` over `core ports ffi/src bin android/social/src` → hits only in `core/social-tree-core/tests/{fold_pins.rs,common/mod.rs}`. |
| V18 | Parent decisions 23, 26, 27, 31, 34, 36 and decision 6 item 4 say what this plan says they say. | parent Decision log rows of those numbers; parent "maintainability deliverables" item 4. |

Not observed live, carried as risks: the harness sweep figures in § Grounding (46/46, 101/101,
21/21, 41/41) are from the review's sweep of 2026-11-29 and were not re-run for this pass.

## Documentation Impact

Reverse search, 2026-12-21, over the croft worktree, discovery `alpha/plans`, and the family:
`croft-peer` (5 files: this plan, delivery-engine, identity-and-pairing, the parent, the
independent review; 0 in code), `HARNESS.md` (this plan and the parent; 0 elsewhere), `harness/`
as a croft path (this plan and the review's grounding companion; croft's README, CLAUDE.md and
CHANGELOG use "workflow harness" for the Android journey tests, a different thing), `croft-arc`
in docs (README.md, CLAUDE.md, TODO.md, CHANGELOG.md, `shell/apple/README.md`,
`ops/RUNBOOK-two-device-call-test.md`, `ci.yml`), `logcat` (37 lines across `Makefile`, `ops/`,
`env/`).

- `HARNESS.md` (new, croft root) — what each tier can and cannot prove; created in M1.1a with the
  T1 section, extended by the task that adds each tier or fault (M2.2a, MH.3b, MH.4, MH.6).
- An ADR for the social transport seam (new, under `docs/adr/`; it takes the next free number at write time; `docs/adr` holds 0001–0004 today and `0005` belongs to the accepted session-state plan, `plans/2026-09-28-plan-session-state.md:253`. No plan of this family names an ADR number) — the seam under the social transport, replacing
  the ADR-0003 deviation recorded in `ports/transport-iroh/Cargo.toml:5-8`; MH.3a. The comment in
  that `Cargo.toml` is corrected in MH.3a, the task that makes it stale.
- `.github/workflows/ci.yml` — the `chat-core` clippy and fmt steps (M1.2a); clippy and fmt steps
  for the new crates `croft-harness` (M1.1a) and `croft-peer` (M2.2a), following the file's own
  rule that an arm arrives in the commit that adds the crate; the helpers-off job and the
  scheduled sweep (MH.6).
- `CLAUDE.md` (croft) — the status paragraph gains the rig when B0 runs at T1 (M1.1a) and the
  headless peer when it runs (M2.2a), per gate G2 (no claim before it has run).
- `README.md` (croft) — the "workflow harness" sentence at `:21` is the Android journey harness;
  one sentence distinguishing it from `harness/` lands in M1.1a.
- `CHANGELOG.md` `[Unreleased]` — an entry per task that changes what a consumer runs: the Android
  log sink (MH.8). The rig itself is not consumer-facing; one line under a tooling heading at
  close-out.
- `Makefile` — the `logcat` target gains the social app's tag (MH.8a).
- An ADR for the `Clock` and `Rng` ports (new, under `docs/adr/`, next free number at write
  time) — the parent's Documentation impact names it and gave it no carrier; M1.2a carries it.
- `ops/RUNBOOK-s2-two-device-sealed-chat.md` — its logcat step (`adb logcat -s croft.social`,
  `:144`) is re-read against the new sink in MH.8b and corrected if the tag changes.
- `TODO.md:55` (E128) — checked off by MH.8b; discovery `alpha/ROADMAP_TODO.md` E128 likewise, in
  the discovery worktree, by the close-out.
- `CroftC/.claude/TESTBED.md` — no change planned; MH.8b's device run claims the Samsung under the
  existing rules.
- The parent's "Documentation impact" already names croft `HARNESS.md` and the two ADRs. The
  parent's table of the family has a State cell for this plan; the close-out updates it (a
  discovery PR).

## Delivery shape

- **PRs.** One per task or lettered part, each a branch of its own worktree
  (`worktrees/test-rig/croft`, branch `claude/test-rig`; the directory does not exist yet and is
  created when the parent is ACCEPTED). Merge order is the order of § Phases. Every PR is rebased
  on `origin/main`, pushed and opened without asking, and merged with a merge commit after the
  owner's word (workspace rule 2).
- **Gates.** croft's declared gate is `make gate`, run under the pinned toolchain
  (`PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"`, resolved with
  `rustup which cargo`, never bare `cargo`). CI: `gate`, `core-purity`, `ports-and-ffi`,
  `shell-apple`, `security / deps`, `security / secrets`. A new dependency is checked against
  `CroftC/.claude/SUPPLY-CHAIN.md` and the osv gate before the PR opens.
- **Enforcement proofs.** Four tasks add something that refuses (the clock lint in M1.2a, the
  helpers-off gate in MH.6, each fault's must-catch in MH.3b, each invariant's must-catch in
  MH.2). Each is watched refusing through the layer
  that runs it: a pushed branch or PR for the two CI checks, `cargo test` for the scenarios.
- **Device runs.** Only MH.8b touches a phone. It needs a claim file
  `CroftC/.coordination/claims/testbed--samsung.md` and a seat from
  `bash .claude/bin/device-queue.sh --have samsung`.
- **Privileged steps.** MH.4 may need root on the machine that runs it (Open Question 1).
- **Unattended jobs.** The scale sweep's `schedule:` trigger (MH.6) runs on GitHub's hosted
  runners; nothing unattended runs on the laptop.
- **Calendar.** None. MR's wake numbers are taken when they exist (header, "Waits on").
- **Before ACCEPTED.** Nothing of this plan. Phase 0's read-only probes are "looking", but D3 is
  a scratch test and the owner's answer to P1-1 lets only the real-constraints plan's witnessed
  run and reading tasks start early, so Phase 0 waits with the rest.
- **Rollback.** Every task is additive except M1.2a (a lint that can turn the gate red) and MH.3a
  (the transport moves behind a seam). Either is reverted by reverting its merge commit; no
  stored data and no release is involved, and no task of this plan cuts a release.

## Concurrency Map

All phases sequential: every task from M1.1b on edits the one `harness/` crate or the workflow
file `ci.yml`, and M2.2 and MH.3 both move the transport's public surface.

## Phases

The milestone below is the plan's phase list. A task is a phase in the skill's sense; a task
whose honest write-set was larger than three files is split into lettered parts under the same
id, the original text kept above them. Execution order: Phase 0, M1.1a–d, M1.2a–b, MH.1, MH.2,
M2.2a–c, MH.3a–b, MH.5, MH.4, MH.7, MH.6, MH.8a–b, close-out; M1.2c whenever MR.1 and MR.3 have
reported (it gates nothing here).

### MH — The test rig, first-class

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** A harness that can fail the queue before the queue exists, with its own tests and exit
(plan decisions 26, 34, 36). Built against the client as it is today (B0 works on the bench).

**Grounding.** What ran in the review's harness sweep (rustup 1.97.1, offline):
drystone-convergence 46/46, croft-chat default 101/101, croft `chat-core` 21/21, `transport-iroh`
41/41. None of that is this harness. Not run: croft-chat's real-gossip feature and its fault
scripts, which did not build offline; its two real-gossip test binaries report `ok` with zero
tests in a default run (a VERIFICATION false-green shape). There is no transport port
(`ports/transport-iroh/Cargo.toml:5-8`, a deliberate ADR-0003 deviation), so nothing can be
injected under it. An in-process fault layer sits above gossip, which forwards before the
application sees a frame, so it cannot partition and never fires `NeighborDown`/`NeighborUp`.
Gossip dedups by content hash for 90 s. About twenty live endpoints on one host stall swarm
formation past 60 s, cause unproven (`ports/transport-iroh/src/testing.rs:5-26`). iroh-gossip's
own seeded simulated-time simulator is prior art to read first.

### Phase 0: Discovery (no production code)

Read-only probes and throwaway spikes, run before the task that cites them. Findings go into
§ Verified Assumptions; a finding that changes a task changes this plan first.

- [ ] **D1: Which scenario events can today's session execute?**
  - **Probe:** read `ffi/src/session.rs` and `core/chat-core/src/model.rs` (`Intent`) and list,
    for each of M1.1's fourteen events, the call that performs it or "no call exists".
  - **Success criteria:** a table of event → call or missing, with the task that builds each
    missing one (expel and leave are the departure arc, recorded in croft `CLAUDE.md` as "still
    not built"; address change needs the stable port of M2.1; mixed app versions needs two builds).
  - **Disposition:** throwaway; the table lands in `HARNESS.md` in M1.1b.
- [ ] **D2: Is `chat-core` clean under the lint M1.2a turns on?**
  - **Probe:** `cargo clippy -p chat-core --all-targets -- -D warnings --force-warn missing_docs`
    and `cargo fmt -p chat-core -- --check`, pinned toolchain, with a `clippy.toml` copied from
    `core/call-core/clippy.toml`.
  - **Success criteria:** the full output and exit code recorded; every finding listed.
  - **Disposition:** throwaway. If it is not clean, the clean-up is its own lettered part ahead
    of M1.2a, because an arm that is red on arrival teaches people to ignore it (`ci.yml`'s own
    note).
- [ ] **D3: What does a stale seal look like to the session?**
  - **Probe:** a scratch test: two sessions in one group, A seals at epoch n, the group advances
    to n+1 by an invite, B is offered A's epoch-n seal; record whether `receive_sealed` returns
    `Err(Refused)`, `Ok(false)` or `Ok(true)`, and the reason text. Shared with the
    delivery-engine plan's M1.10 (its MLS probe); whichever plan runs first records it and the
    other cites it as "test-rig D3" or "delivery-engine M1.10".
  - **Success criteria:** the observed result for one epoch behind and for two.
  - **Disposition:** keep-as-fixture; it becomes MH.1's scenario.
- [ ] **D4: What can be read from iroh-gossip's own simulator?**
  - **Probe:** read `iroh-gossip-0.101.0/tests/sim.rs`, `src/bin/sim.rs` and the `simulator`
    feature's dependency list in its `Cargo.toml:60`.
  - **Success criteria:** a paragraph saying whether its simulated-time network can carry our
    frames at T1, or is prior art for the format only; and what the feature would add to the
    lockfile.
  - **Disposition:** throwaway.
- [ ] **D5: How can one host separate gossip peers?**
  - **Probe:** read the review's harness sweep (`worktrees/drystone-apply/grounding/review-2/
    D-harness.md:225` names `pfctl`/`dnctl` with fixed UDP ports on macOS) and confirm from
    `ports/transport-iroh/src/transport.rs` whether the endpoint's bind port can be fixed today.
    No privileged command is run by this probe.
  - **Success criteria:** the candidate mechanisms for macOS and for the Linux CI runner, each
    with what it needs (root, fixed ports, a container), so Open Question 1 can be answered.
  - **Disposition:** throwaway.
- [ ] **D6: Which crate writes `tracing` events to the Android log?**
  - **Probe:** read the candidates' sources and licences against `CroftC/.claude/SUPPLY-CHAIN.md`
    and `DECISIONS.md`; confirm the `__android_log_write` route the parent's decision 6 item 4
    names against the NDK header; `cargo tree` for what each would add.
  - **Success criteria:** one named crate and version, or "a hand-written `MakeWriter` over
    `__android_log_write`", with the reason and the added packages listed.
  - **Disposition:** throwaway.
- [ ] **D7: Where do the wake and battery counters come from?**
  - **Probe:** read the real-constraints plan's MR.1/MR.3 output if it exists, and sweep G row 4
    (`grounding/review-2/G-background-execution-techniques.md`); list each counter with the
    Android API or `dumpsys` line that yields it.
  - **Success criteria:** each of the four counters of decision 6 item 4 mapped to a source, or
    marked "needs MR".
  - **Disposition:** throwaway.

- [ ] **D8: How does a scenario drive a phone at T3?**
  - **Probe:** read how the existing device runs are driven (croft `ops/RUNBOOK-s2-two-device-
    sealed-chat.md`, `CroftC/.claude/TESTBED.md` § Devices and its UI-driving notes) and list the
    candidate ways a scenario export could drive the social app on a registered phone (adb input,
    a debug-only intent, a person following a printed script), each with what it can and cannot
    assert. No device is touched by this probe.
  - **Success criteria:** one candidate named with its reason, and the task that would build it
    written into this plan or handed by id to the plan whose first phone run needs it (the
    delivery-engine plan's M2.5/M2.6). Until then no task builds a T3 runner (Open Question 7).
  - **Disposition:** throwaway.

**Done when:** D1–D8 are recorded with evidence, and any task they change has been changed here.

**Tasks.** (M1.1 and M1.2 keep their first-draft ids so the review's citations resolve.)
Each task keeps its text; the fields under it are this pass's additions.
- [ ] **M1.1 Scenario format and the T1 runner.** *Probe:* a Rust-typed scenario (builder +
  `#[test]`) with a TOML/JSON export for the T2/T3 runners and the diagnostics import, so one
  scenario value drives all three tiers; `forage/scenarios` and `lineage-sim` read first.
  Scenario = peers (N, personas, clients per persona, which client is primary), events (send,
  go-absent, return, flap, partition, heal, kill, restart, address change, clock skew between
  peers, mixed app versions, expel, leave), faults (drop / delay / reorder / duplicate), a **wake
  model** per peer (windows granted per simulated day, from MR.1/MR.3), invariants. Report: per
  scenario and assertion, pass / fail / tolerated, agent-readable; every failure prints the seed
  as a one-line re-run command. *Success:* B0 runs twice to the same logical end state and fails
  when its invariant is inverted (VERIFICATION shape 3); `Modeled (rung A for the seal, rung B
  for the carriage: a function stands in for the transport)`. *Disposition:* promote to
  `croft/harness/`. *Gates:* M0.6.
  - **M1.1a — the scenario value and the T1 runner, running B0.**
    - **Changes:** a new workspace crate `croft-harness` in `harness/`: the `Scenario` type and
      builder (peers, personas, clients, primary flag, events, faults, wake model, invariants as
      data), and `run_t1`, which drives one `croft_ffi::session::Session` per client in-process
      and carries sealed bytes between them by a function. `HARNESS.md` is created with the T1
      section. `ci.yml` gains the crate's clippy and fmt steps in `ports-and-ffi`.
    - **Call chain:** `make gate` → `cargo test --workspace` (`Makefile:74`) →
      `harness/tests/b0.rs` → `croft_harness::run_t1` → `Session::open` / `create_group` /
      `invite` / `accept_invite` / `send_sealed` / `receive_sealed` (`ffi/src/session.rs`).
    - **Wiring test:** `harness/tests/b0.rs::b0_runs_twice_to_the_same_logical_end_state` and
      `::b0_fails_when_its_invariant_is_inverted`. RED first because the crate does not exist.
    - **Depends on:** M0.6 (the parent ACCEPTED).
    - **Write-set:** `Cargo.toml` + `harness/Cargo.toml` (one unit: a crate and its
      registration); `harness/src/lib.rs`; `harness/tests/b0.rs`. Docs in the same commit, as
      their own unit: `HARNESS.md` + `ci.yml` + `README.md:21` + `CLAUDE.md` (see Risks).
    - **Risks:** the docs unit makes this four files by a strict count; if Pass 2 does not accept
      "the crate's registration and its docs" as units, the docs move to a part M1.1e. Swarm-free
      by design, so `SwarmLock` is not needed at T1. openmls draws its own randomness, so the
      seed governs the scenario (ordering, fault schedule), not the ciphertext.
    - **Done when:** (1) B0 (two clients, one message, read on the other) runs at T1 twice to the
      same logical end state, and the same scenario with its invariant inverted fails;
      (2) `cargo test -p croft-harness --test b0` green, and `make gate` green.
    - **Validation:** moderate — the wiring tests, plus one run by hand of the printed re-run
      line.
  - **M1.1b — the event and fault vocabulary, with honest refusal.**
    - **Changes:** the fourteen events and four faults as typed values; `run_t1` executes the
      ones D1 found a call for and refuses, by name and with a reason, a scenario that uses one
      it cannot execute. D1's table goes into `HARNESS.md`.
    - **Call chain:** `harness/tests/events.rs` → `Scenario` builder → `run_t1` → the event's
      executor → `Session`.
    - **Wiring test:** `harness/tests/events.rs::every_executable_event_changes_the_end_state`
      and `::an_event_the_runner_cannot_execute_is_refused_by_name`.
    - **Depends on:** M1.1a, D1.
    - **Write-set:** `harness/src/scenario.rs`; `harness/tests/events.rs`; `HARNESS.md`.
    - **Risks:** a silently skipped event would make every later scenario a false green; the
      refusal test is the guard. The executors D1 finds missing are owned by later tasks
      (Decided by agent 2).
    - **Done when:** (1) a scenario using go-absent, return, kill and restart runs at T1, and
      one using an unexecutable event is refused with that event's name;
      (2) `cargo test -p croft-harness --test events`.
    - **Validation:** narrow.
  - **M1.1c — the report and the seed re-run line.**
    - **Changes:** a per-scenario, per-assertion report (pass / fail / tolerated) as JSON lines;
      every failure prints the seed as a one-line re-run command.
    - **Call chain:** `harness/tests/report.rs` → `run_t1` → `Report` → the printed line → a
      second `run_t1` with that seed.
    - **Wiring test:** `harness/tests/report.rs::the_printed_seed_reproduces_the_same_failure`.
    - **Depends on:** M1.1a.
    - **Write-set:** `harness/src/report.rs`; `harness/tests/report.rs`.
    - **Risks:** "tolerated" can become a place to hide failures; a tolerated assertion must name
      the Open Question or task that tolerates it, and the test asserts the field is required.
    - **Done when:** (1) a failing scenario prints one line which, pasted, fails the same
      assertion; (2) `cargo test -p croft-harness --test report`.
    - **Validation:** moderate — paste the line by hand once.
  - **M1.1d — the export and import.**
    - **Changes:** the scenario serialized to JSON and read back, the same value the T2 and T3
      runners take (Decided by agent 1).
    - **Call chain:** `harness/tests/export_roundtrip.rs` → `Scenario::to_json` →
      `Scenario::from_json` → `run_t1`.
    - **Wiring test:**
      `harness/tests/export_roundtrip.rs::an_exported_scenario_runs_to_the_same_end_state`.
    - **Depends on:** M1.1b.
    - **Write-set:** `harness/src/export.rs`; `harness/tests/export_roundtrip.rs`;
      `harness/Cargo.toml`.
    - **Risks:** "the diagnostics import" in the task text is two things. The importer that
      reads a client's diagnostics export back into a fresh store is built in this crate by the
      delivery-engine plan's M1.7b (its round-trip test), on the export M1.7a defines; this part
      builds only the scenario's own export and import. Turning a phone's export into a T1
      scenario (parent decision 6 item 5, "from M4") has no task in any plan (Open Question 3).
    - **Done when:** (1) B0 exported, imported and run ends in the same logical state as B0 built
      in Rust; (2) `cargo test -p croft-harness --test export_roundtrip`.
    - **Validation:** narrow.
- [ ] **M1.2 `Clock` and `Rng` as ports, driven by the wake model.** *Probe:* `trait Clock` and a
  seeded RNG port beside `LamportSource`; cores take them as parameters, never read them; the
  clock advances only as the scenario's wake model grants. Extend the clock lint to `chat-core`.
  *Success:* `core-purity` green with `chat-core` in it, and a deliberate `SystemTime::now()` in
  `chat-core` is refused by the CI job (watched through a pushed branch). *Gates:* none.
  - **M1.2a — the ports and the lint.**
    - **Changes:** an ADR for the `Clock` and `Rng` ports, recorded first as its own commit
      (invoke the adr agent; next free number at write time; the parent's Documentation impact
      names this ADR). `trait Clock` and a seeded-randomness port beside `LamportSource`
      (`core/social-tree-core/src/ports/mod.rs:108`) with mocks beside the existing mocks; a
      `clippy.toml` for `chat-core` with the clock lints; `core-purity` gains `chat-core`'s
      clippy and fmt steps.
    - **Call chain:** CI job `core-purity` → `cargo clippy -p chat-core` → `core/chat-core/
      clippy.toml`. For the ports: `harness` → the traits (M1.2b is their first caller).
    - **Wiring test:** the refusal, watched through the layer that runs it: a pushed branch that
      adds `SystemTime::now()` to `core/chat-core/src/update.rs` turns `core-purity` red, and the
      branch without it is green. The run URLs are recorded in the Execution Log.
    - **Depends on:** D2.
    - **Write-set:** `core/social-tree-core/src/ports/mod.rs`; `core/chat-core/clippy.toml`;
      `.github/workflows/ci.yml`. The ADR file is its own commit ahead, as in MH.3a.
    - **Risks:** the ports have no production caller until the delivery engine's queue (M1.3); in
      this plan their caller is the harness. If M1.2b slips, the traits are dead code. The lint
      covers `std::time` only; a randomness read in a core is not linted (Open Question 4).
    - **Done when:** (1) a clock read in `chat-core` cannot merge; (2) the two CI runs above,
      plus `make gate` green locally.
    - **Validation:** moderate — the refusal is watched in CI, not inferred from the config.
  - **M1.2b — the wake-model clock drives the runner.**
    - **Changes:** a `WakeClock` in the harness implementing `Clock`, advancing only as the
      scenario's wake model grants windows; `run_t1` schedules events through it.
    - **Call chain:** `harness/tests/wake_clock.rs` → `run_t1` → `WakeClock` → `Clock`.
    - **Wiring test:** `harness/tests/wake_clock.rs::
      an_event_outside_every_granted_window_does_not_run` and
      `::a_year_of_simulated_days_runs_in_under_a_second`.
    - **Depends on:** M1.1a, M1.2a.
    - **Write-set:** `harness/src/clock.rs`; `harness/tests/wake_clock.rs`.
    - **Risks:** until MR.1/MR.3 report, the wake model's numbers are stand-ins and every result
      that depends on them says so in its evidence tag. The stand-ins live in one named table in
      `harness/src/clock.rs`, so M1.2c replaces one thing.
    - **Done when:** (1) a peer granted no window in a simulated day performs nothing that day;
      (2) `cargo test -p croft-harness --test wake_clock`.
    - **Validation:** narrow.
  - **M1.2c — the real-constraints plan's numbers taken in.** (Added by the cross-plan re-check:
    that plan hands its wake-model table to "test-rig M1.1 and M1.2", and no part here received
    it.)
    - **Changes:** the stand-in table is replaced by the measured windows per day and their
      lengths from the real-constraints plan's MR.1 and MR.3 results, which are the dated
      "Measured" tables in `docs/PLATFORM-POSTURE.md` (that plan's Exit; it has no other results
      file); each default cites the MR task, the table and the run it came from; the address-change event's default timing cites MR.4.
      `HARNESS.md` stops calling the numbers stand-ins.
    - **Call chain:** `harness/tests/wake_clock.rs` → `run_t1` → `WakeClock` → the defaults table.
    - **Wiring test:** `harness/tests/wake_clock.rs::
      the_default_wake_model_grants_the_measured_windows` (RED while the table holds stand-ins,
      because it asserts the measured values and their source field).
    - **Depends on:** M1.2b; the real-constraints plan's MR.1 and MR.3 (and MR.4 for the address
      change). This part does not gate MH's Exit: the header's rule stands, the rig takes the
      numbers when they exist and does not wait for them.
    - **Write-set:** `harness/src/clock.rs`; `harness/tests/wake_clock.rs`; `HARNESS.md`.
      `docs/PLATFORM-POSTURE.md` is read, never written, by this part.
    - **Risks:** every scenario result recorded before this part was computed on stand-ins;
      results that depend on the wake model are re-run after it and the earlier figures are not
      quoted as evidence.
    - **Done when:** (1) a scenario with the default wake model grants exactly the windows MR
      measured; (2) `cargo test -p croft-harness --test wake_clock`.
    - **Validation:** narrow.
- [ ] **MH.1 Real openmls at T1.** *Probe:* T1 seals with the real key layer, so the class of
  failure behind review B2 is visible in simulation. Two runs are not byte-identical; the plan's
  reproducibility claim is "same messages, same order, same end state", asserted at the logical
  layer and said so. *Success:* a scenario that advances the epoch and then offers a stale seal
  fails in T1. *Gates:* M1.1.
  - **Changes:** a stale-seal scenario from D3's fixture. The session already seals with real
    openmls (V7), so the work is the scenario and the logical-layer comparison, not a new key
    layer.
  - **Call chain:** `harness/tests/stale_seal.rs` → `run_t1` → `Session::send_sealed` at epoch n
    → `Session::invite` (epoch n+1) → `Session::receive_sealed` of the epoch-n bytes.
  - **Wiring test:** `harness/tests/stale_seal.rs::
    a_seal_from_a_past_epoch_fails_the_delivery_invariant` (must catch) and
    `::a_seal_from_the_current_epoch_passes_it` (must pass).
  - **Depends on:** M1.1a, D3.
  - **Write-set:** `harness/tests/stale_seal.rs`; `harness/src/lib.rs`.
  - **Risks:** the delivery-engine plan's M1.9 (the late-accept rule) and M1.10 (its MLS probe)
    change what a stale seal does; this scenario is then re-pointed by that plan's M1.14b, which
    owns the edit to `harness/tests/stale_seal.rs`, and is not deleted. Two runs differ in ciphertext; the comparison is
    of messages, order and end state.
  - **Done when:** (1) the rig reports the stale seal as an undelivered message; (2) `cargo test
    -p croft-harness --test stale_seal`.
  - **Validation:** narrow.
- [ ] **MH.2 A global invariant checker under every scenario.** The checker runs after every
  scenario and carries, at MH's Exit, the two invariants that can be checked against the code
  that exists today: no duplicate delivery, and fold determinism. *Success:* each of those two
  has a scenario that violates it and is caught, and a runner that skips the checker fails.
  *Gates:* M1.1.
  The owner, 2026-12-21, on walk item P1-8 (accepting the recommendation put to them: "the test
  rig finishes with the invariants checkable today; each M1 task that builds code an invariant
  checks adds that invariant and its must-catch fixture in the same task"): "Accept all as
  recommended". So the other three invariants of the first draft are not built here. Each is
  added to this checker, with its must-catch and must-pass fixture, by the task that builds the
  code it checks:

  | # | Invariant | Checkable when | Added by |
  |---|---|---|---|
  | 1 | No duplicate delivery | today | this task |
  | 2 | Fold determinism | today | this task |
  | 3 | Every message that was ever `held` ends in exactly one resting state, never two and never none | the queue and the statuses exist | the delivery-engine plan's M1.3e-i (statuses and the hold), widened by its M1.15d and M1.4b; `lapsed` arrives with its M1.3d |
  | 4 | No status shown without its evidence | acknowledgement exists | the delivery-engine plan's M1.3e-i, widened by its M1.15d (acknowledgement) and M1.4b |
  | 5 | Ring convergence | one persona runs on several clients | the delivery-engine plan's M1.13d |

  The delivery-engine plan names the exact part in each case; this table says what this plan
  hands over and is corrected to that plan's ids if they differ.
  Invariant 3 is reworded from the first draft's "delivered or lapsed, never both, never
  neither", which disagreed with the status words. The spec-proposals plan's M0.1 is the
  authority for the eight words, and under them a `held` message may also rest at `received on
  another of <persona>'s devices` or at a group count short of N of N (that plan's Open Question
  6). The invariant as handed over: a message never carries two resting states at once, never
  ends with none, and one that reached `delivered to <persona>` never becomes `lapsed`. The set
  of resting states is read from M0.1's walked document by the task that adds the invariant, not
  fixed here.
  - **Changes:** the checker (`invariants::check`), run by `run_t1` after every scenario and
    written so that an invariant is one registered value with its two fixtures, which is what
    lets a later task in another plan add one without editing the runner; invariants 1 and 2,
    each with one violating fixture and one passing fixture.
  - **Call chain:** every harness test → `run_t1` → `invariants::check` → `Report`.
  - **Wiring test:** `harness/tests/invariants.rs`, one must-catch and one must-pass for each of
    invariants 1 and 2, plus `::every_scenario_run_calls_the_checker` (a runner that skips the
    checker fails) and `::an_invariant_registered_without_a_must_catch_is_refused` (the guard on
    the hand-over: an invariant added later cannot arrive without its fixture).
  - **Depends on:** M1.1a, M1.1c.
  - **Write-set:** `harness/src/invariants.rs`; `harness/tests/invariants.rs`;
    `harness/src/lib.rs`.
  - **Risks:** invariants 3 to 5 are owed by other tasks, and a hand-over nobody collects is a
    silent gap; the registration guard above and the table in `HARNESS.md` (which lists all five
    with "present" or "owed by <task id>") are the two checks, and this plan's close-out reads
    that table. V17 still holds: no status word exists in code today. The parent's decision 6
    item 2 also has the harness run the integrity replay on every scenario; the replay is the
    delivery-engine plan's M1.7a (`verify_integrity`), and it joins this checker when that task
    lands, by that task. `HARNESS.md` is written by M1.1b and MH.3b around this task; the
    invariant table goes in with M2.2c's edit of that file if this task's write-set is held to
    three (Pass 2 to check).
  - **Done when:** (1) duplicate delivery and a non-deterministic fold are each caught by a
    scenario built to commit them, and an invariant offered without a must-catch is refused;
    (2) `cargo test -p croft-harness --test invariants`.
  - **Validation:** narrow.
- [ ] **MH.3 A transport seam.** *Probe:* a port under the social transport (an ADR, since
  ADR-0003 deviated on purpose), so T2 can inject drop, delay, reorder, and duplicate **on
  receive** (below gossip's dedup). *Success:* each fault has a must-catch and a must-pass
  scenario. *Gates:* none.
  - **MH.3a — the ADR and the seam.**
    - **Changes:** the ADR (number allocated when written; see § Documentation Impact); a trait under the social transport
      that `GossipTransport` implements, with `GossipLink` holding the trait object; the stale
      comment in `ports/transport-iroh/Cargo.toml:5-8` corrected.
    - **Call chain:** `ffi/src/link.rs::GossipLink::start` (`:91`) → the seam →
      `GossipTransport::start` (`ports/transport-iroh/src/transport.rs:118`).
    - **Wiring test:** the existing `ffi/tests/link_pins.rs` and
      `ports/transport-iroh/tests/loopback_gossip.rs` stay green through the seam, plus a new pin
      `ffi/tests/link_pins.rs::a_link_built_over_a_stand_in_seam_delivers_a_frame`.
    - **Depends on:** nothing in this plan; an ADR recorded first (invoke the adr agent).
    - **Write-set:** `ports/transport-iroh/src/transport.rs` + `ports/transport-iroh/Cargo.toml`
      (one unit); `ffi/src/link.rs`; `ffi/tests/link_pins.rs`. The ADR is its own commit ahead.
    - **Risks:** where the trait lives is the ADR's question (a core trait breaks "ports are held
      by the shell" unless it stays in `ports/`). The Android app and the Kotlin bindings ride
      this surface; `make gate` runs both. The helpers plan's M5.1 also wants an ADR on this
      transport (parent decision 34); one ADR or two is settled when the first is written.
    - **Done when:** (1) the social transport is reachable only through the seam and every
      existing test passes; (2) `make gate`.
    - **Validation:** moderate — `make gate`, and `make bindings`.
  - **MH.3b — the four faults, on receive.**
    - **Changes:** a fault layer implementing the seam around the real transport: drop, delay,
      reorder, duplicate applied to received frames, scheduled by the scenario's seed.
    - **Call chain:** `harness/tests/faults.rs` → the T2 runner (M2.2c) → `croft-peer` → the seam
      → fault layer → `GossipTransport`.
    - **Wiring test:** `harness/tests/faults.rs`, a must-catch and a must-pass per fault.
    - **Depends on:** MH.3a, M2.2c.
    - **Write-set:** `harness/src/faults.rs`; `harness/tests/faults.rs`; `HARNESS.md`.
    - **Risks:** the task text says "Gates: none", but the faults cannot be exercised without the
      T2 runner; this part is ordered after M2.2c. A layer above gossip cannot partition (the
      § Grounding point), which is why separation is MH.4's job and not a fifth fault here.
    - **Done when:** (1) each fault, injected, is caught by its must-catch scenario and tolerated
      by its must-pass one; (2) `cargo test -p croft-harness --test faults`.
    - **Validation:** moderate.
- [ ] **MH.4 A real partition.** *Probe:* per-peer blocking at the network level (socket
  filtering or separate network namespaces; the choice stated with its reason), so gossip itself
  is separated and `NeighborDown`/`NeighborUp` fire. *Success:* a 4|3 split in which a message
  sent on one side is provably absent on the other until heal. *Gates:* MH.3, M2.2.
  - **Changes:** a per-peer network block driven by the orchestrator, by the mechanism D5 and
    Open Question 1 settle; the `partition` and `heal` events executed at T2.
  - **Call chain:** `harness/tests/partition.rs` → the T2 runner → the block → the operating
    system → `GossipTransport`'s `NeighborDown` / `NeighborUp` (`transport.rs:253-257`).
  - **Wiring test:** `harness/tests/partition.rs::
    a_message_sent_on_one_side_is_absent_on_the_other_until_heal` and
    `::neighbor_down_fires_on_both_sides_of_the_split`.
  - **Depends on:** MH.3b, M2.2c, D5, Open Question 1.
  - **Write-set:** `harness/src/partition.rs`; `harness/tests/partition.rs`; `HARNESS.md`.
  - **Risks:** needs root or a container on at least one of the two hosts; a test that needs
    root cannot sit in `cargo test --workspace`, so where it runs is part of the answer.
    "Provably absent" is a negative: the test waits a stated bound longer than the measured
    delivery time and says so.
  - **Done when:** (1) seven peers split 4|3, a message stays on its side, and arrives after
    heal; (2) the command D5 and Open Question 1 produce, recorded here before the task starts.
  - **Validation:** broad — run on the host it will run on, with the per-peer logs read.
- [ ] **MH.5 The same scenario at T1 and T2, end states compared.** *Success:* a deliberate
  divergence between the tiers is reported. *Gates:* M1.1, M2.2.
  - **Changes:** a comparison of the logical end state of one scenario run by `run_t1` and by the
    T2 runner.
  - **Call chain:** `harness/tests/tiers_agree.rs` → `run_t1` and the T2 runner → `Report` →
    the comparison.
  - **Wiring test:** `harness/tests/tiers_agree.rs::b0_ends_the_same_at_t1_and_t2` and
    `::a_deliberate_divergence_is_reported`.
  - **Depends on:** M1.1c, M2.2c.
  - **Write-set:** `harness/src/compare.rs`; `harness/tests/tiers_agree.rs`.
  - **Risks:** T2 forms a real swarm, so this test takes `SwarmLock` (V12).
  - **Done when:** (1) B0 agrees across the tiers and a planted difference is named; (2) `cargo
    test -p croft-harness --test tiers_agree`.
  - **Validation:** narrow.
- [ ] **MH.6 The all-helpers-off library as a permanent CI gate (plan decision 34).** Every rung
  runs with every helper off on every change, from here on. Helper-on variants are added beside
  it in M5, never instead. A real `schedule:` trigger for the scale sweep. *Success:* the job is
  live on every pull request and has refused once, on a library scenario that fails (watched
  through a pushed PR). *Gates:* M1.1.
  Reworded under the owner's answer to walk item P1-8 ("Accept all as recommended"; the answer
  is quoted in MH.2). The first draft's Success, "a change that makes the queue wait on a helper
  fails the gate", needs a queue and a helper, and neither exists at MH's Exit. That refusal is
  a must-catch like the invariants: the fixture is added to the library by the delivery-engine
  plan's M1 task that builds the offer loop (M1.3c as that plan reads today), and the helper
  switch it turns by the helpers plan's M5. What the job asserts in between is Open Question 5,
  still open.
  - **Changes:** a named CI job that runs the scenario library with every helper off, and a
    separate scheduled workflow for the scale sweep.
  - **Call chain:** `pull_request` → `ci.yml` job `helpers-off` → `cargo test -p croft-harness
    --test library` → `run_t1` (and T2 where the scenario has one).
  - **Wiring test:** watched through a pushed PR: a throwaway branch in which a library scenario
    is made to fail (B0 with its invariant inverted, the fixture M1.1a already has) turns
    `helpers-off` red; `main` is green. Both run URLs go in the Execution Log.
  - **Depends on:** M1.1a; the library at this point is B0 only and grows with every later rung.
    Open Question 5 before the job's assertion is written.
  - **Write-set:** `.github/workflows/ci.yml`; `.github/workflows/sweep.yml`;
    `harness/tests/library.rs`.
  - **Risks:** a red job on an inverted invariant proves the job is wired and blocks a merge; it
    does not prove that a helper dependency is caught, and `HARNESS.md` says so until the
    delivery-engine plan's fixture lands. A scheduled workflow with no failure route is a
    notification nobody reads (`CroftC/.claude/CI-PATTERN.md`); the sweep's failure opens an
    issue or it is not done. The sweep itself is the delivery-engine plan's M1.6; this task
    gives it the trigger, and until M1.6 the scheduled run sweeps B0 only.
  - **Done when:** (1) a change that breaks a library scenario cannot merge, with every helper
    off (today: no relay contacted, per Open Question 5's answer); (2) the two PR runs, and one
    scheduled run observed.
  - **Validation:** broad — the refusal and the schedule are both watched on GitHub.
- [ ] **MH.7 The endpoint stall diagnosed.** *Probe:* find why about twenty endpoints on one host
  stall formation, before any 14 or 21 run. *Success:* the cause named from captured evidence,
  or the limit recorded as a harness bound with its reason. *Gates:* M2.2.
  - **Changes:** none to production code; a recorded diagnosis, and a bound in the orchestrator
    if no cause is found.
  - **Call chain:** not code. The output is cited by `HARNESS.md` and by the doc comment in
    `ports/transport-iroh/src/testing.rs`, which today says the cause is unnamed.
  - **Wiring test:** none (a measurement). The check that the output is connected:
    `harness/tests/t2_b0.rs::the_orchestrator_refuses_more_peers_than_the_recorded_bound`, if a
    bound is the result.
  - **Depends on:** M2.2c.
  - **Write-set:** `HARNESS.md`; `ports/transport-iroh/src/testing.rs` (comment);
    `harness/src/t2.rs`.
  - **Risks:** the stall was seen under `make gate` across several processes, not in one binary
    (V12); the capture has to reproduce that shape.
  - **Done when:** (1) the cause is named from captured evidence, or the limit is a refused
    number with its reason; (2) the capture files committed under `ops/` and cited.
  - **Validation:** broad — measurement on this laptop and on the CI runner, n stated.
- [ ] **MH.8 Tracing to logcat (E128)** per decision 6 item 4, with the wake and battery
  counters. *Success:* every refusal and every state change of the social app visible in `make
  logcat`. [device: android]. *Gates:* none.
  - **MH.8a — the sink, and `make logcat`.**
    - **Changes:** on Android, `croft-ffi` installs a `tracing` subscriber that writes to the
      system log (D6); `make logcat` gains the social app's tag.
    - **Call chain:** the social app's start → the FFI's install call → the subscriber →
      `tracing::warn!` in `ffi/src/session.rs` (for example `open_sealed`, `:865`) → logcat.
    - **Wiring test:** off-device, `ffi/tests/tracing_pins.rs::
      a_refusal_reaches_the_installed_sink` with a capturing writer in place of the system log;
      the on-device half is MH.8b.
    - **Depends on:** D6.
    - **Write-set:** `ffi/src/android.rs` + `ffi/Cargo.toml` (one unit); `ffi/tests/
      tracing_pins.rs`; `Makefile`.
    - **Risks:** the existing JNI hook is bound to the calling app's package (V14), so the social
      app needs its own entry or a uniffi export; double installation must not abort the process
      (the hook's own recorded failure). A new dependency needs its reason and the osv gate.
    - **Done when:** (1) a refusal at the FFI boundary reaches the installed sink; (2) `cargo
      test -p croft-ffi --test tracing_pins`, and `make ffi-android`.
    - **Validation:** moderate.
  - **MH.8b — the social app calls it, with the counters, on a phone.**
    - **Changes:** the social app installs the sink at start and logs its state changes; the
      wake and battery counters D7 mapped.
    - **Call chain:** `android/social/.../SocialActivity.kt` → the install call → MH.8a.
    - **Wiring test:** a JVM test in `android/social/src/test/` that the surface logs every
      refusal it renders, and the device run: `make logcat` on the Samsung shows a refusal and a
      state change of the social app.
    - **Depends on:** MH.8a, D7; the social-app plan's rebuild of `android/social` (see Risks).
    - **Write-set:** `android/social/src/main/java/ing/croft/social/SocialActivity.kt`; one test
      file under `android/social/src/test/`; `ops/RUNBOOK-s2-two-device-sealed-chat.md`.
    - **Risks:** the social-app plan rebuilds `android/social` in place (parent decision 45), so
      the file this part edits may not exist in this form; which plan lands first is Open
      Question 6. Counters that need MR's method wait for it. The family's ownership rule for
      `android/social` applies: "The social-app plan owns layout, wording and composables. The
      sibling task owns the engine call, the FFI surface and the journey test. Where both touch
      one Kotlin file, the sibling's wiring lands first and the social-app task follows." Here
      the sibling's share is the install call and the logging of state changes; no layout or
      wording changes in this part.
    - **Done when:** (1) every refusal and state change of the social app is visible in `make
      logcat` on the Samsung; (2) `cd android && ./gradlew :social:testDebugUnitTest`, and the
      device run recorded in the runbook.
    - **Validation:** broad — device run under a TESTBED claim and a device-queue seat.
- [ ] **M2.2 A headless chat peer** (id kept). *Probe:* a `bin/croft-peer` on the `Link` +
  `ChatSession` surfaces (not `croft-arc`), driven by the M1.1 scenario export, reporting states
  as JSON lines, with per-peer logs and a seven-peer orchestrator. It is also the extra client of
  the M3 ring (plan decision 27). *Success:* two peers run B0 over loopback with
  `RelayMode::Disabled`; `Verified (rung A; real MLS, real iroh, loopback, one host)`.
  *Gates:* M1.1.
  - **M2.2a — the binary, two peers, B0 over loopback.**
    - **Changes:** a workspace crate `bin/croft-peer`: reads a scenario export and its own peer
      name, opens a `Session`, starts a `GossipTransport`, performs its events, prints states as
      JSON lines. `ci.yml` gains its clippy and fmt steps.
    - **Call chain:** `bin/croft-peer/tests/b0_loopback.rs` → two `croft-peer` processes →
      `croft_peer::run` → `Session` (`ffi/src/session.rs:76`) and `GossipTransport::start`
      (`ports/transport-iroh/src/transport.rs:118`, `RelayMode::Disabled` at `:191`).
    - **Wiring test:** `bin/croft-peer/tests/b0_loopback.rs::
      two_processes_exchange_one_sealed_message`, holding `SwarmLock`.
    - **Depends on:** M1.1d.
    - **Write-set:** `Cargo.toml` + `bin/croft-peer/Cargo.toml` (one unit);
      `bin/croft-peer/src/lib.rs` + `src/main.rs` (one unit, the shape `croft-arc` uses);
      `bin/croft-peer/tests/b0_loopback.rs`. `ci.yml` and `CLAUDE.md` in the same commit as the
      docs unit, as in M1.1a.
    - **Risks:** the task text names `Link` + `ChatSession`; those are the uniffi objects
      (`GossipLink`, `ChatSession`), and a Rust binary uses what they wrap (Decided by agent 3).
      Pairing between processes needs the dial card passed by the orchestrator, not typed.
      This is the first half of `croft-peer`'s life: here it is built directly on the session and
      the transport. The delivery-engine plan's M1.3c introduces a Rust-side peer driver (the
      offer loop both the phone and this binary share) and moves `croft-peer` onto it; that plan
      owns that edit and its own open question on it. The state-line contract of M2.2b is what
      must survive the move.
    - **Done when:** (1) two processes on one host run B0 with no relay contacted; (2) `cargo
      test -p croft-peer --test b0_loopback`; evidence `Verified (rung A; real MLS, real iroh,
      loopback, one host)`.
    - **Validation:** moderate — run the two processes by hand once and read both logs.
  - **M2.2b — per-peer logs and the JSON-lines contract.**
    - **Changes:** one log file per peer; the state lines' fields fixed and pinned.
    - **Call chain:** `bin/croft-peer/tests/state_lines.rs` → `croft-peer` → `croft_peer::report`.
    - **Wiring test:** `bin/croft-peer/tests/state_lines.rs::
      every_state_change_is_one_parseable_line`.
    - **Depends on:** M2.2a.
    - **Write-set:** `bin/croft-peer/src/report.rs`; `bin/croft-peer/tests/state_lines.rs`.
    - **Risks:** the line format is read by the T2 runner and by people; a change is a contract
      change and is pinned for that reason. The delivery-engine plan's M1.7a adds a subcommand to
      this binary (`verify_integrity` and the diagnostics export); this part leaves the command
      surface as one file that a subcommand can be added to, and M1.7a names that file.
    - **Done when:** (1) a run leaves one log per peer and every line parses; (2) `cargo test -p
      croft-peer --test state_lines`.
    - **Validation:** narrow.
  - **M2.2c — the orchestrator and the T2 runner, seven peers.**
    - **Changes:** the harness starts N `croft-peer` processes from one scenario, hands out dial
      cards, collects the JSON lines into the same `Report` T1 produces.
    - **Call chain:** `harness/tests/t2_b0.rs` → `croft_harness::run_t2` → N × `croft-peer`.
    - **Wiring test:** `harness/tests/t2_b0.rs::seven_peers_form_one_group_and_all_read_one_message`.
    - **Depends on:** M2.2b, M1.1c.
    - **Write-set:** `harness/src/t2.rs`; `harness/tests/t2_b0.rs`; `HARNESS.md`.
    - **Risks:** seven endpoints in one test, beside the rest of the gate, is the load V12
      describes; the test holds `SwarmLock`, and if it still stalls MH.7 moves ahead of it.
      "The extra client of the M3 ring" (parent decision 27) needs one persona on several
      clients, which is M3's work, not this part's. T2 is several processes on ONE host; this
      plan provides no "T2 across two networks" (the helpers plan's M5.1 text asks for it), so
      two networks means T3 or a mechanism no task here builds.
    - **Done when:** (1) seven peers on one host exchange a message and the report matches T1's
      shape; (2) `cargo test -p croft-harness --test t2_b0`.
    - **Validation:** moderate.
- [ ] **Close-out (always last).**
  - **Changes:** the Outcome Summary and Status of this plan; `HARNESS.md` read end to end
    against what each tier actually ran; deferred work filed in croft `TODO.md`; E128 checked off
    in croft `TODO.md:55` and discovery `alpha/ROADMAP_TODO.md`; one tooling line in
    `CHANGELOG.md`; the State cell for this plan in the parent's table of the family updated
    (a discovery PR); the worktree `worktrees/test-rig` removed after the last merge;
    Discoveries, each answering "which pass should have caught this?".
  - **Depends on:** every task above.
  - **Write-set:** this plan; `HARNESS.md`; `TODO.md` (the discovery row lands by its own PR).
  - **Done when:** (1) § Exit below holds, read against the Execution Log and not from memory;
    (2) `make gate` green on `main` after the last merge, and the `helpers-off` job green.
  - **Validation:** narrow.

**Exit.** Every fault has a must-catch and a must-pass scenario; so does each invariant that
can be checked against the code that exists at that point, which is two of five (no duplicate
delivery, fold determinism), and `HARNESS.md` lists the other three as owed with the task that
adds each (MH.2's table); the helpers-off gate is live and has refused once, on a failing
library scenario; B0 at T1 and T2 with compared end states; the stall diagnosed or bounded; a
`HARNESS.md` in croft saying what each tier can and cannot prove. `Modeled (rung A for the seal,
rung B for the carriage)` at T1 and `Verified (rung A; real MLS, real iroh, loopback, one host)`
at T2, as the tasks state.

This is the exit the delivery-engine plan's M1 gates on (owner, 2026-12-21, walk item P1-8:
"Accept all as recommended"). It needs nothing M1 builds, so the two milestones no longer wait
on each other. The rig is not complete in the first draft's sense at this point: three
invariants and the helper-dependency refusal arrive inside M1, each in the task that builds what
it checks, and the family's claim "every invariant has a must-catch" becomes true at M1's exit,
not here.

## Open Questions

Owner-owned, to be walked one per message before the pass that needs each.

0. **ANSWERED 2026-12-21 (walk item P1-1; a family question, recorded here so the header's
   "Waits on" has its source).** What may start before the parent is ACCEPTED? Option 12 as
   put: "looking may start, building waits: the witnessed run of today's app and the phone
   measurements that need no new probe app". The owner, verbatim: "12". Nothing of this plan
   starts before ACCEPTED.

1. **PHASE-GATED (before MH.4).** May the rig run a privileged command on the laptop to separate
   peers at the network level, or does the real-partition tier run only on the Linux CI runner or
   in a container? *Why it is yours:* it is root on your machine. D5 lists the mechanisms first.
2. **ANSWERED 2026-12-21 (walk item P1-8; was BLOCKING).** MH's Exit and M1 waited on each
   other: the Exit required a must-catch for every invariant and a helpers-off gate that had
   refused a queue waiting on a helper, three of the five invariants and that refusal need the
   queue and the status words the delivery-engine plan's M1 builds, and that plan gates M1 on
   "MH exit". The recommendation put to the owner: the test rig finishes with the invariants
   checkable today; each M1 task that builds code an invariant checks adds that invariant and
   its must-catch fixture in the same task; M1 gates on MH's exit so defined. The owner,
   verbatim: "Accept all as recommended". Applied in § Exit, MH.2 and MH.6.
3. **ADVISORY.** Parent decision 6 item 5 ("a phone bug becomes a fixture the same day": a
   diagnostics export importable as a T1 scenario, from M4 onward) has no task in any plan. The
   export and its re-import into a store are the delivery-engine plan's M1.7a and M1.7b; nothing
   turns an export into a scenario. Does that become a rig task after M1.7, or a task of the
   delivery-engine plan at M4?
4. **ADVISORY.** The clock lint forbids `std::time` in a core. Nothing forbids a randomness read.
   Should M1.2a add one, knowing no core reads randomness today (V6)?
5. **PHASE-GATED (before MH.6).** No helper exists until M5, so "every helper off" switches
   nothing today. Until then, is the gate simply "the library passes and no relay is contacted"
   (asserted from the transport's `RelayMode::Disabled`), with the helper switch added by M5?
   The answer to Open Question 2 settled when the helper-dependency refusal arrives (with the
   queue, in M1); it did not settle this.
6. **PHASE-GATED (before MH.8b).** MH.8b edits `android/social`, which the social-app plan
   rebuilds in place. Does tracing land in today's dev surface first, or wait and land in the
   rebuilt app's first task?
7. **ADVISORY.** No task builds a T3 runner. M1.1d says the export is "the same value the T2 and
   T3 runners take", and the Approach names T3 as the registered phones plus laptop peers, but
   how a scenario drives a phone is not known (D8). After D8 the task is added here or handed by
   id to the plan whose first phone run needs it. Flagged for Pass 2.

Decided by agent (yours to override):

1. The scenario export is JSON, not TOML, because `serde_json` is already in the lockfile, the
   peer reports JSON lines, and one format is less to keep in step than two.
2. The scenario format declares all fourteen events from the start; a runner refuses, by name, an
   event it cannot execute. Each missing executor is built by the task that first needs it, in
   whichever plan that is, because building departure or address change here would do the
   delivery engine's and M3's work under the rig's name. D1's table names the owning task by id;
   by the main session's ruling the delivery-engine plan owns the executors its own tasks
   introduce (go-absent and return under a queue, address change at M2.1, mixed versions at
   M1.8), and the identity-and-pairing plan those of M3.
7. (Ruling R4 of the cross-plan re-check.) No ADR number is named in this plan; each ADR takes
   the next free number at write time, because `0005` belongs to the accepted session-state plan.
8. (Ruling R6.) The ownership rule for `android/social` is stated in MH.8b in the family's one
   wording, because six sibling tasks write that module and the social-app plan rebuilds it.
9. (Ruling R11.) Hand-offs this plan receives are written into the receiving task: MR's
   wake-model numbers into the new part M1.2c; the `Clock`/`Rng` ADR into M1.2a; the stale-seal
   scenario's re-pointing stays with the delivery-engine plan's M1.14b; `croft-peer` is built on
   the session and transport at M2.2a and moved onto the peer driver by the delivery-engine
   plan's M1.3c, and both plans say both halves.
3. The headless peer and the T1 runner use the Rust types the uniffi objects wrap
   (`croft_ffi::session::Session`, `transport_iroh::GossipTransport`), not the generated
   bindings, because a Rust process has no reason to cross the FFI to reach Rust.
4. The harness is a workspace crate at `harness/` named `croft-harness`, and the peer is
   `bin/croft-peer` with the `lib.rs` + `main.rs` shape `croft-arc` uses, so both run under
   `cargo test --workspace` and so under `make gate` with no new gate command.
5. Splits keep the task id as a prefix (M1.1a–d, M1.2a–c, MH.3a–b, MH.8a–b, M2.2a–c); no task
   was renumbered and none was dropped.
6. MH.3b is ordered after M2.2c although the task text says "Gates: none", because a fault on
   receive cannot be exercised without the T2 runner.

## Review Log

### Pass 1: Gap-analysis step — 2026-12-21
Run in the session that wrote this plan, after compaction; not a fresh context (owner's choice,
flow item 3). The structure pass (the skill's required sections and per-task fields) and this
step were done together; nothing was built or run.

Reverse search terms, over the croft worktree (excluding this file), discovery `alpha/` and
`beta/`, and the sibling repos croft-stack, connect, CISS, forage, croft-pwa, fun; files with a
hit: `croft-peer` 3 / 2 / 0; `croft-harness|croft_harness` 0 / 0 / 0; `HARNESS.md` 1 / 1 / 19
(the 19 are other repos' own harness docs and plans, unrelated); `run_t1|run_t2` 0 / 0 / 0;
`WakeClock` 0 / 0 / 0; `helpers-off` 2 / 2 / 0; `sweep.yml` 0 / 0 / 0; `adr/0005|ADR-0005`
2 / 7 / 11; `trait Clock` 0 / 0 / 2 (croft-stack `broker/src/clock.rs`, CISS
`ciss-resolve/src/cache.rs`; prior art, not a conflict); `MH.[1-8]` 3 / 1 / 0; `wake model`
2 / 3 / 0. Base: croft `origin/main` `97c41eb`, worktree HEAD `739c50a` (plans only ahead; croft
PR 38 open on this branch); no other open croft PR; remote branches `claude/croft-deps`,
`claude/drystone-apply`. Worktrees: `croft-deps`, `drystone-apply`, `usage-measurement`,
`wbsync`; none claims `harness/`, `bin/croft-peer` or `ports/transport-iroh`.

**Found:**
- The plan had no Verified Assumptions, Documentation Impact, Delivery shape, Concurrency Map,
  discovery phase, close-out, Open Questions, Review Log, Execution Log or Next pass, and no task
  had a call chain, wiring test, write-set, risks, two-tier done-when or validation tier.
- Five tasks had an honest write-set over three files: M1.1, M1.2, MH.3, MH.8, M2.2.
- "Real openmls at T1" (MH.1) reads as work to be done; the in-process session already seals
  with real openmls (V7). The task's work is the stale-seal scenario.
- `Link` + `ChatSession` (M2.2) are uniffi objects; the first is named `GossipLink` (V9).
- `core-purity` does not lint `chat-core` at all today, clock or otherwise (V4); M1.2's "extend
  the clock lint" also means the first clippy and fmt run on that crate in CI (D2).
- MH.2's invariants and MH.6's "helpers off" name things that do not exist until M1 and M5
  (V17); two open questions.
- MH.3 said "Gates: none" for work that needs the T2 runner (Decided by agent 6).
- MH.8's success is stated in terms of `make logcat`, which filters the calling app only (V15),
  and the JNI hook is bound to the calling app's package (V14).
- MH.4 needs root or a container; nothing said so (Open Question 1).
- Some events of M1.1's list have no call in today's session (expel and leave are recorded as
  not built in croft `CLAUDE.md`); D1 lists them all.
- ADR number `0005` is reserved by the accepted session-state plan and named again by the helpers
  plan; this plan names no number.
- The parent's phrase "seed replay in M1.1" (decision 36) was present only as one clause; it is
  now its own part, M1.1c.

**Concurrency:**
- No parallel set. One line added: every task shares `harness/` or `ci.yml`.

**Changed:**
- Added the sections and fields listed above; Phase 0 with D1–D7; the close-out task; six open
  questions; six agent decisions.
- Split M1.1 (a–d), M1.2 (a–b), MH.3 (a–b), MH.8 (a–b), M2.2 (a–c). Task text is unchanged above
  each split.
- Status line updated. No decision, milestone or task id was changed or removed.
- No cited fact in the original text was found wrong. Two citations were tightened in the new
  sections (`GossipLink` for `Link`; the stall is across several test processes, as
  `testing.rs:5-26` says).

**Confirmed:**
- `ports/transport-iroh/Cargo.toml:5-8` (no transport port, ADR-0003 deviation);
  `ports/transport-iroh/src/testing.rs:5-26` (the stall); the 90 s gossip id retention;
  iroh-gossip's simulator; `RelayMode::Disabled`; only `croft-arc` under `bin/`; parent decisions
  23, 26, 27, 31, 34, 36 and decision 6 item 4.
- The sequential order of this plan's own tasks holds. (This line first read "nothing in MH
  needs a task of M1"; that was wrong, see the cross-plan re-check below.)

### Pass 1: Gap-analysis step, cross-plan re-check — 2026-12-21
Run by a fork of the session that wrote this plan; not a fresh context. Input: the cross-plan
agreement check of the ten-plan family by a fresh agent
(`worktrees/drystone-apply/grounding/review-2/K-cross-plan-agreement-check.md`, findings 1–28).
Each finding that names this plan was re-read against this file and the other side before
anything changed. Siblings are cited by task id, since their line numbers were moving.

**Found:**
- 4, confirmed, left for the owner. MH.2's Risks, Open Question 2 and V17 already said three
  invariants do not exist in code; the Review Log's "nothing in MH needs a task of M1" said the
  opposite, and the delivery-engine plan gates M1 on "MH exit". MH.6's Success ("a change that
  makes the queue wait on a helper") also needs a queue and a helper.
- 6, confirmed consistent here (header: waits on the parent ACCEPTED). The family-wide question
  is the owner's (P1-1); nothing changed.
- 7, confirmed that this plan named no number; one clause pointed at the helpers plan's use.
- 9, confirmed: MH.8b writes `android/social` and stated no ownership rule.
- 13, part confirmed. Item 4 (tracing "in MH") agrees with this plan; the parent's row 6 is the
  parent's to fix. Item 5 has no task anywhere (Open Question 3 restated). Item 2's "the harness
  runs [the replay] on every scenario" was not in this plan.
- 16, confirmed: this plan built `croft-peer` on the session and transport and did not know of
  the delivery-engine plan's peer driver (M1.3c) or its subcommand (M1.7a).
- 17, confirmed for three hand-offs: the stale-seal re-pointing and D3's sharing were stated
  here without the other plan's task ids being exact; no part took MR's numbers in.
- 18, confirmed: the header said "Serves MH" while the plan owns M1.1, M1.2 and M2.2.
- 21, confirmed: the `Clock`/`Rng` ADR had no carrier; "whichever plan" owned missing executors;
  no task builds a T3 runner.
- 24, confirmed: T2 here is one host; "across two networks" is not provided.
- 26, confirmed and already stale: risk target 5 said the real-constraints plan hands the wake
  model to "MH.2"; that plan now names M1.1 and M1.2 (its own Pass 1 corrected it).
- 28, confirmed: the close-out did not update the parent's State cell.
- Refuted: none.

**Changed:**
- Header "Serves" names the owned ids. Documentation Impact: the ADR sentence (R4), the
  `Clock`/`Rng` ADR, the parent's State cell.
- D3 cites the delivery-engine plan's M1.10 by plan name; D8 added (how a scenario drives a
  phone).
- M1.1d Risks (the two meanings of "the diagnostics import"); M1.2a carries the ports ADR; new
  part M1.2c takes the real-constraints plan's numbers in; MH.1, MH.2, MH.6, MH.8b, M2.2a, M2.2b
  and M2.2c Risks; the close-out.
- A note under Exit and Open Question 2 raised to BLOCKING (P1-8). Open Question 3 restated;
  Open Question 7 added. Decided by agent 2 extended, 7 to 9 added.
- The false "Confirmed" line of the entry above corrected in place, with a pointer here.
- Next pass: open items and risk targets.

**Confirmed:**
- Tier names T1, T2, T3 and the names `croft-harness`, `harness/`, `bin/croft-peer`,
  `HARNESS.md` agree across the family (the check's items 31 and 32).
- The hand-offs the check found two-sided (its item 35) read the same here: MH.3 to M1.13b, MH.4
  to M1.5c, M2.4c and M4.6, MH.6 to M1.6 and the helpers plan, MH.7 to M2.5, MH.8 to M2.6 and
  M4.3b.

### Pass 1: Gap-analysis step, walk answers applied — 2026-12-21
Run by a fresh agent with no prior context, applying the owner's recorded answers from
`worktrees/drystone-apply/ROADMAP-DECISIONS.md` (§ "The Pass 1 walk: answers", § "The Pass 1
walk: the last four items", § "Pass 2, carried items for other plans", and the two DRAFTED
notes). No question was put to the owner; nothing was built or run. Base: croft `origin/main`
`a5a154f`, discovery `origin/main` `1c3be6b`; croft PR 39 and discovery PR 89 open and carrying
this work.

**Found:**
- P1-8 ("Accept all as recommended") names this plan: the Exit, MH.2, MH.6 and Open Question 2.
- P1-1 ("12") applies to every plan; the header said "waits on ACCEPTED" without the answer.
- Carried item, spec-proposals vetting: MH.2's "delivered or lapsed, never both, never neither"
  disagrees with the status words' resting states (`received on another of <persona>'s devices`,
  a group count).
- Carried item, real-constraints vetting: MH.8's device tag was inside a code span, which
  `.claude/bin/device_queue.py` skips; M1.2c said "MR's results file", which does not exist as
  a file (the home is the Measured tables in `docs/PLATFORM-POSTURE.md`).
- Stale base facts: `97c41eb`, "PR 38 open", "ten-plan family" (the two earlier entries above
  are left as the record of their own day).
- Nothing in the ledger's P1-2, P1-3, P1-5, P1-6 or P1-9 answers names this plan. Checked: no
  task here reads phone data for publication (MH.8b's logcat run records in the runbook, not a
  dump), no task cuts a release (so the dry-run tag form has no place here), no task depends on
  dormancy or re-entry, on M4.4's cellular leg, or on a people or persona-identity task.

**Changed:**
- Header: status line, the family count, "Waits on" with the P1-1 quote, a "Gates" line.
- § Verified Assumptions preface and § Delivery shape: the refreshed base; a "Before ACCEPTED"
  line; enforcement proofs counted as four.
- MH.2 replaced in place: two invariants built here, a table handing the other three to the
  delivery-engine plan's M1 tasks, invariant 3 reworded against the resting states, a
  registration guard added to the wiring test, Risks rewritten (the cycle is gone).
- MH.6 replaced in place: Success, wiring test and done-when are the refusal that can be
  watched at MH's Exit; the helper-dependency fixture is handed to M1.
- § Exit replaced; the note that it could not be met is removed.
- Open Question 2 marked ANSWERED with the quote; Open Question 0 added for P1-1, ANSWERED;
  Open Question 5 notes what P1-8 did not settle.
- M1.2c cites the Measured tables. MH.8's device tag written bare.
- Next pass refreshed.

**Gap-analysis re-run on the changed parts:**
- Dependencies: MH.2 depends on M1.1a and M1.1c; MH.6 on M1.1a and Open Question 5; neither
  depends on any delivery-engine task. The Exit depends on nothing outside this plan except the
  parent ACCEPTED. Acyclic, and the MH and M1 cycle is closed.
- Write-sets: MH.2 three files, MH.6 three files, unchanged. The invariant table in
  `HARNESS.md` would be a fourth file for MH.2; it is placed with M2.2c's edit of that file and
  flagged as risk target 3.
- Moved work: nothing in this plan depends on the three handed-over invariants, on dormancy or
  re-entry (P1-5), or on the relay-dependent cellular leg (P1-6).
- Status words: every backticked status token in this file is one of the spec-proposals plan's
  eight.

**Confirmed:**
- croft `origin/main` `a5a154f` differs from `97c41eb` only in `plans/2026-12-21-plan-social-app.md`
  (`git diff --stat 97c41eb a5a154f`), so V1 to V18 stand as checked.
- The real-constraints plan's Exit is "a dated table per experiment in `docs/PLATFORM-POSTURE.md`"
  and its agent decision 22 names those tables as the one citable home.
- The hand-over table in MH.2 cites the delivery-engine plan's parts as that plan placed them
  the same day (M1.3e-i, M1.15d, M1.4b, M1.13d); reconciled by the main session after both
  plans were edited, 2026-12-21.

## Execution Log

(empty; nothing has started)

## Next pass

Paste: `/phase-plan pass2 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-test-rig.md`

- **Plan:** the path above (croft `plans/2026-12-21-plan-test-rig.md`).
- **Base:** croft `origin/main` `a5a154f` (discovery `origin/main` `1c3be6b`); re-check with
  `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft rev-parse origin/main`.
- **Branch / worktree:** `claude/drystone-apply` in
  `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft` (plans only; croft PR 39
  carries it, discovery PR 89 the discovery side). The build
  worktree `worktrees/test-rig/croft` does not exist yet.
- **Pass file:** `/Users/cpettet/git/chasemp/coding-agents/skills/phase-plan/pass2.md`.
- **Commit OK:** none standing. The main session commits plan edits; nothing merges without the
  owner's word.
- **Locked decisions:** parent decisions 23, 26, 27, 31, 34, 36 and decision 6 item 4; the task
  ids; three tiers on one scenario format; the helpers-off library as a permanent CI gate; the
  owner's answers P1-1 ("12": nothing of this plan before ACCEPTED) and P1-8 ("Accept all as
  recommended": MH exits with the invariants checkable today, the rest arrive in M1).
- **Open items:** Open Questions 1 and 3–7 (not walked; 0 and 2 are ANSWERED); D1–D8 unrun.
- **Risk targets for Pass 2 to attack first:**
  1. M1.1a and M2.2a count "a crate and its registration" and "the docs of the same commit" as
     units to stay within three files. Is that honest, or do they need another split?
  2. M1.2a adds ports whose only caller in this plan is the harness. Dead code until M1.3?
  3. The hand-over of three invariants and the helper-dependency fixture to the delivery-engine
     plan's M1 (MH.2's table, MH.6). Does each named M1 task there carry the invariant and its
     must-catch in its own Changes and wiring test, under the same ids? Is the registration
     guard enough to stop one being dropped? Where does the invariant table in `HARNESS.md`
     land without making MH.2 a four-file task? And MH.6's refusal at exit proves wiring only
     (Open Question 5 still open).
  4. MH.4's verification command is not written, because it depends on Open Question 1.
  5. M1.2c (added by the cross-plan re-check) takes the real-constraints plan's numbers in and
     gates nothing. Is a part that may never run before the rig's close-out honest, or should
     it belong to that plan's close-out?
  7. No task builds a T3 runner (Open Question 7, D8).
  8. `croft-peer` is built here and moved onto a peer driver by the delivery-engine plan's
     M1.3c. Does the state-line contract of M2.2b survive that move as planned?
  6. MH.8b against the social-app plan's rebuild of `android/social`.
- **Deliverable and done-when for Pass 2:** three lens reviewers (outcome and failure walk,
  outward consistency, facts against code), their findings re-checked by the main session and
  folded in, logged as `### Pass 2: Independent review — <date>`.
