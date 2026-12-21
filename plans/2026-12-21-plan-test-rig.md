# The test rig — a first-class harness for messaging with no centre

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. This is one plan of a family; it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestone MH; every later milestone runs on it.
**Waits on:** the parent plan ACCEPTED (M0.6). Takes the wake model's numbers from the real-constraints plan when they exist; does not wait for them.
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

**Tasks.** (M1.1 and M1.2 keep their first-draft ids so the review's citations resolve.)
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
- [ ] **M1.2 `Clock` and `Rng` as ports, driven by the wake model.** *Probe:* `trait Clock` and a
  seeded RNG port beside `LamportSource`; cores take them as parameters, never read them; the
  clock advances only as the scenario's wake model grants. Extend the clock lint to `chat-core`.
  *Success:* `core-purity` green with `chat-core` in it, and a deliberate `SystemTime::now()` in
  `chat-core` is refused by the CI job (watched through a pushed branch). *Gates:* none.
- [ ] **MH.1 Real openmls at T1.** *Probe:* T1 seals with the real key layer, so the class of
  failure behind review B2 is visible in simulation. Two runs are not byte-identical; the plan's
  reproducibility claim is "same messages, same order, same end state", asserted at the logical
  layer and said so. *Success:* a scenario that advances the epoch and then offers a stale seal
  fails in T1. *Gates:* M1.1.
- [ ] **MH.2 A global invariant checker under every scenario.** Every held message ends
  delivered or lapsed, never both, never neither; no duplicate delivery; ring convergence; fold
  determinism; no status shown without its evidence. *Success:* each invariant has a scenario
  that violates it and is caught. *Gates:* M1.1.
- [ ] **MH.3 A transport seam.** *Probe:* a port under the social transport (an ADR, since
  ADR-0003 deviated on purpose), so T2 can inject drop, delay, reorder, and duplicate **on
  receive** (below gossip's dedup). *Success:* each fault has a must-catch and a must-pass
  scenario. *Gates:* none.
- [ ] **MH.4 A real partition.** *Probe:* per-peer blocking at the network level (socket
  filtering or separate network namespaces; the choice stated with its reason), so gossip itself
  is separated and `NeighborDown`/`NeighborUp` fire. *Success:* a 4|3 split in which a message
  sent on one side is provably absent on the other until heal. *Gates:* MH.3, M2.2.
- [ ] **MH.5 The same scenario at T1 and T2, end states compared.** *Success:* a deliberate
  divergence between the tiers is reported. *Gates:* M1.1, M2.2.
- [ ] **MH.6 The all-helpers-off library as a permanent CI gate (plan decision 34).** Every rung
  runs with every helper off on every change, from here on. Helper-on variants are added beside
  it in M5, never instead. A real `schedule:` trigger for the scale sweep. *Success:* a change
  that makes the queue wait on a helper fails the gate (watched through a pushed PR). *Gates:*
  M1.1.
- [ ] **MH.7 The endpoint stall diagnosed.** *Probe:* find why about twenty endpoints on one host
  stall formation, before any 14 or 21 run. *Success:* the cause named from captured evidence,
  or the limit recorded as a harness bound with its reason. *Gates:* M2.2.
- [ ] **MH.8 Tracing to logcat (E128)** per decision 6 item 4, with the wake and battery
  counters. *Success:* every refusal and every state change of the social app visible in `make
  logcat`. `[device: android]`. *Gates:* none.
- [ ] **M2.2 A headless chat peer** (id kept). *Probe:* a `bin/croft-peer` on the `Link` +
  `ChatSession` surfaces (not `croft-arc`), driven by the M1.1 scenario export, reporting states
  as JSON lines, with per-peer logs and a seven-peer orchestrator. It is also the extra client of
  the M3 ring (plan decision 27). *Success:* two peers run B0 over loopback with
  `RelayMode::Disabled`; `Verified (rung A; real MLS, real iroh, loopback, one host)`.
  *Gates:* M1.1.

**Exit.** Every fault and every invariant has a must-catch and a must-pass scenario; the
helpers-off gate is live and has refused once; B0 at T1 and T2 with compared end states; the
stall diagnosed or bounded; a `HARNESS.md` in croft saying what each tier can and cannot prove.
