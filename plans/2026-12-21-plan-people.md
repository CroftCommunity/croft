# People — the home of your graph: who you have paired with, how they are added and removed, what the connection grants

date: 2026-12-21
**Status: DRAFT.** Pass 1 and its gap-analysis step done 2026-12-21, and the owner's Pass 1 walk
answers applied the same day. Pass 2 done 2026-12-21. Pass 3 done 2026-12-21: not confirmed
ready as a whole, judged per task (PP.1a and PP.1b are specified and wait only on their named
gates; PP.2 waits on Open Question 9, BLOCKING; PP.3 is not specified and cannot be executed
until Open Questions 1 and 2 are answered). Cross-plan reconcile applied 2026-12-22 (Review
Log). Next is execution, after the parent is ACCEPTED.
Nothing below is started. This is one plan of a family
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
each task names. **Does not wait on the persona-identity plan:** no PP task is gated on any of
its questions or on IF.5 (Decided by agent, below, for the owner's override). PP.1, and through
the social-app plan's A3 the first release (M2.6), needs nothing from that plan. PP.2 meets it
only at one remove: PP.2 waits on M3.4a, and the identity-and-pairing plan's M3.1 waits on that
plan's walked sections. Its answers to questions 6, 15 and 17 arrive here later as edits by its
IF.7a and may add to a row; none changes what PP.1 to PP.3 build first.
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
 chat-core mute set ────────────┘  (only if Open Question 4 puts "muted" on the row; PP-D3)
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
   here. The set lists kinds; it does not make them alike. A pairing is a key binding and a
   way to reach a person. A follow is a signal of regard and never grants what a pairing's key
   binding does: the spec keeps the two kinds of relationship apart ("two distinct kinds of
   relationship that must not be conflated ... Blur them and trust leaks into key access",
   P1:427-431). And the two name different things: a pairing is with an identity, which is
   a persona's root key, and a follow is between addresses, which is what a DID is (the
   owner, 2026-12-22: "root key is the identity, DID is an address"; true-up decision 13,
   "DID = locator, root = standing", TU:94). A row is always keyed by the identity.

## Reasoning

