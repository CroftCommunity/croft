# The test rig — a first-class harness for messaging with no centre

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. Pass 1 and its gap-analysis step done 2026-12-21,
the owner's walk answers (P1-1, P1-8) applied the same day. Pass 2 done 2026-12-21; next Pass 3. This is one plan of a
family of twelve (the parent, nine children, the people plan and the persona-identity plan); it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestone MH; every later milestone runs on it. Owns task ids MH.1–MH.8 and, with their first-draft ids kept, M1.1, M1.2 and M2.2 (the parent's milestone numbers M1 and M2 are otherwise the delivery-engine plan's).
**Waits on:** the parent plan ACCEPTED (M0.6). The owner, 2026-12-21, on what may start before that (walk item P1-1, option 12, "looking may start, building waits"): "12". For this plan that means every task and every throwaway spike waits on ACCEPTED; the only work of the family that may start earlier is the real-constraints plan's witnessed run and its reading tasks. Takes the wake model's numbers from the real-constraints plan when they exist; does not wait for them.
**Gates:** the delivery-engine plan's M1 gates on this plan's Exit as § Exit now defines it (walk item P1-8): the rig exits with the invariants checkable today and at the group size today's code can form (two members; V19), and the rest arrive with the code they check. "Gate" in this plan means a CI check that goes red: croft `main` has no branch protection today (V20), so a red check does not stop a merge (Open Question 8).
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
scenario it must catch and one it must pass. The all-helpers-off library is a permanent CI check
on every pull request (what a red check stops is Open Question 8).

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
Pass 2, 2026-12-21: rows V16 and V17 corrected, V19 to V25 added, each re-read against the
worktree at HEAD `5f4a25a` (still plans-only ahead of `origin/main` `a5a154f`).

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
| V16 | The prior art exists where the parent says: a seeded `Scenario` with a logical clock and deterministic RNG, and forage's scenario library. | discovery `alpha/Proofs/lineage-groups/crates/lineage-sim/src/lib.rs:35-52`; `ls forage/scenarios` → twelve entries, `index.js` among them (Pass 2 recount; the first count said ten). |
| V17 | No status word of the delivery vocabulary exists in code yet as an identifier or a status string. The word "held" does occur: as a private field name (`held`) in three fold test helpers and in `SwarmLock`, and in prose comments. `lapsed` does not occur. | `grep -rnwlE 'lapsed\|Lapsed\|held\|Held'` over `core ports ffi/src bin android/social/src` → 25 files (Pass 2; the first evidence line said two). Read 2026-12-21: the non-comment hits are the field `held` in `core/social-tree-core/tests/{fold_pins.rs,common/mod.rs}`, `ports/keylayer-openmls/tests/fold_harness/mod.rs` and `ports/transport-iroh/src/testing.rs:63`; the rest is prose. No enum variant, constant or rendered string of either word. |
| V18 | Parent decisions 23, 26, 27, 31, 34, 36 and decision 6 item 4 say what this plan says they say. | parent Decision log rows of those numbers; parent "maintainability deliverables" item 4. |
| V19 | An invite hands back the Welcome only; the Add commit it produced is dropped, and nothing in the session, the frame or the headless binaries carries or applies an ordinary commit. So a member already in the group does not advance when a third is invited, and by this reading the largest group in which every member can open every seal is two. Read from code, not run: D9 runs it. | `ffi/src/session.rs:972` (`Ok(artifacts.welcome)`); `ports/keylayer-openmls/src/lib.rs:532` (`commit_wire` built, no reader); `grep -rn 'commit_wire\|stage_commit' ffi/src ports/transport-iroh/src bin` → 0 hits; `ArtifactKind` is `Welcome`, `Sealed`, `Record` (`ports/transport-iroh/src/frame.rs:41-53`); `stage_commit` refuses a commit with no external-PSK proposal (`ports/keylayer-openmls/src/lib.rs:435, 476-478`). The delivery-engine plan says the same and owns the fix (its M1.11). |
| V20 | croft `main` has no branch protection and the repository has no rulesets. A red check on a pull request does not stop `gh pr merge`. | 2026-12-21: `gh api repos/CroftCommunity/croft/branches/main/protection` → 404 "Branch not protected"; `gh api repos/CroftCommunity/croft/rulesets` → `[]`; `gh api repos/CroftCommunity/croft/rules/branches/main` → `[]`. The release-path plan's V3 records the same. |
| V21 | `SwarmLock` is stolen from a holder after 180 s and a waiter runs unlocked after 240 s. 29 call sites in seven test files take it today. | `ports/transport-iroh/src/testing.rs:44` (`STALE_AFTER`), `:52` (`WAIT_LIMIT`), `:88-90`, `:100-111`; `grep -rn 'SwarmLock::' --include=*.rs` → 29 lines in seven test files. |
| V22 | A package's integration tests get `CARGO_BIN_EXE_<name>` for that package's own binaries only; the one use in the repository is `croft-arc`'s own test. `croft-arc` keeps its command surface in `src/args.rs`. | `grep -rn CARGO_BIN_EXE --include=*.rs` → `bin/croft-arc/tests/live_arc.rs:74` only; `ls bin/croft-arc/src` → `arc.rs args.rs lib.rs main.rs`. |
| V23 | `ffi/src/android.rs` is compiled for Android only. `ffi/tests/tracing_pins.rs` already exists and its `every_refusal_warns` already shows a refusal reaching a capturing subscriber. croft's own records choose the sink: a `tracing-subscriber` writer into `__android_log_write`, no new crate. | `ffi/src/lib.rs:18-19` (`#[cfg(target_os = "android")] pub mod android`); `ffi/tests/tracing_pins.rs:55, 79`; `TODO.md:55-56`; `ops/RUNBOOK-two-device-call-test.md:1195-1197`. |
| V24 | E128's subject is the calling app: its native layer logs nothing on Android, and its dated need is iroh's WARN line for the relay flap. The calling app calls the JNI hook from `MainViewModel`. | discovery `alpha/ROADMAP_TODO.md:259`; `TODO.md:53-58`; parent "maintainability deliverables" item 4 ("once, for this plan and the relay-flap work"); `android/app/src/main/java/ing/croft/call/MainViewModel.kt:37`. |
| V25 | The workspace has a simulated clock to read before adding a `Clock` trait: CISS `src/clock.rs`, `SimClock` (no wall-clock reads, day granularity). croft's clock lint disallows the types `SystemTime` and `Instant` as well as their `now` methods. `Cargo.lock` is tracked. B0 on today's session needs more calls than open, create, invite, accept, send, receive. | `CroftC/.claude/DECISIONS.md:190-193`; `CISS/src/clock.rs:10`; `core/social-tree-core/clippy.toml`; `git ls-files Cargo.lock`; `ffi/tests/sealed_timeline_pins.rs:44-72` (`mls_key_package`, `group_record` + `transport_iroh::record::encode_inline` + `accept_record`, `dispatch(SelectGroup)` and `dispatch(TypeChar)` before `send_sealed`). |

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

- `HARNESS.md` (new, croft root) — what each tier can and cannot prove; created in M1.1e with the
  T1 section, extended by the task that adds each tier or fault (M1.1b, M2.2c, MH.3b-ii, MH.4b,
  MH.6a, MH.7). M2.2c's edit also carries the table of owed invariants and fixtures, the rule for
  a failure that does not repeat, and what a seed reproduces at each tier.
- An ADR for the social transport seam (new, under `docs/adr/`; it takes the next free number at write time; `docs/adr` holds 0001–0004 today and `0005` belongs to the accepted session-state plan, `plans/2026-09-28-plan-session-state.md:253`. No plan of this family names an ADR number) — the seam under the social transport, replacing
  the ADR-0003 deviation recorded in `ports/transport-iroh/Cargo.toml:5-8`; MH.3a. The comment in
  that `Cargo.toml` is corrected in MH.3a, the task that makes it stale.
- `.github/workflows/ci.yml` — the `chat-core` clippy and fmt steps (M1.2a); clippy and fmt steps
  for the new crates `croft-harness` (M1.1a) and `croft-peer` (M2.2a), following the file's own
  rule that an arm arrives in the commit that adds the crate (`ci.yml:88-89`); the helpers-off
  job (MH.6a). The scheduled sweep is a new workflow file, `.github/workflows/sweep.yml` (MH.6b).
- `CLAUDE.md` (croft) — the status paragraph gains the rig when B0 runs at T1 (M1.1a) and the
  headless peer when it runs (M2.2a), per gate G2 (no claim before it has run).
- `README.md` (croft) — the "workflow harness" sentence at `:21` is the Android journey harness;
  one sentence distinguishing it from `harness/` lands in M1.1a.
- `CHANGELOG.md` `[Unreleased]` — an entry per task that changes what a consumer runs: the Android
  log sink in the calling app (MH.8c; the social app is a dev-only module, so MH.8b writes
  none). The rig itself is not consumer-facing; one line under a tooling heading at close-out.
- `Makefile` — the `logcat` target gains the social app's tag (MH.8a-ii).
- An ADR for the `Clock` and `Rng` ports (new, under `docs/adr/`, next free number at write
  time) — the parent's Documentation impact names it and gave it no carrier; M1.2a carries it.
  It reads CISS's `SimClock` first and records whether the new port matches it or diverges on
  purpose (V25; `CroftC/.claude/DECISIONS.md:190-193`). If the workspace's `DECISIONS.md` or
  `SHARED-CODE.md` needs a row for the new trait, that is a meta-repo PR of its own, named in
  M1.2a's Done-when; this plan's write-sets do not reach outside croft.
- `ops/RUNBOOK-s2-two-device-sealed-chat.md` — its logcat step (`adb logcat -s croft.social`,
  `:144`) is re-read against the new sink in MH.8b and corrected if the tag changes.
- `TODO.md:55` (E128) — checked off by the close-out, and only once MH.8c has run: E128's subject
  is the calling app (V24), so the sink in the social app alone does not discharge it. discovery
  `alpha/ROADMAP_TODO.md` E128 likewise, in the discovery worktree, by the close-out. The relay
  flap run that wants the sink stays croft `TODO.md`'s row; this plan does not run it.
- `ops/RUNBOOK-two-device-call-test.md` — its E128 paragraph (`:1192-1197`) gains the dated line
  that the sink exists and how to read it (MH.8c).
- `ports/transport-iroh/src/testing.rs` — the doc comment that says the stall's cause is unnamed
  (MH.7).
- `CroftC/.claude/TESTBED.md` — no change planned; the device runs of MH.8b and MH.8c claim the
  Samsung under the existing rules.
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
- **What a red check does today.** croft `main` has no branch protection and no rulesets (V20).
  Every CI check named in this plan, the existing ones included, turns red on the pull request
  and stops nothing: the merge is still possible, and the only block is that a session asks
  before merging and the owner reads the checks. Whether to turn protection on with these
  checks required is the owner's (Open Question 8, one question for the family). Until it is
  answered, no line of this plan says "cannot merge".
