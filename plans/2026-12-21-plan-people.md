# People — the home of your graph: who you have paired with, how they are added and removed, what the connection grants

date: 2026-12-21
**Status: DRAFT.** Pass 1 and its gap-analysis step done 2026-12-21, and the owner's Pass 1 walk
answers applied the same day; next Pass 2. Nothing below is started. This is one plan of a family
of twelve (the parent, nine children, this plan and the persona-identity plan); it is new on
2026-12-21, written at the owner's
decision of that day (ledger item P1-2: *"I think 5 and that includes 4 potentially?"*): a new
small plan owns the facts and rules about the people you have paired with, and is written so
that it can later take in a second kind of connection.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestones M2 (the simple people list, plan decision 51) and M3 (the full
people view); owned ids PP.1, PP.2, PP.3, PP.4.
**Waits on:** the parent plan ACCEPTED (M0.6); the delivery-engine plan's M2.1 and M2.7a for
PP.1; the identity-and-pairing plan's M3.4a for PP.2; the owner's answers to the open questions
each task names.
**What may start before ACCEPTED: nothing of this plan.** ANSWERED 2026-12-21 (ledger item
P1-1), the owner's words: *"12"*. Option 12 was "looking may start, building waits": only the
real-constraints plan's witnessed run and its reading tasks may start early. Every task here,
the discovery tasks PP-D1 to PP-D4 included, waits on the parent ACCEPTED.
**Standing principle (first line of every milestone):** all with local authority, REQUIRING no
central authority or processing, BUT able to leverage it when desired.
**Evidence:** every Success and Exit states `tag (fidelity rung, stand-ins)` in the spec's A.9
terms (plan decision 23). **Paths:** paths are relative to this repository (croft) unless they start `alpha/` or `beta/`, which are in discovery; `§` and `P2:` cite the Drystone spec in discovery `beta/drystone-spec/`.
**Family note.** The social-app plan owns the screen, its layout and its wording (plan decisions
45 to 51). This plan owns the facts and rules behind it. The parked connections plan
(`plans/2026-10-07-plan-connections-core.md`) stays parked and stays the calling-side rule
("are we mutuals", between atproto accounts). The persona-identity plan (discovery
`alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md`, design only, tasks IF.1 to
IF.8) owns how an atproto account relates to a persona; its IF.5 is where the second kind of
connection gets its footing. Sibling plans are cited by task id and plan name.

## Problem Statement

