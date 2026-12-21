# Helpers — relay and meer as declared options, with the base case still passing

date: 2026-12-21
**Status: DRAFT.** Pass 1 and its gap-analysis step done 2026-12-21; next Pass 2. Nothing below is started. This is one plan of a family; it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestone M5.
**Waits on:** M4.7; an ADR for relay in the social transport; the camping-pass prerequisite; the CISS meer plan and its croft-stack items. One of these is circular as the family stands and is the owner's to settle (open question 7): the delivery-engine plan's M4.4 leg 2 needs the relay path M5.1c builds, M4.7 depends on M4.4, and M5.1 gates on M4.7.
**Standing principle (first line of every milestone):** all with local authority, REQUIRING no
central authority or processing, BUT able to leverage it when desired.
**Evidence:** every Success and Exit states `tag (fidelity rung, stand-ins)` in the spec's A.9
terms (plan decision 23). **Paths:** paths are relative to this repository (croft) unless they start `alpha/` or `beta/`, which are in discovery; `§` and `P2:` cite the Drystone spec in discovery `beta/drystone-spec/`.

## Problem Statement

A person may want faster or more reliable delivery than two phones alone give. The relay is live
for calling and deliberately impossible to attach from the social transport; the meer is
designed and not built. Nothing yet says, per helper, what it gives, when it is needed, and what
the floor is without it, and nothing would notice if adding a helper quietly broke the no-helper
path.

## Approach

Each helper is a setting a person turns on, declared on screen and on the profile for what it
is, and removable. Helper-on scenario variants are added beside the permanent all-helpers-off
gate, never instead of it.

## Reasoning

Parent plan decisions 1, 15, 34. The owner: the base case is "always possible … keeps helpers as
helpers". A meer necessarily holds sealed bytes and inherits their limits, so its status on the
author's screen is `held by <helper>`, never delivered.

## Verified Assumptions

Checked 2026-12-21 against croft `origin/main` `97c41eb` and discovery `origin/main` `1c3be6b`.
Anything not listed here is unverified and is carried by a discovery task or an open question.

| # | Claim | Evidence |
|---|---|---|
| V1 | The social transport binds with relay disabled and no discovery service | `ports/transport-iroh/src/transport.rs:189-192` (`Endpoint::builder(presets::Minimal)` … `.relay_mode(RelayMode::Disabled)`); `grep -rn RelayMode ports bin ffi core --include='*.rs'` returns 12 lines, and the only `RelayMode::Custom` in a `src/` tree is `ports/call-transport-iroh/src/endpoint.rs:496` |
| V2 | The rule "nothing in src/ may construct a relay-attaching endpoint" is written down and has tests beside it | `ports/transport-iroh/Cargo.toml:50-54` (the dev-dependency comment); `tests/two_relay_modes.rs:36` `a_relay_attaching_endpoint_next_door_does_not_contaminate_the_severed_one`; `tests/loopback_gossip.rs:175` `no_address_this_transport_offers_is_relay_shaped` |
| V3 | The calling transport is the one that attaches to a relay, as a sibling port | `ports/call-transport-iroh/src/endpoint.rs:489-498`; `docs/adr/0004-call-transport-port.md` (accepted 2026-09-14) |
| V4 | The social app starts its transport through one FFI call | `ffi/src/link.rs:108` `GossipTransport::start(&signing_key, TopicKey::from_group_id(&group), &cards)` |
| V5 | The camping pass is requested with an atproto service-auth proof and planned from a signed-in flag | `ports/call-session/src/admit.rs:21` `camp_request(endpoint_id, service_auth_jwt)`; `ffi/src/rules.rs:163` `camp_plan(signed_in, cached, now_ms)` |
| V6 | The social app has no sign-in of any kind today | `grep -rlE 'oauth|OAuth|atproto|provenDid|campToken' android/social` returns 0 files; `android/social/src/main/java/ing/croft/social/` holds five files (`FfiRefusal.kt`, `Rendering.kt`, `SocialActivity.kt`, `SocialScreen.kt`, `SocialSurface.kt`) and none is a settings screen |
| V7 | `docs/adr` holds 0001 to 0004, and the number 0005 is already taken by a plan that has not written its ADR yet | `ls docs/adr` lists 0001 to 0004; `plans/2026-09-28-plan-session-state.md` (ACCEPTED 2026-10-26) records `core/account-core`, ADR-0005, at its decision of 2026-10-26 (`grep -n 0005` on that file: three lines). So no free number can be named today |
| V8 | The meer plan in CISS is a DRAFT design record with two owner questions unresolved | `CISS/docs/plans/2026-08-24-1-plan-meer-custodian-queue.md:3-7` and its "Open questions" (who mints the custodian grant; meter retention policy) |
| V9 | What CISS and croft-stack lack for a meer, as the true-up lists it | discovery `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md:1240` (croft-stack: no meer service in the converge, T-C-1) and `:1241` (CISS: custodial write refused 403; no object DELETE or retention; no queue kind; no `GroupInfo` channel; history-convergence consumer not started). CISS `src/server.rs:435,441` has DELETE for assertions only; `grep -rn '"queue"' CISS/src` returns 0 |
| V10 | The meer is measured at Rung A only | discovery `alpha/experiments/meer-queue/STATE-AND-NEXT.md:8-15` ("Both are now measured at Rung A. Two capabilities are missing, both in CISS") |
| V11 | The profile declares one deployment mode for the whole client | discovery `beta/drystone-spec/implementation-profile.md:133` ("Deployment mode: Mode 1 (relay + meer; relay.croft.ing)") |
| V12 | Push is recorded as the owner's open values question, hint shape first | `docs/PLATFORM-POSTURE.md:86-96` |
| V13 | No push dependency exists in the Android build | `grep -rniE 'firebase|fcm|google-services' android --include='*.kts' --include='*.toml' --include='*.xml'` returns 0 lines |
| V14 | croft CI has no `schedule:` trigger on the gate workflow | `.github/workflows/ci.yml:10` (`pull_request`); `schedule` appears only in `security.yml:24` |