- **Red on `main`.** Decided by agent 13: the session whose merge turned a push-to-main run red
  fixes or reverts before it does anything else, says so in its PR, and no session of this
  family asks to merge over a red `main`.
- **Enforcement proofs.** Four kinds of task add something that refuses (the clock lint in
  M1.2a, the helpers-off check in MH.6a, each fault's must-catch in MH.3b, each invariant's
  must-catch in MH.2). Each is watched refusing through the layer that runs it: a pushed branch
  or PR for the two CI checks, `cargo test` for the scenarios. A must-catch asserts WHICH
  assertion failed, by id, and that every other one passed, so a fixture that breaks at setup
  is not counted as a catch (Decided by agent 14).
- **Time under the swarm lock.** Every test that forms a real swarm holds `SwarmLock`, which is
  stolen after 180 s and abandoned by a waiter after 240 s (V21). Decided by agent 15: each T2
  test of this plan states a budget of at most 60 s holding the lock and fails itself past it;
  D10 measures whether the T2 tests fit `cargo test --workspace` beside the 29 existing
  holders, and if they do not they run in a serial CI job of their own, named in M2.2a.
- **A failure that does not repeat.** Decided by agent 16: no automatic retry anywhere in the
  rig. A T2 failure that passes on a re-run is filed with its seed and per-peer logs; a test is
  set aside only by naming the task id that will fix it, the same rule as a "tolerated"
  assertion. `HARNESS.md` carries the rule (M2.2c).
- **Device runs.** MH.8b and MH.8c touch a phone, the Samsung in both cases. Each needs a claim
  file `CroftC/.coordination/claims/testbed--samsung.md` and a seat from
  `bash .claude/bin/device-queue.sh --have samsung`. Neither commits a log dump: the runbook
  records that a named line was seen, and when.
- **Privileged steps.** MH.4 may need root on the machine that runs it (Open Question 1).
- **Unattended jobs.** The scale sweep's `schedule:` trigger (MH.6b) runs on GitHub's hosted
  runners; nothing unattended runs on the laptop.
- **Calendar.** None. MR's wake numbers are taken when they exist (header, "Waits on").
- **Before ACCEPTED.** Nothing of this plan. Phase 0's read-only probes are "looking", but D3 is
  a scratch test and the owner's answer to P1-1 lets only the real-constraints plan's witnessed
  run and reading tasks start early, so Phase 0 waits with the rest.
- **Rollback.** Every task is additive except M1.2a (a lint that can turn the gate red), MH.3a
  (the transport moves behind a seam) and MH.8c (the released calling app gains a log sink).
  Each is reverted by reverting its merge commit; no stored data and no release is involved,
  and no task of this plan cuts a release. Two tasks leave state outside the repository if a
  run is killed midway, and each owns its clean-up: MH.4a (firewall or namespace rules on the
  host) and M2.2c (child `croft-peer` processes with live endpoints).
- **Write-set counting.** Decided by agent 12 (see that entry for the three unit rules and the
  one named exception). Pass 3 is asked to attack it.

## Concurrency Map

All phases sequential: every task from M1.1b on edits the one `harness/` crate, the
`bin/croft-peer` crate or the workflow file `ci.yml`, and M2.2 and MH.3 both move the
transport's public surface.

## Phases

The milestone below is the plan's phase list. A task is a phase in the skill's sense; a task
whose honest write-set was larger than three files is split into lettered parts under the same
id, the original text kept above them. Execution order: Phase 0, M1.1a, M1.1e, M1.1b–d,
M1.2a–b, MH.1, MH.2, M2.2a–c, MH.3a, MH.3a-ii, MH.3b-i, MH.3b-ii, MH.5, MH.4a–b, MH.7,
MH.6a–b, MH.8a-i, MH.8a-ii, MH.8b, MH.8c, close-out; M1.2c whenever MR.1 and MR.3 have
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
  - **Probe:** a scratch test at the session layer, three sessions. A founds a group and seats
    B; A seals message m1 at epoch n; A invites C, which moves A to n+1 and, because the Add
    commit is dropped (V19), leaves B at n; A seals m2 at n+1. Offer each seal to each of the
    other two and record, per pair, whether `receive_sealed` returns `Err(Refused)`, `Ok(false)`
    or `Ok(true)`, and the reason text. Two cases matter: C, seated at n+1, offered m1 (a seal
    from a past epoch), and B, left at n, offered m2 (a seal from an epoch it never reached).
    The first draft's wording, "B is offered A's epoch-n seal", is not a stale seal: B is still
    at n and the seal is current for it. This is not the same probe as the delivery-engine
    plan's M1.10, which tests `OpenMlsKeyLayer::seal` and `open` in
    `ports/keylayer-openmls/tests/` and cannot say what the session returns; the two are two
    probes at two layers, and each cites the other's table (that plan's text still says one
    file serves both: for other plans).
  - **Success criteria:** the observed result for each of the two cases, one epoch apart and
    two.
  - **Disposition:** keep-as-fixture; it becomes MH.1's scenario. What MH.1 does with each
    outcome: `Err(Refused)` or `Ok(false)` for a case makes that case MH.1's must-catch (the
    message is not read); `Ok(true)` for a case means that seal is not stale on today's code,
    the case is dropped from MH.1 and recorded in `HARNESS.md`; if both cases return
    `Ok(true)`, MH.1 has no must-catch, this plan is changed before MH.1 starts, and the
    delivery-engine plan is told by task id.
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
    with what it needs (root, fixed ports, a container), so Open Question 1 can be answered;
    for each, whether the block can be selective (one pair of peers cut off from each other
    while a third address stays reachable from both), which the helpers plan's M5.1e needs
    ("direct path blocked, relay reachable"); and what removes the block if the run that made
    it is killed.
  - **Disposition:** throwaway.
- [ ] **D6: Which crate writes `tracing` events to the Android log?**
  - **Probe:** start from what croft already records (V23): a `tracing-subscriber` writer into
    `__android_log_write`, no new crate, `tracing-subscriber` moving from a dev-dependency to a
    dependency. Confirm that route against the NDK header and `cargo tree` for what the move
    adds to the Android build. Only if it fails are other crates read, against
    `CroftC/.claude/SUPPLY-CHAIN.md` and `DECISIONS.md`.
  - **Success criteria:** the recorded route confirmed with the added packages listed, or the
    reason it fails and one named crate and version in its place.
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

- [ ] **D9: What is the largest group today's session can form?** (Pass 2.)
  - **Probe:** a scratch test, three sessions: A founds, seats B, then seats C; A seals; record
    whether B and C each open it, and each session's `mls_epoch`. V19 says, from reading, that
    B stays one epoch behind and cannot open it.
  - **Success criteria:** the largest N at which every member opens every other member's seal,
    recorded with the test's output. If it is not two, M2.2c, MH.4b and § Exit are changed here
    before M2.2c starts.
  - **Disposition:** keep-as-fixture; it becomes the pinned refusal in M2.2c.
- [ ] **D10: Do the T2 tests fit under the swarm lock and the gate's time limit?** (Pass 2.)
  - **Probe:** read `ports/transport-iroh/src/testing.rs:44-52` and `ci.yml`'s `timeout-minutes`
    (30 on `gate`); from the existing swarm tests' recorded times (500 to 2500 ms per swarm) and
    the count of T2 tests this plan adds, estimate the longest hold and the longest queue. The
    estimate is replaced by a measurement in M2.2a's Done-when.
  - **Success criteria:** a per-test budget and a total, and one of two answers: the T2 tests
    run inside `cargo test --workspace`, or they run in a serial job of their own (which adds a
    `ci.yml` job to M2.2a and a local command equal to it).
  - **Disposition:** throwaway.
- [ ] **D11: What does CISS's `SimClock` offer, and does the new port match it?** (Pass 2.)
  - **Probe:** read `CISS/src/clock.rs` and its tests, and `discovery/AGENTS.md` § Working rules
    (the seam anecdote `DECISIONS.md:192-193` points at).
  - **Success criteria:** a paragraph for M1.2a's ADR: what `SimClock` models (day granularity),
    whether a wake-window clock can be the same shape, and "match" or "diverge, because".
  - **Disposition:** throwaway; the paragraph lands in the ADR.

