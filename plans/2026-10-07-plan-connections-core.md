# Plan — the connections module: one "are we mutuals" rule, then mute (E134 slice 1)

**Status:** DRAFT, PARKED 2026-10-27 (owner) — landed as the plan of record so it is not an
open PR; the owner's attention is on the Drystone protocol docs first. Pass 1 (croftc-06).
The three framing decisions are the owner's, made 2026-10-07 (see *Decisions*); nothing
below them is reviewed. **Before Phase 0:** an owner review pass and answers to the seven
*Open Questions* still open (1, 3, 4, 5, 7, 8 and 9; question 2 was closed by events and
question 6 was answered 2026-12-21). Questions 8 and 9 are BLOCKING. **No code before review.**
**Pass 1 and its gap-analysis step done 2026-12-21** (the skill's structure added and every
fact re-checked against today's code; see the Review Log), **and the walk answers applied the
same day**. **Pass 2 done 2026-12-21; next Pass 3.** Still PARKED: neither the re-check, the
answers nor the independent review restarts anything.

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
`00855fa`. Items 17 to 22 were added by Pass 2.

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

**Not observed live, carried as risks:** what `getRelationships` returns for blocked,
deactivated and not-found actors (P0.4); a croft-stack CI fetch of a croft git dependency
(P0.2); either core under 1.94.1 or built for `x86_64-unknown-linux-musl` (P0.1); what the
Android card shows on a malformed `expires.at` (P0.3); whether the test rig's local admit
can run a candidate build against the staging relay (P0.8).

## Delivery shape

- **PRs.** Four repositories, so not one PR. croft: one PR per part (C1a, C1b, C2a, C2b,
  C4a–C4d, C5, C6a–C6c, and croft's file of C3h), each a merge commit with a `land:` subject,
  opened without asking, merged on the owner's word. croft-stack: one PR each for C3d, C3e,
  C3a, C3f and C3g, plus its file of C3h. The workspace layer (`CroftC/.claude/`) takes one
  PR for C3b and one for C4d; connect takes one for its file of C3h and one for C4d.
- **Merge order.** C1a → C1b → C2a → C2b on croft `main` first. Then in croft-stack: C3d
  (the workflows stop reading the first `rev`) → C3e (the resolver reports both directions)
  → C3a (pins the croft rev that contains C2b, and `mint.rs` calls the core) → C3f (the
  local matcher is deleted) → C3b and C3h (the records) → C3g (the release is cut) → C3c
  (the deploy). Only then C4 (server first: a matcher change reaches admit before any
  client relies on it).
- **Gates.** croft: `make gate` with the pinned toolchain resolved explicitly
  (`PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"`), and CI's `gate`,
  `core-purity`, `ports-and-ffi`, `shell-apple`, `security / deps`, `security / secrets`.
  croft-stack: its `gate.yml`, which for the relay workspace runs `cargo test` and `cargo
  clippy --all-targets` from `relay/source` under 1.94.1, both without `--locked`
  (`gate.yml:87,94`), after building the pinned CISS binary; the release workflow is the one
  that runs `cargo test --locked` (Verified Assumption 18). The local commands in C3 use
  `--locked`, which is stricter than the gate.
- **Manual steps.** C3g pushes a `croft-admit-v*` tag, which starts the release build. C3c
  is a deploy: Ansible out of croft-stack, production only on the owner's authorization
  (`DEPLOYMENT.md` rule 4), with a claim file `croft-stack--admit-pin`, and the new tarball
  placed on the box by hand first (the releases are private). What rehearses an admit
  change before production is Open Question 9: the box has no staging admit.
- **No client release.** This plan cuts no app release. Phones in the field on v0.5.0 keep
  the Kotlin check after C4 lands; only a build from `main` carries the shared rule, and
  the release that carries it is the owner's cut, outside this plan.
- **Device runs.** C4d needs a `testbed--<resource>` claim, the device queue
  (`bash .claude/bin/device-queue.sh --have samsung`), and re-sign-in as step 0. It installs
  a build from `main`; installing over the released APK clears app data and the phone's
  identity with it (`TESTBED.md` § Devices).
- **Calendar.** None. The plan is PARKED; it restarts only on the owner's word, and not
  before the parent plan is ACCEPTED (the header's "What this plan waits on").
- **Rollback.** C1–C2 are additive and revert by reverting the merge. C3 rolls back by
  restoring the three previous pin values (`binary_version`, `binary_url`, `binary_sha256`
  for 0.2.1, `all.yml:50–52`) and converging; that needs the 0.2.1 tarball still on the box,
  which C3c confirms before it deploys. **Trigger:** after the production converge, a
  refusal of the known mutual test pair, or any 5xx from `/grantCall` that is not the
  deliberate outage case, orders the rollback without further diagnosis. The exact converge
  command is read from croft-stack's deploy docs when C3c is planned in detail, not assumed
  here. C4 reverts by reverting the merge; no release is cut by this plan.

## Concurrency Map

All phases sequential: each phase consumes what the one before it added (C2 reads C1's
`Verdict`, C3 pins the rev C2 produced, C4 exposes what C3 has already put in production, C6
extends C1's module), and C3–C4 cross a deploy boundary that must not be raced. Inside C3 the
parts run in the order C3d, C3e, C3a, C3f, C3b, C3h, C3g, C3c (the letters record when a part
was written, not when it runs).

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

Every phase is RED first. Verification commands for croft assume
`cd /…/croft` and the pinned toolchain on `PATH`; for admit, `cd croft-stack/relay/source`.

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
  Assumptions 20 and 21.)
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
- **Risks:** `call-core` gains its first dependency (today it has none) and must stay
  wasm32-clean; if P0.7 moves parsing and hashing in, it also gains `serde`, `sha2` and
  `time`, each of which must be wasm32-clean; a port that "improves" a fail-closed choice.
- **Done when:** (behavioural) one Rust function answers "may this proof use this grant" for
  every row of the P0.3 table, with the same answers admit gives today; (verification)
  `cargo test -p call-core --test grant_rows` and
  `cargo check -p call-core --target wasm32-unknown-unknown`.
- **Validation:** narrow, plus a `cargo mutants` round.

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
  named test is added.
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

The parts run in this order: C3d, C3e, C3a, C3f, C3b, C3h, C3g, C3c. Paths without a repo
are under croft-stack `relay/source/crates/croft-relay-admit/`.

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
- **Validation:** moderate: a CI gate proved through a pushed pull request, both fixtures.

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
- **Risks:** the answer for an absent relationship entry must stay "neither", not an error
  (Verified Assumption 3), unless P0.3's rows say otherwise.
- **Done when:** (behavioural) admit knows which way a one-way follow runs, and still mints
  for a mutual and refuses a one-way follower; (verification) from `relay/source`,
  `cargo test --locked -p croft-relay-admit --test resolution --test mint`.
- **Validation:** narrow.

**C3a — the pin and the call.**
- **Call chain:** HTTP `/grantCall` → `mint.rs` `qualify` → two `Edge`s built from C3e's
  answer (source `AppView`; `observed_at` from the clock value `grant_call` reads at
  `mint.rs:261`, passed down to `qualify` if it is not already in scope there) →
  `call_core::grant::admits` → `social_tree_core::connections::mutual`.
- **Wiring test:** two checks together, because the pinned row alone cannot tell a local
  matcher from the shared one (it is green today). (1) The pinned row
  `tests/mint.rs::a_mutual_mints_and_a_one_way_follower_does_not`, unchanged and green.
  (2) A structural check, RED before this part: `grep -c 'matcher_admits' src/mint.rs` is 0
  and `grep -c 'call_core::grant' src/mint.rs` is at least 1. The proof is complete at
  C3f, where no local matcher is left for the row to pass through.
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
- **Validation:** moderate: tests, then the rehearsal Open Question 9 settles.

**C3f — the local matcher is deleted.**
- **Call chain:** none added. `caps.rs` loses `matcher_admits` and whatever else P0.7 moved
  to the core; it keeps what admit alone uses (at least `parse_endpoints`, imported by
  `src/camp.rs:43`, and `resolve_scope`).
- **Wiring test:** the pinned row again, green with no `matcher_admits` anywhere under
  `src/` (`grep -rc` is 0): the build no longer contains a local matcher, so the row can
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
  from `relay/source`, `cargo test --locked`, and `grep -rc 'fn matcher_admits' src` is 0.
- **Validation:** narrow.

**C3b — the declared edge and the bump rule.**
- **Call chain:** not code.
- **Wiring test:** `bash .claude/bin/workspace-audit.sh`: check 47c
  (`.claude/bin/shared-code.sh:121`) must list the new pin.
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
  .claude/bin/workspace-audit.sh` shows check 47c naming croft.
- **Validation:** narrow.

**C3h — the identity blocks and the contract's pointer.**
- **Call chain:** not code.
- **Wiring test:** not code; the check that the text is connected is a `grep` of each
  identity block for the other repository's name on its Provides or Consumes line, and
  `grep -n 'caps.rs' connect/docs/contract.md` no longer naming a file that holds no
  matcher.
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
- **Validation:** external write: a tag and a release. States: built → merged → released.

**C3c — the deploy.**
- **Call chain:** the released tarball placed on the box by hand → the three pin values in
  croft-stack `ansible/group_vars/all.yml:50–52` → converge → the `croft-admit` unit.
- **Wiring test:** not a unit test. Three observations in production, each read from the
  unit that can show it (Verified Assumption 21): (1) the known mutual test pair: the
  relay's journal line `admitted … sponsorship=` for a call token that admit minted after
  the converge (admit logs nothing for a mint at its filter, so the relay's verdict plus
  the token's lifetime is the evidence, as on 2026-09-24); (2) a one-way follower: admit's
  own journal line `mint refused` with `reason=cap_mismatch`; (3) the outage row
  (`ENFORCEMENT-SCENARIOS.md:57`) is not provoked in production; it is observed in the
  rehearsal only.
- **Depends on:** C3g; Open Question 9 (BLOCKING: what the rehearsal is); P0.8; the owner's
  authorization for production.
- **Write-set:** croft-stack `ansible/group_vars/all.yml` (the three pin values) and a
  `sessions/` record; `CroftC/.claude/DEPLOYED.md` is generated, never hand-edited.
- **Risks:** a refusal that used to be an admit on the live call path; rollback is only
  possible while the 0.2.1 tarball is still on the box, so its presence is confirmed
  before the converge.
- **Done when:** (behavioural) production admit decides mutuals with the shared core;
  (verification) the two production journal lines above, each from its own unit, in the
  session record, and the rehearsal's record per Open Question 9.
- **Validation:** external write: the rehearsal the owner's answer names, then a supervised
  production converge with read-back. States: built → merged → released → deployed →
  observed. Rollback trigger: Delivery shape.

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
- **Risks:** `Callability.State` gains an arm; every `when` over it must be exhaustive
  (one in main code today). `caps/CallabilityTest.kt` may need rows moved; if so that is a
  fourth file and splits. The five-minute cache must not hold a "could not check" answer.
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
- **Depends on:** C1a; Open Question 3 (the mute set is keyed by `PrincipalId`, a persona
  key, and question 3 recommends this module's `SubjectId` be a fresh type over a hashed
  DID, so the answer decides whether a persona-keyed set can sit in this module at all);
  the people plan's Open Question 4 (where mute lives).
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
  **The chain has no start today:** nothing exported through the FFI sends `ToggleMute` or
  `SetMuted` (Verified Assumption 10), so no shell can set a mute.
- **Wiring test:** two checks, because a projection reads the same flag whichever crate
  holds the set (`core/chat-core/src/project.rs:41,56`), so reading `muted == true` cannot
  tell where the set lives. (1) Structural: `chat-core`'s `Model` has no `muted` field
  (`grep -c 'muted: BTreeSet' core/chat-core/src/model.rs` is 0). (2) A test in
  `core/chat-core` that sets a mute through the connections module's API and reads it in
  chat's projection. RED before the move. The bindings test that toggles mute from Kotlin
  waits on the export named under Depends on.
- **Depends on:** C6a; an exported way to set a mute, which does not exist and which no
  plan of the family schedules. Whether this plan or the people plan adds it follows the
  people plan's Open Question 4; until it exists this part is not startable as an
  end-to-end change.
- **Write-set:** `core/chat-core/src/model.rs` with `update.rs` and `project.rs` (removing
  the field stops the other two compiling: one unit), the new test's file under
  `core/chat-core/tests/`, `CHANGELOG.md`. `ffi/src/lib.rs` is not written unless the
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
   owner's rule; no option is chosen here.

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

## Adjacent, explicitly OUT of scope

E120's binding fact and contract v3 (the next consumers); radius beyond one hop (E146:
a background walk with an "as of" stamp, not a slider stop); forage's ring (TS; Track A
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

## Execution Log

(empty; nothing has started)

## Next pass

Paste: `/phase-plan pass3 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-10-07-plan-connections-core.md`

- **Plan:** croft `plans/2026-10-07-plan-connections-core.md`. Status PARKED; Pass 1, its
  gap-analysis step, the walk answers and Pass 2 are on it.
- **Base:** croft `origin/main` `a5a154f`, discovery `origin/main` `1c3be6b`, croft-stack
  `origin/main` `96027e3`, connect `00855fa` (re-check: `git -C <repo> rev-parse
  origin/main`). Pull requests croft 39 and discovery 89 are open and carry the family's
  twelve plans.
- **Branch / worktree:** `claude/drystone-apply`,
  `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft` (plans only; the build,
  when it starts, takes its own worktree).
- **Pass file:** `skills/phase-plan/pass3.md`.
- **Commit OK:** none standing; the main session commits plan edits.
- **Locked decisions:** D1 (both sources, AppView default), D2 (mutuals rule, then mute), D3
  (admit depends on the core); owner 2026-12-21: building waits on the parent's ACCEPTED
  (*"12"*); the people plan is the home of the graph and this plan stays PARKED as the
  calling-side rule (*"I think 5 and that includes 4 potentially?"*).
- **Open items:** Open Questions 8 (where the matcher lives, against ADR-0002) and 9 (what
  rehearses an admit change), both BLOCKING and both the owner's; 1, 3, 4, 5 and 7,
  PHASE-GATED. Question 7 is answered in the persona-identity plan (its question 16) and
  the people plan (its Open Question 4), not here. Question 2 is resolved by events and 6
  is ANSWERED. Discovery tasks P0.1 to P0.8 are all unrun. The nine `Decided by agent
  (Pass 2)` lines are for the owner's override.
- **Risk targets for the quality gates, in order:** (1) C2a to C4a are written for a crate
  the owner has not confirmed (question 8): check that every field that would change with
  the answer says so; (2) C3's eight parts and their order: each write-set, and whether
  C3a's interim state (two matchers in the build) can ship by accident; (3) C3c and C3g
  rest on P0.8 and question 9: check that no field states a rehearsal or a log line that
  has not been observed; (4) C6b is not startable end to end (no way to set a mute) and
  C6c has four unmet prerequisites: check that neither reads as buildable; (5) wiring
  tests that are structural greps (C3a, C3f, C6b): are they the strongest check available;
  (6) the Android `State` arm, its one `when`, and the cache holding a failure; (7) the
  shared files with the people plan (`core/social-tree-core/src/lib.rs`, ADR-0002) and with
  `worktrees/croft-deps` (`Cargo.lock`); (8) C5 still has no call chain or write-set (P0.6).
- **Next deliverable:** a `### Pass 3: Quality Gates — <date>` entry. **Done when:** every
  gate has a recorded answer, gaps are open questions or discovery tasks and not
  placeholders, and the plan still says PARKED.