The owner said that pairing with a person is adding them to your own social graph and that the
graph is a view they want (plan decision 43: *"when yo uare signing to exchange w/ a person you
are really adding them to your own social graph, we want that view as well"*). The family then
named the parked connections plan as the home of that graph (plan decision 50). The first pass
over that plan showed it holds one thing: atproto follows between two accounts, used to answer
"may this person call me", plus a mute set. It has no notion of a person you paired with (its
Open Question 6).

Meanwhile the pieces of a paired person are spread over three plans with nothing that says what
a person is:

1. The delivery-engine plan's M2.1 persists a peer so the app finds it again after a restart.
2. The delivery-engine plan's M2.7 removes a peer locally (take-back).
3. The identity-and-pairing plan's M3.4 stores a `PairingRecord`: whose root, which client,
   when, how.
4. The chat core already keeps a personal mute set, keyed by persona key
   (`core/chat-core/src/model.rs:103`), which is dropped at the session and never stored
   (`ffi/src/session.rs:347`).
5. The social-app plan draws a people list in M2 (A3) and a people view in M3 (A4), and says
   itself that it must not invent the facts (its A4 Risks).

Without one owner, the people list in M2 would be whatever the peer table happened to hold, the
people view in M3 would be a second reading of the pairing records, and nobody would have
decided what being connected lets a person do, what removing someone means for them, or how the
list is named and ordered.

## Approach

One pure projection, and one page of rules.

```
 delivery M2.1 persisted peers ─┐
 delivery M2.7a removed set ────┤        (the session reads the store; the core reads nothing)
 identity M3.4a PairingRecord ──┤  PP.2
 chat-core mute set (PP-D3) ────┘
                 ▼
   social-tree-core::people   (pure: no I/O, no clock, no atproto types)
     project_people(inputs) -> PeopleView { people: [PersonRow] }
     PersonRow { who: PrincipalId, connections: [ConnectionKind], … }
                 ▼
   croft-ffi  ChatSession::people()          (PP.1b, PP.2b)
                 ▼
   android/social  People screen             (social-app plan A3, A4)
```

1. **The rules page**, `docs/PEOPLE.md`: what a person in your graph is, how one is added, how
   one is removed, what a connection grants. It starts with what the engine does today and what
   the owner has decided, and names each undecided rule as open, citing the question below.
2. **The projection**, a new module `core/social-tree-core/src/people.rs`: a pure function from
   facts the session hands it to the list the screen draws. It does not store anything and does
   not move M2.1, M2.7 or M3.4 out of their plans; it reads what they persist.
3. **The read across the FFI**, `ChatSession::people()`: the one call the People screen makes.
4. **Room for a second kind of connection.** A person's row carries a closed set of connection
   kinds. Today the set has one member, a pairing. An atproto follow would be a second member.
   That is the whole of what is built for it now (see Reasoning). What relates a follow's
   account to a paired person's persona is designed in the persona-identity plan's IF.5, not
   here.

## Reasoning

**Why a new plan (the owner's choice, ledger P1-2).** Three options were put to the owner:

- **Option 4, widen and un-park the connections plan** so a pairing becomes a second kind of
  connection beside a follow. One home, as first pictured; but it mixes two identity systems
  that nothing relates yet (a paired person is known by persona key, a follow is between
  atproto accounts; the link is E120, designed in the persona-identity plan's IF.5, and is not
  built), and the M2 people list would wait on
  restarting a parked plan whose remaining work is the calling-side rule and a server deploy.
- **Option 5, a new small people plan** for messaging; the connections plan stays parked as
  the calling-side rule; the two meet when persona and atproto account are linked.
- **Option 6, no separate owner:** the identity-and-pairing plan owns the person facts. Fewest
  parts, but "your social graph" would not be a named thing anywhere.

The owner chose 5 and asked whether it includes 4 potentially. It does, in this sense: this
plan is the home of the graph, a pairing is its first kind of connection, and it is shaped so a
follow can be a second kind in the same graph later, at which point the connections plan's
mutual rule is read by, or folds into, this plan. That later step is not designed here and the
connections plan is not un-parked. It waits on the persona-identity plan's IF.5 being walked:
that plan's questions 14 (what a mapping between an account and a root is, and where it lives)
and 17 (whether a persona may have no external identity at all) both gate it, and its IF.7a
carries the answers into this plan's note on a second kind of connection.

**Why the projection lives in `social-tree-core`.** ADR-0002 (`docs/adr/0002-core-layering.md:52-66`)
says the connections aspect is foundation-layer and "lands beside the fold as its own
module(s)", and lists what hangs on an edge: edges outward, bindings, grants, and the personal
annotations mute and block. The connections plan's C1 would add `social-tree-core::connections`
beside it. A people module in the same crate is the sibling that later meets it. Rejected: a
module in `chat-core` (the people list is not a chat concern, and ADR-0002 warns against a pond
owning its own copy of who people are); a new `people-core` crate (a crate for one function).

**Why a projection and not a new table.** Three plans already persist the facts. A fourth copy
would have to be kept in step with them. A pure function over what they hold cannot drift from
them, and it is testable without a store.

**Why a closed set with one member is not speculative.** The owner asked for the plan to be
able to take in the follow. A row that says "connected by: pairing" costs one enum and makes
the later change an added value and a compile error at every match, instead of a new field on
every reader. Nothing else is built for the follow: no atproto type, no source port, no link
between a persona key and an account. A person with a pairing and no atproto account is the
only case this plan builds, so nothing here assumes an external identity exists (the
persona-identity plan's question 17 asks whether that stays allowed; this plan works either
way).

**What is not this plan's.** The screen and every word on it (social-app plan). The pairing
act and its record (identity-and-pairing M3.4). The local take-back and its refusal
(delivery-engine M2.7). Removal from a shared Group, which is a governance act (B+6, B+7). The
link between a persona key and an atproto account (E120; the persona-identity plan's IF.5).
How a device joins a persona, what a lost or rotated root means, and what attestation is (the
persona-identity plan's IF.1, IF.2 and IF.5). The calling-side mutual rule and the server's
use of it (connections plan).

**Assumptions.** That M2.1 and M2.7a persist enough to name a peer by persona key (PP-D1; the
pairing code itself carries no persona key today, Verified Assumption 3). That the product
rules below are the owner's and are answered before the task that needs each.

## Verified Assumptions

Checked 2026-12-21 against the croft worktree at HEAD `b62c14c` (`origin/main` `a5a154f`).
Anything not listed is unverified. Base re-read when the walk answers were applied, the same
day: croft `origin/main` `a5a154f` (unchanged), worktree HEAD `9053ca0`; discovery `origin/main`
`1c3be6b`, worktree HEAD `ff65dac`. The commits between are plan files only; rows 1 to 12 cite
code and are unaffected. Rows 13 to 15 describe sibling plan text as it read at drafting; row 16
was added at the re-read.

| # | Claim | Evidence |
|---|---|---|
| 1 | There is no people module, type, FFI read or rules page today | `grep -rnE 'PeopleView\|PersonRow\|ConnectionKind\|project_people\|PEOPLE\.md\|people_pins\|mod people' croft` (rs, kt, md, toml, swift; `target/` excluded) → 0 hits; discovery plans and spec → 0; croft-stack, connect, CISS, croft-pwa → 0 |
| 2 | The local store holds one local-truth fact, the group title | `ports/store-redb/src/local.rs` is 41 lines: `group_title` `:16`, `put_group_title` `:33`; no peer, pairing or removed-peer table |
| 3 | Today's pairing code carries no persona key | `ports/transport-iroh/src/pairing.rs:62-72`: `PairingBlob { card, key_package, group_id }`; `grep -n -i principal` on that file → 0 |
| 4 | A personal mute set exists in the chat core, keyed by persona key | `core/chat-core/src/model.rs:103` (`muted: BTreeSet<PrincipalId>`), intents `:141, :143`, effect `:167`; drawn at `core/chat-core/src/project.rs:41, :56` |
| 5 | The mute set is not stored: the session drops the effect | `ffi/src/session.rs:347`: `Effect::PersistMuted(_) => Ok(())`, with a comment that it has no home in the store yet |
| 6 | The persona key type is `PrincipalId`, 32 opaque bytes, ordered | `core/social-tree-core/src/model.rs:62` |
| 7 | `social-tree-core` forbids clock reads mechanically, and CI checks it for wasm | `core/social-tree-core/clippy.toml:3-10`; `.github/workflows/ci.yml` `core-purity` job: `cargo check -p social-tree-core --target wasm32-unknown-unknown` and `cargo clippy -p social-tree-core -- -D warnings --force-warn missing_docs` |
| 8 | The core's modules are registered in `lib.rs`; there is no `connections` or `people` module | `core/social-tree-core/src/lib.rs:29-36` (admission, charter, metrics, model, ports, project, update, wire) |
| 9 | ADR-0002 places the connections aspect, including mute and block, in the foundation layer under its own plan | `docs/adr/0002-core-layering.md:52-66` |
| 10 | The FFI's chat object is `ChatSession`; it has no people read | `ffi/src/lib.rs:456-571` (open, create_group, dispatch, view, …, accept_record) |
| 11 | The Android surface pairs through `pairWith(code)` and has no list of people | `android/social/src/main/java/ing/croft/social/SocialSurface.kt:147`; five source files, none named for people |
| 12 | The declared gate is `make gate`; mutation testing for this crate has a recipe | `Makefile:73-77`; `core/social-tree-core/MUTATION.md` (`cargo mutants -p social-tree-core -j 4 --timeout 120`) |
| 13 | The prefix PP is unused | `grep -rnE '\bPP\.[0-9]'` over croft plans and discovery `alpha/plans` → 0 |
| 14 | The family calls the home of the graph "the social-graph plan" in three files | `grep -rln 'social-graph plan'` → the social-app plan, the identity-and-pairing plan, the parent (15 lines in all) |
| 15 | What the sibling tasks say they will persist (plan text, not code; none is built) | delivery-engine M2.7a: "`store_redb::local` (a removed-peers set)"; identity-and-pairing M3.4a: "a `PairingRecord` table beside the group title", provenance a closed set of three (scan, typed, archive), "this record feeds it and is not a graph edge" |
| 16 | The persona-identity plan exists and names this plan as a consumer | discovery `alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md`: tasks IF.1 to IF.8, discovery IF.D1 to IF.D3; its Serves line names "the people plan's later second kind of connection"; IF.5's wiring check has this plan's later-connection note cite its section 5 after IF.7; IF.7a's write-set includes this file; its questions 6, 14, 15 and 17 each say they gate the people plan |

Not verified, carried as discovery: how M2.1 names the peer it persists (PP-D1); whether the
session can learn a paired peer's persona key before M3 (PP-D2).

## Documentation Impact

Reverse search for every name this plan adds is Verified Assumption 1 (0 hits everywhere).

- `docs/PEOPLE.md` — new; created by PP.1a, extended by PP.2a and PP.3.
- `docs/adr/0002-core-layering.md` — the connections-aspect passage (`:52-66`) gains one
  sentence naming the people module as the paired-person half of that aspect, and that mute's
  eventual home is decided with the connections plan's C6; PP.1a. If the reviewer of that
  change judges it a new decision and not a note, it is recorded as an ADR at the next free
  number at write time (no number is named here).
- `core/social-tree-core/README.md` — module list gains `people`; PP.1a.
- `CHANGELOG.md` `[Unreleased]` — an entry when the people read first reaches a consumer
  (PP.1b), and when the row gains how and when (PP.2b).
- `TODO.md` — rows for PP opened when the plan starts; closed at PP.4.
- The parent's family table (discovery) — a row for this plan; the State cell updated at
  PP.4. The edit is the parent's, by a discovery pull request.
- Sibling plans that say "the social-graph plan" (Verified Assumption 14) — reworded by their
  owners to name this plan; listed in the Review Log, not edited here.
- This plan itself — its note on a second kind of connection (Approach item 4, Reasoning, Open
  Question 6) is re-pointed at the walked section by the persona-identity plan's IF.7a, after
  IF.5 is walked. That edit is IF.7a's, in its croft pull request.
- No runbook and no `ENFORCEMENT-SCENARIOS.md` row is added unless PP.3 adds a refusal
  (then the row goes where the delivery-engine plan's D10 puts social refusals).

## Delivery shape

- **Pull requests.** Three, in order: PP.1 (a and b together, so the pure module never sits on
  main without its caller); PP.2 (a and b together); PP.3. PP.4 rides the last one. Each is
  rebased on `origin/main`, opened without asking, and merged with a merge commit only on the
  owner's word.
- **Worktree.** `worktrees/people/croft`, branch `claude/people`, created when PP.1 starts,
  with a `FEATURE.md`. It does not exist today.
- **Gates.** croft's declared gate is `make gate`, run with the pinned toolchain
  (`PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"`), named in the
  output before each push. CI: `core-purity`, `ports-and-ffi`, `shell-apple`, `gate`,
  `security / deps`, `security / secrets`.
- **Device runs.** None of this plan's own. The people list is seen on phones in the
  delivery-engine plan's M2.7d and M2.6b runs and the identity-and-pairing plan's M3.3c run;
  those tasks carry the device tags and the test-bed claim.
- **`android/social`.** This plan writes no Kotlin. The family's ownership rule applies: "The
  social-app plan owns layout, wording and composables. The sibling task owns the engine call,
  the FFI surface and the journey test. Where both touch one Kotlin file, the sibling's wiring
  lands first and the social-app task follows." Here the sibling's part ends at the generated
  binding for `ChatSession::people()`; the journey test that reads it is A3's and A4's.
- **Contested surfaces.** Landing on `main` needs a claim file in `.coordination/claims/`.
  `ffi/src/session.rs` and `ffi/src/lib.rs` are written by many family tasks; this plan's parts
  are small and rebased last.
- **Calendar.** PP.1 cannot start before M2.1 and M2.7a are on main; PP.2 before M3.4a.
- **Rollback.** Each pull request is one revert. Nothing here writes to a store or a server,
  so a revert leaves no data behind.

## Concurrency Map

All tasks sequential: PP.1b reads what PP.1a defines, PP.2 widens the same type and the same
FFI record, and PP.3 reads both.

## Phases

### Phase 0: Discovery

No production code. Run when the task that needs each is about to start; results go into
Verified Assumptions with evidence.

- [ ] **PP-D1: How does M2.1 name the peer it persists, and what does M2.7a's removed set key
  on?**
  - **Probe:** read `ports/store-redb/src/local.rs` and `ffi/src/session.rs` on main after
    the delivery-engine plan's M2.1 and M2.7a have landed; record each table's key and value.
  - **Success criteria:** a written answer of the form "persisted peers are keyed by X; the
    removed set is keyed by Y", with file and line. If X or Y is not a persona key, the answer
    names how a persona key is reached from it, or that it cannot be.
  - **Disposition:** throwaway (no code).
- [ ] **PP-D2: Before M3, can the session name a paired peer by persona key at all?**
  - **Probe:** the pairing code carries none (Verified Assumption 3). Read where the session
    learns a member's principal today (the members pane in `ffi/src/lib.rs:298-313` and the
    record claims) and whether that is available for a peer that paired but is not yet in a
    group.
  - **Success criteria:** yes with the call that yields it, or no with what the M2 list can
    honestly show instead. A "no" is taken to Open Question 5.
  - **Disposition:** throwaway.
- [ ] **PP-D3: Where does the mute set live when PP.2 starts?**
  - **Probe:** `ffi/src/session.rs:347` drops it today. Read whether any landed task has
    given it a store by then, and whether the connections plan is still parked.
  - **Success criteria:** "stored at T, read by C" or "still dropped". Feeds Open Question 4.
  - **Disposition:** throwaway.
- [ ] **PP-D4: What does `cargo mutants` need for one new module in `social-tree-core`?**
  - **Probe:** read `core/social-tree-core/MUTATION.md` and run the tool's listing mode for
    the module's file only, in a detached scratch worktree with no shared target directory.
  - **Success criteria:** the exact command PP.1a's last step runs, and its mutant count.
  - **Disposition:** keep-as-fixture (the command goes into `MUTATION.md` in PP.1a).

**Done when:** PP-D1 and PP-D2 are answered before PP.1 starts, PP-D3 before PP.2, PP-D4
before PP.1a's last step.

### PP.1 — The M2 list: who you have paired with (two parts)

- [ ] **PP.1 The people list's facts for M2.** A person in the list is a peer you paired with
  and have not removed. Serves the social-app plan's A3 and plan decision 51. *Gates:* M2.1,
  M2.7a, PP-D1, PP-D2.

- [ ] **PP.1a The rules page and the pure projection.**
  **Goal:** one function turns "the peers this phone has paired with" and "the peers this phone
  has removed" into the list the screen draws, and one page says what the list means.
  **Changes:**
  - [ ] Tests first, in `core/social-tree-core/tests/people_pins.rs`, named for behaviour:
    a paired peer is listed; a removed peer is not listed (pending Open Question 2, which
    decides whether it is absent or shown as removed); a peer paired twice is one person;
    the same inputs in any order give the same list (a property test over permutations); an
    empty input gives an empty list, not an error; every row says it is connected by a
    pairing. Each is watched to fail before the module exists.
  - [ ] `core/social-tree-core/src/people.rs` with its `pub mod people;` line in `lib.rs`
    (one unit): `ConnectionKind` (a closed set, one member today), `PersonRow`, `PeopleView`,
    `project_people`. No clock, no I/O, no atproto type. The order of the list is by persona
    key until Open Question 3 is answered, so the output is deterministic.
  - [ ] `docs/PEOPLE.md`: what a person is, how one is added (by pairing; the three
    provenances of plan decision 39 are all pairings), how one is removed (local take-back,
    delivery-engine M2.7; not removal from a shared Group), and a section "Not decided yet"
    listing Open Questions 1 to 8 by number, with the persona-identity plan's question number
    beside each of 6, 7 and 8. With it, the one-sentence note in ADR-0002 and
    the module line in the crate README (same commit; docs of the same unit).
  - [ ] Last step: the mutation run PP-D4 names, survivors triaged as equivalent or real gap,
    after the green state is committed.
  **Call chain:** none on its own: the module's first caller is PP.1b. PP.1a and PP.1b land in
  one pull request so the module is never on main without a caller.
  **Wiring test:** PP.1b's. This part's own tests prove the function, not the wiring, and the
  part is not called done until PP.1b's wiring test is green.
  **Depends on:** PP-D1, PP-D2 (the input shapes); PP-D4 before the last step.
  **Write-set:** `core/social-tree-core/src/people.rs` with the `lib.rs` line;
  `core/social-tree-core/tests/people_pins.rs`; `docs/PEOPLE.md` with the ADR-0002 sentence
  and the README line.
  **Risks:** the docs unit is three files counted as one; Pass 2 should test that. If PP-D2
  answers "no", the row cannot be keyed by persona key in M2 and the type changes shape.
  **Done when:**
  1. *Behavioural:* given the facts a phone holds, the list of people it would show is
     computed by one function with no store and no clock.
  2. *Verification:* `cargo test -p social-tree-core --test people_pins`, then
     `cargo check -p social-tree-core --target wasm32-unknown-unknown` and the crate's
     clippy line from the `core-purity` job. Both under the pinned toolchain.
  **Validation:** narrow; `Verified (rung A, real types, no transport)` is not claimed, since
  nothing normative is asserted.

- [ ] **PP.1b The read across the FFI.**
  **Goal:** the People screen has one call to make.
  **Changes:**
  - [ ] Test first, `ffi/tests/people_pins.rs` (new): open a session on a real redb store,
    pair with a peer through the session's own pairing path, read `people()` and find the
    peer; remove the peer through M2.7a's call and find the list changed; close and reopen
    the store and read the same list. RED at start.
  - [ ] `ffi/src/session.rs`: read M2.1's peers and M2.7a's removed set, call
    `project_people`. A store read that fails is an error, never an empty list.
  - [ ] `ffi/src/lib.rs`: `ChatSession::people()` and the record types it returns, exported.
  **Call chain:** generated Kotlin `ChatSession.people()` → `ffi/src/lib.rs` → `Session` in
  `ffi/src/session.rs` → `store_redb::local` reads → `social_tree_core::people::project_people`.
  **Wiring test:** `ffi/tests/people_pins.rs::a_paired_peer_is_listed_and_a_removed_one_is_not_after_restart`.
  **Depends on:** PP.1a; the delivery-engine plan's M2.1 (the persisted peer) and M2.7a (the
  removed set).
  **Write-set:** `ffi/src/session.rs`; `ffi/src/lib.rs`; `ffi/tests/people_pins.rs`.
  `CHANGELOG.md` `[Unreleased]` is written in the same commit (the workspace rule; counted
  with the FFI surface it describes).
  **Risks:** `session.rs` and `lib.rs` are touched by M2.7a and M2.7c in the same milestone;
  rebase last. A list that silently shows nobody when the store read fails would be the
  repository's "never report an outcome you did not observe" defect; the test asserts the
  error.
  **Done when:**
  1. *Behavioural:* a caller of the bindings can ask who this phone has paired with, and
     the answer survives a restart and reflects a removal.
  2. *Verification:* `cargo test -p croft-ffi --test people_pins`, then `make gate`.
  **Validation:** moderate. Seen on screen when the social-app plan's A3 lands, and on two
  phones in the delivery-engine plan's M2.7d and M2.6b runs.

### PP.2 — The M3 view: how and when, on each person (two parts)

- [ ] **PP.2 The people view's facts for M3.** Each person's row gains how and when they were
  paired, from the pairing record. Serves the social-app plan's A4 people part. *Gates:*
  M3.4a, PP-D3, Open Questions 3 and 4.

- [ ] **PP.2a The row gains how and when.**
  **Changes:** tests first in `people_pins.rs`: a row carries the provenance (one of scan,
  typed, archive) and the time the shell passed in at pairing; a person with two pairing
  records shows the rule Open Question 3's answer gives (earliest, latest or all); provenance
  never changes whether a person is listed (plan decision 39: context, never a gate), asserted
  for all three values. Then `people.rs`. Then `docs/PEOPLE.md`.
  **Call chain / Wiring test:** PP.2b's.
  **Depends on:** PP.1; the identity-and-pairing plan's M3.4a (the record's fields as built).
  **Write-set:** `core/social-tree-core/src/people.rs`;
  `core/social-tree-core/tests/people_pins.rs`; `docs/PEOPLE.md`.
  **Risks:** the time is a local clock reading recorded at pairing; the core only carries it.
  **Done when:** 1. *Behavioural:* the list says, per person, how and when. 2. *Verification:*
  `cargo test -p social-tree-core --test people_pins` and the purity checks of PP.1a; the
  mutation run again, since the logic changed.
  **Validation:** narrow.

- [ ] **PP.2b The view across the FFI.**
  **Changes:** test first in `ffi/tests/people_pins.rs`: pair by each of the three
  provenances, read `people()`, find how and when on each row after a restart. Then
  `ffi/src/session.rs` reads `PairingRecord`s (M3.4a's listing) in place of the bare peers;
  `ffi/src/lib.rs` widens the record.
  **Call chain:** as PP.1b, with M3.4a's listing as the source.
  **Wiring test:** `ffi/tests/people_pins.rs::each_person_shows_how_and_when_they_were_paired_after_restart`.
  **Depends on:** PP.2a; M3.4a. This is the read the identity-and-pairing plan's M3.4b calls
  "a surface method that hands a contact's record to the screen"; one of the two plans builds
  it, not both (Review Log, hand-offs).
  **Write-set:** `ffi/src/session.rs`; `ffi/src/lib.rs`; `ffi/tests/people_pins.rs`.
  **Done when:** 1. *Behavioural:* the bindings hand the screen each person with how and
  when. 2. *Verification:* `cargo test -p croft-ffi --test people_pins`, then `make gate`.
  **Validation:** moderate; seen on phones in the identity-and-pairing plan's M3.3c run.

### PP.3 — What a connection grants

- [ ] **PP.3 The grant rule, written once.** Today the engine's behaviour is the rule by
  accident: a paired peer's messages are accepted, a removed peer's are refused (M2.7a). What
  a connection should grant is the owner's (Open Question 1), and so is what removal means for
  the other person (Open Question 2).
  **Goal:** the rule the owner gives is one pure function with a table test, stated on the
  rules page, and the session's accept path asks it.
  **Changes / Call chain / Wiring test / Write-set:** cannot be written before Open Questions
  1 and 2 are answered; they are named then, and the gap-analysis step and Pass 3 are re-run on
  this task. If the answers are "pairing grants messaging and nothing else; removal is
  one-sided and silent", the task is the table test and the page, and no behaviour changes. If
  an answer adds a refusal, it gains a row in the enforcement matrix (delivery-engine D10) with
  one fixture it must refuse and one it must pass.
  **Depends on:** PP.2; Open Questions 1 and 2.
  **Risks:** writing a grant rule before calling exists in this app invites a rule for a
  capability nobody can use; the task builds only what the answers name.
  **Done when:** 1. *Behavioural:* the rules page states what a connection grants, and a test
  fails if the engine does otherwise. 2. *Verification:* named when the task is specified.
  **Validation:** moderate.

### PP.4 — Close-out

- [ ] **PP.4 Close-out.** Outcome Summary; Status; the parent's family row and State cell
  updated (a discovery pull request); `TODO.md` rows closed; deferred work filed with ids (the
  second kind of connection and its dependence on E120 and on the persona-identity plan's IF.5;
  mute's home, with the connections plan's C6); the worktree removed; Discoveries, each answering "which pass should have caught
  this?".

**Exit.** The People screen's list in M2 and its view in M3 are drawn from one projection
with one rules page behind it; nothing normative is claimed and no A.9 tag is carried.

## Open Questions

All are the owner's; none is decided here. Each is walked one per message before the task it
gates.

1. **What does being connected grant?** — **PHASE-GATED (PP.3).** Facts: pairing today lets a
   peer's messages be accepted; calling in this app does not exist yet (the single app is plan
   decision 46, later). Options: messaging only; messaging now and calling when the apps merge;
   a per-person choice. Rationale for the tag: nothing before PP.3 depends on it.
2. **What does removing a person mean?** — **PHASE-GATED (PP.1a for the list; PP.3 for the
   rule).** Facts: M2.7 is a local act; the removed peer's offers are refused with a reason
   that their own phone is told. Options: the person vanishes from your list, or stays shown
   as removed; removal is one-sided, or the other phone drops you too; the other person is
   told, or only sees refusals; a removed person can be paired again freely, or only by you.
3. **How is a person named, and how is the list ordered and grouped?** — **PHASE-GATED (PP.1a
   for order; PP.2a for names).** Facts: nothing names a person today but a key; a group title
   is local truth and never sent (`local.rs`); the pairing record has no name field in M3.4's
   text. Options: your own local name for each person; a name they assert on their card
   (identity-and-pairing M3.2); both, yours winning; order by name, by recency of pairing or
   of contact; a note field or none.
4. **Mute, block and remove: one thing, two or three?** — **PHASE-GATED (PP.2).** Facts: a
   mute set exists and is not stored (Verified Assumptions 4, 5); ADR-0002 names mute and
   block as annotations on the edge; the connections plan's C6 would move mute there and its
   Open Question 7 notes a mute by persona key cannot stop a call that arrives by atproto
   account. Options: the people row shows muted and this plan gives mute a store; mute stays
   with the chat core until the connections plan restarts; block is a separate act or is
   "remove".
5. **What may the M2 list show before a person can be named by persona key?** —
   **PHASE-GATED (PP.1), asked only if PP-D2 answers "no".** Options: the list waits for M3;
   it shows a short form of what it has, said plainly; M2.1 is widened to record the key.
6. **Can a pairing and a follow disagree, and who wins?** — **ADVISORY until a second kind of
   connection is planned.** Facts: persona key and atproto account are not linked (E120). The
   link is the persona-identity plan's IF.5, and three of its questions come first and are
   walked there, not here: 14 (what a mapping is and where it lives), 16 (whether calling's rule
   reads a mapping; also the connections plan's Open Question 7) and 17 (whether a persona may
   have no external identity at all, in which case a person in this list may have a pairing and
   never a follow). This question stays open and is walked after IF.5; nothing here depends on
   it.
7. **What does the list show when a person's root changes?** — **ADVISORY; the same question as
   the persona-identity plan's question 6 (IF.2), which is its home.** Facts: a person is keyed
   here by persona key; if a lost or stolen root is replaced by a new one, this projection
   would show a second person unless told the two are one. Stays open; walked there. Nothing
   before PP.4 depends on it, since no root rotation exists in code.
8. **Does a row show whether a person is attested?** — **ADVISORY; the same question as the
   persona-identity plan's question 15 (IF.5), which is its home.** Facts: provenance is context
   and never a gate (plan decision 39); whether a pairing by scan counts as attestation, and
   whether anything is shown, is undecided. Stays open; walked there. PP.2a shows provenance
   as recorded and claims nothing about attestation.

Decided by agent: the projection is a module in `social-tree-core`, because ADR-0002 places
the connections aspect there and the connections plan's module would be its sibling.
Decided by agent: this plan reads what M2.1, M2.7a and M3.4a persist and moves none of them,
because a fourth copy of the same facts would have to be kept in step.
Decided by agent: a row carries a closed set of connection kinds with one member today,
because the owner asked that the plan can take in a follow, and nothing else is built for it.
Decided by agent: the list is ordered by persona key until Open Question 3 is answered,
because a deterministic order is needed for tests and any other order is a product choice.
Decided by agent: the FFI tests go in a new `ffi/tests/people_pins.rs`, because
`session_pins.rs` is written by many family tasks in the same milestones.
Decided by agent: PP.1a and PP.1b, and PP.2a and PP.2b, each land as one pull request,
because a pure module with no caller on main is dead code.
Decided by agent: this plan carries no device tag, because its results are seen in device
runs the sibling plans already own.
Decided by agent: no ADR number is named; a decision record, if one is needed, takes the next
free number at write time.

## Review Log

### Pass 1: Gap-analysis step — 2026-12-21

Run in the session that wrote this plan, after compaction; not a fresh context (owner's
choice, flow item 3). The plan was drafted and checked in the same sitting.
Reverse search terms: `PeopleView`, `PersonRow`, `ConnectionKind`, `project_people`,
`PEOPLE.md`, `people_pins`, `fn people`, `mod people`, `PP-D[0-9]`, `PP.[0-9]`, over croft
(rs, kt, md, toml, swift), discovery `alpha/plans` and `beta/drystone-spec`, and croft-stack,
connect, CISS, croft-pwa: 0 hits for every term. `social-graph plan`: 15 lines in three
sibling files. Base: croft `origin/main` `a5a154f`, worktree HEAD `b62c14c`; discovery
`origin/main` `1c3be6b`, worktree HEAD `549411d`.
**Found:**
- The pairing code carries no persona key (`pairing.rs:62-72`), so "a person" in M2 may not be
  nameable by persona key at all. Made PP-D2 and Open Question 5.
- The mute set is dropped at the session and never stored (`session.rs:347`). A people row
  that says "muted" would read a set that does not survive a restart. Made PP-D3 and Open
  Question 4.
- The identity-and-pairing plan's M3.4b plans "a surface method that hands a contact's record
  to the screen", which is PP.2b's read. Stated in PP.2b; the sibling's side is not edited.
- The identity-and-pairing plan's M3.4a says its record "is not a graph edge". That agrees
  with this plan: the record is a fact this projection reads.
- Neighbours: one open croft pull request, #39, this family's own branch; no `people`
  worktree or branch exists; no other plan in `plans/` names a people module; ADR numbers
  0001 to 0004 exist and the session-state plan holds the next.
- Value domains: the connection-kind set has one value written and one matched; the
  provenance set is M3.4a's three values, read from that plan's text, not from code (the type
  does not exist yet), so PP.2a depends on M3.4a as built.
**Concurrency:**
- No changes; the map is one line and sequential.
**Changed:**
- PP.1 and PP.2 were each one task with a four-file write-set; split into a and b.
- PP.3 was drafted with a call chain; removed, because every field depends on two owner
  answers.
- A planned "seam for a second kind" task was dropped; it is a paragraph in Reasoning and an
  advisory question, since nothing is built for it.
**Confirmed:**
- No cycle: M2.1 and M2.7a → PP.1 → A3 → M2.7d → M2.6b; M3.4a → PP.2 → A4's people part.
  PP.1 does not depend on M2.7c (the binding for "remove"), and M2.7c does not depend on PP.1.
- Every file and line cited in Verified Assumptions was opened today.
- Hedges: none left; each "may" is a discovery task or an open question.

**Hand-offs the family needs, not made here (each is another plan's edit):**
- Social-app plan: A3 depends on PP.1b; A4's people part depends on PP.2b in place of "the
  social-graph plan walked and accepted"; its Open Question 2 points here; decision 9's
  wording names this plan.
- Identity-and-pairing plan: M3.4a's Risks and M3.4b name this plan; M3.4b keeps the export
  and leaves the contact read to PP.2b.
- Delivery-engine plan: M2.7a notes that PP.1b reads its removed set.
- Connections plan: Open Question 6 marked answered by the owner on 2026-12-21, pointing
  here; Open Question 7 cross-referenced to this plan's Open Question 4.
- Parent: a family row for this plan; the social-graph row reworded; glosses on decision rows
  43, 50 and 51; open question 21 marked answered.
- Persona-identity plan (added when the walk answers were applied): nothing owed. It already
  names this plan in its Serves line, IF.5, IF.7a and questions 6, 14, 15 and 17.

The ledger records the hand-offs above as changes to apply to each sibling in the same step
that applied the walk answers here; whether each is made is read from the sibling, not from
this list.

### Pass 1: Gap-analysis step, walk answers applied — 2026-12-21

Applied by a fresh agent from the ledger (`ROADMAP-DECISIONS.md`, sections "The Pass 1 walk:
answers", "The Pass 1 walk: the last four items", "Pass 2, carried items for other plans", and
the two DRAFTED notes). Base: croft `origin/main` `a5a154f`, worktree HEAD `9053ca0`; discovery
`origin/main` `1c3be6b`, worktree HEAD `ff65dac`. Pull requests croft #39 and discovery #89 are
open and carry this work. The family is twelve plans.
**Found:**
- P1-1, the owner's words *"12"* (looking may start, building waits): this plan had no line
  saying what may start early. Nothing of it may.
- P1-3, the owner's word *"8"*: the persona-identity plan now exists. This plan was drafted
  before it and named E120 alone as the link between a persona key and an atproto account.
  That plan's IF.5 designs the link, its IF.7a edits this file, and its questions 6, 14, 15 and
  17 say they gate this plan. Question 16 is the connections plan's Open Question 7.
- Two of those (6, a changed root; 15, attestation) had no counterpart question here.
- P1-2, the owner's words *"I think 5 and that includes 4 potentially?"*: already the basis of
  this plan; no text changed.
- P1-4 and P1-7 (the persona-identity plan's questions 4 and 12): no question here is the same
  question.
- P1-5, P1-6, P1-8: no task here depends on dormancy or re-entry, on M4.4 or M5, or on an MH
  invariant. P1-9: this plan reads no phone data.
- Carried items: this plan has no device tag, no release task (so no dry-run tag), and no
  mention of "MR's results file".
- Sibling task ids, read again in the siblings as they stand (other agents were editing them
  at the same time, so this is a reading at one moment): delivery-engine M2.1, M2.6b, M2.7a,
  M2.7c, M2.7d, D10; identity-and-pairing M3.2, M3.3c, M3.4a, M3.4b; social-app A3, A4;
  connections C1, C6, Open Questions 6 and 7. All exist under those ids. No sibling yet cited a
  PP id at the time of the reading.
**Changed:**
- Header: the walk-applied status, the family of twelve, a "What may start before ACCEPTED"
  line marked ANSWERED with the quote, and the persona-identity plan in the family note.
- Approach item 4, Reasoning (three places) and "What is not this plan's": the link is cited
  as the persona-identity plan's IF.5, with its questions 14 and 17.
- Open Question 6 points at the persona-identity plan's questions 14, 16 and 17 and stays open.
  Open Questions 7 and 8 added as pointers to its questions 6 and 15; both stay open there.
- PP.1a's rules page lists Open Questions 1 to 8. PP.4 files the deferred second kind against
  IF.5 as well as E120.
- Verified Assumption 16 added; the base re-read recorded. Documentation Impact names IF.7a's
  later edit to this file.
- Hand-offs below: the persona-identity plan's side added.
**Confirmed (gap-analysis re-run on the changed parts):**
- Dependencies still acyclic. No PP task depends on an IF task: Open Questions 6, 7 and 8 are
  ADVISORY and gate nothing built here. IF.7a writes to this file after IF.5 and depends on no
  PP task.
- Write-sets unchanged, each within three files. The one task text changed (PP.1a's rules
  page) adds no file.
- Nothing here depends on work the walk moved (dormancy and re-entry out of M1; the relay
  cellular leg into M5).
- No hedge added: each new "whether" is an open question with a named home.

## Execution Log

(empty)

## Next pass

Paste: `/phase-plan pass2 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-people.md`

- **Plan:** the path above. **Pass file:** `skills/phase-plan/pass2.md` in the installed
  coding-agents checkout. A fresh session is recommended; this pass was not fresh.
- **Base:** croft `origin/main` `a5a154f`, discovery `origin/main` `1c3be6b`; pull requests
  croft #39 and discovery #89 are open and carry the family of twelve plans; re-check with
  `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft rev-parse origin/main`.
  **Branch and worktree:** `claude/drystone-apply`,
  `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft`. The build worktree
  `worktrees/people/croft` does not exist yet.
- **Commit OK:** none standing for this plan; the main session commits plan edits.
- **Locked decisions (do not reopen):** a new people plan is the home of the graph, able to
  take in a follow later (owner, ledger P1-2); the connections plan stays parked; the
  social-app plan owns the screen (plan decision 50); a simple people list in M2 and the full
  view in M3 (plan decision 51); all three provenances are pairings and never a gate (plan
  decision 39); take-back is local and before the first release (plan decision 30); nothing
  of this plan starts before the parent is ACCEPTED (owner, ledger P1-1, *"12"*); the link
  between an account and a persona is designed in the persona-identity plan (owner, ledger
  P1-3, *"8"*).
- **Open items:** Open Questions 1 to 5 (owner's, none walked); Open Questions 6 to 8, which
  wait on the persona-identity plan's walk of its questions 6 and 14 to 17; PP-D1 to PP-D4
  (none run); the hand-offs listed in the Review Log, to be confirmed made by reading each
  sibling and the parent.
- **Risk targets for Pass 2, in order:**
  1. PP.1a's docs unit counts three files as one; is that an honest atomic unit.
  2. PP.1a has no caller until PP.1b; is "one pull request" enough to keep dead code off main.
  3. PP-D2: if a paired peer cannot be named by persona key before M3, is PP.1 buildable.
  4. PP.2b and the identity-and-pairing plan's M3.4b both describe the contact read.
  5. PP.3 has no fields; is a task that waits wholly on two answers a task or an open question.
  6. `ConnectionKind` with one member: does it earn its place or is it speculative.
  7. Whether mute belongs in this plan at all before the connections plan restarts.
  8. Open Questions 7 and 8 point at another plan's questions; does keying a person by
     persona key survive a changed root, or does PP.1a's row need an identity that outlives
     the key.
  9. Every sibling id cited here was read while the siblings were being edited; read them
     again.
- **Deliverable of Pass 2:** three reviewers, one per lens, their claims re-checked, a
  `Pass 2: Independent review` entry. **Done when:** every finding is applied, dropped with a
  reason, or put to the owner.