**Done when:** D1–D11 are recorded with evidence, and any task they change has been changed here.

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
      and carries sealed bytes between them by a function. Every run opens its sessions on
      fresh temporary directories (a session keeps two stores, `<path>` and `<path>.mls.redb`,
      `ffi/src/session.rs:127-151`), so "runs twice" never reads the first run's state. `ci.yml`
      gains the crate's clippy and fmt steps in `ports-and-ffi`.
    - **Call chain:** `make gate` → `cargo test --workspace` (`Makefile:74`) →
      `harness/tests/b0.rs` → `croft_harness::run_t1` → `Session::open` / `create_group` /
      `mls_key_package` / `invite` / `accept_invite` / `group_record` +
      `transport_iroh::record::encode_inline` + `accept_record` / `dispatch(SelectGroup)` and
      `dispatch(TypeChar)` / `send_sealed` / `receive_sealed` (`ffi/src/session.rs`; the order
      is the one `ffi/tests/sealed_timeline_pins.rs:44-72` uses, V25). So `croft-harness`
      depends on `croft-ffi`, `transport-iroh` and `chat-core` at T1.
    - **Wiring test:** `harness/tests/b0.rs::b0_runs_twice_to_the_same_logical_end_state` and
      `::b0_fails_when_its_invariant_is_inverted`, the second asserting which assertion failed
      (the read on the other client) and that set-up completed, not merely that the run failed.
      RED first because the crate does not exist.
    - **Depends on:** M0.6 (the parent ACCEPTED).
    - **Write-set:** `Cargo.toml` + `Cargo.lock` + `harness/Cargo.toml` + the crate's arm in
      `ci.yml` (one unit: a crate and its registration; `ci.yml:88-89` requires the arm in the
      commit that adds the crate); `harness/src/lib.rs`; `harness/tests/b0.rs`. Riding the same
      commit by croft's gate G2 (a status claim ships with the thing that made it true):
      `README.md:21` + `CLAUDE.md`. That is the named exception of Decided by agent 12.
      `HARNESS.md` is M1.1e.
    - **Risks:** the count is three units plus the G2 pair; Pass 3 is asked whether that is
      honest. Swarm-free by design, so `SwarmLock` is not needed at T1. openmls draws its own
      randomness, so the seed governs the scenario (ordering, fault schedule), not the
      ciphertext. The scenario value has no helper actor (a relay, a meer); the helpers plan
      asks whether a modelled holder for a meer can be expressed at T1 (its D3 and M5.2d), and
      by Decided by agent 11 that actor type is added by the helpers plan's task that needs it.
    - **Done when:** (1) B0 (two clients, one message, read on the other) runs at T1 twice to the
      same logical end state, and the same scenario with its invariant inverted fails on that
      assertion; (2) `cargo test -p croft-harness --test b0` green, and `make gate` green.
    - **Validation:** moderate — the wiring tests, plus one run by hand of the printed re-run
      line.
  - **M1.1e — `HARNESS.md`, created.** (Pass 2: split out of M1.1a, whose write-set was over
    three files. It runs straight after M1.1a and before M1.1b, which writes into the file.)
    - **Changes:** `HARNESS.md` at the croft root with the T1 section: what T1 runs (real
      sessions, real MLS, a function for the carriage), what it cannot prove, and the note that
      `README.md`'s "workflow harness" is the Android journey harness, a different thing.
    - **Call chain:** not code. The check that the document is connected: `README.md:21` and
      `CLAUDE.md` link to it (the lines M1.1a added), and every later task that adds a tier, a
      fault or an invariant writes its section here.
    - **Wiring test:** none (a document). What catches it being wrong: the close-out reads it end
      to end against the Execution Log.
    - **Depends on:** M1.1a.
    - **Write-set:** `HARNESS.md`.
    - **Risks:** a document that says more than has run breaks G2; the T1 section is written
      from M1.1a's Execution Log entry, not from this plan.
    - **Done when:** (1) a reader can tell from the file what a green T1 run does and does not
      show; (2) the links from `README.md` and `CLAUDE.md` resolve.
    - **Validation:** narrow.
  - **M1.1b — the event and fault vocabulary, with honest refusal.**
    - **Changes:** the fourteen events and four faults as typed values; `run_t1` executes the
      ones D1 found a call for and refuses, by name and with a reason, a scenario that uses one
      it cannot execute. D1's table goes into `HARNESS.md`.
    - **Call chain:** `harness/tests/events.rs` → `Scenario` builder → `run_t1` → the event's
      executor → `Session`.
    - **Wiring test:** `harness/tests/events.rs::every_executable_event_changes_the_end_state`
      and `::an_event_the_runner_cannot_execute_is_refused_by_name`.
    - **Depends on:** M1.1a, M1.1e, D1.
    - **Write-set:** `harness/src/scenario.rs` with its `mod` line in `harness/src/lib.rs` (one
      unit); `harness/tests/events.rs`; `HARNESS.md`.
    - **Risks:** a silently skipped event would make every later scenario a false green; the
      refusal test is the guard. The executors D1 finds missing are owned by later tasks
      (Decided by agent 2).
    - **Done when:** (1) a scenario using go-absent, return, kill and restart runs at T1, and
      one using an unexecutable event is refused with that event's name;
      (2) `cargo test -p croft-harness --test events`.
    - **Validation:** narrow.
  - **M1.1c — the report and the seed re-run line.**
    - **Changes:** a per-scenario, per-assertion report as JSON lines; every failure prints the
      seed as a one-line re-run command. An assertion is pass, fail or tolerated; a scenario
      also has a fourth state, refused (M1.1b's refusal of an event the runner cannot execute),
      which is recorded by name with its reason and is never counted as a pass. Each assertion
      carries an id, which is what a must-catch names. The re-run promise is proven here at T1
      only: at T2 the seed fixes the scenario's order and the fault schedule, not the order in
      which real processes receive frames, and `HARNESS.md` says so per tier (M2.2c).
    - **Call chain:** `harness/tests/report.rs` → `run_t1` → `Report` → the printed line → a
      second `run_t1` with that seed.
    - **Wiring test:** `harness/tests/report.rs::the_printed_seed_reproduces_the_same_failure`
      and `::a_refused_scenario_is_reported_as_refused_and_not_as_a_pass`.
    - **Depends on:** M1.1b.
    - **Write-set:** `harness/src/report.rs` with its `mod` line in `harness/src/lib.rs` (one
      unit); `harness/tests/report.rs`.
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
    - **Write-set:** `harness/src/export.rs` with its `mod` line in `harness/src/lib.rs` (one
      unit); `harness/tests/export_roundtrip.rs`; `harness/Cargo.toml` + `Cargo.lock` (one
      unit, if `serde_json` is not already a dependency of the crate).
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
      names this ADR). The ADR reads CISS's `SimClock` first (D11; the workspace's
      `DECISIONS.md:190-193` records it as built so that nobody invents a second `Clock` trait)
      and says "match" or "diverge, because". The clock port returns a plain integer or a
      `Duration`, never `SystemTime` or `Instant`: the lint this task turns on disallows those
      types in a core (V25). `trait Clock` and a seeded-randomness port beside `LamportSource`
      (`core/social-tree-core/src/ports/mod.rs:108`) with mocks beside the existing mocks; a
      `clippy.toml` for `chat-core` with the clock lints; `core-purity` gains `chat-core`'s
      clippy and fmt steps.
    - **Call chain:** CI job `core-purity` → `cargo clippy -p chat-core` → `core/chat-core/
      clippy.toml`. For the ports: `harness` → the traits (M1.2b is their first caller).
    - **Wiring test:** the refusal, watched through the layer that runs it: a pushed branch that
      adds `SystemTime::now()` to `core/chat-core/src/update.rs` turns `core-purity` red, and the
      branch without it is green. The run URLs are recorded in the Execution Log.
    - **Depends on:** D2, D11.
    - **Write-set:** `core/social-tree-core/src/ports/mod.rs`; `core/chat-core/clippy.toml`;
      `.github/workflows/ci.yml`. The ADR file is its own commit ahead, as in MH.3a.
    - **Risks:** the ports have no production caller until the delivery engine's queue (M1.3); in
      this plan their caller is the harness. If M1.2b slips, the traits are dead code. The lint
      covers `std::time` only; a randomness read in a core is not linted (Open Question 4).
      A red `core-purity` does not stop a merge today (V20, Open Question 8).
    - **Done when:** (1) a clock read in `chat-core` turns the `core-purity` check red on its
      pull request (nothing stops the merge today; Open Question 8); (2) the two CI runs above,
      plus `make gate` green locally; and, if D11's answer needs a row in the workspace's
      `DECISIONS.md` or `SHARED-CODE.md`, the meta-repo PR that adds it is open and cited.
    - **Validation:** moderate — the refusal is watched in CI, not inferred from the config.
  - **M1.2b — the wake-model clock drives the runner.**
    - **Changes:** a `WakeClock` in the harness implementing `Clock`, advancing only as the
      scenario's wake model grants windows; `run_t1` schedules events through it.
    - **Call chain:** `harness/tests/wake_clock.rs` → `run_t1` → `WakeClock` → `Clock`.
    - **Wiring test:** `harness/tests/wake_clock.rs::
      an_event_outside_every_granted_window_does_not_run` and
      `::a_year_of_simulated_days_runs_in_under_a_second`.
    - **Depends on:** M1.1a, M1.2a.
    - **Write-set:** `harness/src/clock.rs` with its `mod` line in `harness/src/lib.rs` (one
      unit); `harness/tests/wake_clock.rs`.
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
    layer. The scenario has three sessions, because on today's code a member already seated
    does not advance when another is invited (V19): A seats B, seals m1, invites C, seals m2.
    It is the one scenario of this plan with three sessions; it does not need every member to
    read every message, which is exactly what it shows failing.
  - **Call chain:** `harness/tests/stale_seal.rs` → `run_t1` → `Session::send_sealed` at epoch n
    → `Session::invite` of a third session (the inviter moves to n+1) → `Session::send_sealed`
    at n+1 → `Session::receive_sealed` of the epoch-n bytes on the session seated at n+1, and
    of the epoch-n+1 bytes on the session left at n.
  - **Wiring test:** `harness/tests/stale_seal.rs::
    a_seal_the_receiver_cannot_open_fails_the_read_assertion` (must catch; one case per
    direction D3 found refused) and `::a_seal_from_the_receivers_own_epoch_passes_it` (must
    pass). The assertion named is the scenario's own, the one B0 uses ("the message sent is
    read on the receiving client"), with its id from M1.1c; it is not one of MH.2's global
    invariants, which do not exist when this task runs. The must-catch asserts that this
    assertion failed and that set-up and every other assertion passed.
  - **Depends on:** M1.1a, D3.
  - **Write-set:** `harness/tests/stale_seal.rs`; `harness/src/lib.rs`.
  - **Risks:** the delivery-engine plan's M1.9 (the late-accept rule) and M1.10 (its MLS probe)
    change what a stale seal does; this scenario is then re-pointed by that plan's M1.14b, which
    owns the edit to `harness/tests/stale_seal.rs`, and is not deleted. Two runs differ in ciphertext; the comparison is
    of messages, order and end state. Which direction is the must-catch is D3's finding, with a
    stated disposition for each outcome, including the one in which no seal is refused.
  - **Done when:** (1) the rig reports the stale seal as a message not read, naming the
    assertion; (2) `cargo test -p croft-harness --test stale_seal`.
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
    the hand-over: an invariant added later cannot arrive without its fixture). Each must-catch
    asserts the id of the invariant that fired and that the other one passed, so a fixture that
    fails at set-up, or trips the wrong invariant, is itself a failing test.
  - **Depends on:** M1.1a, M1.1c.
  - **Write-set:** `harness/src/invariants.rs`; `harness/tests/invariants.rs`;
    `harness/src/lib.rs` (the `mod` line and `run_t1`'s call to the checker).
  - **Risks:** invariants 3 to 5 are owed by other tasks, and a hand-over nobody collects is a
    silent gap; the registration guard above and the table in `HARNESS.md` (seven rows, each
    "present" or "owed by <task id>"; see the end of these Risks) are the two checks, and this plan's close-out reads
    that table. V17 still holds: no status word exists in code today. The parent's decision 6
    item 2 also has the harness run the integrity replay on every scenario; the replay is the
    delivery-engine plan's M1.7a (`verify_integrity`). Neither M1.7a nor M1.7b there says, in
    its Changes or write-set, that it joins this checker, so the hand-over is one-sided today:
    it is listed as owed in `HARNESS.md` and reported to that plan (for other plans). The same
    is true of the helper-dependency fixture of MH.6. Decided by agent, Pass 2: this task's
    write-set stays at three, and the table of what is present and what is owed goes into
    `HARNESS.md` with M2.2c's edit of that file. It has seven rows: the five invariants above,
    the integrity replay, and the helper-dependency fixture, each "present" or "owed by <plan
    and task id>".
  - **Done when:** (1) duplicate delivery and a non-deterministic fold are each caught, by name,
    by a scenario built to commit them, and an invariant offered without a must-catch is refused;
    (2) `cargo test -p croft-harness --test invariants`.
  - **Validation:** narrow.
- [ ] **MH.3 A transport seam.** *Probe:* a port under the social transport (an ADR, since
  ADR-0003 deviated on purpose), so T2 can inject drop, delay, reorder, and duplicate **on
  receive** (below gossip's dedup). *Success:* each fault has a must-catch and a must-pass
  scenario. *Gates:* none.
  - **MH.3a — the ADR and the seam.**
    - **Changes:** the ADR (number allocated when written; see § Documentation Impact); a trait under the social transport
      that `GossipTransport` implements, with `GossipLink` holding the trait object
      (`ffi/src/link.rs:81` holds a concrete `GossipTransport` today); the stale
      comment in `ports/transport-iroh/Cargo.toml:5-8` corrected. Decided by agent, Pass 2: the
      trait lives in `ports/transport-iroh`, beside the type that implements it, unless the ADR
      finds a reason against; both callers (`GossipLink` here, `croft-peer` in MH.3a-ii) reach
      the transport through it.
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
    - **Done when:** (1) `GossipLink` reaches the social transport only through the seam and
      every existing test passes (the headless peer follows in MH.3a-ii; until then it still
      calls `GossipTransport::start` directly, and this part does not claim otherwise);
      (2) `make gate`.
    - **Validation:** moderate — `make gate`, and `make bindings`.
  - **MH.3a-ii — the headless peer goes through the seam.** (Pass 2: by Decided by agent 3 the
    peer calls `GossipTransport` directly, so a seam placed only in `GossipLink` would never be
    on the peer's path and no fault could reach it.)
    - **Changes:** `croft-peer` holds its transport as the seam's trait object and takes an
      optional wrapper around it at start.
    - **Call chain:** `bin/croft-peer/tests/b0_loopback.rs` → `croft_peer::run` → the seam →
      `GossipTransport::start` (`ports/transport-iroh/src/transport.rs:118`).
    - **Wiring test:** `bin/croft-peer/tests/b0_loopback.rs::
      two_processes_exchange_one_sealed_message` stays green through the seam, plus
      `::a_peer_started_over_a_counting_wrapper_passes_every_frame_through_it` (RED until the
      peer uses the seam: the wrapper counts zero frames).
    - **Depends on:** MH.3a, M2.2a.
    - **Write-set:** `bin/croft-peer/src/lib.rs`; `bin/croft-peer/tests/b0_loopback.rs`.
    - **Risks:** the delivery-engine plan's M1.3c later moves the peer onto its driver; the seam
      must be on that driver's path too, and that plan is told (for other plans).
    - **Done when:** (1) no code outside `ports/transport-iroh` names `GossipTransport::start`
      except through the seam (`grep -rn 'GossipTransport::start' ffi/src bin` → the seam's
      construction sites only); (2) `cargo test -p croft-peer --test b0_loopback`.
    - **Validation:** narrow.
  - **MH.3b — the four faults, on receive.** Split in two by Pass 2: the layer alone, then the
    layer on the peer's path at T2.
  - **MH.3b-i — the fault layer.**
    - **Changes:** a fault layer implementing the seam around any other implementation of it:
      drop, delay, reorder, duplicate applied to received frames, scheduled by the scenario's
      seed. It lives in `croft-harness` (Decided by agent, Pass 2: the peer already depends on
      the harness for the scenario value, so the peer can build the layer from the scenario's
      fault schedule inside its own process).
    - **Call chain:** `harness/tests/fault_layer.rs` → the layer → a stand-in implementation of
      the seam that hands it a fixed list of frames.
    - **Wiring test:** `harness/tests/fault_layer.rs`, one test per fault that the frames coming
      out differ from the frames going in exactly as the schedule says, and one that an empty
      schedule changes nothing.
    - **Depends on:** MH.3a.
    - **Write-set:** `harness/src/faults.rs` with its `mod` line in `harness/src/lib.rs` (one
      unit); `harness/tests/fault_layer.rs`.
    - **Risks:** the same seed gives the same schedule; it does not give the same arrival order
      at T2 (M1.1c), so a fault "on the third frame" may hit a different frame on a second run.
    - **Done when:** (1) each of the four faults does to a known list of frames what its
      schedule says; (2) `cargo test -p croft-harness --test fault_layer`.
    - **Validation:** narrow.
  - **MH.3b-ii — the faults at T2, each with a must-catch and a must-pass.**
    - **Changes:** `croft-peer` wraps its transport in the fault layer when its scenario has a
      fault schedule; the T2 fault scenarios.
    - **Call chain:** `bin/croft-peer/tests/faults.rs` → `croft_harness::run_t2` (M2.2c) → two
      `croft-peer` processes → the seam → fault layer → `GossipTransport`.
    - **Wiring test:** `bin/croft-peer/tests/faults.rs`, a must-catch and a must-pass per fault,
      at two peers; each must-catch names the assertion that failed. Each test holds `SwarmLock`
      inside its 60 s budget, so a delay fault's delay is seconds, not minutes.
    - **Depends on:** MH.3a-ii, MH.3b-i, M2.2c.
    - **Write-set:** `bin/croft-peer/src/lib.rs`; `bin/croft-peer/tests/faults.rs`; `HARNESS.md`.
    - **Risks:** the task text says "Gates: none", but the faults cannot be exercised without the
      T2 runner; this part is ordered after M2.2c. A layer above gossip cannot partition (the
      § Grounding point), which is why separation is MH.4's job and not a fifth fault here.
      Eight swarm-forming tests are added to the queue behind `SwarmLock` (V21, D10).
    - **Done when:** (1) each fault, injected, is caught by its must-catch scenario and tolerated
      by its must-pass one; (2) `cargo test -p croft-peer --test faults`.
    - **Validation:** moderate.
- [ ] **MH.4 A real partition.** *Probe:* per-peer blocking at the network level (socket
  filtering or separate network namespaces; the choice stated with its reason), so gossip itself
  is separated and `NeighborDown`/`NeighborUp` fire. *Success:* a 4|3 split in which a message
  sent on one side is provably absent on the other until heal. *Gates:* MH.3, M2.2.
  Scoped by Pass 2 (Decided by agent 10, on the principle of the owner's answer to P1-8): seven
  peers cannot form one group on today's code (V19), so at MH's Exit the split is of the group
  today's code can form, two peers, one on each side. The 4|3 split of the task text arrives
  with the delivery-engine plan, after its M1.11 carries commits, in the task of that plan
  that uses this block (its M1.5c); it is listed for that plan. Split in two parts, because
  the block and the events that use it are four files.
  - **MH.4a — the block.**
    - **Changes:** a network block between two named peers' endpoints, driven from the test
      process, by the mechanism D5 and Open Question 1 settle; and its removal. The block
      records what it installed in a file under the run's temporary directory, removes it on
      drop, and a `clear` entry point removes anything a killed run left behind; the T2 runner
      calls `clear` before every run.
    - **Call chain:** `harness/tests/partition_block.rs` → `croft_harness::partition` → the
      operating system.
    - **Wiring test:** `harness/tests/partition_block.rs::
      two_sockets_cannot_exchange_a_datagram_while_blocked_and_can_after` and
      `::a_block_left_by_a_killed_run_is_removed_by_clear`.
    - **Depends on:** D5, Open Question 1.
    - **Write-set:** `harness/src/partition.rs` with its `mod` line in `harness/src/lib.rs` (one
      unit); `harness/tests/partition_block.rs`.
    - **Risks:** needs root or a container on at least one of the two hosts; a test that needs
      root cannot sit in `cargo test --workspace`, so where it runs is part of the answer. A
      rule left on the owner's laptop after a kill is the harm to avoid: nothing here is run on
      the laptop before Open Question 1 is answered, and the Execution Log records the host's
      rule list before and after the first run.
    - **Done when:** (1) the block separates two sockets and leaves no rule behind, killed or
      not; (2) the command D5 and Open Question 1 produce, recorded here before the task starts.
    - **Validation:** broad — run on the host it will run on; the host's rule list read before
      and after.
  - **MH.4b — partition and heal at T2.**
    - **Changes:** the `partition` and `heal` events executed by the T2 runner through MH.4a.
    - **Call chain:** `bin/croft-peer/tests/partition.rs` → `croft_harness::run_t2` → the block
      → the operating system → `GossipTransport`'s `NeighborDown` / `NeighborUp`
      (`transport.rs:253-257`).
    - **Wiring test:** `bin/croft-peer/tests/partition.rs::
      a_message_sent_on_one_side_is_absent_on_the_other_while_split`,
      `::neighbor_down_fires_on_both_sides_of_the_split` and
      `::a_message_sent_after_heal_arrives`.
    - **Depends on:** MH.4a, MH.3b-ii, M2.2c.
    - **Write-set:** `harness/src/t2.rs`; `bin/croft-peer/tests/partition.rs`; `HARNESS.md`.
    - **Risks:** "provably absent" is a negative: the test waits a stated bound longer than the
      measured delivery time and says so. Whether a message sent DURING the split arrives after
      heal is not asserted here: there is no queue today, and what gossip does with it is
      recorded as observed in `HARNESS.md`; asserting it is the delivery-engine plan's (its
      M1.5c). Whether the block can leave a relay reachable is D5's answer and the helpers
      plan's need (its M5.1e), not this part's.
    - **Done when:** (1) two peers are split, a message sent on one side is absent on the other
      for the stated bound, both sides see `NeighborDown`, and after heal both see `NeighborUp`
      and a new message arrives; (2) `cargo test -p croft-peer --test partition` by the command
      MH.4a recorded.
    - **Validation:** broad — run on the host it will run on, with the per-peer logs read.
- [ ] **MH.5 The same scenario at T1 and T2, end states compared.** *Success:* a deliberate
  divergence between the tiers is reported. *Gates:* M1.1, M2.2.
  - **Changes:** a comparison of the logical end state of one scenario run by `run_t1` and by the
    T2 runner.
  - **Call chain:** `bin/croft-peer/tests/tiers_agree.rs` → `run_t1` and `run_t2` → `Report` →
    the comparison.
  - **Wiring test:** `bin/croft-peer/tests/tiers_agree.rs::b0_ends_the_same_at_t1_and_t2` and
    `::a_deliberate_divergence_is_reported`.
  - **Depends on:** M1.1c, M2.2c.
  - **Write-set:** `harness/src/compare.rs` with its `mod` line in `harness/src/lib.rs` (one
    unit); `bin/croft-peer/tests/tiers_agree.rs`.
  - **Risks:** T2 forms a real swarm, so this test takes `SwarmLock` (V12) inside its budget.
    The test lives in `croft-peer`'s package because only there can it find the binary (V22).
  - **Done when:** (1) B0 agrees across the tiers and a planted difference is named; (2) `cargo
    test -p croft-peer --test tiers_agree`.
  - **Validation:** narrow.
- [ ] **MH.6 The all-helpers-off library as a permanent CI gate (plan decision 34).** Every rung
  runs with every helper off on every change, from here on. Helper-on variants are added beside
  it in M5, never instead. A real `schedule:` trigger for the scale sweep. *Success:* the job is
  live on every pull request and has gone red once, on a library scenario that fails (watched
  through a pushed PR). *Gates:* M1.1.
  "Gate" is decision 34's word. What exists after this task is a check that runs on every pull
  request and turns red; on today's repository nothing stops a merge over it (V20). Whether it
  becomes a required check is Open Question 8, the owner's.
  Reworded under the owner's answer to walk item P1-8 ("Accept all as recommended"; the answer
  is quoted in MH.2). The first draft's Success, "a change that makes the queue wait on a helper
  fails the gate", needs a queue and a helper, and neither exists at MH's Exit. That refusal is
  a must-catch like the invariants: the fixture is added to the library by the delivery-engine
  plan's M1 task that builds the offer loop (M1.3c as that plan reads today), and the helper
  switch it turns by the helpers plan's M5. Pass 2 found that hand-over one-sided: no M1 task of
  the delivery-engine plan carries the fixture in its Changes, wiring test or write-set today.
  It is reported to that plan (for other plans) and listed as owed in `HARNESS.md`'s table
  (M2.2c). What the job asserts in between is Open Question 5, still open.
  Split in two by Pass 2: the library and its job, then the scheduled sweep.
  - **MH.6a — the library and the `helpers-off` check.**
    - **Changes:** the library as a named list of scenarios with fixed seeds, run at T1 and,
      where a scenario has one, at T2; a named CI job that runs it. The library asserts the
      list it ran: a scenario that is refused (M1.1c's fourth state) or missing from the run
      fails the library, so an empty or wholly refused library cannot be green. The job has
      `timeout-minutes`, inherits the workflow's `permissions: contents: read`, pins its
      actions by commit as `ci.yml` does, and on failure uploads the per-peer logs and the
      JSON-lines report, so a red run can be read (no workflow uploads an artifact today).
    - **Call chain:** `pull_request` → `ci.yml` job `helpers-off` → `cargo test -p croft-harness
      --test library` (`run_t1`) and `cargo test -p croft-peer --test library_t2` (`run_t2`).
      The same two commands run locally, and `make gate` already runs both through `cargo test
      --workspace`. What the separate job adds is a check with its own name on every pull
      request, the place the helper switch and the no-relay assertion live from M5 on, and the
      uploaded logs; until the delivery-engine plan's fixture lands it runs no test `gate` does
      not, and `HARNESS.md` says so.
    - **Wiring test:** watched through a pushed PR: a throwaway branch in which a library
      scenario is made to fail (B0 with its invariant inverted, the fixture M1.1a already has)
      turns `helpers-off` red and the uploaded logs are opened; `main` is green. Both run URLs
      go in the Execution Log. Locally: `harness/tests/library.rs::
      the_library_ran_exactly_the_named_scenarios` and `::a_refused_scenario_fails_the_library`.
    - **Depends on:** M1.1c, M2.2c; the library at this point is B0 only and grows with every
      later rung. Open Question 5 before the job's assertion is written.
    - **Write-set:** `harness/tests/library.rs` + `bin/croft-peer/tests/library_t2.rs` (one
      unit: the library's two entry points); `.github/workflows/ci.yml`; `HARNESS.md`.
    - **Risks:** a red job on an inverted invariant proves the job is wired; it does not stop a
      merge today (V20), and it does not prove that a helper dependency is caught. `HARNESS.md`
      says both until Open Question 8 is answered and the delivery-engine plan's fixture lands.
    - **Done when:** (1) a change that breaks a library scenario turns `helpers-off` red on its
      pull request with every helper off (today: no relay contacted, per Open Question 5's
      answer), and the red run's logs can be read from the run page; nothing stops the merge
      today (Open Question 8); (2) the two PR runs.
    - **Validation:** broad — the red run is watched on GitHub.
  - **MH.6b — the scheduled sweep.**
    - **Changes:** a workflow `sweep.yml` with `schedule:` and `workflow_dispatch`, workflow
      `permissions: contents: read`, `issues: write` on the one job that reports, a
      `timeout-minutes`, and actions pinned by commit. It runs the library with freshly drawn
      seeds and prints each seed. On failure it opens one issue carrying the seed and the
      re-run line, and comments on that issue if it is still open at the next failure.
    - **Call chain:** `schedule` or `workflow_dispatch` → `sweep.yml` → the library with drawn
      seeds → on failure, the issue.
    - **Wiring test:** watched on GitHub: one scheduled run observed green; one run started by
      hand on a throwaway branch whose library is made to fail, which opens an issue; a second
      such run, which comments on it. The run URLs and the issue URL go in the Execution Log,
      and the issue is closed afterwards.
    - **Depends on:** MH.6a.
    - **Write-set:** `.github/workflows/sweep.yml`; `harness/tests/library.rs` +
      `bin/croft-peer/tests/library_t2.rs` (one unit, as in MH.6a: the fixed seed is replaced
      by one taken from the environment when the sweep sets it).
    - **Risks:** a scheduled workflow with no failure route is a notification nobody reads
      (`CroftC/.claude/CI-PATTERN.md`); the failure route is therefore watched, not assumed.
      The sweep itself is the delivery-engine plan's M1.6; this part gives it the trigger, and
      until M1.6 the scheduled run sweeps B0 only. No workflow of this repository has `issues:
      write` today.
    - **Done when:** (1) a failing sweep opens one issue a person can re-run from, and a second
      failure does not open a second; (2) the three runs above.
    - **Validation:** broad — the schedule and the failure route are both watched on GitHub.
- [ ] **MH.7 The endpoint stall diagnosed.** *Probe:* find why about twenty endpoints on one host
  stall formation, before any 14 or 21 run. *Success:* the cause named from captured evidence,
  or the limit recorded as a harness bound with its reason. *Gates:* M2.2.
  - **Changes:** none to production code; a recorded diagnosis, and a bound in the orchestrator
    if no cause is found.
  - **Call chain:** not code. The output is cited by `HARNESS.md` and by the doc comment in
    `ports/transport-iroh/src/testing.rs`, which today says the cause is unnamed.
  - **Wiring test:** none (a measurement). The check that the output is connected:
    `bin/croft-peer/tests/t2_b0.rs::the_orchestrator_refuses_more_endpoints_than_the_recorded_bound`,
    if a bound is the result.
  - **Depends on:** M2.2c.
  - **Write-set:** `HARNESS.md` + the doc comment in `ports/transport-iroh/src/testing.rs` (one
    unit: the two places that state the cause); `harness/src/t2.rs` +
    `bin/croft-peer/tests/t2_b0.rs` (one unit, only if a bound is the result); the capture files
    under `ops/` (one unit).
  - **Risks:** the stall was seen under `make gate` across several processes, not in one binary
    (V12); the capture has to reproduce that shape. The stall is about live endpoints, not
    group members: the capture raises the endpoint count with several two-peer groups or bare
    transports, and does not need a group of seven, which today's code cannot form (V19).
  - **Done when:** (1) the cause is named from captured evidence, or the limit is a refused
    number with its reason; (2) the capture files committed under `ops/` and cited.
  - **Validation:** broad — measurement on this laptop and on the CI runner, n stated.
- [ ] **MH.8 Tracing to logcat (E128)** per decision 6 item 4, with the wake and battery
  counters. *Success:* every refusal and every state change of the social app visible in `make
  logcat`. [device: android]. *Gates:* none.
  Widened by Pass 2. E128 is the calling app's gap (V24), and the parent's item 4 says the sink
  is built "once, for this plan and the relay-flap work", so a sink installed only from the
  social app does not discharge it: part MH.8c has the calling app install the same sink. And
  MH.8a is split in two, because its off-device test could not reach a function written in the
  Android-only module, and an existing test already passes without any sink (V23).
  - **MH.8a — the sink, and `make logcat`.** Two parts.
  - **MH.8a-i — the sink, built where a host test can reach it.**
    - **Changes:** a module `ffi/src/logsink.rs`, compiled on every target, with one install
      function that takes the writer as a parameter, installs a `tracing` subscriber over it
      once, and returns "already installed" as a value on a second call instead of aborting.
      `tracing-subscriber` moves from a dev-dependency to a dependency (D6).
    - **Call chain:** `ffi/tests/tracing_pins.rs` → `croft_ffi::logsink::install(writer)` → the
      subscriber → `tracing::warn!` in `ffi/src/session.rs` (for example `open_sealed`, `:865`)
      → the writer.
    - **Wiring test:** `ffi/tests/tracing_pins.rs` is an existing file; the new pins are
      `::a_refusal_reaches_the_writer_the_install_function_was_given`,
      `::a_warn_from_a_target_that_is_not_ours_reaches_it_too` (iroh's WARN line is the one
      E128 wants) and `::installing_twice_is_reported_and_does_not_abort`. They call the
      install function; the file's existing `every_refusal_warns` uses its own capturing layer
      and would stay green with no sink at all, so it is not the wiring test.
    - **Depends on:** D6.
    - **Write-set:** `ffi/src/logsink.rs` with its `mod` line in `ffi/src/lib.rs` (one unit);
      `ffi/tests/tracing_pins.rs`; `ffi/Cargo.toml` + `Cargo.lock` (one unit).
    - **Risks:** a global subscriber can be set once per process, so the three pins need their
      own test binary or a process each; how is settled when the test is written and recorded.
      A dependency moved into the shipped library needs its reason and the osv gate.
    - **Done when:** (1) a refusal at the FFI boundary, and a WARN from another crate, reach the
      writer the install function was given; (2) `cargo test -p croft-ffi --test tracing_pins`.
    - **Validation:** narrow.
  - **MH.8a-ii — the Android writer, the export, and `make logcat`.**
    - **Changes:** on Android, a writer over `__android_log_write` (D6) passed to MH.8a-i's
      install function; a uniffi export that installs the sink with the platform's writer
      (standard error off Android), so either app can call it; `make logcat` gains the social
      app's tag.
    - **Call chain:** an app's start → the generated Kotlin `installLogSink()` →
      `croft_ffi::logsink` → on Android the liblog writer → logcat.
    - **Wiring test:** `ffi/kotlin/src/test/kotlin/WiringTest.kt`, a new test that the generated
      call exists, succeeds, and reports "already installed" on a second call (`make
      bindings`); the on-device halves are MH.8b and MH.8c.
    - **Depends on:** MH.8a-i.
    - **Write-set:** `ffi/src/logsink.rs` + `ffi/src/android.rs` (one unit: the export and the
      writer it selects on Android); `ffi/kotlin/src/test/kotlin/WiringTest.kt`; `Makefile`.
    - **Risks:** the existing JNI hook is bound to the calling app's package (V14), which is why
      the entry is a uniffi export and not a second JNI symbol. The Android writer cannot be
      run on the host: `make ffi-android` proves it links, and only the device runs prove a
      line arrives.
    - **Done when:** (1) the generated Kotlin can install the sink twice without a crash; (2)
      `make bindings`, and `make ffi-android`.
    - **Validation:** moderate.
  - **MH.8b — the social app calls it, with the counters, on a phone.**
    - **Changes:** the social app installs the sink at start and logs its state changes; the
      wake and battery counters D7 mapped.
    - **Call chain:** `android/social/.../SocialActivity.kt` → the install call → MH.8a.
    - **Wiring test:** a JVM test in `android/social/src/test/` that the surface logs every
      refusal it renders, and the device run: `make logcat` on the Samsung shows a refusal and a
      state change of the social app.
    - **Depends on:** MH.8a-ii, D7; the social-app plan's rebuild of `android/social` (see Risks).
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
  - **MH.8c — the calling app installs the same sink (E128's own subject).** (Pass 2.)
    [device: android=samsung]
    - **Changes:** the calling app calls the export of MH.8a-ii at start, beside its existing
      `CroftAndroid.installContext` call; a `CHANGELOG.md` `[Unreleased]` entry, because the
      calling app is what a consumer runs; the E128 paragraph of the call runbook gains a dated
      line saying the sink exists and how to read it.
    - **Call chain:** `android/app/src/main/java/ing/croft/call/MainViewModel.kt` (`:37`, where
      `installContext` is called today) → the generated `installLogSink()` → MH.8a-ii → logcat
      under the tag `make logcat` already filters (`ing.croft.call:V`, `Makefile:52-53`) or the
      sink's own tag, whichever MH.8a-ii fixed.
    - **Wiring test:** a JVM test in `android/app/src/test/` that start-up calls the install
      once, and the device run: on the Samsung, `make logcat` shows a line from a Rust `tracing`
      event of the calling app (the camp's own WARN or DEBUG line), where today it shows none.
    - **Depends on:** MH.8a-ii; Open Question 9 (which builds carry the sink, and at what
      level).
    - **Write-set:** `android/app/src/main/java/ing/croft/call/MainViewModel.kt` + one test file
      under `android/app/src/test/` (one unit); `CHANGELOG.md`;
      `ops/RUNBOOK-two-device-call-test.md`.
    - **Risks:** this is the released app. The sink can put relay addresses and endpoint ids in
      the phone's system log, which is why the level and the builds are the owner's (Open
      Question 9) and this part does not start before the answer. The relay-flap run that
      wanted this line is on the Pixel and stays croft `TODO.md`'s row; this part proves the
      sink on the Samsung and does not run the flap. No release is cut here; the sink ships
      with whichever release follows.
    - **Done when:** (1) a native `tracing` line of the calling app is visible in `make logcat`
      on the Samsung, and the calling app's existing tests stay green; (2) `make gate`, and
      the device run recorded in the runbook as a dated line (what was seen, not a dump).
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
      JSON lines. Its command surface is one file, `bin/croft-peer/src/args.rs` (the shape
      `croft-arc` uses, V22), which is the file the delivery-engine plan's M1.7a adds its
      subcommand to. It depends on `croft-harness` for the scenario value; the harness does not
      depend back. `ci.yml` gains its clippy and fmt steps.
    - **Call chain:** `bin/croft-peer/tests/b0_loopback.rs` → two `croft-peer` processes →
      `croft_peer::run` → `Session` (`ffi/src/session.rs:76`) and `GossipTransport::start`
      (`ports/transport-iroh/src/transport.rs:118`, `RelayMode::Disabled` at `:191`).
    - **Wiring test:** `bin/croft-peer/tests/b0_loopback.rs::
      two_processes_exchange_one_sealed_message`, holding `SwarmLock`.
    - **Depends on:** M1.1d.
    - **Write-set:** `Cargo.toml` + `Cargo.lock` + `bin/croft-peer/Cargo.toml` + the crate's arm
      in `ci.yml` (one unit, as in M1.1a); `bin/croft-peer/src/lib.rs` + `src/main.rs` +
      `src/args.rs` (one unit, the shape `croft-arc` uses); `bin/croft-peer/tests/b0_loopback.rs`.
      `CLAUDE.md` rides the same commit by gate G2, the named exception of Decided by agent 12.
      The T2 section of `HARNESS.md` is M2.2c's.
    - **Risks:** the task text names `Link` + `ChatSession`; those are the uniffi objects
      (`GossipLink`, `ChatSession`), and a Rust binary uses what they wrap (Decided by agent 3).
      Pairing between processes needs the dial card passed by the orchestrator, not typed.
      This is the first half of `croft-peer`'s life: here it is built directly on the session and
      the transport. The delivery-engine plan's M1.3c introduces a Rust-side peer driver (the
      offer loop both the phone and this binary share) and moves `croft-peer` onto it; that plan
      owns that edit and its own open question on it. The state-line contract of M2.2b is what
      must survive the move. The peer is fixed at `RelayMode::Disabled`; a relay-on variant is
      the helpers plan's M5.1e, which edits this binary then. This is the first long holder of
      `SwarmLock` the plan adds (V21): the test states its 60 s budget and fails past it, and
      D10's answer decides whether the T2 tests stay in `cargo test --workspace`.
    - **Done when:** (1) two processes on one host run B0 with no relay contacted; (2) `cargo
      test -p croft-peer --test b0_loopback`, with the measured time the test held the lock
      recorded in the Execution Log, alone and under `make gate`; evidence `Verified (rung A;
      real MLS, real iroh, loopback, one host)`.
    - **Validation:** moderate — run the two processes by hand once and read both logs.
  - **M2.2b — per-peer logs and the JSON-lines contract.**
    - **Changes:** one log file per peer; the state lines' fields fixed and pinned.
    - **Call chain:** `bin/croft-peer/tests/state_lines.rs` → `croft-peer` → `croft_peer::report`.
    - **Wiring test:** `bin/croft-peer/tests/state_lines.rs::
      every_state_change_is_one_parseable_line`.
    - **Depends on:** M2.2a.
    - **Write-set:** `bin/croft-peer/src/report.rs` with its `mod` line in
      `bin/croft-peer/src/lib.rs` (one unit); `bin/croft-peer/tests/state_lines.rs`.
    - **Risks:** the line format is read by the T2 runner and by people; a change is a contract
      change and is pinned for that reason. The delivery-engine plan's M1.7a adds a subcommand to
      this binary (`verify_integrity` and the diagnostics export); the command surface is
      `bin/croft-peer/src/args.rs`, created in M2.2a, and M1.7a's write-set should name it (it
      says "path per M2.2" today: for other plans).
    - **Done when:** (1) a run leaves one log per peer and every line parses; (2) `cargo test -p
      croft-peer --test state_lines`.
    - **Validation:** narrow.
  - **M2.2c — the orchestrator and the T2 runner.** (The first draft's heading said "seven
    peers". Scoped by Pass 2, Decided by agent 10, on the principle of the owner's answer to
    P1-8: seven peers cannot form one group on today's code, because an invite drops the Add
    commit and members already seated never advance (V19); the fix is the delivery-engine
    plan's M1.11, which is gated on this plan's Exit. So the orchestrator takes N from the
    scenario, this part proves it at the group size today's code forms, two, and "seven peers
    in one group at T2" is added by the delivery-engine plan in the task that carries commits.
    It is listed for that plan.)
    - **Changes:** `croft_harness::run_t2` takes the path of the `croft-peer` binary, starts N
      processes from one scenario, hands out dial cards, collects the JSON lines into the same
      `Report` T1 produces, and ends every child it started, on success, on panic and on
      timeout. A scenario asking for a group larger than the code can form is refused by name
      with the reason (D9's fixture), the same honest refusal as an unexecutable event.
      `HARNESS.md` gains the T2 section, the table of owed invariants and fixtures (MH.2), the
      rule for a failure that does not repeat, and what a seed reproduces at each tier.
    - **Call chain:** `bin/croft-peer/tests/t2_b0.rs` → `croft_harness::run_t2(env!(
      "CARGO_BIN_EXE_croft-peer"), …)` → N × `croft-peer`. The test lives in `croft-peer`'s
      package because cargo gives a test the path of its own package's binary only (V22); a
      test in `croft-harness` would find no binary, or a stale one in `target/`, which is a
      false-green shape.
    - **Wiring test:** `bin/croft-peer/tests/t2_b0.rs::
      two_peers_form_one_group_and_both_read_one_message`,
      `::a_group_larger_than_the_code_can_form_is_refused_by_name` and
      `::no_peer_process_outlives_a_run_that_is_killed_midway`.
    - **Depends on:** M2.2b, M1.1c, D9.
    - **Write-set:** `harness/src/t2.rs` with its `mod` line in `harness/src/lib.rs` (one unit);
      `bin/croft-peer/tests/t2_b0.rs`; `HARNESS.md`.
    - **Risks:** every T2 test holds `SwarmLock` inside a 60 s budget (V21); an orphaned peer
      keeps its endpoint live, which is the condition of the stall (V12), so the kill-midway
      test is not optional. The endpoint stall itself is MH.7's.
      "The extra client of the M3 ring" (parent decision 27) needs one persona on several
      clients, which is M3's work, not this part's. T2 is several processes on ONE host; this
      plan provides no "T2 across two networks" (the helpers plan's M5.1 text asks for it), so
      two networks means T3 or a mechanism no task here builds.
    - **Done when:** (1) two peers on one host, started by the orchestrator, exchange a message
      and the report matches T1's shape; a larger group is refused with its reason; a killed
      run leaves no peer process; (2) `cargo test -p croft-peer --test t2_b0`.
    - **Validation:** moderate.
- [ ] **Close-out (always last).**
  - **Changes:** the Outcome Summary and Status of this plan; `HARNESS.md` read end to end
    against what each tier actually ran, its table of owed invariants and fixtures compared
    with what the delivery-engine and helpers plans carry by task id; deferred work filed in
    croft `TODO.md`; E128 checked off in croft `TODO.md:55` and discovery
    `alpha/ROADMAP_TODO.md` only if MH.8c ran, and otherwise left open with the calling-app half
    named; one tooling line in
    `CHANGELOG.md`; the State cell for this plan in the parent's table of the family updated
    (a discovery PR); the worktree `worktrees/test-rig` removed after the last merge;
    Discoveries, each answering "which pass should have caught this?".
  - **Depends on:** every task above.
  - **Write-set:** this plan; `HARNESS.md`; `TODO.md` (the discovery row lands by its own PR).
  - **Done when:** (1) § Exit below holds, read against the Execution Log and not from memory;
    (2) `make gate` green on `main` after the last merge, and the `helpers-off` job green on
    that same push-to-main run.
  - **Validation:** narrow.

**Exit.** Every fault has a must-catch and a must-pass scenario; so does each invariant that
can be checked against the code that exists at that point, which is two of five (no duplicate
delivery, fold determinism), and `HARNESS.md` lists the other three as owed with the task that
adds each (MH.2's table); the helpers-off gate is live and has refused once, on a failing
library scenario; B0 at T1 and T2 with compared end states; the stall diagnosed or bounded; a
`HARNESS.md` in croft saying what each tier can and cannot prove. "Refused" here means the check
went red on a pull request; nothing stops a merge over it today (V20, Open Question 8). Every
T2 result at this Exit is at the group size today's code can form, two members (V19, D9): the
orchestrator, the faults, the split and the tier comparison are all proven at two peers. A
group of seven, the 4|3 split and any scenario that needs more than two members in one group
arrive with the delivery-engine plan's M1.11, in that plan (Decided by agent 10). `Modeled (rung A for the seal,
rung B for the carriage)` at T1 and `Verified (rung A; real MLS, real iroh, loopback, one host)`
at T2, as the tasks state.

This is the exit the delivery-engine plan's M1 gates on (owner, 2026-12-21, walk item P1-8:
"Accept all as recommended"). It needs nothing M1 builds, so the two milestones no longer wait
on each other. The rig is not complete in the first draft's sense at this point: three
invariants, the integrity replay, the helper-dependency refusal and the larger-group scenarios
arrive inside M1, each in the task that builds what it checks, and the family's claim "every
invariant has a must-catch" becomes true at M1's exit, not here.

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
   id to the plan whose first phone run needs it. Pass 2 found nothing that settles it.
8. **PHASE-GATED (before M1.2a merges; one question for the whole family, put once by the main
   session; the release-path plan carries it as its Q3).** croft `main` has no branch
   protection and no rulesets (V20), so every check this plan calls a gate turns red and stops
   nothing. Turn branch protection on for croft `main` with the checks required (`gate`,
   `core-purity`, and `helpers-off` once it exists), or accept that a red check is advisory and
   the only block is the owner's word at merge? *Why it is yours:* it changes how every merge
   to your repository works, and decision 34 calls the helpers-off library a "permanent CI
   gate". This plan is worded for today (red, not blocked) and decides nothing. A Pass 2
   reviewer graded the original wording a BLOCKER; the wording is corrected, the choice is
   open.
9. **PHASE-GATED (before MH.8c).** MH.8c puts a log sink in the released calling app, so that
   iroh's own warnings reach the phone's system log. Those lines can carry relay addresses and
   endpoint ids. Should the sink be in debug builds only, or in release builds too, and at what
   level (warnings only, or more)? *Why it is yours:* it is what the released app writes on
   people's phones.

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

Added by Pass 2, 2026-12-21:

10. This plan's Exit, M2.2c, MH.4 and MH.7 are scoped to the group size today's code can form,
    two members, and the scenarios that need a larger group (seven peers in one group, the 4|3
    split) are added by the delivery-engine plan in the task that carries MLS commits (its
    M1.11) or the task that uses the block (its M1.5c). Because: an invite drops the Add commit,
    so members already seated never advance (V19); the fix is M1.11, which is gated on this
    plan's Exit, so asking for seven here re-creates the cycle the owner closed. This applies
    the principle the owner already decided for the same shape of problem (ledger P1-8, "Accept
    all as recommended": the rig exits with what is checkable today, and each M1 task that
    builds a mechanism adds the scenarios and invariants that need it). The owner may override
    it: the alternative is to move commit carriage ahead of the rig's Exit.
11. The scenario format has no helper actor (a relay, a meer) at this plan's Exit; the helpers
    plan adds the actor type in its own task that first needs one, and the relay-on variant of
    `croft-peer` likewise. Because the same principle applies, and a modelled meer written
    before a meer exists would model a guess. D5 answers whether the block can leave a relay
    reachable.
12. Write-sets are counted by three unit rules, and one exception is named. (i) A crate's
    registration is one unit: the workspace `Cargo.toml`, `Cargo.lock` (generated, tracked),
    the crate's own manifest, and its clippy and fmt arm in `ci.yml`, which that file requires
    in the same commit. (ii) A new module file and its `mod` line in the crate's `lib.rs` are
    one unit. (iii) Two test entry points of one library, or the two places that state one
    fact, are one unit where the task says so. Exception: `README.md` and `CLAUDE.md` status
    lines ride M1.1a's and M2.2a's commits, because croft's gate G2 requires a claim to ship
    with the thing that made it true. Everything else over three was split: M1.1e, MH.3a-ii,
    MH.3b-i and -ii, MH.4a and b, MH.6a and b, MH.8a-i and -ii. Because a strict file count
    would split a crate from its own manifest; the rules are stated so Pass 3 can reject them.
13. The session whose merge turns a push-to-main run red fixes or reverts before anything else,
    and no session of the family asks to merge over a red `main`. Because nothing technical
    stops it today (V20) and a rule nobody owns is not a rule.
14. Every must-catch asserts the id of the assertion or invariant that failed and that the
    others passed. Because a fixture that fails at set-up otherwise keeps counting as a catch
    after the checker has stopped catching.
15. Each T2 test holds `SwarmLock` for at most 60 s and fails itself past that, a third of the
    180 s after which the lock is stolen (V21). Because a stolen lock re-creates the stall as
    an intermittent red. `testing.rs`' limits are not changed by this plan.
16. No automatic retry in the rig; a failure that does not repeat is filed with its seed and
    logs; a test is set aside only by naming a task id. Library scenarios carry fixed seeds and
    the scheduled sweep draws fresh ones and prints them. Because a retry hides exactly the
    failures T2 exists to find.
17. T2 tests live in `bin/croft-peer/tests/` and `run_t2` takes the binary's path. Because cargo
    gives a test the path of its own package's binary only (V22), and `croft-peer` depends on
    `croft-harness`, not the reverse.
18. The seam trait lives in `ports/transport-iroh` unless MH.3a's ADR finds a reason against,
    and the fault layer lives in `croft-harness` and is built inside the peer process from the
    scenario's schedule. Because the peer calls the transport directly, so a seam in
    `GossipLink` alone is not on its path.
19. The log sink's install function takes its writer and lives in a module compiled on every
    target; the Android writer and the uniffi export are a second part. Because a test on the
    host cannot reach code in the Android-only module.
20. MH.8c has the calling app install the sink, and the close-out checks E128 off only after
    it. Because E128 is the calling app's gap and the parent's item 4 says the sink is built
    once for both. Its device run is on the Samsung; the Pixel flap run is not this plan's.
21. `refused` is a fourth scenario state, and the library fails on a refused or missing
    scenario. Because a library of refused scenarios would otherwise be green on an empty set.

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

### Pass 2: Independent review — 2026-12-21
Reviewers: general-purpose, model fable passed explicitly, one per lens. Raw totals: A [1/9/5],
B [0/9/8], C [1/8/6]. Reports: `worktrees/drystone-apply/grounding/pass2/test-rig-A.md`, `-B.md`,
`-C.md`. The vetting was done by a fresh agent under the main session's brief (not the session
that wrote the plan, and not one of the reviewers); the main session spot-checks the result
before committing. Every finding below was re-read against the files or re-run as a read-only
command before it entered the plan; nothing was built or run. Base: croft `origin/main`
`a5a154f`, worktree HEAD `5f4a25a`; discovery `origin/main` `1c3be6b`; croft PR 39 open.

**Found (merged):**
- Seven peers cannot form one group on today's code (C1, BLOCKER). Re-checked:
  `ffi/src/session.rs:972` returns the Welcome only; `commit_wire` (`keylayer-openmls/src/
  lib.rs:532`) has no reader; `grep 'commit_wire\|stage_commit' ffi/src ports/transport-iroh/src
  bin` → 0 hits; three frame kinds (`frame.rs:41-53`); the delivery-engine plan's M1.11 says the
  same and gates on this plan's Exit (its line 362). Read from code, not run: V19, with D9 to
  run it.
- "Cannot merge" is not true on this repository (A1 BLOCKER, B3). Re-run: `gh api
  repos/CroftCommunity/croft/branches/main/protection` → 404 "Branch not protected";
  `…/rulesets` → `[]`; `…/rules/branches/main` → `[]`. V20.
- D3 and MH.1 described a stale seal that is not stale (C2): the member left behind is still at
  the seal's epoch. Follows from V19; D3 reworded to three sessions and two directions.
- D3 and the delivery-engine plan's M1.10 are two probes at two layers, not one (B5). Re-read:
  M1.10 tests `OpenMlsKeyLayer::seal`/`open` in `ports/keylayer-openmls/tests/`.
- A T2 test in `croft-harness` cannot find the `croft-peer` binary (C3, B9f). Re-checked: the
  one `CARGO_BIN_EXE` use is `bin/croft-arc/tests/live_arc.rs:74`, its own package. V22.
- The seam was not on the peer's path (C4). Re-read: `ffi/src/link.rs:81` holds a concrete
  `GossipTransport`; Decided by agent 3 has the peer call the transport directly.
- MH.8a's off-device test would pass with no sink (C5, B9d). Re-read: `ffi/src/lib.rs:18-19`
  gates `android`; `ffi/tests/tracing_pins.rs:79` `every_refusal_warns` exists. V23.
- The close-out checked off E128 without E128's subject (B2). Re-read: discovery
  `alpha/ROADMAP_TODO.md:259`, croft `TODO.md:53-58`, parent item 4, V14. V24.
- Write-sets under-counted (C6; risk target 1). Re-checked: `Cargo.lock` is tracked; a new
  `harness/src/<x>.rs` needs a `mod` line; `ci.yml:88-89` requires the arm with the crate.
- `SwarmLock` is stolen at 180 s and abandoned by a waiter at 240 s (A2). Re-read:
  `testing.rs:44, 52, 88-90, 100-111`; 29 call sites in seven test files. V21.
- No rule for a failure that does not repeat (A3); the seed promise was proven at T1 and stated
  for all tiers (A4); a refused scenario had no report state, so a library could grade an empty
  set (A5); a must-catch was not required to fail for its own reason, and MH.1 named an
  invariant that does not exist when it runs (A6). Each re-read against the plan text.
- Abort midway left state nobody owned: firewall rules (MH.4), child processes (M2.2c), and
  runs not said to use fresh stores (M1.1a; `session.rs:127-151`) (A7).
- A red CI run could not be read (A8: `grep upload-artifact .github/workflows` → 0 hits); the
  sweep's failure route was never watched and no workflow has `issues: write` (A9); red on
  `main` had no owner (A10); the new job and workflow lacked the CI-PATTERN items (B9b: rules
  5, 8, 9 read) and the separate job did not say what it adds (B9c: rule 6).
- A `Clock` trait against a recorded workspace decision (B4). Re-read:
  `CroftC/.claude/DECISIONS.md:190-193`, `CISS/src/clock.rs:10`. The Pass 1 reverse search
  named `ciss-resolve/src/cache.rs` and missed this file. And the lint disallows the types
  `SystemTime` and `Instant` (C9; `core/social-tree-core/clippy.toml`). V25.
- The `croft-peer` command file was named by neither plan (B6). Re-read both sides.
- The helper-dependency fixture (B1) and the integrity replay (B7) are handed to
  delivery-engine tasks that do not carry them. Re-read: `grep -i helper` over that plan finds
  no M1 task with the fixture; M1.3c, M1.7a and M1.7b (its lines 637-653, 866-882) do not
  mention the checker or the fixture.
- Helpers-plan needs with no receiver here: a modelled holder for a meer at T1, and "direct
  path blocked, relay reachable" at T2 (B8). Re-read: helpers plan lines 190-194, 273-277,
  351-357.
- M1.1a's call chain omitted calls B0 needs (C7). Re-read: `ffi/tests/sealed_timeline_pins.rs:
  44-72`.
- V17's evidence was wrong as stated (C8): the grep hits 25 files, not two. Re-run; the claim
  itself held. V16: twelve entries in `forage/scenarios`, not ten (C9). Re-counted.
- D6 reopened a choice croft already records, "no new crate" (B9e, C9). Re-read: `TODO.md:55-56`,
  `ops/RUNBOOK-two-device-call-test.md:1195-1197`.
- The parent still says the wake numbers feed "M1.2b" (B9a). Re-read: parent lines 186 and 754.
  Not this file's to fix.

**Dropped:**
- No finding was refuted. Three proposed fixes were not taken, and one sub-claim was not
  carried as fact.
- C1's fix, "seven processes on one topic exchanging unsealed frames": there is no unsealed
  frame kind (`frame.rs:41-53`), so it would add a wire format to a plan that owns none. The
  scope went to two peers instead (Decided by agent 10).
- A1's first fix, "MH.6 adds a ruleset": protecting `main` is the owner's (Open Question 8).
- B7's fix, "assign the replay to M1.7b": which delivery-engine task carries it is that plan's
  to say; reported, not assigned here.
- B7 cited the delivery-engine plan's lines 1629-1631 as listing the replay "unsettled"; those
  lines were not opened in this vetting, so that sub-claim is not repeated in the plan.

**Changed:**
- Header (status, the Gates line), Approach (one clause), § Verified Assumptions (V16, V17
  corrected; V19 to V25 added), § Documentation Impact, § Delivery shape (what a red check
  does today, red on `main`, time under the swarm lock, a failure that does not repeat, device
  runs, rollback, write-set counting), the Concurrency line and the execution order.
- Phase 0: D3 reworded with a disposition per outcome; D5 and D6 widened; D9 (largest group),
  D10 (time under the lock), D11 (`SimClock`) added.
- M1.1a (call chain, fresh stores, must-catch by id, write-set); M1.1e added (`HARNESS.md`);
  M1.1b, M1.1d, M1.2b write-sets; M1.1c (the refused state, assertion ids, the seed promise per
  tier; it now depends on M1.1b); M1.2a (`SimClock`, the return type, done-when reworded to
  "turns the check red").
- MH.1 (three sessions, the assertion named); MH.2 (must-catch by id, the owed table now seven
  rows and placed in M2.2c).
- MH.3a done-when narrowed; MH.3a-ii added (the peer through the seam); MH.3b split into
  MH.3b-i (the layer, in-process) and MH.3b-ii (at T2).
- MH.4 scoped to two peers and split into MH.4a (the block, with its clean-up) and MH.4b.
- MH.5 and every T2 test moved to `bin/croft-peer/tests/`, commands `-p croft-peer`.
- MH.6 reworded (red, not blocked) and split into MH.6a (library and check) and MH.6b (sweep,
  with the failure route watched).
- MH.7 (endpoints, not a group of seven; write-set).
- MH.8a split into MH.8a-i and MH.8a-ii; MH.8c added (the calling app); the close-out's E128
  line.
- M2.2a (`args.rs`, write-set, the lock budget); M2.2b; M2.2c rescoped from seven peers to two
  with a pinned refusal of a larger group and a kill-midway test.
- § Exit (group size; "refused" means red). Open Questions 8 and 9 added. Decided by agent 10
  to 21 added. Next pass rewritten for Pass 3.
- No task id was removed or renumbered. Parts added: M1.1e, MH.3a-ii, MH.3b-i, MH.3b-ii, MH.4a,
  MH.4b, MH.6a, MH.6b, MH.8a-i, MH.8a-ii, MH.8c.

**For other plans and tooling (not edited here):**
- delivery-engine: M1.11 (or the part of it that makes commits cross the link) gains "seven
  peers in one group at T2" with its test in `bin/croft-peer/tests/`, and M1.5c the 4|3 split,
  each depending on M1.11; a named M1 part carries the helper-dependency fixture and its
  must-catch (MH.6 cites M1.3c, which does not carry it); M1.7a or M1.7b says it joins the
  rig's checker with the integrity replay; M1.7a's write-set names `bin/croft-peer/src/args.rs`;
  M1.10's "one test file and one table serve both plans" becomes two probes at two layers;
  M1.3c's driver keeps the transport seam on the peer's path; its T2 test commands become
  `-p croft-peer`.
- helpers: line 106 "a further required job" is not true without branch protection; M5.1e and
  M5.2d receive Decided by agent 11 (the helper actor and the relay-on peer are added there)
  and D5's answer on a selective block.
- parent: lines 186 and 754 say the wake numbers feed "M1.2b"; this plan and the
  real-constraints plan say M1.2c. The family row for this plan gains the new parts.
- release-path: its Q3 (ADVISORY there) is the same question as Open Question 8 here; the main
  session puts it once and sets one tag.
- workspace: a `DECISIONS.md` or `SHARED-CODE.md` row for the new clock port, if D11 says one
  is needed, is a meta-repo PR.

**Confirmed:**
- The MH and M1 cycle is closed for the invariants, and with Decided by agent 10 for group size
  too: the Exit needs nothing the delivery-engine plan builds.
- The invariant hand-over ids match both ways (M1.3e-i, M1.15d, M1.4b, M1.13d; `lapsed` at
  M1.3d), reviewers A, B and C independently; the checker lines were re-read at
  delivery-engine 587-592, 662-677, 761-769.
- V1 to V15 as cited (reviewer C opened every line); `Makefile:73-77`; four CI jobs;
  `security.yml` holds the only schedule; `docs/adr` holds 0001 to 0004; `SwarmLock` is public.
- M1.2a's refusal would be real: `call-core` shows a per-crate `clippy.toml` under `-D warnings`
  denying a clock read.
- The endpoint bind takes no fixed port today (`transport.rs:190-193`), as D5 expects.
- Rollback by reverting a merge commit holds for M1.2a and MH.3a.
- Not re-checked by any reviewer and still carried as a risk: V18's parent rows beyond those
  reviewer B read (6, 26, 27, 28, 34, 36, 61), and the sweep figures of 2026-11-29.

## Execution Log

(empty; nothing has started)

## Next pass

Paste: `/phase-plan pass3 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-test-rig.md`

- **Plan:** the path above (croft `plans/2026-12-21-plan-test-rig.md`).
- **Base:** croft `origin/main` `a5a154f` (discovery `origin/main` `1c3be6b`); re-check with
  `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft rev-parse origin/main`.
- **Branch / worktree:** `claude/drystone-apply` in
  `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft` (plans only; croft PR 39
  carries it, discovery PR 89 the discovery side). The build
  worktree `worktrees/test-rig/croft` does not exist yet.
- **Pass file:** `/Users/cpettet/git/chasemp/coding-agents/skills/phase-plan/pass3.md`.
- **Commit OK:** none standing. The main session commits plan edits; nothing merges without the
  owner's word.
- **Locked decisions:** parent decisions 23, 26, 27, 31, 34, 36 and decision 6 item 4; the task
  ids; three tiers on one scenario format; the helpers-off library on every pull request; the
  owner's answers P1-1 ("12": nothing of this plan before ACCEPTED) and P1-8 ("Accept all as
  recommended": MH exits with the invariants checkable today, the rest arrive in M1).
  Not locked, the owner's to override: Decided by agent 1 to 21, and 10 first (the Exit is
  scoped to groups of two).
- **Open items:** Open Questions 1 and 3 to 9 (not walked; 0 and 2 are ANSWERED). 8 is one
  question for the family (branch protection on croft `main`), put by the main session; 9 is
  new (which builds of the calling app carry the log sink). D1 to D11 unrun. The items under
  "For other plans and tooling" in the Pass 2 entry are not yet applied to those plans.
- **Risk targets for the quality gates to attack first:**
  1. Decided by agent 12, the write-set unit rules and the G2 exception. Are M1.1a and M2.2a
     honest at three units plus the status lines, or do they split again?
  2. V19 is read from code, not run. If D9 finds that three can form a group, M2.2c, MH.4b and
     § Exit change; if it finds what V19 says, is two peers enough for the rig to be worth
     gating M1 on? Does every T2 Done-when now say two and never seven?
  3. Every "gate" and "refused" in the file: does any line still say or imply that a red check
     stops a merge (V20, Open Question 8)?
  4. The hand-overs nobody has collected yet: the helper-dependency fixture, the integrity
     replay, seven-in-one-group and the 4|3 split. Each is owed by a delivery-engine task that
     does not carry it today. Is the `HARNESS.md` table plus the close-out read enough?
  5. MH.4a's verification command is not written, because it depends on Open Question 1; its
     clean-up after a killed run is the part that can do harm on the owner's laptop.
  6. The 60 s lock budget (Decided by agent 15) against eight fault tests, the partition tests
     and the library in one `cargo test --workspace` (D10). Wiring tests that could pass
     without the piece: MH.8a-i's three pins share one process-global subscriber.
  7. MH.8c edits the released calling app and waits on Open Question 9; MH.8b waits on the
     social-app plan's rebuild (Open Question 6). Is the close-out honest if either never runs?
  8. M1.2a adds ports whose only caller in this plan is the harness, and M1.2c may never run
     before the close-out.
  9. No task builds a T3 runner (Open Question 7, D8).
- **Deliverable and done-when for Pass 3:** the quality gates of `pass3.md` run on this file by
  a fresh agent, findings re-checked by the main session and folded in, logged under the
  skill's Pass 3 heading, and the plan's readiness stated.