Not observed live, carried as risks: an enforcing relay refusing a social-transport attach; a
meer erasing at its window; FCM downgrading a high-priority message.

## Documentation Impact

Reverse search 2026-12-21 for each file or name this plan adds: `0005` under `docs/adr` (0 files;
the number is reserved by the session-state plan, V7),
`HARNESS.md` (0 files in croft outside `plans/`; named by three plans), `WIRE-REGISTER.md` (0
files outside `plans/`), `croft-social-v0.4.0` (2 hits, both this file).

- `docs/adr/<next free number at write time>-relay-in-the-social-transport.md` — NEW. Task
  M5.1a. No number is named here: 0005 belongs to the session-state plan, and the delivery-engine
  and test-rig plans add ADRs before this one.
- `ports/transport-iroh/Cargo.toml:50-54` — the "nothing in src/" comment becomes wrong the
  moment a relay-attaching path exists; rewritten to state the new rule in M5.1c.
- `ports/call-transport-iroh/src/lib.rs:16` — its doc comment describes the social transport as
  severed "by construction"; reworded in M5.1c.
- `CLAUDE.md` (croft) — "no relay is contacted by construction rather than by care" stops being
  the whole truth; reworded in M5.1c, in the same commit (gate G2).
- `docs/PLATFORM-POSTURE.md:86-96` — the push section gains the measured result or a line that
  the measurement was not run; M5.5.
- `CHANGELOG.md` `[Unreleased]` — one entry per task that changes what a person can do (M5.1d,
  M5.2c, M5.5); cut at M5.4.
- discovery `beta/drystone-spec/implementation-profile.md` — one row per helper; M5.3. The file
  is reshaped earlier by the spec-proposals plan (M0.4); the row shape is discovery task D6.
- croft `HARNESS.md` (created by the test-rig plan) — helper-on variants listed beside the
  helpers-off library; M5.1e and M5.2d.
- `ops/RELEASING.md`, `.claude/DEPLOYED.md` (generated) — M5.4, by the release path's rules.
- `TODO.md` — rows for M5 opened when the plan starts (parent Documentation impact).

## Delivery shape

- **Worktree and branch.** `worktrees/helpers/croft`, branch `claude/helpers`, created when
  M4.7 has shipped. Decided by agent: a dedicated worktree, because the workspace rule makes the
  directory the claim.
- **Pull requests.** One per lettered task, merged in the order written, each with a merge
  commit. M5.1a (the ADR) lands alone and first: plan decision 34 puts the ADR before any relay
  code. Work in CISS, croft-stack and discovery lands in those repos under their own plans; this
  plan waits on it and does not write it, except the profile rows of M5.3 (one discovery PR).
- **Gates.** croft's declared gate is `make gate` with the pinned toolchain first on PATH
  (`PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"`), the same command CI
  runs; CI jobs core-purity, ports-and-ffi, shell-apple, gate, security / deps, security /
  secrets. From MH.6 on, the all-helpers-off library is a further required job.
- **Device runs.** A `testbed--<resource>` claim and a seat in the device queue
  (`bash .claude/bin/device-queue.sh --have samsung`) before any phone run; re-sign-in is step 0
  only if the helper needs an account (open question 1).
- **Production.** M5.1 attaches a new kind of client to `relay.croft.ing:8443`, which runs
  under enforce. Nothing in this plan changes the relay or its admission; if open question 1 is
  answered with a new proof kind, that is croft-stack work with its own staging-first run.
- **Releases.** `croft-social-v0.4.0` through the release path's workflow (M0.5), from CI.
- **Rollback.** Each helper is a setting that is off by default; turning it off restores the
  no-helper path, which the helpers-off gate proves on every change. A bad release is superseded
  by a new tag, never replaced in place.
- **Calendar.** None of its own. It is the last milestone of the parent's order.

