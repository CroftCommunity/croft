# The test rig — a first-class harness for messaging with no centre

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. Pass 1 and its gap-analysis step done 2026-12-21,
the owner's walk answers (P1-1, P1-8) applied the same day. Pass 2 done 2026-12-21. Pass 3 done 2026-12-21, cross-plan reconcile 2026-12-22; next is execution, which waits on the parent ACCEPTED. This is one plan of a
family of twelve (the parent, nine children, the people plan and the persona-identity plan); it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestone MH; every later milestone runs on it. Owns task ids MH.1–MH.8 and, with their first-draft ids kept, M1.1, M1.2 and M2.2 (the parent's milestone numbers M1 and M2 are otherwise the delivery-engine plan's).
**Waits on:** the parent plan ACCEPTED (M0.6). The owner, 2026-12-21, on what may start before that (walk item P1-1, option 12, "looking may start, building waits"): "12". For this plan that means every task and every throwaway spike waits on ACCEPTED; the only work of the family that may start earlier is the real-constraints plan's witnessed run and its reading tasks. Takes the wake model's numbers from the real-constraints plan when they exist; does not wait for them.
**Gates:** the delivery-engine plan's M1 gates on this plan's Exit as § Exit now defines it (walk item P1-8): the rig exits with the invariants checkable today and at the group size today's code can form (two members; V19), and the rest arrive with the code they check. "Gate" in this plan means a CI check that goes red. Since 2026-12-22 `gate`, `core-purity` and `ports-and-ffi` are required checks on croft `main`: a red run blocks the merge (the repository's admin can override) (Open Question 8, answered; V33). Every other check, `helpers-off` included, turns red and blocks nothing (Open Question 10).
**Standing principle (first line of every milestone):** all with local authority, REQUIRING no
central authority or processing, BUT able to leverage it when desired.
**Evidence:** every Success and Exit states `tag (fidelity rung, stand-ins)` (plan decision
23). The tag is one of the spec's A.9 status flags (P2:23-33 lists them); the rung is not an
A.9 term, it comes from the methodology note the parent's evidence terms cite, a separate
scale. A result that ran at loopback is `Modeled` (P2:824, P2:1301). The one exception follows
the spec's own usage at P2:1920: where real cryptography runs over a real connection with
nothing stood in, the tag may read "`Verified` at loopback grade", and it then names what is
still owed, the relay and real-NAT path (X1, P2:1678). A result the harness shaped (an
injected fault, a block, a stand-in client) is never that exception. **Paths:** paths are relative to this repository (croft) unless they start `alpha/` or `beta/`, which are in discovery; `§` and `P2:` cite the Drystone spec in discovery `beta/drystone-spec/`.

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
on every pull request (what a red check stops is in § Delivery shape; whether this one becomes
required is Open Question 10).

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
Pass 3, 2026-12-21: V26 to V32 added by reading, at worktree HEAD `c0c34c9` (plans only ahead of
`origin/main` `a5a154f`; `git diff --stat origin/main HEAD` shows nine files, all under `plans/`).
Nothing was built or run.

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
| V19 | An invite hands back the Welcome only; the Add commit it produced is dropped, and nothing in the session, the frame or the headless binaries carries or applies an ordinary commit. So a member already in the group does not advance when a third is invited, and by this reading the largest group in which every member can open every seal is two. Read from code, not run: D9 runs it. | `ffi/src/session.rs:972` (`Ok(artifacts.welcome)`); `ports/keylayer-openmls/src/lib.rs:532` (`commit_wire` built, no reader); `grep -rn 'commit_wire\|stage_commit' ffi/src ports/transport-iroh/src bin` → 0 hits; `ArtifactKind` is `Welcome`, `Sealed`, `Record` (`ports/transport-iroh/src/frame.rs:41-53`); `stage_commit` refuses a commit with no external-PSK proposal (`ports/keylayer-openmls/src/lib.rs:435, 476-478`). The delivery-engine plan says the same and owns the fix (its M1.11; the Add commit is kept and handed on at its M1.11e-i). |
| V20 | croft `main` has no branch protection and the repository has no rulesets. A red check on a pull request does not stop `gh pr merge`. | 2026-12-21: `gh api repos/CroftCommunity/croft/branches/main/protection` → 404 "Branch not protected"; `gh api repos/CroftCommunity/croft/rulesets` → `[]`; `gh api repos/CroftCommunity/croft/rules/branches/main` → `[]`. The release-path plan's V3 records the same. True on 2026-12-21; superseded on 2026-12-22 by V33. |
| V21 | `SwarmLock` is stolen from a holder after 180 s and a waiter runs unlocked after 240 s. 29 call sites in seven test files take it today. | `ports/transport-iroh/src/testing.rs:44` (`STALE_AFTER`), `:52` (`WAIT_LIMIT`), `:88-90`, `:100-111`; `grep -rn 'SwarmLock::' --include=*.rs` → 29 lines in seven test files. |
| V22 | A package's integration tests get `CARGO_BIN_EXE_<name>` for that package's own binaries only; the one use in the repository is `croft-arc`'s own test. `croft-arc` keeps its command surface in `src/args.rs`. | `grep -rn CARGO_BIN_EXE --include=*.rs` → `bin/croft-arc/tests/live_arc.rs:74` only; `ls bin/croft-arc/src` → `arc.rs args.rs lib.rs main.rs`. |
| V23 | `ffi/src/android.rs` is compiled for Android only. `ffi/tests/tracing_pins.rs` already exists and its `every_refusal_warns` already shows a refusal reaching a capturing subscriber. croft's own records choose the sink: a `tracing-subscriber` writer into `__android_log_write`, no new crate. | `ffi/src/lib.rs:18-19` (`#[cfg(target_os = "android")] pub mod android`); `ffi/tests/tracing_pins.rs:55, 79`; `TODO.md:55-56`; `ops/RUNBOOK-two-device-call-test.md:1195-1197`. |
| V24 | E128's subject is the calling app: its native layer logs nothing on Android, and its dated need is iroh's WARN line for the relay flap. The calling app calls the JNI hook from `MainViewModel`. | discovery `alpha/ROADMAP_TODO.md:259`; `TODO.md:53-58`; parent "maintainability deliverables" item 4 ("once, for this plan and the relay-flap work"); `android/app/src/main/java/ing/croft/call/MainViewModel.kt:37`. |
| V25 | The workspace has a simulated clock to read before adding a `Clock` trait: CISS `src/clock.rs`, `SimClock` (no wall-clock reads, day granularity). croft's clock lint disallows the types `SystemTime` and `Instant` as well as their `now` methods. `Cargo.lock` is tracked. B0 on today's session needs more calls than open, create, invite, accept, send, receive. | `CroftC/.claude/DECISIONS.md:190-193`; `CISS/src/clock.rs:10`; `core/social-tree-core/clippy.toml`; `git ls-files Cargo.lock`; `ffi/tests/sealed_timeline_pins.rs:44-72` (`mls_key_package`, `group_record` + `transport_iroh::record::encode_inline` + `accept_record`, `dispatch(SelectGroup)` and `dispatch(TypeChar)` before `send_sealed`). |