**Why a new plan (the owner's choice, ledger P1-2).** Three options were put to the owner:

- **Option 4, widen and un-park the connections plan** so a pairing becomes a second kind of
  connection beside a follow. One home, as first pictured; but it mixes two identity systems
  that nothing relates yet (a paired person is known by persona key, a follow is between
  atproto accounts; since the owner's decision of 2026-12-22 these are said plainly as an
  identity and an address, not two identities, TU:94; the link is E120, designed in the persona-identity plan's IF.5, and is not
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
annotations mute and block. The connections plan's C1a would add `social-tree-core::connections`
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

**Assumptions.** That M2.1 and M2.7a persist enough to name a peer by the principal its pairing
code carries (PP-D1, and the requirements this plan hands those two parts, below; the code does
carry it, inside the key package, Verified Assumptions 3 and 17). That the product rules below
are the owner's and are answered before the task that needs each.

**What "persona key" means in M2, and what changes at M3.** Until the identity-and-pairing
plan's M3.1c lands, a phone's principal is the same bytes as its device key (Verified
Assumption 18). So an M2 row is keyed by a device key that happens to be typed `PrincipalId`:
one row is one install of the app, not one person. Two devices of one human are two rows, and a
phone that was reinstalled is a new row beside its stale one. This is the interim state the
true-up already records (croft is "non-conformant on §4.5 until the lineage work lands",
TU:93): the spec counts "one persona per rooting key pair and never clients or devices"
(P2:186). So no M2 row, and no count of M2 rows, is cited anywhere as a count of personae, and
`docs/PEOPLE.md` says in M2 that a row is an install. At M3.1c the principal becomes
the root key, and the identity-and-pairing plan's agent decision 2 says a v0.1.x install starts
as a new persona with no migration. What the people already in the M2 list become at that
update is not settled by any owner decision (parent rows 30 and 51 put a list with "remove" in
M2 and a fuller view in M3; neither says what carries over) and is Open Question 9. One thing
is fixed whatever the answer: the list never hides a peer this phone still stores and still
dials, because a hidden peer could not be removed (plan decision 30) and a list that is
silently short reports an outcome nobody observed.

**What this plan needs from the delivery-engine plan's M2.1a and M2.7a (stated now, read back
by PP-D1).** Those parts choose their own keys and have not started. For the list to be
buildable they must: (1) store, with each persisted peer, the principal read from the peer's
key package, and not only the dial card (the card holds an endpoint id, which equals the
principal today only by the S0 simplification); (2) key the removed set by that same principal,
or by a value from which it is reached; (3) name which object writes the persisted peer and by
which call, since pairing today is on the link and in Kotlin and the link holds no store
(Verified Assumption 19); (4) say at which moment a peer is persisted, one code read or both;
(5) say what pairing again does to an entry in the removed set. These are that plan's edits and
are listed in the Review Log, not made here.

## Verified Assumptions

Checked 2026-12-21 against the croft worktree at HEAD `b62c14c` (`origin/main` `a5a154f`).
Anything not listed is unverified. Base re-read when the walk answers were applied, the same
day: croft `origin/main` `a5a154f` (unchanged), worktree HEAD `9053ca0`; discovery `origin/main`
`1c3be6b`, worktree HEAD `ff65dac`. The commits between are plan files only; rows 1 to 12 cite
code and are unaffected. Rows 13 to 15 describe sibling plan text as it read at drafting; row 16
was added at the re-read. Re-read at Pass 2, the same day: croft `origin/main` `a5a154f`,
worktree HEAD `5f4a25a` (`git diff --name-only a5a154f..HEAD` lists files under `plans/` only);
discovery `origin/main` `1c3be6b`, worktree HEAD `2e7dbea`. Pull requests croft #39 and
discovery #89 are open and carry this work. Rows 3, 6, 9, 13, 14 and 16 were corrected and rows
17 to 21 added at Pass 2. Re-read at Pass 3, the same day: croft `origin/main` `a5a154f`,
worktree HEAD `2a11b2b` (`git diff --name-only a5a154f..HEAD` still lists files under `plans/`
only, so no cited code line moved); discovery `origin/main` `1c3be6b`, worktree HEAD `2e7dbea`.
Rows 22 and 23 added at Pass 3.

| # | Claim | Evidence |
|---|---|---|
| 1 | There is no people module, type, FFI read or rules page today | `grep -rnE 'PeopleView\|PersonRow\|ConnectionKind\|project_people\|PEOPLE\.md\|people_pins\|mod people' croft` (rs, kt, md, toml, swift; `target/` excluded) → 0 hits; discovery plans and spec → 0; croft-stack, connect, CISS, croft-pwa → 0 |
| 2 | The local store holds one local-truth fact, the group title | `ports/store-redb/src/local.rs` is 41 lines: `group_title` `:16`, `put_group_title` `:33`; no peer, pairing or removed-peer table |
| 3 | Today's pairing code has no principal field of its own; it carries the principal inside its key package (row 17) | `ports/transport-iroh/src/pairing.rs:62-72`: `PairingBlob { card, key_package, group_id }`; `grep -n -i principal` on that file → 0; an empty key package is refused on encode (`:82-86`) and on decode (`:247`) |
| 4 | A personal mute set exists in the chat core, keyed by persona key | `core/chat-core/src/model.rs:103` (`muted: BTreeSet<PrincipalId>`), intents `:141, :143`, effect `:167`; drawn at `core/chat-core/src/project.rs:41, :56` |
| 5 | The mute set is not stored: the session drops the effect. No shell can set a mute: nothing across the FFI sends the intent (added at the reconcile, 2026-12-22) | `ffi/src/session.rs:347`: `Effect::PersistMuted(_) => Ok(())`, with a comment that it has no home in the store yet. `grep -rnE 'ToggleMute\|SetMuted\|toggle_mute\|set_muted' ffi/src android/social/src` → 0 hits, 2026-12-22 |
| 6 | The persona key type is `PrincipalId`, 32 opaque bytes, ordered. Until M3.1c its value is the device key (row 18) | `core/social-tree-core/src/model.rs:62` |
| 7 | `social-tree-core` forbids clock reads mechanically, and CI checks it for wasm | `core/social-tree-core/clippy.toml:3-10`; `.github/workflows/ci.yml` `core-purity` job: `cargo check -p social-tree-core --target wasm32-unknown-unknown` and `cargo clippy -p social-tree-core -- -D warnings --force-warn missing_docs` |
| 8 | The core's modules are registered in `lib.rs`; there is no `connections` or `people` module | `core/social-tree-core/src/lib.rs:29-36` (admission, charter, metrics, model, ports, project, update, wire) |
| 9 | ADR-0002 places the connections aspect, including mute and block, in the foundation layer under its own plan | `docs/adr/0002-core-layering.md:52-67` |
| 10 | The FFI's chat object is `ChatSession`; it has no people read | `ffi/src/lib.rs:456-571` (open, create_group, dispatch, view, …, accept_record) |
| 11 | The Android surface pairs through `pairWith(code)` and has no list of people | `android/social/src/main/java/ing/croft/social/SocialSurface.kt:147`; five source files, none named for people |
| 12 | The declared gate is `make gate`; mutation testing for this crate has a recipe | `Makefile:73-77`; `core/social-tree-core/MUTATION.md` (`cargo mutants -p social-tree-core -j 4 --timeout 120`) |
| 13 | The prefix PP is used by this plan only; siblings cite its ids | At drafting `grep -rnE '\bPP\.[0-9]'` over croft plans and discovery `alpha/plans` → 0. At Pass 2, this file excluded → 83 lines, all citations of this plan's tasks |
| 14 | The family calls the home of the graph "the social-graph plan" in three files | `grep -rn 'social-graph plan'`, this file excluded, at Pass 2 → 14 lines: the social-app plan 6, the identity-and-pairing plan 4, the parent 4 (15 at drafting) |
| 15 | What the sibling tasks say they will persist (plan text, not code; none is built) | delivery-engine M2.7a: "`store_redb::local` (a removed-peers set)"; identity-and-pairing M3.4a: "a `PairingRecord` table beside the group title", provenance a closed set of three (scan, typed, archive), "this record feeds it and is not a graph edge" |
| 16 | The persona-identity plan exists and names this plan as a consumer | discovery `alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md`: tasks IF.1 to IF.8, discovery IF.D1 to IF.D3; its Serves line names "the people plan's later second kind of connection"; IF.5's wiring check has this plan's later-connection note cite its section 5 after IF.7; IF.7a's write-set includes this file; its questions 6, 15 and 17 said at Pass 2 that they gate PP.2a, PP.2a and PP.2b, and PP.1a and PP.3. Re-read at the reconcile, 2026-12-22: since that plan's third pass all three say "informs, and does not gate" (its agent decision 21, which changes back only if the owner overrides this plan's decision that no PP task waits); its question 14 gates only the second kind of connection this plan defers at PP.4; its IF.7a carries answers into this plan's Open Questions 6, 7 and 8 and the item PP.4 defers, and may add a stub where an answer would add to a person's row. The two plans agree |
| 17 | A paired peer's principal can be read today from the code it showed (PP-D2, answered at Pass 2 by reading) | `ports/keylayer-openmls/src/lib.rs:108-127` `principal_in_key_package`: the key package's credential holds the 32-byte `PrincipalId`. Every pairing code carries a key package: `SocialSurface.kt:131-133` always passes `session.mlsKeyPackage()`, and `pairing.rs:82-86, :247` refuse an empty one. `read_pairing_code` hands the key package to the caller (`ffi/src/link.rs:269-276`). The session already makes this read, inside `Session::invite` only (`ffi/src/session.rs:898-910`); no call returns it on its own, so a peer that paired and is in no group has no read today |
| 18 | In M2 the principal is the device key | `ffi/src/session.rs:137-138`: `DeviceId::new(signer.device_id().0)` and `PrincipalId::new(signer.device_id().0)`; the doc comment at `:122-126` calls it an S0 simplification. The link's endpoint key is the same key: `SocialSurface.kt:27, :111, :156` pass `deviceKey` to `GossipLink.start`; `ports/transport-iroh/src/transport.rs:190` `.secret_key(SecretKey::from_bytes(&key))` |
| 19 | Pairing is not on the session, and the link holds no store | `grep -n 'pub fn' ffi/src/session.rs` → 17 functions, none for pairing. Pairing is `read_pairing_code` (`ffi/src/link.rs:269`), `GossipLink::add_peer` (`:139`) and a Kotlin field `pairedPeer` (`SocialSurface.kt:149`). `ffi/src/link.rs:4`: "The session owns MLS state and the store; the link owns a socket and a swarm". `grep -n 'redb\|store' ports/transport-iroh/Cargo.toml` → two comment lines, no dependency. A second handle on an open store is refused (`ffi/tests/session_pins.rs:409-412`, redb's exclusive lock) |
| 20 | A table added later reads as empty on an older store, not as an error | `ports/store-redb/src/tables.rs:618-647`: `Db::open` runs `ensure_schema`, which opens every declared table in a write transaction |
| 21 | The crate README has no module list; the module map is the doc comment in `lib.rs`. No test in `ffi/tests` goes through `ChatSession` | `core/social-tree-core/README.md` is 17 lines of prose; `core/social-tree-core/src/lib.rs:15-27` is the map. `grep -rln ChatSession ffi/tests` → 0; `ffi/tests/session_pins.rs:12` imports `croft_ffi::session::Session`. `ChatSession::open` is public (`ffi/src/lib.rs:464`) |
| 22 | The FFI boundary logs with `tracing`, target `croft.ffi`: DEBUG for a crossing, WARN for a refusal, and a test pins that it does. The core crate has no logging dependency | `ffi/src/session.rs:131, :147, :199, :319` (`tracing::warn!` / `tracing::debug!` with `target: "croft.ffi"`); `ffi/tests/tracing_pins.rs:1-35` (a capture layer collecting level and target); `ffi/Cargo.toml:57, :69`; `core/social-tree-core/Cargo.toml` has `proptest` and `serde_json` as its only dev-dependencies and no `tracing` or `log` |
| 23 | The mutation tool takes a per-file filter in this workspace, and listing builds nothing (PP-D4's command half, answered at Pass 3 by a read-only listing) | cargo-mutants 27.1.0 at `~/.cargo/bin/cargo-mutants`, run under the pinned 1.97.1 toolchain from the croft worktree: `cargo mutants --list -p social-tree-core` → 722 mutants over 12 files; `cargo mutants --list -p social-tree-core -f core/social-tree-core/src/admission.rs` → 17, the same count that file has in the full listing; `git status --porcelain` unchanged after and no `mutants.out` created. The count for `people.rs` is not known: the file does not exist |

Not verified, carried as discovery: how M2.1 names the peer it persists, which call writes it
and when, and what the removed set keys on (PP-D1; none of it is built). PP-D2 is answered
(rows 17 and 18). PP-D4's command is answered (row 23); its mutant count is not.

## Documentation Impact

Reverse search for every name this plan adds is Verified Assumption 1 (0 hits everywhere).

- `docs/PEOPLE.md` — new; created by PP.1a, extended by PP.2a and PP.3.
- `docs/adr/0002-core-layering.md` — the connections-aspect passage (`:52-67`) gains one
  sentence naming the people module as the paired-person half of that aspect, and that mute's
  eventual home is Open Question 4's (the code comment at `ffi/src/session.rs:344-346` already
  names `store_redb::local`; the connections plan's C6a and C6b would move mute to the edge, and that plan says its C6 conforms to Open Question 4's answer); PP.1a. If the reviewer of that
  change judges it a new decision and not a note, it is recorded as an ADR at the next free
  number at write time (no number is named here).
- `core/social-tree-core/src/lib.rs` — the module map in its doc comment (`:15-27`) gains a
  `people` line, in the same edit as the `pub mod people;` line; PP.1a. The crate README has no
  module list and is not touched (Verified Assumption 21).
- `CHANGELOG.md` `[Unreleased]` — an entry when the people read first reaches a consumer
  (PP.1b), and when the row gains how and when (PP.2b).
- `TODO.md` — rows for PP opened in PP.1's opening commit (the commit that adds the worktree's
  `FEATURE.md` note of the start, before PP.1a's first test; bookkeeping, in no part's
  write-set); closed at PP.4.
- `core/social-tree-core/MUTATION.md` — gains the per-module command (Verified Assumption 23)
  and the triage summary; PP.1a's last step, its own commit after the green state is committed.
- The parent's family table (discovery) — the row exists (row 11, read at Pass 3); the State
  cell is updated at PP.4. The edit is the parent's, by a discovery pull request.
- Sibling plans that say "the social-graph plan" (Verified Assumption 14) — reworded by their
  owners to name this plan; listed in the Review Log, not edited here.
- This plan itself — its note on a second kind of connection (Approach item 4, Reasoning, Open
  Question 6) is re-pointed at the walked section by the persona-identity plan's IF.7a, after
  IF.5 is walked. IF.7a also carries that plan's answers into Open Questions 7 and 8 and the
  second-kind item PP.4 defers, and may leave a stub in Open Questions where an answer would
  add to a person's row. Those edits are IF.7a's, in its croft pull request.
- No runbook and no `ENFORCEMENT-SCENARIOS.md` row is added unless PP.3 adds a refusal
  (then the row goes where the delivery-engine plan's D10, now answered, puts social
  refusals: `docs/ENFORCEMENT-SCENARIOS-social.md`).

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
  delivery-engine plan's M2.6b run (its take-back rung; M2.7d is that scenario on the laptop
  and has no phone rung) and the identity-and-pairing plan's M3.3c run; M2.6 and M3.3c carry
  the device tags and the test-bed claim.
- **`android/social`.** This plan writes no Kotlin. The family's ownership rule applies: "The
  social-app plan owns layout, wording and composables. The sibling task owns the engine call,
  the FFI surface and the journey test. Where both touch one Kotlin file, the sibling's wiring
  lands first and the social-app task follows." Here the sibling's part ends at the generated
  binding for `ChatSession::people()`; the journey test that reads it is A3's and A4's.
- **Contested surfaces.** Landing on `main` needs a claim file in `.coordination/claims/`.
  `ffi/src/session.rs` and `ffi/src/lib.rs` are written by many family tasks; this plan's parts
  are small and rebased last.
- **Logging.** The core module logs nothing: it is pure and the crate has no logging
  dependency (Verified Assumption 22). The session logs at the boundary in the crate's existing
  form, target `croft.ffi`: DEBUG for a people read that succeeded, carrying counts only (rows
  returned, removed entries read, and from PP.2b rows with no pairing record); WARN for a read
  that failed, carrying the store's error. No log line carries a key or any other value that
  names a person; counts are enough to tell "the store held nobody" from "the read broke".
- **Checkpoints (which step broke).** Each is a commit, in this order, and each has one
  command that is green at it: (1) PP.1a tests and module: `cargo test -p social-tree-core
  --test people_pins`, the wasm check and the clippy line; (2) PP.1a mutation triage recorded;
  (3) PP.1b: `cargo test -p croft-ffi --test people_pins`, then `make gate`, then
  `grep -rn 'fun people(' ffi/kotlin/build/generated/uniffi` finds the generated method (the
  directory `env/gen-kotlin-bindings.sh:24` writes; zero hits means the export did not cross);
  (4) and (5) the same pair for PP.2a and PP.2b. A red command names the part. Each part's
  record goes in the Execution Log with the commit id.
- **Calendar.** PP.1 cannot start before M2.1 and M2.7a are on main; PP.2 before M3.4a.
- **Rollback.** Each pull request is one revert while it has no caller outside this plan.
  Once the social-app plan's A3 calls `people()`, reverting PP.1 alone breaks the Kotlin build
  and the take-back rung of M2.6b's run, so the order is A3's revert first, then PP.1's; the same holds for A4's
  people part and PP.2. Nothing here writes to a store or a server, so a revert leaves no data
  behind.

## Concurrency Map

All tasks sequential: PP.1b reads what PP.1a defines, PP.2 widens the same type and the same
FFI record, and PP.3 reads both.

## Phases

### Phase 0: Discovery

No production code. Run when the task that needs each is about to start; results go into
Verified Assumptions with evidence.

- [ ] **PP-D1: How does M2.1 name the peer it persists, which call writes it and when, and
  what does M2.7a's removed set key on?** Run twice: before PP.1, and again before PP.2 against
  the identity-and-pairing plan's M3.4a as built (its record is keyed by "whose root, which
  client", and at M3.1c the principal stops being the device key).
  - **Probe:** read `ports/store-redb/src/local.rs`, `ffi/src/session.rs` and `ffi/src/link.rs`
    on main after the delivery-engine plan's M2.1 and M2.7a have landed; record each table's
    key and value, and the function that writes each.
  - **Success criteria:** a written answer, with file and line, to each of:
    1. "persisted peers are keyed by X; the removed set is keyed by Y". If X or Y is not the
       principal from the peer's key package, how that principal is reached from it, or that
       it cannot be (then Open Question 5 is asked). An answer that leans on the endpoint id
       being the same bytes as the principal is recorded as "cannot be".
    2. Which object writes the persisted peer, and the call a Rust test makes to cause that
       write (PP.1b's test starts from it).
    3. The moment of the write: when this phone reads the other's code, or only once both
       codes have been read. `docs/PEOPLE.md` defines "paired" as that moment.
    4. What pairing again does to an entry in the removed set.
    5. Whether a stored value can fail to decode, so a failing read can be caused in a test.
    6. Second run only: whether the removed set's key joins to the pairing record's key, and
       whether an M2-written peer has a pairing record after the M3 update.
    7. Second run only: the call a Rust test makes to pair by each of the three provenances
       (PP.2b's test starts from it), and whether a pairing record can exist for a key that
       has no persisted peer (for instance after a removal). If that state can be reached,
       what the list does with it is asked of the owner as a new open question before PP.2a
       starts; PP.2a does not pick an answer.
  - **If item 2 finds no call a Rust test can make** (the peer is written only from Kotlin or
    from the link, which holds no store, Verified Assumption 19): PP.1b does not start. The
    finding goes to the delivery-engine plan as requirement 3 unmet. A test that writes the
    peer table directly in place of the real writer is not a substitute: it would stay green
    while the real writer used another key or encoding.
  - **Disposition:** throwaway (no code).
- [x] **PP-D2: Before M3, can the session name a paired peer by persona key at all?**
  **Answered at Pass 2, 2026-12-21, by reading: yes** (Verified Assumptions 17 and 18).
  Every pairing code carries a key package, and the key package's credential holds the
  principal; `principal_in_key_package` (`ports/keylayer-openmls/src/lib.rs:120`) reads it.
  Two limits. The session makes that read only inside `Session::invite`, so a peer that paired
  and is in no group is nameable only if the part that persists the peer makes the same read
  then (requirement 1 in Reasoning; checked by PP-D1). And in M2 that principal is the peer's
  device key, so the M2 row names an install, not a person. The task was not run early: the
  answer came from the review's own reading of the code, and nothing was built.
- [ ] **PP-D3: Where does the mute set live when PP.2 starts?**
  - **Probe:** `ffi/src/session.rs:347` drops it today. Read whether any landed task has
    given it a store by then, and whether the connections plan is still parked.
  - **Success criteria:** "stored at T, read by C" or "still dropped". Feeds Open Question 4.
  - **Disposition:** throwaway.
- [ ] **PP-D4: What does `cargo mutants` need for one new module in `social-tree-core`?**
  **Command half answered at Pass 3, 2026-12-21, by a read-only listing** (Verified Assumption
  23): `cargo mutants -p social-tree-core -f core/social-tree-core/src/people.rs -j 4 --timeout 120`,
  the crate's recipe with the file filter, which the tool accepts here. Still open, because the
  file does not exist yet: the mutant count.
  - **Probe (what is left):** once `people.rs` is committed green, the same command with
    `--list`, in a detached scratch worktree with no shared target directory (parallel workers
    sharing one target directory run each other's stale test binaries and report false
    survivors).
  - **Success criteria:** the mutant count, recorded with the command in `MUTATION.md`.
  - **Disposition:** keep-as-fixture (the command goes into `MUTATION.md` in PP.1a).

**Done when:** PP-D1 is answered before PP.1 starts and again before PP.2, PP-D3 before PP.2,
PP-D4's count before PP.1a's last step. PP-D2 is answered.

### PP.1 — The M2 list: who you have paired with (two parts)

- [ ] **PP.1 The people list's facts for M2.** A person in the list is a peer you paired with
  and have not removed. Serves the social-app plan's A3 and plan decision 51. *Gates:* M2.1,
  M2.7a, PP-D1; Open Question 2's list half and Open Question 3's order half, walked before
  PP.1a starts (if the owner defers either, PP.1a builds the stated default: a removed peer is
  absent, and the order is by key).

- [ ] **PP.1a The rules page and the pure projection.**
  **Goal:** one function turns "the peers this phone has paired with" and "the peers this phone
  has removed" into the list the screen draws, and one page says what the list means.
  **Changes:**
  - [ ] Tests first, in `core/social-tree-core/tests/people_pins.rs`, named for behaviour:
    a paired peer is listed; a removed peer is not listed (pending Open Question 2, which
    decides whether it is absent or shown as removed); a peer paired twice under one key is
    one row; two keys are two rows, which is what two devices of one human, or a reinstalled
    phone, look like in M2 (stated on the rules page; merging them is Open Question 7's); a
    peer that was removed and then paired again gives the outcome Open Question 2 names, with
    the inputs PP-D1 item 4 finds (the function takes two sets and no order, so if M2.7a does
    not clear the entry, "removed" wins and the test says so in its name); the same inputs in
    any order give the same list (a property test over permutations); an empty input gives an
    empty list, not an error; every row says it is connected by a pairing.
  - [ ] The edges, named so that a one-line change to the function fails a test: a key that
    is in the removed set and was never paired adds no row and is not an error; every paired
    peer removed gives an empty list; one paired peer and an empty removed set gives exactly
    that one row; of two paired peers with one removed, the row left is the other one's (the
    test compares the set of keys in the list with the expected set, never the length
    alone); under the default order, three keys chosen so that their order by key differs
    from the order they were handed in come out by key. The permutation test's expected list
    is computed in the test from the inputs (paired keys minus removed keys, sorted), not by
    a second call to the function.
  - [ ] How each is watched to fail. The first test is red because the module is missing,
    which shows only that it compiles against the planned names. Every later test is added
    one at a time and seen to fail on its assertion against the code as it then stands,
    before the line that satisfies it: "a removed peer is not listed" fails against a
    function that lists every paired peer; "paired twice is one row" fails against one that
    maps input entries to rows; the order test fails against one that keeps input order. A
    test that is green the moment it is written is reworked or dropped, and the Execution
    Log says which.
  - [ ] `core/social-tree-core/src/people.rs` with its `pub mod people;` line and its line in
    the module map in `lib.rs` (one unit): `ConnectionKind` (a closed set, one member today),
    `PersonRow`, `PeopleView`, `project_people`. No clock, no I/O, no atproto type. The order
    of the list is by key until Open Question 3 is answered, so the output is deterministic.
    The row's key is the principal read from the peer's key package; the doc comment says that
    in M2 this is a device key.
  - [ ] `docs/PEOPLE.md`: what a person is; what a row is in M2 (one install, keyed by its
    device key; two devices or a reinstall are two rows); how one is added (by pairing; the
    three provenances of plan decision 39 are all pairings), with "paired" defined as the
    moment PP-D1 item 3 records, in plain words, so that a row never claims the other phone
    read our code if that was not observed; what a pairing gives and does not give (a key
    binding and a way to reach the person; nothing inside a Group, where acceptance comes
    from the author's standing: the design "MUST NOT treat 'I have a verified connection' as
    'this peer may act here'", P2:582, and a message is authorized "if and only if its author
    held standing", P2:424); how one is removed (local take-back,
    delivery-engine M2.7; not removal from a shared Group), with the plain sentence that the
    person you removed keeps everything their phone already holds and still reads any Group
    you both are in (authority reaches "never into what the member already holds", P2:1329;
    removal "protects the future, not the past", P2:446; a local filter is never presented as
    exclusion, P2:1513); and a section "Not decided yet"
    listing Open Questions 1 to 9 by number, with the persona-identity plan's question number
    beside each of 6, 7 and 8. With it, the one-sentence note in ADR-0002 (same commit; two
    files, docs of the same unit).
  - [ ] Last step, its own commit: the mutation run, `cargo mutants -p social-tree-core -f
    core/social-tree-core/src/people.rs -j 4 --timeout 120` (PP-D4; Verified Assumption 23),
    in a detached scratch worktree, after the green state is committed and with
    `git status --porcelain` empty first. Each survivor is triaged as equivalent, with the
    argument, or as a real gap, with the test that kills it; a timeout counts as a kill. The
    command, the mutant count and the triage go into `core/social-tree-core/MUTATION.md`.
  **Call chain:** none on its own: the module's first caller is PP.1b. PP.1a and PP.1b land in
  one pull request so the module is never on main without a caller.
  **Wiring test:** PP.1b's. This part's own tests prove the function, not the wiring, and the
  part is not called done until PP.1b's wiring test is green.
  **Depends on:** PP-D1 (the input shapes); Open Questions 2 and 3 as PP.1's Gates line
  says; PP-D4's count before the last step.
  **Write-set:** `core/social-tree-core/src/people.rs` with the `lib.rs` lines;
  `core/social-tree-core/tests/people_pins.rs`; `docs/PEOPLE.md` with the ADR-0002 sentence.
  The mutation step is a separate commit that writes one file, `core/social-tree-core/MUTATION.md`,
  plus any killer test it adds to `people_pins.rs`.
  **Risks:** if PP-D1 finds that M2.1a kept only the dial card, the row cannot be keyed by the
  principal without leaning on the S0 simplification; Open Question 5 is asked then and the
  type may change shape. "Shown as removed" (Open Question 2) also changes `PersonRow`.
  **Done when:**
  1. *Behavioural:* given the facts a phone holds, the list of people it would show is
     computed by one function with no store and no clock.
  2. *Verification:* `cargo test -p social-tree-core --test people_pins`, then
     `cargo check -p social-tree-core --target wasm32-unknown-unknown` and the crate's
     clippy line from the `core-purity` job (`cargo clippy -p social-tree-core -- -D warnings
     --force-warn missing_docs`). All under the pinned toolchain. These prove the function
     and its purity, not that anything calls it: the box for PP.1a is ticked only when
     PP.1b's verification is green too. For the rules page (spec alignment, 2026-12-22):
     `grep -n 'P2:582' docs/PEOPLE.md` and `grep -n 'P2:1329' docs/PEOPLE.md` each print a
     line, the first in the section on what a pairing gives and the second in the section on
     removal; either can fail.
  **Validation:** narrow; `Verified (rung A, real types, no transport)` is not claimed, since
  nothing normative is asserted.

- [ ] **PP.1b The read across the FFI.**
  **Goal:** the People screen has one call to make.
  **Changes:**
  - [ ] Test first, `ffi/tests/people_pins.rs` (new), through `croft_ffi::ChatSession`, not
    `Session` (no test in `ffi/tests` crosses `lib.rs` today, Verified Assumption 21, and a
    test on `Session` would stay green with `people()` missing from the exported object):
    open a `ChatSession` on a real redb store; cause a peer to be persisted by the call PP-D1
    item 2 names (no pairing call exists on the session today, Verified Assumption 19, and a
    test cannot write to the store beside an open session); read `people()` and find the
    peer; remove the peer through M2.7a's call and find the list changed; close and reopen
    the store and read the same list. RED at start. The test persists two peers and removes
    one, and compares the set of keys `people()` returns with the expected set at each step
    (both; then the one not removed; then the same one after reopening), so it fails against
    each wrong build: a `people()` that returns nothing fails at the first read, one that
    ignores the removed set fails at the second, one that answers from memory fails after
    the reopen, and one that lists by the dial card's endpoint id fails where the expected
    key is the principal from the key package (the fixture's two values are made to differ
    if PP-D1 shows a test can make them differ; if it cannot before M3.1c, the Execution Log
    says this case is not observed).
  - [ ] A second test for the failed read: a stored peer value that does not decode, written
    through `store_redb` before the session opens, makes `people()` return an error and not a
    short list, and a WARN on target `croft.ffi` is captured (the capture approach of
    `ffi/tests/tracing_pins.rs`). If PP-D1 item 5 finds that no stored value can be
    malformed, this test is not written, and in the same commit the claim in Risks below and
    the second sentence of the `session.rs` item are struck and the pull request says in
    words that the failed read was not observed; neither claim is left standing without a
    test.
  - [ ] A third assertion, in the wiring test: a successful `people()` emits one DEBUG on
    target `croft.ffi` (Delivery shape, Logging).
  - [ ] `ffi/src/session.rs`: read M2.1's peers and M2.7a's removed set, call
    `project_people`, log as Delivery shape says. A store read that fails is an error, never
    an empty list.
  - [ ] `ffi/src/lib.rs`: `ChatSession::people()` and the record types it returns, exported.
  **Call chain:** generated Kotlin `ChatSession.people()` → `ChatSession::people` in
  `ffi/src/lib.rs` → `Session` in `ffi/src/session.rs` → `store_redb::local` reads →
  `social_tree_core::people::project_people`. The Rust test enters at `ChatSession::people`;
  the generated Kotlin above it is built by the bindings step of `make gate` and is first
  called by the social-app plan's A3 journey test.
  **Wiring test:** `ffi/tests/people_pins.rs::a_paired_peer_is_listed_and_a_removed_one_is_not_after_restart`.
  **Depends on:** PP.1a; the delivery-engine plan's M2.1 (its part M2.1a writes the persisted
  peer) and M2.7a (the removed set); PP-D1 items 2 and 5.
  **Write-set:** `ffi/src/session.rs`; `ffi/src/lib.rs`; `ffi/tests/people_pins.rs`.
  `CHANGELOG.md` `[Unreleased]` is written in the same commit (the workspace rule; counted
  with the FFI surface it describes).
  **Risks:** `session.rs` and `lib.rs` are touched by M2.7a and M2.7c in the same milestone;
  rebase last. A list that silently shows nobody when the store read fails would be the
  repository's "never report an outcome you did not observe" defect; the second test asserts
  the error.
  **Done when:**
  1. *Behavioural:* a caller of the bindings can ask who this phone has paired with, and
     the answer survives a restart and reflects a removal.
  2. *Verification:* `cargo test -p croft-ffi --test people_pins`, then `make gate`, then
     the generated-binding check in Delivery shape, Checkpoints (3).
  **Validation:** moderate. This plan writes no Kotlin, so the part of "moderate" that is
  outside the test harness is not this task's to run: it is seen on screen when the
  social-app plan's A3 lands, and on two phones in the delivery-engine plan's M2.6b run (the
  take-back rung; M2.7d is laptop work). Until then PP.1b's state is "built and merged", not "observed"; PP.4 records the run
  that observed it.

### PP.2 — The M3 view: how and when, on each person (two parts)

- [ ] **PP.2 The people view's facts for M3.** Each person's row gains how and when they were
  paired, from the pairing record, and nobody already in the list drops off it. Serves the
  social-app plan's A4 people part. *Gates:* M3.4a, PP-D1 (second run), PP-D3, Open Questions
  3, 4 and 9. **Not ready (Pass 3):** Open Question 9 is BLOCKING for both parts and is not
  answered. Neither part starts, and no test below is written, until it is. When it is
  answered, the shape of PP.2b's second test that the answer rules out is deleted from this
  text in place and the test is given its one name; if the answer is option (c), the row
  gains a field ("paired before this version"), which is new work, so the gap-analysis step
  and Pass 3 are run again on PP.2a and PP.2b before either starts.

- [ ] **PP.2a The row gains how and when.**
  **Changes:** the projection's input becomes the persisted peers joined with the pairing
  records, not the records in place of the peers. Tests first in `people_pins.rs`: a row
  carries the provenance (one of scan, typed, archive) and the time the shell passed in at
  pairing; a peer with no pairing record is still listed, with how and when absent (an
  explicit "not recorded", never a guessed provenance or time); a removed peer is still not
  listed when it has a pairing record; a person with two pairing records shows the rule Open
  Question 3's answer gives (earliest, latest or all; M3.4a keeps one record per root and
  client, and the same card read again keeps its first time and method, so one person has
  two records only through two clients of one root); provenance never changes whether a
  person is listed (plan decision 39: context, never a gate), asserted for all three values.
  The edges: with two records for one person, the times in the fixture differ and the test
  names which one the row carries, and a second case gives both records the same time and
  different provenances, so that a rule that only compares times is caught; a peer with a
  record and a peer without one in the same input each keep their own how and when (the row
  for the one never borrows the other's); the PP.1a tests all still pass unchanged, which is
  what shows the join did not replace the peers. Two tests added at the spec alignment
  pass (2026-12-22). `a_new_root_is_a_second_row_and_nothing_merges_it`: two pairing records
  whose roots differ give two rows whatever else the inputs hold (same provenance, same
  time, same client key), because a new root is a new lineage and whether it is the same
  person is "not a lookup but an adjudication" (P2:264); the projection has no input that
  merges two keys, and a way for the person to say two rows are one is new work under Open
  Question 7. `a_row_says_how_it_was_paired_and_never_that_it_was_verified`: the row carries
  the provenance as recorded and nothing derived from it; the test asserts that a scan and a
  typed code differ only in the provenance value. The times are values the test passes in;
  none is read from a clock and none is a fixed calendar date that a later rule could treat
  as old. Each new test is seen to fail on its assertion first, as in PP.1a.
  Then `people.rs`. Then `docs/PEOPLE.md`, which gains what a row without how and when means
  and the answer to Open Question 9. If Open Question 4's answer puts "muted" on the row, that
  field and its test are specified then and this part is put through the gap-analysis step
  again; nothing about mute is built otherwise.
  **Call chain / Wiring test:** PP.2b's.
  **Depends on:** PP.1; the identity-and-pairing plan's M3.4a (the record's fields as built);
  PP-D1's second run (whether the removed set's key joins to the record's); Open Question 9.
  **Write-set:** `core/social-tree-core/src/people.rs`;
  `core/social-tree-core/tests/people_pins.rs`; `docs/PEOPLE.md`.
  **Risks:** the time is a local clock reading recorded at pairing; the core only carries it.
  A record says a card was read and its signature checked, which is before any contact
  (M3.4a's Risks): the row carries how and when and reads nothing about reachability or
  "connected" from a record, and no field of the row says so. The identity-and-pairing
  plan's open question 13 may add a field to the record; the fields are read as built.
  A new table reads as empty on a store written before it existed (Verified Assumption 20),
  so a projection over records alone would be silently short after the update; the join and
  its test are the guard, whichever way Open Question 9 is answered.
  **Done when:** 1. *Behavioural:* the list says, per person, how and when. 2. *Verification:*
  `cargo test -p social-tree-core --test people_pins` and the purity checks of PP.1a;
  `grep -n -i -E 'verified|attested|trusted' core/social-tree-core/src/people.rs` prints
  nothing (no field, variant or doc line says the system verified a person: the spec avoids
  "personhood-verified" because it "would imply the system did the verifying", P2:228); the
  mutation run again with PP.1a's command, since the logic changed, as its own commit after
  the green state is committed, the new triage added to `MUTATION.md`. As in PP.1a, the box
  is ticked only when PP.2b's verification is green.
  **Validation:** narrow.

- [ ] **PP.2b The view across the FFI.**
  **Changes:** tests first in `ffi/tests/people_pins.rs`, through `ChatSession` as in PP.1b:
  pair by each of the three provenances through the call PP-D1's second run names (item 7;
  if there is none a Rust test can make, this part does not start, as for PP.1b), read
  `people()`, find how and when on each row after
  a restart, then remove one person and find them gone from the list. The test compares, per
  key, the provenance and the time it passed in at pairing with what the row carries, and the
  set of keys before and after the removal; it fails against a `people()` that still returns
  the PP.1 record, against one that reads how and when from memory, and against one that
  drops the removed-set read while adding the records read. A second test opens a
  store written in the PP.1 shape (a persisted peer and no pairing record, written through
  `store_redb` before the session opens) and finds what Open Question 9's answer says: the
  peer listed with how and when absent and still removable, or, if the answer is that the
  update clears M2 peers, the store as the identity-and-pairing plan's clearing leaves it and
  an empty list that matches an empty peer table. Then `ffi/src/session.rs` reads M3.4a's
  listing of `PairingRecord`s beside the persisted peers and the removed set;
  `ffi/src/lib.rs` widens the record, with how and when optional.
  **Call chain:** as PP.1b, with M3.4a's listing as a second source beside the peers.
  **Wiring test:** `ffi/tests/people_pins.rs::each_person_shows_how_and_when_they_were_paired_after_restart_and_a_removed_one_is_gone`.
  **Depends on:** PP.2a; M3.4a; Open Question 9. The identity-and-pairing plan's M3.4b adds
  no surface method for the contact and leaves this read to PP.2b (its text as read at
  Pass 2).
  **Write-set:** `ffi/src/session.rs`; `ffi/src/lib.rs`; `ffi/tests/people_pins.rs`.
  `CHANGELOG.md` `[Unreleased]` in the same commit, counted with the FFI surface as in PP.1b.
  **Logging:** the DEBUG line of PP.1b gains the count of rows with no pairing record, so a
  list that is all "not recorded" after an update can be told from the log; a failed read of
  the records is a WARN and an error, never rows silently shown without how and when.
  **Risks:** the record widens a type Kotlin already reads (A3), so this is a breaking change
  to the generated binding and lands with, or just before, the social-app plan's A4 people
  part; `session.rs` and `lib.rs` are shared with M3 tasks, rebase last. A failed read of the
  pairing records could be mistaken for "no record": the two are different results and the
  test for the failed read (as PP.1b's, same condition from PP-D1 item 5) keeps them apart.
  **Done when:** 1. *Behavioural:* the bindings hand the screen each person with how and
  when. 2. *Verification:* `cargo test -p croft-ffi --test people_pins`, then `make gate`,
  then the generated-binding check, here for the widened record's two optional fields.
  **Validation:** moderate; seen on phones in the identity-and-pairing plan's M3.3c run, and
  "observed" is recorded at PP.4 from that run, as for PP.1b.

### PP.3 — What a connection grants

- [ ] **PP.3 The grant rule, written once.** Today the engine's behaviour is the rule by
  accident: a paired peer can reach this phone and, in a chat of two, its messages are
  taken; a removed peer's are refused there (M2.7a). Pairing is not what makes a message
  acceptable inside a Group: that is the author's standing (P2:424), and a verified
  connection is never by itself leave to act in a Group (P2:582). What
  a connection should grant is the owner's (Open Question 1), and so is what removal means for
  the other person (Open Question 2).
  **Bounds the spec already sets (spec alignment, 2026-12-22; none is the owner's to
  reopen here).** (1) The rule decides what a pairing grants between two people. It may not
  override standing: it never admits into a Group a message whose author holds no standing
  there, and never refuses the record of a message whose author does (P2:582, P2:424). (2)
  In a Group both people are still in, removing a person is recorded-and-not-shown, which is
  a mute ("changes no shared state", P2:1349), and this phone stops offering that person
  history (being a sync peer is "a service a member opts into", P2:754); the drop before the
  record applies only in a chat of two (owner's direction 2026-12-22, alignment item AL-37
  option (a); the delivery-engine plan's M2.7a carries the change). (3) Each thing a
  connection grants is narrow, named, for one purpose, and withdrawn by the grantor alone: a
  principal delegates "only a subset of what it holds and never a superset" (P2:332);
  revocation of a persona-issued grant "is the issuer deleting or rotating its own grant"
  (TU:122); signals between people are "indexed by purpose" and never "an automatic grant"
  (P1:172-173). (4) No kind of person is entitled to fewer rights: "Rights have no presets"
  (P2:336).
  **Goal:** the rule the owner gives is one pure function with a table test, stated on the
  rules page, and the session's accept path asks it. That accept path is not this plan's: it
  is the check the delivery-engine plan's M2.7a puts in `receive_sealed` and at the start of
  reconciliation, pinned by its enforcement row (M2.7b). If the answers change behaviour,
  the change to that check is specified with the delivery-engine plan and its row is updated
  in the same pull request; that plan does not cite PP.3 today (Review Log, for other plans).
  **Changes / Call chain / Wiring test / Write-set:** cannot be written before Open Questions
  1 and 2 are answered; they are named then, and the gap-analysis step and Pass 3 are re-run on
  this task. If the answers are "pairing grants messaging and nothing else; removal is
  one-sided and silent", the task is the table test and the page, and no behaviour changes. If
  an answer adds a refusal, it gains a row in the enforcement matrix (delivery-engine D10) with
  one fixture it must refuse and one it must pass.
  **Not specified, and not executable (Pass 3).** This task has no Changes, no call chain, no
  wiring test, no write-set and no verification command, and it fails the quality gates as
  written. That is its true state and not an oversight: every one of those fields depends on
  the owner's answers to Open Questions 1 and 2, and writing them now would be guessing a
  product rule. Execution stops when it reaches PP.3 and does not improvise it. What is
  already fixed for the day it is specified: tests first; a table test with one row per
  kind of person (never paired, paired, removed, removed and paired again) and per capability
  the answer names, each row's expected value taken from the owner's answer as quoted on the
  rules page and not from the engine's behaviour; one more row, for every kind of person,
  showing that the rule never falls below the rights floor (the record of a message in a
  Group where its author holds standing is never refused by this rule, P2:336, P2:424); a
  wiring test that enters where a message
  from another phone enters the session, since a table test alone would leave the rule
  uncalled; and a mutation run, since it is a rules function.
  **What depends on PP.3 (checked at Pass 3 by `grep -rn 'PP\.3'` over croft `plans/` and
  discovery `alpha/plans`, this file excluded):** no sibling task waits on it. The social-app
  plan's A3 and A4 wait on PP.1b and PP.2b only; the delivery-engine plan's M2.7a and M2.7b do
  not cite it; the connections plan and the parent only list it. The persona-identity plan
  says its question 17 informs, and does not gate, PP.1a and PP.3 (its agent decision 21),
  which agrees with this plan's decision that no PP task waits on it (Decided by agent,
  Pass 2). Inside this plan two things wait on it, and both are stated so that neither waits
  silently: PP.4 (the close-out rides PP.3's pull request), and the "Not decided yet" section
  of `docs/PEOPLE.md`, which keeps Open Questions 1 and 2 listed until PP.3 lands. The first
  release (M2.6) and the M3 people view do not need it: until then the engine's behaviour
  stands, pinned by M2.7b's enforcement row, and the rules page says it is the behaviour
  today and not yet a decided rule.
  **Depends on:** PP.2; Open Questions 1 and 2.
  **Risks:** writing a grant rule before calling exists in this app invites a rule for a
  capability nobody can use; the task builds only what the answers name. A task that stays
  unspecified can hold the close-out open with no end; PP.4 says what closes the plan then.
  **Done when:** 1. *Behavioural:* the rules page states what a connection grants, and a test
  fails if the engine does otherwise. 2. *Verification:* named when the task is specified.
  **Validation:** moderate.

### PP.4 — Close-out

- [ ] **PP.4 Close-out.** Outcome Summary; Status; the parent's family row and State cell
  updated (a discovery pull request); `TODO.md` rows closed; deferred work filed with ids (the
  second kind of connection and its dependence on E120 and on the persona-identity plan's IF.5;
  mute's home, where Open Question 4's answer leaves any of it unbuilt; the connections plan's C6 conforms to that answer; the task that lets a shell set a mute, which no plan of the family owns today, filed with an id, and until it lands each release's notes carry one line that mute cannot be set from the app although the profile requires it reachable, profile:170); the worktree removed; Discoveries, each answering "which pass should have caught
  this?". The Outcome Summary names the run in which each read was observed on a phone
  (M2.6b for PP.1b, M3.3c for PP.2b), by its runbook entry, or says it was not
  observed. **Wiring check:** `grep -n 'PP\.' TODO.md` shows no open row, and the parent's
  State cell for row 11 reads as closed on discovery `origin/main`; either can fail. Added
  at the spec alignment pass: `grep -n -i 'mute' CHANGELOG.md` shows the declared-gap line
  under each `croft-social` release cut before the mute task landed, or the Outcome Summary
  names the task that exports mute and the release that carried it.
  **Depends on:** PP.3. If PP.3 is still unspecified when PP.2 has landed, the plan is not
  closed around it: the Status line says PP.1 and PP.2 are done and PP.3 is held on Open
  Questions 1 and 2, and the close-out waits for the owner either to answer them or to say
  in words that PP.3 is dropped or moved to another plan. That choice is the owner's.

**Exit.** The People screen's list in M2 and its view in M3 are drawn from one projection
with one rules page behind it; nothing normative is claimed and no A.9 tag is carried. That
holds only while PP.3 leaves the accept check as it is. If the owner's answers make PP.3
change what the session accepts, that change is normative: it goes through the
messaging-spec-proposals plan's M0.1 before it is built, and this Exit is rewritten with a
tag then.

## Open Questions

All are the owner's; none is decided here. Each is walked one per message before the task it
gates.

1. **What does being connected grant?** — **PHASE-GATED (PP.3). NARROWED 2026-12-22 by the
   spec: the shape of the answer is fixed, and which purposes exist is still the owner's.**
   Facts: pairing today gives a key binding and a way to reach the person, and in a chat of
   two their messages are taken; inside a Group it grants nothing, acceptance there comes
   from standing (P2:582, P2:424); calling in this app does not exist yet (the single app is
   plan decision 46, later). Fixed by the spec: each grant is narrow, named, for one purpose
   and withdrawn by the grantor (P2:332; TU:122; P1:172-173), and no kind of person is
   entitled to fewer rights (P2:336). So "a per-person choice" is not an option to pick: it
   is how every grant already works (Ana may let Ben call her and withdraw that without
   unpairing). What remains: which purposes Croft offers (message, call, others), each
   granted separately. Rationale for the tag: nothing before PP.3 depends on it.
2. **What does removing a person mean?** — **PHASE-GATED (PP.1a for the list; PP.3 for the
   rule).** Facts: M2.7 is a local act; the removed peer's offers and
   reconciliation attempts are refused on your phone. Whether their phone is told anything is
   not built and is asked in the delivery-engine plan's open question 20 (below). Options: the person vanishes from your list, or stays shown
   as removed; the other person is told, or only sees refusals; whether reading the removed
   person's code again is your explicit act that undoes the removal.
   **Narrowed 2026-12-22 by the spec.** Struck: "the other phone drops you too". Your act
   cannot reach into what the other person holds (authority reaches "never into what the
   member already holds", P2:1329; "the banned member continues whole in their own lineage
   holding everything they had", P1:564-566; removal "protects the future, not the past",
   P2:446). Struck: "paired again freely". Undoing a removal is the remover's own explicit
   act, never something the removed person's phone brings about (re-admitting "MUST be an
   explicit governed act rather than an automatic carry-across", P2:1431; the ceiling is
   "cleared only by a readmission *decision*", P2:2281); what is left of that pair is the
   third option above. Whether the other side is told stays yours to choose: the spec's exit
   voice is "silent or voiced, at the leaver's sole choice" (P2:1327). The rules page and
   the remove screen say plainly that the removed person keeps what they hold, and never
   present the removal as exclusion (P2:1513).
   **Recorded 2026-12-22 (alignment item AL-37, option (a)).** In a chat of two, a removed
   person's messages are dropped. In a Group you both are still in, they are recorded as
   normal and not shown, which is a mute ("changes no shared state ... and announces
   nothing", P2:1349), and your phone stops offering that person history (P2:754), so your
   copy of the Group's record stays the same as everyone else's (P2:276). The three
   sub-questions of the delivery-engine plan's open question 20 stay open.
   Telling the other person goes beyond a local act and would amend plan decision 30 and the
   delivery-engine plan's M2.7 as written ("a local act"): it needs a refusal sent back to
   their phone that no task builds
   (that plan withdrew its first draft's "its sender is told why it was refused"). Choosing
   it is choosing to change that row. The delivery-engine plan's open question 20
   (PHASE-GATED before M2.7a) overlaps this one: it asks whether the removed person's
   phone is told and whether a removal can be undone, and also what your own waiting
   messages read, which is not asked here.
   M2.7a does not start before it is answered and PP.1 waits on M2.7a, so the two questions
   are walked together, and an answer to either is read by both plans; which plan records
   the row is the main session's to settle. The pairing-again option also decides what M2.7a
   does to a removed entry when the same key pairs again (PP-D1 item 4).
3. **How is a person named, and how is the list ordered and grouped?** — **PHASE-GATED (PP.1a
   for order; PP.2a for names).** Facts: nothing names a person today but a key; a group title
   is local truth and never sent (`local.rs`); the pairing record has no name field in M3.4's
   text. Options: your own local name for each person; a name they assert on their card
   (identity-and-pairing M3.2); both, yours winning; order by name, by recency of pairing or
   of contact; a note field or none.
4. **Mute, block and remove: one thing, two or three?** — **PHASE-GATED (PP.2).** Facts: a
   mute set exists and is not stored (Verified Assumptions 4, 5); ADR-0002 names mute and
   block as annotations on the edge; no call across the FFI sets a mute, so no shell can set
   one today, and no plan of the family schedules that call (Verified Assumption 5; the
   connections plan's C6b waits on it and says who adds it follows this question); the
   connections plan's C6a and C6b would move mute there, that plan says its C6 conforms to
   this question's answer, and its
   Open Question 7 notes a mute by persona key cannot stop a call that arrives by atproto
   account; the code comment where the effect is dropped already names a home, "it lands in
   `store_redb::local` beside the group titles" (`ffi/src/session.rs:344-346`), and whichever
   answer wins rewrites that comment. Options: the people row shows muted and this plan gives mute a store; mute stays
   with the chat core until the connections plan restarts.
   **Narrowed 2026-12-22 by the spec: only where the mute is stored on the device is left
   to decide.** Mute is its own thing: it "changes no shared state, produces no governance
   fact, rolls no epoch, and announces nothing" and "affects only what the muting persona
   renders, on its own device" (P2:1349). So "one thing" is struck (a mute is not a removal),
   and so is any home for a mute that leaves the device. The spec's block-shaped layer is a
   different thing again, the automatic filter every client applies after a folded ban
   (P2:1509); it is not a third personal act, and "block is 'remove'" is not offered.
   One more fact: the profile requires that mute be reachable in the product ("The three
   response registers reachable", profile:170), and today no shell can set one. When mute
   ships is the owner's timing; until a task exports it, the gap is declared on each release
   (PP.4).
5. **What may the M2 list show if the stored peer cannot be named by its principal?** —
   **PHASE-GATED (PP.1), asked only if PP-D1 finds that M2.1a kept only the dial card.** PP-D2
   is answered: the principal is in every pairing code (Verified Assumption 17), so this
   question arises only if the part that persists the peer did not keep it. Options: the list
   shows a short form of what it has, said plainly; M2.1 is widened to record the principal.
   The earlier option "the list waits for M3" is withdrawn: it would undo plan decisions 30 and
   51 and move the first release, which are locked.
6. **Can a pairing and a follow disagree, and who wins?** — **ADVISORY until a second kind of
   connection is planned.** Facts: persona key and atproto account are not linked (E120). The
   link is the persona-identity plan's IF.5, and three of its questions come first and are
   walked there, not here: 14 (what a mapping is and where it lives), 16 (whether calling's rule
   reads a mapping; also the connections plan's Open Question 7) and 17 (whether a persona may
   have no external identity at all, in which case a person in this list may have a pairing and
   never a follow). This question stays open and is walked after IF.5; nothing here depends on
   it. Decided by the owner 2026-12-22: "root key is the identity, DID is an address"
   (true-up decision 13, TU:94; P2:510's older wording is being corrected through the
   messaging-spec-proposals plan). So a pairing and a follow cannot disagree about who a
   person is: the row's key is the root key, and a follow says something about an address
   that a signed mapping may attach to that row. A follow with no mapping to a paired
   person's root adds nothing to their row. What stays open is what a follow adds once a
   mapping exists. One bound is fixed whatever the answer (2026-12-22): the two cannot
   disagree about what is granted, because a follow grants nothing a pairing's key binding does. A follow is
   valuation, a pairing is a key binding, and the spec forbids blurring them (P1:427-431).
7. **What does the list show when a person's root changes?** — **ADVISORY; the same question as
   the persona-identity plan's question 6 (IF.2), which is its home.** Facts: a person is keyed
   here by persona key; if a lost or stolen root is replaced by a new one, this projection
   would show a second person unless told the two are one. Stays open; walked there. No root
   rotation exists in code, but the same shape is already reachable two ways: in M2 a key is a
   device key, so a reinstalled phone or a second device is a second row (PP.1a tests and
   states this), and the M3 identity reset is Open Question 9. No PP task waits on this
   question; its answer may later add a way to say two rows are one person.
   **Narrowed 2026-12-22 by the spec.** A new root is a new lineage (a persona is rooted in
   "exactly one root key pair at a time", P2:2906), so the list shows a second person, and
   that is correct, not a defect. The two become one row only when the person holding this
   phone says so: the binding of a key to a person is "not a lookup but an adjudication"
   (P2:264), and where no backup bridges the two roots the spec's only bridge is other
   people vouching for the fresh lineage (P2:1164). Nothing merges rows automatically
   (PP.2a's test). What stays open, there: that plan's question 6a (rotate the lineage
   forward, or the archive carries the root), and what may be shown meanwhile (TU:112).
8. **Does a row show whether a person is attested?** — **ADVISORY; the same question as the
   persona-identity plan's question 15 (IF.5), which is its home.** Facts: provenance is context
   and never a gate (plan decision 39); whether a pairing by scan counts as attestation, and
   whether anything is shown, is undecided. Stays open; walked there. PP.2a shows provenance
   as recorded and claims nothing about attestation.
   **Narrowed 2026-12-22 by the spec.** No mark may read as if the system verified a
   person. A scan "does not *establish* trust; it binds existing trust to a key"
   (P1:166-167); the spec avoids "personhood-verified" because it "would imply the system did the
   verifying" (P2:228); "to *recognize* is to decide to *treat as*, never to *verify*"
   (P2:2948); and any signal between people "MUST be graded, MUST be indexed by purpose" and
   is never "an automatic grant" (P1:172-173). So the option "a pairing by scan counts as
   attestation and a typed code does not" cannot be drawn as a verified badge. What stays
   open: whether any mark is shown at all, and for which purposes. Whatever is shown is
   worded as the person's own act ("you paired with Ben in person on this phone"), with how
   the pairing happened as context. PP.2a's grep and test hold the row to that.
9. **What happens to the people already in your list when the phone updates from the first
   release to the second?** — **BLOCKING (PP.2a, PP.2b; also the identity-and-pairing plan's
   M3.6 release note).** In plain terms: Alice pairs with Bob on v0.1.0 and Bob is in her
   list with "remove". Both phones update to v0.2.0. Facts: at that update each phone becomes
   a new persona with a new key (identity-and-pairing agent decision 2: no migration; this is
   an agent decision, not yet the owner's); the new pairing-record table starts empty and
   nothing fills it for Bob (Verified Assumption 20); Bob's old entry is still stored and
   still dialled unless something clears it; the release-path plan's checklist item 9 (does
   an in-place update keep app data at all) is not yet measured, and if the update keeps
   nothing the list simply starts empty. Parent rows 30 and 51 do not say. Options: (a)
   carried over: Bob stays listed, without how and when, still removable; his row names a key
   that no phone may answer to any more, and it stays until Alice removes it; (b) cleared:
   the update removes the old peers and the removed set, the list starts empty, everyone
   pairs again by camera, and the release note says so in one sentence; the clearing is the
   identity-and-pairing plan's work; (c) carried over and said plainly: as (a), with the row
   marked as paired before this version and a line that pairing again is needed to talk.
   Built whichever is chosen: a peer the phone still stores is never missing from the list.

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
Decided by agent (Pass 2): no PP task waits on the persona-identity plan's questions 6, 15 or
17, or on IF.5, because the projection is built for a person with a pairing and no external
identity and holds whatever those answers are, the M3 row shows provenance as recorded and
claims nothing about attestation, and honouring that plan's "gates" wording would put the
first release behind a design walk, a change to the milestone order nobody decided. Their
answers arrive as later edits (IF.7a). For the owner's override.
Decided by agent (Pass 2): in M3 the projection joins persisted peers with pairing records
and does not read records in place of peers, because a table that starts empty would
otherwise drop people the phone still stores and dials, with no way left to remove them.
Decided by agent (Pass 2): the row's key is the principal read from the peer's key package,
never the dial card's endpoint id, because the two are the same bytes only until M3.1c.
Decided by agent (Pass 2): the FFI tests enter at `croft_ffi::ChatSession`, because a test on
`Session` cannot fail when the exported method is missing.
Decided by agent (Pass 2): the module line goes in the `lib.rs` module map and the crate
README is not touched, because the README has no module list; PP.1a's docs unit is two files.
Decided by agent (Pass 2): PP-D2 is recorded as answered from the review's reading, because
the answer is in code that exists today and needed no build; this is not a start of the plan
before ACCEPTED.
Decided by agent (Pass 3): the people read logs counts and never a key, because a key names
an install today and a person from M3, and counts are enough to tell an empty store from a
broken read.
Decided by agent (Pass 3): the FFI wiring tests must cause the peer to be persisted by the
real writer, and a test that writes the peer table directly is not accepted in its place,
because it would stay green while the writer and the reader disagreed on the key.
Decided by agent (Pass 3): each mutation run is its own commit and writes
`core/social-tree-core/MUTATION.md`, outside the three-file write-set of the part it follows,
because the run must start from a committed green state and its record is not part of that
state.
Decided by agent (Pass 3): PP.3 stays a task and is marked not executable, and is not turned
into an open question with a close-out line, because changing what the tasks are is a
restructure and needs the owner's word; the report to the owner says so.
Decided by agent (Pass 3): PP-D4's command is recorded as answered from a read-only listing,
because listing builds nothing and writes nothing; as with PP-D2, this is not a start of the
plan before ACCEPTED.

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

### Pass 2: Independent review — 2026-12-21

Reviewers: general-purpose, model fable passed explicitly, one per lens. Raw totals: A [1/7/6],
B [0/7/8], C [0/7/13]. Reports: `grounding/pass2/people-A.md`, `-B.md`, `-C.md` in the
`drystone-apply` worktree. The vetting was done by a fresh agent under the main session's
brief, which re-read every cited file and line before a finding entered the plan; the main
session spot-checks the result before committing. Base: croft `origin/main` `a5a154f`, worktree
HEAD `5f4a25a`; discovery `origin/main` `1c3be6b`, worktree HEAD `2e7dbea`; pull requests croft
#39 and discovery #89 open; the family is twelve plans.
**Found (merged):**
- BLOCKER (A1, with B2): people paired under the M2 build drop off the list at the M3 build.
  Re-checked: PP.2b read records "in place of the bare peers"; M3.4a writes a record only
  "when a card is accepted" (identity-and-pairing plan); `ensure_schema`
  (`ports/store-redb/src/tables.rs:618-647`) makes a new table read as empty on an old store;
  no backfill is planned in either plan; the identity-and-pairing plan's agent decision 2 says
  no migration. Holds. The engineering half is fixed here (join, not replace); what the list
  shows after the update is the owner's, Open Question 9, BLOCKING.
- (B1, C4) The persona-identity plan says its questions 6, 15 and 17 gate PP.2a, PP.2a and
  PP.2b, PP.1a and PP.3; this plan said nothing waits. Re-checked at that plan's `:493`,
  `:546`, `:556`. Holds as a disagreement. Settled on this side by an agent decision (nothing
  waits); the other side's wording is that plan's edit.
- (B2, A6, C1) In M2 the principal is the device key (`ffi/src/session.rs:137-138`), so a row
  is an install, not a person; two devices or a reinstall are two rows. Holds.
- (C1) The pairing code carries the principal inside its key package, so PP-D2 was answerable
  by reading. Re-checked: `principal_in_key_package` (`keylayer-openmls/src/lib.rs:108-127`),
  `SocialSurface.kt:131-133`, `pairing.rs:82-86, :247`, `session.rs:898-910`. Holds; answer
  is yes, with the limit that only `invite` makes the read today.
- (A4, B4, C2) PP.1b's test began from "the session's own pairing path", which does not
  exist. Re-checked: 17 public functions in `session.rs`, none for pairing; `link.rs:4, :139,
  :269`; no store dependency in `transport-iroh`; M2.1a's write-set has no `ffi/` file. Holds.
- (B3) PP-D1 read the sibling's keys only after they landed. Holds: M2.1a says "the key is
  chosen in this part".
- (A2) PP.2 did not re-check removal or that the keys join. Holds.
- (A3) Pair, remove, pair again had no stated outcome; M2.7a's text does not say what clears
  a removed entry. Holds.
- (A5) A row could be shown for half a pairing exchange (`pairing.rs:57-60`: two codes, one
  each way). Holds as a thing to record; when M2.1a persists is not yet chosen.
- (A7, B7e) PP.1's Gates omitted Open Questions 2 and 3, which are tagged for PP.1a. Holds.
- (A8) Rollback is not one revert once A3 calls the read, and the failed-read test named no
  way to fail. Holds.
- (C3) A test on `Session` does not cross `lib.rs` (`grep -rln ChatSession ffi/tests` → 0).
  Holds.
- (C5) PP.2b quoted M3.4b text that is gone; M3.4b now reads "No surface method for the
  contact is added here". Holds.
- (C6) The crate README has no module list. Holds (17 lines of prose).
- (C7) The code already names a home for mute (`session.rs:344-346`). Holds.
- (B5) Open Question 5's option "the list waits for M3" contradicted plan decisions 30 and
  51. Holds.
- (B6) PP.3's "the session's accept path asks it" is M2.7a's check; two of Open Question 2's
  options go beyond row 30's "local act". Holds (delivery-engine M2.7 text read).
- (B7c) The diagram fed the mute set into PP.2 while PP.2 has no mute test or field. Holds.
- Stale facts (C): rows 13 and 14 counts; the ADR passage ends at `:67`. Re-run; corrected.
**Dropped:**
- A6's fix "state that two rows is acceptable for M2" as a ruling: the plan now states it as
  what the M2 key makes true and tests it; whether two rows may ever be shown as one person
  stays Open Question 7. A6's evidence for a reinstall was the workspace note about the
  calling app; for this app it follows from row 18 (the key is in app data), which is what is
  cited.
- A1's second fix (state that the update clears M2 peers): not applied as a ruling, since it
  is product behaviour; it is option (b) of Open Question 9.
- B3's "run PP-D2 before M2.1a starts": moot, PP-D2 is answered.
- A7's alternative "add the questions as hard gates only": kept softer, with a stated default
  if the owner defers, since both defaults are what row 51 and A3 already describe.
- B7d's "the parent omits PP.4": the parent's close-out list at `:306` is of the first nine
  children; its next paragraph (`:310-312`) names this plan with PP.4. Does not hold. The
  other half (discovery tasks "D1 onward per plan") holds and is listed below.
- No other reviewer finding was refuted.
**Changed:**
- Header: status; a "Does not wait on the persona-identity plan" statement.
- Reasoning: Assumptions reworded; two paragraphs added (what a key is in M2 and what changes
  at M3; the five requirements handed to M2.1a and M2.7a).
- Verified Assumptions: rows 3, 6, 9, 13, 14, 16 corrected; rows 17 to 21 added; base re-read.
- Documentation Impact: the module line moves to `lib.rs`; the README is dropped; mute's home.
- Delivery shape: rollback order.
- Phase 0: PP-D1 widened to six items and run twice; PP-D2 answered and ticked.
- PP.1: Gates name Open Questions 2 and 3 with defaults. PP.1a: three test cases added, the
  M2 key stated, "paired" defined from PP-D1, docs unit two files. PP.1b: test enters at
  `ChatSession`, starts from the call PP-D1 names, and has a failed-read test or strikes the
  claim.
- PP.2: Gates add PP-D1's second run and Open Question 9. PP.2a: join, a no-record row, a
  removed-with-record case, mute only if Open Question 4 says so. PP.2b: remove step in the
  wiring test (test renamed), a store in the PP.1 shape, the stale M3.4b quote replaced.
- PP.3: says whose accept path it is.
- Open Questions: 2 (options that amend row 30), 4 (the code comment), 5 (reworded, one
  option withdrawn), 7 (rationale corrected), 9 added, BLOCKING.
- Six "Decided by agent (Pass 2)" lines.
**Confirmed:**
- Rows 1, 2, 4, 5, 7, 8, 10, 11, 12 and 15 as cited (lens C, each re-opened).
- Sibling hand-offs made on the other side: delivery-engine M2.1a and M2.7a name PP.1b and
  PP-D1; identity-and-pairing M3.4a names PP.2a and PP.2b and M3.4b leaves the read here;
  social-app A3 and A4 depend on PP.1b and PP.2b.
- No cycle: M2.1, M2.7a → PP.1 → A3 → M2.7d → M2.6; M3.4a → PP.2 → A4's people part → M3.6;
  IF.7a depends on no PP task.
- Sibling ids cited here exist. CI job names, the 1.97.1 pin, worktree naming and the landing
  rule match the repository and the workspace docs.
- Risk targets of Pass 1: 1 closed (two files); 2 unchanged and sound; 3 closed (PP-D2); 4
  closed by the sibling; 5, 6 and 7 drew no finding beyond B6 and B7c; 8 answered in the M2
  key paragraph and Open Questions 7 and 9; 9 done.

**For other plans and tooling (not edited here):**
- Persona-identity plan: questions 6, 15 and 17 say they gate PP.2a, PP.2b, PP.1a and PP.3;
  reword to "informs; carried by IF.7a" or the owner overrides this plan's decision. Its
  `:493` says this plan "carries no question" on a changed root (it is Open Question 7); its
  `:662` says "six owner questions" (nine now). IF.7a carries answers into Open Question 6
  and PP.2a only; questions 6 and 15 should also reach Open Questions 7 and 8.
- Delivery-engine plan: M2.1a and M2.7a take the five requirements in Reasoning (store the
  principal from the key package; one key for both tables; name the writer, since M2.1a's
  write-set has no `ffi/` file and the transport has no store; the moment of persistence;
  what pairing again does to a removed entry). M2.7a and M2.7b should name PP.3 as a possible
  second writer of the accept check.
- Identity-and-pairing plan: its agent decision 2 (a v0.1.x install starts as a new persona)
  meets Open Question 9 here; M3.6's release note carries the answer; if the answer is
  "cleared", the clearing of M2 peers and the removed set is a task there. M3.4a should say
  whether a record's key joins to the removed set's.
- Social-app plan: A4's people part must draw a row with how and when absent; A3 and A4 are
  reverted before PP.1 and PP.2.
- Parent: `:308` says discovery tasks are "D1 onward per plan" (this plan's are PP-D1 to
  PP-D4); a decision row for Open Question 9 when answered.
- Release-path plan: its checklist item 9 (does an in-place update keep app data) is a fact
  Open Question 9 needs.

### Pass 3: Quality Gates — 2026-12-21

Run by a fresh agent (general-purpose, model fable) that did not write the plan; edits re-checked and committed by the main session.
Deliverable: one pure projection in `social-tree-core` and one read, `ChatSession::people()`,
behind one rules page, observed by `cargo test -p croft-ffi --test people_pins` entering at
`ChatSession` on a real store and then by `make gate`. Spot-check: croft `origin/main`
`a5a154f`, worktree HEAD `2a11b2b`, the diff between them plan files only; discovery
`origin/main` `1c3be6b`, worktree HEAD `2e7dbea`. Re-opened: `ffi/src/session.rs:137-138,
:344-347` and its 17 public functions, `ports/keylayer-openmls/src/lib.rs:108-127`,
`core/social-tree-core/src/lib.rs:29-36`, the test directories of both crates, `Makefile:73-77`,
`rust-toolchain.toml` (1.97.1, installed), the `core-purity` job, `MUTATION.md`,
`ffi/tests/tracing_pins.rs`, `env/gen-kotlin-bindings.sh`. All as cited. Sibling plans read
for what they say of this one: delivery-engine M2.1a, M2.7a to M2.7d; identity-and-pairing;
social-app; persona-identity; the parent. Five croft plan files had uncommitted edits by other
sessions at the time, so those readings are of one moment.
**TDD ordering:**
- PP.1a: said how each test is watched to fail. The first is red only because the module is
  missing; each later one is added alone and seen to fail on its assertion. Its verification
  runs the module alone, so its box is ticked only when PP.1b's is green (same rule for PP.2a).
- PP.1b and PP.2b: the wiring test must start from the real writer of the peer. If PP-D1
  finds no call a Rust test can make, the part does not start; a directly written table is
  not a substitute.
- PP.2b's first test had no named way to pair; it now starts from a call PP-D1's second run
  names (new item 7).
- PP.3 has no test, call chain, wiring test, write-set or verification. Not fixable in this
  pass: every field waits on Open Questions 1 and 2. Marked not executable in the task, with
  what is fixed in advance for when it is specified.
**Tests that can fail:**
- PP.1a: edges named (removed and never paired; all removed; one and none; which of two is
  left, by set of keys and not by length; order by key differing from input order). The
  permutation test's expected list is computed in the test, not by the function.
- PP.1b: the wiring test persists two peers and removes one, compares sets of keys at three
  points, and the plan says which wrong build each point catches.
- PP.2a: two records with different times, and with equal times and different provenances;
  a peer with a record beside one without; times passed in, none a fixed date.
- PP.2b: per-key comparison of what was passed in at pairing with what the row carries.
- Risk target 2 (a test whose expected result waits on an answer): it is a gate, not a
  placeholder, only because PP.2 does not start before Open Question 9 is answered; the plan
  now says the ruled-out shape is deleted then, and that option (c) adds a field and sends
  PP.2 back through gap analysis and this pass.
- Risk target 3: the "error, never an empty list" claim stood in two places (the `session.rs`
  item and Risks) and the strike rule covered one. It now covers both, and the pull request
  says the failed read was not observed if the test cannot be written.
- Mutation: PP.1a's last step names its command; PP.2a re-runs it. Both as separate commits.
- Dry-run, read-only, under the pinned toolchain: Verified Assumption 1's reverse search (0
  hits in code; this file only in markdown); `cargo mutants --list -p social-tree-core` (722)
  and the same with `-f core/social-tree-core/src/admission.rs` (17), nothing written;
  `rustup which cargo` (the 1.97.1 toolchain); `grep -rn 'social-graph plan'` (14 lines in
  three files, as row 14); `grep -rn 'PP\.3'` over both plan trees. Not run: any `cargo test`,
  `cargo check`, `cargo clippy` or `make gate` (they build; their targets for this plan do not
  exist yet).
**Observability:**
- Added a Logging line to Delivery shape: the core logs nothing; the session logs a DEBUG
  with counts on a people read and a WARN on a failed one, target `croft.ffi`, never a key.
  PP.1b's tests assert both; PP.2b adds the count of rows with no pairing record.
**Debugging readiness:**
- Added Checkpoints to Delivery shape: five commits in order, each with the one command that
  is green at it, including a check that the generated Kotlin has the method.
- PP.1b and PP.2b are "built and merged" until a sibling's device run observes them; PP.4
  records which run.
**Validation calibration:**
- PP.1a and PP.2a narrow, PP.1b and PP.2b moderate: kept. The outside-the-harness half of
  "moderate" is the social-app plan's and the device runs', said in the task. No task writes
  to an external system, a store of its own, or a server; the external-write tier does not
  apply.
- PP.4 gained a wiring check that can fail and a statement of what happens if PP.3 is never
  specified.
**Concurrency honesty:**
- Map confirmed; sequential plan. No parallel candidate: each part reads the one before.
**Discovery (if Phase 0 exists):**
- PP-D1: stays, run at execution (nothing it reads is built). Gained item 7 and a rule for
  the case where item 2 finds no callable writer. Disposition throwaway.
- PP-D2: answered at Pass 2; re-opened lines agree.
- PP-D3: stays; the answer today is "still dropped" (row 5) but the question is about the
  day PP.2 starts. Disposition throwaway.
- PP-D4: command half resolved now by a read-only listing (row 23). The mutant count stays,
  since `people.rs` does not exist. Disposition keep-as-fixture.
**Coherence:**
- The plan still solves its stated problem and has not grown: no task was added.
- Hedges: "the mutation run PP-D4 names" replaced by the command. "The type may change shape"
  (PP.1a Risks) is tied to Open Question 5 and stays. The ADR sentence's "if the reviewer
  judges it a new decision" is a stated rule with an outcome either way and stays.
- Owner questions: none of 1 to 5 and 9 has been walked. This pass does not walk them and
  decides none.
- Risk target 7: the delivery-engine plan's M2.1a says "the key is chosen in this part and
  stated in its PR" and M2.7a "what the set is keyed on is recorded for that plan's PP-D1".
  Neither yet carries the five requirements in Reasoning (store the principal from the key
  package; one key for both tables; name the writer; the moment of the write; pairing again
  after removal). M2.1a's write-set still has no `ffi/` file while the transport has no
  store, so who writes the peer is unnamed there. Still that plan's edit.
- Risk target 8: task text and test names say "peer" for M2 and the rules page states that
  a row is an install; no line found that calls an M2 row a person without saying so.
- Still disagreeing: the persona-identity plan says its question 17 gates PP.1a and PP.3.
**Documentation impact:**
- `TODO.md` had no task; it is PP.1's opening commit. `MUTATION.md` was written by PP.1a but
  listed nowhere; added. The parent's family row exists (row 11); only the State cell is
  left, at PP.4. `CHANGELOG.md` was in Documentation Impact for PP.2b and missing from its
  write-set; added.
- No docs task at the end: each doc is written in the part that makes it true.
**Confirmed ready:** no, as a whole. Per task:
- PP.1a and PP.1b: ready. They start when the parent is ACCEPTED, the delivery-engine plan's
  M2.1 and M2.7a are on main, PP-D1 has run, and Open Questions 2 (list half) and 3 (order
  half) have been walked or deferred to the stated defaults.
- PP.2a and PP.2b: not ready. BLOCKING: Open Question 9 (what happens to the people already
  in the list at the update from the first release to the second). PHASE-GATED on PP.2 as
  well: Open Question 3 (names), Open Question 4 (mute, block, remove).
- PP.3: not ready and not specified. PHASE-GATED: Open Questions 1 (what a connection grants)
  and 2 (what removal means). It returns to the gap-analysis step and Pass 3 when answered.
- PP.4: waits on PP.3 or on the owner's word about it.
- PHASE-GATED, conditional: Open Question 5 (PP.1), asked only if PP-D1 finds the principal
  was not stored. ADVISORY: Open Questions 6, 7 and 8, walked in the persona-identity plan.
- For the owner's override: the agent decision that no PP task waits on the persona-identity
  plan.

### Pass 3: Quality Gates, cross-plan reconcile — 2026-12-22

Run by a fresh agent with no prior context, from the ledger's "for other plans" items, "Pass 2,
carried items for other plans", the closing state section, and each sibling's newest Review Log
entry. Only this file was edited. Siblings were read as they stood at that moment; none had
uncommitted edits (`git status --porcelain` empty in both worktrees). Nothing was built.
**Found:**
- Connections vetting: this plan said mute's home "is decided with the connections plan's C6",
  and its assumptions omitted that no shell can set a mute. The first survived in one place
  (PP.4's deferred list); the second held (`grep` over `ffi/src` and `android/social/src` for
  the mute intents → 0).
- Connections split C1 and C6 into lettered parts: the module is C1a; the mute move is C6a
  and C6b.
- Identity-and-pairing vetting and Pass 3: PP.2a must not read reachability from a record;
  M3.4a keeps one record per root and client; its open question 13 may add a field.
- Delivery-engine Pass 2 and Pass 3: M2.7d is now "the scenario, on the laptop" and the phone
  rung of take-back is in M2.6b's run; this plan named M2.7d as a phone run in four places.
  Its "its sender is told why it was refused" was withdrawn and became its open question 20,
  which this plan's Open Question 2 quoted as written and overlaps. D10 is answered.
- Persona-identity Pass 3: its questions 6, 15 and 17 now say "informs" (its agent decision
  21). This plan still said, in three places, that the two plans disagree.
- Family fact, branch protection on croft main (owner, 2026-12-22): this plan has no open
  question about it and no wording that a red check stops or does not stop a merge. Nothing
  to change.
- Carried items with nothing here: device tags (none in this file), the dry-run tag form (no
  release task), "MR's results file" (not mentioned), M2.6b cited as "the release" (cited
  here only as a run; the first release is cited as M2.6).
**Changed:**
- C1 → C1a (Reasoning); C6 → C6a and C6b (Documentation Impact, Open Question 4); PP.4's
  deferred mute item no longer points back at C6.
- Verified Assumption 5 and Open Question 4 gain the fact that no shell can set a mute.
- PP.2a: a clause on when one person has two records, and a Risks sentence that the row
  reads no reachability from a record and that the record's fields are read as built.
- Delivery shape (device runs, rollback), PP.1b's Validation and PP.4: the phone run is
  M2.6b's; M2.7d is laptop work. PP.1b's Depends on names M2.1a as the part that writes the
  peer; the gate stays M2.1. Documentation Impact names D10's answer.
- Open Question 2: the stale quote replaced, and a pointer to the delivery-engine plan's
  open question 20. No option added or removed; the tag unchanged.
- Verified Assumption 16, PP.3's "What depends on PP.3", Documentation Impact (what IF.7a
  carries here) and § Next pass: the persona-identity plan agrees.
- Status line and § Next pass open items.
**Confirmed:**
- Already agreeing: delivery-engine M2.1a, M2.7a and M2.7c name PP.1b and PP-D1;
  identity-and-pairing M3.4a names PP.2a and PP.2b, M3.4b adds no contact read, and M3.6
  reads Open Question 9; social-app A3 and A4's people part depend on PP.1b and PP.2b and
  expect an error, never an empty list, on a failed read; the parent's family row 11 and its
  decision rows 50, 51 and 57; the release-path plan's checklist item 9.
- Every sibling id cited in live text exists under that id (by `grep`, 2026-12-22):
  delivery-engine M2.1, M2.1a, M2.6, M2.6b, M2.7, M2.7a, M2.7b, M2.7c, M2.7d, D10;
  identity-and-pairing M3.1, M3.1c, M3.2, M3.3c, M3.4, M3.4a, M3.4b, M3.6, agent decision 2;
  social-app A3, A4; connections C1a, C6a, C6b, Open Questions 6 and 7; persona-identity IF.1,
  IF.2, IF.5, IF.7a, questions 6, 14, 15, 16 and 17. Earlier Review Log entries keep the ids
  as they read then.
- Quality gates re-checked on the changed lines. Dependencies still acyclic: M2.1, M2.7a →
  PP.1 → A3 → M2.6b → M2.6c; M2.7d waits on M2.7c and on nothing here; M3.4a → PP.2 → A4's
  people part → M3.6. Write-sets unchanged, each within three files. Nothing here depends on
  moved work: the take-back phone rung moved into M2.6b, which this plan only observes.
- Not applied, and why: the five requirements for M2.1a and M2.7a, and naming PP.3 as a
  possible second writer of the accept check, are still absent from the delivery-engine plan;
  those are that plan's edits. Which of Open Question 2 here and the delivery-engine plan's
  open question 20 records the owner's answer is not settled by either text; left for the
  main session. Open Question 3's options do not list "earliest, latest or all" for a person
  with two records, which PP.2a cites; adding the option is a change to an owner question
  and was not made.

### Spec alignment pass — 2026-12-22

Applied from `ALIGNMENT-ITEMS.md` (the worktree root), one line per item. Every spec line
cited was opened and the quoted words found there.

- AL-17: Open Question 8 narrowed (no mark may say the system verified a person; whatever
  is shown is the person's own act, with how the pairing happened as context). PP.2a gains a
  test and a grep that keep the row to provenance as recorded.
- AL-21: Open Question 4 and PP.4 now say that mute must be reachable (profile:170), that no
  shell can set one, that the task has no owner in the family, and that the gap is declared
  on each release until it has one. When mute ships stays the owner's timing.
- AL-33: Open Question 7 narrowed (a new root is a new lineage and a second row; one row
  only by the person's own say). PP.2a gains the test that nothing merges two roots.
- AL-35: "What 'persona key' means in M2" says an M2 row is an install, names it as the
  interim non-conformance of TU:93, and says no M2 row count is cited as a count of personae.
- AL-37, option (a): recorded in Open Question 2 and PP.3's bounds (a chat of two drops; a
  shared Group records and does not show, and stops offering history). Its three
  sub-questions stay open with the delivery-engine plan's open question 20.
- AL-38: Approach item 4, PP.1a's rules page item, PP.3's lead and bounds, and Open
  Questions 1 and 6: pairing gives a key binding and reachability, acceptance in a Group
  comes from standing, PP.3's rule may not override standing, and a follow never grants what
  a pairing's key binding does. The sentence "a paired peer's messages are accepted" is gone
  from PP.3 and from Open Question 1.
- AL-39: Open Question 2: "the other phone drops you too" and "paired again freely" struck
  with their citations; PP.1a's rules page says the removed person keeps what they hold.
  Left open: whether reading the code again is the explicit act that undoes a removal.
- AL-40: Open Question 4: "one thing" and "block is 'remove'" struck; mute is separate,
  local and unannounced. Left open: where the mute is stored on the device.
- AL-41: Open Question 1 narrowed to which purposes exist; PP.3 gains the bounds and the
  rights-floor row for the day it is specified.
- Minor 19: the citations the header promises are now in the plan (the items above).
- Minor 20: the Exit says "nothing normative is claimed" holds only while PP.3 leaves the
  accept check alone, and routes a change through the messaging-spec-proposals plan's M0.1.
- Minor 21 (this plan's half): nothing in this plan cites P1:176's "Part 2 §5 `vouch` and
  `get_trust_signals`"; the erratum (Part 2 has no `get_trust_signals`, checked: 0 hits) is
  the messaging-spec-proposals plan's to file. No text changed here.

- AL-32 (decided by the owner 2026-12-22, after this pass began: "root key is the identity,
  DID is an address"; true-up decision 13, TU:94, stands): Approach item 4, the Reasoning's
  option 4 and Open Question 6 say a row is keyed by the identity (the root key) and that a
  follow is between addresses. AL-32 does not name this plan; the coordinator asked for it
  wherever a plan asks or hedges which is the identity.

Nothing is awaiting the owner. The other four items first held were decided on 2026-12-22
(`grounding/align-apply/ADDENDUM.md` in the worktree): AL-5 (seal late, then never again),
AL-42 and AL-43 (personal inboxes only; the outer seal built first), AL-44 (the relay as
fallback carriage for chat, behind a stub admission). None names this plan and none changes
a line of it: this plan reads what the delivery-engine plan persists and holds, seals and
carries nothing.

## Execution Log

(empty)

## Next pass

Paste: `/phase-plan execute /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-people.md`

- **Plan:** the path above. **Pass file:** `skills/phase-plan/execute.md` in the installed
  coding-agents checkout. Pass 3 is done (2026-12-21); its Review Log entry is the start gate,
  and it says "confirmed ready: no" for the plan as a whole and "ready" for PP.1 only.
- **Base:** croft `origin/main` `a5a154f`, discovery `origin/main` `1c3be6b`; worktree HEADs at
  Pass 3 croft `2a11b2b`, discovery `2e7dbea`; pull requests croft #39 and discovery #89 carry
  the family of twelve plans. Execution will be on a later base: re-check with
  `git -C /Users/cpettet/git/chasemp/CroftC/croft rev-parse origin/main`, and re-open every
  line Verified Assumptions cites in `ffi/src/session.rs`, `ffi/src/lib.rs` and
  `ports/store-redb/src/local.rs`, since M2.1 and M2.7a will have rewritten them.
  **Branch and worktree for the build:** `claude/people`,
  `/Users/cpettet/git/chasemp/CroftC/worktrees/people/croft`, created when PP.1 starts, with a
  `FEATURE.md`. It does not exist today. (The plan text itself lives on
  `claude/drystone-apply` until croft #39 lands.)
- **Commit OK:** none standing for this plan. Ask before each commit; push and open the pull
  request without asking; merge once its checks are green (parent decision 65, owner 2026-12-22).
- **Before the first task starts, all of these:**
  1. The parent plan is ACCEPTED (owner, ledger P1-1, *"12"*: nothing of this plan starts
     before it, the discovery tasks included).
  2. The delivery-engine plan's M2.1 and M2.7a are on croft `origin/main`.
  3. PP-D1 has run (first run, items 1 to 5) and its answers are in Verified Assumptions. If
     item 2 finds no call a Rust test can make to persist a peer, stop: PP.1b cannot start.
     If item 1 is "cannot be", Open Question 5 is walked first.
  4. Open Question 2 (the list half: is a removed peer absent or shown as removed) and Open
     Question 3 (the order half) are walked with the owner, one per message, or the owner
     defers them and PP.1a builds the stated defaults (absent; ordered by key). Open
     Question 2 is walked with the delivery-engine plan's open question 20, which gates
     M2.7a.
- **Order of the first tasks:** PP.1's opening commit (`FEATURE.md`, `TODO.md` rows) → PP.1a
  tests, one at a time, each seen to fail → PP.1a module and rules page → PP-D4's count and
  the mutation run, its own commit → PP.1b tests → PP.1b session and export → `make gate`,
  named in the output → one pull request for PP.1a and PP.1b. Then stop: PP.2 is not ready.
- **Not executable yet, and what unblocks each:**
  - PP.2a, PP.2b: Open Question 9 (BLOCKING for these two parts), then Open Questions 3
    (names) and 4, PP-D1's second run, PP-D3, and the identity-and-pairing plan's M3.4a on
    main. If the answer to 9 is option (c), gap analysis and Pass 3 again on PP.2 first.
  - PP.3: Open Questions 1 and 2. It has no call chain, wiring test, write-set or
    verification, and is specified, then put through gap analysis and Pass 3, only after
    both answers. Do not improvise it.
  - PP.4: PP.3, or the owner's word that PP.3 is dropped or moved.
- **Locked decisions (do not reopen):** a new people plan is the home of the graph, able to
  take in a follow later (owner, ledger P1-2); the connections plan stays parked; the
  social-app plan owns the screen (plan decision 50); a simple people list in M2 and the full
  view in M3 (plan decision 51); all three provenances are pairings and never a gate (plan
  decision 39); take-back is local and before the first release (plan decision 30); nothing
  of this plan starts before the parent is ACCEPTED (owner, ledger P1-1, *"12"*); the link
  between an account and a persona is designed in the persona-identity plan (owner, ledger
  P1-3, *"8"*).
- **Open items that are not this plan's to close:** the five requirements handed to the
  delivery-engine plan's M2.1a and M2.7a are not in that plan's text yet (read again at the
  reconcile, 2026-12-22); that plan's open question 20 overlaps Open Question 2 here and the
  two are walked together; the agent decision that no PP task waits on the persona-identity
  plan is for the owner's override (that plan now says "informs" and agrees; it changes back
  if the owner overrides); Open Questions 6 to 8 are walked in the persona-identity plan.
- **Risk targets for execution, in order:**
  1. The writer of the persisted peer. Nothing today names the object or the call, and the
     transport crate has no store. PP-D1 item 2 is the first thing read.
  2. A base that moved: `session.rs` and `lib.rs` are written by many family tasks. Rebase
     last and re-read before editing.
  3. A test that is green when written. The Execution Log records each test's observed
     failure; a test with none is reworked.
  4. The mutation run: commit green first, `git status --porcelain` empty, a detached scratch
     worktree, no shared target directory.
  5. Calling an M2 row a person. A row is an install keyed by a device key until M3.1c.
- **Deliverable of execution's first stretch:** PP.1a and PP.1b in one pull request, green on
  `make gate` and on CI. **Done when:** `cargo test -p croft-ffi --test people_pins` passes
  from `ChatSession` on a real store, the generated Kotlin has `people()`, the mutation
  triage is in `MUTATION.md`, and the Execution Log has each part's record.
