# Plan — the connections module: one "are we mutuals" rule, then mute (E134 slice 1)

**Status:** DRAFT, PARKED 2026-10-27 (owner) — landed as the plan of record so it is not an
open PR; the owner's attention is on the Drystone protocol docs first. Pass 1 (croftc-06).
The three framing decisions are the owner's, made 2026-10-07 (see *Decisions*); nothing
below them is reviewed. **Before Phase 0:** an owner review pass and answers to the nine
*Open Questions* still open (1, 3, 4, 5, 7, 8, 9, 10 and 11; question 2 was closed by events
and question 6 was answered 2026-12-21). Questions 8 and 9 are BLOCKING. **No code before review.**
**Pass 1 and its gap-analysis step done 2026-12-21** (the skill's structure added and every
fact re-checked against today's code; see the Review Log), **and the walk answers applied the
same day**. **Pass 2 done 2026-12-21. Pass 3 done 2026-12-21: not confirmed ready** (it is
PARKED, and questions 8 and 9 are open; the Pass 3 entry in the Review Log says what would
have to be true to revive it). Still PARKED: neither the re-check, the answers, the
independent review nor the quality gates restarts anything.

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
| croft-stack `croft-relay-admit/src/caps.rs` + `mint.rs:428–443` | Rust | **the admit helper**, running the callee's own grant: mints or refuses a pass to be heard (a fabric helper; it decides nothing about any Group, TU:97, TU:100, P2:2191) | `resolver.mutuals()` → AppView `getRelationships` |
| croft `android/app/.../caps/Callability.kt` (`areMutuals`, l.86–95) | Kotlin | courtesy pre-check (greys the button, says why) | AppView `getRelationships` |
| connect `web/resolver.js` | JS | the reference engine; the invite page | AppView `getRelationships` |

Three consequences, each already visible in code:

1. **They have drifted.** When the lookup itself fails, admit refuses `Unavailable`
   (`mint.rs:435`, a 503); the Android check throws out of `areMutuals`, its caller catches
   and logs the error (`MainViewModel.kt:65–67`), and the callee card keeps whatever it
   showed before, which may be another callee's answer. (A reply that carries no
   relationship entry reads as *not mutual* in both: `Callability.kt:91–92`,
   `resolver.rs:180–186`.) On a malformed `expires.at`, admit and the reference engine have
   both denied since 2026-08-24 (connect `docs/contract.md:203–208`), yet admit's header
   still calls its rule "a **deliberate divergence** from the reference engine"
   (`caps.rs:14`), and Android's parser throws on such a date (`Xrpc.kt:151`): one stale
   comment and a third engine nobody reconciled. Drift is only caught where an enforcement
   row happens to pin it.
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
  Mute exists in `chat-core` and its unit tests, cannot be set from any shell today
  (Verified Assumption 10), and has no production consumer; moving it is cheap once the
  module exists, so it is phase C6 of this plan rather than a plan of its own.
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

**The matcher's crate is open (Open Question 8, BLOCKING before C2a).** The same ADR's
section "Where call-core sits" says of `call-core`: "It consumes callability; it never
computes it. If a future reading of call-core starts computing grants, that is the
violation". Placing the matcher in `call-core` is what that sentence names. Until the owner
answers, read `call-core::grant` in the diagram above and in C2 to C4 as "the crate Open
Question 8 names"; D3 (admit depends on the core) holds under either answer.

**What the matcher takes is also not fixed yet (P0.7).** admit's matcher today parses JSON
records, hashes a ticket secret and parses an RFC 3339 date, with `serde`, `sha2` and `time`
(Verified Assumption 3). Whether those move into the pure crate or stay at each consumer's
port, with the core taking parsed values, is decided by P0.7 before C2a.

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
under croft-stack `relay/source/crates/croft-relay-admit/`. Bases: croft `origin/main`
`a5a154f`; croft-stack `origin/main` `96027e3` (items 1 to 5 were first read at `e53538e`;
`git diff --stat e53538e 96027e3` over the admit crate, `relay/source/Cargo.toml`, the
toolchain pin and the matrix is empty, and `.github/workflows/gate.yml` did change); connect
`00855fa`. Items 17 to 22 were added by Pass 2, items 23 to 27 by Pass 3 (same bases,
re-read with `git rev-parse origin/main` in each repo; nothing moved since Pass 2).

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
   CheckMutuals }` at `src/caps.rs:110–119`; the mutuals arm at `src/caps.rs:334`. The
   header (`src/caps.rs:14`) and the comment at `:340` still describe the malformed-date
   rule as a divergence from the reference engine; that text is stale (item 7). The mutuals
   arm is resolved in `src/mint.rs:430–441` by `self.resolver.mutuals(&proven.did, callee_did)`
   (`src/resolver.rs:168`, `-> Result<bool, ResolveError>`); a failed lookup maps to
   `MintRefusal::Unavailable` at `src/mint.rs:435`. The resolver reads both directions
   (`following`, `followedBy`) from `relationships[0]` and returns one bool
   (`src/resolver.rs:180–186`); an absent entry is `Ok(false)`. Its behaviour is pinned by
   `tests/resolution.rs:199–215` (`mutuality_needs_both_edges_and_a_failure_denies`), which
   no matrix row names. `caps.rs` also exports the record parsers (`parse_grants:223`,
   `parse_policies:272`, `parse_endpoints:290`), `verify_ticket_secret:306`,
   `matcher_admits:318`, `rules_hold:351` and `resolve_scope:367`, and uses `serde`, `sha2`
   and `time` (`:20–23`; `Cargo.toml:14,28,34`). `matcher_admits` is called at
   `src/mint.rs:397` and `:428` and imported by `tests/caps.rs:17–18` (11 call sites);
   `src/camp.rs:43` imports `parse_endpoints`.
4. **The server-side enforcement row and its pin exist.** croft-stack
   `docs/ENFORCEMENT-SCENARIOS.md:45`; the pinned test is
   `tests/mint.rs:435` `a_mutual_mints_and_a_one_way_follower_does_not` (an integration test,
   not in `src/`). `tests/caps.rs` holds 28 tests, `tests/mint.rs` 18 (`grep -c`).
5. **croft-stack already pins one of our repos by git rev.** `Cargo.toml:45–46`: `ciss` and
   `ciss-cli` from `https://github.com/CroftCommunity/CISS.git` at one `rev`. No dependency on
   croft exists today (`grep 'social-tree-core\|call-core\|CroftCommunity/croft'` over the two
   manifests: 0 hits).
