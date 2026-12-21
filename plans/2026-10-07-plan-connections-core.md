# Plan — the connections module: one "are we mutuals" rule, then mute (E134 slice 1)

**Status:** DRAFT, PARKED 2026-10-27 (owner) — landed as the plan of record so it is not an
open PR; the owner's attention is on the Drystone protocol docs first. Pass 1 (croftc-06).
The three framing decisions are the owner's, made 2026-10-07 (see *Decisions*); nothing
below them is reviewed. **Before Phase 0:** an owner review pass and answers to the six
*Open Questions* still open (1 to 5 and 7; question 6 was answered 2026-12-21). **No code
before review.**
**Pass 1 and its gap-analysis step done 2026-12-21** (the skill's structure added and every
fact re-checked against today's code; see the Review Log), **and the walk answers applied the
same day**; next Pass 2. Still PARKED: neither the re-check nor the answers restart anything.

**What this plan waits on (owner, 2026-12-21).** Two things, both the owner's word. First, the
un-park. Second, the parent plan's ACCEPTED: asked what may start before the parent
(discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md`) is ACCEPTED, with
option 12 being "looking may start, building waits", the owner answered, verbatim: *"12"*.
The looking that may start is the real-constraints plan's witnessed run and its reading
tasks only. Nothing of this plan is in that set: Phase 0's probes and every C task wait.

**Family (2026-12-21): this plan is the calling-side rule, not the home of the graph.** The
family is twelve plans. The home of the social graph for messaging is the people plan,
`plans/2026-12-21-plan-people.md` (tasks PP.1a, PP.1b, PP.2a, PP.2b, PP.3, PP.4). Asked where
"the people in your graph" lives, with option 5 a new small people plan and option 4 widening
and un-parking this one, the owner answered, verbatim: *"I think 5 and that includes 4
potentially?"* So this plan stays PARKED and stays what it was written as: one rule for "may
this person call me" over atproto follows, and mute. The people plan is written so that a
follow can become a second kind of connection in the same graph later; at that point it may
read this plan's rule or absorb it. That later step is designed in neither plan. The
social-app plan's people view waits on the people plan, not on this one; nothing in this plan
waits on the social-app plan or on the people plan. The design of how a persona and an
atproto account are related is the persona-identity plan's, discovery
`alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md` (tasks IF.1 to IF.8,
discovery IF.D1 to IF.D3); this plan's C6c waits on it (Open Question 7).

**Paths:** admit files are written short below; `croft-relay-admit/…` means croft-stack
`relay/source/crates/croft-relay-admit/…`.

**Naming note:** no `-N` ordinal, per `CroftC/.claude/TRACKING.md` § Plan files.

**Source rows:** discovery `alpha/ROADMAP_TODO.md` **E134** (the connections aspect of the
social tree — "currently homeless"), **E120** (DID ↔ persona-key binding — the second
consumer, NOT in this plan), **E146** (ring fan-out, measured); croft `docs/adr/0002-core-layering.md`
(amended 2026-08-24: connections land "beside the fold as its own module(s) under its own
plan").

## Problem Statement

**Who may call you is decided by one rule written three times, and that rule asks a
company's index.** Bob's grant says *my mutuals may call me*. When Alice dials, three
independent implementations of the calling contract's matcher (connect `docs/contract.md`
§2/§7) can be asked whether she qualifies:

| Where | Language | Role | How it learns "mutual" |
|---|---|---|---|
| croft-stack `croft-relay-admit/src/caps.rs` + `mint.rs:428–443` | Rust | **the authority** — mints or refuses | `resolver.mutuals()` → AppView `getRelationships` |
| croft `android/app/.../caps/Callability.kt` (`areMutuals`, l.86–95) | Kotlin | courtesy pre-check (greys the button, says why) | AppView `getRelationships` |
| connect `web/resolver.js` | JS | the reference engine; the invite page | AppView `getRelationships` |

Three consequences, each already visible in code:

1. **They have drifted.** On a lookup that fails, admit refuses `Unavailable`
   (`mint.rs:435`); the Android check collapses a missing relationship into *not mutual*
   (`Callability.kt:91–92` returns `false`). On a malformed `expires.at`, admit denies — "a
   **deliberate divergence** from the reference engine" (`caps.rs` header). Drift is only
   caught where an enforcement row happens to pin it.
2. **The foundation has no place for any of it.** `social-tree-core` holds the group
   aspect only (E134: membership, standing, charters, admission). Follows, mutuals and the
   radius outward — what ADR-0002's amendment calls "the person outward is the root" — have
   no module, so each consumer re-derives them. The one connections fact that exists, the
   personal mute set, lives in **`chat-core`** (`model.rs:101–103`), so calling cannot see
   it: a muted person can still ring you.
3. **"Local authority first" has a centralised dependency on the live call path.** Every
   implementation asks Bluesky's AppView. The people's own follow records
   (`app.bsky.graph.follow` in each PDS) are the source of truth, and forage's
   *Direct social tree PDS query* beta already reads them — but nothing in the calling
   track can.

**What we want:** one pure rule for "may this person call me," built on a connections
module that records *who says* two people are connected and *when*, used by the server,
the Android app and the macOS window alike — and a mute that calls honour too.

## Reasoning

- **Why the mutuals rule first, not mute (owner, D2).** It is live in production,
  triplicated, and already has a server-side enforcement row to grade against
  (croft-stack `docs/ENFORCEMENT-SCENARIOS.md:45`: *Mutuals grant, actual mutual — MUST
  ADMIT (one-way follower MUST REFUSE)*, `PIN:mint.rs::a_mutual_mints_and_a_one_way_follower_does_not`, the
  integration test at `croft-relay-admit/tests/mint.rs:435`).
  Mute exists, works, and has no production consumer; moving it is cheap once the module
  exists, so it is phase C6 of this plan rather than a plan of its own.
- **Why edges carry their source (owner, D1).** The core must not care whether a follow
  came from the AppView or from a PDS — but a reader of a verdict must be able to ask. An
  edge that says *AppView reported this at T* versus *Alice's PDS holds this record at T*
  is the provenance tenet ("machines compute provenance, never utility") applied to the
  graph, and it is what lets phase C5 add the PDS source without touching the rule.
- **Why admit depends on the core rather than keeping its own copy (owner, D3).** One
  rule cannot drift. The owner chose this knowing the costs (a declared cross-repo edge, a
  pinned rev, a toolchain constraint, server re-deploys following core changes); phases
  C3 and Phase 0 exist to pay them deliberately rather than discover them.
- **Why not a wasm path for connect's JS engine here.** Whether web consumers take the Rust
  core is the open Track A question 1 (canvas 2026-09-28). This plan keeps `resolver.js`
  and registers it as a copy (SHARED-CODE.md: "a copy is debt with a name").
- **No atproto types in `social-tree-core` (E120's standing discipline).** The
  connections module speaks opaque subject ids; DIDs live in the calling crates and ports.
  This is why the rule splits across two crates (see Approach).

## Approach

```
                 ┌─────────────── ports (impure) ───────────────┐
                 │ AppView source (C1)      PDS-direct source (C5)│
                 └──────────────┬──────────────────┬─────────────┘
                     Edge{from,to,kind:Follow,source,observed_at}
                                ▼
 social-tree-core::connections  (pure, opaque SubjectId, no clock, no DIDs)
   mutual(a, b, edges) -> Verdict { Mutual | OneWay(dir) | Neither | Unknown(why) }
   annotations: mute set (C6, local truth, never folded, never sent)
                                │
                                ▼
 call-core::grant  (pure; the contract §2/§3 matcher + rules, DIDs allowed here)
   admits(grant, proof, connections verdict, now) -> Admit | Refuse(reason)
        │                         │                          │
        ▼                         ▼                          ▼
 croft-stack admit (C3)    croft-ffi → Android (C4)    croft-ffi → macOS (C4)
 git-pinned croft rev      replaces Callability.kt     shell/apple
```

The matcher moves into `call-core` (it is calling-contract semantics and must see DIDs);
the graph question moves into `social-tree-core::connections` (foundation, opaque). The
fold is untouched: connections are **not** governance facts and never enter it (ADR-0002's
two refused drifts: no contacts-as-a-group-of-two, no annotation in group governance).

## Decisions (owner, 2026-10-07 — walked one at a time in session croftc-06)

- **D1 — where follows come from: BOTH, AppView the default.** The core is
  source-agnostic; every edge records its source and observation time. Phase C1 keeps the
  AppView, so nothing changes on the live call path. Phase C5 adds the PDS-direct source
  and **measures call-time latency on real accounts** before any decision to flip the
  default (the E146 lesson: a hop looked cheap until measured — 630× at two hops).
- **D2 — first slice: the mutuals rule, then mute.** C1–C4 are the rule; C6 moves mute.
- **D3 — admit depends on the core** (croft-stack pins croft at a git rev, as it pins
  CISS today: `croft-relay-admit/Cargo.toml:45`). Recommended alternative was two copies
  plus a shared truth table; the owner chose the dependency.

## Verified Assumptions (re-checked 2026-12-21 against the bases in the Review Log; the 2026-10-07 list is superseded by this one)

Anything not listed here is unverified. croft paths are relative to croft; admit paths are
under croft-stack `relay/source/crates/croft-relay-admit/`.

1. **Toolchains differ.** croft `rust-toolchain.toml` pins `channel = "1.97.1"`; croft-stack
   `relay/source/rust-toolchain.toml:5` pins `1.94.1` (its `broker/` pins `1.86.0`, not
   involved). croft-stack's relay workspace declares `rust-version = "1.85"`
   (`relay/source/Cargo.toml:13`); `core/social-tree-core/Cargo.toml:4` and
   `core/call-core/Cargo.toml:8` are `edition = "2021"` and declare no `rust-version`
   (`grep -nE 'edition|rust-version'`, 2 hits, both edition). Whether the two cores build under
   1.94.1 is **not verified**: P0.1.
2. **The cores' dependencies are small.** `social-tree-core`: `blake3`, `thiserror`, optional
   `ed25519-dalek`; `call-core`: none (`[dependencies]` is empty). Read from the two
   `Cargo.toml` files.
3. **admit's matcher is pure with the network deferred.** `MatcherVerdict { Admit, Deny,
   CheckMutuals }` at `src/caps.rs:110–119`; the mutuals arm at `src/caps.rs:334`; the
   malformed-date divergence stated in the header (`src/caps.rs:14`) and at `:340`. It is
   resolved in `src/mint.rs:430–441` by `self.resolver.mutuals(&proven.did, callee_did)`
   (`src/resolver.rs:168`, `-> Result<bool, ResolveError>`); a failed lookup maps to
   `MintRefusal::Unavailable` at `src/mint.rs:435`.
4. **The server-side enforcement row and its pin exist.** croft-stack
   `docs/ENFORCEMENT-SCENARIOS.md:45`; the pinned test is
   `tests/mint.rs:435` `a_mutual_mints_and_a_one_way_follower_does_not` (an integration test,
   not in `src/`). `tests/caps.rs` holds 28 tests, `tests/mint.rs` 18 (`grep -c`).
5. **croft-stack already pins one of our repos by git rev.** `Cargo.toml:45–46`: `ciss` and
   `ciss-cli` from `https://github.com/CroftCommunity/CISS.git` at one `rev`. No dependency on
   croft exists today (`grep 'social-tree-core\|call-core\|CroftCommunity/croft'` over the two
   manifests: 0 hits).
6. **Android's check.** `android/app/src/main/java/ing/croft/call/caps/Callability.kt`:
   `areMutuals` at `:86–95`, a missing relationship returns `false` at `:91–92`; `State` is
   `NotListed | MayNotPermit | Callable` (`:21–30`), so there is no arm today that can say "I
   could not ask". It is reached from `MainViewModel.kt:44,54,155` (`resolveCallability`).
   Existing tests: `caps/CallabilityTest.kt`, `caps/CallabilityStatusTest.kt`,
   `caps/CallabilityCacheTest.kt`, `workflow/CallabilityJourneyTest.kt`.
7. **connect's engine.** `connect/web/resolver.js:269–297` reads `getRelationships` on the
   public AppView; `connect/docs/contract.md` exists. connect HEAD `00855fa`.
8. **`call-core` holds camp and dial decisions only.** `core/call-core/src/`: `camp.rs`,
   `dial.rs`, `lib.rs`, `model.rs`; `dial.rs` exports `plan`, `action`, `rebind`. No `grant`
   module. It crosses the FFI in `ffi/src/rules.rs` (`camp_plan:163`, `dial_plan:328`,
   `dial_action:354`, `dial_rebind:370`); Android calls it at `DialAdmission.kt:59–60`.
9. **`social-tree-core` has no connections module.** `core/social-tree-core/src/`:
   `admission.rs`, `charter.rs`, `lib.rs`, `metrics.rs`, `model.rs`, `ports/`, `project/`,
   `update.rs`, `wire.rs`. `grep -rn 'mod connections\|mod grant\|SubjectId'` over `core`,
   `ports`, `ffi/src`: 0 hits.
10. **`chat-core`'s mute.** `core/chat-core/src/model.rs:101–103` (`muted:
    BTreeSet<PrincipalId>`), intents `ToggleMute` at `:141` and `SetMuted` at `:143`, the
    persist effect `PersistMuted` at `:167`, handled in `update.rs:77` and `:84`. **The set is
    not stored today:** the session drops the effect (`ffi/src/session.rs:347`,
    `Effect::PersistMuted(_) => Ok(())`, with a comment that it has no home in the store yet),
    so a mute does not survive a restart. It reaches the screen through
    `ffi/src/lib.rs:246,308,421,436` and `android/social` (`Rendering.kt:66,110`,
    `SocialScreen.kt:174`, `SocialSurface.kt:403`). The calling app reads none of it.
11. **`PrincipalId` is `[u8; 32]`** (`core/social-tree-core/src/model.rs:62`): a persona-key
    identity, not a DID. Calling identifies people by DID. Nothing in the repo relates the two
    (E120 is unbuilt). See Open Question 7.
12. **The macOS shell has no callability surface.** `grep -rl 'allab' shell/apple`: 0 hits; its
    sources are `CroftCallApp.swift`, `ContentView.swift`, `CallController.swift`,
    `CroftFFI/Module.swift`. See P0.5.
13. **CI.** croft `ci.yml` jobs `gate`, `core-purity`, `ports-and-ffi`, `shell-apple`;
    `core-purity` checks `social-tree-core`, `chat-core` and `call-core` for wasm32 and lints
    the first and third. `make gate` = `verify`, `cargo test --workspace`, the Kotlin bindings
    test, `./gradlew testDebugUnitTest` (`Makefile:73–77`).
14. **Neighbours.** `core/account-core` does not exist yet (session-state is ACCEPTED, its
    build unstarted). connect #10 is MERGED; its seven questions are roadmap E161, still open.
    forage `js/substrates/pds-graph.js` exists. Roadmap rows E134 (`alpha/ROADMAP_TODO.md:265`)
    and E146 (`:278`) exist as cited.
15. **Workspace rules cited.** `TRACKING.md:120–126` (no `-N`), `SHARED-CODE.md:74` ("a copy
    is debt with a name"), `SHARED-CODE.md:136` (check 47c), `DEPLOYMENT.md:46` (staging
    rehearses the next artifact), `COORDINATION.md:385` (claim file naming).
16. **The two plans this one now points at exist.** croft `plans/2026-12-21-plan-people.md`
    (its Open Question 4 is "Mute, block and remove: one thing, two or three?", tagged for
    PP.2; its discovery task PP-D3 asks where the mute set lives when PP.2 starts) and
    discovery `alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md` (its question
    16 is "When a mapping exists, does calling's rule read it?", tagged for IF.5 and stated to
    gate this plan's C6c; its task IF.7b writes the answer into this file). Read 2026-12-21 in
    the `drystone-apply` worktree; both are drafts on open pull requests (croft 39, discovery
    89), not on `main`.

**Not observed live, carried as risks:** what `getRelationships` returns for blocked,
deactivated and not-found actors (P0.4); a croft-stack CI fetch of a croft git dependency
(P0.2); either core under 1.94.1 (P0.1).

## Delivery shape

- **PRs.** Three repositories, so not one PR. croft: one PR per phase (C1a, C1b, C2a, C2b,
  C4a–C4d, C5, C6a–C6c), each a merge commit with a `land:` subject, opened without asking,
  merged on the owner's word. croft-stack: one PR for C3a+C3b. The workspace layer
  (`CroftC/.claude/`) and connect each take one small PR in the phase that names them.
- **Merge order.** C1a → C1b → C2a → C2b on croft `main` first; C3a pins the croft rev that
  contains C2b; C3c deploys; only then C4 (server first: a matcher change reaches admit before
  any client relies on it).
- **Gates.** croft: `make gate` with the pinned toolchain resolved explicitly
  (`PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"`), and CI's `gate`,
  `core-purity`, `ports-and-ffi`, `shell-apple`, `security / deps`, `security / secrets`.
  croft-stack: its `gate.yml` (`cargo test --locked`, `cargo clippy --all-targets --locked`,
  `bats relay/tests`) under 1.94.1, run from `relay/source`.
- **Manual steps.** C3c is a deploy: Ansible out of croft-stack, staging listener first,
  production only on the owner's authorization (`DEPLOYMENT.md` rule 4), with a claim file
  `croft-stack--admit-pin`.
- **Device runs.** C4d needs a `testbed--<resource>` claim, the device queue
  (`bash .claude/bin/device-queue.sh --have samsung`), and re-sign-in as step 0.
- **Calendar.** None. The plan is PARKED; it restarts only on the owner's word, and not
  before the parent plan is ACCEPTED (the header's "What this plan waits on").
- **Rollback.** C1–C2 are additive and revert by reverting the merge. C3 reverts by pinning
  the previous admit release and converging, staging first; the exact rollback
  command is read from croft-stack's deploy docs when C3c is planned in detail, not assumed here. C4 reverts by reverting the merge; no release is cut by this plan.

## Concurrency Map

All phases sequential: each phase consumes what the one before it added (C2 reads C1's
`Verdict`, C3 pins the rev C2 produced, C4 exposes what C3 has already put in production, C6
extends C1's module), and C3–C4 cross a deploy boundary that must not be raced.

Neighbours, re-read 2026-12-21:

- **session-state** — ~~leans to a `call-core::session` module, colliding with C2's
  `call-core::grant`~~ **Resolved 2026-10-26:** that plan was ACCEPTED with D1(b), a new
  `core/account-core`, so it does not write into `call-core`. Its build has still not started
  (no `core/account-core` on `main`). Only `croft-ffi` is touched by both (C4a and its
  Phase 3): coordinate there if both are in flight.
- **The messaging family (2026-12-21).** `plans/2026-12-21-plan-identity-and-pairing.md` task
  M3.4 adds a `PairingRecord` in `ports/store-redb/src/local.rs`, and
  `plans/2026-12-21-plan-delivery-engine.md` task M2.7 adds local take-back; neither writes
  into `social-tree-core::connections` or `call-core` as written today. Whether they should
  was Open Question 6, answered 2026-12-21: they do not; the people plan reads what they
  persist. For `android/social` the family's one ownership rule applies: the social-app
  plan owns layout, wording and composables. The sibling task owns the engine call, the FFI
  surface and the journey test. Where both touch one Kotlin file, the sibling's wiring lands
  first and the social-app task follows. Under that rule this plan is a sibling: C6b owns the
  engine call and the bindings test and writes no Kotlin in `android/social` (the FFI shape of
  `muted` is kept).
- **The people plan (2026-12-21).** Its PP.1a adds `core/social-tree-core/src/people.rs` and
  a `pub mod` line in `core/social-tree-core/src/lib.rs`, the same file C1a adds its own line
  to, and edits the connections passage of `docs/adr/0002-core-layering.md`, which C1b also
  edits. Its PP.1b and PP.2b write `ffi/src/lib.rs`, which C6b may write. None of these is a
  dependency in either direction; they are shared files, so whichever lands second rebases.
  Mute is the one real overlap: the people plan's PP-D3 and its Open Question 4 ask where
  mute lives and whether that plan gives it a store, and C6 moves the same set. If the people
  plan's answer gives mute a home first, C6a and C6b are re-read against it before they start.
- **The persona-identity plan (2026-12-21).** Design only; it writes no code this plan
  writes. Its task IF.7b edits this file's Open Question 7 once its section 5 is walked.
- croft-stack: C3 touches `croft-relay-admit` and the deploy pins: a **claim**
  (`croft-stack--admit-pin`) and the staging-first rule (`DEPLOYMENT.md`).
- connect: C4d touches nothing in connect beyond a `TODO.md` line; the register row is in the
  workspace layer.

## Phases

Every phase is RED first. Verification commands for croft assume
`cd /…/croft` and the pinned toolchain on `PATH`; for admit, `cd croft-stack/relay/source`.

### Phase 0 — Discovery (no production code)

- [ ] **P0.1 Do `social-tree-core` and `call-core` build and pass under 1.94.1?**
  - **Probe:** in a detached scratch worktree of croft, `rustup run 1.94.1 cargo test -p
    social-tree-core -p call-core`.
  - **Success criteria:** both test suites green under 1.94.1, or the first compiler error
    naming the feature that needs a newer compiler.
  - **Disposition:** throwaway. Outcome decides C3a's shape: declare `rust-version` and add a
    CI leg in croft, or bump croft-stack's pin.
- [ ] **P0.2 Can croft-stack's CI fetch a git dependency on `CroftCommunity/croft`?**
  - **Probe:** one throwaway croft-stack branch adding the dependency the way `Cargo.toml:45`
    adds CISS; open a draft PR; read the `gate.yml` log.
  - **Success criteria:** the fetch and `cargo test --locked` step succeed, or the exact
    refusal is recorded. (croft is public, as CISS is; not verified for croft.)
  - **Disposition:** throwaway; the branch and draft PR are closed.
- [ ] **P0.3 The truth table.**
  - **Probe:** walk all three matchers (`caps.rs`, `Callability.kt`, `resolver.js`) against
    one table of cases: mutual / one-way each direction / neither / blocked-either-way /
    deactivated / lookup unreachable / malformed `expires.at` / unknown matcher / unknown rule
    / empty device scope, recording each engine's answer with file:line.
  - **Success criteria:** a complete table with no empty cell. Every divergence becomes an
    Open Question for the owner, not a silent pick.
  - **Disposition:** keep-as-fixture; the table is committed with C1a as the test's rows.
- [ ] **P0.4 What does `getRelationships` return for blocked, deactivated and not-found
  actors?**
  - **Probe:** a read-only probe script printing raw responses (CLAUDE.md § External APIs),
    run with the croft test account, no private account named in any request beyond the test
    accounts in `TESTBED.md`.
  - **Success criteria:** raw response bodies for each case, committed as fixtures; a yes/no
    on whether `Verdict` needs a `Blocked` arm.
  - **Disposition:** keep-as-fixture.
- [ ] **P0.5 What does "the macOS shell uses the same" mean, given it has no callability
  surface today?** (Verified Assumption 12.)
  - **Probe:** read `shell/apple/Sources/CroftCallKit/CallController.swift` and
    `ContentView.swift` for how a callee is entered and whether anything is asked before dial.
  - **Success criteria:** a named call site where the verdict would be read, or the statement
    that there is none and C4c is dropped or becomes "add the pre-check" (then an owner
    question).
  - **Disposition:** throwaway.
- [ ] **P0.6 Where do the Rust source ports live?** The diagram shows an AppView source
  (C1) and a PDS source (C5), but the only Rust AppView lookup today is admit's own
  `resolver.rs:168`, and Android's is Kotlin.
  - **Probe:** read `ports/` in croft and `resolver.rs` in admit; list which consumer would
    call a shared Rust port and whether it would need async and a HTTP client the core
    workspace does not carry.
  - **Success criteria:** one of: a new croft `ports/` crate named and its consumers listed,
    or "each consumer keeps its own source and only produces `Edge`s".
  - **Disposition:** throwaway. Decides C5's write-set.

**Done when:** P0.1–P0.6 each have a recorded answer in Verified Assumptions, and every
divergence found by P0.3 is either answered by the owner or listed as an Open Question.

### C1 — `social-tree-core::connections`: edges and the mutual verdict

Pure, RED first, wasm32-clean (`core-purity`). `SubjectId` (opaque), `Edge`,
`Source { AppView, Pds }`, `observed_at` as a supplied value (the core has no clock),
`mutual(a, b, edges) -> Verdict`, where `Unknown(why)` is distinct from `Neither` — the
honesty invariant: "I could not ask" never reads as "no". Rows pinned from P0.3's table.
Mutation round after green (`cargo mutants`, detached scratch worktree).

**C1a — the module.**
- **Call chain:** none in production yet. `social_tree_core::connections::mutual` is first
  called by `call_core::grant::admits` in C2a. C1a lands a tested module with no caller; the
  gap closes in C2a and is named here so it is not mistaken for wired.
- **Wiring test:** none of its own (see Call chain). Its table test is
  `core/social-tree-core/tests/connections_table.rs`, RED before the module exists. The wiring
  test that proves it is reached is C2a's.
- **Depends on:** P0.3, P0.4 (rows and the `Blocked` question); Open Question 3 (`SubjectId`).
- **Write-set:** `core/social-tree-core/src/connections.rs` (new),
  `core/social-tree-core/src/lib.rs` (the `pub mod` line),
  `core/social-tree-core/tests/connections_table.rs` (new, with P0.3's rows).
- **Risks:** an orphan module if C2a slips; `Unknown` collapsing into `Neither` under a
  refactor (the mutation round is the check).
- **Done when:** (behavioural) given a set of edges, the module answers Mutual, OneWay with
  its direction, Neither, or Unknown with a reason, and never answers Neither when a lookup
  was not possible; (verification) `cargo test -p social-tree-core --test connections_table`
  and `cargo check -p social-tree-core --target wasm32-unknown-unknown`.
- **Validation:** narrow. Table test plus a `cargo mutants` round with survivors triaged.

**C1b — the record.**
- **Call chain:** not code.
- **Wiring test:** not code; the check that the text is connected is `docs/adr/0002-core-layering.md`
  naming the module path that exists after C1a.
- **Depends on:** C1a.
- **Write-set:** `docs/adr/0002-core-layering.md` (connections has an occupant),
  `CHANGELOG.md` (`[Unreleased]`).
- **Risks:** none beyond drift if C1a is renamed in review.
- **Done when:** (behavioural) a reader of ADR-0002 finds where the connections aspect lives;
  (verification) `grep -n 'connections.rs' docs/adr/0002-core-layering.md` prints a line.
- **Validation:** narrow.

### C2 — `call-core::grant`: the contract matcher, ported from admit

Port `caps.rs`'s matcher and rules (its fail-closed choices intact, unless P0.3's owner
answers change one) into `call-core`, consuming C1's `Verdict` for `Mutuals`. Dual-graded:
the P0.3 table plus admit's existing tests re-pointed at the ported code. ENFORCEMENT
matrix rows for the client half added with `RUST:` pins.

**C2a — the matcher.**
- **Call chain:** none in production until C3a (admit's `mint.rs`) and C4a (`ffi/src/rules.rs`).
  Within the cores: `call_core::grant::admits` → `social_tree_core::connections::mutual`.
- **Wiring test:** `core/call-core/tests/grant_rows.rs`, a row "mutuals grant, edges both ways
  → Admit; one way → Refuse; lookup failed → Refuse(Unavailable) or the owner's answer to Open
  Question 1", driven through `call_core::grant::admits` so that it fails if `grant` does not
  call `connections::mutual`. RED before `grant.rs` exists.
- **Depends on:** C1a; Open Questions 1, 2, 5.
- **Write-set:** `core/call-core/src/grant.rs` (new), `core/call-core/src/lib.rs` and
  `core/call-core/Cargo.toml` (the module line and the `social-tree-core` dependency, one
  unit), `core/call-core/tests/grant_rows.rs` (new).
- **Risks:** `call-core` gains its first dependency (today it has none) and must stay
  wasm32-clean; a port that "improves" a fail-closed choice.
- **Done when:** (behavioural) one Rust function answers "may this proof use this grant" for
  every row of the P0.3 table, with the same answers admit gives today; (verification)
  `cargo test -p call-core --test grant_rows` and
  `cargo check -p call-core --target wasm32-unknown-unknown`.
- **Validation:** narrow, plus a `cargo mutants` round.

**C2b — the matrix.**
- **Call chain:** `core/call-core/tests/enforcement_matrix.rs` walks
  `docs/ENFORCEMENT-SCENARIOS.md` and fails on a row without a pin.
- **Wiring test:** `enforcement_matrix.rs` itself: RED when the new rows are added to the
  document without `RUST:` pins, GREEN when the pins name tests in `grant_rows.rs`.
- **Depends on:** C2a.
- **Write-set:** `docs/ENFORCEMENT-SCENARIOS.md`, `core/call-core/tests/enforcement_matrix.rs`
  (only if its walker needs the new section named), `CHANGELOG.md`.
- **Risks:** croft's matrix has no mutuals row today (`grep -i mutual`: 0 hits), so these are
  new rows, not edits.
- **Done when:** (behavioural) the client half of the mutuals rule is a pinned, meta-gated
  row; (verification) `cargo test -p call-core --test enforcement_matrix`.
- **Validation:** narrow.

### C3 — admit depends on the core

croft-stack pins croft at a rev for `call-core` + `social-tree-core`; `caps.rs`'s matcher
is deleted and `mint.rs` calls `call-core::grant`. Every existing croft-stack enforcement
row must still pass **unchanged** — a changed row is a semantics change and stops the
phase. ARCHITECTURE.md declares the new edge (croft → croft-stack, build-time). The bump
rule is written down: a croft rev bump in croft-stack is a decision (audit check 47c
already reminds), and **a matcher semantics change ships to admit before any client relies
on it** (server-first, as the contract's own ordering). Deploy: staging first — staging
rehearses the next artifact — then production, owner-authorized.

**C3a — the pin and the call.**
- **Call chain:** HTTP `/grantCall` → `mint.rs` (the block now at `:428–443`) →
  `call_core::grant::admits` → `social_tree_core::connections::mutual`, with admit's
  `resolver.mutuals` (`resolver.rs:168`) producing the edges.
- **Wiring test:** the existing `tests/mint.rs::a_mutual_mints_and_a_one_way_follower_does_not`
  (the pinned row), unchanged, which must go RED when `caps.rs`'s matcher is deleted and
  GREEN only when `mint.rs` calls the core.
- **Depends on:** C2b on croft `main`; P0.1, P0.2; claim `croft-stack--admit-pin`.
- **Write-set:** `relay/source/crates/croft-relay-admit/Cargo.toml` with `Cargo.lock` (one
  unit), `src/caps.rs`, `src/mint.rs`. `tests/caps.rs` (28 tests) is re-pointed or retired
  here too; if that makes a fourth file, it becomes C3a-2 before the deletion.
- **Risks:** any enforcement row changing; the two toolchains; the larger dependency surface
  in a production server.
- **Done when:** (behavioural) a mutual is minted a call token and a one-way follower is
  refused, decided by the shared core; (verification) from `relay/source`,
  `cargo test --locked -p croft-relay-admit --test mint` and the full `cargo test --locked`.
- **Validation:** moderate: tests, then the staging listener in C3c.

**C3b — the declared edge and the bump rule.**
- **Call chain:** not code.
- **Wiring test:** `bash .claude/bin/workspace-audit.sh`: check 47c must list the new pin.
- **Depends on:** C3a.
- **Write-set:** `CroftC/.claude/ARCHITECTURE.md` (the croft → croft-stack build-time edge),
  `CroftC/.claude/SHARED-CODE.md` (the pin's row and the server-first bump rule), croft-stack
  `CHANGELOG.md`.
- **Risks:** the workspace layer is a separate repo and PR.
- **Done when:** (behavioural) the architecture card names the edge and the audit reports the
  pin; (verification) `bash .claude/bin/workspace-audit.sh` shows check 47c naming croft.
- **Validation:** narrow.

**C3c — the deploy.**
- **Call chain:** release-admit workflow → staging listener → production.
- **Wiring test:** not a unit test: a production-minted token for a real mutual, and a refusal
  for a one-way follower, read from the journal.
- **Depends on:** C3a, C3b merged; the owner's authorization for production.
- **Write-set:** croft-stack deploy pins (the version file the release reads) and a
  `sessions/` record; `CroftC/.claude/DEPLOYED.md` is generated, never hand-edited.
- **Risks:** a refusal that used to be an admit on the live call path.
- **Done when:** (behavioural) production admit decides mutuals with the shared core;
  (verification) the staging and production journals show one admit and one refusal for the
  two test accounts.
- **Validation:** external write: staging rehearsal, then a supervised production converge
  with read-back. States: built → merged → deployed → observed.

### C4 — the clients adopt it

`croft-ffi` exposes `call-core::grant`; Android's `Callability.kt` keeps only its port (the
AppView lookup, now producing `Edge`s) and renders the core's verdict, including
`Unknown` as words rather than *not callable*. The macOS shell uses the same. Device
verification on both phones (claim `testbed--*`; TESTBED.md step 0 re-sign-in). connect's
`resolver.js` stays JS: a SHARED-CODE register row + TODO.

**C4a — across the FFI.**
- **Call chain:** generated Kotlin/Swift `grantAdmits(...)` → `ffi/src/rules.rs` (beside
  `dial_plan:328`) → `call_core::grant::admits`.
- **Wiring test:** a new case in `ffi/tests/call_pins.rs` and one in the Kotlin JVM bindings
  test that `make bindings` runs, both calling the exported function. RED before the export.
- **Depends on:** C3c observed (server first).
- **Write-set:** `ffi/src/rules.rs`, `ffi/tests/call_pins.rs`, `ffi/kotlin/src/test/kotlin/WiringTest.kt` (the
  test `make bindings` runs).
- **Risks:** a uniffi enum with a fieldless variant crosses with an empty message (the S1
  lesson): every variant carries a `reason`.
- **Done when:** (behavioural) Kotlin and Swift can ask the core "may this proof use this
  grant" and read the reason; (verification) `make bindings` and
  `cargo test -p croft-ffi --test call_pins`.
- **Validation:** narrow.

**C4b — Android.**
- **Call chain:** `MainViewModel.resolveCallability` (`:54`) → `Callability.resolve` → the
  AppView lookup (kept, now producing edges) → `uniffi.croft_ffi` grant function → the screen
  via `CallabilityStatus`.
- **Wiring test:** a new journey in `workflow/CallabilityJourneyTest.kt`: "the lookup fails →
  the card says it could not check, and does not say not callable", over the real ports
  against `FixtureExchange`. RED today (the lookup failure returns `false`, Verified
  Assumption 6).
- **Depends on:** C4a; Open Question 1.
- **Write-set:** `caps/Callability.kt`, `caps/CallabilityStatus.kt`,
  `workflow/CallabilityJourneyTest.kt`.
- **Risks:** `Callability.State` gains an arm; every `when` over it must be exhaustive.
  `caps/CallabilityTest.kt` may need rows moved; if so that is a fourth file and splits.
- **Done when:** (behavioural) with the AppView unreachable, the callee card says it could not
  check; with it reachable, the answer matches the server's; (verification)
  `cd android && ./gradlew testDebugUnitTest --tests '*CallabilityJourneyTest*'`, then
  `make gate`.
- **Validation:** moderate: tests, then C4d on hardware.

**C4c — macOS.** Fields wait on **P0.5**: the shell has no callability surface today
(Verified Assumption 12), so its call chain and wiring test cannot be written from code that
exists. If P0.5 finds no call site, this part is dropped with the reason recorded, or becomes
an owner question.

**C4d — the copy registered, and the phones.**
- **Call chain:** not code.
- **Wiring test:** the device run: both phones, one mutual pair and one one-way pair, the
  callee card read on each.
- **Depends on:** C4b; a `testbed--<resource>` claim and the device queue.
- **Write-set:** `CroftC/.claude/SHARED-CODE.md` (the `resolver.js` row), connect `TODO.md`
  (the retire-or-replace item), `ops/RUNBOOK-two-device-call-test.md` (the run's section).
- **Risks:** OAuth dies after about six days idle (step 0); a reinstall clears identity.
- **Done when:** (behavioural) on both phones the card's answer agrees with what the server
  then does at dial; (verification) the runbook section, with the journal lines.
- **Validation:** broad: real devices against production.

### C5 — the PDS-direct source, measured

A `Pds` source port reading `app.bsky.graph.follow` via `listRecords` (forage
`js/substrates/pds-graph.js` is prior art, not a dependency). **Measure** call-time
latency for real accounts (median 337 / p90 1,530 follows per E146's crawl) with and
without a cache; the default flips only on the owner's call against the numbers.

- **Call chain, Wiring test, Write-set:** wait on **P0.6** (where the source ports live);
  not writable from code that exists today.
- **Depends on:** C4 complete; P0.6.
- **Risks:** a paged `listRecords` walk on the live call path; the E146 lesson.
- **Done when:** (behavioural) a verdict can be computed from the two people's own follow
  records, each edge marked `Pds`, and a table of measured latencies exists for the owner;
  (verification) named when P0.6 fixes the crate.
- **Validation:** broad: measured on real accounts; the default does not change in this phase.

### C6 — mute moves to connections

The mute set leaves `chat-core` for `social-tree-core::connections` as a local annotation
(never folded, never sent; a duration may be wall-clock locally, per E134). Chat keeps
honouring it; calling starts to. What a muted caller *experiences* is an Open Question.

**C6a — the annotation.**
- **Call chain:** none until C6b.
- **Wiring test:** C6b's.
- **Depends on:** C1a.
- **Write-set:** `core/social-tree-core/src/connections.rs`,
  `core/social-tree-core/tests/connections_table.rs`.
- **Risks:** the annotation drifting toward the fold (ADR-0002's refused drift).
- **Done when:** (behavioural) the connections module holds a mute set and answers "is this
  subject muted"; (verification) `cargo test -p social-tree-core --test connections_table`.
- **Validation:** narrow.

**C6b — chat reads it from there.**
- **Call chain:** `ChatSession` (ffi) → `chat_core::update` (`ToggleMute`, `SetMuted`,
  `update.rs:77` and `:84`) → the connections annotation → projection → `ffi/src/lib.rs:421,436` →
  `android/social` rendering.
- **Wiring test:** `ffi/kotlin/src/test/kotlin/WiringTest.kt` extended: toggle mute through the
  generated bindings, project, and read `muted == true` on the member and the line. It must
  fail if `chat-core` keeps its own set.
- **Depends on:** C6a.
- **Write-set:** `core/chat-core/src/model.rs`, `core/chat-core/src/update.rs`,
  `ffi/src/lib.rs` (only if the projection's source changes shape).
- **Risks:** the mute set has no stored form today (the effect is dropped at
  `ffi/src/session.rs:347`, Verified Assumption 10), so there is nothing to migrate, and
  this part does not add a store; whether mute gets one, and where, is the people plan's
  Open Question 4 and its PP-D3. If that answer lands first, this part is re-read against it.
- **Done when:** (behavioural) muting a person in the social app still marks their lines and
  their member row, with the set held by connections; (verification) `make bindings`, then
  `make gate`.
- **Validation:** moderate.

**C6c — calling honours it.** Not writable today: the mute set is keyed by `PrincipalId`
(a persona key) and a caller is known by DID, and nothing relates the two (Verified
Assumption 11). Waits on Open Questions 4 and 7. Question 7 is asked in two sibling plans
and answered in neither yet: the persona-identity plan's question 16 (walked in its task
IF.5, written back here by its IF.7b) and the people plan's Open Question 4.

### C7 — Close-out

Outcome Summary; Status; deferred work filed (E120's binding, the PDS default, radius beyond
one hop); the E134 roadmap row in discovery updated (retire-by partially met after C1/C6);
the State cell of this plan's row in the parent plan's family table updated (a discovery PR);
the claim file removed; the worktree removed; Discoveries, each answering "which pass should
have caught this?".

## Open Questions

Owner-owned unless marked. Tags are proposed.

1. **The failed-lookup divergence** — **PHASE-GATED (C2a, C4b):** it fixes a row of the
   table. admit refuses `Unavailable`, Android says *not mutual*. Recommended: `Unknown`
   everywhere, rendered as words — but it is the owner's.
2. **`expires.at` malformed** — **PHASE-GATED (C2a):** admit denies, the reference engine
   admits. Which is the contract? (Likely a connect contract clarification — v2.1 or v3.)
3. **`SubjectId`** — **PHASE-GATED (C1a):** a fresh opaque newtype over a hashed DID, or reuse
   `PrincipalId`? The E120 binding (later plan) is what eventually relates the two; reusing
   now would pre-empt it. Recommended: a fresh newtype.
4. **A muted caller (C6c)** — **PHASE-GATED (C6c):** does the call fail, ring silently, or go
   unanswered with no signal? Each says something different to Alice.
5. **The lexicon questions from connect #10** — **PHASE-GATED (C2a):** connect #10 is merged;
   its seven questions are roadmap E161 and still open (`type` vs `$type`, datetime format,
   rkey kinds). They touch the same records; settle them before C2a freezes a parser.
6. **The widening the messaging family owed this plan** — **ANSWERED 2026-12-21** (was
   BLOCKING). The family had named this file as the home of "the people in your graph", which
   it does not contain: it holds one kind of edge, an atproto follow between DIDs, used for
   one question (may this person call me), plus a mute set. The owner was asked where that
   home lives, with option 4 widening and un-parking this plan so a pairing is a second kind
   of connection beside a follow, option 5 a new small people plan with this plan staying
   parked as the calling-side rule, and option 6 no separate owner. The owner's answer,
   verbatim: *"I think 5 and that includes 4 potentially?"*
   What that settles here:
   - The people plan (`plans/2026-12-21-plan-people.md`, tasks PP.1a, PP.1b, PP.2a, PP.2b,
     PP.3, PP.4) is the home. This plan is not widened and not un-parked. It remains the
     calling-side rule, which the people plan may later read or absorb when a follow becomes
     a second kind of connection in the same graph. That later step is designed in neither
     plan.
   - Whether a pairing is an edge in this module: no. A pairing stays a store record (the
     identity-and-pairing plan's M3.4a) that the people plan's projection reads; this
     module's one edge kind stays the follow.
   - What each relationship grants, and what "remove" means: the people plan's Open
     Questions 1 and 2, with the removal itself still the delivery-engine plan's M2.7a.
   - Whether a follow and a pairing can disagree: the people plan's Open Question 6.
   - Whether the M2 people list can ship while this plan is PARKED: yes. The people plan's
     tasks name no task of this plan as a dependency.
   - Whether `SubjectId` must cover both a DID and a persona key: not settled by the answer.
     It stays inside question 3, and what relates the two is the persona-identity plan's
     design (its task IF.5).
7. **Muting across the two identities** — **PHASE-GATED (C6c), open:** you mute a person by
   their persona key in chat; a call arrives from a DID. Until something relates the two
   (E120, out of scope here), "a muted person cannot ring you" cannot be built. Either C6c
   waits for that relation, or calling keeps its own mute keyed by DID. The same question is
   asked in two sibling plans, and it is answered there, not here:
   - the persona-identity plan's question 16, "When a mapping exists, does calling's rule
     read it?" (walked in its task IF.5; that plan states it gates C6c, and its task IF.7b
     writes the owner's answer into this question);
   - the people plan's Open Question 4, "Mute, block and remove: one thing, two or three?"
     (walked before its PP.2), which also decides whether mute gets a store and where it
     lives, the set C6a and C6b would move.
   C6c stays unwritable until both are answered.

Decided by agent: tasks keep their ids and are split with letters (C1a/C1b, C2a/C2b, C3a–C3c,
C4a–C4d, C6a–C6c), because four of the six phases had an honest write-set above three files.
Decided by agent: the close-out is numbered C7, because the plan's phases are C-numbered.
Decided by agent: in `android/social` this plan follows the family's ownership rule (the
social-app plan owns layout, wording and composables; the sibling task owns the engine call,
the FFI surface and the journey test; the sibling's wiring lands first), because every plan
that writes the module states the same rule (cross-plan check, finding 9).
Decided by agent: the close-out updates the parent's State cell for this plan, because only
three of the nine children did (cross-plan check, finding 28).
Decided by agent: where the Rust source ports live is a discovery task (P0.6), not an owner
question, because it is an engineering-internal placement.

## Adjacent, explicitly OUT of scope

E120's binding fact and contract v3 (the next consumers); radius beyond one hop (E146:
a background walk with an "as of" stamp, not a slider stop); forage's ring (TS; Track A
question 1); R5–R8 of the one-stream plan; publishing `ing.croft.*` lexicons (#22).

## Documentation Impact

Each update sits in the phase that makes its reference stale.

- `core/social-tree-core/src/connections.rs`, `core/call-core/src/grant.rs` (new files) —
  searched `mod connections`, `mod grant`, `SubjectId`, `connections.rs`, `grant.rs` across
  croft `core`, `ports`, `ffi/src`, `docs`: 0 code hits; ADR-0002 names the aspect, not a path.
- croft `docs/adr/0002-core-layering.md` — connections has an occupant: **C1b**.
- croft `docs/ENFORCEMENT-SCENARIOS.md` — new client-half rows with `RUST:` pins: **C2b**.
- croft-stack `docs/ENFORCEMENT-SCENARIOS.md:45` — the row stays; its `PIN:` keeps naming
  `tests/mint.rs`: **C3a** confirms unchanged.
- `CroftC/.claude/ARCHITECTURE.md` (croft-stack card and the edges diagram) — the new
  build-time edge: **C3b**.
- `CroftC/.claude/SHARED-CODE.md` — the croft pin row and bump rule: **C3b**; the
  `resolver.js` copy row: **C4d** (`grep resolver.js`: 0 hits today, so the row is new).
- croft-stack deploy pins and `sessions/` — **C3c**; `CroftC/.claude/DEPLOYED.md` regenerates.
- croft `CHANGELOG.md` `[Unreleased]` — **C1b, C2b, C4b, C6b**; croft-stack `CHANGELOG.md` —
  **C3b**.
- croft `ops/RUNBOOK-two-device-call-test.md` — the device run: **C4d**.
- connect `TODO.md` — **C4d**.
- discovery `alpha/ROADMAP_TODO.md` E134 row — **C7**.
- The family's references to this file (parent plan family table and decisions 43, 50, 51
  and its open question 21; the social-app plan decision 9 and its Open Question 2; the
  identity-and-pairing plan's M3.4a and M3.4b) — no edit from this plan. Open Question 6 is
  answered, so each of those is re-pointed at the people plan by its own plan's edit, the
  same day. What should remain naming this file: the people plan (as the calling-side rule
  and for mute) and the persona-identity plan (its question 16 and task IF.7b).
- This file's Open Question 7 — edited by the persona-identity plan's IF.7b when its section
  5 is walked; no task of this plan schedules it.

## Review Log

- 2026-10-07 — Pass 1 drafted (croftc-06) from the owner's three decisions. Awaiting
  owner review; Phase 0 may run on the owner's go.
- 2026-10-27 — PARKED and landed as a draft (croftc-1b, owner). The session-state
  collision in the Concurrency Map is resolved (account-core). Nothing else re-read; the
  *Verified Assumptions* are from 2026-10-07 and say to re-check before relying.

### Pass 1: Gap-analysis step — 2026-12-21
Run in the session that wrote this plan's family, after compaction; not a fresh context
(owner's choice, flow item 3). This plan itself was written by croftc-06; the entries above
have no gap-analysis entry, so the skill's Compatibility rule required this step.
Reverse search terms: `mod connections`, `mod grant`, `SubjectId` (croft `core`, `ports`,
`ffi/src`: 0 hits); `connections-core` and `connections` (the nine sibling plans: parent 4
lines, social-app, identity-and-pairing 1 line; the other six: 0); `allab` (croft
`shell/apple`: 0; `android/app` main: 5 files; `ffi`, `core`, `ports`: 0); `muted|ToggleMute|SetMuted`
(`ffi/src` 6 lines, `android/social` 4 files); `mutual` (croft `docs/ENFORCEMENT-SCENARIOS.md`:
0); `resolver.js` (`CroftC/.claude/SHARED-CODE.md`: 0); `social-tree-core|call-core|CroftCommunity/croft`
(croft-stack relay manifests: 0); `croft-stack--admit-pin` (`.coordination/claims/`: no such
file; only `arecipe--landing-on-main.md`). Base: croft `origin/main` `97c41eb`, worktree HEAD
`739c50a` (croft #38, plans only); croft-stack `e53538e`; connect `00855fa`.
**Found:**
- The plan's admit paths omitted `relay/source/crates/`; the pinned test is in
  `tests/mint.rs`, not `src/mint.rs`; `MatcherVerdict` ends at `caps.rs:119`, not `:118`.
- The macOS shell has no callability surface, so "the macOS shell uses the same" had no call
  site (P0.5, C4c).
- The diagram's Rust source ports have no home; the only Rust AppView lookup is admit's own
  (P0.6, C5).
- Mute is keyed by persona key and calls arrive by DID; C6's "calling starts to" cannot be
  built without relating them (Open Question 7, C6c).
- Android's `State` has no arm for "could not ask"; C4b adds one.
- `call-core` has no dependencies today; C2a gives it its first.
- croft's enforcement matrix has no mutuals row; C2b's rows are new.
- connect #10 has merged since October; its questions live on as E161.
- The messaging family now names this plan as the home of the people view's facts and rules,
  which it does not contain (Open Question 6, BLOCKING).
- C1a and C2a land with no production caller until C3a; stated in their Call chain fields.
**Concurrency:**
- One-line sequential map added. Neighbours re-read: session-state still unbuilt; the
  family's M3.4 and M2.7 recorded as neighbours.
**Changed:**
- Added: Delivery shape, the sequential line, per-phase fields, P0.5 and P0.6, C7 close-out,
  Open Questions 6 and 7 with tags on all seven, Execution Log, Next pass.
- Split by letter: C1 (a, b), C2 (a, b), C3 (a, b, c), C4 (a, b, c, d), C6 (a, b, c).
- Verified Assumptions rewritten and re-dated; Documentation Impact expanded to named files
  and phases; path and line corrections in the Problem Statement table and D3.
- Phase 0 tasks given Probe / Success criteria / Disposition.
**Confirmed:**
- The three engines, their divergence on a failed lookup and on a malformed date, the
  enforcement row and its pin, the CISS pin as precedent, the two toolchain pins, `PrincipalId`,
  the mute set's location, the session-state resolution, and every workspace rule cited.
- The owner's decisions D1–D3 are untouched.

### Pass 1: Gap-analysis step, cross-plan re-check — 2026-12-21
Input: the cross-plan agreement check of the ten-plan family (a fresh agent, read-only;
`worktrees/drystone-apply/grounding/review-2/K-cross-plan-agreement-check.md`). Four of its 28
findings name this plan (1, 18, 27, 28); the ownership ruling for finding 9 also applies.
**Found:**
- Finding 28, confirmed: C7 did not update the parent's State cell for this plan.
- Finding 9, by ruling: this file said the social-app plan "owns `android/social`" without the
  family's shared rule for who owns what inside the module.
- Finding 1, confirmed on this side: the social-app plan's A4 depends on this plan being walked
  and accepted, and this plan is PARKED and blocked on Open Question 6. Not stated here before.
**Changed:**
- C7 gains the State-cell update.
- The neighbour note and a `Decided by agent` line state the ownership rule in the family's
  words; C6b is named as a sibling under it (engine call and bindings test, no Kotlin).
- The family note says A4 waits on the Open Question 6 walk by name.
**Confirmed:**
- Finding 1's dependency of A4 on this plan is left for the owner (it is the Open Question 6
  walk, P1-2 in the feature's ledger); nothing is resolved here.
- Findings 18 and 27 are the parent's to fix (Open Question 6 missing from the parent's open
  questions; the parent calling this plan "untouched"); this file's side is accurate: question
  6 is tagged BLOCKING and the Status line records today's Pass 1.
- Finding 36 (checked and consistent): this plan cites parent decisions 43, 50 and 51 correctly.
- No ADR number is claimed here (the only ADR named is the existing 0002), no sibling plan is
  cited by line number, and no discovery task of another plan is cited. Status stays PARKED.

### Pass 1: Gap-analysis step, walk answers applied — 2026-12-21
Input: the owner's walk answers in the feature's ledger (`worktrees/drystone-apply/ROADMAP-DECISIONS.md`,
"The Pass 1 walk: answers", "the last four items", the carried items, and the two DRAFTED
notes). Applied by a fresh agent that edited this file only. Base: croft `origin/main`
`a5a154f` (croft #38 merged; `git diff --stat 97c41eb a5a154f` is one plan file, no code),
discovery `origin/main` `1c3be6b`; this work rides croft #39 and discovery #89, both open.
The family is twelve plans.
**Found:**
- P1-1, answered *"12"*: this plan waits on the parent's ACCEPTED as well as on the un-park.
  The header said only PARKED.
- P1-2, answered *"I think 5 and that includes 4 potentially?"*: the people plan is the home
  of the graph; this plan stays the calling-side rule. Open Question 6 was BLOCKING on
  exactly this.
- P1-3, answered *"8"*: the persona-identity plan exists. Its question 16 is this plan's
  Open Question 7 seen from the design side, and it names C6c as gated.
- Re-reading mute against the people plan's Verified Assumptions: this file's line numbers
  for the mute intents and effect were wrong (`:141–142`, `:164–165`, `update.rs:78–85`), and
  it called the mute set "persisted". The code has `ToggleMute` at `model.rs:141`, `SetMuted`
  at `:143`, `PersistMuted` at `:167`, `update.rs:77` and `:84`, and the session drops the
  effect at `ffi/src/session.rs:347`. Which pass should have caught it: the first
  gap-analysis step, which confirmed "the mute set's location" without opening the session.
- The people plan's PP.1a and this plan's C1a both add a line to
  `core/social-tree-core/src/lib.rs`, and PP.1a and C1b both edit ADR-0002's connections
  passage. Shared files, not dependencies.
**Changed:**
- Header: a "What this plan waits on" paragraph with the P1-1 quote; the Family paragraph
  rewritten around the P1-2 quote; "seven Open Questions" corrected to the six still open.
- Open Question 6 marked ANSWERED with the quote, and each sub-decision it listed given its
  new home (people plan Open Questions 1, 2 and 6; M3.4a; M2.7a) or kept (the `SubjectId`
  part, under question 3).
- Open Question 7 cross-referenced to the people plan's Open Question 4 and the
  persona-identity plan's question 16; it stays open and PHASE-GATED (C6c). C6c's text says
  the same.
- Verified Assumption 10 corrected and extended (mute is not stored); Verified Assumption 16
  added (the two sibling plans and the questions cited).
- C6b's Call chain line numbers corrected; C6b's Risks replaced: there is no stored form to migrate, and the store question is the
  people plan's.
- Concurrency Map: the family note updated for the answer; neighbour notes added for the
  people plan and the persona-identity plan.
- Delivery shape (Calendar), Documentation Impact (family references) and Next pass updated.
**Confirmed (gap-analysis step re-run on the changed parts):**
- Dependencies are still acyclic. No task of this plan depends on a task of the people plan
  or the persona-identity plan except C6c, which waits on their answers; the people plan's
  Depends-on lines name PP, M2.1, M2.7a and M3.4a only; the persona-identity plan's IF.7b
  writes to this file and reads nothing from it.
- No write-set changed, so all remain within three files.
- Nothing here depends on the work the walk moved (P1-5 dormancy and re-entry, P1-6 the
  relay-dependent cellular leg); P1-8 and P1-9 name nothing in this plan (it builds no
  invariant-checked M1 code and reads no phone data).
- Carried items: this file holds no device tag (`grep -c '\[device'`: 0), no release task
  and so no dry-run tag, and no reference to "MR's results file".
- D1 to D3 and every task id are untouched. Status stays PARKED.

## Execution Log

(empty; nothing has started)

## Next pass

Paste: `/phase-plan pass2 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-10-07-plan-connections-core.md`

- **Plan:** croft `plans/2026-10-07-plan-connections-core.md`. Status PARKED; Pass 1, its
  gap-analysis step and the walk answers are on it.
- **Base:** croft `origin/main` `a5a154f`, discovery `origin/main` `1c3be6b` (re-check:
  `git -C <repo worktree> rev-parse origin/main`); croft-stack `e53538e`; connect `00855fa`.
  Pull requests croft 39 and discovery 89 are open and carry the family's twelve plans.
- **Branch / worktree:** `claude/drystone-apply`,
  `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft` (plans only; the build,
  when it starts, takes its own worktree).
- **Pass file:** `skills/phase-plan/pass2.md`.
- **Commit OK:** none standing; the main session commits plan edits.
- **Locked decisions:** D1 (both sources, AppView default), D2 (mutuals rule, then mute), D3
  (admit depends on the core); owner 2026-12-21: building waits on the parent's ACCEPTED
  (*"12"*); the people plan is the home of the graph and this plan stays PARKED as the
  calling-side rule (*"I think 5 and that includes 4 potentially?"*).
- **Open items:** Open Questions 1 to 5 and 7, all PHASE-GATED. Question 7 is answered in
  the persona-identity plan (its question 16) and the people plan (its Open Question 4), not
  here. Question 6 is ANSWERED.
- **Risk targets for Pass 2, in order:** (1) mute: C6 moves a set that is not stored, while
  the people plan asks where mute lives and whether to store it, so two plans may place the
  same thing; (2) C1a and C2a as tested code with no caller until C3a; (3) the server taking
  a client repo as a dependency across two toolchains (P0.1, P0.2, C3a); (4) the two
  identities, persona key and DID (questions 3 and 7), now designed in the persona-identity
  plan; (5) the Android `State` change and its exhaustive `when`s; (6) C3a's write-set if
  `tests/caps.rs` must move; (7) the shared files with the people plan
  (`core/social-tree-core/src/lib.rs`, ADR-0002).
- **Next deliverable:** a `### Pass 2: Independent review — <date>` entry with every reviewer
  claim re-checked. **Done when:** each finding is folded in or answered, and the owner-owned
  ones are walked.