## Concurrency Map

All tasks sequential: each helper's variants are added to the scenario library the previous task
left green, and M5.2's selector change reads what M5.1's setting wrote. M5.5 is independent of
M5.2 and M5.3 in files, but it shares the phones and the device queue, so it is not run beside
them.

### M5 — Helpers on, base case still passing

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** Relay, then meer, each declared and removable; a user may prefer them for everything;
the all-off run passes after each is added.

**Grounding.**
- HAVE: the relay live on production under enforce for calling (`relay.croft.ing:8443`,
  croft-stack); `call-transport-iroh` attaches to it; the social transport has relay disabled by
  construction. The meer is designed as a CISS custodian-queue mode (owner decision 2026-08-07),
  spiked at Rung A (`meer-queue/`), not implemented; CISS has no object DELETE, no `queue` kind, no
  GroupInfo channel (true-up l.1241). Retention settled 2026-11-29 (the true-up's owner decision
  27, true-up l.108; not row 27 of the parent's Decision log): erasure at the
  declared window is a MUST of the role; declared retention MUST, manifest release MAY; missed-mail
  reporting is a declared service level A–D; dial-home presence is binary.
- PLANNED: CISS plan `docs/plans/2026-08-24-1-plan-meer-custodian-queue.md` DRAFT; croft-stack
  "Mode 1 (relay + meer)" row (T-C-1); peer-served GroupInfo (DOSSIER Part 3.5) retires E105.
- SPEC SAYS: §6.6.2 as reshaped by decision 27; §6.5.2 relay as fabric; §6.8.3 adaptive selector
  — every cell's fallback is D-self with P-none; §11.9 store-and-forward vs swarm as a race.
- PRACTICALS VS PROTOCOL: the owner 2026-11-29: iroh's meeting point is "foundational to our
  tunneling and point to point … an intermediary, a helper, a more foundational one … be clear about
  when it's needed and when it's not, what does it give you." This milestone writes that sentence
  into the profile as a declared row per helper.

**Phase 0 — Discovery (no production code).** This plan is the farthest of the family: most of
what its tasks change is built by earlier plans and does not exist today. Each task below cites
the discovery task that turns its fields from a named question into named files. Phase 0 runs
when M4.7 has shipped, and it may change the tasks below; a change is logged in the Review Log.

- [ ] **D1: By what construction may the social transport attach to a relay without weakening
  the default path?**
  - **Probe:** read `ports/transport-iroh/src/transport.rs` (`start`, the bind at 189-192, the
    address filter near 289), `tests/two_relay_modes.rs`, `tests/loopback_gossip.rs:170-175`,
    `docs/adr/0004-call-transport-port.md`, and the transport seam MH.3 left.
  - **Success criteria:** the ADR draft names one construction (a second constructor, a sibling
    port, or a parameter of the seam), the type that carries the choice, and which existing test
    keeps proving that the default path offers no relay-shaped address.
  - **Disposition:** throwaway (notes go into the ADR).
- [ ] **D2: What proof does the relay's admission accept for a camping pass, and can the social
  app present one?**
  - **Probe:** read croft-stack's admit service (the `/campToken` handler and its proof seam),
    `ports/call-session/src/admit.rs:21-30`, `ffi/src/rules.rs:163-189`, and the identity M3.1
    built. Read-only; no request is sent to production.
  - **Success criteria:** the list of proof kinds the admit accepts today, by name, and for each
    whether the social app as built at M5 start can produce it. Failure behaviour of the admit
    for an unknown proof is read from source and marked "not observed live".
  - **Disposition:** throwaway. Feeds open question 1.
- [ ] **D3: Where do a helper setting, a helper-on scenario and a helper status land in the code
  as built at M5 start?**
  - **Probe:** read, as built: the settings surface from the social-app plan (task A5b, the
    helper surfaces; A5a is the M4 half), the
    scenario library and the helpers-off job from the test-rig plan (MH.6), `croft-peer` (M2.2),
    the FFI object the app calls to start a transport (today `ffi/src/link.rs:108`), and croft
    `HARNESS.md`.
  - **Success criteria:** for M5.1d, M5.1e, M5.2b, M5.2c and M5.2d, a write-set of named files,
    three at most each, and the name of each wiring test; a task whose honest write-set is
    larger is split again. Also, for M5.1e and M5.2d: how the rig as built gives two T2 peers
    no direct path to each other while a relay stays reachable (the test-rig plan's T2 is
    several copies on one host, and its partition block is MH.4, which waits on that plan's own
    open question about a root command), which relay a T2 run attaches to (never production
    from CI), and whether the scenario language can express a modelled holder for a meer at T1.
  - **Disposition:** throwaway.
- [ ] **D4: Is every piece the meer needs outside croft built and tested?**
  - **Probe:** read CISS `docs/plans/2026-08-24-1-plan-meer-custodian-queue.md` (status, and its
    two owner questions), CISS `src/` for a queue kind, a custodial write path, object DELETE
    with retention and a `GroupInfo` channel, and croft-stack's converge for a meer service
    (T-C-1). The list is the true-up's rows at `:1240-1241`.
  - **Success criteria:** each item is present with a named test that exercises it, or M5.2
    stays gated and the missing items are listed in the Execution Log.
  - **Disposition:** throwaway.
- [ ] **D5: Where does the delivery engine decide whom to offer a held message to?**
  - **Probe:** read the queue and the technique selector as built by M1.3, M1.13 and M1.14 (the
    delivery-engine plan names `local.rs`), and the status vocabulary as landed by M0.1.
  - **Success criteria:** the function a meer offer plugs into, the status value for helper
    custody as the code spells it, and confirmation that the value set includes it.
  - **Disposition:** throwaway.
- [ ] **D6: What shape is a profile row after M0.4?**
  - **Probe:** read discovery `beta/drystone-spec/implementation-profile.md` as it stands at M5
    start (today one "Deployment mode" row at `:133`).
  - **Success criteria:** the columns a per-helper row must fill, and the names of the rows that
    exist.
  - **Disposition:** throwaway.

**Tasks.**
- [ ] **M5.1 Relay as a declared option in the social app.** *Probe:* an ADR first: the social
  transport guards by construction that "nothing in src/ may construct a relay-attaching
  endpoint" (`ports/transport-iroh/Cargo.toml:50-54`), and `RelayMode::Custom` reverses it. The
  camping pass needs an identity the social app cannot obtain today (no atproto identity); that
  is a named prerequisite. A setting; B0/B+1 across two networks, at T2 and then on phones.
  *Success:* helper-on variants pass BESIDE the helpers-off gate (MH.6), which stays green.
  *Gates:* M4.7; the ADR; the pass prerequisite. Split into five lettered parts, because its
  honest write-set is far more than three files:
  - [ ] **M5.1a The ADR.** Produces a document and no code.
    **Call chain:** none (a decision record). **Wiring test:** none; the check that the record
    is connected is that M5.1c's code comment and commit cite it by number.
    **Depends on:** M4.7; D1; open question 2. **Write-set:**
    one new file under `docs/adr/`, `relay-in-the-social-transport`, taking the next free number
    at write time (V7). **Risks:** the ADR is written to permit
    the change it precedes; it must state what the default path still guarantees and which test
    proves it. **Done when:** behavioural: a reader can say which code may construct a
    relay-attaching endpoint and which may not; verification: the file is on main, accepted by
    the owner, before any M5.1c commit. **Validation:** narrow (review by the owner; the adr
    agent records it).
  - [ ] **M5.1b The pass prerequisite.** How a social-app user is admitted by an enforcing
    relay. **Call chain / Wiring test / Write-set:** not answerable today; they depend on open
    question 1 and D2. If the answer is a new proof kind, the server half is croft-stack's work
    and this part shrinks to the client half. **Depends on:** D2; open question 1; M3.1.
    **Risks:** an identity added for the relay becomes required for the app; the base case must
    still need none. **Done when:** behavioural: the social app, with the relay setting on,
    holds a pass the production relay admits, and with the setting off asks for nothing;
    verification: named after D2. **Validation:** broad (staging relay first, then production,
    with the admit's journal line read back).
  - [ ] **M5.1c The transport change.** **Call chain:** `ffi/src/link.rs:108`
    `GossipTransport::start` (today) → the construction D1 names → an endpoint bound with a
    relay map only when asked. **Wiring test:** named by D1; it must start the transport through
    the FFI-facing entry point with the option on and observe a relay-shaped address, and the
    existing `no_address_this_transport_offers_is_relay_shaped` must stay green for the default.
    **Depends on:** M5.1a. **Write-set:** `ports/transport-iroh/src/transport.rs`, one test file
    under `ports/transport-iroh/tests/`, `ports/transport-iroh/Cargo.toml` (the comment), with
    the two doc rewordings in Documentation Impact riding as part of the same atomic statement
    of the rule; if D1 chooses a sibling port the write-set is re-drawn. **Risks:** the default
    path silently gaining a relay; iroh's discovery preset coming along with the relay map.
    **Done when:** behavioural: a peer started with the option reaches a peer on another network
    through the relay, and a peer started without it contacts no relay; verification: named by
    D1, run under `make gate`. **Validation:** moderate.
  - [ ] **M5.1d The setting.** One setting, named for what it is, off by default, crossing the
    FFI to M5.1c. **Call chain / Wiring test / Write-set:** D3 (no settings surface exists
    today, V6). *Who writes `android/social`:* the social-app plan owns layout, wording and
    composables. The sibling task owns the engine call, the FFI surface and the journey test.
    Where both touch one Kotlin file, the sibling's wiring lands first and the social-app task
    follows. Here the sibling is this part and the social-app task is A5b.
    **Depends on:** M5.1b, M5.1c; social-app task A5b follows this part's wiring and both are
    done before M5.1e's phone run. **Risks:** a stored "relay on"
    rendered as "relay in use"; the screen must read a live signal (croft `CLAUDE.md`, the
    claiming rule). **Done when:** behavioural: a person turns the relay on and the screen says
    whether the relay admitted this device, and turns it off and the device stops attaching;
    verification: named by D3, through the app's entry point. **Validation:** moderate (on the
    emulator, then one phone).
  - [ ] **M5.1e Helper-on variants and the phone run.** B0 and B+1 across two networks with the
    relay on, at T2, added beside the helpers-off library; then on the two phones. "Across two
    networks" is a fact of the phone run only: the test-rig plan's T2 is several copies on one
    host and provides no second network, so the T2 variant is "two peers with the direct path
    blocked and the relay reachable", which needs that plan's MH.4 block (D3 says how).
    *Tier (plan decision 31):* T2 and phones; not at T1, with the reason stated: T1 runs the
    session over a scripted link with no endpoint, so nothing can attach to a relay there, and
    a relayed link at T1 is indistinguishable from a link that is up.
    **Call chain / Wiring test / Write-set:** D3. **Depends on:** M5.1d, MH.6, MH.4. **Risks:** the
    variant replaces a helpers-off scenario instead of joining it; a relayed pass hides a broken
    direct path. **Done when:** behavioural: both variants pass and the helpers-off job is green
    on the same commit; verification: the rig command D3 names, plus a pushed PR in which the
    helpers-off job is seen to run. **Validation:** broad (two phones on two networks; the relay
    journal read for the attach line). *Evidence:* stated at the run, in A.9 terms.
- [ ] **M5.2 Meer as a declared option.** *Probe:* CISS `queue` kind with owner-declared retention
  (MUST) and manifest release (MAY); the selector offers to the meer when declared; dial-home
  pull; missed-mail service level declared and shown. A meer necessarily holds sealed bytes and
  inherits their limits (the contrast with plan decision 15, which keeps sealed bytes out of the
  phone's own queue; a meer is not a member, so sealed bytes are all it can hold); the spec states them. Status on the author's screen
  is `held by <helper>`, never delivered. *Success:* B+8 at T2 and on the phones: one member
  uses the meer, others do not; a message held past the window is gone (storage checked);
  helpers-off gate green. *Gates:* M5.1; the items outside croft listed in the true-up
  (`:1240` croft-stack T-C-1; `:1241` CISS: custodial write, object DELETE with retention, the
  queue kind, the `GroupInfo` channel), each a gate, and the CISS plan's two open owner
  questions. Split into four lettered parts:
  - [ ] **M5.2a The outside gates confirmed.** Produces a record and no code: D4's result
    written into the Execution Log. **Depends on:** D4; open question 3. **Write-set:** this
    plan file. **Done when:** every item in D4 is present with a test, or the task stops here.
    **Validation:** narrow.
  - [ ] **M5.2b The offer and the pull.** The selector offers a held message to the meer when a
    person has declared one; a returning device pulls from it. **Call chain / Wiring test /
    Write-set:** D5 and D3. **Depends on:** M5.2a, M5.1e. **Risks:** the queue waiting on the
    meer (the helpers-off gate exists to catch this); the meer learning group membership from
    what is presented at drain (the CISS plan authorizes on account identity, never MLS
    identity). **Done when:** behavioural: with a meer declared, a message to an absent member
    is taken by the meer and pulled on return; with none declared the path is unchanged;
    verification: named by D5. **Validation:** broad.
  - [ ] **M5.2c The status and the screen.** `held by <helper>` on the author's screen, the
    declared retention window and the missed-mail service level shown. The status word is the
    spec-proposals plan's (M0.1 is the authority for the status words); `held by <helper>` is
    written here pending M0.1's walk and is replaced by whatever M0.1 lands. The same
    `android/social` rule as M5.1d applies: this part owns the engine call, the FFI surface and
    the journey test, and social-app A5b owns the screen. **Call chain / Wiring
    test / Write-set:** D3 and D5. **Depends on:** M5.2b, M0.1's vocabulary as landed; social-app
    A5b follows.
    **Risks:** helper custody rendered as delivery. **Done when:** behavioural: the author sees
    `held by` and the helper's name, never "delivered", until the recipient's own device
    acknowledges; verification: named by D3. **Validation:** moderate.
  - [ ] **M5.2d B+8 at T2 and on the phones, and the window.** One member uses the meer, others
    do not; a message held past the window is gone, checked in the meer's storage.
    *Tier (plan decision 31):* T2 and phones as written; at T1 only if the rig's scenario
    language can express a modelled holder (D3 answers; if it cannot, the stated reason is that
    a meer is a deployed service T1 has no actor for, and the need is handed to the test-rig
    plan as a named gap, not waved away).
    **Call chain / Wiring test / Write-set:** D3. **Depends on:** M5.2c. **Risks:** "gone" read
    from the client and not from storage; a window too long to wait for (the wake-model clock of
    the rig, and a short declared window on the phones). **Done when:** behavioural: as the
    Success above; verification: the rig command D3 names and the storage read-back.
    **Validation:** broad, with the external-write tier for anything written to a deployed meer.
- [ ] **M5.3 Profile rows per helper.** For relay, meer, discovery: what it gives, when it is
  needed, what the no-helper floor is. *Gates:* M5.2. Produces a document and no code.
  **Call chain:** none. **Wiring test:** discovery's build + broken-ref gate; the rows are
  connected when the social app's helper settings name the same helpers the profile lists (a
  check D3 may find or may have to add). The profile rows that the delivery-engine plan's two
  cellular legs (M4.4) point at are written here, with M4.4's measured results as their
  evidence; they are not the spec-proposals plan's. **Depends on:** M5.2d; D6; open question 4;
  delivery-engine M4.4's recorded results.
  **Write-set:** discovery `beta/drystone-spec/implementation-profile.md` and its changelog.
  **Risks:** a row for a helper nothing offers. **Done when:** behavioural: a reader finds, per
  helper, what it gives, when it is needed and the floor without it; verification: discovery's
  gate green on the PR. **Validation:** narrow.
- [ ] **M5.5 Push as a wake hint, measured (moved from the experiment set).** *Probe:* only if
  the owner wants the number: high-priority FCM into a dozing phone; latency and downgrade rate.
  A new dependency and a large-provider helper, so it is declared, content-free and removable.
  *Gates:* the owner's go-ahead. A measurement, not a feature; nothing ships from it.
  **Call chain / Wiring test:** none (a probe; Discovery Exemption). **Depends on:** open
  question 5; MR's numbers, which say whether the question is still worth asking. **Write-set:**
  a results file beside MR's (path taken from the real-constraints plan as built) and
  `docs/PLATFORM-POSTURE.md`. **Risks:** the probe build's dependency reaching `main` or a
  release (V13 is the baseline to return to); a Google project and its key (locations only,
  never values). **Done when:** behavioural: latency and downgrade rate are recorded as
  `Measured`, with the phones and OS versions named; verification: the results file exists and
  the dependency grep of V13 still returns 0 on `main`. **Validation:** narrow.
  *Disposition:* throwaway.
- [ ] **M5.4 Release** `croft-social-v0.4.0`. **Call chain:** a pushed tag → the release path's
  workflow (M0.5). **Wiring test:** the workflow's certificate-digest gate on the pushed tag.
  **Depends on:** M5.3; social-app A5b (the helper screens are in the release); M5.5 only if it ran. **Write-set:** `CHANGELOG.md`, the version file the
  release path names, `ops/RELEASING.md` if a step changed. **Risks:** a release that turns a
  helper on by default. **Done when:** behavioural: `croft-social-v0.4.0` installs from the
  release page on both phones over v0.3.0 with app data kept and every helper off; verification:
  the workflow run and the digest match. **Validation:** broad.
- [ ] **M5.6 Close-out.** Outcome Summary; Status; deferred work filed where it belongs; the
  worktree removed; Discoveries, each answering "which pass should have caught this?".
  **Write-set:** this plan file; croft `TODO.md`; the parent's family table, where this plan's
  State cell is updated (a discovery PR).

**What we expect to learn or settle.** Whether the selector can be declared without the user
reading a protocol. What the meer's service level A–D looks like on a screen.

**Questions this milestone is expected to raise.** Push-to-wake through a helper versus the
principle (`PLATFORM-POSTURE.md:86-96`); recommendation: a hint only, declared, never a carriage.

**Exit.** B+8 at T2 and `Verified (rung A, two phones plus headless laptop peers)`; every helper
has a helpers-off run that passes on every change; `croft-social-v0.4.0`. iOS: the owner said
"maybe our first stop after all this"; MR.8 states what iOS grants.

## Open Questions

1. **PHASE-GATED (M5.1b), owner.** How is a social-app user admitted by our enforcing relay: by
   signing in with an atproto account as the calling app does, by a new proof the admission
   service would have to learn (the persona root of M3.1), or not at all on our relay?
   Rationale: the pass today needs an atproto service-auth proof (V5) and the social app has no
   sign-in (V6); the answer decides whether M5.1 needs croft-stack work.
2. **PHASE-GATED (M5.1a), owner.** Does the relay setting mean our relay only, or may a person
   name a relay of their own? Rationale: the ADR has to state it, and it changes what "declared"
   says on screen.
3. **PHASE-GATED (M5.2a), owner.** The CISS meer plan's two unresolved questions (who mints the
   custodian grant; the meter retention bound) are the owner's and are asked in that plan.
   Rationale: M5.2 cannot start until they are answered there.