6. **Android's check.** `android/app/src/main/java/ing/croft/call/caps/Callability.kt`:
   `areMutuals` at `:86–95`. A reply with no relationship entry returns `false` at `:91–92`.
   A lookup that fails is a different path: `http.getJson` throws, nothing in `areMutuals`,
   `resolve` or `CallabilityStatus.lookup` catches it, and `MainViewModel.kt:65–67` catches
   and logs it, so `CallabilityStatus`'s state flow is not written and keeps its previous
   value (`null`, or the last callee's answer). `State` is `NotListed | MayNotPermit |
   Callable` (`:21–30`), so there is no arm today that can say "I could not ask". The one
   `when` over `State` in main code is `ui/CallScreen.kt:122–124`. Verdicts are cached five
   minutes (`caps/CallabilityStatus.kt:45`, `DEFAULT_TTL_MS`); admit's lookup is uncached
   (`resolver.rs:163–167`). The parser reads `expires.at` with `Instant.parse`
   (`caps/Xrpc.kt:151`), which throws on a date it cannot parse; what the card then shows is
   not read (P0.3). It is reached from `MainViewModel.kt:44,54,155` (`resolveCallability`).
   Existing tests: `caps/CallabilityTest.kt`, `caps/CallabilityStatusTest.kt`,
   `caps/CallabilityCacheTest.kt`, `workflow/CallabilityJourneyTest.kt`.
7. **connect's engine.** `connect/web/resolver.js:269–297` reads `getRelationships` on the
   public AppView; `connect/docs/contract.md` exists. connect HEAD `00855fa`. **It denies a
   malformed `expires.at`, as admit does:** `web/resolver.js:325–326`
   (`if (Number.isNaN(at) || now > at) return false`), the redeem-time check at `:226–228`,
   and `docs/contract.md:203–208` ("Divergence CLOSED (found 2026-08-20, ported back
   2026-08-24)"); commit `6cb3632` (2026-08-24), an ancestor of HEAD. The contract names
   admit's `src/caps.rs` as "the relay mirror" at `docs/contract.md:197–198` and `:205–206`.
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
    **No shell can set it:** `grep -rn 'ToggleMute\|SetMuted\|toggle_mute\|set_muted' ffi/src`
    is 0 hits; the only `Intent::` values `ffi/src` sends are `Backspace`, `Refresh`,
    `SelectGroup`, `SendMessage` and `TypeChar`; `WiringTest.kt` has no mute case; and
    `android/social` only draws the flag. So in any running app the set is empty. The
    projection reads the set at `core/chat-core/src/project.rs:41,56`. `android/social` is a
    separate application from the calling app, with its own applicationId and store (croft
    `CLAUDE.md`, P7 S1), so the calling app has no path to a set the social app's session
    holds.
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
17. **ADR-0002 on `call-core`.** `docs/adr/0002-core-layering.md:77–89`, section "Where
    call-core sits": the right to call someone is "an authority question, answered by the
    foundation and the caps layer, never by a pond's own state"; `call-core` "consumes
    callability; it never computes it. If a future reading of call-core starts computing
    grants, that is the violation — not the directory's existence." The connections passage
    (`:52–66`) lists "capability grants as edge facts" as foundation-layer, "named here, not
    designed" (`:59–61`). Status line: accepted 2026-08-23, amended 2026-08-24. See Open
    Question 8.
18. **croft-stack's gate.** `.github/workflows/gate.yml:87` runs `cargo test` and `:94`
    `cargo clippy --all-targets` in `relay/source`, both without `--locked` (the broker leg
    has it, `:114,118`). `release-admit.yml` runs `cargo test --locked` and builds
    `--release --target x86_64-unknown-linux-musl -p croft-relay-admit`.
19. **Three workflows read the first `rev` in admit's manifest as the CISS pin.**
    `gate.yml:76`, `release-admit.yml:80`, `release-relay.yml:74`: `grep -oE 'rev =
    "[0-9a-f]{40}"' …/croft-relay-admit/Cargo.toml | head -1`, then `git -C /tmp/ciss-src
    checkout "$PIN"`. A croft `rev` placed above the `ciss` line would be checked out in the
    CISS clone.
20. **How an admit release is cut and deployed.** `release-admit.yml:21` builds on a
    `croft-admit-v*` tag and refuses unless the tag equals the workspace version
    (`relay/source/Cargo.toml:6`, `0.2.1` today; `release-relay.yml:50–54` checks the same
    value for its own tag). The deploy pin is three values, `binary_version`, `binary_url`,
    `binary_sha256` (croft-stack `ansible/group_vars/all.yml:50–52`), and the tarball is
    pre-placed on the box because the releases are private (`all.yml:41–43`).
    `CroftC/.claude/DEPLOYED.md:15,31` shows croft-admit 0.2.1.
21. **There is no staging admit.** The box runs one `croft-admit` unit (`all.yml:46`). The
    staging listener is a second relay unit on 8444 whose mint key's private half "lives
    with the test rig's local croft-admit, never on the box" (`all.yml:160–165`);
    `CroftC/.claude/TESTBED.md:56,108` describe that local admit and where the staging key
    is kept. `DEPLOYMENT.md:46–49` (rule 4) speaks of "the staging listener". A successful
    mint is logged at debug level (`src/mint.rs:335`), and the 2026-09-24 session records "The
    admit unit logs nothing at its filter for a mint"
    (croft-stack `sessions/2026-09-24-crypto-majors-v0.2.1.md:110–111`); a refusal is admit's
    warn-level line "mint refused" with its reason (`src/mint.rs:484`), which is in admit's
    journal and never in a relay's. The matrix row for an outage is
    `docs/ENFORCEMENT-SCENARIOS.md:57` (503 `unavailable`). See Open Question 9.
22. **The architecture cards and the pin register.** `CroftC/.claude/ARCHITECTURE.md:70–75`
    (croft: "Not this repo: … admission decisions (croft-stack) … Provides: the client
    apps") and `:77–82` (croft-stack: "Consumes: CISS crates"); `:204–207` says card and
    identity block are fixed together, `:212` that an edge change updates both affected
    cards. croft `CLAUDE.md` § Identity repeats the croft card. `CroftC/.claude/VERSIONING.md:60–71`:
    "Every pin of another repo's version is a coupling with an owner and a sync rule", with
    a row per pin. Check 47c is in `CroftC/.claude/bin/shared-code.sh:121`, run from
    `workspace-audit.sh:1331`. `gh repo view`: croft PUBLIC, croft-stack PRIVATE.
    `.coordination/claims/` holds only `README.md`.
23. **What the 2026-09-24 admit release did, read in full (P0.8's reading half).**
    croft-stack `sessions/2026-09-24-crypto-majors-v0.2.1.md`: the staging run that day was
    the *relay* on 8444 (`:18`, `:39–46`, `:66–68`); the admit candidate ran nowhere before
    the production converge, which fetched, extracted and stamped it (`:51–54`). So the
    last admit release was rehearsed by its tests and its release build only. The converge
    command is `ansible-playbook site.yml` from croft-stack `ansible/`, and the dry run is
    the same with `--check --diff` (`ansible/README.md:13,51`; the session `:39,47,51`);
    in this shell Ansible needs `< /dev/null > <log> 2>&1` (`:31–32`). Under `--check` the
    extract, the stamp and the restart are skipped by design, so "the dry run therefore
    cannot show the restarts; the pin diff is the evidence of what will change" (`:47–50`;
    the role, `ansible/roles/tenants/tasks/main.yml:72`). What was read back on the box
    afterwards: the `.installed-<version>` stamp, the binary's sha256 against the
    tarball's, the unit's active-since time, loopback `:8401/healthz` 200 (`:70–75`). The
    proof of 2026-09-25 that "the new admit minted" was a **camping pass** from
    `/campToken` (`:93–112`), not a call token from `/grantCall`: it never passed through
    the matcher this plan moves. admit's log filter is `RUST_LOG` if set, else `info`
    (`src/main.rs:353–354`); no `RUST_LOG` is set for the unit (`git grep` over `services`
    and `ansible`: 0 hits), so a mint (`debug`, `src/mint.rs:335`; a camp mint,
    `src/camp.rs:203`) is invisible without a change to the unit's environment. The two
    binaries share one workspace version and "their tags are independent on purpose …
    released on their own clocks" (`release-admit.yml:13–16`): an admit-only release is
    allowed, and the relay's next tag then takes whatever version the workspace has by
    then. The one recorded local admit (croft `ops/RUNBOOK-two-device-call-test.md:296–299`,
    2026-08-21) ran with a `--keygen` throwaway key against the *production* relay in open
    mode; no record shows a local admit holding the staging key and minting for 8444.
24. **Rolling a tenant back by reverting its pins is skipped by the unpack marker.** Read
    from the role, not observed on the box. The extract task carries `creates:
    /opt/<name>/current/.installed-<binary_version>` (`ansible/roles/tenants/tasks/main.yml:57–62`)
    and "the old `.installed-0.2.0` stamps remain beside the new ones (the role adds,
    never removes)" (the 2026-09-24 session `:77`). So after a newer admit is deployed,
    `/opt/croft-admit/current/.installed-0.2.1` is still there; restoring the 0.2.1 pins
    and converging finds the marker, skips the extract, restarts nothing, and reports
    `ok` with the newer binary still running. The restart handler restarts only the
    tenants whose own item changed (`handlers/main.yml`, since 2026-12-21). croft-stack's
    one written rollback, `relay/deploy/ROLLBACK.md`, is for the relay.
25. **The macOS shell dials without asking anything (P0.5, resolved by reading).**
    `shell/apple/Sources/CroftCall/ContentView.swift:82–83` takes "handle or DID" and
    "device" in two text fields; `shell/apple/Sources/CroftCallKit/CallController.swift:54–59`
    (`dial(who:device:)`) passes them straight to `session.dial`. Nothing between the
    field and the dial reads a grant or a verdict, and the shared session says of dial
    tokens "this session mints no dial token yet; dialling tokenless"
    (`ports/call-session/src/steps.rs:444`). The call site where a verdict would be read
    is `CallController.dial`; there is no surface that shows one. See Open Question 10.
26. **Where a Rust source lookup could live (P0.6's reading half).** croft `ports/` holds
    `call-session`, `call-transport-iroh`, `keylayer-openmls`, `store-redb`,
    `transport-iroh`. The only atproto client is `ports/call-session/src/atproto.rs`:
    synchronous (`reqwest::blocking`, `:36–42`), with handle and PDS resolution, sessions,
    service auth, record get/put/delete, `list_endpoints` and `camp_token`; it has no
    `getRelationships` call and no follow read. Its consumers are `bin/croft-arc` and the
    macOS shell. admit's lookup is async on its own client (`src/resolver.rs:168–187`) in
    another repository; Android's is Kotlin behind its `Http` port. No one Rust port could
    serve all three without admit taking a blocking client or the phones taking admit's.
27. **Tools and test homes the tasks name.** `cargo mutants --version` under the pinned
    toolchain: `cargo-mutants 27.1.0`; croft's last recorded round is `ops/JOURNAL.md:689–716`.
    Toolchains `1.94.1` and `1.97.1` are both installed (`ls ~/.rustup/toolchains`).
    `core/chat-core/tests/` does not exist (the crate's tests are inline), so C6b's test
    file is the directory's first. `core/call-core/tests/` holds `camp_rows.rs`,
    `dial_rows.rs`, `rebind_rows.rs` and `enforcement_matrix.rs`, the pattern C2a's
    `grant_rows.rs` follows. `ONE_SIDED_ROWS` is 13 (`enforcement_matrix.rs:18`).
    `workflow/CallabilityJourneyTest.kt` has six journeys, none with a failing lookup;
    `workflow/FixtureExchange.kt` routes through a mock web server and returns chosen
    status codes (`:116`, `:352–354`). `CroftC/.claude/TESTBED.md` registers
    `test_user2` as "the caller identity for mutuals/OAuth" (`:30`) and names no mutual
    pair, no one-way pair and no account holding a mutuals grant; croft's two-device
    runbook has no line containing "mutual".

**Not observed live, carried as risks:** what `getRelationships` returns for blocked,
deactivated and not-found actors (P0.4); a croft-stack CI fetch of a croft git dependency
(P0.2); either core under 1.94.1 or built for `x86_64-unknown-linux-musl` (P0.1); what the
Android card shows on a malformed `expires.at` (P0.3); whether the test rig's local admit
can run a candidate build against the staging relay (P0.8); a rollback of a tenant to an
earlier version on the box (Verified Assumption 24 is read from the role); which test
accounts are mutual, which follow one way, and which holds a mutuals grant (P0.8); what a
phone and the relay each record when a call token is minted and used (P0.8).

## Delivery shape

- **PRs.** Four repositories, so not one PR. croft: one PR per part (C1a, C1b, C2a, C2b,
  C4a–C4d, C5, C6a–C6c, and croft's file of C3h), each a merge commit with a `land:` subject,
  opened without asking, merged once its checks are green (parent decision 65, owner 2026-12-22). croft-stack: one PR each for C3d, C3e,
  C3a, C3f and C3g, plus its file of C3h. The workspace layer (`CroftC/.claude/`) takes one
  PR for C3b and one for C4d; connect takes one for its file of C3h and one for C4d.
- **Merge order.** C1a → C1b → C2a → C2b on croft `main` first. Then C3's eight parts, in
  the one order stated under the C3 heading (the only place it is stated). Only then C4
  (server first: a matcher change reaches admit before any client relies on it).
- **Gates.** croft: `make gate` with the pinned toolchain resolved explicitly
  (`PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"`), and CI's `gate`,
  `core-purity`, `ports-and-ffi`, `shell-apple`, `security / deps`, `security / secrets`.
  croft-stack: its `gate.yml`, which for the relay workspace runs `cargo test` and `cargo
  clippy --all-targets` from `relay/source` under 1.94.1, both without `--locked`
  (`gate.yml:87,94`), after building the pinned CISS binary; the release workflow is the one
  that runs `cargo test --locked` (Verified Assumption 18). The local commands in C3 use
  `--locked`, which is stricter than the gate.
- **Manual steps.** C3g pushes a `croft-admit-v*` tag, which starts the release build. C3c
  is a deploy: `ansible-playbook site.yml` from croft-stack `ansible/` (Verified Assumption
  23), production only on the owner's authorization (`DEPLOYMENT.md` rule 4), with a claim
  file `croft-stack--admit-pin`, and the new tarball placed on the box by hand first (the
  releases are private). What rehearses an admit change before production is Open
  Question 9: the box has no staging admit, and the last admit release had no rehearsal
  beyond its tests.
- **No client release.** This plan cuts no app release. Phones in the field on v0.5.0 keep
  the Kotlin check after C4 lands; only a build from `main` carries the shared rule, and
  the release that carries it is the owner's cut, outside this plan.
- **Device runs.** C4d needs a `testbed--<resource>` claim, the device queue
  (`bash .claude/bin/device-queue.sh --have samsung`), and re-sign-in as step 0. It installs
  a build from `main`; installing over the released APK clears app data and the phone's
  identity with it (`TESTBED.md` § Devices).
- **Calendar.** None. The plan is PARKED; it restarts only on the owner's word, and not
  before the parent plan is ACCEPTED (the header's "What this plan waits on").
- **Rollback.** C1–C2 are additive and revert by reverting the merge. C3 rolls back in
  three steps, and the middle one is easy to miss: (1) restore the three previous pin
  values (`binary_version`, `binary_url`, `binary_sha256` for 0.2.1, `all.yml:50–52`);
  (2) on the box, remove `/opt/croft-admit/current/.installed-0.2.1`, because the role
  skips the extract while that marker exists and the converge would then report `ok` with
  the new binary still running (Verified Assumption 24); (3) `ansible-playbook site.yml`,
  then read back that the running binary's sha256 is the one recorded before the deploy.
  It needs the 0.2.1 tarball still on the box, which C3c confirms before it deploys. Step
  (2) is a hand change to a shared host and step (3) is a production converge: both are
  covered by the owner's authorization for C3c only if that authorization says so (Open
  Question 11). The rollback is rehearsed nowhere; until it has been run once it is a
  written procedure, not a proven one.
  **Trigger** (a Pass 2 agent decision, tightened by Pass 3, for the owner's override in
  Open Question 11). It is armed only after the baseline in C3c has been read on 0.2.1 in
  the same sitting; without a baseline a refusal says nothing about the new build. Any one
  of these orders the rollback with no diagnosis first:
  - the `croft-admit` unit is not active, or restarts, after the converge;
  - `/grantCall` answers 500, or any 5xx other than the 503 `unavailable` the matrix pins;
  - the mutual pair that was minted for on 0.2.1 minutes earlier is refused with an
    authorization answer (`cap_mismatch` or any reason other than `unavailable`);
  - the one-way follower is minted a token.
  One case takes one read first, because a rollback cannot fix it: a 503 `unavailable`
  for the mutual pair. That is also what a real AppView outage looks like (matrix row
  `:57`). The same `getRelationships` request is made from the laptop; if the AppView
  answers and admit still says `unavailable`, roll back; if the AppView itself fails, it
  is the outage row, the deploy is held as not yet observed, and the pair is tried again.
  The trigger stays armed until both observations in C3c are read. C4 reverts by
  reverting the merge; no release is cut by this plan.

## Concurrency Map

All phases sequential: each phase consumes what the one before it added (C2 reads C1's
`Verdict`, C3 pins the rev C2 produced, C4 exposes what C3 has already put in production, C6
extends C1's module), and C3–C4 cross a deploy boundary that must not be raced. C3's parts
do not run in letter order; their one order is stated under the C3 heading.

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
- croft-stack: C3 touches `croft-relay-admit`, three workflows and the deploy pins: a
  **claim** (`croft-stack--admit-pin`) and `DEPLOYMENT.md` rule 4 (Open Question 9).
- connect: C3h edits `docs/contract.md` where it names admit's `caps.rs` as the relay mirror
  (the contract is a contested surface: claim first); C4d adds a `TODO.md` line; the register
  row is in the workspace layer.
- `worktrees/croft-deps` (the dependency-advisory work, same session as this family) may
  rewrite croft's `Cargo.lock`, which C2a also changes: whichever lands second rebases.

## Phases

Every phase is RED first: the named test is written, run, and seen to fail for the stated
reason before the code it tests is written, and the failing output is quoted in the
Execution Log. Verification commands for croft assume `cd` into the croft worktree with
`PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"`; for admit, `cd`
into croft-stack `relay/source` with the `1.94.1` toolchain first on `PATH` the same way
(bare `cargo` is Homebrew's on this machine; each repo is entered, never reached with
`--manifest-path`).

**Expected values come from outside the code under change.** The rows of C1a and C2a are
P0.3's table (three engines read by hand) and admit's existing tests; no row's expected
answer is produced by running the port.

**Mutation rounds** (C1a, C2a, C3e, C6a): after green and after the green state is
committed, `cargo mutants` on the changed file in a detached scratch worktree with no
`CARGO_TARGET_DIR` override; every survivor is written into the Execution Log as
*equivalent* or *real gap*, and a real gap gets a row before the part is called done.

**Checkpoints, where the system is verified whole before going on.** (1) After C2b: croft
`make gate` and CI green on `main`; nothing outside croft has changed. (2) After C3f: from
`relay/source`, `cargo test --locked` and the croft-stack gate green on `main`; the build
holds one matcher. (3) After C3g: a released asset whose checksum was read. (4) After C3c:
the read-back and both observations. (5) After C4b: `make gate`; then C4d on hardware. A
failure at a checkpoint belongs to the part named just before it; no part starts until
the checkpoint before it is green.

### Phase 0 — Discovery (no production code)

- [ ] **P0.1 Do `social-tree-core` and `call-core` build and pass under 1.94.1?**
  - **Probe:** in a detached scratch worktree of croft, `rustup run 1.94.1 cargo test -p
    social-tree-core -p call-core`, then `rustup run 1.94.1 cargo build -p social-tree-core
    -p call-core --target x86_64-unknown-linux-musl`, the target admit is released for
    (Verified Assumption 18). If the musl target cannot be built on the laptop, the build is
    read from P0.2's draft PR with a musl step added, and that is recorded.
  - **Success criteria:** both test suites green under 1.94.1 and both crates built for
    musl, or the first compiler or linker error naming what is missing.
  - **Disposition:** throwaway. Outcome decides C3a's shape: declare `rust-version` and add a
    CI leg in croft, or bump croft-stack's pin.
- [ ] **P0.2 Can croft-stack's CI fetch a git dependency on `CroftCommunity/croft`?**
  - **Probe:** one throwaway croft-stack branch adding the dependency the way `Cargo.toml:45`
    adds CISS, **with the croft line placed above the `ciss` line**; open a draft PR; read the
    `gate.yml` log.
  - **Success criteria:** the fetch and the gate's `cargo test` step succeed, or the exact
    refusal is recorded; and the log line `ciss pin:` is read, because the gate takes the
    first `rev` in the manifest as the CISS pin (Verified Assumption 19): the expected
    result is a failed CISS checkout at a croft sha, which is C3d's RED fixture. (croft is
    PUBLIC by `gh repo view`; the fetch itself is not verified.)
  - **Disposition:** throwaway; the branch and draft PR are closed.
- [ ] **P0.3 The truth table.**
  - **Probe:** walk all three matchers (`caps.rs`, `Callability.kt`, `resolver.js`) against
    one table of cases: mutual / one-way each direction / neither / blocked-either-way /
    deactivated / lookup unreachable (a transport failure or a non-200) / a 200 with no
    relationship entry or a not-found one / malformed `expires.at` / unknown matcher / unknown
    rule / empty device scope / a malformed grant record, recording each engine's answer with
    file:line. For Android the answer is what the callee card shows, including after a throw
    (the card keeping a previous callee's answer is a row, Verified Assumption 6).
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
- [x] **P0.5 What does "the macOS shell uses the same" mean, given it has no callability
  surface today?** (Verified Assumption 12.) **Resolved by reading in Pass 3, 2026-12-21:**
  the call site is `CallController.dial(who:device:)`, nothing is asked before the dial,
  and no surface shows a verdict (Verified Assumption 25). Under this task's own success
  criteria that makes C4c "add the pre-check", which is a product question: Open
  Question 10. The fields below are kept as the record of what was asked.
  - **Probe:** read `shell/apple/Sources/CroftCallKit/CallController.swift` and
    `ContentView.swift` for how a callee is entered and whether anything is asked before dial.
  - **Success criteria:** a named call site where the verdict would be read, or the statement
    that there is none and C4c is dropped or becomes "add the pre-check" (then an owner
    question).
  - **Disposition:** throwaway.
- [ ] **P0.6 Where do the Rust source ports live?** The diagram shows an AppView source
  (C1) and a PDS source (C5), but the only Rust AppView lookup today is admit's own
  `resolver.rs:168`, and Android's is Kotlin. **Half resolved by reading in Pass 3
  (Verified Assumption 26):** for the AppView source the answer is the second one below,
  each consumer keeps its own lookup and only produces `Edge`s, which is what C3e and C4b
  are already written to do; no new croft `ports/` crate is added for it. **Still open,
  and the part C5 waits on:** which consumer carries the PDS source for the measurement
  (admit is where call time is spent), and whether measuring "on real accounts" needs a
  build of admit running somewhere, which would be a second release or a local run.
  - **Probe:** read `ports/` in croft and `resolver.rs` in admit; list which consumer would
    call a shared Rust port and whether it would need async and a HTTP client the core
    workspace does not carry.
  - **Success criteria:** one of: a new croft `ports/` crate named and its consumers listed,
    or "each consumer keeps its own source and only produces `Edge`s".
  - **Disposition:** throwaway. Decides C5's write-set.
- [ ] **P0.7 What does the shared matcher take: raw records, or parsed values?** admit's
  matcher module parses JSON records, hashes a ticket secret and parses an RFC 3339 date
  (`serde`, `sha2`, `time`; Verified Assumption 3). The pure crate has no dependencies today
  and must stay wasm32-clean. If parsing stays with each consumer (Kotlin's `Xrpc`, admit's
  `parse_grants`), a malformed record can still be read differently by server and client,
  which is the drift this plan exists to end.
  - **Probe:** read `caps.rs:223–306` and `caps/Xrpc.kt` side by side and list every place
    the two parse the same record differently (P0.3's malformed-record row is the input);
    `cargo tree` for `serde`, `sha2` and `time` against `wasm32-unknown-unknown` in croft's
    pinned toolchain.
  - **Success criteria:** one of: "the core takes parsed values; parsing stays at the ports;
    these named differences are closed by these named rows", or "parsing and hashing move
    into the crate, with these dependencies, each wasm32-clean". Either way C2a's write-set
    and dependency list are restated from the answer.
  - **Disposition:** throwaway. Decides C2a's dependencies and C3f's deletions.
- [ ] **P0.8 How is a candidate admit rehearsed, released and observed?** (Verified
  Assumptions 20 and 21.) **The reading half was done in Pass 3 (Verified Assumption
  23):** the last admit release was not rehearsed anywhere before production; the
  converge and dry-run commands are known; admit shows no mint at its log filter and
  making one visible is a change to the unit's environment; an admit-only release is
  allowed by the workflows. **What is left needs a run or a live read, so it stays a
  task:** (a) start the candidate admit on the laptop with the staging mint key and mint
  for the relay on 8444, or record the exact refusal; (b) name, by a read-only
  `getRelationships` and `listRecords` on the test accounts in `TESTBED.md`, one pair
  that is mutual, one that follows one way, and the account whose grant uses the
  mutuals matcher; if any of the three does not exist, creating it is a write to those
  accounts' repositories and comes back as an owner question, not a step taken here;
  (c) dial once with a mutuals grant on today's production and record, verbatim, the
  line the calling phone logs when `/grantCall` answers 200, the line it logs on a
  refusal (`MainViewModel.kt:294`, "dial refused: …", is the candidate), and whether
  the relay's journal shows a line for the call token. C3c's observations are written
  from (b) and (c) and are not final until this task has run.
  - **Probe:** read croft-stack `sessions/2026-09-24-crypto-majors-v0.2.1.md` in full, the
    release runbook it cites and `CroftC/.claude/TESTBED.md:50–60,108` for: whether the
    candidate admit binary was run anywhere before production on 2026-09-24; how the test
    rig's local admit is started and whether it can run a candidate build with the staging
    mint key against the relay on 8444; admit's log filter in production and whether a mint
    can be made visible without a config change; whether bumping the shared workspace
    version for an admit release obliges a relay release too.
  - **Success criteria:** a written sequence for "candidate admit, rehearsed, then released",
    with each step's observable line and the unit it is read from, or the statement that no
    rehearsal vehicle exists today. Feeds Open Question 9 and fixes C3g's and C3c's fields.
  - **Disposition:** throwaway.

**Done when:** P0.1–P0.8 each have a recorded answer in Verified Assumptions, and every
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
- **Test first, and the rows it must hold.** `connections_table.rs` is written and seen
  to fail to compile (no `connections` module) before `connections.rs` exists. One row
  each, by name, expected answers from P0.3 and P0.4:
  - both edges present → `Mutual`;
  - only a→b → `OneWay` naming that direction; only b→a → `OneWay` naming the other
    (two rows, so swapping the directions fails one of them);
  - the lookup was made and returned no edge → `Neither`;
  - the lookup could not be made → `Unknown` carrying the reason, and never `Neither`;
  - the same pair asked in the other order (`mutual(b, a, …)`) gives the mirrored answer;
  - an edge between a and a third subject does not count toward a and b;
  - a duplicate of one edge is still one-way, not mutual;
  - a↔b where one edge is marked `AppView` and the other `Pds` → `Mutual`, both sources
    readable from the verdict's evidence (D1);
  - `a == b` → the answer P0.3's table records for a person asking about themself;
  - if P0.4 says a `Blocked` arm is needed, its rows, from P0.4's raw responses.
  The input must be able to say "could not ask": an empty edge list cannot tell "asked,
  none" from "not asked". So `mutual` takes the outcome of the lookup (edges, or a
  failure with its reason), not a bare edge list; the signature in *Approach* is a
  sketch and this row fixes it.
- **Logging:** none; the module is pure and has no clock or I/O. The reason inside
  `Unknown` is what a caller logs.
- **Risks:** an orphan module if C2a slips; `Unknown` collapsing into `Neither` under a
  refactor (the mutation round is the check).
- **Done when:** (behavioural) given the outcome of a lookup, the module answers Mutual,
  OneWay with its direction, Neither, or Unknown with a reason, and never answers Neither
  when a lookup was not possible; (verification) `cargo test -p social-tree-core --test
  connections_table` and `cargo check -p social-tree-core --target wasm32-unknown-unknown`.
  This verification runs the module alone, because it has no entry point yet; the command
  that runs it through an entry point is C2a's, then C3a's.
- **Validation:** narrow. Table test, then the mutation round on `connections.rs`
  (Phases intro) with every survivor triaged in the Execution Log.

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

**Both parts wait on Open Question 8 (BLOCKING):** whether this crate may hold the matcher
at all. The file paths below are written for `call-core` and are re-read against the
owner's answer; if the answer is a different crate, the paths change and the ADR edit that
answer requires joins the write-set of C2a (splitting it if that passes three files).

**C2a — the matcher.**
- **Call chain:** none in production until C3a (admit's `mint.rs`) and C4a (`ffi/src/rules.rs`).
  Within the cores: `call_core::grant::admits` → `social_tree_core::connections::mutual`.
- **Wiring test:** `core/call-core/tests/grant_rows.rs`, a row "mutuals grant, edges both ways
  → Admit; one way → Refuse; lookup failed → Refuse(Unavailable) or the owner's answer to Open
  Question 1", driven through `call_core::grant::admits` so that it fails if `grant` does not
  call `connections::mutual`. RED before `grant.rs` exists.
- **Depends on:** C1a; P0.7; Open Question 8 (BLOCKING); Open Questions 1 and 5.
- **Write-set:** `core/call-core/src/grant.rs` (new), `core/call-core/src/lib.rs` and
  `core/call-core/Cargo.toml` with croft's `Cargo.lock` (the module line and the
  dependencies, one unit), `core/call-core/tests/grant_rows.rs` (new).
- **Test first, and the rows it must hold.** `grant_rows.rs` is written and seen to fail
  to compile before `grant.rs` exists. Beside the wiring row above, one named row for each
  branch admit has today (`caps.rs:318–360`), with its edge, so that a one-line change to
  the port fails a row:
  - mutuals grant with an identity proof: `Mutual` admits; `OneWay` in each direction
    refuses; `Neither` refuses; `Unknown` gives the answer to Open Question 1;
  - mutuals grant with a ticket proof refuses (a proof of the wrong kind never admits);
  - registered-callers grant: a listed DID admits; an unlisted DID refuses; a DID that
    differs from a listed one only by letter case, or by a trailing character, refuses;
    an empty list refuses;
  - ticket grant: the right secret admits; a wrong secret refuses; an empty secret
    refuses; an identity proof against a ticket grant refuses;
  - an unknown matcher refuses;
  - and, for whichever rules P0.7 moves into the core: `expires.at` one second in the
    future holds, exactly now holds (admit compares `now <= at`), one second past fails,
    unparseable fails; `maxUses n` holds at `n - 1` prior uses and fails at `n`;
    `burnOnSuccess` holds at 0 and fails at 1; an unknown rule fails; an empty rule list
    holds.
  Dates in rows are built from the row's own `now`, never written as calendar dates.
  Recorded against this parked task at the spec alignment pass, 2026-12-22 (alignment items
  AL-1 and AL-4; the owner's answer to AL-1 that day: "I agree"). The comparison of
  `expires.at` with `now` is allowed because the call grant is a reachability lease, not an
  authority. The date in the published record is the issuer's assertion, read by the helper
  acting for her; the `now` it is compared with is that helper's own clock. The same holds
  for the pass admit mints and the relay checks, where the phone only counts `expiresIn` on
  its own clock. Each is a declared clock use with its own row on the profile, handed to the
  messaging-spec-proposals plan's M0.4, and each can affect only whether a call is heard,
  "never the authority or validity of what it says" (the settled clock rule, true-up item
  39). Neither the grant nor the pass is ever evidence of standing in a Group. A grant
  otherwise ends when its issuer deletes or rotates it (TU:122). When this plan is revived,
  C2a's Done-when gains: the row for the call grant's date exists in M0.4's list, and a
  `grant_rows` case shows that an expired grant changes only the admit answer and no
  folded fact.
- **Logging:** none in the core. The refusal reason is a value the caller logs (C3a, C4b).
- **Risks:** `call-core` gains its first dependency (today it has none) and must stay
  wasm32-clean; if P0.7 moves parsing and hashing in, it also gains `serde`, `sha2` and
  `time`, each of which must be wasm32-clean; a port that "improves" a fail-closed choice.
- **Done when:** (behavioural) one Rust function answers "may this proof use this grant" for
  every row of the P0.3 table, with the same answers admit gives today; (verification)
  `cargo test -p call-core --test grant_rows` and
  `cargo check -p call-core --target wasm32-unknown-unknown`.
- **Validation:** narrow, then the mutation round on `grant.rs` (Phases intro). This
  verification still has no production entry point above it; that is C3a's.

**C2b — the matrix.**
- **Call chain:** `core/call-core/tests/enforcement_matrix.rs` walks
  `docs/ENFORCEMENT-SCENARIOS.md`. Today it fails only when a `RUST:` pin names a test that
  does not exist, or when the count of rows with `PIN:` and no `RUST:` changes
  (`enforcement_matrix.rs:62–103`); a row with neither pin passes it.
- **Wiring test:** a new test in `enforcement_matrix.rs`,
  `the_matrix_pins_the_mutuals_rule_in_rust`, asserting the document has a mutuals row
  whose `RUST:` pin names a test in `tests/grant_rows.rs`. RED before the rows are written
  (the document has no mutuals row), GREEN after.
- **Depends on:** C2a; Open Question 8.
- **Write-set:** `docs/ENFORCEMENT-SCENARIOS.md`, `core/call-core/tests/enforcement_matrix.rs`,
  `CHANGELOG.md`.
- **Risks:** croft's matrix has no mutuals row today (`grep -i mutual`: 0 hits), so these are
  new rows, not edits; the walker alone would not notice a missing row, which is why the
  named test is added. The new rows carry a `RUST:` pin and no `PIN:`, so
  `one_sided_rows_only_shrink` (count 13) is unaffected; if a row is given a Kotlin `PIN:`
  as well in C4b, the count still does not move.
- **Done when:** (behavioural) the client half of the mutuals rule is a pinned, meta-gated
  row; (verification) `cargo test -p call-core --test enforcement_matrix`.
- **Validation:** narrow.

### C3 — admit depends on the core

croft-stack pins croft at a rev for `call-core` + `social-tree-core`; `caps.rs`'s matcher
is deleted and `mint.rs` calls `call-core::grant`. Every existing croft-stack enforcement
row must still pass **unchanged**. One exception is allowed and it is explicit: a row that
an owner answer changes (Open Question 1 is the one still open that could) is carried as a
named row edit in its own commit, with a line in the release notes of C3g saying what
production now does differently. Any other changed row is an unexplained semantics change
and stops the phase. ARCHITECTURE.md declares the new edge (croft → croft-stack,
build-time). The bump rule is written down: a croft rev bump in croft-stack is a decision
(audit check 47c already reminds), and **a matcher semantics change ships to admit before
any client relies on it** (server-first, as the contract's own ordering). Deploy:
production is owner-authorized; what rehearses the candidate first is Open Question 9.

**The run order, stated here and nowhere else: C3d, C3e, C3a, C3f, C3b, C3h, C3g, C3c.**
The parts are written below in that order. The letters record when a part was written,
not when it runs. Why this order: C3d first, so the workflows stop taking the first `rev`
in the manifest as the CISS pin before a second `rev` exists; C3e next, so the resolver
can say which way a follow runs before anything needs two edges; C3a then pins the croft
rev that contains C2b and makes `mint.rs` call the core; C3f deletes the local matcher,
which cannot happen while `mint.rs` uses it; C3b and C3h write the records of an edge
that now exists (C3h after C3b, and after C3f, because it re-points the contract at a
file that has just lost its matcher); C3g cuts the release from a tree that holds one
matcher; C3c deploys what C3g released. Each part merges before the next starts. Paths
without a repo are under croft-stack `relay/source/crates/croft-relay-admit/`.

**C3d — the workflows read the CISS pin by name.**
- **Call chain:** a pull request to croft-stack → `gate.yml` step "build pinned ciss binary"
  (`:76`) → `git -C /tmp/ciss-src checkout "$PIN"`; the same line in `release-admit.yml:80`
  and `release-relay.yml:74`.
- **Wiring test:** the gate itself, watched through a pushed pull request, with two
  fixtures: the manifest with a croft `rev` above the `ciss` line must fail the CISS
  checkout before this part (P0.2's draft PR is that run) and pass after it; the manifest
  as it is today must pass both before and after.
- **Depends on:** P0.2.
- **Write-set:** croft-stack `.github/workflows/gate.yml`, `release-admit.yml`,
  `release-relay.yml` (the `grep` anchored to the `ciss =` line in each).
- **Risks:** the two release workflows run only on a tag, so their copy of the change is
  first exercised by C3g; a typo there fails the release, loudly, not the deploy.
- **Done when:** (behavioural) CI builds CISS at the CISS rev whatever else the manifest
  pins; (verification) the gate run on the fixture pull request, with its `ciss pin:` log
  line read.
- **Validation:** moderate: a CI gate proved through a pushed pull request, both fixtures,
  each run's id and its `ciss pin:` line quoted in the Execution Log. Running the `grep`
  by hand on a laptop proves the pattern and not the workflow, and does not count.

**C3e — admit's resolver reports both directions.**
- **Call chain:** HTTP `/grantCall` → `mint.rs` `qualify` (`:389`, the block at `:428–443`)
  → `resolver.mutuals` (`src/resolver.rs:168`), which today folds `following` and
  `followedBy` into one bool (`:180–186`).
- **Wiring test:** `tests/resolution.rs::mutuality_needs_both_edges_and_a_failure_denies`
  (`:199–215`), rewritten first to expect the two directions separately (mutual: both;
  one-way: one, with its direction; a failed lookup: an error). RED against today's bool.
  The pinned matrix row (`tests/mint.rs:435`) stays green and unchanged throughout.
- **Depends on:** C3d.
- **Write-set:** `src/resolver.rs`, `tests/resolution.rs`, `src/mint.rs` (the call site
  only; it still decides locally in this part).
- **The cases the rewritten test holds**, each against the test's fake AppView: both
  `following` and `followedBy` present → both directions; `following` only → that one
  direction; `followedBy` only → the other; a relationship entry with neither → none; a
  200 with an empty `relationships` list → none, not an error; a field present but an
  empty string → absent (today's `!s.is_empty()`); a non-200 → an error; a body that is
  not JSON → an error. The fake answers non-200 and broken bodies the way P0.4's raw
  responses show the real AppView does, once P0.4 has them.
- **Logging:** the resolver's existing denial line for a failed lookup is kept as it is.
  Nothing new is logged here; the direction is logged in C3a, where it is used.
- **Risks:** the answer for an absent relationship entry must stay "neither", not an error
  (Verified Assumption 3), unless P0.3's rows say otherwise.
- **Done when:** (behavioural) admit knows which way a one-way follow runs, and still mints
  for a mutual and refuses a one-way follower; (verification) from `relay/source`,
  `cargo test --locked -p croft-relay-admit --test resolution --test mint` (the second
  suite drives `/grantCall`, the entry point).
- **Validation:** narrow, then the mutation round on `src/resolver.rs`'s `mutuals`
  function only (croft-stack's toolchain, a detached scratch worktree).

**C3a — the pin and the call.**
- **Call chain:** HTTP `/grantCall` → `mint.rs` `qualify` → two `Edge`s built from C3e's
  answer (source `AppView`; `observed_at` from the clock value `grant_call` reads at
  `mint.rs:261`, passed down to `qualify` if it is not already in scope there) →
  `call_core::grant::admits` → `social_tree_core::connections::mutual`.
- **Wiring test:** two checks together, because the pinned row alone cannot tell a local
  matcher from the shared one (it is green today). (1) The pinned row
  `tests/mint.rs::a_mutual_mints_and_a_one_way_follower_does_not`, unchanged and green.
  (2) A structural check, RED before this part (run 2026-12-21 against `origin/main`:
  `matcher_admits` is named on three lines of `src/mint.rs`, `:38`, `:397`, `:428`, and
  `call_core::grant` on none): `grep -c 'matcher_admits' src/mint.rs` prints 0 and
  `grep -c 'call_core::grant' src/mint.rs` prints at least 1. A grep is the strongest
  check there is at this point, because the two matchers are meant to give the same
  answers and no behaviour can tell them apart. The proof is complete at C3f, where no
  local matcher is left for the row to pass through.
- **Logging.** The refusal line stays exactly as it is (`warn`, "mint refused", with
  `reason` and `cap`, `src/mint.rs:484`): the matrix and anyone reading the journal know
  those reason words. One line is added at `debug`, beside the existing "minted" line:
  the core's verdict for a mutuals grant (`Mutual`, `OneWay` with its direction,
  `Neither`, or `Unknown` with its reason) and the source of the edges. No DID is logged
  at any level above `debug`, and the log filter is not changed by this plan.
- **Depends on:** C2b on croft `main`; C3d, C3e; P0.1, P0.2; Open Question 8; claim
  `croft-stack--admit-pin`.
- **Write-set:** `Cargo.toml` with `relay/source/Cargo.lock` (one unit; the croft lines go
  below the `ciss` lines even after C3d), `src/mint.rs`.
- **Risks:** any enforcement row changing; the two toolchains; the larger dependency surface
  in a production server; `matcher_admits` is still exported from `caps.rs` after this part
  and used only by `tests/caps.rs`, a gap that closes in C3f and is named here.
- **Done when:** (behavioural) a mutual is minted a call token and a one-way follower is
  refused, decided by the shared core; (verification) from `relay/source`,
  `cargo test --locked -p croft-relay-admit --test mint` and the full `cargo test --locked`.
- **Validation:** moderate: tests through `/grantCall`, then the rehearsal Open Question 9
  settles. This part's state is "merged", not "deployed": nothing reaches the box before
  C3c.

**C3f — the local matcher is deleted.**
- **Call chain:** none added. `caps.rs` loses `matcher_admits` and whatever else P0.7 moved
  to the core; it keeps what admit alone uses (at least `parse_endpoints`, imported by
  `src/camp.rs:43`, and `resolve_scope`).
- **Wiring test:** the pinned row again, green with no `matcher_admits` anywhere under
  `src/` (`grep -rn 'matcher_admits' src` prints nothing): the build no longer contains a local matcher, so the row can
  only pass through the core. `tests/caps.rs` imports `matcher_admits` at `:17–18` and
  calls it 11 times, so it stops compiling the moment the function goes: that is this
  part's RED, and it is why the deletion and the test file are one part.
- **Depends on:** C3a; P0.7.
- **Write-set:** `src/caps.rs` (the deletion, and the stale "deliberate divergence" text at
  `:14–15` and `:340–341` corrected), `tests/caps.rs` (each matcher test retired with a
  note naming the row of croft's `core/call-core/tests/grant_rows.rs` that now carries it,
  or re-pointed at the core where it tests admit's own glue).
- **Risks:** retiring a test whose case the ported table does not carry. The check: every
  retired test names its replacing row, and C2a's "Dual-graded" claim is re-read here.
- **Done when:** (behavioural) admit contains one matcher, the shared one; (verification)
  from `relay/source`, `cargo test --locked`, and `grep -rn 'fn matcher_admits' src`
  prints nothing (`grep -rc` would print one count per file and is not used).
- **Validation:** narrow.

**C3b — the declared edge and the bump rule.**
- **Call chain:** not code.
- **Wiring test:** `bash .claude/bin/workspace-audit.sh`: check 47c
  (`.claude/bin/shared-code.sh:121`) must print a line beginning `NOTE  croft-stack: pins
  croft@`. Run 2026-12-21, the audit prints `croft-stack: pins CISS@c5d70ca` and
  `discovery: pins croft@9f7d0c6` and no croft-stack line for croft, so the check fails
  today for the right reason; a check that only looked for the word "croft" would
  already pass on discovery's line. The check reads croft-stack's lockfile in the
  checkout at the workspace root, so that checkout is pulled to the merged C3a first.
- **Depends on:** C3a.
- **Write-set:** `CroftC/.claude/ARCHITECTURE.md` (the croft card and the croft-stack card
  together, and the edges diagram: croft now provides the calling rule's crates and
  croft-stack consumes them at build time), `CroftC/.claude/SHARED-CODE.md` (the pin's row
  and the server-first bump rule), `CroftC/.claude/VERSIONING.md` (a row for the croft pin
  in § Cross-repo pins, with its owner and sync rule).
- **Risks:** the workspace layer is a separate repo and PR; the cards and the identity
  blocks of C3h are meant to change together and here cross three repositories, so they
  land the same day.
- **Done when:** (behavioural) both architecture cards name the edge, the pin has a
  versioning row, and the audit reports the pin; (verification) `bash
  .claude/bin/workspace-audit.sh | grep 'croft-stack: pins croft@'` prints one line (the
  audit takes about two minutes).
- **Validation:** narrow.

**C3h — the identity blocks and the contract's pointer.**
- **Call chain:** not code.
- **Wiring test:** not code; the check that the text is connected is a `grep` of each
  identity block for the other repository's name on its Provides or Consumes line, and
  `grep -n 'caps.rs' connect/docs/contract.md` no longer naming a file that holds no
  matcher (run 2026-12-21: it prints `:198` and `:206`, both naming admit's `src/caps.rs`,
  so the check fails today as it should).
- **Depends on:** C3f (the contract's pointer is stale only once the matcher has left
  `caps.rs`), C3b.
- **Write-set:** croft `CLAUDE.md` § Identity, croft-stack `CLAUDE.md` § Identity, connect
  `docs/contract.md` (`:197–198` and `:205–206`, "the relay mirror"). Three repositories,
  three PRs.
- **Risks:** connect's contract is a contested surface (a claim before the edit); the edit
  is a pointer change only and must not read as a contract version change.
- **Done when:** (behavioural) a session starting inside croft or croft-stack reads the new
  edge, and the contract points at where the relay's matcher now lives; (verification) the
  greps above, and `bash .claude/bin/workspace-audit.sh` reporting nothing new.
- **Validation:** narrow.

**C3g — the release.** Fields that depend on P0.8 say so; nothing here is assumed from the
2026-09-24 release.
- **Call chain:** a `croft-admit-v<version>` tag → `release-admit.yml` (refuses unless the
  tag equals the workspace version, then tests with `--locked` and builds the musl binary)
  → a release asset and its checksum.
- **Wiring test:** the release workflow run itself: green, with the asset's sha256 read from
  the run and compared with the downloaded file. It is also the first run of C3d's change
  in the release workflows.
- **A refusal before the tag.** The tag is pushed only from a commit where, in
  `relay/source/crates/croft-relay-admit`, `grep -rn 'fn matcher_admits' src` prints
  nothing and `grep -c 'call_core::grant' src/mint.rs` is at least 1. That is what stops
  C3a's interim tree, which still exports the local matcher, from being released by
  accident; both outputs are quoted in the Execution Log with the commit's sha.
- **Depends on:** C3f, C3b, C3h merged; P0.1 (musl); P0.8 (whether the shared workspace
  version obliges a relay release as well).
- **Write-set:** croft-stack `relay/source/Cargo.toml` with `Cargo.lock` (the version, one
  unit), croft-stack `CHANGELOG.md` (the release section, including any row an owner answer
  changed).
- **Risks:** the workspace version is shared with the relay (`release-relay.yml:50–54`
  checks the same value), so an admit-only bump leaves the relay's released version behind
  the manifest; P0.8 says whether that is acceptable or a relay release rides along.
- **Done when:** (behavioural) a released admit binary exists that contains the shared
  matcher; (verification) the workflow run, the asset's checksum, and `gh release view`.
- **Validation:** external write: a tag and a release, in three steps. (1) Dry run: on
  the version-bump pull request, the croft-stack gate green, and from `relay/source`
  `cargo test --locked` and the musl release build that P0.1 showed can be made (on the
  laptop, or in CI if it cannot); the tag name and the commit it will point at are
  written down and compared with the workspace version, which is the check the workflow
  itself makes. Nothing is pushed. (2) The supervised write: one tag pushed, the run
  watched to its end. (3) Read back: `gh release view croft-admit-v<version> --repo
  CroftCommunity/croft-stack` lists the tarball and its `.sha256`; `gh release download`,
  then `shasum -a 256` equals the published value. A release that is wrong is not
  deleted or re-tagged: it is left unpinned and the next patch version replaces it,
  because nothing consumes a release until C3c writes its pin. A failed run is re-run on
  the same tag through the workflow's manual trigger (`release-admit.yml:22–27`).
  States: built → merged → released, with the run id.

**C3c — the deploy.** The observations in this part are written from what has been read,
not from a run: no call token has ever been watched through a deploy (Verified Assumption
23), so the exact lines are fixed by P0.8 (b) and (c) before this part starts.
- **Call chain:** the released tarball placed on the box by hand → the three pin values in
  croft-stack `ansible/group_vars/all.yml:50–52` → `ansible-playbook site.yml` → the
  `croft-admit` unit.
- **Wiring test:** not a unit test. Two observations in production, each read from the
  place that can show it: (1) the mutual pair that P0.8 (b) names dials with its mutuals
  grant and `/grantCall` answers 200 with a token: read on the calling phone, in the line
  P0.8 (c) recorded, together with no "mint refused" line for that grant in admit's
  journal in the same minute. admit itself logs nothing for a mint at its filter, and
  the camping pass that proved the 2026-09-24 deploy is not evidence here, because a
  camping pass never reaches the matcher. (2) The one-way follower P0.8 (b) names dials
  and is refused: admit's own journal line `mint refused` with `reason=cap_mismatch`,
  and the phone's refusal line. The outage row (`ENFORCEMENT-SCENARIOS.md:57`) is not
  provoked in production; it is observed in the rehearsal only.
- **Depends on:** C3g; Open Question 9 (BLOCKING: what the rehearsal is); Open Question
  11 (whether the rollback is authorized with the deploy); P0.8; the owner's
  authorization for production; claims `croft-stack--admit-pin` and a
  `testbed--<resource>` claim with the device queue, because both observations need a
  phone that can dial (re-sign-in is step 0).
- **Write-set:** croft-stack `ansible/group_vars/all.yml` (the three pin values) and a
  `sessions/` record; `CroftC/.claude/TESTBED.md` (the mutual pair, the one-way follower
  and the mutuals grant that P0.8 (b) named, as locations and never values; a separate
  pull request to the workspace layer); `CroftC/.claude/DEPLOYED.md` is generated, never
  hand-edited.
- **Risks:** a refusal that used to be an admit on the live call path; the rollback has
  a step a pin revert alone does not do (the unpack marker, Verified Assumption 24) and
  has never been run; the phones in the field are on v0.5.0 and are the real callers
  during the window; a test account whose sign-in has lapsed reads as a refusal, which
  is why the baseline comes first.
- **Done when:** (behavioural) production admit decides mutuals with the shared core;
  (verification) the read-back and the two observations below, each from its own place,
  in the session record with their times, and the rehearsal's record per Open Question 9.
- **Validation:** external write, in the order below. Nothing in it is skipped because an
  earlier step was green.
  1. *Rehearsal:* whatever the owner's answer to Open Question 9 names, with its record.
  2. *Baseline, on 0.2.1, the same sitting:* the running binary's sha256 and the
     `.installed-*` markers in `/opt/croft-admit/current` are read and written down; the
     0.2.1 tarball is confirmed present in `/opt/croft-admit`; the mutual pair is minted
     for and the one-way follower is refused, on the old build. If either baseline
     observation fails, the deploy does not start: the fixture is wrong, not the build.
  3. *Dry run:* the new tarball is pre-placed and its `sha256sum` on the box compared;
     then `ansible-playbook site.yml --check --diff`. What it must show: the fetch for
     croft-admit as `ok` (checksum matched, nothing downloaded) and no change to any
     other tenant or to the relay. What it cannot show: the extract, the marker and the
     restart are skipped under `--check` by design, so the diff of the three pin values
     in the pull request is the statement of what will be written. Any other `changed`
     line is explained before going on (on 2026-09-24 a Caddy key line was the known
     noise).
  4. *The supervised write:* there is one admit unit, so the small run and the full run
     are the same converge; what makes it supervised is that the owner has authorized
     it for this hour and the trigger in Delivery shape is armed. `ansible-playbook
     site.yml`, with stdio redirected to a log file.
  5. *Read back, every write:* `/opt/croft-admit/current/.installed-<version>` exists;
     the binary's sha256 equals the one inside the released tarball; `croft-admit` is
     active since the converge time and its journal shows the `croft-relay-admit
     starting` line once; loopback `:8401/healthz` answers 200; no other unit's
     active-since time moved; a second `ansible-playbook site.yml` reports `changed=0`.
  6. *Observed:* the two observations in the Wiring test, then the trigger is stood
     down and the session record written.
  Reruns are safe: the converge is idempotent and step 5 ends by proving it. The
  rollback is the three steps in Delivery shape; it covers the one thing written, the
  binary; this plan changes nothing admit stores (its use ledger was not re-read in
  this pass and is named here so that the deploy checks it). States: built → merged →
  released → deployed → observed; the part is done only at observed.

### C4 — the clients adopt it

`croft-ffi` exposes `call-core::grant`; Android's `Callability.kt` keeps only its port (the
AppView lookup, now producing `Edge`s) and renders the core's verdict, including
`Unknown` as words rather than *not callable*. The macOS shell uses the same. Device
verification on both phones (claim `testbed--*`; TESTBED.md step 0 re-sign-in). connect's
`resolver.js` stays JS: a SHARED-CODE register row + TODO.

**C4a — across the FFI.**
- **Call chain:** generated Kotlin/Swift `grantAdmits(...)` → `ffi/src/rules.rs` (beside
  `dial_plan:328`) → `call_core::grant::admits`.
- **Wiring test:** a new case in `ffi/tests/rules_pins.rs` (the file that pins the other
  `rules.rs` exports, `camp_plan` and `dial_plan`; `call_pins.rs` holds the `CallSession`
  loopback tests) and one in the Kotlin JVM bindings test that `make bindings` runs, both
  calling the exported function. RED before the export.
- **Depends on:** C3c observed (server first); Open Question 8.
- **Write-set:** `ffi/src/rules.rs`, `ffi/tests/rules_pins.rs`, `ffi/kotlin/src/test/kotlin/WiringTest.kt` (the
  test `make bindings` runs).
- **Test first, and what the two cases hold.** Both are written and seen to fail (no
  such export) before `rules.rs` is edited. The Rust case in `rules_pins.rs` crosses one
  row for each outcome the core can give: admit; each refusal reason, with the reason's
  text read on the far side and asserted non-empty and different for each reason; and
  the could-not-check outcome, asserted to be neither an admit nor a refusal. The Kotlin
  case in `WiringTest.kt` calls the generated function for a mutual and for a one-way
  follower and reads the reason string through the generated type.
- **Logging:** none added; the function is a pure rule like `dial_plan` beside it, and
  the shells log what they do with its answer.
- **Risks:** a uniffi enum with a fieldless variant crosses with an empty message (the S1
  lesson): every variant carries a `reason`.
- **Done when:** (behavioural) Kotlin and Swift can ask the core "may this proof use this
  grant" and read the reason; (verification) `make bindings` and
  `cargo test -p croft-ffi --test rules_pins`.
- **Validation:** narrow.

**C4b — Android.**
- **Call chain:** `MainViewModel.resolveCallability` (`:54`) → `Callability.resolve` → the
  AppView lookup (kept, now producing edges) → `uniffi.croft_ffi` grant function → the screen
  via `CallabilityStatus`.
- **Wiring test:** a new journey in `workflow/CallabilityJourneyTest.kt`: "callee A is
  shown as callable; then the lookup for callee B fails → the card says it could not check
  B, and shows neither *not callable* nor A's answer", over the real ports against
  `FixtureExchange`. RED today for the reason Verified Assumption 6 records: the failure
  is an exception that is caught and logged, and the state keeps its previous value. The
  exact card text today is read in P0.3 before the journey's assertion is written.
- **Depends on:** C4a; Open Question 1.
- **Write-set:** `caps/Callability.kt` with `ui/CallScreen.kt` (the new `State` arm and the
  one `when` over `State`, `:122–124`, which stops compiling without it: one unit),
  `caps/CallabilityStatus.kt` (the failure becomes the new arm here, so the state is
  written and `MainViewModel.kt` is not edited), `workflow/CallabilityJourneyTest.kt`.
- **The journeys, by name, each over the real ports against `FixtureExchange`:**
  - A callable, then B's lookup answers a non-200 → the card says it could not check B;
  - the same with the connection dropped in place of a non-200 (the `Http` port may
    treat the two differently, so each has its own journey);
  - B could not be checked, then the AppView recovers and B is looked up again inside
    five minutes → the fixture sees a second request and the card shows B's real
    answer (a failure is never cached);
  - B is callable and is looked up again inside five minutes → the fixture sees no
    second request (a success still is cached; this pins that the fix did not turn the
    cache off);
  - a mutual and a one-way follower get the same answers the mint then gives, read
    from the fixture's `/grantCall` in the same journey.
  The fixture's failures are the ones P0.4 recorded from the real AppView, once it has
  them; until then a non-200 and a dropped connection are the two it can honestly make.
- **Logging.** The new arm carries the reason, so the existing line at
  `MainViewModel.kt:61–64` ("callability for … : <state>") records a failed check
  without that file being edited. It is logged at info where today's failure line is a
  warning (`:66`); raising it means editing `MainViewModel.kt`, a fourth file, and is
  left out on purpose. The reason text never includes the token or the secret.
- **Risks:** `Callability.State` gains an arm; every `when` over it must be exhaustive
  (one in main code today). `caps/CallabilityTest.kt` holds rows that need moving if the
  matcher they test has gone to the core; that is read at the start of this part, and
  if any row moves, the part splits in two before any code is written (the test file is
  a fourth file). The five-minute cache must not hold a "could not check" answer. No
  mutation tool is declared for Kotlin in this repo, so none is run; the cache journeys
  above are the boundary rows that stand in for it.
- **Done when:** (behavioural) with the AppView unreachable, the callee card says it could not
  check; with it reachable, the answer matches the server's; (verification)
  `cd android && ./gradlew testDebugUnitTest --tests '*CallabilityJourneyTest*'`, then
  `make gate`.
- **Validation:** moderate: tests, then C4d on hardware.

**C4c — macOS.** Waits on **Open Question 10**. P0.5 was resolved by reading (Verified
Assumption 25): the window dials whatever is typed, asks nothing first, and shows no
verdict, so there is no existing surface to move onto the shared rule. What would be read
is known: `CallController.dial(who:device:)` (`CallController.swift:54`) is where a
verdict would be asked for, through the function C4a exports, and
`shell/apple/Tests/CroftCallTests/ControllerTests.swift` is where its test would go.
Whether the window should say anything before a dial is a product decision and is not
made here. If the owner's answer is no, this part is dropped with that answer as its
reason; if yes, its fields are written then, test first, and it gets the quality gates
on the changed part before it starts.

**C4d — the copy registered, and the phones.**
- **Call chain:** not code.
- **Wiring test:** the device run: both phones on a build from `main`, one mutual pair and
  one one-way pair, the callee card read on each. The card caches its answer five minutes
  and admit does not (Verified Assumption 6), so a step that changes a follow waits out the
  cache, or relaunches the app, before the card is read; otherwise card and server can
  honestly disagree.
- **Depends on:** C4b; a `testbed--<resource>` claim and the device queue.
- **Write-set:** `CroftC/.claude/SHARED-CODE.md` (the `resolver.js` row), connect `TODO.md`
  (the retire-or-replace item), `ops/RUNBOOK-two-device-call-test.md` (the run's section).
- **Risks:** OAuth dies after about six days idle (step 0); a reinstall over the released
  APK clears identity; phones in the field on v0.5.0 still run the Kotlin check, so this
  run says nothing about them (Delivery shape, "No client release").
- **Done when:** (behavioural) on both phones the card's answer agrees with what the server
  then does at dial; (verification) the runbook section, with the journal lines.
- **Validation:** broad: real devices against production.

### C5 — the PDS-direct source, measured

A `Pds` source port reading `app.bsky.graph.follow` via `listRecords` (forage
`js/substrates/pds-graph.js` is prior art, not a dependency). **Measure** call-time
latency for real accounts (median 337 / p90 1,530 follows per E146's crawl) with and
without a cache; the default flips only on the owner's call against the numbers.

- **Call chain, Wiring test, Write-set:** wait on what is left of **P0.6**. The placement
  half is answered (each consumer keeps its own lookup and produces `Edge`s, Verified
  Assumption 26). Not answered: which consumer carries the PDS source for the
  measurement, and where that build runs. These fields are not writable until then, and
  this phase is not startable. It is two pieces of work under one id, a measurement and
  a change to a production lookup; splitting it is a restructure and is the owner's
  to approve (named in the Pass 3 entry).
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
- **Depends on:** C1a; Open Question 3 (the mute set is keyed by `PrincipalId`, a persona
  key, and question 3 recommends this module's `SubjectId` be a fresh type over a hashed
  DID, so the answer decides whether a persona-keyed set can sit in this module at all);
  the people plan's Open Question 4 (where mute lives).
- **Write-set:** `core/social-tree-core/src/connections.rs`,
  `core/social-tree-core/tests/connections_table.rs`.
- **Test first, and the rows.** Added to `connections_table.rs` and seen to fail before
  the code: a subject that was never muted is not muted; muted, then asked → muted;
  muted, unmuted, then asked → not muted; muting twice is the same as once; muting a
  does not mute b; and, the row that guards the refused drift, the `mutual` verdict for
  a pair is identical whether or not either is muted (mute is read beside the verdict,
  never folded into it).
- **Risks:** the annotation drifting toward the fold (ADR-0002's refused drift).
- **Done when:** (behavioural) the connections module holds a mute set and answers "is this
  subject muted"; (verification) `cargo test -p social-tree-core --test connections_table`.
  As with C1a this runs the module alone; the entry point is C6b's.
- **Validation:** narrow, then the mutation round on `connections.rs` again (Phases intro).

**C6b — chat reads it from there.**
- **Call chain:** `ChatSession` (ffi) → `chat_core::update` (`ToggleMute`, `SetMuted`,
  `update.rs:77` and `:84`) → the connections annotation → projection → `ffi/src/lib.rs:421,436` →
  `android/social` rendering.
  **The chain has no start today:** nothing exported through the FFI sends `ToggleMute` or
  `SetMuted` (Verified Assumption 10), so no shell can set a mute.
- **Wiring test:** two checks, because a projection reads the same flag whichever crate
  holds the set (`core/chat-core/src/project.rs:41,56`), so reading `muted == true` cannot
  tell where the set lives. (1) Structural: `chat-core`'s `Model` has no `muted` field
  (`grep -c 'muted: BTreeSet' core/chat-core/src/model.rs` prints 0; run 2026-12-21 it
  prints 1, so the check fails today as it should). (2) A test in
  `core/chat-core` that sets a mute through the connections module's API and reads it in
  chat's projection. RED before the move. The bindings test that toggles mute from Kotlin
  waits on the export named under Depends on.
- **Depends on:** C6a; an exported way to set a mute, which does not exist and which no
  plan of the family schedules. Whether this plan or the people plan adds it follows the
  people plan's Open Question 4; until it exists this part is not startable as an
  end-to-end change.
- **Write-set:** `core/chat-core/src/model.rs` with `update.rs` and `project.rs` (removing
  the field stops the other two compiling: one unit),
  `core/chat-core/tests/mute_from_connections.rs` (new; the crate has no `tests/`
  directory today, Verified Assumption 27), `CHANGELOG.md`. `ffi/src/lib.rs` is not written unless the
  projection's shape changes; if it must be, that is a fourth file and this part splits.
- **Risks:** the mute set has no stored form today (the effect is dropped at
  `ffi/src/session.rs:347`, Verified Assumption 10), so there is nothing to migrate, and
  this part does not add a store; whether mute gets one, and where, is the people plan's
  Open Question 4 and its PP-D3. If that answer lands first, this part is re-read against it.
  The people plan's diagram draws "chat-core mute set" as an input to its PP.2, which
  this part removes; that plan's text is its own to change.
- **Done when:** (behavioural) a mute set through the connections module marks that
  person's lines and member row in chat's projection, with no set left in `chat-core`; a
  mute still does not survive a restart, and this part says so in `CHANGELOG.md`'s entry
  when it lands, so that no surface claims otherwise; (verification) the two checks above,
  then `make gate`.
- **Validation:** moderate.

**C6c — calling honours it.** Not writable today: the mute set is keyed by `PrincipalId`
(a persona key) and a caller is known by DID, and nothing relates the two (Verified
Assumption 11). Waits on Open Questions 4 and 7. Question 7 is asked in two sibling plans
and answered in neither yet: the persona-identity plan's question 16 (walked in its task
IF.5, written back here by its IF.7b) and the people plan's Open Question 4. Two more
things must exist first, and neither does (Verified Assumption 10): a stored mute, since a
mute that lapses on restart would be a call block that silently stops working; and a path
from the social app, where a mute is set, to the calling app, which is a separate
application with its own store. Both are stated in Open Question 7.
Recorded at the spec alignment pass, 2026-12-22 (alignment item AL-40): when this part is
written it is a check on the callee's own device and never an admit rule. A mute "changes
no shared state" and "announces nothing", and "affects only what the muting persona
renders, on its own device" (P2:1349), so admit refuses nothing because of it, the caller
hears what any caller hears, and nothing outside the callee's device records the mute.

### C7 — Close-out

Outcome Summary; Status; deferred work filed (E120's binding, the PDS default, radius beyond
one hop); the E134 roadmap row in discovery updated (retire-by partially met after C1/C6);
the State cell of this plan's row in the parent plan's family table updated (a discovery PR);
the claim file removed; the worktree removed; Discoveries, each answering "which pass should
have caught this?".

## Open Questions

Owner-owned unless marked. Tags are proposed.

1. **The failed-lookup divergence** — **PHASE-GATED (C2a, C4b):** it fixes a row of the
   table. When the lookup cannot be made, admit refuses `Unavailable` (a 503); Android
   throws, logs, and leaves the callee card showing whatever it showed before, which can
   be a previous callee's answer (Verified Assumption 6). When the lookup answers with no
   relationship entry, both say *not mutual*. Recommended: `Unknown` everywhere, rendered
   as words — but it is the owner's.
   **Narrowed 2026-12-22 by the true-up (spec alignment, item AL-18).** Whether the client
   must show `Unknown` is answered: "a client MUST NOT present an identity, reachability or
   admission state it has not confirmed against a live signal" (true-up decision 31,
   TU:112), and a view that is not current must surface as "behind" or "unverified", since
   "Silence MUST NOT be rendered as currency" (P2:1180). So the callee card never keeps a
   previous answer when the lookup fails; it says in words that the answer is not known.
   What stays the owner's: what the `Unknown` row gives at admit (refuse, as today).
2. **`expires.at` malformed** — **RESOLVED BY EVENTS (was PHASE-GATED, C2a); confirmed
   2026-12-21.** The question was "admit denies, the reference engine admits; which is the
   contract?" connect had already answered it before this plan was drafted: the contract
   says "Divergence CLOSED (found 2026-08-20, ported back 2026-08-24)" and that the
   reference engine now fails closed on a date that does not parse, "matching the relay
   mirror" (connect `docs/contract.md:203–208`); the code does so at `web/resolver.js:325–326`
   and `:226–228`; the change is commit `6cb3632` of 2026-08-24, on connect `main`
   (`00855fa`). So the contract is: deny. Nothing is left for the owner here. What
   remains is engineering and is scheduled: admit's stale "deliberate divergence" text
   (C3f), and Android's parser, which throws on such a date (`Xrpc.kt:151`) with a result
   on the card that P0.3 records; if that result is anything but a refusal with words, it
   comes back as a new question.
3. **`SubjectId`** — **PHASE-GATED (C1a):** a fresh opaque newtype over a hashed DID, or reuse
   `PrincipalId`? The E120 binding (later plan) is what eventually relates the two; reusing
   now would pre-empt it. Recommended: a fresh newtype.
   **Recorded 2026-12-22 (spec alignment, item AL-32; the owner's decision that day: "root
   key is the identity, DID is an address").** True-up decision 13 stands: "DID = locator,
   root = standing" (TU:94). The older sentence at P2:510, which calls the DID the
   identity, is being corrected through the messaging-spec-proposals plan; its point that
   identity and locator "are separate axes" stays. For this module that settles the first
   half of the question: it uses its own `SubjectId` and never `PrincipalId`. `PrincipalId`
   is a persona's identity (in this version, its root public key, the identity-and-pairing
   plan's M3.1). A `SubjectId` over a hashed DID names an address, which is the right thing
   for a rule about follows between atproto accounts, and it is labelled as an address in
   the type's doc comment: two `SubjectId`s being equal says the same account, never the
   same person, and an account that moves or a person with two accounts is not resolved in
   this module. What relates an address to an identity is the mapping the persona-identity
   plan designs (its task IF.5; E120). The tag is unchanged; what is left open is the type's
   exact form (hashed or not), which is engineering for C1a.
4. **A muted caller (C6c)** — **PHASE-GATED (C6c):** does the call fail, ring silently, or go
   unanswered with no signal? Each says something different to Alice.
   **Narrowed 2026-12-22 by the spec (alignment item AL-40).** A mute "announces nothing"
   and "affects only what the muting persona renders, on its own device" (P2:1349). So
   "the call fails" is struck: a refusal would tell Alice. Admit refuses nothing, Alice
   hears what any caller hears, and Bob's phone stays silent. What is left is only how
   Bob's own phone records the missed call for him.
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
     lives, the set C6a and C6b would move. **That question decides mute's home and this
     plan's C6 conforms to the answer.** The people plan's PP.1a currently says the home "is
     decided with the connections plan's C6", so each file points at the other; this file's
     side of that circle ends with this sentence, and the people plan's is its own to edit.
   Two facts found by Pass 2 belong to the same question (Verified Assumption 10): a mute
   is not stored, so it lapses on restart; and a mute is set in the social app, which is a
   separate application from the calling app, so even with the two identities related the
   calling app has nothing to read. How a mute reaches the calling app (one app, a shared
   store, a record the person publishes, or calling keeping its own) is part of what the
   owner decides here; no option is chosen in this plan.
   **Narrowed 2026-12-22 by the spec (alignment item AL-40).** "A record the person
   publishes" is struck: a mute "changes no shared state" and "announces nothing"
   (P2:1349), which this plan's own C6 already says ("never folded, never sent"). The
   options left all keep the mute on the callee's device: one app, a shared local store, or
   calling keeping its own. Where it is stored is the people plan's Open Question 4.
   Recorded the same day (item AL-32, the owner: "root key is the identity, DID is an
   address"): the gap this question starts from is exactly that one. The chat mute is keyed
   by an identity (a persona's root key) and a call arrives from an address (a DID). An
   address is never read as an identity; only a mapping relates them (TU:94; the
   persona-identity plan's IF.5).
   C6c stays unwritable until both are answered.
8. **Where the grant matcher lives, against ADR-0002** — **BLOCKING (before C2a; C2a, C2b,
   C3a, C3f and C4a cite it).** Found by Pass 2. C2 puts the calling contract's matcher in
   `core/call-core/src/grant.rs`. Accepted ADR-0002, section "Where call-core sits"
   (`docs/adr/0002-core-layering.md:77–89`), says the right to call someone is "an
   authority question, answered by the foundation and the caps layer, never by a pond's
   own state", and of `call-core`: "It consumes callability; it never computes it. If a
   future reading of call-core starts computing grants, that is the violation — not the
   directory's existence." The same ADR's connections passage lists "capability grants as
   edge facts" in the foundation layer, "named here, not designed" (`:59–61`). This plan
   cited the ADR for the connections passage and did not address this section. The pull
   the other way is this plan's own rule that `social-tree-core` carries no atproto types
   while the matcher must see DIDs. The options as they stand:
   - (a) amend ADR-0002's call-core section so that a pure matcher may live in `call-core`,
     the amendment landing with C2a;
   - (b) put the matcher in a crate that is the ADR's "caps layer" and is not `call-core`
     (a new pure crate under `core/`; its name, and its place in the `core-purity` job,
     then become a discovery task);
   - (c) another placement the owner names.
   D3 (admit depends on the core) holds under any of them. No option is chosen here.
9. **What rehearses an admit change before production** — **BLOCKING (before C3c).** Found
   by Pass 2. This plan said "staging first" and asked for staging and production journal
   lines. The box has one admit; the staging listener is a second *relay* on 8444, and the
   staging mint key's private half "lives with the test rig's local croft-admit, never on
   the box" (Verified Assumption 21). So nothing on the box can run a candidate admit
   before production runs it. `DEPLOYMENT.md` rule 4 says "a deploy that never rehearsed
   on the staging listener does not go to production", which was written for the relay.
   The options as they stand:
   - (a) the rehearsal is the candidate admit run on the laptop's test rig with the
     staging key, minting for the staging relay on 8444 (mutual admitted, one-way refused,
     lookup outage refused as unavailable), and rule 4 is read as met by that;
   - (b) a staging admit unit is added on the shared host first, as its own piece of work;
   - (c) the tests and the release build are the rehearsal, and production converges under
     supervision with the rollback trigger in Delivery shape.
   Whether (a) is even runnable is P0.8, not yet known. It is the owner's host and the
   owner's rule; no option is chosen here. One fact read in Pass 3 bears on the choice
   and is not a choice: the last admit release, 0.2.1 on 2026-09-24, went to production
   with no rehearsal of admit beyond its tests and its release build, which is what (c)
   describes (Verified Assumption 23).
10. **Should the macOS calling window say anything before it dials?** — **PHASE-GATED
    (C4c).** Found by Pass 3 resolving P0.5. The plan said "the macOS shell uses the
    same" rule as Android. Android has a callee card that says callable, may not permit
    or not listed. The macOS window has two text fields and a dial button and asks
    nothing before dialling (Verified Assumption 25), so there is nothing there to move
    onto the shared rule. The options as they stand: (a) the window gains a line, like
    Android's card, that reads the shared rule before a dial; (b) the window stays as it
    is and C4c is dropped, the server still refusing whoever may not call; (c) another
    behaviour the owner names. It is product behaviour; no option is chosen here.
11. **Is the rollback authorized together with the deploy, and on these terms?** —
    **PHASE-GATED (C3c).** Found by Pass 3 judging the rollback trigger Pass 2 added by
    agent decision. Rolling admit back is itself a production converge, and it needs one
    change made by hand on the shared host first (removing a marker file, without which
    the converge reports success and changes nothing: Verified Assumption 24). A session
    cannot do either on its own word. So the trigger in Delivery shape only means
    something if the owner's go for the deploy also says "and if one of these happens,
    roll back without asking me again". What the owner is asked: whether that is so;
    whether the listed conditions are the right ones (they are an agent's proposal); and
    how long after the deploy they stay armed. The rollback has never been run, and
    whether it is tried once before it is relied on belongs with Open Question 9.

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
Decided by agent (Pass 2): C3 is split further, keeping C3a, C3b and C3c and adding C3d
(workflows), C3e (resolver), C3f (the deletion and `tests/caps.rs`), C3g (the release) and
C3h (identity blocks and the contract's pointer), because the honest write-set was eleven
files across four repositories and three workflow files nobody had named.
Decided by agent (Pass 2): the three workflows are changed to read the CISS pin by name
(C3d), and the croft lines are also placed below the `ciss` lines, because a rule that
depends on line order in a manifest is kept only until someone sorts it.
Decided by agent (Pass 2): admit's resolver is changed to report both directions (C3e), not
left as a bool from which `mint.rs` invents two edges, because D1 says every edge records
its source and a bool cannot say which way a one-way follow runs. The cheaper alternative
(two synthesised edges from the bool, `resolver.rs` untouched) is available if the owner
prefers a smaller change to the production server.
Decided by agent (Pass 2): C3a switches `mint.rs` to the core and leaves `matcher_admits`
exported for one part; C3f deletes it with `tests/caps.rs`, because the test file stops
compiling the moment the function goes and the two cannot be separate commits.
Decided by agent (Pass 2): what the shared matcher takes (raw records or parsed values) is
a discovery task (P0.7), not an owner question, because it is an engineering-internal
boundary; its outcome is reported to the owner with the P0.3 table.
Decided by agent (Pass 2): the rollback trigger for C3c is a refusal of the known mutual
pair or an unexpected 5xx from `/grantCall`, because a rollback that waits for diagnosis is
not a rollback. For the owner's override, as it concerns production.
Decided by agent (Pass 2): C2b adds a named test for the mutuals row, because the walker
as written passes a row that carries no pin at all.
Decided by agent (Pass 2): in C4b the failed lookup becomes the new `State` arm inside
`CallabilityStatus.lookup`, so that the state flow is written and `MainViewModel.kt` is not
edited, because the stale card comes from the state never being written.
Decided by agent (Pass 3): `mutual` takes the outcome of the lookup (edges, or a failure
with its reason) and not a bare list of edges, because an empty list cannot tell "asked,
none" from "could not ask", and the honesty rule of C1 depends on the difference.
Decided by agent (Pass 3): the rollback trigger is narrowed to conditions a rollback can
fix, armed only after a baseline on the old build, with one read first for a 503
`unavailable`, because the Pass 2 wording ("any 5xx … that is not the deliberate outage
case") would order a rollback during an ordinary AppView outage, which a rollback does not
cure, and would read a lapsed test sign-in as a broken build. For the owner's override
(Open Question 11), as it concerns production.
Decided by agent (Pass 3): admit's log filter and the level of its mint line are not
changed; the core's verdict is logged at debug only, because what a production server
writes about who calls whom is the owner's to widen, not a planning pass's.
Decided by agent (Pass 3): the AppView half of P0.6 is answered as "each consumer keeps
its own lookup and produces edges", because C3e and C4b were already written that way and
no one Rust port fits an async server, a blocking session and a Kotlin app.
Decided by agent (Pass 3): in C4b a failed check reaches logcat through the existing
info line, not a new warning, because the warning would be a fourth file in the part.
Decided by agent (Pass 3): C3's run order is stated in one place, under the C3 heading,
and the two other statements of it now point there, because three copies of an order
that differs from letter order is three chances to disagree.

## Adjacent, explicitly OUT of scope

E120's binding fact and contract v3 (the next consumers); radius beyond one hop (E146:
a background walk with an "as of" stamp, not a slider stop; when it is taken up, a second
hop grants nothing by itself, because signals between people "MUST NOT be treated as
automatically transitive or as an automatic grant", P1:172-173); forage's ring (TS; Track A
question 1); R5–R8 of the one-stream plan; publishing `ing.croft.*` lexicons (#22).

## Documentation Impact

Each update sits in the phase that makes its reference stale.

- `core/social-tree-core/src/connections.rs`, `core/call-core/src/grant.rs` (new files) —
  searched `mod connections`, `mod grant`, `SubjectId`, `connections.rs`, `grant.rs` across
  croft `core`, `ports`, `ffi/src`, `docs`: 0 code hits; ADR-0002 names the aspect, not a path.
- croft `docs/adr/0002-core-layering.md` — connections has an occupant: **C1b**. Its
  section "Where call-core sits" (`:77–89`) is edited only if the owner's answer to Open
  Question 8 is an amendment, and then in **C2a**.
- croft `docs/ENFORCEMENT-SCENARIOS.md` — new client-half rows with `RUST:` pins: **C2b**.
- croft-stack `docs/ENFORCEMENT-SCENARIOS.md:45` — the row stays; its `PIN:` keeps naming
  `tests/mint.rs`: **C3a** and **C3f** confirm unchanged.
- croft-stack `.github/workflows/gate.yml`, `release-admit.yml`, `release-relay.yml` — the
  CISS pin read by name: **C3d** (search term `head -1`: one hit in each, 2026-12-21).
- croft-stack `src/caps.rs` header and `:340–341` — the stale "deliberate divergence" text:
  **C3f**.
- `CroftC/.claude/ARCHITECTURE.md` (the croft card, the croft-stack card and the edges
  diagram) — the new build-time edge: **C3b**.
- `CroftC/.claude/SHARED-CODE.md` — the croft pin row and bump rule: **C3b**; the
  `resolver.js` copy row: **C4d** (`grep resolver.js`: 0 hits today, so the row is new).
- `CroftC/.claude/VERSIONING.md` § Cross-repo pins — a row for the croft pin: **C3b**.
- croft `CLAUDE.md` § Identity and croft-stack `CLAUDE.md` § Identity — the edge, as the
  cards state it: **C3h**.
- connect `docs/contract.md:197–198,205–206` — names admit's `src/caps.rs` as "the relay
  mirror"; re-pointed once the matcher has left that file: **C3h**.
- croft-stack `relay/source/Cargo.toml` version and `CHANGELOG.md` release section —
  **C3g**; deploy pins (`ansible/group_vars/all.yml:50–52`) and `sessions/` — **C3c**;
  `CroftC/.claude/DEPLOYED.md` regenerates.
- `CroftC/.claude/TESTBED.md` — the mutual pair, the one-way follower and the mutuals
  grant, registered as locations (`grep -i mutual`: one hit today, `:30`, naming only the
  caller identity): **C3c**.
- croft-stack's own deploy docs do not say that reverting a tenant's pins is skipped by
  the unpack marker (`docs/RUNBOOK.md:458–467` describes the upgrade direction only).
  No task of this plan edits them: the finding is croft-stack's, is carried in this
  plan's Rollback paragraph and Verified Assumption 24, and is reported to the main
  session to file in croft-stack `TODO.md`.
- croft `CHANGELOG.md` `[Unreleased]` — **C1b, C2b, C4b, C6b**.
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

### Pass 2: Independent review — 2026-12-21
Reviewers: general-purpose, model fable passed explicitly, one per lens. Raw totals: A
[1/7/4], B [1/8/5], C [0/9/14]. Reports: `worktrees/drystone-apply/grounding/pass2/connections-A.md`,
`-B.md`, `-C.md`. The vetting was done by a fresh agent under the main session's brief,
editing this file only; the main session spot-checks the result before committing. Every
claim below was re-opened in the files by the vetting agent; a reviewer's finding was not
taken as evidence. Bases at vetting: croft `origin/main` `a5a154f` (worktree HEAD `5f4a25a`),
croft-stack `origin/main` `96027e3`, connect `00855fa`, discovery `origin/main` `1c3be6b`;
croft 39 and discovery 89 OPEN (`gh pr view`). The plan stays PARKED.
**Found (merged):**
- BLOCKER (A1): C3c's "staging first" and its staging journal evidence do not exist for
  admit. Re-checked: one `croft-admit` unit (`all.yml:46`); staging is a relay on 8444 whose
  mint key lives with the test rig's local admit (`all.yml:160–165`); a mint logs at
  debug level (`mint.rs:335`), a refusal at warn level in admit's journal (`mint.rs:484`); the
  2026-09-24 session line `:110–111`. Whether the local rig can run a candidate was not
  probed by the reviewer or by the vetting agent: P0.8, and Open Question 9 (BLOCKING).
- BLOCKER (B1): C2 places the grant matcher in `call-core`, which ADR-0002 `:77–89` names
  as the violation. Re-checked by reading the section; quoted in Verified Assumption 17 and
  Open Question 8 (BLOCKING). Not decided here.
- Open Question 2 was stale (B2, C3): connect closed the malformed-date divergence on
  2026-08-24. Re-checked in connect: `docs/contract.md:203–208`, `web/resolver.js:325–326`
  and `:226–228`, commit `6cb3632` an ancestor of HEAD `00855fa`. Android's `Instant.parse`
  at `Xrpc.kt:151` confirmed; what the card shows was not probed: P0.3.
- The Android failed-lookup fact was conflated (A4, C4). Re-checked: `Callability.kt:86–95`
  returns `false` only for an absent entry; a failed request throws and is caught at
  `MainViewModel.kt:65–67`; `CallabilityStatus.lookup` writes the state only on success.
  admit also answers `Ok(false)` for an absent entry (`resolver.rs:180–186`).
- C3a's write-set and wiring test did not hold (A5, C5). Re-checked: `tests/caps.rs:17–18`
  imports `matcher_admits` (12 lines name it, 11 calls); the pinned row is green today;
  `resolver.mutuals` returns a bool, pinned at `tests/resolution.rs:199–215`.
- Three workflows take the first `rev` in admit's manifest as the CISS pin (B3). Re-checked:
  `gate.yml:76`, `release-admit.yml:80`, `release-relay.yml:74`.
- No task cut the admit release, and the rollback had no trigger or mechanics (A2, B4).
  Re-checked: `release-admit.yml` tag and version check, the musl build, `all.yml:41–52`,
  `DEPLOYED.md:15,31`, `VERSIONING.md:60–71`.
- "A changed row stops the phase" contradicted C2's allowance for an owner-changed row (A3).
  A reading of the plan's own text; no file to check.
- The parser's home and `call-core`'s real dependency list were unstated (A6, C6).
  Re-checked: `caps.rs:20–23`, exports at `:223,:272,:290,:306`, `Cargo.toml:14,28,34`,
  `camp.rs:43`.
- C3b named one card where the edge changes two cards and two identity blocks (B5), and
  connect's contract names the file C3 guts (B6). Re-checked: `ARCHITECTURE.md:70–82,204–212`,
  croft `CLAUDE.md` § Identity, `contract.md:197–198,205–206`.
- Mute cannot be set through the FFI (C1), C6b's wiring test could not fail for its stated
  reason (C2, A8), the calling app cannot see the social app's set and a mute lapses on
  restart (A8), C6a silently depended on Open Question 3 (B7), and the two plans each said
  the other decides mute's home (B8). Re-checked: the `grep` over `ffi/src` (0 hits, five
  intents), `project.rs:41,56`, `session.rs:347`, people plan `:71` and `:188–190`.
- No client release, and the five-minute cache against an uncached server (A7).
  Re-checked: `CallabilityStatus.kt:45`, `resolver.rs:163–167`.
- croft-stack's gate was misquoted and the base was stale (B9, C7). Re-checked:
  `gate.yml:87,94,114,118`; `git diff --stat e53538e 96027e3` over the cited files.
- C2b's RED was narrower than stated (C8); C4a named the wrong test file (C9). Re-checked:
  `enforcement_matrix.rs:62–103`; `ffi/tests/rules_pins.rs:10` against `call_pins.rs`.
- `worktrees/croft-deps` is a `Cargo.lock` neighbour (B14). Re-checked: the worktree exists.
**Dropped:**
- None refuted. Three narrowed. A1's proposed fix (name the local rig as the rehearsal)
  is not applied as fact: the rig was not probed, and what satisfies rule 4 is the
  owner's (Open Question 9). C3's proposed restatement of question 2 as still open
  ("JS and admit deny; Kotlin throws") is not kept as an owner question: the contract's
  answer is settled, and the Kotlin behaviour is a P0.3 row. C9's line `workspace-audit.sh:1331`
  is the call into `shared-code.sh`, not the check itself; cited as such.
- Not applied to history: B9 and C9 note that the first gap-analysis entry lists a claim
  file, `arecipe--landing-on-main.md`, that is gone. That entry stays as written;
  Verified Assumption 22 carries today's state.
**Changed:**
- Status; the Problem Statement's drift paragraph; the Reasoning line on mute; two notes
  under Approach (the matcher's crate is open; what the matcher takes is P0.7).
- Verified Assumptions 3, 6, 7 and 10 corrected and extended; 17 to 22 added; the bases
  line; the not-observed list.
- Delivery shape (PRs, merge order, gates, manual steps, no client release, device runs,
  rollback with a trigger); Concurrency Map (the C3 order, connect, `croft-deps`).
- Phase 0: P0.1 gains the musl build, P0.2 the pin-order fixture, P0.3 four rows and the
  card's behaviour after a throw; P0.7 and P0.8 added.
- C2: both parts cite Open Question 8; C2a's dependencies and risks; C2b's named test.
- C3: rewritten. C3a, C3b and C3c keep their ids with corrected fields; C3d, C3e, C3f, C3g
  and C3h are new, each with the full fields. The "unchanged rows" rule gains its one
  explicit exception.
- C4a's test file; C4b's RED, write-set and risks; C4d's cache step and risks.
- C6a's dependencies; C6b's call chain, wiring test, dependencies, write-set and Done-when;
  C6c's two further prerequisites.
- Open Question 1 restated; 2 marked resolved by events; 7 extended; 8 and 9 added, both
  BLOCKING. Nine `Decided by agent (Pass 2)` lines. Documentation Impact extended.
**Confirmed:**
- Verified Assumptions 1, 2, 4, 5, 8, 9, 11 to 16 as cited (lens C), and the line numbers
  of 3, 6 and 10; the matrix row and its pin; the E146 figures.
- The people plan and the persona-identity plan agree with this file's account of them;
  session-state is ACCEPTED with `account-core`; no open pull request in croft, croft-stack
  or connect touches this plan's files (lens B).
- C1 and C2 are additive and revert cleanly; the outage row at croft-stack
  `ENFORCEMENT-SCENARIOS.md:57` already pins a 503 (lens A).
- D1 to D3 and the owner's answers of 2026-12-21 are untouched. Every earlier task id is
  kept. The October Review Log entries are as written.

### Pass 3: Quality Gates — 2026-12-21
Run by a fresh agent (general-purpose, model fable) that did not write the plan; edits re-checked and committed by the main session.
Deliverable: one rule for "may this person call me", held in the shared core and used by
production admit and the Android app, with mute moved beside it; done is observed as a
mutual minted a call token and a one-way follower refused by the deployed admit, and both
phones' callee cards agreeing with what the server then does. Spot-check: croft
`origin/main` `a5a154f` (worktree HEAD `7ed24b1`, plans only), croft-stack `origin/main`
`96027e3`, connect `00855fa`, discovery `origin/main` `1c3be6b`, all unmoved since Pass 2
(`git diff --stat` empty for croft and croft-stack); croft 39 and discovery 89 OPEN.
Re-opened: `caps.rs`, `mint.rs`, `resolver.rs`, `main.rs`, the three workflows, `all.yml`,
the tenants role and its handler, the 2026-09-24 session in full, `Callability.kt`,
`CallabilityStatus.kt`, `MainViewModel.kt`, `CallScreen.kt`, `FixtureExchange.kt`,
`enforcement_matrix.rs`, `ffi/src/rules.rs`, ADR-0002 `:77–89`, the macOS shell's two
sources, `ports/call-session`, `TESTBED.md`, `DEPLOYMENT.md` rule 4. Every line Pass 2
cited that was re-opened says what the plan says.
**TDD ordering:**
- The Phases intro now says what RED means here (written, run, seen to fail for the
  stated reason, output quoted) and resolves both toolchains explicitly.
- C1a, C2a, C3e, C4a, C4b and C6a each gained a "test first" field naming the rows.
  C1a and C2a had "rows from P0.3's table" and no named behaviour; C3e had three cases
  and now has eight; C4b had one journey and now has five; C6a had none.
- Boundary rows named where the code branches on a threshold: expiry one second either
  side of now and exactly now (admit compares `now <= at`), `maxUses` at `n - 1` and
  `n`, burn at 0 and 1, a DID differing by case or one character, the cache holding a
  success and not a failure.
- Verification commands: C1a, C2a and C6a run a module with no production entry point;
  each now says so and names the part whose command does run through one (C3a's
  `/grantCall` suite). This is the gap Pass 1 named, restated where the command is.
**Tests that can fail:**
- C3b's check would have passed on the wrong line: the audit already prints `discovery:
  pins croft@9f7d0c6`, so "check 47c naming croft" is green today. It now requires the
  line beginning `croft-stack: pins croft@`.
- C3f's and C3a's `grep -rc … is 0` could not be read as one number (`-rc` prints a
  count per file); replaced with `grep -rn … prints nothing`.
- C3c's first observation named a relay line "as on 2026-09-24". That line was for a
  camping pass from `/campToken`, which never reaches the matcher. Replaced: the
  observation is the calling phone's record of `/grantCall` answering 200, the exact
  line fixed by P0.8 (c). No call token has been watched through a deploy.
- "The known mutual test pair" is not a registered thing: `TESTBED.md` names a caller
  identity for mutuals and no pair, no one-way follower, no account with a mutuals
  grant. Now P0.8 (b), and a write-set line for `TESTBED.md` in C3c.
- C1a: a bare edge list cannot express "could not ask"; the input shape is fixed by a
  row (agent decision).
- Expected values are stated to come from P0.3's hand-read table and admit's existing
  tests, never from running the port. Fakes: C3e's and C4b's fixtures take their failure
  shapes from P0.4's raw responses once those exist.
- Mutation rounds: C1a and C2a had one; added to C3e (the `mutuals` function) and C6a.
  None for Kotlin (no tool declared in the repo); C4b's cache journeys stand in.
  `cargo-mutants 27.1.0` is installed under the pinned toolchain.
- Read-only validation commands dry-run now, all against today's tree, all failing for
  the right reason: `grep -n 'connections.rs' docs/adr/0002-core-layering.md` (no line,
  exit 1); `grep -c 'muted: BTreeSet' core/chat-core/src/model.rs` (1); `grep -c
  'matcher_admits'` over admit's `src/mint.rs` at `origin/main` (3 lines) and
  `call_core::grant` (0); `grep -n 'caps.rs' connect/docs/contract.md` (`:198`, `:206`);
  `grep -ci mutual docs/ENFORCEMENT-SCENARIOS.md` (0); `bash
  .claude/bin/workspace-audit.sh` (exit 0, about two minutes, 48 findings, none new from
  this plan, check 47c lines as above); `gh release view croft-admit-v0.2.1 --repo
  CroftCommunity/croft-stack` (tarball and `.sha256` listed). Not run, by the pass's
  limits: every `cargo test`, `cargo check`, `make gate`, `make bindings`, gradle, and
  anything on the box.
**Observability:**
- C3a: the "mint refused" warning keeps its words and reasons; one debug line added for
  the core's verdict and the edges' source; no DID above debug; the log filter is not
  changed (agent decision, with its reason).
- C4b: the new state carries the reason, so the existing logcat line records a failed
  check; the level difference is stated.
- C3c: what is read back on the box after the converge is listed item by item, from
  what the 2026-09-24 session read.
**Debugging readiness:**
- Five checkpoints added to the Phases intro, each naming the command and the part a
  failure belongs to.
- C3g refuses to tag from a tree that still has a local matcher (C3a's interim state),
  with the two greps quoted in the Execution Log.
- C3c takes a baseline on the old build first, so a later refusal can be told from a
  lapsed sign-in or a wrong fixture.
**Validation calibration:**
- C3c rewritten to the external-write tier in six steps: rehearsal (Open Question 9),
  baseline, dry run (`--check --diff`, with what it cannot show), the supervised
  converge (one unit, so the small run and the full run are the same), read-back of
  every write, observed. Done only at observed.
- C3g given the same tier for the tag: dry run, one supervised push, read-back by
  checksum; a bad release is superseded, never re-tagged.
- **The rollback as written did not roll back.** Read from the role, not observed: the
  extract is skipped while `/opt/croft-admit/current/.installed-0.2.1` exists, and old
  markers are never removed, so reverting the pins and converging reports `ok` with the
  new binary still running (Verified Assumption 24). The Rollback paragraph now has the
  marker step and a read-back by checksum, and says the procedure is unproven.
- **The Pass 2 rollback trigger, judged.** Kept as an agent decision and narrowed. As
  written it fired on "any 5xx … not the deliberate outage case"; no outage is provoked
  in production, so that exception was empty, and an ordinary AppView outage (a 503 the
  matrix requires) would have ordered a rollback that cures nothing. It also had no
  baseline, so a lapsed test sign-in read as a broken build. Now: armed after a baseline;
  four conditions fire without diagnosis; a 503 `unavailable` takes one read of the
  AppView first. Whether a session may roll back at all without asking again is the
  owner's: Open Question 11.
- C3d: hand-running the `grep` does not count; both fixtures go through a pushed pull
  request with run ids.
**Concurrency honesty:**
- Map confirmed; sequential plan. C3's run order was stated three times (Delivery shape,
  Concurrency Map, the C3 heading), consistently; it is now stated once, under the C3
  heading, with its reasons, and the other two point there. The parts are also written
  in that order in the file. No parallel set is proposed: C1b could run beside C2a
  (disjoint files), and it is not worth a parallel block.
**Discovery (if Phase 0 exists):**
- All eight tasks have a probe, success criteria and a disposition. Dispositions after
  this pass: P0.5 resolved now by reading (Verified Assumption 25; it turns C4c into
  Open Question 10). P0.8 half resolved by reading (Verified Assumption 23); what is
  left needs a run and two live reads and gained parts (a) to (c). P0.6 half resolved
  (Verified Assumption 26); what is left is which consumer measures the PDS source.
  P0.1 (a build), P0.2 (a draft pull request) and P0.4 (live requests) cannot be done
  in a planning pass. P0.3 and P0.7 are reading tasks and were left unrun on purpose:
  P0.3's output is a fixture committed with C1a and its divergences go to the owner one
  at a time, and a table read today would age while the plan is parked; P0.7 takes
  P0.3's malformed-record row as its input and needs `cargo tree`.
**Coherence:**
- The plan still solves the problem at its top. Scope has not crept; C5 and C6c remain
  the parts furthest from buildable and both say so.
- Hedges: "the exact converge command is read … when C3c is planned in detail" was run
  now (`ansible-playbook site.yml`, Verified Assumption 23). "`CallabilityTest.kt` may
  need rows moved" became a read at the start of C4b with a stated split. C4c's "dropped
  … or becomes an owner question" became Open Question 10. No "consider", "TBD" or
  "may need" is left (`grep -i`: 0 lines).
- Superseded text replaced in place: Status, the two extra statements of C3's order,
  the Rollback paragraph, C3c, C4c, C5's waiting line, P0.5, P0.6 and P0.8.
- Owner questions: 8 and 9 BLOCKING; 1, 3, 4, 5, 7, 10 and 11 PHASE-GATED. None was
  walked in this pass (a fresh agent does not ask the owner). Questions 10 and 11 are
  new. Six `Decided by agent (Pass 3)` lines, one of them (the trigger) on production.
- The October entries and the three earlier 2026-12-21 entries are as written.
**Documentation impact:**
- Every file in the section has a part that edits it, in the part that makes it stale;
  there is no closing docs phase. Added: `TESTBED.md` under C3c. Noted and not
  scheduled: croft-stack's deploy docs do not describe the marker step of a rollback;
  that is croft-stack's finding to file, reported to the main session.
**Needs a restructure, not done here:**
- C5 is two pieces of work under one id (a measurement; a change to a production
  lookup that would need its own release and deploy). It needs splitting before it can
  have a call chain, and that is the owner's to approve.
- C3c now needs a phone and a testbed claim as well as the box. If the owner prefers a
  deploy that does not wait on a device run, the observation has to be redesigned.
**Confirmed ready:** no. The plan is PARKED and stays PARKED. What would have to be true
to revive it: (1) the owner un-parks it, and the parent plan is ACCEPTED (the owner's
*"12"*); (2) BLOCKING Open Question 8 is answered (where the matcher lives, against
ADR-0002), before C2a; (3) BLOCKING Open Question 9 is answered (what rehearses an admit
change), before C3c; (4) Phase 0 has run, since P0.1 to P0.4, P0.7 and the rest of P0.6
and P0.8 are unrun and C1a's rows are P0.3's table; (5) Verified Assumptions are re-read
against that day's `origin/main` in croft, croft-stack and connect, because every line
number here is from 2026-12-21. PHASE-GATED, with the task each gates: Open Question 1
(C2a, C4b); 3 (C1a, C6a); 5 (C2a); 4 and 7 (C6c); 10 (C4c); 11 (C3c). C5 is not startable
until what is left of P0.6 is answered and its split is approved; C6b is not startable
end to end until something can set a mute.

### Spec alignment pass — 2026-12-22

The plan is PARKED and stays PARKED; its Status line and every question's tag are unchanged.
The items below from `ALIGNMENT-ITEMS.md` (the worktree root) are recorded against it, each
as a dated note at the place it bears on, so that whoever revives the plan meets them. Every
spec line cited was opened and the quoted words found there.

- AL-1: C2a. The call grant and the minted relay pass are reachability leases; the grant's
  date is the issuer's assertion, read by the helper acting for her; neither is ever
  evidence of standing in a Group. Recorded under the `expires.at` rows.
- AL-4: C2a. The grant's date and the pass's `expiresIn` are declared clock uses, each
  with its own profile row, handed to the messaging-spec-proposals plan's M0.4. The
  Done-when clause C2a gains on revival is written there.
- AL-18: Open Question 1. That the client must show `Unknown` in words is answered
  (TU:112, P2:1180); what the row gives at admit stays the owner's.
- AL-32 (decided by the owner 2026-12-22: "root key is the identity, DID is an address";
  true-up decision 13, TU:94, stands, and P2:510's wording is being corrected through the
  messaging-spec-proposals plan): Open Question 3 says this module uses its own
  `SubjectId`, never `PrincipalId`, and that a `SubjectId` over a DID names an address and
  not a person; Open Question 7 names its gap as identity against address.
- AL-40: Open Questions 4 and 7 and C6c. "The call fails" and "a record the person
  publishes" are struck; C6c is a check on the callee's device, never an admit rule.
- AL-46: the Problem Statement's table. Admit is "the admit helper, running the callee's
  own grant", not "the authority".
- Minor 22: the out-of-scope line on radius cites P1:172-173 (not automatically
  transitive).
- Minor 23: recorded, no text changed. The table row says this plan calls a mute that
  lapses on restart "a standing rule" at `:240-247`. Re-read 2026-12-22: Verified
  Assumption 10 there says the set "is not stored today" and "a mute does not survive a
  restart", and the words "standing rule" are nowhere in this file (`grep -n -i standing`
  gives five lines, none about mute). The point behind the row holds and is kept here for
  the revival: until C6a and C6b store it, this mute is not a standing preference in the
  sense of P2:1357, and no text should call it one.

The owner's other decisions of 2026-12-22 (AL-5, seal late and never again; AL-42 and AL-43,
personal inboxes only and the outer seal first; AL-44, the relay as fallback carriage for
chat behind a stub admission) name no task of this plan and change no line of it. One note
for the revival, from AL-44: the chat stub is a separate open listener and never a lowering
of admission on the calling relay, so C3's admit work is untouched by it.

## Execution Log

(empty; nothing has started)

## Next pass

Paste: `/phase-plan execute /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-10-07-plan-connections-core.md`

**Do not paste it yet.** The plan is PARKED and Pass 3 did not confirm it ready. The
paste is here so that it is in one place when the plan is revived.

- **Plan:** croft `plans/2026-10-07-plan-connections-core.md`. Status PARKED; Pass 1, its
  gap-analysis step, the walk answers, Pass 2 and Pass 3 are on it.
- **Base:** croft `origin/main` `a5a154f`, discovery `origin/main` `1c3be6b`, croft-stack
  `origin/main` `96027e3`, connect `00855fa` (re-check: `git -C <repo> rev-parse
  origin/main`). Pull requests croft 39 and discovery 89 are open and carry the family's
  plans. If any base has moved when the plan is revived, the Verified Assumptions are
  re-read first.
- **Branch / worktree:** the plan text lives on `claude/drystone-apply`,
  `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft`. The build takes its
  own feature directory under `worktrees/`, with a croft member first and a croft-stack
  member from C3d on, and a `FEATURE.md`.
- **Pass file:** `skills/phase-plan/execute.md`.
- **Commit OK:** none standing; the main session commits plan edits.
- **Locked decisions:** D1 (both sources, AppView default), D2 (mutuals rule, then mute), D3
  (admit depends on the core); owner 2026-12-21: building waits on the parent's ACCEPTED
  (*"12"*); the people plan is the home of the graph and this plan stays PARKED as the
  calling-side rule (*"I think 5 and that includes 4 potentially?"*).
- **What must be answered before the first task starts:** the owner's un-park; the
  parent plan's ACCEPTED; Open Question 8 (BLOCKING, where the matcher lives) before
  C2a. Open Question 9 (BLOCKING, the rehearsal) must be answered before C3c and is best
  walked at the same time, since P0.8 feeds it. The fourteen `Decided by agent` lines of
  Pass 2 (eight) and Pass 3 (six) are for the owner's override; the one about the rollback trigger
  concerns production.
- **Order of the first tasks:** Phase 0 first, and inside it P0.3 and P0.4 (C1a's rows),
  then P0.7 (it takes a row of P0.3), P0.1 and P0.2 (needed by C3, and P0.2's draft pull
  request is C3d's failing fixture), P0.8 (a) to (c), and what is left of P0.6. P0.5 is
  done. Then the owner reads the P0.3 table, and each divergence is walked one at a
  time. Then C1a → C1b → C2a → C2b, the first checkpoint, and C3 in the order stated
  under its heading.
- **PHASE-GATED questions, with the task each gates:** 1 (C2a, C4b); 3 (C1a, C6a); 5
  (C2a); 4 and 7 (C6c; 7 is answered in the persona-identity plan and the people plan,
  not here); 10 (C4c); 11 (C3c).
- **Not startable as written:** C4c (Open Question 10); C5 (what is left of P0.6, and a
  split the owner approves); C6b end to end (nothing can set a mute); C6c (four unmet
  prerequisites).
- **Next deliverable:** Phase 0's recorded answers in Verified Assumptions. **Done
  when:** every remaining P0 task has its answer and evidence there, and every
  divergence in the P0.3 table is either answered by the owner or listed as an Open
  Question.