| V26 | (Pass 3, D1 by reading.) Of M1.1's thirteen events, session calls perform three (`send`, `kill`, `restart`), the runner alone performs five, and five have no executor. `send`: `dispatch(TypeChar)` then `send_sealed`. `go-absent`, `return`, `flap`, `partition`, `heal`: no session call is needed at T1, the runner withholds or resumes carriage; nothing is queued today, so what was sent meanwhile is lost, and that is recorded, not asserted. `kill`, `restart`: drop the `Session` and `Session::open` the same path again. No executor: `address change` (T1 has no addresses; the endpoint binds no fixed port), `clock skew` (no session code reads a clock, V6, so skew can change nothing today), `mixed app versions` (needs two builds), `expel`, `leave` (the session has no such call; the departure arc is not built). | `ffi/src/session.rs` public functions at `:127, 215, 263, 307, 515, 521, 529, 541, 566, 595, 705, 785, 823, 865, 898, 980` (no remove, expel or leave among them); `core/chat-core/src/model.rs:127-144` (`Intent` has eight variants, none a departure); `ports/transport-iroh/src/transport.rs:189-193` (`bind()` with no address). Owners of the missing executors, by Decided by agent 2: the delivery-engine plan (address change at its M2.1, mixed versions at its M1.8, departure with its `departure-vs-ban` scenario, M1.5e, and clock skew with the task whose queue first reads time). None is built by this plan. |
| V27 | (Pass 3.) `receive_sealed` returns `Ok(false)` for a duplicate as well as for a fold refusal: its doc comment says a duplicate "is the normal consequence of gossip". So the session already declines a second copy of the same assertion, and `Ok(false)` alone does not say which of the two happened. Read, not run. | `ffi/src/session.rs:812-857`. Used by D3 (each seal is offered once per receiver, so a duplicate cannot be mistaken for a stale seal) and by MH.2 (invariant 1's must-pass is the real session offered the same bytes twice; its must-catch needs a stand-in client). |
| V28 | (Pass 3, D4 by reading.) iroh-gossip's simulator is `iroh_gossip::proto::sim`, compiled under the `test-utils` feature. It drives the protocol state machine (`proto::State`) for many peers in one process with a seeded `ChaCha12Rng`, a latency table and simulated time; it never opens an iroh endpoint, so nothing of `GossipTransport` or our frame code is on its path. `test-utils` adds `rand/chacha` and `humantime-serde`; the `simulator` feature adds `tracing-subscriber`, `toml`, `clap`, `serde_json`, `rayon` and `comfy-table`, and is needed only for its `sim` binary. | registry source `iroh-gossip-0.101.0/src/proto.rs:59-60`, `src/proto/sim.rs:1-20`, `tests/sim.rs:10-58`, `Cargo.toml:60-72, 83-85, 97-100`. Conclusion: prior art for the shape (seed from the environment, a latency config, rounds, a printed report) and not a T1 carriage for this plan; T1's carriage stays a function and no feature is turned on. |
| V29 | (Pass 3, D11 by reading.) CISS's `SimClock` is a concrete struct, not a trait: a `u64` day counter with `now()` and `advance_days(n)`, no wall-clock read, in another repository that croft does not depend on. | `CISS/src/clock.rs:8-31`; `CroftC/.claude/DECISIONS.md:190-193`; `discovery/AGENTS.md:219-221`. Answer for M1.2a's ADR: same shape (an integer that advances only when told), diverging on purpose in two ways, the unit (a wake window is minutes inside a day, so days are too coarse) and the form (croft's cores take a port as a parameter, so it is a trait beside `LamportSource`). Nothing is copied, so no `SHARED-CODE.md` row; one pointer line under `DECISIONS.md` § Deterministic time is owed, by a meta-repo PR in M1.2a. |
| V30 | (Pass 3, D10 by reading.) `SwarmLock` has one public function, `acquire`; whether the lock was really held is a private field, so a test cannot tell that it ran unlocked. A waiter runs unlocked after 240 s of waiting. This plan adds about twenty lock-holding tests (two in `b0_loopback`, one in `state_lines`, three or four in `t2_b0`, eight in `faults`, three in `partition`, two in `tiers_agree`, one or two in `library_t2`). The tests of one test binary run as threads and all wait at once, so the last of eight waits for the other seven. | `ports/transport-iroh/src/testing.rs:44, 52, 59-66, 73, 84-86`; the test names in the tasks below. Consequence: the 60 s budget per test is not the binding number; seven holders at 60 s is 420 s, past the 240 s wait. The binding numbers are in Decided by agent 22. Against the `gate` job's 30 minutes (`ci.yml:22`) the estimate is small: about twenty tests at an expected 5 to 15 s each. An estimate, replaced by the measurement in M2.2a's Done-when. |
| V31 | (Pass 3, D6 in part.) Moving `tracing-subscriber` from a dev-dependency to a dependency of `croft-ffi` adds no package to `Cargo.lock`: 0.3.23 is already locked with its own dependencies. What the move adds to the Android library's size, and the NDK declaration of `__android_log_write`, were not read (no NDK header was found under `~/Library/Android/sdk/ndk` in this pass). | `Cargo.lock:4977-4989`; `ffi/Cargo.toml:57, 67-69`. D6 keeps the two unread halves. |
| V32 | (Pass 3.) `cargo-mutants` is installed on this laptop; the repository names no mutation step in `Makefile`, `ci.yml` or `CLAUDE.md`. `make gate` runs no clippy and no fmt; those run only in the CI jobs `core-purity` and `ports-and-ffi`. The social app's existing log tag is `croft.social`. | `ls ~/.cargo/bin` → `cargo-mutants`; `grep -rn mutants Makefile .github CLAUDE.md` → 0 hits; `Makefile:73-77`; `ci.yml:49-66, 84-119`; `ops/RUNBOOK-s2-two-device-sealed-chat.md:144`. |
| V33 | (Cross-plan reconcile, 2026-12-22.) croft `main` has branch protection with three required status checks, `gate`, `core-purity` and `ports-and-ffi`; admins are not enforced, so the repository's admin can merge over a red run; there are still no rulesets. `shell-apple`, `security / deps` and `security / secrets` are not required, and `helpers-off` does not exist yet. | 2026-12-22, read-only: `gh api repos/CroftCommunity/croft/branches/main/protection` → `required_status_checks.contexts` = `["gate","core-purity","ports-and-ffi"]`, `strict: false`, `enforce_admins.enabled: false`; `gh api repos/CroftCommunity/croft/rulesets` → `[]`. The owner's answer is Open Question 8. |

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
  T1 section (M1.1e also adds the link to it from `README.md` and `CLAUDE.md`), extended by the task that adds each tier or fault (M1.1b, M2.2c, MH.3b-ii, MH.4b,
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
  none). The rig itself is not consumer-facing; one line under a tooling heading at close-out,
  named in the close-out's write-set.
- `Makefile` — the `logcat` target gains the social app's tag (MH.8a-ii).
- An ADR for the `Clock` and `Rng` ports (new, under `docs/adr/`, next free number at write
  time) — the parent's Documentation impact names it and gave it no carrier; M1.2a carries it.
  It reads CISS's `SimClock` first and records whether the new port matches it or diverges on
  purpose (V25; `CroftC/.claude/DECISIONS.md:190-193`). If the workspace's `DECISIONS.md` or
  `SHARED-CODE.md` needs a row for the new trait, that is a meta-repo PR of its own, named in
  M1.2a's Done-when; this plan's write-sets do not reach outside croft.
- `ops/RUNBOOK-s2-two-device-sealed-chat.md` — its logcat step (`adb logcat -s croft.social`,
  `:144`) keeps its tag, because the social app passes `croft.social` to the sink (Decided by
  agent 24); MH.8b adds the dated line that native `tracing` lines now arrive under it.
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
  on `origin/main`, pushed and opened without asking, and merged with a merge commit once its checks
  are green (parent decision 65, owner 2026-12-22).
- **Gates.** croft's declared gate is `make gate`, run under the pinned toolchain
  (`PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"`, resolved with
  `rustup which cargo`, never bare `cargo`). `make gate` runs no clippy and no fmt (V32), so
  before a PR is pushed the part also runs the clippy and fmt lines of every crate it touched,
  written exactly as `ci.yml` writes them, with `rustup which cargo-clippy` resolved first. An
  autofix (`clippy --fix`) is never committed unread. CI: `gate`, `core-purity`, `ports-and-ffi`,
  `shell-apple`, `security / deps`, `security / secrets`. A new dependency is checked against
  `CroftC/.claude/SUPPLY-CHAIN.md` and the osv gate before the PR opens.
- **What a red check does.** Since 2026-12-22 croft `main` has branch protection (V33; the
  owner's answer is Open Question 8). `gate`, `core-purity` and `ports-and-ffi` are each a
  required check: a red run blocks the merge (the repository's admin can override). Every
  other check named in this plan turns red on the pull request and blocks nothing:
  `shell-apple`, `security / deps`, `security / secrets`, and the `helpers-off` job MH.6a
  adds, which is not on the required list (Open Question 10). For those the only block is
  that the checks are read before the merge. No line of this plan says "cannot merge" of a
  check outside the three.
- **Red on `main`.** Decided by agent 13: the session whose merge turned a push-to-main run red
  fixes or reverts before it does anything else, says so in its PR, and no session of this
  family asks to merge over a red `main`.
- **Enforcement proofs.** Four kinds of task add something that refuses (the clock lint in
  M1.2a, the helpers-off check in MH.6a, each fault's must-catch in MH.3b, each invariant's
  must-catch in MH.2). Each is watched refusing through the layer that runs it: a pushed branch
  or PR for the two CI checks, `cargo test` for the scenarios. A must-catch asserts WHICH
  assertion failed, by id, and that every other one passed, so a fixture that breaks at setup
  is not counted as a catch (Decided by agent 14). The comparison is of sets, not counts: the
  set of failed ids equals the one expected id, and the set of passed ids equals every other
  declared id, set-up included (set-up is a reported step with an id of its own, M1.1c). A
  must-catch therefore fails in three cases, and each is the harness being broken: nothing
  failed, the wrong thing failed, or set-up failed. Every must-catch reaches its checker
  through the runner (`run_t1` or `run_t2`); none calls a checker on hand-built data.
  A throwaway branch or PR made to watch a check go red is closed unmerged and its branch
  deleted, and the Execution Log keeps both run URLs and the line of the job log that failed:
  the red must be for the reason the fixture plants, not for a formatting or compile error
  beside it.
- **Time under the swarm lock.** Every test that forms a real swarm holds `SwarmLock`, which is
  stolen after 180 s and abandoned by a waiter after 240 s (V21). Decided by agent 15: each T2
  test of this plan states a budget of at most 60 s holding the lock and fails itself past it;
  D10's reading (V30) found the binding limit is the 240 s a waiter waits, not the 60 s a
  holder holds; Decided by agent 22 adds a 180 s total per test binary and the rule for
  moving the T2 tests to a serial job, measured in M2.2a's Done-when.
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
  Each is reverted by reverting its merge commit (a new PR, never a rewrite of `main`); no stored data and no release is involved,
  and no task of this plan cuts a release. Two tasks leave state outside the repository if a
  run is killed midway, and each owns its clean-up: MH.4a (firewall or namespace rules on the
  host) and M2.2c (child `croft-peer` processes with live endpoints).
- **Write-set counting.** Decided by agent 12 (see that entry for the three unit rules and the
  one named exception). Pass 3 is asked to attack it.

## Concurrency Map

All phases sequential: the build runs in one worktree on one branch (`claude/test-rig`), most
tasks edit the one `harness/` crate, the `bin/croft-peer` crate or `ci.yml`, M2.2 and MH.3 both
move the transport's public surface, and `Cargo.lock` is written by M1.1a, M1.1c, M2.2a and
MH.8a-i. Pass 3 corrected the reason (the earlier line said every task from M1.1b on edits
those three, which is not true of MH.8 or MH.3a). A candidate the plan does not take: MH.8a-i
to MH.8c write only `ffi/`, `android/`, `Makefile` and two runbooks, and would be disjoint
from the harness tasks but for `Cargo.lock`; flagged for the owner, not declared.

## Phases

The milestone below is the plan's phase list. A task is a phase in the skill's sense; a task
whose honest write-set was larger than three files is split into lettered parts under the same
id, the original text kept above them. Execution order: Phase 0, M1.1a, M1.1e, M1.1b–d,
M1.2a–b, MH.1, MH.2, M2.2a–c, MH.3a, MH.3a-ii, MH.3b-i, MH.3b-ii, MH.5, MH.4a–b, MH.7,
MH.6a–b, MH.8a-i, MH.8a-ii, MH.8b, MH.8c, close-out; M1.2c whenever MR.1 and MR.3 have
reported (it gates nothing here). This sentence is the one statement of the order; a
"Depends on" field below names what a part needs and never re-orders it. A part whose owner
question is unanswered when its turn comes (MH.4a on Open Question 1, MH.6a on 5, MH.8b on 6,
MH.8c on 9) is stepped over, recorded as waiting in the Execution Log, and the order
continues; the close-out then states which parts did not run (see the close-out).

**The steps of every part (Pass 3; the fields under each part name the particulars).**
1. Write the part's named tests first, and nothing else.
2. Run them and watch each fail. For a new crate or module the first failure is a compile
   error; that does not count. The test is brought to the point where it compiles against the
   smallest signature and fails on its own assertion, and that failure, with its message, goes
   in the Execution Log. A test that passes before the code exists is a defect in the test
   and is fixed before anything else.
3. Write the code that makes them pass. No placeholder bodies.
4. Run the part's own command (its Done-when tier 2), then `make gate`, then the clippy and
   fmt lines of § Delivery shape. All three are named, with their exit codes, in the Execution
   Log. A part whose own command is green and whose `make gate` is red is not done: every part
   leaves `make gate` green.
5. Commit, then the mutation step if the part is in the list below, then push and open the PR.

**Mutation step.** Six parts hold branching logic and end with one: M1.1b (the executor and
its refusal), M1.1c (the report states), M1.2b (the wake clock's window edges), MH.2 (the
checker and its registry), MH.3b-i (the fault layer) and MH.5 (the comparison). After the
part's commit, from a detached scratch worktree of that commit and with no target-directory
override (a shared target directory makes parallel workers run each other's stale binaries):
`cargo mutants -p croft-harness --file harness/src/<the part's module>.rs`, pinned toolchain.
Every survivor is read and written into the Execution Log as "equivalent, because" or "a real
gap, closed by <test>"; a timeout counts as a kill; the score is not a target. A fix made
after a round is committed before the next round. This is an audit of the part, not a CI
check.

**Logging (Pass 3).** The harness and the peer follow the rule `ffi/tests/tracing_pins.rs`
already pins for the FFI boundary: a step that happened is DEBUG, a refusal is WARN, and a
run with no refusal emits no WARN. Named lines: the runner logs each event it executes at
DEBUG with the event's index and the seed; a refused scenario at WARN with the event name and
reason; the fault layer each fault it applies at DEBUG with the frame's index (MH.3b-i); the
orchestrator each child's start and exit at INFO with its pid and exit status (M2.2c); the
block what it installed and removed at INFO, verbatim (MH.4a). `croft-peer` writes its
`tracing` output to its per-peer log file (M2.2b). A failed T2 run prints the paths of the
per-peer logs beside the seed line.

**Checkpoints (Pass 3).** One PR per part, merged with a merge commit, so `git log
--first-parent origin/main` names the part that last touched `main`, and the red-on-`main`
rule of § Delivery shape says who acts. Three points where the whole rig is checked before
going on, each recorded in the Execution Log with the command and its last lines:
after M1.1d, `cargo test -p croft-harness` (T1 complete: B0, events, report, export);
after M2.2c, `cargo test -p croft-peer` and the measured lock times (T2 complete at two
peers); after MH.6a, the `helpers-off` check green on `main`'s own push run.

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

- [ ] **D1: Which scenario events can today's session execute?** RESOLVED BY READING in Pass 3
  (2026-12-21): the table is V26. Left for execution: nothing; M1.1b copies V26 into
  `HARNESS.md` and its test holds the list of executable events as a literal.
  - **Probe:** read `ffi/src/session.rs` and `core/chat-core/src/model.rs` (`Intent`) and list,
    for each of M1.1's thirteen events, the call that performs it or "no call exists".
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
    The two are not the same kind of result (spec alignment pass, 2026-12-22, AL-55). C joined
    after m1 was sealed, and the spec requires that C cannot read it: the read right is "for
    the period of your membership" (P2:276) and "the live plane wants a later joiner to gain
    no old keys" (P2:520). So a refusal in the first case is recorded as "refused, as the spec
    requires", and `Ok(true)` there would be the defect. Only the second case, a member left
    behind by a dropped Add commit, is a delivery defect when it is refused.
    The first draft's wording, "B is offered A's epoch-n seal", is not a stale seal: B is still
    at n and the seal is current for it. This is not the same probe as the delivery-engine
    plan's M1.10, which tests `OpenMlsKeyLayer::seal` and `open` in
    `ports/keylayer-openmls/tests/` and cannot say what the session returns; the two are two
    probes at two layers, and each cites the other's table (that plan's M1.10 says the same
    since its reconcile of 2026-12-22). Each seal is offered to each receiver exactly once and
    on a fresh session state: `receive_sealed` also returns `Ok(false)` for a duplicate (V27),
    so a seal offered twice would read as "refused by the fold" when it was only a repeat. The
    probe records the reason text and the WARN line beside the return value, which is what
    tells the two `Ok(false)` cases apart.
  - **Success criteria:** the observed result for each of the two cases, one epoch apart and
    two.
  - **Disposition:** keep-as-fixture; it becomes MH.1's scenario. What MH.1 does with each
    outcome, per case (reworded by the spec alignment pass, AL-55; the earlier wording made
    either refused case a must-catch). The second case (B, left at n, offered m2):
    `Err(Refused)` or `Ok(false)` makes it MH.1's must-catch (the message is not read, and
    that is the defect); `Ok(true)` means that seal is not stale on today's code, the case is
    dropped from MH.1 and recorded in `HARNESS.md`, MH.1 then has no must-catch, this plan is
    changed before MH.1 starts, and the delivery-engine plan is told by task id. The first
    case (C, seated at n+1, offered m1): `Err(Refused)` or `Ok(false)` is the spec's required
    outcome and becomes an assertion MH.1 expects to pass ("a client that joined after a
    message was sealed does not read it"); `Ok(true)` is a finding against P2:520, recorded
    in `HARNESS.md` and handed to the delivery-engine plan by task id before MH.1 starts.
- [ ] **D4: What can be read from iroh-gossip's own simulator?** RESOLVED BY READING in Pass 3
  (2026-12-21): V28. It is prior art for the shape and not a T1 carriage; no feature is turned
  on and the lockfile does not change.
  - **Probe:** read `iroh-gossip-0.101.0/tests/sim.rs`, `src/bin/sim.rs` and the `simulator`
    feature's dependency list in its `Cargo.toml:60`.
  - **Success criteria:** a paragraph saying whether its simulated-time network can carry our
    frames at T1, or is prior art for the format only; and what the feature would add to the
    lockfile.
  - **Disposition:** throwaway.
- [ ] **D5: How can one host separate gossip peers?** PART READ in Pass 3 (2026-12-21); the
  task stays open. Read: the review's sweep names three mechanisms (`grounding/review-2/
  D-harness.md:225`): fixed UDP ports per peer with `pfctl`/`dnctl` rules on macOS (root); one
  network namespace per peer on Linux (root, which the hosted runner has); and a UDP proxy per
  peer that the dial cards point at, which needs no root and leaves nothing on the host when
  its process ends. All three need the endpoint to bind a known port or the dial card to carry
  another address, and today the bind takes no address (`transport.rs:189-193`), so each
  changes `croft-peer` or the transport. Not read, and still this task's: whether an iroh
  endpoint tells its peers its direct addresses by itself, which would let two peers talk
  past a proxy; the exact commands that remove a `pfctl` anchor or a namespace after a kill;
  which of the three can cut one pair and leave a third address reachable. Open Question 1 is
  put to the owner with all three, the proxy included, since it may make the question moot.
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
- [ ] **D6: Which crate writes `tracing` events to the Android log?** PART READ in Pass 3
  (2026-12-21): the move adds no package to the lockfile (V31). Still this task's: the NDK
  header's declaration of `__android_log_write`, and `cargo tree -p croft-ffi --target
  aarch64-linux-android` before and after the move.
  - **Probe:** start from what croft already records (V23): a `tracing-subscriber` writer into
    `__android_log_write`, no new crate, `tracing-subscriber` moving from a dev-dependency to a
    dependency. Confirm that route against the NDK header and `cargo tree` for what the move
    adds to the Android build. Only if it fails are other crates read, against
    `CroftC/.claude/SUPPLY-CHAIN.md` and `DECISIONS.md`.
  - **Success criteria:** the recorded route confirmed with the added packages listed, or the
    reason it fails and one named crate and version in its place.
  - **Disposition:** throwaway.
- [ ] **D7: Where do the wake and battery counters come from?** NOT RESOLVABLE in Pass 3: the
  real-constraints plan has produced no Measured table yet (`grep -n -i measured
  docs/PLATFORM-POSTURE.md` finds no such table, 2026-12-21). The four counters are named by
  the parent's item 4: named wake locks with held time, the standby bucket on every background
  start, start failures, and drain per 20-minute window. Any counter still "needs MR" when
  MH.8b's turn comes is left out of MH.8b and named in `HARNESS.md` as owed.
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
  RESOLVED BY READING in Pass 3 (2026-12-21) as an estimate: V30 and Decided by agent 22. The
  answer is "inside `cargo test --workspace`, under a 180 s total per test binary", and the
  measurement that confirms or overturns it is M2.2a's Done-when, repeated at MH.3b-ii.
  - **Probe:** read `ports/transport-iroh/src/testing.rs:44-52` and `ci.yml`'s `timeout-minutes`
    (30 on `gate`); from the existing swarm tests' recorded times (500 to 2500 ms per swarm) and
    the count of T2 tests this plan adds, estimate the longest hold and the longest queue. The
    estimate is replaced by a measurement in M2.2a's Done-when.
  - **Success criteria:** a per-test budget and a total, and one of two answers: the T2 tests
    run inside `cargo test --workspace`, or they run in a serial job of their own (which adds a
    `ci.yml` job to M2.2a and a local command equal to it).
  - **Disposition:** throwaway.
- [ ] **D11: What does CISS's `SimClock` offer, and does the new port match it?** (Pass 2.)
  RESOLVED BY READING in Pass 3 (2026-12-21): V29, "same shape, diverging on purpose in unit
  and form". The paragraph for the ADR is that row.
  - **Probe:** read `CISS/src/clock.rs` and its tests, and `discovery/AGENTS.md` § Working rules
    (the seam anecdote `DECISIONS.md:192-193` points at).
  - **Success criteria:** a paragraph for M1.2a's ADR: what `SimClock` models (day granularity),
    whether a wake-window clock can be the same shape, and "match" or "diverge, because".
  - **Disposition:** throwaway; the paragraph lands in the ADR.

**Done when:** D1–D11 are recorded with evidence, and any task they change has been changed here.
After Pass 3 the tasks still to run are D2 (a clippy run), D3 and D9 (scratch tests), D5 and D6
(the unread halves), D7 (waits on MR) and D8. D2, D3 and D9 come first: D2 gates M1.2a, D3 gates
MH.1, D9 gates M2.2c. A scratch test of D3 or D9 is written in the build worktree, run under the
pinned toolchain, and its full output pasted into the Execution Log before its row in § Verified
Assumptions is written.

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
  for the carriage: a function stands in for the transport)`. Which half is real, per claim
  (spec alignment pass, minor item 33): the seal and the open are real openmls, so A.9's
  `Modeled`, "not yet backed by real crypto" (P2:25), under-claims for them; the tag stays
  `Modeled` because the carriage is stood in, and a claim about delivery rests on that half.
  The primary flag is a delivery-acknowledgement and presentation convention only (AL-19):
  the spec's device group "adds no leaf-to-leaf hierarchy" (P2:764), so no scenario and no
  invariant reads the flag as authority, and the field's doc comment and `HARNESS.md` say
  so. Until the identity-and-pairing plan's M3 lands lineage, the code counts a principal
  per device, which the true-up records as "non-conformant on §4.5 until the lineage work
  lands" (TU:93). So no scenario of this plan or of the library before M3 puts two clients of
  one persona into one governance threshold, and no tag earned before M3 cites §4.5, §5.7 or
  the admission clause of §6.6.5 (AL-35). M1.1d's export test builds two personas with two
  clients each as a value to round-trip; it runs no threshold. *Disposition:* promote to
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
      RED first because the crate does not exist. What each shows if the runner is wrong: the
      first asserts the end state itself, not only that two runs agree, so a runner that
      delivers nothing fails it: the reading client's timeline holds exactly one message, its
      body equal to a literal in the test, its sender the other client's principal, and the
      sender's timeline holds the same one. The expected values are written in the test, not
      taken from a first run. "The same logical end state" compares the set of message ids and
      their order per client, never ciphertext. The second runs the same scenario with the
      assertion inverted ("the message is not read") and expects exactly that id to fail; it
      would pass wrongly against a runner that delivers nothing, which is why the first test
      is its pair.
    - **Depends on:** M0.6 (the parent ACCEPTED).
    - **Write-set:** `Cargo.toml` + `Cargo.lock` + `harness/Cargo.toml` + the crate's arm in
      `ci.yml` (one unit: a crate and its registration; `ci.yml:88-89` requires the arm in the
      commit that adds the crate); `harness/src/lib.rs`; `harness/tests/b0.rs`. Riding the same
      commit by croft's gate G2 (a status claim ships with the thing that made it true):
      `README.md:21` + `CLAUDE.md`, each saying only that `harness/` exists and B0 runs at T1.
      That is the named exception of Decided by agent 12. `HARNESS.md` and the links to it are
      M1.1e, so no line of this part points at a file that does not exist yet.
    - **Risks:** the count is three units plus the G2 pair. Pass 3's answer: honest, and kept.
      The registration unit is four files that cannot be committed apart (a crate without its
      manifest does not build, and `ci.yml:88-89` requires the arm in the same commit), and
      the G2 pair is two sentences that would be false one commit earlier or stale one commit
      later. What made the part too wide was the link to a file not yet written, moved to
      M1.1e. Swarm-free by design, so `SwarmLock` is not needed at T1. openmls draws its own
      randomness, so the seed governs the scenario (ordering, fault schedule), not the
      ciphertext. The scenario value has no helper actor (a relay, a meer); the helpers plan
      asks whether a modelled holder for a meer can be expressed at T1 (its D7 item (3) and M5.2d), and
      by Decided by agent 11 that actor type is added by the helpers plan's task that needs it.
    - **Done when:** (1) B0 (two clients, one message, read on the other) runs at T1 twice to the
      same logical end state, and the same scenario with its invariant inverted fails on that
      assertion; (2) `cargo test -p croft-harness --test b0` green, and `make gate` green.
    - **Validation:** moderate — the wiring tests, plus B0 run once by hand with
      `--nocapture` and the DEBUG lines of its events read. (The printed re-run line does not
      exist until M1.1c; the earlier wording asked for it here.)
  - **M1.1e — `HARNESS.md`, created.** (Pass 2: split out of M1.1a, whose write-set was over
    three files. It runs straight after M1.1a and before M1.1b, which writes into the file.)
    - **Changes:** `HARNESS.md` at the croft root with the T1 section: what T1 runs (real
      sessions, real MLS, a function for the carriage), what it cannot prove, and the note that
      `README.md`'s "workflow harness" is the Android journey harness, a different thing. The
      sentences M1.1a added to `README.md` and `CLAUDE.md` gain their link to it here.
      Added by the spec alignment pass (2026-12-22), four statements under a heading "What
      this rig is not, and how its results are tagged": (i) the rig is not the spec's §9
      conformance suite ("A conformant implementation **MUST** pass the conformance vectors and
      must-reject cases", P2:1686); the §9 fold vectors are run against croft's fold by the
      delivery-engine plan (at its M1.9; that plan names the part), and the other §9 categories are a backlog row in the parent
      that names who runs them and what triggers it (AL-53); (ii) the tagging rule of this
      plan's header: loopback is `Modeled`, "`Verified` at loopback grade" only for real
      cryptography over a real connection with nothing stood in, and no tier here claims the
      relay or real-NAT path (AL-52); (iii) the primary flag carries no authority (P2:764,
      AL-19); (iv) before M3 no scenario counts two clients of one persona in one threshold
      (TU:93, AL-35).
    - **Call chain:** not code. The check that the document is connected: `README.md:21` and
      `CLAUDE.md` link to it (added by this part), and every later task that adds a tier, a
      fault or an invariant writes its section here.
    - **Wiring check:** a document has no test. The check that can fail, run in this part and
      recorded: `grep -n 'HARNESS.md' README.md CLAUDE.md` returns one line in each, and each
      sentence of the T1 section is set beside the line of M1.1a's Execution Log entry that
      shows it ran; a sentence with no such line is removed. The close-out repeats the read for
      the whole file. For the four statements the alignment pass added:
      `grep -n -e 'P2:1686' -e 'P2:1920' -e 'P2:764' -e 'TU:93' HARNESS.md` returns at least
      one line for each of the four citations.
    - **Depends on:** M1.1a.
    - **Write-set:** `HARNESS.md`; `README.md`; `CLAUDE.md` (the link in each).
    - **Risks:** a document that says more than has run breaks G2; the T1 section is written
      from M1.1a's Execution Log entry, not from this plan.
    - **Done when:** (1) a reader can tell from the file what a green T1 run does and does not
      show; (2) the links from `README.md` and `CLAUDE.md` resolve.
    - **Validation:** narrow.
  - **M1.1b — the event and fault vocabulary, with honest refusal.**
    - **Changes:** the thirteen events and four faults as typed values (five since the spec
      alignment pass: tamper is declared here beside the four and executed from MH.3b-i,
      AL-53); `run_t1` executes the
      ones D1 found a call for and refuses, by name and with a reason, a scenario that uses one
      it cannot execute. D1's table goes into `HARNESS.md`.
    - **Call chain:** `harness/tests/events.rs` → `Scenario` builder → `run_t1` → the event's
      executor → `Session`.
    - **Wiring test:** `harness/tests/events.rs::every_executable_event_changes_the_end_state`
      and `::an_event_the_runner_cannot_execute_is_refused_by_name`. Named behaviours and
      edges. (a) The executable events are a literal list in the test, equal to V26's eight
      (`send`, `go-absent`, `return`, `flap`, `partition`, `heal`, `kill`, `restart`); for each, a scenario with the event and the same scenario without it end
      differently, and the expected difference is written per event in the test (for
      `go-absent`: the message sent meanwhile is NOT on the absent client; for `restart`: the
      messages read before the kill are still on the timeline after it). A runner that treats
      an event as a no-op fails here. (b) Each of the five events with no executor is refused,
      one test case each, with that event's name and a reason in the report. (c) The refusal
      happens before any session is opened: a scenario with one unexecutable event among
      executable ones opens no store and runs none of them, so no half-run is ever
      reported. (d) A scenario with a fault schedule is refused at T1 by the same rule until
      MH.3b-i (Decided by agent 23). (e) The same events in a different order end in a
      different stated state (send then go-absent, against go-absent then send).
    - **Depends on:** M1.1a, M1.1e, D1.
    - **Write-set:** `harness/src/scenario.rs` with its `mod` line in `harness/src/lib.rs` (one
      unit); `harness/tests/events.rs`; `HARNESS.md`.
    - **Risks:** a silently skipped event would make every later scenario a false green; the
      refusal test is the guard. The scenario type's events are one enum matched exhaustively
      by the executor, so an event added later does not compile until it is executed
      or refused. The executors D1 finds missing are owned by later tasks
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
      carries an id, which is what a must-catch names. Set-up is a reported step with an id of
      its own, so "set-up completed" is read from the report. The report ends with one summary
      line, `passed=<n> failed=<n> tolerated=<n> refused=<n>` with the scenario names under
      each, and a report is green only when `failed` and `refused` are both empty; a caller
      that expects a refusal asserts the state, it never reads "green". A refused scenario has
      no assertion rows at all, because nothing ran. The T1 carriage draws the delivery order
      of frames that are in flight together from the seed (added to `run_t1` here if B0 did
      not need it), which is what gives the seed something to govern at T1. The re-run line's
      form is fixed here: `CROFT_HARNESS_SEED=<seed> cargo test -p <package> --test <file>
      <test name> -- --exact`. The re-run promise is proven here at T1
      only: at T2 the seed fixes the scenario's order and the fault schedule, not the order in
      which real processes receive frames, and `HARNESS.md` says so per tier (M2.2c).
    - **Call chain:** `harness/tests/report.rs` → `run_t1` → `Report` → the printed line → a
      second `run_t1` with that seed.
    - **Wiring test:** `harness/tests/report.rs::the_printed_seed_reproduces_the_same_failure`
      and `::a_refused_scenario_is_reported_as_refused_and_not_as_a_pass`. Named behaviours
      and edges. The seed test uses a scenario with two sends in flight together and the
      assertion "m1 is read before m2". It walks seeds from zero until it has one that fails
      and one that passes, and fails itself if either kind is missing within a stated number
      of seeds: a runner that ignores the seed gives only one kind, so this is the test that
      fails when the seed is not wired. It then takes the line the failing run PRINTED, parses
      package, file, test name and seed out of that text (not out of the variable that
      produced it), runs `run_t1` with the parsed seed, and asserts the same assertion id
      fails at the same event index; the passing seed, re-run, passes. The refused test
      asserts: the state is refused, the summary counts it under `refused` and not `passed`,
      the report is not green, the event name and reason are present, there are no assertion
      rows. Three more cases in the same file: a tolerated assertion with no task id or Open
      Question number does not construct; a scenario with one failed and one tolerated
      assertion is not green; an empty scenario (no assertions) is not green.
    - **Depends on:** M1.1b.
    - **Write-set:** `harness/src/report.rs` with its `mod` line in `harness/src/lib.rs` (one
      unit); `harness/tests/report.rs`; `harness/Cargo.toml` + `Cargo.lock` (one unit:
      `serde` and `serde_json` become dependencies of the crate here, for the JSON lines;
      both are already locked).
    - **Risks:** "tolerated" can become a place to hide failures; a tolerated assertion must name
      the Open Question or task that tolerates it, and the test asserts the field is required.
    - **Done when:** (1) a failing scenario prints one line which, pasted, fails the same
      assertion; (2) `cargo test -p croft-harness --test report`.
    - **Validation:** moderate — paste the printed line into a shell by hand once and see the
      same assertion fail; the test proves the seed reproduces, only the paste proves the line
      is a command that runs. Mutation step (see § Phases).
  - **M1.1d — the export and import.**
    - **Changes:** the scenario serialized to JSON and read back, the same value the T2 and T3
      runners take (Decided by agent 1).
    - **Call chain:** `harness/tests/export_roundtrip.rs` → `Scenario::to_json` →
      `Scenario::from_json` → `run_t1`.
    - **Wiring test:**
      `harness/tests/export_roundtrip.rs::an_exported_scenario_runs_to_the_same_end_state`.
      Named behaviours and edges: a scenario holding every one of the thirteen events, the
      four faults, a wake model and two personas with two clients each exports and imports to
      an equal value (the test builds it from an exhaustive match, so a new variant with no
      export does not compile); an import with an unknown event name, an unknown field or a
      missing format-version field is refused with the offending name, never skipped; the
      expected end state of the B0 round trip is the literal M1.1a's test uses, not the output
      of the Rust-built run.
    - **Depends on:** M1.1c (the crate's JSON dependencies arrive there).
    - **Write-set:** `harness/src/export.rs` with its `mod` line in `harness/src/lib.rs` (one
      unit); `harness/tests/export_roundtrip.rs`.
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
      and says "match" or "diverge, because"; Pass 3 read it, and the answer the ADR records
      is V29's. The clock port returns a plain integer or a `Duration`, never `SystemTime` or
      `Instant`: the lint this task turns on disallows those types in a core (V25). Which of
      the two, and the unit, is fixed by the ADR before the trait is written. Added by the
      spec alignment pass (2026-12-22, AL-4): whichever it is, the port returns it wrapped in
      a type of its own, so a clock reading cannot be passed where a `LamportSource` value
      goes; the port sits beside the logical counter and a bare integer has that counter's
      shape. The ADR also carries the list of what may read the port, because the settled
      clock rule (2026-12-22) lets a node use its own clock only as "a private input to the
      mechanics of exchange (leases, timeouts, freshness windows, retry); such uses MUST be
      few, declared on the profile, and able to affect only whether and when a node is
      heard, never the authority or validity of what it says", and a wall-clock "**MUST
      NOT** appear in any identity, ordering, or authority-bearing computation" (P2:154). At
      this part the list has one entry, the harness's `WakeClock` (a scheduler of the test,
      not a node's decision); no core reads the port yet. Each later task that adds a read
      adds its row to the ADR's list in the same PR, and the list is handed to the
      spec-proposals plan's M0.4 as the profile rows it declares. `trait Clock` and a seeded-randomness port beside `LamportSource`
      (`core/social-tree-core/src/ports/mod.rs:108`) with mocks beside the existing mocks; a
      `clippy.toml` for `chat-core` with the clock lints; `core-purity` gains `chat-core`'s
      clippy and fmt steps.
    - **Call chain:** CI job `core-purity` → `cargo clippy -p chat-core` → `core/chat-core/
      clippy.toml`. For the ports: `harness` → the traits (M1.2b is their first caller).
    - **Wiring test:** the refusal, watched through the layer that runs it: a pushed branch that
      adds `SystemTime::now()` to `core/chat-core/src/update.rs` turns `core-purity` red, and the
      branch without it is green. The run URLs are recorded in the Execution Log, with the line
      of the red job's log: it must be the `chat-core` clippy step failing on
      `clippy::disallowed_methods` for `SystemTime::now`, not fmt and not another lint. A
      second throwaway commit on the same branch swaps the call for a field of type
      `std::time::Instant` and is watched red on `clippy::disallowed_types`, since the lint
      has two halves. Test-first for the ports: the mock clock and the mock randomness source
      get a pin beside the existing mocks' pins before the traits are written (a mock clock
      returns what it was set to and does not move by itself; two seeded sources with one seed
      give the same sequence and with two seeds differ), in the test module of
      `core/social-tree-core/src/ports/mod.rs`. The clock value's own type is pinned in the
      same file (AL-4): a `compile_fail` doc test on the clock value's type, in which a clock
      reading handed to a function that takes the Lamport value does not compile.
    - **Depends on:** D2, D11.
    - **Write-set:** `core/social-tree-core/src/ports/mod.rs`; `core/chat-core/clippy.toml`;
      `.github/workflows/ci.yml`. The ADR file is its own commit ahead, as in MH.3a.
    - **Risks:** the ports have no production caller until the delivery engine's queue (M1.3); in
      this plan their caller is the harness. If M1.2b slips, the traits are dead code. The lint
      covers `std::time` only; a randomness read in a core is not linted (Open Question 4).
      `core-purity` is a required check: a red run blocks the merge (the repository's admin
      can override) (V33, Open Question 8).
    - **Done when:** (1) a clock read in `chat-core` turns the `core-purity` check red on its
      pull request (a required check: a red run blocks the merge, and the repository's admin
      can override; V33); (2) the two CI runs above,
      plus `make gate` green locally; and the meta-repo PR that adds one pointer line to the
      workspace's `DECISIONS.md` § Deterministic time (croft's port and its ADR; V29) is open
      and cited. No `SHARED-CODE.md` row: nothing is copied. (3) Added by the spec alignment
      pass (AL-4): the ADR holds a section "What may read the clock" with one row per use,
      each saying what the read can affect, and the spec-proposals plan's M0.4 cites that
      section by path; the `compile_fail` doc test above runs under `cargo test -p
      social-tree-core --doc`, and was watched failing once with the wrapper removed.
    - **Validation:** moderate — the refusal is watched in CI, not inferred from the config.
  - **M1.2b — the wake-model clock drives the runner.**
    - **Changes:** a `WakeClock` in the harness implementing `Clock`, advancing only as the
      scenario's wake model grants windows; `run_t1` schedules events through it.
    - **Call chain:** `harness/tests/wake_clock.rs` → `run_t1` → `WakeClock` → `Clock`.
    - **Wiring test:** `harness/tests/wake_clock.rs::
      an_event_outside_every_granted_window_does_not_run` and
      `::a_year_of_simulated_days_does_not_wait_on_the_wall_clock` (renamed in Pass 3 from
      "runs in under a second", a wall-clock threshold that fails on a loaded machine: the
      test asserts the runner slept zero real time, through a counter on the only sleep the
      runner has, with a loose ten-second bound as a backstop). Edges named, a window being
      half-open, start included and end excluded: an event at the window's first instant runs;
      one instant before it does not; at the window's end instant it does not; a day with no
      window runs nothing and the event is reported as not run, not dropped silently; a window
      that crosses midnight belongs to the day it starts in; two peers with different windows
      each run only inside their own; and the clock never goes backward (asking for an earlier
      time is refused).
    - **Depends on:** M1.1a, M1.2a.
    - **Write-set:** `harness/src/clock.rs` with its `mod` line in `harness/src/lib.rs` (one
      unit); `harness/tests/wake_clock.rs`.
    - **Risks:** until MR.1/MR.3 report, the wake model's numbers are stand-ins and every result
      that depends on them says so in its evidence tag. The stand-ins live in one named table in
      `harness/src/clock.rs`, so M1.2c replaces one thing.
    - **Done when:** (1) a peer granted no window in a simulated day performs nothing that day;
      (2) `cargo test -p croft-harness --test wake_clock`.
    - **Validation:** narrow. Mutation step (see § Phases): the window edges are the
      branching code this plan most easily gets wrong by one.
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
    pass). Corrected by the spec alignment pass (2026-12-22, AL-55): the must-catch is the
    direction that is a defect, B left at n by the dropped Add commit and offered m2. The
    other direction, C seated at n+1 and offered m1 sealed at n, is not a caught failure: a
    later joiner not reading earlier mail is what the spec requires (P2:276, "for the period
    of your membership"; P2:520, "the live plane wants a later joiner to gain no old keys").
    It gets a test of its own, `::a_late_joiner_does_not_read_a_message_sealed_before_it_joined`,
    which passes when C's read is refused and whose report line reads "refused, as the spec
    requires"; it fails if C opens m1. The assertion named is the scenario's own, the one B0 uses ("the message sent is
    read on the receiving client"), with its id from M1.1c; it is not one of MH.2's global
    invariants, which do not exist when this task runs. The must-catch asserts that this
    assertion failed and that set-up and every other assertion passed. Edges named: the seal
    one epoch behind the receiver and the seal two epochs behind (D3 records both); each seal
    offered once, so that `Ok(false)` cannot be a duplicate (V27); and the must-pass is the
    same three sessions with the seal offered to a receiver at the seal's own epoch, so the
    pair differs in the epoch alone. The test is written from D3's recorded table, an
    observation made before this code existed, and not from what `run_t1` prints.
  - **Depends on:** M1.1a, M1.1c (the assertion ids), D3.
  - **Write-set:** `harness/tests/stale_seal.rs`; `harness/src/lib.rs`.
  - **Risks:** the delivery-engine plan's M1.9 (the late-accept rule) and M1.10 (its MLS probe)
    change what a stale seal does; this scenario is then re-pointed by that plan's M1.14b, which
    owns the edit to `harness/tests/stale_seal.rs`, and is not deleted. For that plan's M1.14b
    (AL-55): only the left-behind direction is a defect for its scenarios to close; the
    late-joiner direction stays refused after M1.9 and M1.10, and its test here must stay
    green. Two runs differ in ciphertext; the comparison is
    of messages, order and end state. Which direction is the must-catch is D3's finding, with a
    stated disposition for each outcome, including the one in which no seal is refused.
  - **Done when:** (1) the rig reports the stale seal as a message not read, naming the
    assertion, for the left-behind direction, and reports the late joiner's non-read as
    "refused, as the spec requires" and not as a failure (AL-55); (2) `cargo test -p
    croft-harness --test stale_seal`.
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

  | # | Invariant | Checkable when | Added by | Spec clause |
  |---|---|---|---|---|
  | 1 | No duplicate delivery | today | this task | P2:758 (a duplicate is recognised "on its content hash"); TU:107 |
  | 2 | Fold determinism | today | this task | P2:2774 ("permutation-invariance of the fold"), the half that is not load-bearing |
  | 3 | Every message that was ever `held` ends in exactly one resting state, never two and never none | the queue and the statuses exist | the delivery-engine plan's M1.3e-i (statuses and the hold), widened by its M1.15d and M1.4b; `lapsed` arrives with its M1.3d | P2:714 ("the protocol must never allow *invisible* loss") |
  | 4 | No status shown without its evidence | acknowledgement exists | the delivery-engine plan's M1.3e-i, widened by its M1.15d (acknowledgement) and M1.4b | TU:112 (true-up decision 31) |
  | 5 | Ring convergence | one persona runs on several clients | the delivery-engine plan's M1.13d | cited by the task that adds it |
  | 6 | After a drop or a split the receiver names the gap: a missing message is reported as missing, never skipped in silence | the receiver records what it expects next | the delivery-engine plan's M1.9 (its M1.9c reports the outcomes); must-catch: a stand-in client that skips a missing message and carries on | P2:2774 ("the load-bearing half, gap-detection"); P2:714 |
  | 7 | A missing predecessor is marked as a gap and nothing is folded past it; the held fact is applied when the predecessor arrives | the fold holds an early fact | the delivery-engine plan's M1.9 for governance facts and its M1.11d for commits; must-catch: a stand-in that folds past the gap | P2:1060 ("absence of a predecessor is a gap"); P2:2368 |
  | 8 | A view that is behind is never shown as current | the freshness state exists (caught up, and heard recently) | the delivery-engine plan's task that adds that state, surfaced by its M1.16; must-catch: a stand-in that reports "current" with no beacon heard | P2:1180 ("Silence **MUST NOT** be rendered as currency"); P1:250 ("stale-but-honest") |
  | 9 | Skewing any peer's clock changes no folded state, order, id or validity | a queue reads time, and the `clock skew` event has an executor | the delivery-engine plan's task whose queue first reads time (its M1.3d, by this plan's reading), which also builds the `clock skew` executor (V26); must-catch: a stand-in that orders by clock | P2:154 (a wall-clock "**MUST NOT** appear in any identity, ordering, or authority-bearing computation") |
  | 10 | A send with no neighbour is reported as not sent | the three-state send exists | the delivery-engine plan's M1.4a; must-catch: a stand-in that reports the message sent with zero neighbours | TU:102 (true-up decision 21: "the sender MUST treat it as not sent"); P2:714 |
  | 11 | A message is sealed once and never again: every copy of one message that leaves a client, to any peer and on any retry, is byte-identical | the hold and the retry exist | the delivery-engine plan's M1.3 (the hold) and M1.14 (the push), as that plan rewrites them to the rule; must-catch: a stand-in sender that seals afresh on each retry | P2:724 ("buffers the sealed bytes and retries"); P2:676 ("wrapped **once, at origin**"); P2:736 ("byte-identical sealed messages, never re-sealed copies") |

  The delivery-engine plan names the exact part in each case; this table says what this plan
  hands over and is corrected to that plan's ids if they differ.
  Rows 6 to 11 and the "Spec clause" column were added by the spec alignment pass
  (2026-12-22; AL-56, AL-14, AL-18, AL-59, and row 11 for AL-5). Like rows 3 to 5 they are owed, not built here:
  each arrives with its must-catch and must-pass fixture in the task that builds the code it
  checks, under the owner's answer to P1-8 quoted above, and none joins this plan's Exit.
  They are listed because invariant 2 is permutation-invariance only and stays silent when
  clients hold different sets, so a client that quietly skips a missing message passes every
  check this task builds, as long as every client skips it the same way; the spec calls
  gap-detection the load-bearing half (P2:2774). Row 8 is the test-rig half of the parent's
  missing ladder rung for the freshness rule (AL-59). Row 9's event is declared in the
  scenario format from M1.1b and refused by name until its executor exists.
  Row 11 is the owner's rule of 2026-12-22 (AL-5): "yes seal late then never again seems
  like a good starting rule to work from". A message stays the signed record only until the
  first moment it goes out to anyone; it is sealed then, at the sender's current epoch, and
  that one envelope is what is held and retried. No scenario or invariant of this rig
  assumes a re-sealed push; none did in this plan's text, and the rule is written here so
  that none is added. What the scenarios that arrive with the queue assume, each stated in
  the delivery-engine task that adds it and listed here so the hand-over is two-sided:
  (a) one envelope: the bytes offered on a retry equal the bytes of the first offer, which
  is what row 11 compares, per message and per sender, across every frame the run saw;
  (b) the partial-send case: one peer received the envelope and another did not, and the
  SAME envelope is held for the other, so the two receivers end with byte-identical copies
  (the fixture needs three members, so it arrives after that plan's M1.11);
  (c) a recipient that was behind is handed the commits it missed BEFORE the messages, and
  the held envelope opens once it has replayed them in order ("every commit is processable
  later, forward, in order", P2:2158); with no helper that is the new ground of MH.6's note;
  (d) a sender that wrote while behind has sealed nothing yet and seals after catching up,
  so no stale envelope exists for a scenario to offer;
  (e) a recipient ahead of the envelope's epoch accepts it only inside a kept-key window
  (openmls's `max_past_epochs`, which croft does not set today and which becomes a declared
  value; keeping keys is a forward-secrecy cost the spec requires to be explicit, P2:1720),
  and past the window the message arrives by history reconciliation. A scenario states the
  window it ran under.
  This does not change AL-55: a client that joined after a message was sealed holds no key
  for that epoch at any window, so MH.1's late-joiner test stays as written.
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
    Sharpened by Pass 3, because the first wording left three ways for these tests to pass
    with the checker broken.
    (a) What each invariant says, so a test can be wrong about it. Invariant 1: no client's
    timeline holds the same message id twice. Identity is the id, not the body: two different
    messages with the same text are not a duplicate, and one message present on two clients is
    delivery, not duplication. Which id (spec alignment pass, minor item 35): the identity of
    the record as the session's timeline exposes it, the same ids M1.1a's end-state comparison
    uses; M1.1a fixes the field and `HARNESS.md` names it. It is not gossip's frame id and
    not a hash of the sealed bytes. The spec's own dedup is a layer lower, "on its content
    hash" (P2:758), and on the outermost sealed bytes it "MUST precede MLS" (TU:107); that
    layer is what MH.3b-ii's duplicate fault exercises, and this invariant checks the
    timeline above it. Invariant 2: two clients that hold the same set of records end
    in the same folded state whatever order the records arrived in; clients holding different
    sets are not compared, and the invariant must stay silent for them.
    (b) Where the violations come from. Today's session declines a second copy (V27) and its
    fold is pinned order-independent, so the real code cannot be made to violate either. Each
    must-catch therefore runs through `run_t1` with one client replaced by a stand-in declared
    in the test file: one that records a delivery twice, one that folds in arrival order. The
    runner takes its clients through one small trait so that this is possible; the checker is
    never handed a hand-built end state. Each must-pass is the real session under the
    condition that invites the violation: the same sealed bytes offered twice (invariant 1),
    and the same records delivered in two seeded orders (invariant 2).
    (c) The registry tests itself. `::every_registered_invariant_is_caught_by_its_own_fixtures`
    walks the registry and runs each invariant's must-catch and must-pass through `run_t1`,
    with the set comparison of § Delivery shape. An invariant another plan registers later is
    exercised by this test without that plan writing one. The refusal test registers, in a
    registry local to the test, an invariant whose must-catch fixture does not trip it, and
    one with no fixture, and expects each refused by name; a well-formed one is accepted.
    (d) `every_scenario_run_calls_the_checker` counts calls for a passing scenario, a failing
    one and a refused one: one, one and none, and the refused run is not green (M1.1c).
    Boundary cases in the fixtures: the duplicate is the first, the last and the only message;
    the stand-in fold differs on two records and agrees on one.
  - **Depends on:** M1.1a, M1.1c.
  - **Write-set:** `harness/src/invariants.rs`; `harness/tests/invariants.rs`;
    `harness/src/lib.rs` (the `mod` line and `run_t1`'s call to the checker).
  - **Risks:** invariants 3 to 5 are owed by other tasks, and a hand-over nobody collects is a
    silent gap; the registration guard above and the table in `HARNESS.md` (thirteen rows since
    the spec alignment pass, each "present" or "owed by <task id>"; see the end of these
    Risks) are the two checks, and this plan's close-out reads
    that table. V17 still holds: no status word exists in code today. The parent's decision 6
    item 2 also has the harness run the integrity replay on every scenario; the replay is the
    delivery-engine plan's M1.7a (`verify_integrity`), and that plan's M1.7c registers it with
    this checker. The helper-dependency fixture of MH.6 is that plan's M1.3c-iii, and a
    group-size invariant with the larger-group scenarios its M1.11f. (Pass 2 found these
    hand-overs one-sided; the delivery-engine plan has since written the three parts, read in
    its working copy on 2026-12-21 and found committed under the same ids on 2026-12-22. The
    close-out re-reads the ids.)
    Decided by agent, Pass 2: this task's
    write-set stays at three, and the table of what is present and what is owed goes into
    `HARNESS.md` with M2.2c's edit of that file. It has seven rows: the five invariants above,
    the integrity replay, and the helper-dependency fixture, each "present" or "owed by <plan
    and task id>". Since the spec alignment pass (2026-12-22) it has thirteen: those seven and
    invariants 6 to 11 of the table above, and it carries the "Spec clause" column, so every
    row names the line it answers to (the integrity replay and the helper-dependency fixture
    take theirs from the delivery-engine task that registers each).
  - **Done when:** (1) duplicate delivery and a non-deterministic fold are each caught, by name,
    by a scenario built to commit them, and an invariant offered without a must-catch is refused;
    (2) `cargo test -p croft-harness --test invariants`, and then `cargo test -p croft-harness`
    whole, because from this part on every earlier harness test also runs the checker.
  - **Validation:** narrow. Mutation step (see § Phases); a surviving mutant in the checker is
    a hole under every later scenario, so each survivor is read before MH.3 starts.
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
      `ffi/tests/link_pins.rs::a_link_built_over_a_stand_in_seam_delivers_a_frame`, written
      first and RED because `GossipLink` cannot be built over anything but `GossipTransport`
      today. It asserts the frame's bytes and kind arrive unchanged and that a frame the
      stand-in was never handed does not. The stand-in refuses what the real transport refuses:
      a signing key of the wrong length comes back as `TransportError::BadKeyLength`
      (`ports/transport-iroh/src/lib.rs:66`), pinned in the same file as
      `::a_stand_in_seam_refuses_a_short_key_as_the_transport_does`, so a stand-in that accepts
      anything cannot hide a failure path later.
    - **Depends on:** nothing in this plan; an ADR recorded first (invoke the adr agent).
    - **Write-set:** `ports/transport-iroh/src/transport.rs` + `ports/transport-iroh/Cargo.toml`
      (one unit); `ffi/src/link.rs`; `ffi/tests/link_pins.rs`. The ADR is its own commit ahead.
    - **Risks:** where the trait lives is the ADR's question (a core trait breaks "ports are held
      by the shell" unless it stays in `ports/`). The Android app and the Kotlin bindings ride
      this surface; `make gate` runs both. The helpers plan's M5.1 also wants an ADR on this
      transport (parent decision 34). This part writes one ADR, for the seam; the helpers
      plan writes its own, for the relay, in its M5.1a.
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
      peer uses the seam: the wrapper counts zero frames). The count is compared with what
      the two peers' state lines report, as equal sets of frame kinds per peer and not "more
      than zero": a wrapper that sees only some frames is a seam on only part of the path.
    - **Depends on:** MH.3a, M2.2a.
    - **Write-set:** `bin/croft-peer/src/lib.rs`; `bin/croft-peer/tests/b0_loopback.rs`.
    - **Risks:** the delivery-engine plan later moves the peer onto its driver (the driver is
      its M1.3c-i, the move its M1.3c-ii); the seam must be on that driver's path too, and
      that plan is told (for other plans).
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
      schedule changes nothing. Edges named, each with its expected output written as a
      literal list in the test: drop of the first, the last and the only frame; a delay of
      zero leaves the list unchanged, and a delayed frame comes out after the frames that
      were behind it and is not lost when the list ends; reorder of a one-frame list is
      unchanged and of a two-frame list is swapped; duplicate yields exactly two copies, both
      byte-equal to the original; two faults scheduled on one frame apply in the stated
      order; one seed gives one schedule twice and two seeds give two schedules (a layer that
      ignores the seed fails here). Added by the spec alignment pass (2026-12-22, AL-53,
      option (a)): a fifth fault, tamper, which flips one byte of a received frame at a
      scheduled index. The first draft's set was four (drop, delay, reorder, duplicate), and
      the "four faults" of M1.1, M1.1b, M1.1d and MH.3's own heading count that set; tamper
      is declared as a typed fault beside them from M1.1b, so M1.1d's exhaustive export match
      covers it, and like the others it is refused at T1 until this part. Its layer test:
      the frame at the scheduled index differs from the original in exactly one byte and
      every other frame is byte-equal. Its pair runs through `run_t1`:
      `::a_tampered_seal_is_not_read_and_is_reported_refused` (must pass: the real session,
      offered the altered bytes, puts nothing on the timeline and the report names the
      refusal) and `::a_client_that_accepts_altered_bytes_is_caught` (must catch: a stand-in
      client, through the client trait of MH.2, that records a delivery from the altered
      frame; the assertion "no frame altered in carriage is read" fails by id and every
      other one passes). The clause it answers to: "a receiver **MUST** reject a branch with
      a broken chain" (P2:174). Tamper is exercised at T1 only: the T2 set of MH.3b-ii stays
      the four, because a fifth pair would take the eight lock-holding tests to ten and past
      the 180 s total of Decided by agent 22. `HARNESS.md` says tamper is not run at T2, and
      a forged-author fault is not built by this plan. From this part on, `run_t1`'s carriage passes its frames
      through the layer, so a fault schedule is no longer refused at T1 (Decided by agent 23):
      `::a_drop_fault_at_t1_fails_the_read_assertion_and_no_other` and
      `::the_same_scenario_with_an_empty_schedule_passes`, and M1.1b's refusal case (d) is
      removed in the same commit.
    - **Depends on:** MH.3a.
    - **Write-set:** `harness/src/faults.rs` with its `mod` line and `run_t1`'s carriage in
      `harness/src/lib.rs` (one unit); `harness/tests/fault_layer.rs`;
      `harness/tests/events.rs` (case (d) removed).
    - **Risks:** the same seed gives the same schedule; it does not give the same arrival order
      at T2 (M1.1c), so a fault "on the third frame" may hit a different frame on a second run.
    - **Done when:** (1) each of the four faults does to a known list of frames what its
      schedule says, and so does tamper, with its must-catch and must-pass at T1 (AL-53);
      (2) `cargo test -p croft-harness --test fault_layer`.
    - **Validation:** narrow. Mutation step (see § Phases).
  - **MH.3b-ii — the faults at T2, each with a must-catch and a must-pass.**
    - **Changes:** `croft-peer` wraps its transport in the fault layer when its scenario has a
      fault schedule; the T2 fault scenarios.
    - **Call chain:** `bin/croft-peer/tests/faults.rs` → `croft_harness::run_t2` (M2.2c) → two
      `croft-peer` processes → the seam → fault layer → `GossipTransport`.
    - **Wiring test:** `bin/croft-peer/tests/faults.rs`, a must-catch and a must-pass per fault,
      at two peers; each must-catch names the assertion that failed and that every other one,
      set-up included, passed (§ Delivery shape). Per fault, what is caught and what is passed:
      drop, "the dropped message is read" fails and "the message sent after it is read"
      passes; duplicate, "each frame arrives at the receiver once", read from the peer's state
      lines, fails and "the message is on the timeline once" passes (V27); delay, "read within
      the stated bound" fails and "read" passes; reorder, "m1 arrives before m2" fails and
      "both are on the timeline in sending order" passes. Each must-catch
      also asserts from the peer's log that the fault was applied (the DEBUG line of MH.3b-i
      with the frame index), so a test cannot pass because the swarm lost the frame by
      itself. Each test holds `SwarmLock` inside its budget, and the eight together inside the
      180 s of Decided by agent 22, so each is planned at 20 s or under and a delay fault's
      delay is a second or two.
    - **Depends on:** MH.3a-ii, MH.3b-i, M2.2c.
    - **Write-set:** `bin/croft-peer/src/lib.rs`; `bin/croft-peer/tests/faults.rs`; `HARNESS.md`.
    - **Risks:** the task text says "Gates: none", but the faults cannot be exercised without the
      T2 runner; this part is ordered after M2.2c. A layer above gossip cannot partition (the
      § Grounding point), which is why separation is MH.4's job and not a fifth fault here.
      Eight swarm-forming tests are added to the queue behind `SwarmLock` (V21, D10). The
      fifth fault, tamper (MH.3b-i, AL-53), has no pair here: it is exercised at T1 only, and
      `HARNESS.md`'s T2 section says so in this part's edit. Evidence for this part's results
      (AL-52): `Modeled (rung A; real MLS, real iroh, loopback, one host; the harness injects
      the fault)`, as the spec graded the same shape at P2:1301.
    - **Done when:** (1) each fault, injected, is caught by its must-catch scenario and tolerated
      by its must-pass one; (2) `cargo test -p croft-peer --test faults`, with the summed time
      the eight tests held the lock recorded, alone and under `make gate`, against the 180 s
      total.
    - **Validation:** moderate — one faulted run by hand with both per-peer logs read, the
      fault's DEBUG line found in the receiving peer's log.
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
      calls `clear` before every run. The block has a print-only mode that writes, to the
      report and at INFO, exactly what it would install and remove, and installs nothing.
    - **Call chain:** `harness/tests/partition_block.rs` → `croft_harness::partition` → the
      operating system.
    - **Wiring test:** `harness/tests/partition_block.rs::
      two_sockets_cannot_exchange_a_datagram_while_blocked_and_can_after` and
      `::a_block_left_by_a_killed_run_is_removed_by_clear`. Named behaviours and edges: before
      the block a datagram crosses in each direction (otherwise "cannot exchange" proves
      nothing); while blocked neither direction crosses within a stated wait; a third socket
      still reaches both (the block is of one pair, not of the host); after removal both
      directions cross again. The killed-run test starts a child process that installs the
      block and is killed with SIGKILL, so no destructor runs; it then reads the record file,
      calls `clear`, and asserts the two sockets can talk and the record file is gone. `clear`
      with nothing to clear succeeds and changes nothing. If the mechanism needs a privilege
      the gate does not have, these tests are `#[ignore]`d with a reason string that names
      the command that runs them, as `call-transport-iroh`'s live regression is, and
      `HARNESS.md` lists them as not gated; an ignored test is never counted as a pass
      anywhere in this plan.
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
      Pass 3 could not write it: the mechanism is the owner's choice. The part does not start
      until this line holds a real command and the host it runs on, and that edit to the plan
      takes the skill's gap-analysis step and Pass 3 on the changed part, since it adds a
      write to a host's network state.
    - **Validation:** broad, in the order of a write outside the repository: first the
      print-only mode, its output read against D5's notes; then one supervised run on the host
      it will run on, the host's rule list read before and after and both pasted into the
      Execution Log; then the killed-run test; only then MH.4b.
  - **MH.4b — partition and heal at T2.**
    - **Changes:** the `partition` and `heal` events executed by the T2 runner through MH.4a.
    - **Call chain:** `bin/croft-peer/tests/partition.rs` → `croft_harness::run_t2` → the block
      → the operating system → `GossipTransport`'s `NeighborDown` / `NeighborUp`
      (`transport.rs:253-257`).
    - **Wiring test:** `bin/croft-peer/tests/partition.rs::
      a_message_sent_on_one_side_is_absent_on_the_other_while_split`,
      `::neighbor_down_fires_on_both_sides_of_the_split` and
      `::a_message_sent_after_heal_arrives`. Each is a pair in one test: before the split a
      message crosses (so absence later is the block's doing), and the wait for absence is a
      stated multiple of the delivery time measured in that same run. `NeighborDown` and
      `NeighborUp` are read from each peer's own state lines, both peers by name, not inferred
      from the message's absence. The must-catch for the block itself: the same scenario with
      the block in print-only mode delivers the message, and the "absent while split"
      assertion fails by id.
    - **Depends on:** MH.4a, MH.3b-ii, M2.2c.
    - **Write-set:** `harness/src/t2.rs`; `bin/croft-peer/tests/partition.rs`; `HARNESS.md`.
    - **Risks:** "provably absent" is a negative: the test waits a stated bound longer than the
      measured delivery time and says so. Whether a message sent DURING the split arrives after
      heal is not asserted here: there is no queue today, and what gossip does with it is
      recorded as observed in `HARNESS.md`; asserting it is the delivery-engine plan's (its
      M1.5c). What the sender must make of that message is not open (spec alignment pass,
      2026-12-22, AL-14): a two-peer split leaves the sender with zero neighbours, and true-up
      decision 21 settles the case, "swarm empty: accepted, zero neighbours, nothing left the
      device, and the sender MUST treat it as not sent" (TU:102). So the `HARNESS.md` entry
      records today's behaviour as a requirement not yet met, with that line beside it, and
      not as a neutral observation; the check is invariant 10 of MH.2's table, owed by the
      delivery-engine plan's M1.4a. Evidence for this part's results (AL-52): `Modeled (rung
      A; real MLS, real iroh, loopback, one host; the harness makes the split)`. Whether the block can leave a relay reachable is D5's answer and the helpers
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
    `::a_deliberate_divergence_is_reported`. The divergence is planted through the rig, not by
    editing a report: the scenario runs clean at T1 and with a drop fault at T2 only
    (MH.3b-ii), and the comparison must name the client and the message id that differ, as a
    set difference of ids per client. Edges: the same messages in a different order on one
    client is reported as an order difference, not as agreement; an extra message at one tier
    is named; two equal runs report nothing; a report with a refused scenario on either side
    is not comparable and fails by name.
  - **Depends on:** M1.1c, M2.2c, MH.3b-ii (the planted divergence).
  - **Write-set:** `harness/src/compare.rs` with its `mod` line in `harness/src/lib.rs` (one
    unit); `bin/croft-peer/tests/tiers_agree.rs`.
  - **Risks:** T2 forms a real swarm, so this test takes `SwarmLock` (V12) inside its budget.
    The test lives in `croft-peer`'s package because only there can it find the binary (V22).
  - **Done when:** (1) B0 agrees across the tiers and a planted difference is named; (2) `cargo
    test -p croft-peer --test tiers_agree`.
  - **Validation:** narrow. Mutation step (see § Phases), on `harness/src/compare.rs`.
- [ ] **MH.6 The all-helpers-off library as a permanent CI gate (plan decision 34).** Every rung
  runs with every helper off on every change, from here on. Helper-on variants are added beside
  it in M5, never instead. A real `schedule:` trigger for the scale sweep. *Success:* the job is
  live on every pull request and has gone red once, on a library scenario that fails (watched
  through a pushed PR). *Gates:* M1.1.
  "Gate" is decision 34's word. What exists after this task is a check that runs on every pull
  request and turns red. It is not one of the three required checks of 2026-12-22 (V33), so
  nothing stops a merge over it. Whether it joins them once it exists is Open Question 10,
  the owner's.
  Reworded under the owner's answer to walk item P1-8 ("Accept all as recommended"; the answer
  is quoted in MH.2). The first draft's Success, "a change that makes the queue wait on a helper
  fails the gate", needs a queue and a helper, and neither exists at MH's Exit. That refusal is
  a must-catch like the invariants: the fixture is added to the library by the delivery-engine
  plan's part M1.3c-iii, beside the task that builds the offer loop, and the helper switch it
  turns by the helpers plan's M5 (its D7 names where the switch is set; its M5.1e sets it
  and watches this job go red). (Pass 2 found that hand-over one-sided; the delivery-engine
  plan has since written M1.3c-iii, which depends on this task and is watched red through a
  pushed PR there.) It is listed as owed in `HARNESS.md`'s table (M2.2c) until it lands. What
  the job asserts in between is Open Question 5, still open.
  Added by the spec alignment pass (2026-12-22, AL-50). That this path stays is not a
  question: "the no-helper path **MUST** stay exercised and real" (P1:495), direct carriage is
  "**first-class, not a degraded mode**" (P2:696), and the spec names what the path consists
  of, "it is always **D-self with P-none**, direct carriage, participant durability, and
  recipient-polls presence" (P2:842). This job is how croft keeps it exercised, whatever the
  phones measure; a measurement can change a default or a profile row and cannot retire the
  job. What stays the owner's is narrower: the interim assertion (Open Question 5) and
  whether the check is required (Open Question 10).
  New ground, labelled as such (same pass). Once the delivery-engine plan carries commits and
  reconciles history (its M1.11d and M1.13), a library scenario in which a member goes absent
  and returns, with every helper off, has another member retain and serve what the absent one
  missed. The spec says of exactly that path that "no-meer **phase-1** catch-up additionally
  requires some member to retain and serve the commit stream, a mechanism no experiment has
  exercised" (P2:2160). Under the owner's seal-late rule of 2026-12-22 (AL-5; MH.2's row 11)
  this is the path a held envelope depends on: the returning phone is handed the commits it
  missed before the messages, replays them in order (P2:2158), and only then can open the
  envelope that was sealed while it was away. So those scenarios do not re-earn an existing result; they are its
  first exercise. Each one is marked "new ground (P2:2160)" in the library's list in
  `HARNESS.md` by the task that adds it, its evidence tag says "first exercise" and never
  "re-earned", and a result that departs from what the spec expects of the path is filed
  through the spec-proposals plan, not absorbed as a test fix. No scenario of this plan's own
  Exit is one of them: today's code queues nothing, so `go-absent` and `return` lose what was
  sent meanwhile (V26).
  Split in two by Pass 2: the library and its job, then the scheduled sweep.
  - **MH.6a — the library and the `helpers-off` check.**
    - **Changes:** the library as a named list of scenarios with fixed seeds, run at T1 and,
      where a scenario has one, at T2; a named CI job that runs it. The library asserts the
      list it ran: a scenario that is refused (M1.1c's fourth state) or missing from the run
      fails the library, so an empty or wholly refused library cannot be green. The library
      ends by printing the harness's summary line with the names it ran (M1.1c), and the job's
      last step fails unless that line is in the output of each of its two commands with
      `failed` and `refused` empty: `cargo test` exits zero when a filter matches no test,
      which is the "ok with zero tests" shape § Grounding records. The job has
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
      go in the Execution Log. A second throwaway branch, in which the library's tests are
      `#[ignore]`d so that the commands run nothing and exit zero, also turns `helpers-off`
      red, on the summary-line step: that is the fixture for a check grading an empty set.
      The two red runs must be red on different steps, and the Execution Log names each step.
      Locally: `harness/tests/library.rs::
      the_library_ran_exactly_the_named_scenarios` and `::a_refused_scenario_fails_the_library`.
      The first compares the set of scenario names the report says ran and passed with a
      literal list in the test, written by hand and separate from the list the library
      iterates, so dropping a scenario from the library fails the test until a person edits
      the expectation too; it also fails on a name that ran twice. Further cases: an empty
      library fails; a library with one tolerated assertion passes and prints the task id
      that tolerates it; `library_t2.rs` carries the same named-set test for the T2 half.
    - **Depends on:** M1.1c, M2.2c; the library at this point is B0 only and grows with every
      later rung. Open Question 5 before the job's assertion is written.
    - **Write-set:** `harness/tests/library.rs` + `bin/croft-peer/tests/library_t2.rs` (one
      unit: the library's two entry points); `.github/workflows/ci.yml`; `HARNESS.md`.
    - **Risks:** the library's list in `HARNESS.md` has a column for the "new ground
      (P2:2160)" mark from this part on, empty for B0; `grep -n 'P2:2160' HARNESS.md` returns
      the column's heading line, so a later task has a place to put the mark and a reader can
      find every scenario that carries it. A red job on an inverted invariant proves the job is wired; it does not stop a
      merge, because `helpers-off` is not a required check (V33), and it does not prove that
      a helper dependency is caught. `HARNESS.md` says both until Open Question 10 is
      answered and the delivery-engine plan's fixture lands.
      "No relay contacted", if that is Open Question 5's answer, must be read from something
      the run observed (what each peer's endpoint reported), not from the `RelayMode::Disabled`
      the code asked for: croft's own rule is that a configured value is intent, not a signal.
      The helpers plan's M5.1c adds an endpoint-level signal and its D7 item (7) checks that
      this job reads it and not a dial card.
      What that observation is gets named when Open Question 5 is answered, and the edit takes
      the gap-analysis step and Pass 3 on the changed part before the assertion is written.
    - **Done when:** (1) a change that breaks a library scenario turns `helpers-off` red on its
      pull request with every helper off (today: no relay contacted, per Open Question 5's
      answer), and the red run's logs can be read from the run page; nothing stops the merge,
      since the job is not a required check (Open Question 10); (2) the three runs (red on a failing scenario, red on an empty
      run, green on `main`'s own push run after the merge), with URLs.
    - **Validation:** broad — the red runs are watched on GitHub and the uploaded per-peer logs
      and report are downloaded and opened once. The part is done when the green run on
      `main` is observed, not when the PR merges.
  - **MH.6b — the scheduled sweep.**
    - **Changes:** a workflow `sweep.yml` with `schedule:` and `workflow_dispatch`, workflow
      `permissions: contents: read`, `issues: write` on the one job that reports, a
      `timeout-minutes`, and actions pinned by commit. It runs the library with freshly drawn
      seeds and prints each seed. On failure it opens one issue carrying the seed and the
      re-run line, and comments on that issue if it is still open at the next failure. The
      issue is found by a fixed title, not by a label a person might remove. A
      `workflow_dispatch` input `dry_run` makes the reporting job print the title and body it
      would write and write nothing. The seed is read from `CROFT_HARNESS_SEED` and a value
      that does not parse fails the run; it never falls back to the fixed seed silently.
    - **Call chain:** `schedule` or `workflow_dispatch` → `sweep.yml` → the library with drawn
      seeds → on failure, the issue.
    - **Wiring test:** watched on GitHub, in this order, because a workflow can be started by
      hand only once its file is on `main` and a schedule fires only from `main`: (1) the PR
      merges; (2) a run started by hand with `dry_run` on a throwaway branch whose library is
      made to fail prints the issue it would open and opens none; (3) the same run without
      `dry_run` opens one issue, and the issue is read back: it carries the seed and a re-run
      line that, pasted, fails the same assertion; (4) a second such run comments on that
      issue and opens no second one; (5) a run by hand on `main` is green and writes nothing;
      (6) the first run GitHub starts from the schedule is observed, with its run id. The run
      URLs and the issue URL go in the Execution Log, the issue is closed and the throwaway
      branch deleted. Locally, before any of it: `harness/tests/library.rs::
      a_seed_from_the_environment_replaces_the_fixed_seed_and_is_printed` and
      `::an_unparseable_seed_fails_the_run`, written first.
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
      failure does not open a second; (2) the six steps above. Steps 1 to 5 can be done the day
      the PR merges; the part stays open in the Execution Log, marked "merged, not observed",
      until step 6.
    - **Validation:** broad, in the order of a write to an outside system: the dry run, then
      one supervised live write read back, then the schedule. Re-running a failed sweep is
      safe (it comments, it does not open a second issue).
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
    number with its reason; (2) the capture files committed under `ops/` and cited. "Named
    from evidence" means a pair of captures: the stall present with the suspected cause in
    place and absent with it removed, the same n in both, on the same host. A cause that only
    fits the captures is recorded as a hypothesis and the result is then the bound. Two
    things this pass noticed and did not verify, for the capture to test: `testing.rs:8`
    says `cargo test --workspace` runs test binaries in parallel, and whether cargo does so is
    to be read from cargo's own documentation first, since if it runs them one after another
    the endpoints "across several processes" came from somewhere else (a second session's
    gate on the same laptop, or endpoints that outlive their test); and a waiter that gives
    up after 240 s runs unlocked without saying so (V30), which would itself put two swarms
    on the host at once.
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
      function that takes the writer, a tag and the highest level to pass as parameters,
      installs a `tracing` subscriber over the writer once, and returns "already installed" as
      a value on a second call instead of aborting (Decided by agent 24).
      `tracing-subscriber` moves from a dev-dependency to a dependency (D6).
    - **Call chain:** `ffi/tests/logsink_pins.rs` → `croft_ffi::logsink::install(writer, …)` → the
      subscriber → `tracing::warn!` in `ffi/src/session.rs` (for example `open_sealed`, `:865`)
      → the writer.
    - **Wiring test:** a new test file, `ffi/tests/logsink_pins.rs`, which cargo builds as a
      binary and so a process of its own (Decided by agent 25): the existing
      `ffi/tests/tracing_pins.rs` scopes a capturing subscriber per test and must not share a
      process with a global one. The pins are
      `::a_refusal_reaches_the_writer_the_install_function_was_given`,
      `::a_warn_from_a_target_that_is_not_ours_reaches_it_too` (iroh's WARN line is the one
      E128 wants) and `::installing_twice_is_reported_and_does_not_abort`. A global subscriber
      can be set once per process, so the three share one installation, made through a
      `OnceLock` helper in the file, at level WARN, over a shared in-memory writer, and each
      test emits a line carrying a marker of its own and looks for that marker. Edges: a WARN
      and an ERROR arrive and a DEBUG with its own marker does not (the level is a boundary);
      each line carries the tag; the second install returns the "already installed" value,
      and a line emitted after it reaches the FIRST writer and not the second. With no sink
      installed the shared writer stays empty and every pin fails. The file's existing
      `every_refusal_warns` in `tracing_pins.rs` uses its own capturing layer and would stay
      green with no sink at all, so it is not the wiring test.
    - **Depends on:** D6.
    - **Write-set:** `ffi/src/logsink.rs` with its `mod` line in `ffi/src/lib.rs` (one unit);
      `ffi/tests/logsink_pins.rs`; `ffi/Cargo.toml` + `Cargo.lock` (one unit).
    - **Risks:** `tracing_pins.rs` is not edited and must stay green beside the new binary.
      A dependency moved into the shipped library needs its reason and the osv gate.
    - **Done when:** (1) a refusal at the FFI boundary, and a WARN from another crate, reach the
      writer the install function was given; (2) `cargo test -p croft-ffi --test logsink_pins`,
      and `cargo test -p croft-ffi --test tracing_pins` still green.
    - **Validation:** narrow.
  - **MH.8a-ii — the Android writer, the export, and `make logcat`.**
    - **Changes:** on Android, a writer over `__android_log_write` (D6) passed to MH.8a-i's
      install function; a uniffi export `installLogSink(tag, level)` that installs the sink
      with the platform's writer (standard error off Android), so either app can call it with
      its own tag: the calling app passes `ing.croft.call`, which `make logcat` filters today,
      and the social app `croft.social`, which its runbook filters today (Decided by agent
      24); `make logcat` gains `croft.social:V`.
    - **Call chain:** an app's start → the generated Kotlin `installLogSink()` →
      `croft_ffi::logsink` → on Android the liblog writer → logcat.
    - **Wiring test:** `ffi/kotlin/src/test/kotlin/WiringTest.kt`, a new test that the generated
      call exists, succeeds, and reports "already installed" on a second call (`make
      bindings`), and that a level name it does not know is refused with the name in the
      reason; the on-device halves are MH.8b and MH.8c. The new line of the `logcat` target is
      checked by reading `make -n logcat`, which prints the command and runs nothing.
    - **Depends on:** MH.8a-i.
    - **Write-set:** `ffi/src/logsink.rs` + `ffi/src/android.rs` (one unit: the export and the
      writer it selects on Android); `ffi/kotlin/src/test/kotlin/WiringTest.kt`; `Makefile`.
    - **Risks:** the existing JNI hook is bound to the calling app's package (V14), which is why
      the entry is a uniffi export and not a second JNI symbol. The Android writer cannot be
      run on the host: `make ffi-android` proves it links, and only the device runs prove a
      line arrives.
    - **Done when:** (1) the generated Kotlin can install the sink twice without a crash; (2)
      `make bindings`, `make ffi-android`, and `make shell-apple`, since the export is on the
      one cdylib the Swift bindings are generated from; then `make gate`.
    - **Validation:** moderate.
  - **MH.8b — the social app calls it, with the counters, on a phone.**
    - **Changes:** the social app installs the sink at start and logs its state changes; the
      wake and battery counters D7 mapped.
    - **Call chain:** `android/social/.../SocialActivity.kt` → the install call → MH.8a.
    - **Wiring test:** a JVM test, `android/social/src/test/java/ing/croft/social/LogSinkTest.kt`,
      written first, that start-up installs the sink once with the tag `croft.social`, and
      that the surface logs every refusal it renders: the test walks the refusals the existing
      `SocialJourneyTest.kt` provokes and compares the set rendered with the set logged, as
      sets. And the device run: `make logcat` on the Samsung shows a refusal and a
      state change of the social app.
    - **Depends on:** MH.8a-ii, D7; Open Question 6, and, if its answer is to wait for the
      rebuilt app, the social-app plan's A1c-i and no later part (see Risks).
    - **Write-set:** `android/social/src/main/java/ing/croft/social/SocialActivity.kt`;
      `android/social/src/test/java/ing/croft/social/LogSinkTest.kt`;
      `ops/RUNBOOK-s2-two-device-sealed-chat.md`.
    - **Risks:** the social-app plan rebuilds `android/social` in place (parent decision 45), so
      the file this part edits may not exist in this form; which plan lands first is Open
      Question 6. The part of the rebuild this one can need is that plan's A1c-i, the last A1
      part that edits `SocialActivity.kt`; a wait for the whole rebuild would be a circle,
      because the delivery-engine plan's M2.6 gates on MH.8 and on the social-app plan's A3.
      Counters that need MR's method wait for it. The family's ownership rule for
      `android/social` applies: "The social-app plan owns layout, wording and composables. The
      sibling task owns the engine call, the FFI surface and the journey test. Where both touch
      one Kotlin file, the sibling's wiring lands first and the social-app task follows." Here
      the sibling's share is the install call and the logging of state changes; no layout or
      wording changes in this part.
    - **Done when:** (1) every refusal and state change of the social app is visible in `make
      logcat` on the Samsung; (2) `cd android && ./gradlew :social:testDebugUnitTest`, and the
      device run recorded in the runbook. The device run names the lines it looks for before
      it starts: one refusal provoked on purpose (a send refused, the case
      `SocialJourneyTest.kt:90` drives) and one state change (a group selected), each found
      by its text and the `croft.social` tag, and the same `make logcat` on the build before
      this part shows neither.
    - **Validation:** broad — device run under a TESTBED claim and a device-queue seat. The
      social app is a separate package, so the calling app and its data are not touched; the
      run confirms that with the fingerprint step the S2 runbook already has.
  - **MH.8c — the calling app installs the same sink (E128's own subject).** (Pass 2.)
    [device: android=samsung]
    - **Changes:** the calling app calls the export of MH.8a-ii at start, beside its existing
      `CroftAndroid.installContext` call; a `CHANGELOG.md` `[Unreleased]` entry, because the
      calling app is what a consumer runs; the E128 paragraph of the call runbook gains a dated
      line saying the sink exists and how to read it.
    - **Call chain:** `android/app/src/main/java/ing/croft/call/MainViewModel.kt` (`:37`, where
      `installContext` is called today) → the generated `installLogSink("ing.croft.call", level)` → MH.8a-ii → logcat
      under the tag `make logcat` already filters (`ing.croft.call:V`, `Makefile:52-53`). The
      level, and whether release builds make the call at all, are Open Question 9's answer.
    - **Wiring test:** a JVM test, `android/app/src/test/java/ing/croft/call/LogSinkTest.kt`,
      written first, that start-up calls the install exactly once with the tag
      `ing.croft.call` and the level Open Question 9 fixed, and, if the answer is "debug
      builds only", that a release configuration does not call it. And the device run: on the Samsung, `make logcat` shows a line from a Rust `tracing`
      event of the calling app (the camp's own WARN or DEBUG line), where today it shows none.
    - **Depends on:** MH.8a-ii; Open Question 9 (which builds carry the sink, and at what
      level).
    - **Write-set:** `android/app/src/main/java/ing/croft/call/MainViewModel.kt` +
      `android/app/src/test/java/ing/croft/call/LogSinkTest.kt` (one unit); `CHANGELOG.md`;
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
      Re-sign-in is step 0 of any calling-app run, and the build is installed over the same
      signing key as the one on the phone, never over the released APK: a reinstall across
      keys clears the app's data and the phone's identity (`CroftC/.claude/TESTBED.md`
      § Devices). The run reads the log at the level Open Question 9 allowed and records
      whether a relay address or an endpoint id appeared in it, since that is what the owner
      was asked about.
- [ ] **M2.2 A headless chat peer** (id kept). *Probe:* a `bin/croft-peer` on the `Link` +
  `ChatSession` surfaces (not `croft-arc`), driven by the M1.1 scenario export, reporting states
  as JSON lines, with per-peer logs and a seven-peer orchestrator. It is also the extra client of
  the M3 ring (plan decision 27). *Success:* two peers run B0 over loopback with
  `RelayMode::Disabled`; "`Verified` at loopback grade (rung A; real MLS over real iroh, one
  host, nothing stood in; the relay and real-NAT path, X1, still owed)". Reworded by the spec
  alignment pass (2026-12-22, AL-52) from `Verified (rung A; real MLS, real iroh, loopback,
  one host)`: the spec grades a loopback run `Modeled` (P2:824, P2:1301) and uses "`Verified`
  at **loopback grade**" for one shape only, real cryptography over a real connection
  (P2:1920). B0 between two `croft-peer` processes is that shape. The T2 results the harness
  shapes are not: the faults of MH.3b-ii, the split of MH.4b and the comparison of MH.5 are
  `Modeled`.
  *Gates:* M1.1.
  - **M2.2a — the binary, two peers, B0 over loopback.**
    - **Changes:** a workspace crate `bin/croft-peer`: reads a scenario export and its own peer
      name, opens a `Session`, starts a `GossipTransport`, performs its events, prints states as
      JSON lines. Its command surface is one file, `bin/croft-peer/src/args.rs` (the shape
      `croft-arc` uses, V22), which is the file the delivery-engine plan's M1.7a-ii adds its
      subcommand to. It depends on `croft-harness` for the scenario value; the harness does not
      depend back. `ci.yml` gains its clippy and fmt steps.
    - **Call chain:** `bin/croft-peer/tests/b0_loopback.rs` → two `croft-peer` processes →
      `croft_peer::run` → `Session` (`ffi/src/session.rs:76`) and `GossipTransport::start`
      (`ports/transport-iroh/src/transport.rs:118`, `RelayMode::Disabled` at `:191`).
    - **Wiring test:** `bin/croft-peer/tests/b0_loopback.rs::
      two_processes_exchange_one_sealed_message`, holding `SwarmLock`, written first (RED: no
      binary). It asserts, from the two processes' own output, that the reader printed the
      message body the test chose (a literal with a random suffix drawn in the test, so a
      line left over from an earlier run cannot satisfy it), that both exited zero, and that
      neither reported a relay. Edges in the same file: a peer given a scenario that does
      not name it exits non-zero with the name in the message; a peer given an export it
      cannot parse exits non-zero and opens no store; the test fails itself, with both peers'
      output printed, when its lock budget is passed.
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
      offer loop both the phone and this binary share; the driver is its M1.3c-i) and moves
      `croft-peer` onto it (its M1.3c-ii, whose peer-binary test lands in this binary's
      tests); that plan
      owns that edit and its own open question on it. The state-line contract of M2.2b is what
      must survive the move. The peer is fixed at `RelayMode::Disabled`; a relay-on variant is
      the helpers plan's M5.1e, which edits this binary then. This is the first long holder of
      `SwarmLock` the plan adds (V21): the test states its 60 s budget and fails past it, and
      D10's answer decides whether the T2 tests stay in `cargo test --workspace`.
    - **Done when:** (1) two processes on one host run B0 with no relay contacted; (2) `cargo
      test -p croft-peer --test b0_loopback`, with the measured time the test held the lock
      recorded in the Execution Log, alone and under `make gate`; evidence "`Verified` at
      loopback grade (rung A; real MLS over real iroh, one host, nothing stood in; the relay
      and real-NAT path, X1, still owed)" (AL-52; the rule is in this plan's header).
    - **Validation:** moderate — run the two processes by hand once and read both logs.
  - **M2.2b — per-peer logs and the JSON-lines contract.**
    - **Changes:** one log file per peer; the state lines' fields fixed and pinned.
    - **Call chain:** `bin/croft-peer/tests/state_lines.rs` → `croft-peer` → `croft_peer::report`.
    - **Wiring test:** `bin/croft-peer/tests/state_lines.rs::
      every_state_change_is_one_parseable_line`. The pin is of the contract, not of "it
      parses": each line's set of field names equals a literal list in the test, per kind of
      line; the kinds seen in a B0 run equal a literal set (started, neighbour up, sent,
      received, read, exited, as the part fixes them); a line of an unknown kind or with a
      missing field fails the parse by name. Each line carries the peer's name, a sequence
      number and the scenario's event index, which is what lets a failed run be put in order
      across peers. The per-peer log file holds the peer's `tracing` output at DEBUG and is
      separate from the state lines on standard output; the test asserts both exist and that
      the log holds no WARN line for a clean B0.
    - **Depends on:** M2.2a.
    - **Write-set:** `bin/croft-peer/src/report.rs` with its `mod` line in
      `bin/croft-peer/src/lib.rs` (one unit); `bin/croft-peer/tests/state_lines.rs`.
    - **Risks:** the line format is read by the T2 runner and by people; a change is a contract
      change and is pinned for that reason. The delivery-engine plan's M1.7a-ii adds a subcommand to
      this binary (`verify_integrity` and the diagnostics export); the command surface is
      `bin/croft-peer/src/args.rs`, created in M2.2a, and M1.7a-ii's write-set names it (since that
      plan's reconcile of 2026-12-22).
    - **Done when:** (1) a run leaves one log per peer and every line parses; (2) `cargo test -p
      croft-peer --test state_lines`.
    - **Validation:** narrow.
  - **M2.2c — the orchestrator and the T2 runner.** (The first draft's heading said "seven
    peers". Scoped by Pass 2, Decided by agent 10, on the principle of the owner's answer to
    P1-8: seven peers cannot form one group on today's code, because an invite drops the Add
    commit and members already seated never advance (V19); the fix is the delivery-engine
    plan's M1.11, which is gated on this plan's Exit. So the orchestrator takes N from the
    scenario, this part proves it at the group size today's code forms, two, and "seven peers
    in one group at T2" is added by the delivery-engine plan in the task that carries commits
    (its M1.11f writes the `seven-form` scenario once M1.11e hands the Add commit on, and its
    M1.5b re-runs it). This plan runs no seven-peer scenario at any level, sealed or
    unsealed: there is no unsealed frame kind. It is listed for that plan.)
    - **Changes:** `croft_harness::run_t2` takes the path of the `croft-peer` binary, starts N
      processes from one scenario, hands out dial cards, collects the JSON lines into the same
      `Report` T1 produces, and ends every child it started, on success, on panic and on
      timeout. Each peer also exits by itself when its control pipe (standard input) closes,
      which is what covers the orchestrator being killed outright, where no destructor runs
      (Decided by agent 26). A child that exits non-zero, a state line cut short, or a run
      that passes its deadline fails the run by the peer's name; none is skipped. A scenario asking for a group larger than the code can form is refused by name
      with the reason (D9's fixture), the same honest refusal as an unexecutable event.
      `HARNESS.md` gains the T2 section, the table of owed invariants and fixtures (MH.2), the
      rule for a failure that does not repeat, and what a seed reproduces at each tier. The T2
      section states what T2 cannot claim (spec alignment pass, AL-52): it is several
      processes on one host over loopback, so it proves nothing about the relay or the
      real-NAT path, which the spec itself lists as "**not** yet proven over the **relay +
      holepunch (real-NAT)** path" (P2:1678, X1).
    - **Call chain:** `bin/croft-peer/tests/t2_b0.rs` → `croft_harness::run_t2(env!(
      "CARGO_BIN_EXE_croft-peer"), …)` → N × `croft-peer`. The test lives in `croft-peer`'s
      package because cargo gives a test the path of its own package's binary only (V22); a
      test in `croft-harness` would find no binary, or a stale one in `target/`, which is a
      false-green shape.
    - **Wiring test:** `bin/croft-peer/tests/t2_b0.rs::
      two_peers_form_one_group_and_both_read_one_message`,
      `::a_group_larger_than_the_code_can_form_is_refused_by_name` and
      `::no_peer_process_outlives_a_run_that_is_killed_midway`. Named behaviours and edges.
      The first asserts the same literal end state M1.1a's test does, read from both peers.
      The refusal: a scenario of two is run, one of three is refused before any process
      starts, with the reason and the report state `refused` (the boundary is D9's number,
      held as one constant with D9's fixture beside it; if D9 finds three can form, the
      constant and this test change with the plan). The kill test runs the orchestrator in a
      child process (a subcommand of `croft-peer`, in `args.rs`), reads the peers' pids from
      its output, kills the orchestrator with SIGKILL, and asserts for the SET of pids that
      none is alive within a stated bound; its pair, a run left to finish, also leaves none.
      Two more cases: a peer that exits non-zero midway fails the run by that peer's name and
      the other peer is ended; a run past its deadline fails with both peers' log paths
      printed.
    - **Depends on:** M2.2b, M1.1c, D9.
    - **Write-set:** `harness/src/t2.rs` with its `mod` line in `harness/src/lib.rs` (one unit);
      `bin/croft-peer/tests/t2_b0.rs`; `HARNESS.md`.
    - **Risks:** every T2 test holds `SwarmLock` inside a 60 s budget (V21); an orphaned peer
      keeps its endpoint live, which is the condition of the stall (V12), so the kill-midway
      test is not optional. The endpoint stall itself is MH.7's.
      "The extra client of the M3 ring" (parent decision 27) needs one persona on several
      clients, which is M3's work, not this part's. T2 is several processes on ONE host; this
      plan provides no "T2 across two networks", so two networks means T3 or a mechanism no
      task here builds (the helpers plan's M5.1e now reads so: its T2 variant is two peers
      with the direct path blocked and the relay reachable, on MH.4's block).
    - **Done when:** (1) two peers on one host, started by the orchestrator, exchange a message
      and the report matches T1's shape; a larger group is refused with its reason; a killed
      run leaves no peer process; (2) `cargo test -p croft-peer --test t2_b0`, then the second
      checkpoint of § Phases.
    - **Validation:** moderate — one run by hand with the orchestrator interrupted from the
      keyboard, then `pgrep -fl croft-peer` read: no process left.
- [ ] **Close-out (always last).**
  - **Changes:** the Outcome Summary and Status of this plan; `HARNESS.md` read end to end
    against what each tier actually ran, its table of owed invariants and fixtures compared
    with what the delivery-engine and helpers plans carry by task id; deferred work filed in
    croft `TODO.md`; E128 checked off in croft `TODO.md:55` and discovery
    `alpha/ROADMAP_TODO.md` only if MH.8c ran, and otherwise left open with the calling-app half
    named; one tooling line in
    `CHANGELOG.md`; the State cell for this plan in the parent's table of the family updated
    (a discovery PR); the worktree `worktrees/test-rig` removed after the last merge;
    Discoveries, each answering "which pass should have caught this?". The close-out lists
    every part that did not run, with the owner question or the other plan it waited on
    (MH.4a and MH.4b, MH.6a, MH.8b, MH.8c, M1.2c are the candidates), and files each in croft
    `TODO.md` with its part id. A part of § Exit that did not run means § Exit does not hold,
    and the Status then says which clause is open, never COMPLETE: of the stepped-over
    candidates, MH.4 and MH.6a are in § Exit, and MH.8b, MH.8c and M1.2c are not.
  - **Depends on:** every task above.
  - **Write-set:** this plan; `TODO.md`; `CHANGELOG.md` (the discovery row lands by its own
    PR). `HARNESS.md` is read here, not written: a sentence found wrong is corrected in a
    commit of its own that names the part that left it wrong.
  - **Done when:** (1) § Exit below holds, read against the Execution Log and not from memory;
    (2) `make gate` green on `main` after the last merge, and the `helpers-off` job green on
    that same push-to-main run.
  - **Validation:** narrow.

**Exit.** Every fault has a must-catch and a must-pass scenario; so does each invariant that
can be checked against the code that exists at that point, which is two of five (no duplicate
delivery, fold determinism), and `HARNESS.md` lists the other three as owed with the task that
adds each (MH.2's table); the helpers-off check is live and has gone red once on a failing
library scenario and once on a run that executed nothing; B0 at T1 and T2 with compared end
states; a real split of two peers, healed (MH.4); the stall diagnosed or bounded; a
`HARNESS.md` in croft saying what each tier can and cannot prove. Red means red on a pull
request. For `gate`, `core-purity` and `ports-and-ffi` that is a required check: a red run
blocks the merge (the repository's admin can override) (V33, Open Question 8). For
`helpers-off` nothing stops a merge over it (Open Question 10). ("Refused" is kept in
this plan for the report state of M1.1c and for what a lint or a runner does; the earlier
wording used it here for a red check as well.) Every
T2 result at this Exit is at the group size today's code can form, two members (V19, D9): the
orchestrator, the faults, the split and the tier comparison are all proven at two peers. A
group of seven, the 4|3 split and any scenario that needs more than two members in one group
arrive with the delivery-engine plan's M1.11 (the scenarios at its M1.11f, re-run with
sealed traffic by its M1.5b and M1.5c), in that plan (Decided by agent 10). `Modeled (rung A for the seal,
rung B for the carriage)` at T1. At T2, as the tasks state since the spec alignment pass of
2026-12-22 (AL-52): B0 between two real peers is "`Verified` at loopback grade (rung A; real
MLS over real iroh, one host, nothing stood in)", and the faults, the split and the tier
comparison are `Modeled (rung A; real MLS, real iroh, loopback, one host; the harness shapes
the run)`. No result at this Exit claims the relay or the real-NAT path (X1, P2:1678). The
owed table in `HARNESS.md` has thirteen rows at this Exit, two present (invariants 1 and 2)
and eleven owed, each with its task and its spec clause (MH.2).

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
   Narrowed by the spec alignment pass (2026-12-22, AL-50). What "every helper off" means is
   not open: the spec names the cell, "**Every cell has a named no-helper fallback** ... it
   is always **D-self with P-none**, direct carriage, participant durability, and
   recipient-polls presence" (P2:842). "No relay contacted" asserts the carriage part of
   that and nothing else: the relay is one of the six helper roles the spec lists
   (P2:111-121), and durability and presence cannot be asserted until the queue exists. So
   the question left for you is only the interim: until the queue exists, does the job
   assert the carriage half alone and say so in `HARNESS.md`, with the other halves listed
   as owed? The path itself staying exercised is the spec's MUST (P1:495), not a choice.
6. **PHASE-GATED (before MH.8b).** MH.8b edits `android/social`, which the social-app plan
   rebuilds in place. Does tracing land in today's dev surface first, or wait and land in the
   rebuilt app's first task?
7. **ADVISORY.** No task builds a T3 runner. M1.1d says the export is "the same value the T2 and
   T3 runners take", and the Approach names T3 as the registered phones plus laptop peers, but
   how a scenario drives a phone is not known (D8). After D8 the task is added here or handed by
   id to the plan whose first phone run needs it. Pass 2 found nothing that settles it.
8. **ANSWERED 2026-12-22 (was PHASE-GATED, before M1.2a merges; one question for the whole
   family, put once by the main session; the release-path plan carries it as its Q3).** The
   owner, verbatim: "sure, I'm fine w/ turning on branch protection, but it's just us for now
   so it's not a huge deal". Applied as the main session read it: protection is on for croft
   `main` with the code checks required (`gate`, `core-purity`, `ports-and-ffi`), the
   security scans and the macOS job left advisory, admins not enforced (V33). `helpers-off`
   was in the question as put and is not on the required list; that remainder is Open
   Question 10. The question as it was put: croft `main` has no branch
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
10. **ADVISORY (added by the cross-plan reconcile, 2026-12-22; wanted when MH.6a's green run
    on `main` is observed, and no part waits on it).** The owner's answer to Open Question 8
    made three checks required. The question had also named `helpers-off`, "once it exists",
    and parent decision 34 calls that library a "permanent CI gate". When the job is live on
    `main`, does it join the required checks, or stay a check that turns red and blocks
    nothing? *Why it is yours:* it changes what can merge into your repository. Until it is
    answered this plan words `helpers-off` as not required. Beside the choice (spec
    alignment pass, 2026-12-22, AL-50): the spec says "the no-helper path **MUST** stay
    exercised and real" (P1:495). The job running on every pull request is what exercises
    it; whether a red run also blocks is still yours.

Decided by agent (yours to override):

1. The scenario export is JSON, not TOML, because `serde_json` is already in the lockfile, the
   peer reports JSON lines, and one format is less to keep in step than two.
2. The scenario format declares all thirteen events from the start; a runner refuses, by name, an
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
   plan's M1.3c (the driver at its M1.3c-i, the move at its M1.3c-ii), and both plans say
   both halves.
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
    M1.11, the scenarios at its M1.11f) or the task that uses the block (its M1.5c). Because: an invite drops the Add commit,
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

Added by Pass 3, 2026-12-21:

22. Beside the 60 s per test of item 15, the lock-holding tests of one test binary together
    hold `SwarmLock` for at most 180 s, so the eight fault tests are planned at 20 s each. If
    the measured sum for any binary passes 180 s, or the measured sum of every holder under
    `make gate` passes 240 s, the T2 tests move to a serial CI job of their own with a local
    command equal to it, and that change to `ci.yml` and `Makefile` is written into M2.2a
    before it is made. Because a waiter gives up after 240 s and then runs unlocked without
    saying so, and a test cannot ask whether it holds the lock (V30); `testing.rs` is still
    not changed by this plan.
23. A fault schedule is refused at T1 until MH.3b-i, and from that part on the T1 carriage
    passes its frames through the same fault layer T2 uses. Because the layer is written over
    a list of frames, which is what the T1 carriage is, and one layer at both tiers is what
    lets MH.5 compare them; before the layer exists, running a faulted scenario with the
    faults left out would be a silent skip.
24. The sink's install call takes the tag and the level from the app. The calling app passes
    `ing.croft.call` and the social app `croft.social`. Because both tags are the ones the
    existing `make logcat` and the S2 runbook already filter, so no reader's command changes;
    which level the calling app passes is the owner's (Open Question 9).
25. The sink's pins live in a new test file, `ffi/tests/logsink_pins.rs`, and share one
    installation. Because a global subscriber is set once per process and the existing
    `tracing_pins.rs` must not share a process with one.
26. Each peer exits when its control pipe closes, and the orchestrator also ends its children
    when it is dropped. Because a killed orchestrator runs no destructor, and an orphaned
    peer keeps a live endpoint, the condition of the stall (V12).
27. The links to `HARNESS.md` from `README.md` and `CLAUDE.md` are written by M1.1e, not
    M1.1a, and the close-out's write-set names `CHANGELOG.md` and reads `HARNESS.md` without
    writing it. Because M1.1a's lines pointed at a file one PR before it existed, and the
    close-out listed a change it had no write-set entry for.
28. Mutation testing runs on six parts (M1.1b, M1.1c, M1.2b, MH.2, MH.3b-i, MH.5) as an audit
    after each part's commit, not as a CI check. Because those are the parts with branching
    logic, and the global rule is an audit per module, not a gate.
29. Phase 0's reading tasks that Pass 3 could answer were answered in the pass (D1, D4, D10,
    D11; D5 and D6 in part), as the pass's own verification, the way Pass 1 and Pass 2 read
    code for V1 to V25. Nothing was built or run, so the owner's answer to P1-1 ("building
    waits") is untouched: D2, D3 and D9 still wait on ACCEPTED.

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

### Pass 3: Quality Gates — 2026-12-21
Run by a fresh agent (general-purpose, model fable) that did not write the plan; edits re-checked and committed by the main session.
Deliverable: a three-tier test rig in croft (`croft-harness`, `croft-peer`, `HARNESS.md`, a `helpers-off` CI check and a scheduled sweep) whose every fault, invariant and check has a fixture it catches and one it passes; done-when is observed as § Exit read against the Execution Log, with `make gate` and `helpers-off` green on `main`'s own push run and the red runs' URLs recorded. Spot-check: croft worktree HEAD `c0c34c9`, `origin/main` `a5a154f` (`git rev-parse`, unchanged since Pass 2; `git diff --stat origin/main HEAD` is nine files under `plans/`); `bin/` still holds only `croft-arc`, no `harness/`, no `HARNESS.md`, `docs/adr` 0001 to 0004; `Makefile:73-77`, `ci.yml` jobs and the `ci.yml:88-91` note, `testing.rs:44-111`, `transport.rs:112-193`, `session.rs:812-866`, `ffi/Cargo.toml:20, 57, 67-69`, `tracing_pins.rs:50-90`, `core/call-core/clippy.toml`, `CISS/src/clock.rs`, the iroh-gossip 0.101.0 source, and the delivery-engine plan's working copy (uncommitted edits by its own pass) for the hand-over ids. Read-only commands dry-run: `gh api repos/CroftCommunity/croft/branches/main/protection` (404 "Branch not protected") and `…/rulesets` (`[]`), so V20 still holds; `grep -rn 'GossipTransport::start' ffi/src bin` (one hit today, `ffi/src/link.rs:108`, the baseline for MH.3a-ii's check); `make -n logcat` (prints the one `adb logcat` line, the baseline for MH.8a-ii); `grep -n -i measured docs/PLATFORM-POSTURE.md` (no Measured table yet); `cargo mutants --help` (27.1.0; `--file` and `--package` exist). Nothing was built, and no test, clippy, gradle or adb command was run.
**TDD ordering:**
- No part said in which order its work is done, and only M1.1a said its test is RED first. One five-step rule now stands at the head of § Phases (tests first; the failure watched on the test's own assertion, a compile error not counting; code; the part's command, `make gate`, then the clippy and fmt lines; commit), and it states once that every part leaves `make gate` green.
- `make gate` runs no clippy and no fmt (V32), so a part could pass the declared gate and arrive red in `core-purity` or `ports-and-ffi`. § Delivery shape now has each part run the `ci.yml` lines of the crates it touched before pushing.
- M1.2a's two traits had no test before them; a pin for the mock clock and the seeded source is named. MH.3a's new pin is stated RED first with its reason. MH.6b's seed-from-environment change had no local test; two are named.
- The order of work was stated once already (§ Phases) and is now said to be the one statement; MH.1 and MH.5 gained the dependencies their tests already needed (M1.1c; MH.3b-ii).
- Named behaviours and boundary cases added to every part that had only a test name: M1.1a, M1.1b, M1.1c, M1.1d, M1.2b, MH.1, MH.2, MH.3a, MH.3a-ii, MH.3b-i, MH.3b-ii, MH.4a, MH.4b, MH.5, MH.6a, MH.8a-i, MH.8a-ii, MH.8b, MH.8c, M2.2a, M2.2b, M2.2c.
**Tests that can fail:**
- The "refused" state. It was a name with one test. It now has a summary line, a rule that a report with a refused scenario is not green, no assertion rows for a scenario that never ran, a refusal that happens before any store is opened, and the checker not called for it. The Exit used "refused" for a red CI check as well; that use is reworded to "gone red".
- The helpers-off check. Its job could be green having run nothing, because `cargo test` exits zero when no test matches. The job's last step now requires the harness's own summary line, and a second watched refusal is added: a throwaway branch whose library tests are ignored must turn the job red on that step. The named-set test compares against a hand-written list, not the list the library iterates.
- Must-catch by id. The rule is now a set comparison (failed ids equal the one expected; passed ids equal all the others, set-up included, set-up being a reported step), and every must-catch reaches its checker through the runner. MH.2's two invariants cannot be violated by today's code (V27: the session declines a duplicate), so their must-catch fixtures are a stand-in client run through `run_t1`, their must-pass the real session; the registry runs every registered invariant's fixtures itself, so an invariant another plan adds is exercised without that plan remembering to.
- The seed re-run. B0 has nothing for a seed to change, so the test could pass with the seed ignored. It now uses two sends in flight with a seeded delivery order, requires both a failing and a passing seed to exist, and re-runs from the seed parsed out of the printed line.
- M1.1a's "runs twice to the same end state" passed against a runner that delivers nothing; it now asserts a literal end state. M1.2b's "under a second" was a wall-clock threshold; it asserts no real sleep. MH.5's divergence is planted by a T2-only drop fault, not by editing a report. MH.4b's absence is paired with a crossing before the split and a print-only run of the block. MH.8a-i's pins moved to a process of their own with markers and a level boundary. MH.3a's stand-in refuses a short key as the transport does.
- D3 could have mistaken a duplicate for a stale seal: both return `Ok(false)` (V27). Each seal is offered once.
- A mutation step is added for six parts, with the command and the scratch-worktree rule.
**Observability:**
- A logging paragraph at the head of § Phases: DEBUG for a step, WARN for a refusal, no WARN on a clean run (the rule `tracing_pins.rs` already pins); named lines for the runner, the fault layer, the orchestrator and the block; `croft-peer`'s per-peer log; state lines carry the peer, a sequence number and the event index.
- MH.3b-ii's must-catches read the fault's own log line, so a frame the swarm lost by itself is not counted as a caught fault.
**Debugging readiness:**
- Three checkpoints (after M1.1d, M2.2c, MH.6a), each a command with its output in the Execution Log. A part stepped over for an unanswered owner question is recorded as waiting and the close-out names it; the close-out no longer reads as complete if a clause of § Exit did not run.
- M2.2c fails a run by peer name on a non-zero exit, a cut line or a deadline, and peers exit when their control pipe closes.
**Validation calibration:**
- MH.6b writes to GitHub (issues): now a dry run, one supervised write read back, then the schedule, in the order GitHub allows (the file must be on `main` first), and the part stays "merged, not observed" until the first scheduled run id. MH.6a is done at the green run on `main`.
- MH.4a writes to a host's network state: print-only mode, one supervised run with the rule list before and after, the killed-run test, then MH.4b. Its verification command cannot be written before Open Question 1; the part may not start until it is, and that edit is re-gated.
- MH.8a-ii gained `make shell-apple` (the export is on the cdylib the Swift bindings come from). M1.1a's validation asked for a re-run line that does not exist until M1.1c; corrected.
**Concurrency honesty:**
- Map confirmed sequential; its stated reason was wrong for MH.8 and MH.3a and is corrected (one worktree and branch, shared `Cargo.lock`). One candidate flagged and not taken: MH.8's parts beside the harness parts.
**Discovery (if Phase 0 exists):**
- Resolved by reading: D1 (V26; the list has thirteen events, not fourteen, corrected in three places), D4 (V28), D10 (V30, as an estimate), D11 (V29). Read in part: D5, D6 (V31). Not resolvable: D7 (no MR table exists). Left to run: D2, D3, D9, D8. Every task keeps a disposition.
- D10's reading changed a decision: the 60 s budget per test does not protect a binary of eight tests from the 240 s wait limit (Decided by agent 22).
**Coherence:**
- Hedges closed: `serde_json` "if not already a dependency" (it arrives in M1.1c); "one ADR or two"; "how is settled when the test is written" (MH.8a-i); "whichever tag MH.8a-ii fixed"; "if D11's answer needs a row"; the unnamed test files of MH.8b and MH.8c. Left as stated conditions, not hedges: MH.7's bound, MH.4a's command, D2's clean-up part.
- Superseded text replaced: the "one-sided hand-over" notes in MH.2 and MH.6 (the delivery-engine plan now has M1.7c, M1.3c-iii and M1.11f in its working copy); the Concurrency reason; the Exit's "refused".
- Answers to the risk targets: (1) M1.1a and M2.2a stay at three units; (2) every T2 Done-when says two; (3) no line says a red check stops a merge; (4) the hand-overs now have receiving parts, and the registry self-test is the second guard; (5) and (6) as above; (7) the close-out now says what it reports when MH.8b or MH.8c never runs; (8) unchanged, a stated risk; (9) Open Question 7.
**Documentation impact:**
- Every listed file has a part. Two mismatches fixed: M1.1a's README and CLAUDE lines linked a file M1.1e creates (the links move to M1.1e); the close-out changed `CHANGELOG.md` with no write-set entry. The S2 runbook's tag does not change (Decided by agent 24).
**For other plans (not edited here):** the delivery-engine plan's M1.11f, M1.7c and M1.3c-iii should say their fixtures are run by this plan's registry self-test; its T1 scenarios with faults are refused until MH.3b-i. The parent's count of events, if it has one, should read thirteen.
**Confirmed ready:** yes, to start when the parent is ACCEPTED. No BLOCKING owner question is open. PHASE-GATED, each with the part it gates: Open Question 1 (MH.4a, and so MH.4b), 5 (MH.6a's assertion), 6 (MH.8b), 8 (before M1.2a merges; one question for the family, asked 2026-12-21 and not yet answered), 9 (MH.8c). ADVISORY: 3, 4, 7. Decided by agent 22 to 29 are open to override.

### Pass 3: Quality Gates, cross-plan reconcile — 2026-12-22
Run by a fresh agent with no prior context, under the main session's reconcile brief; this file only, no git write, nothing built or run. Sources: every "for other plans" and Pass 3 bullet of `worktrees/drystone-apply/ROADMAP-DECISIONS.md`, its "Pass 2, carried items", its closing State section and the owner answers of 2026-12-22; the newest Pass 3 entry of each sibling. Each item was re-read against the sibling's text as it reads now and against this file. Two read-only commands were run: `gh api repos/CroftCommunity/croft/branches/main/protection` and `…/rulesets` (V33).

**Found:**
- Owner decision, 2026-12-22: branch protection is on for croft `main`, with `gate`, `core-purity` and `ports-and-ffi` required and admins not enforced. Open Question 8 asked exactly this, and seven places here said a red check stops nothing. `helpers-off` was named in the question and is not on the required list.
- delivery-engine Pass 3, "for the main session" (1): that plan cut its M1.3c into steps; the driver is M1.3c-i and the move of `croft-peer` is M1.3c-ii. This plan said "M1.3c" for the move in three places. Likewise its M1.7a is now M1.7a-i (the store half) and M1.7a-ii (the session and the `croft-peer` subcommand).
- delivery-engine vetting (ledger): this plan should name M1.11e/f, M1.5b/c, M1.3c-iii and M1.7c and define the Exit at two members, sealed. M1.5c, M1.3c-iii, M1.7c and M1.11f were named; M1.11e and M1.5b were not, and the M2.2c note named no part for "seven in one group".
- helpers vetting (ledger): the "cannot merge" wording, and the helper switch, which is now that plan's D7 (its item 4) with M5.1e setting it. That plan's Pass 3 moved the T1 holder question from its D3 to D7 item (3), writes its own relay ADR at M5.1a, and reworded "T2 across two networks".
- social-app vetting (ledger): MH.8b's dependence on "the social-app plan's rebuild" should name A1c-i.
- The MH.2 Risks note and Next pass said the delivery-engine plan's receiving parts were read uncommitted; they are committed (`git show HEAD:plans/2026-12-21-plan-delivery-engine.md` holds M1.3c-iii, M1.7c, M1.11f).

**Changed:**
- Open Question 8 marked ANSWERED 2026-12-22 with the owner's words; V33 added and V20 dated; the header's Gates line, the Approach clause, § Delivery shape ("What a red check does"), M1.2a's Risks and Done-when, MH.6's note, MH.6a's Risks and Done-when and § Exit reworded: the three checks are required (a red run blocks the merge; the repository's admin can override), and `helpers-off` is not.
- Open Question 10 added (ADVISORY): whether `helpers-off` joins the required checks once it exists. Not decided here; it is the owner's.
- Cited ids corrected to the part that does the thing: M1.3c-i and M1.3c-ii (MH.3a-ii Risks, M2.2a Risks, Decided by agent 9); M1.7a-ii (M2.2a Changes, M2.2b Risks); M1.11e-i (V19); M1.11f and M1.5b (the M2.2c note, § Exit, Decided by agent 10).
- Hand-off sentences: MH.6 names the helpers plan's D7 and M5.1e for the switch, and MH.6a its M5.1c and D7 item (7) for the no-relay signal; M1.1a cites the helpers plan's D7 item (3); MH.3a says the helpers plan writes its own ADR at M5.1a; M2.2c's "two networks" line says what the helpers plan now reads; MH.8b's Depends-on and Risks name the social-app plan's A1c-i, conditional on Open Question 6.
- The M2.2c note states that this plan runs no seven-peer scenario at any level.
- Status line, Next pass (open items, order of first tasks, locked decisions, risks).

**Quality gates re-checked on the changed lines:**
- Dependencies still acyclic. The one Depends-on line changed is MH.8b's: it names A1c-i in place of "the rebuild", which narrows it; A1c-i depends on nothing of this plan. No other dependency moved.
- Write-sets untouched: no part's files changed, so none passes three units.
- Nothing depends on moved work: every sibling id this plan cites was looked up by grep in the sibling as it reads now (delivery-engine M1.3, M1.3c, M1.3c-i, M1.3c-ii, M1.3c-iii, M1.3d, M1.3e-i, M1.4b, M1.5b, M1.5c, M1.5e, M1.6, M1.7a, M1.7a-ii, M1.7b, M1.7c, M1.8, M1.9, M1.10, M1.11, M1.11e-i, M1.11f, M1.13d, M1.14b, M1.15d, M2.1, M2.5, M2.6; helpers D7, M5.1, M5.1a, M5.1c, M5.1e, M5.2d; real-constraints MR.1, MR.3, MR.4; spec-proposals M0.1 and its Open Question 6; release-path Q3 and V3; social-app A1c-i and A3; parent M0.6) and exists under that id.
- No task id of this plan was added, removed or renamed. Device tags are still bare.

**Already agreeing (no edit):** MH.2's invariant 3 wording (spec-proposals vetting); bare device tags and M1.2c's citation of the Measured tables (real-constraints vetting; that plan now names M1.2c as its receiver); the hand-over ids M1.3e-i, M1.15d, M1.4b, M1.13d, M1.3c-iii, M1.7c, M1.14b; the Exit at two members with sealed traffic; Decided by agent 11 as the helpers plan's V26 quotes it.

**Not applied, with the reason:**
- The owner's third answer of 2026-12-22, as the main session reads it (a pull request is merged once its checks are green, without asking). § Delivery shape still says "after the owner's word". It was not among the facts given for this reconcile, and the committed workspace rule still says ask; left for the main session.
- One disagreement that is the sibling's to fix, not this file's, still standing when this entry was written: the delivery-engine plan's M1.11 Gates line, M1.11f Risks and M1.5c say this plan runs seven peers and the 4|3 split "at frame level", and its M1.5b names a seven-peer scenario of M2.2c; this plan runs neither (two peers, sealed; a third is refused; there is no unsealed frame kind).
- Settled in the siblings while this reconcile ran, and the two notes here that called them open were reworded (D3, M2.2b Risks): the delivery-engine plan's M1.10 now says it and D3 are two probes at two layers; its M1.7a-ii write-set now names `bin/croft-peer/src/args.rs`; the parent now names M1.2c as the receiver of the wake numbers.

**Confirmed:** ready as the Pass 3 entry of 2026-12-21 says, to start when the parent is ACCEPTED. No BLOCKING owner question is open. PHASE-GATED: Open Questions 1, 5, 6, 9. ADVISORY: 3, 4, 7, 10.

### Spec alignment pass — 2026-12-22
Run by a fresh agent under the main session's brief (`worktrees/drystone-apply/grounding/align-apply/BRIEF.md`), from `worktrees/drystone-apply/ALIGNMENT-ITEMS.md`; this file only, no git write, nothing built or run. Every spec line cited by an edit was opened and its words found at that line. No task id was added, removed or renamed; device tags are still bare. One line per item applied:

- AL-4: the clock port returns a type of its own, pinned by a `compile_fail` doc test; the ADR gains "What may read the clock", handed to the spec-proposals plan's M0.4. Where: M1.2a Changes, Wiring test, Done-when (3).
- AL-14: a send during a two-peer split is a send with zero neighbours, which TU:102 says is not sent; recorded as a requirement not yet met, and owed as invariant 10 by the delivery-engine plan's M1.4a. Where: MH.4b Risks; MH.2's table.
- AL-18 and AL-59: "a view that is behind is never shown as current" is owed row 8 (P2:1180), the rig's half of the parent's missing rung. Where: MH.2's table.
- AL-19: the primary flag is a delivery-acknowledgement and presentation convention with no authority (P2:764). Where: M1.1 task text; M1.1e's `HARNESS.md` statements.
- AL-35: before M3 no scenario puts two clients of one persona in one threshold, and no tag cites §4.5, §5.7 or the admission clause of §6.6.5 (TU:93). Where: M1.1 task text; M1.1e.
- AL-50: the no-helper path staying exercised is the spec's MUST (P1:495, P2:696, P2:842); Open Question 5 narrowed to the interim assertion, and Open Question 10 given the citation. Both stay the owner's. Where: MH.6's note; Open Questions 5 and 10.
- AL-52 (as the brief resolves it): loopback is `Modeled`; "`Verified` at loopback grade" only for real cryptography over a real connection with nothing stood in (P2:1920; P2:824, P2:1301). B0 between two peers takes the second form; the faults, the split and the tier comparison are `Modeled`; `HARNESS.md` says T2 cannot claim the relay or real-NAT path (P2:1678). Where: header Evidence line; M2.2 Success; M2.2a Done-when; M2.2c Changes; MH.3b-ii Risks; MH.4b Risks; § Exit.
- AL-53 (option (a) for the fold vectors, (b) for the rest): the rig gains a fifth fault, tamper, declared in M1.1b and built with its must-catch and must-pass at T1 in MH.3b-i; `HARNESS.md` states the rig is not the §9 suite (P2:1686). Where: M1.1b Changes; MH.3b-i Wiring test and Done-when; MH.3b-ii Risks; M1.1e Changes and Wiring check. Decided by agent, yours to override: tamper is not run at T2, because a fifth pair would pass the 180 s lock total of Decided by agent 22; no forged-author fault is built here. Running the §9 fold vectors is the delivery-engine plan's.
- AL-54 and minor item 34: A.9 defines the tags; the rungs are the methodology note's separate scale. Where: header Evidence line.
- AL-55: a late joiner not reading a message sealed before it joined is "refused, as the spec requires" (P2:276, P2:520), with a test that passes on the refusal; only the left-behind direction is a must-catch. Where: D3 Probe and Disposition; MH.1 Wiring test, Risks (the note for the delivery-engine plan's M1.14b), Done-when.
- AL-56: the owed table gains rows 6 to 9 (the gap is named; a missing predecessor is marked and not folded past; a behind view is never current; clock skew changes nothing), each with the owing task and a broken stand-in it must catch, and a "Spec clause" column on every row. `HARNESS.md`'s table goes from seven rows to thirteen, with row 11 below. Where: MH.2's table and the paragraph under it, MH.2 Risks, § Exit.
- Minor item 33: which half of the T1 tag is real. Where: M1.1 task text.
- Minor item 35: which id invariant 1 compares, against P2:758 and TU:107. Where: MH.2 Wiring test (a).
- From the session's own read of Part 2: the no-helper catch-up in which a member retains and serves what an absent member missed is, in the spec's words, "a mechanism no experiment has exercised" (P2:2160); the library scenarios that exercise it are marked new ground, never "re-earned". Where: MH.6's note; MH.6a Risks.

- AL-5 (decided by the owner 2026-12-22, from the brief's addendum: "seal late, then never again"): owed row 11, every copy of one message that leaves a client is byte-identical (P2:724, P2:676, P2:736), with a stand-in that re-seals on retry as its must-catch; and the five things later scenarios assume (one envelope, the partial-send case, commits handed over before messages, a sender behind seals after catching up, the kept-key window). No scenario of this plan assumed a re-sealed push, so nothing was removed. Where: MH.2's table and the paragraph under it; MH.6's new-ground note; § Exit's row count.

**Owner decisions of 2026-12-22 that do not touch this plan:** AL-32 (the root key is the identity, a DID is an address), AL-42 and AL-43 (personal inboxes only, the outer seal first), AL-44 (the relay is fallback carriage for chat). The rig has no helper actor at its Exit (Decided by agent 11) and names no identifier type. One consequence is noted for the helpers plan, not built here: once a chat relay exists, a relay-on variant of `croft-peer` is that plan's M5.1e, and `helpers-off` still asserts no relay contacted.

**Items found wrong on re-check:** none. One citation is carried differently from the list: the alignment list's AL-56 quotes P2:2774 for "permutation-invariance of the fold and, the load-bearing half, gap-detection", which is there; the test-rig report's P2:176 and P2:742 for a tamper fault are about authorship and peer reconciliation, so tamper cites P2:174 here.

**For other plans (not edited here):** the delivery-engine plan owes invariants 6 to 11 by the ids this table guesses (M1.9, M1.9c, M1.11d, the freshness state and M1.16, M1.3d, M1.4a, and M1.3 with M1.14 for row 11), and the `clock skew` executor; its M1.14b should treat only the left-behind direction as a defect. The spec-proposals plan's M0.4 receives the clock ADR's list. The parent's backlog names who runs the §9 categories other than the fold vectors.

## Execution Log

(empty; nothing has started)

## Next pass

Paste: `/phase-plan execute /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-test-rig.md`

- **Plan:** the path above (croft `plans/2026-12-21-plan-test-rig.md`).
- **Base:** croft `origin/main` `a5a154f` (discovery `origin/main` `1c3be6b`); re-check with
  `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft rev-parse origin/main`.
  If it has moved, re-read V1 to V32 against the new base before D2.
- **Branch / worktree:** the plan text rides `claude/drystone-apply` (croft PR 39). The build
  runs on `claude/test-rig` in `/Users/cpettet/git/chasemp/CroftC/worktrees/test-rig/croft`,
  which does not exist yet: `git -C /Users/cpettet/git/chasemp/CroftC/croft worktree add
  ../worktrees/test-rig/croft -b claude/test-rig`, with a `FEATURE.md` beside it.
- **Pass file:** `/Users/cpettet/git/chasemp/coding-agents/skills/phase-plan/execute.md`.
- **Commit OK:** none standing. Each part is a PR; pushing and opening it needs no asking,
  and it is merged once its checks are green (parent decision 65, owner 2026-12-22).
- **Must be true before the first task starts:** the parent plan is ACCEPTED (M0.6; the
  owner's answer to P1-1, "12"). Nothing else. No BLOCKING question is open.
- **Order of the first tasks:** Phase 0's D2, D3 and D9 (a clippy run and two scratch tests),
  with D5, D6 and D8's reading beside them; then M1.1a, M1.1e, M1.1b, M1.1c, M1.1d and the
  first checkpoint; then M1.2a. Open Question 4 (a randomness lint) is wanted before M1.2a
  is written; it does not stop M1.1a to M1.1d. Open Question 8 (branch protection) is
  answered and applied (V33).
- **Locked decisions:** parent decisions 23, 26, 27, 31, 34, 36 and decision 6 item 4; the task
  ids; three tiers on one scenario format; the helpers-off library on every pull request; the
  owner's answers P1-1 and P1-8, and the answer to Open Question 8 (2026-12-22). Not locked, the owner's to override: Decided by agent 1 to 29.
- **Open items:** Open Questions 1, 5, 6, 9 (PHASE-GATED, each named with its part in the
  Pass 3 entry) and 3, 4, 7, 10 (ADVISORY); none walked yet. Open Question 8 was answered on
  2026-12-22. D2, D3, D5, D6, D7, D8, D9 unrun or
  part-read. MH.4a's verification command is unwritten until Open Question 1 is answered, and
  writing it re-opens the gap-analysis step and Pass 3 for that part.
- **Risks to watch in execution:** V19 is still read, not run (D9); the lock totals of Decided
  by agent 22 are estimates until M2.2a measures them; the delivery-engine plan's text, as
  read on 2026-12-22, still describes this plan as running seven peers and the 4|3 split "at
  frame level", which this plan does not do (the reconcile entry of 2026-12-22).
- **Deliverable and done-when for execution:** § Exit, read against the Execution Log, with
  `make gate` and `helpers-off` green on `main`'s own push run after the last merge.