4. **PHASE-GATED (M5.3), owner.** M5.3 names three helpers (relay, meer, discovery) and no task
   here builds a discovery helper. Is a discovery setting in scope for this milestone, or does
   its row say "not offered"? Rationale: a profile row for something nothing offers is a claim
   without a run.
5. **PHASE-GATED (M5.5), owner.** The go-ahead for the push measurement, already a gate in the
   task. Rationale: it adds a large-provider dependency, even for a probe.
6. **ADVISORY.** The parent's open question 7 (push-to-wake and the principle) stays with the
   parent; this plan only measures.
7. **PHASE-GATED (before M5.1 starts and before delivery-engine M4.4), owner; in the main
   session's walk as P1-6.** A cycle: M5.1 gates on M4.7; M4.7 depends on M4.2 to M4.6; M4.4's
   second cellular leg needs a relay as a meeting point, which is the code M5.1c builds (not
   only M5.1a's ADR). Either leg 2 moves into this milestone, or M5.1a to M5.1c come forward
   ahead of M4.4. Rationale: as written neither plan can finish first. Not resolved here.

Decided by agent: M5.1 and M5.2 are split into lettered parts under their own ids, because each
one's write-set is larger than three files; no id was renamed.
Decided by agent: a Close-out task M5.6 is added as the last task; the release keeps its id M5.4.
Decided by agent: the ADR names no number and no numbered filename; it takes the next free
number at write time, because ADR-0005 belongs to the ACCEPTED session-state plan (V7) and two
sibling plans add ADRs before this one. (Replaces this plan's earlier "numbered 0005".)
Decided by agent: M5.5 is not a condition of `croft-social-v0.4.0`; it produces a number, not a
feature.
Decided by agent: this plan cites social-app A5b (the helper surfaces), not A5, because A5 as
one task bundled M4's and M5's screens and made M4.7 and this milestone wait on each other; A5a
gates M4.7 and A5b gates M5.4.
Decided by agent: one ownership rule for `android/social`, worded the same in every plan that
writes the module (stated in M5.1d), because two plans each claiming the Kotlin leaves nobody
owning it.
Decided by agent: the status words are the spec-proposals plan's (M0.1); `held by <helper>`
stands here pending M0.1's walk, because one authority for the words stops three plans drifting.
Decided by agent: the profile rows for the cellular legs are written by M5.3, because this plan
owns "profile rows per helper" and the spec-proposals plan lists none.
Decided by agent: M5.1e is not run at T1, with the reason stated in the task; M5.2d's T1 run
depends on D3. Plan decision 31 asks for every rung at T1 and T2 or a stated reason.

## Review Log

### Pass 1: Gap-analysis step — 2026-12-21
Run in the session that wrote this plan, after compaction; not a fresh context (owner's choice,
flow item 3).
Reverse search terms, across the nine plans of the family in croft `plans/` and discovery
`alpha/plans/`, with the number of files that hit: `M5.[1-5]` (4), `MH.6` (4), `M4.7` (2),
`MR.8` (3), `B+8` (10), `held by` (4), `croft-social-v0.4.0` (1, this file), `camping pass` (1),
`RelayMode::Custom` (1), `FCM` (2), `meer` (4), `service level` (2), `dial-home` (4),
`helpers-off` (4). In croft code: `RelayMode` (12 lines, V1), `oauth|atproto|campToken` under
`android/social` (0), `firebase|fcm|google-services` under `android` (0), `"queue"` under CISS
`src` (0), `0005` under `docs/adr` (0), `HARNESS.md` and `WIRE-REGISTER.md` (0 files outside
`plans/`). Base: croft `origin/main` `97c41eb`, worktree HEAD `739c50a`; discovery `origin/main`
and worktree HEAD `1c3be6b`.
**Found:**
- M5.2's gate read "four unstarted items in CISS and croft-stack, named in the CISS plan". The
  CISS plan names no such list; the list is the true-up's (`:1240-1241`), and the CISS plan
  carries two open owner questions that are also gates.
- "decision 27" for retention is the true-up's owner decision 27, and reads as the parent's row
  27 (the ring's extra device) under this file's own header convention.
- "plan decision 15" does not say a meer holds sealed bytes; it says the phone's queue never
  does. The sentence is a consequence, not a quotation.
- M5.3 lists a discovery helper that no task builds.
- The relay setting had no stated answer to "whose relay".
- No settings surface, scenario library, helpers-off job, `croft-peer`, status vocabulary or
  selector exists today, so five parts cannot name files; they cite D3 and D5.
- Three existing documents become wrong when M5.1c lands (Documentation Impact).
- No Close-out task; no ADR number.
**Concurrency:**
- no changes — one line, sequential, with the reason; M5.5 shares the phones.
**Changed:**
- Added Verified Assumptions (V1 to V14), Documentation Impact, Delivery shape, Concurrency
  Map, Phase 0 (D1 to D6), per-task fields, M5.6 Close-out, Open Questions, this log, Execution
  Log, Next pass.
- M5.1 split into M5.1a to M5.1e; M5.2 split into M5.2a to M5.2d.
- Corrected in place: M5.2's gate list; the decision-27 citation; the decision-15 citation
  (in task M5.2; the Reasoning section's list of decisions is unchanged).
**Confirmed:**
- Every file and line the plan cited opens and says what the plan says:
  `ports/transport-iroh/Cargo.toml:50-54`, `docs/PLATFORM-POSTURE.md:86-96`, the true-up `:1241`,
  the CISS plan's path and DRAFT status, `meer-queue/` at Rung A.
- Parent decisions 1, 23 and 34 say what this plan takes from them; MH.6, M4.7 and MR.8 exist in
  the sibling plans under those ids; the release tags run v0.1.0 (M2.6), v0.2.0 (M3.6), v0.3.0
  (M4.7), v0.4.0 (here) with no gap or reuse.

### Pass 1: Gap-analysis step, cross-plan re-check — 2026-12-21
Run in the session that wrote this plan, not a fresh context. Input: the fresh agent's
cross-plan agreement check (the feature's grounding sweep K), each finding that names this plan
re-opened here and in the sibling it cites. Siblings are cited by task id, because their line
numbers were moving under the same re-check.
**Found:**
- Finding 2, confirmed. This plan waited on M4.7 while M5.1d depended on social-app A5, and A5
  held both M4's and M5's screens, with M4.7 shipping "the posture setting".
- Finding 3, confirmed. M5.1 "Gates: M4.7"; the delivery-engine plan's M4.4 leg 2 needs M5.1's
  relay path, and its own open question says the code, not only the ADR. This plan said nothing.
- Finding 7, confirmed. V7, Documentation Impact, M5.1a and a decided-by-agent line all named
  ADR 0005; the session-state plan (ACCEPTED) holds that number for `core/account-core`.
- Finding 15, confirmed on this side: M5.3 is "Profile rows per helper" and named no hand-off
  from M4.4.
- Finding 24, confirmed. M5.1e and M5.2d ran at T2 and phones with no reason for skipping T1
  (plan decision 31), and "across two networks, at T2" is not something the test-rig plan
  provides: its T2 is several copies on one host.
- Finding 26, checked: this plan cites no other plan's discovery task by bare number; its D1 to
  D6 are its own.
- Finding 28, refuted for this plan: M5.6 already wrote "the parent's family table".
**Concurrency:**
- no changes — still one line, sequential.
**Changed:**
- V7, Documentation Impact, M5.1a's write-set and the agent decision: no ADR number is named.
- D3 probe and M5.1d, M5.2c, M5.4: A5 became A5b; the `android/social` ownership rule added.
- M5.1e: the two-networks wording corrected, MH.4 added to Depends on, the T1 reason stated.
  M5.2d: T1 made conditional on D3. D3's success criteria extended to cover both.
- M5.2c: the status word marked pending M0.1's walk.
- M5.3: the cellular-leg rows and the dependence on M4.4's results.
- M5.6: the State cell named. Header "Waits on" and open question 7: the M4.4 cycle stated.
**Confirmed:**
- Left for the owner, not resolved: finding 3 (open question 7; the walk's P1-6).
- The release tags, MH.6, M4.7 and MR.8 ids still match the siblings.

## Execution Log

(empty)

## Next pass

Paste: `/phase-plan pass2 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-helpers.md`

- **Plan:** `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-helpers.md`
- **Base:** croft `origin/main` `97c41eb`; discovery `origin/main` `1c3be6b`. Re-check with
  `git -C <worktree> fetch origin main && git -C <worktree> rev-parse origin/main`.
- **Branch and worktree:** `claude/drystone-apply`, `worktrees/drystone-apply/croft` (the plan
  text only; the build gets `worktrees/helpers/croft`).
- **Pass file:** `skills/phase-plan/pass2.md`. A fresh session is recommended; this pass was not.
- **Standing commit OK:** none recorded.
- **Locked decisions:** parent decisions 1, 15, 23, 34; the true-up's owner decision 27; the
  CISS decision of 2026-08-07; helper status is `held by <helper>`, never delivered; every
  helper is off by default and removable.
- **Open items:** open questions 1 to 5 and 7 (owner; 7 is in the walk as P1-6); D1 to D6 (run
  at M5 start).
- **Risk targets for Pass 2, in order:** (1) whether deferring five parts to D3 and D5 hides a
  missing task in an earlier plan (who builds the settings surface, the helper status value, the
  place a meer offer plugs in); (2) open question 1, since an identity added for the relay could
  leak into the base case; (3) M5.2d's "gone, storage checked" against what CISS can show;
  (4) the discovery helper in M5.3; (5) whether the rig can give two T2 peers a blocked direct
  path with a relay still reachable, and whether a meer can be modelled at T1 (both now in D3;
  neither is a task of the test-rig plan today).
- **Next deliverable and done-when:** Pass 2's three reviewers return graded findings, each
  re-checked, folded in, and logged as `### Pass 2: Independent review — [date]`.
