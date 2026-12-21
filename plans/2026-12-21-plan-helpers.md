# Helpers — relay and meer as declared options, with the base case still passing

date: 2026-12-21
**Status: DRAFT.** Pass 2 done 2026-12-21; next Pass 3. (Pass 1 and its gap-analysis step were done the same day, with the owner's walk answers applied.) Nothing below is started. This is one plan of a family; it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestone M5.
**Waits on:** the parent plan ACCEPTED (the owner, 2026-12-21, on what may start before it: "12", that is, looking may start and building waits; nothing in this plan is among the looking that may start, so all of it, Phase 0 included, waits); M4.7; an ADR for relay in the social transport; the camping-pass prerequisite; the CISS meer plan and its croft-stack items. The cycle this line used to state is settled (open question 7, ANSWERED): the relay-dependent cellular leg of the delivery-engine plan's M4.4 is now this plan's M5.1f, so M4.7 no longer waits on anything here.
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
author's screen is `held by <helper>`, never delivered. That status is itself a claim: it is
shown only while the helper's declared window is open, and what replaces it when the window
passes without delivery is open question 9.

## Verified Assumptions

V1 to V14 were checked 2026-12-21 against croft `origin/main` `97c41eb` and discovery
`origin/main` `1c3be6b`; croft `origin/main` then moved to `a5a154f`, and
`git diff --stat 97c41eb a5a154f` lists one file, the social-app plan, so no file they cite
changed. Pass 2 re-opened every row at croft `a5a154f` the same day and added V15 to V21. Rows
that cite croft-stack or CISS were read from the shared checkouts (croft-stack `96027e3`, CISS
`7012c02`), read-only.
Anything not listed here is unverified and is carried by a discovery task or an open question.

| # | Claim | Evidence |
|---|---|---|
| V1 | The social transport binds with relay disabled and no discovery service | `ports/transport-iroh/src/transport.rs:189-192` (`Endpoint::builder(presets::Minimal)` … `.relay_mode(RelayMode::Disabled)`); `grep -rn RelayMode ports bin ffi core --include='*.rs'` returns 13 lines (re-counted in Pass 2 at `a5a154f` and at the worktree HEAD; the earlier "12" was a miscount), and the only `RelayMode::Custom` in a `src/` tree is `ports/call-transport-iroh/src/endpoint.rs:496` |
| V2 | The rule "nothing in src/ may construct a relay-attaching endpoint" is written down, and two tests sit beside it; both read the dial card and neither reads the endpoint | `ports/transport-iroh/Cargo.toml:50-54` (the dev-dependency comment); `tests/two_relay_modes.rs:36` `a_relay_attaching_endpoint_next_door_does_not_contaminate_the_severed_one`; `tests/loopback_gossip.rs:175` `no_address_this_transport_offers_is_relay_shaped`. Each asserts that no address in `dial_card()` contains "http" (`loopback_gossip.rs:185-190`, `two_relay_modes.rs:72-84`). See V18 for why that cannot fail |
| V3 | The calling transport is the one that attaches to a relay, as a sibling port | `ports/call-transport-iroh/src/endpoint.rs:489-498`; `docs/adr/0004-call-transport-port.md` (accepted 2026-09-14) |
| V4 | The social app starts its transport through one FFI call | `ffi/src/link.rs:108` `GossipTransport::start(&signing_key, TopicKey::from_group_id(&group), &cards)` |
| V5 | The camping pass is requested with an atproto service-auth proof and planned from a signed-in flag | `ports/call-session/src/admit.rs:21` `camp_request(endpoint_id, service_auth_jwt)`; `ffi/src/rules.rs:163` `camp_plan(signed_in, cached, now_ms)` |
| V6 | The social app has no sign-in of any kind today | `grep -rlE 'oauth|OAuth|atproto|provenDid|campToken' android/social` returns 0 files; `android/social/src/main/java/ing/croft/social/` holds five files (`FfiRefusal.kt`, `Rendering.kt`, `SocialActivity.kt`, `SocialScreen.kt`, `SocialSurface.kt`) and none is a settings screen |
| V7 | `docs/adr` holds 0001 to 0004, and the number 0005 is already taken by a plan that has not written its ADR yet | `ls docs/adr` lists 0001 to 0004; `plans/2026-09-28-plan-session-state.md` (ACCEPTED 2026-10-26) records `core/account-core`, ADR-0005, at its decision of 2026-10-26 (`grep -n 0005` on that file: five lines, 247, 251, 253, 316 and 387; the earlier "three" was a miscount). So no free number can be named today |
| V8 | The meer plan in CISS is a DRAFT design record with two owner questions unresolved | `CISS/docs/plans/2026-08-24-1-plan-meer-custodian-queue.md:3-7` and its "Open questions" (who mints the custodian grant; meter retention policy) |
| V9 | What CISS and croft-stack lack for a meer, as the true-up lists it | discovery `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md:1240` (croft-stack: no meer service in the converge, T-C-1) and `:1241` (CISS: custodial write refused 403; no object DELETE or retention; no queue kind; no `GroupInfo` channel; history-convergence consumer not started). CISS `src/server.rs:435,441` has DELETE for assertions only; `grep -rn '"queue"' CISS/src` returns 0 |
| V10 | The meer is measured at Rung A only | discovery `alpha/experiments/meer-queue/STATE-AND-NEXT.md:8-15` ("Both are now measured at Rung A. Two capabilities are missing, both in CISS") |
| V11 | The profile declares one deployment mode for the whole client | discovery `beta/drystone-spec/implementation-profile.md:133` ("Deployment mode: Mode 1 (relay + meer; relay.croft.ing)") |
| V12 | Push is recorded as the owner's open values question, hint shape first | `docs/PLATFORM-POSTURE.md:86-96` |
| V13 | No push dependency exists in the Android build | `grep -rniE 'firebase|fcm|google-services' android --include='*.kts' --include='*.toml' --include='*.xml'` returns 0 lines |
| V14 | croft CI has no `schedule:` trigger on the gate workflow | `.github/workflows/ci.yml:10` (`pull_request`); `schedule` appears only in `security.yml:24` |
| V15 | The admission service accepts two proof kinds for a camping pass, and the atproto one also requires a published record | croft-stack `relay/source/crates/croft-relay-admit/src/camp.rs`: `:6-19` (two backends, atproto service-auth for production and a local keypair for "dev/staging"); `:152-159` (`CampProof` with `serviceAuth` and `localKey`); `:140` and `:151` (`deny_unknown_fields` on the request and on the proof, so an unknown proof field is refused at parse); `:215-217` (`localKey` returns `ProofUnsupported` when no local key is configured); `:268-282` (the proven DID's published `ing.croft.iroh.endpoint` records must list the camping endpoint, else `EndpointUnbound`). The social transport's endpoint id is derived from the key passed to `GossipTransport::start` (`ffi/src/link.rs:108`, `ports/transport-iroh/src/transport.rs:189-190`) |
| V16 | A camper who is not a member is carried on a byte budget, then dropped | croft-stack `camp.rs:284-293` (`is_member` gives `Sponsorship::Unlimited`, otherwise `Sponsorship::introduction()`); `sponsorship.rs:33` (`INTRODUCTION_BUDGET_BYTES = 256 * 1024`), `:13-17` (a placeholder, "not to deploy as a product promise"), `:27` ("a byte allowance, then a clean drop") |
| V17 | CISS forbids, under test, the combination the meer's queue is specified as | The true-up's owner decision 27 (`:108`) puts owner-declared retention "on the `queue` chain kind" with erasure a MUST. CISS `src/kind_spec.rs:150-156`: `Chain` retention with `Erasable` erasure is "self-contradictory"; the test at `:218-221` asserts it |
| V18 | Nothing a peer is handed today can carry a relay, and nothing the social transport exposes can show one | `ports/transport-iroh/src/transport.rs:280-296`: `dial_card()` keeps `TransportAddr::Ip` and drops every other address (`_ => None`); `:79-84` (`DialCard.addrs` is "`ip:port`. Never relay URLs"); `:424-429` (a card address that does not parse as a socket address is refused, `BadDialCard`); `ffi/src/link.rs:27-32` (the FFI record, "Never a relay URL"); `ports/transport-iroh/src/pairing.rs:39` (`BLOB_VERSION = 2`, pinned by `tests/pairing_pins.rs`). The public methods of `GossipTransport` are `start`, `dial_card`, `add_peer`, `neighbour_count`, `wait_for_peer`, `broadcast`, `next_artifact`, `endpoint_id_short` and `shutdown` (`grep -n 'pub fn' transport.rs`): none returns the endpoint's own address set or its relay state. The calling port does read relay state from the endpoint (`ports/call-transport-iroh/src/endpoint.rs:112`, `:300-309`, `home_relay_status()` and `online()`) |
| V19 | croft `main` has no branch protection and the repository has no rulesets | `gh api repos/CroftCommunity/croft/branches/main/protection` returns 404 "Branch not protected"; `gh api repos/CroftCommunity/croft/rulesets` returns `[]` (2026-12-21). The release-path plan's V3 records the same |
| V20 | Three profile rows already speak for helpers | discovery `beta/drystone-spec/implementation-profile.md:130` (Sealing ON, "Mode-1 deployment: non-member carriers exist"), `:133` (Deployment mode), `:135` (Retention, "≥ the liveness window") |
| V21 | croft's enforcement matrix has no social rows | `grep -ci social docs/ENFORCEMENT-SCENARIOS.md` returns 0 |

Not observed live, carried as risks: an enforcing relay refusing a social-transport attach; a
relayed chat reaching the byte budget of V16; a meer erasing at its window; FCM downgrading a
high-priority message.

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
- `ports/transport-iroh/tests/loopback_gossip.rs:170-173` — the doc comment says the test
  asserts that no address the endpoint publishes can be relay-shaped; it asserts that of the
  dial card only (V18). Reworded in M5.1c, when the endpoint-level check lands beside it.
- `ports/transport-iroh/src/transport.rs:79-84` and `ffi/src/link.rs:27-32` — "Never relay
  URLs" on the dial card, in the port and in the FFI record. They stay true if D1 keeps the
  relay out of the card and become wrong if D1 puts it in; either way M5.1g states which, in
  the same commit as the change.
- `ports/transport-iroh/src/pairing.rs:39` and `tests/pairing_pins.rs` — only if D1 changes
  what the pairing code carries: the version and its pins move in M5.1g, and the family's wire
  register (`WIRE-REGISTER.md`, named by the delivery-engine and identity-and-pairing plans and
  not yet written) gains the row.
- `docs/ENFORCEMENT-SCENARIOS.md` — the social app's first relay refusals arrive in M5.1b and
  M5.1d (no proof, an unbound endpoint, a refused attach). The parent's M0.7 item 4 has the
  rows "written by the tasks that add each refusal"; whether they join the calling matrix or a
  social one is decided by delivery-engine D10 and identity-and-pairing D7, not here. M5.1b
  writes its rows where those two put them; croft-stack's matrix gains rows only if open
  question 1 is answered with a new proof kind, and that is croft-stack's work.
- `docs/PLATFORM-POSTURE.md:86-96` — the push section gains the measured result or a line that
  the measurement was not run; M5.5.
- `CHANGELOG.md` `[Unreleased]` — one entry per task that changes what a person can do (M5.1d,
  M5.2c, M5.5); cut at M5.4.
- discovery `beta/drystone-spec/implementation-profile.md` — one row per helper; M5.3. Three
  rows already speak for helpers (V20: Sealing at `:130`, Deployment mode at `:133`, Retention
  at `:135`), so M5.3 amends as well as adds. The file is reshaped earlier by the
  spec-proposals plan (M0.4, whose open question 12 asks whether its two-column split replaces
  the Deployment-row correction of the true-up); the row shape is discovery task D6.
- croft `HARNESS.md` (created by the test-rig plan) — helper-on variants listed beside the
  helpers-off library; M5.1e and M5.2d.
- `ops/RUNBOOK-s2-two-device-sealed-chat.md` — gains the dated entry for the relay cellular leg
  (carrier, date, path observed); M5.1f. The no-relay leg's entry is the delivery-engine plan's
  (M4.4).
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
  secrets. From MH.6 on, the all-helpers-off library runs as a further job, `helpers-off`, on
  every pull request. What is true of all these jobs today: they run and report; croft `main`
  has no branch protection and no ruleset (V19), so GitHub does not stop a merge while a job is
  red. Until that changes, a red job holds a merge only because the person or session merging
  reads the checks first, and every "green on the PR" in this plan means read before the merge
  command, on the commit being merged. Whether `main` gets required checks is the owner's (open
  question 12), and this plan does not decide it.
- **Device runs.** A `testbed--<resource>` claim and a seat in the device queue
  (`bash .claude/bin/device-queue.sh --have samsung`) before any phone run; re-sign-in is step 0
  only if the helper needs an account (open question 1). M5.1f needs the Pixel, which is
  borrowed and is the only cellular device; a device tag in this plan is written bare, never
  inside a code span, because the queue's parser skips a tag that follows a backtick. Every
  part with a phone step carries its tag on the first line of its bullet: M5.1b, M5.1d, M5.1e,
  M5.1f, M5.2d, M5.4 and M5.5 (the parent's M0.7 item 5 left these to this pass).
- **Production.** M5.1 attaches a new kind of client to `relay.croft.ing:8443`, which runs
  under enforce. Nothing in this plan changes the relay or its admission; if open question 1 is
  answered with a new proof kind, that is croft-stack work with its own staging-first run. A
  staging run proves less than it looks: the admission source describes the local-key proof as
  the dev and staging one (V15), so a pass earned on staging shows the transport attaching
  under enforce and does not show the production proof being accepted. The production proof is
  seen only on production, with the admit's journal line read back. Which proof staging is
  configured for today is read by D2, not assumed here.
- **Releases.** `croft-social-v0.4.0` through the release path's workflow (M0.5), from CI. The
  release-path plan's dry-run tag goes first, in its form
  `croft-social-dry-v<versionName>-rc.<N>` (here `croft-social-dry-v0.4.0-rc.<N>`, N counting up,
  never reused), and is deleted after; the real tag is pushed only when the dry run is green.
- **Rollback.** Each helper is a setting that is off by default; turning it off restores the
  no-helper path, which the helpers-off gate proves on every change. A bad release is superseded
  by a new tag, never replaced in place.
- **Calendar.** None of its own. It is the last milestone of the parent's order.

## Concurrency Map

All tasks sequential: each helper's variants are added to the scenario library the previous task
left green, and M5.2's selector change reads what M5.1's setting wrote. M5.1g (how a peer
learns the relay) runs after M5.1c and before M5.1d, out of letter order, because the letter was
the next free one when Pass 2 added it and the setting cannot be honest before a second peer
can use it. M5.1f (the relay cellular
leg) follows M5.1e because it is run on the build and the phones M5.1e proved, and it comes
before M5.2 because M5.3 needs its result and the Pixel is borrowed. M5.5 is independent of
M5.2 and M5.3 in files, but it shares the phones and the device queue, so it is not run beside
them.

### M5 — Helpers on, base case still passing

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** Relay, then meer, each declared and removable; a user may prefer them for everything;
the all-off run passes after each is added.

**Grounding.**
- HAVE: the relay live on production under enforce for calling (`relay.croft.ing:8443`,
  croft-stack); `call-transport-iroh` attaches to it; the social transport has relay disabled by
  construction. The relay's admission takes two proof kinds, and the production one needs both
  an atproto proof and a published endpoint record (V15); a camper who is not a member is
  carried for 256 KiB and then dropped, a figure its own source calls a placeholder (V16). So
  the Goal's "a user may prefer them for everything" holds for the relay only for a member, or
  with a different budget: for anyone else a chat that stays relayed stops at the budget. That
  is part of open question 1, and until it is answered the relay is described on screen and in
  the profile as a meeting point, not a carriage. The meer is designed as a CISS custodian-queue mode (owner decision 2026-08-07),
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
    card filter at 280-296, the card parser at 424-429), `ports/transport-iroh/src/pairing.rs`
    and `tests/pairing_pins.rs`, `ffi/src/link.rs:27-32`, `tests/two_relay_modes.rs`,
    `tests/loopback_gossip.rs:170-191`, `docs/adr/0004-call-transport-port.md`, how the calling
    port reads relay state from its endpoint (`ports/call-transport-iroh/src/endpoint.rs:112`,
    `:300-309`), and the transport seam MH.3 left.
  - **Success criteria:** the ADR draft names, in order: (1) one construction (a second
    constructor, a sibling port, or a parameter of the seam) and the type that carries the
    choice. (2) The signal that proves the default path has no relay, read from the endpoint
    and not from the dial card. No existing test is that proof: both tests of V2 read
    `dial_card()`, which drops every non-IP address (V18), so they stay green with a relay
    attached. The draft names the accessor (none exists on `GossipTransport` today, V18), and
    the check is seen red once with a relay forced on before it is trusted. (3) How a second
    peer learns the relay: the relay address carried in the card and the pairing code (a wire
    change: `pairing.rs`, its version, its pins, the FFI record), or both peers holding the
    same relay by setting and dialling by endpoint id through it (no wire change), with what a
    person who is already paired has to do after switching the setting on. (4) What a peer on
    the default path does with a card or a dial that names a relay it will not use.
  - **Disposition:** throwaway (notes go into the ADR).
- [ ] **D2: What proof does the relay's admission accept for a camping pass, and can the social
  app present one?**
  - **Probe:** read croft-stack's admit service (the `/campToken` handler and its proof seam,
    `relay/source/crates/croft-relay-admit/src/camp.rs`, and `sponsorship.rs`), the staging and
    production admit configuration in croft-stack's converge (which proof kinds each is
    configured for; locations only, never values), `ports/call-session/src/admit.rs:21-30`,
    `ffi/src/rules.rs:163-189`, and the identity M3.1 built. Read-only; no request is sent to
    production.
  - **Success criteria:** the proof kinds the admit accepts at M5 start, by name (two today,
    V15), and for each whether the social app as built can produce it; for the atproto kind,
    what publishing the social endpoint id under a person's account would require (the record
    is connect's contract, a claimed surface; the account state is the session-state plan's
    `core/account-core`, accepted and not built) and what it would make public; what a
    non-member's budget is at that date and what the relay does when it is spent (V16), read
    from source; which proof staging is configured for, so M5.1b's staging step says which half
    it proves. Failure behaviour of the admit for an unknown proof (refused at parse today,
    V15) is read from source and marked "not observed live".
  - **Disposition:** throwaway. Feeds open question 1.
- [ ] **D3: Where do a helper setting, a helper-on scenario and a helper status land in the code
  as built at M5 start?**
  - **Probe:** read, as built: the settings place from the social-app plan (A5a made it; the
    helper surfaces are A5b's two parts, see M5.1d), `croft-peer` (M2.2), the FFI object the app
    calls to start a transport (today `ffi/src/link.rs:108`), and whatever the app as built
    reads to say how a peer is reached. Every one of these is built by an earlier plan and does
    not exist today (V6), so this task has no file to open until M4.7 has shipped; it is a
    trace of code other plans will have written, and it says so.
  - **Success criteria:** for M5.1d, M5.1g, M5.2b and M5.2c, a write-set of named files, three
    at most each, and the name of each wiring test; a task whose honest write-set is larger is
    split again. And the path signal: where the app reads, per peer and per message, whether
    the path in use is direct or through the relay. M5.1d's screen and M5.1f's measurement both
    read it, and no task of any plan in the family builds one today (the phrase occurs in this
    plan alone). If it does not exist at M5 start, building it is part of M5.1d and counts in
    that part's write-set.
  - **Disposition:** throwaway.
- [ ] **D7: What can the rig as built do for a helper-on run, and who turns the helpers-off
  switch?** Split from D3 in Pass 2: D3 traces app code, this traces the rig.
  - **Probe:** read, as built: the scenario library and the `helpers-off` job from the test-rig
    plan (MH.6: `harness/tests/library.rs`, `.github/workflows/ci.yml`), that plan's partition
    block (MH.4), its answer to its own open question 5 (what the job asserts before any helper
    exists), the must-catch fixture the delivery-engine plan's M1 added for "the queue waits on
    a helper", and croft `HARNESS.md`.
  - **Success criteria:** (1) how the rig gives two T2 peers no direct path to each other while
    a relay stays reachable (the test-rig plan's T2 is several copies on one host, and MH.4
    waits on that plan's own open question about a root command); (2) which relay a T2 run
    attaches to (never production from CI); (3) whether the scenario language can express a
    modelled holder for a meer at T1; (4) the helper switch: the test-rig plan hands it to this
    milestone ("the helper switch it turns by the helpers plan's M5"), so this task names the
    file and the line where "every helper off" is set for the library run, and the fixture that
    must turn the job red; (5) for M5.1e, M5.2d and M5.3's check, a write-set of named files,
    three at most each, and how M5.3's check reads a discovery file and a croft list in one
    run.
  - **Disposition:** throwaway.
- [ ] **D4: Is every piece the meer needs outside croft built and tested?**
  - **Probe:** read CISS `docs/plans/2026-08-24-1-plan-meer-custodian-queue.md` (status, and its
    two owner questions), CISS `src/` for a queue kind, a custodial write path, object DELETE
    with retention and a `GroupInfo` channel, and croft-stack's converge for a meer service
    (T-C-1). The list is the true-up's rows at `:1240-1241`. Three items the true-up's rows do
    not name are read as well: (a) `src/kind_spec.rs`, where a chain kind that offers erasure
    is refused as inconsistent under test today (V17), against decision 27's erasable `queue`
    chain kind; (b) what account a person presents to drain a queue (the CISS plan, `:33-39`:
    per-DID queues by default, and the drain "authorizes on CISS account identity"), against a
    social app that has no account of any kind (V6); (c) what a meer returns to the author's
    device when it accepts a message, and whether an author's device can later ask "is it still
    there" (decision 27 gives a returning member a binary presence; it does not say an author
    may ask).
  - **Success criteria:** each item is present with a named test that exercises it, or M5.2
    stays gated and the missing items are listed in the Execution Log. For (a): how CISS as
    built reconciles erasure with the chain invariant, by file and test. For (b): the identity
    the drain accepts and whether the social app as built holds one. For (c): the accept
    receipt by name, and yes or no on the author's presence read, since M5.2c's status rests on
    them.
  - **Disposition:** throwaway.
- [ ] **D5: Where does the delivery engine decide whom to offer a held message to?**
  - **Probe:** read the queue and the technique selector as built by M1.3, M1.13 and M1.14 (the
    delivery-engine plan names `local.rs`), and the status vocabulary as landed by M0.1.
  - **Success criteria:** the function a meer offer plugs into, the status value for helper
    custody as the code spells it, and confirmation that the value set includes it; whose
    declaration the selector reads (decision 27: the recipient's for a personal inbox, the
    group's governance value for a group queue) and by what record an author's device learns
    that a recipient has declared a meer before the recipient goes absent; and where the
    author's own clock is compared with a declared window (M0.1's `lapsed` does this for the
    author's own hold).
  - **Disposition:** throwaway.
- [ ] **D6: What shape is a profile row after M0.4?**
  - **Probe:** read discovery `beta/drystone-spec/implementation-profile.md` as it stands at M5
    start (today three rows speak for helpers, V20: Sealing at `:130`, Deployment mode at
    `:133`, Retention at `:135`), the true-up's rewrites of the Deployment and Retention rows
    (its decisions 28 and 27), and the spec-proposals plan's answer to its open question 12.
  - **Success criteria:** the columns a per-helper row must fill, the names of the rows that
    exist, and for each existing row whether M5.3 amends it or leaves it.
  - **Disposition:** throwaway.

**Tasks.**
- [ ] **M5.1 Relay as a declared option in the social app.** *Probe:* an ADR first: the social
  transport guards by construction that "nothing in src/ may construct a relay-attaching
  endpoint" (`ports/transport-iroh/Cargo.toml:50-54`), and `RelayMode::Custom` reverses it. The
  camping pass needs an identity the social app cannot obtain today (no atproto identity); that
  is a named prerequisite. A setting; B0/B+1 across two networks, at T2 and then on phones.
  *Success:* helper-on variants pass BESIDE the helpers-off gate (MH.6), which stays green.
  *Gates:* M4.7; the ADR; the pass prerequisite. Split into seven lettered parts: five because its
  honest write-set is far more than three files; a sixth, M5.1f, that arrived from the
  delivery-engine plan's M4.4 by the owner's answer to open question 7; and a seventh, M5.1g,
  added in Pass 2 for how a second peer learns the relay, which runs between M5.1c and M5.1d:
  - [ ] **M5.1a The ADR.** Produces a document and no code.
    **Call chain:** none (a decision record). **Wiring test:** none; the check that the record
    is connected is that M5.1c's code comment and commit cite it by number.
    **Depends on:** M4.7; D1; open question 2. **Write-set:**
    one new file under `docs/adr/`, `relay-in-the-social-transport`, taking the next free number
    at write time (V7). **Risks:** the ADR is written to permit
    the change it precedes; it must state what the default path still guarantees and which test
    proves it, and that test is a new one read from the endpoint, because the two that exist
    read the dial card and cannot fail (V2, V18). **Done when:** behavioural: a reader can say
    which code may construct a relay-attaching endpoint and which may not, how a second peer
    learns the relay, and what signal shows the default path has none; verification: the file is on main, accepted by
    the owner, before any M5.1c commit. **Validation:** narrow (review by the owner; the adr
    agent records it).
  - [ ] **M5.1b The pass prerequisite.** [device: android] How a social-app user is admitted
    by an enforcing relay. **Call chain / Wiring test / Write-set:** not answerable today; they
    depend on open question 1 and D2. If the answer is a new proof kind, the server half is
    croft-stack's work and this part shrinks to the client half. Whatever the answer, the
    write-set includes the enforcement-matrix rows for the refusals this part adds (no proof,
    an unbound endpoint, a proof the admit does not know), in the file delivery-engine D10 and
    identity-and-pairing D7 name (Documentation Impact). **Depends on:** D2; open question 1;
    M3.1; delivery-engine D10 and identity-and-pairing D7 for where the matrix rows go.
    **Risks:** an identity added for the relay becomes required for the app; the base case must
    still need none. The atproto proof is more than a sign-in: it publishes the social
    endpoint id under the person's account, where today a peer is learned only from a carried
    pairing code (V15); that is a privacy cost the owner weighs in open question 1, not one
    this part accepts on its own. A pass for a non-member carries 256 KiB (V16): a chat that
    stays relayed stops there, so this part's screen wording cannot promise carriage.
    **Done when:** behavioural: the social app, with the relay setting on, holds a pass the
    production relay admits, and with the setting off asks for nothing; each refusal the admit
    can return is shown in words and has its matrix row; verification: named after D2.
    **Validation:** broad. Staging first, for what staging can show (the transport attaching
    under enforce, and the refusal words); then production, where alone the production proof is
    seen accepted, with the admit's journal line read back (Delivery shape, Production).
  - [ ] **M5.1c The transport change.** **Call chain:** `ffi/src/link.rs:108`
    `GossipTransport::start` (today) → the construction D1 names → an endpoint bound with a
    relay map only when asked. **Wiring test:** named by D1. It starts the transport through
    the FFI-facing entry point twice and reads the endpoint-level signal D1 names (the
    endpoint's own relay state, not the dial card): with the option on, the endpoint reports a
    relay; with it off, the endpoint reports none. The off half is the guard on the default
    path, and it is seen red once, with a relay forced on in a throwaway edit, before it is
    trusted. The existing `no_address_this_transport_offers_is_relay_shaped` is not that guard
    and is no longer cited as one: it reads a card that drops every non-IP address (V18), so it
    is green with or without a relay. It stays, as a check on the card, with its doc comment
    corrected.
    **Depends on:** M5.1a. **Write-set:** `ports/transport-iroh/src/transport.rs` (the
    construction and the accessor for the signal), one test file under
    `ports/transport-iroh/tests/`, `ports/transport-iroh/Cargo.toml` (the comment), with the
    doc rewordings in Documentation Impact (the two of Pass 1 and the `loopback_gossip` doc
    comment) riding as part of the same atomic statement of the rule; if D1 chooses a sibling
    port the write-set is re-drawn. What a second peer is handed is not in this part; it is
    M5.1g. **Risks:** the default path silently gaining a relay, which before this part no test
    would notice; iroh's discovery preset coming along with the relay map.
    **Done when:** behavioural: a peer started with the option attaches to the relay and its
    endpoint says so, and a peer started without it contacts no relay; verification: named by
    D1, run under `make gate`, with the red run of the off half recorded in the Execution Log.
    Reaching a peer on another network is M5.1g's and M5.1e's to show, not this part's.
    **Validation:** moderate.
  - [ ] **M5.1g How a second peer learns the relay.** Added in Pass 2; runs after M5.1c and
    before M5.1d. Today a peer is learned only from a carried card, the card holds IP addresses
    only and refuses anything else, and the pairing code is versioned wire (V18). So a relay
    the first peer attached to is unknown to the second until something carries it or both
    hold it.
    **Call chain:** `ffi/src/link.rs` (the `DialCard` record and the call that adds a peer) →
    `GossipTransport::add_peer` (`ports/transport-iroh/src/transport.rs:308`) → the dial, with
    the relay D1's answer (3) supplies. **Wiring test:** named by D1. Its shape: two transports
    started through the FFI-facing entry point with the option on and no usable IP address for
    each other; one is given what a person would carry (the card as D1 shapes it); they become
    neighbours. And its counterpart: a transport on the default path given the same thing
    refuses or ignores the relay in words and attaches to nothing (the endpoint signal of
    M5.1c). **Depends on:** M5.1c; D1; open question 2 (whose relay, since a person's own relay
    has to travel and ours need not). **Write-set:** D1 decides between two. If the relay
    travels in the card: `ports/transport-iroh/src/pairing.rs` with `tests/pairing_pins.rs`
    (the version and its pins, one unit), `ports/transport-iroh/src/transport.rs` (the card and
    its parser), `ffi/src/link.rs` (the record and its doc); the wire register's row goes with
    the pins. If both peers hold the relay by setting: `ports/transport-iroh/src/transport.rs`
    and one test file. A third shape is re-drawn by D1 and logged. **Risks:** a wire change
    that an older build reads as a broken pairing code (the version check refuses it; the
    refusal must say why in words); people already paired gaining nothing from the switch
    until they pair again, with nothing on screen saying so; a default-path peer dialling a
    relay because a card named one. **Done when:** behavioural: with the option on at both
    ends, two peers that cannot reach each other directly become neighbours, and a person who
    was already paired is told what, if anything, they must do; a default-path peer handed the
    same thing contacts no relay; verification: named by D1, under `make gate`.
    **Validation:** moderate.
  - [ ] **M5.1d The setting.** [device: android] One setting, named for what it is, off by
    default, crossing the FFI to M5.1c and M5.1g, with the live signals the screen reads: that
    the relay admitted this device, and per peer whether the path in use is direct or through
    the relay (the path signal; D3 says whether one exists, and if none does it is built
    here). **Call chain / Wiring test / Write-set:** D3 (no settings surface exists
    today, V6). *Who writes `android/social`:* the social-app plan owns layout, wording and
    composables. The sibling task owns the engine call, the FFI surface and the journey test.
    Where both touch one Kotlin file, the sibling's wiring lands first and the social-app task
    follows. Here the sibling is this part and the social-app task is the relay part of
    A5b. A5b as written today is one task that depends on both this part and M5.2c, and that
    makes a cycle (M5.1e waits on A5b, A5b on M5.2c, M5.2c on M5.2b, M5.2b on M5.1e). This
    plan's side of the fix, by its own part ids: the relay part of A5b (the relay setting's
    screen) depends on M5.1d and on nothing later, and is done before M5.1e's phone run; the
    meer part of A5b (the meer setting and the status beside a message) depends on M5.2c, and
    is done before M5.2d's phone run and before M5.4. The split and its ids are the social-app
    plan's to write; that plan already expected A5b's write-set to be "two parts (the relay
    setting; the meer setting and its status)". Confirmed by the main session against the
    social-app plan as committed (2026-12-21): the relay part is **A5b-i** (after M5.1d, before
    M5.1e) and the meer part is **A5b-ii** (after M5.2c). Where this plan says "the relay part"
    and "the meer part" of A5b, those are the ids.
    **Depends on:** M5.1b, M5.1c, M5.1g; the relay part of social-app A5b follows this part's
    wiring and both are done before M5.1e's phone run. **Risks:** a stored "relay on"
    rendered as "relay in use"; the screen must read a live signal (croft `CLAUDE.md`, the
    claiming rule); "admitted" read as "this person is reachable", when the other person may
    have the relay off. **Done when:** behavioural: a person turns the relay on and the screen
    says whether the relay admitted this device and, per peer, whether there is a path and of
    which kind; turns it off and the device stops attaching, read from the endpoint signal of
    M5.1c; verification: named by D3, through the app's entry point. **Validation:** moderate (on the
    emulator, then one phone).
  - [ ] **M5.1e Helper-on variants and the phone run.** [device: android x2] B0 and B+1 across
    two networks with the relay on, at T2, added beside the helpers-off library; then on the
    two phones. "Across two
    networks" is a fact of the phone run only: the test-rig plan's T2 is several copies on one
    host and provides no second network, so the T2 variant is "two peers with the direct path
    blocked and the relay reachable", which needs that plan's MH.4 block (D7 says how).
    *Tier (plan decision 31):* T2 and phones; not at T1, with the reason stated: T1 runs the
    session over a scripted link with no endpoint, so nothing can attach to a relay there, and
    a relayed link at T1 is indistinguishable from a link that is up.
    Three things are added to the two variants. (1) A mixed variant: one peer with the relay on
    and one with it off. The peer with it on is admitted and has no path to the other, and its
    screen says both; the peer with it off attaches to nothing and is unchanged. (2) An
    on-then-off rung, at T2 and on the phones: with the relay turned on and then off again, the
    base case (B0) passes as it did before the relay was ever on, which is what Rollback
    claims. (3) The must-catch for the helpers-off job. The test-rig plan's MH.6 says its own
    red run "does not prove that a helper dependency is caught" and hands the helper switch to
    this milestone. So this part sets the switch (the place D7 names) and watches the
    `helpers-off` job go red, through a pushed PR on a throwaway branch, on a change that
    leaves the relay on for the default path; `main` stays green. Both run URLs go in the
    Execution Log.
    **Call chain / Wiring test / Write-set:** D7, the helper switch and its fixture included.
    **Depends on:** M5.1d; the relay part of social-app A5b; MH.6; MH.4; D7. **Risks:** the
    variant replaces a helpers-off scenario instead of joining it; a relayed pass hides a broken
    direct path; a T2 variant with the direct path blocked sends every byte through the relay,
    so a run against a relay that budgets a non-member (V16) stops at 256 KiB, and the relay
    D7 names for T2 has to be one that does not, or the variant keeps under it and says so.
    **Done when:** behavioural: the two variants, the mixed variant and the on-then-off rung
    pass, the `helpers-off` job is green on the same commit, and that job has been seen red on
    a relay left on; verification: the rig command D7 names, plus the pushed PRs in which the
    `helpers-off` job is seen to run green and to run red. **Validation:** broad (two phones on
    two networks; the relay journal read for the attach line). The second network of the phone
    run is named at the run; if it is the Pixel's mobile data, the run needs the Pixel as
    M5.1f does and the two are run in one borrowing. *Evidence:* stated at the run, in A.9
    terms.
  - [ ] **M5.1f The cellular leg with our relay as a meeting point only (plan decision 20).** [device: android=pixel]
    Moved here from the delivery-engine plan's M4.4, where it was leg 2. A measurement, not a
    feature; it adds no code. *Probe:* Pixel on LTE, Samsung on Wi-Fi, the relay setting of
    M5.1d on, on both phones: our relay as a meeting point only, messages direct. n0's discovery
    service is not tested.
    *Success:* the measurement is recorded with carrier and date: whether the two phones found
    a path, and whether the messages then went direct or stayed on the relay (read from the
    app's live path signal and the relay journal, never from the stored setting);
    `Measured (rung A, one carrier)`. The other leg (no helper; expected: no path) stays in the
    delivery-engine plan's M4.4 and is not re-run here; the two results are read side by side
    in M5.3. *Tier (plan decision 31):* phones only; not at T1 or T2, with the reason stated:
    the thing measured is one carrier's NAT, which no rig tier models.
    The same run also records what the screen says when no path is found with the relay on:
    the social-app plan's A5b-i draws that sentence before this run, and this run is where it is
    confirmed on LTE (the run depends on the screen; the screen does not wait on the run).
    *How each result is read.* The run sends a fixed number of messages each way and waits a
    fixed time for the path to become direct; both figures are written in the runbook entry
    before the run, not after. Five results are possible, and each has its row and its
    consequence:
    (1) not admitted (the admit's journal shows a refusal, or no attach line): the leg was not
    run; it is recorded as "not run, refused" with the refusal word, never as "no path", and
    M5.1b is reopened.
    (2) admitted, no path: recorded as measured; the relay's profile row says a meeting point
    did not give a path on this carrier.
    (3) admitted, path became direct: recorded as measured, with how long it took; the profile
    row says meeting point only.
    (4) admitted, stayed relayed: recorded as measured, with the byte count sent. This is not
    "meeting point only", and the profile row may not say it is. For a non-member the relay
    drops at 256 KiB (V16); whether the run reached that, and what the screen said when it did,
    is recorded.
    (5) mixed (some messages direct, some relayed): recorded per message, as (3) and (4).
    None of the five blocks `croft-social-v0.4.0` by itself: the release carries the setting
    with a row that says what was measured. Result (4) or (5) is put to the owner with open
    question 1 before M5.3 writes the row, because what a relayed chat is allowed to cost is
    part of that question.
    **Call chain:** none new; the run drives the path M5.1b to M5.1d built, through the app.
    **Wiring test:** none (a measurement; Discovery Exemption). The check that the result is
    connected is that M5.3's profile row for the relay cites this runbook entry by date.
    **Depends on:** M5.1e (the relay-on build, proven on the two phones); M5.1d's path signal
    (D3), without which "direct" and "relayed" cannot be told apart; the Pixel (borrowed,
    the only cellular device); both `testbed--` claims and a seat in the device queue; the
    delivery-engine plan's M4.4 recorded first, so the no-helper result on the same carrier is
    there to read beside this one (an ordering preference, not a code dependency).
    **Write-set:** `ops/RUNBOOK-s2-two-device-sealed-chat.md` (the dated entry). The profile row
    is M5.3's. **Risks:** a result that reads "direct" because both phones had quietly joined
    one Wi-Fi (the Pixel's Wi-Fi is turned off and its interface address recorded); messages
    that stay relayed being recorded as "direct" (the path signal is read per message); a refused
    attach recorded as the carrier's doing (result 1 above; the journal is read first); a
    relayed chat cut off at the budget and read as a lost path (V16); one
    carrier on one day read as a general fact (the tag says one carrier); the Pixel not
    available when M5.1e finishes, in which case this part waits and M5.2 may proceed, but
    M5.3 may not. **Done when:** behavioural: the leg is recorded with carrier, date, the
    Pixel's address kind and the path observed; verification: the runbook entry, and the relay
    journal's attach line for both devices at the recorded time. **Validation:** broad;
    `Measured (rung A, one carrier)`. *Disposition:* the result stays; nothing ships from it.
- [ ] **M5.2 Meer as a declared option.** *Probe:* CISS `queue` kind with owner-declared retention
  (MUST) and manifest release (MAY); the selector offers to the meer when declared; dial-home
  pull; missed-mail service level declared and shown. A meer necessarily holds sealed bytes and
  inherits their limits (the contrast with plan decision 15, which keeps sealed bytes out of the
  phone's own queue; a meer is not a member, so sealed bytes are all it can hold); the spec states them. Status on the author's screen
  is `held by <helper>`, never delivered, and never past the helper's declared window (M5.2c).
  *Success:* B+8 at T2 and on the phones: one member
  uses the meer, others do not; a message held past the window is gone (storage checked) and
  the author's screen no longer says it is held; helpers-off gate green. *Gates:* M5.1; the items outside croft listed in the true-up
  (`:1240` croft-stack T-C-1; `:1241` CISS: custodial write, object DELETE with retention, the
  queue kind, the `GroupInfo` channel), each a gate, and the CISS plan's two open owner
  questions. Two more gates Pass 2 found, neither in the true-up's rows: an identity the
  meer's drain accepts, which the social app does not have (D4 item b; the second half of open
  question 1), and CISS's tested rule that a chain kind cannot offer erasure, which the
  erasable `queue` chain kind has to be reconciled with in CISS before "gone, storage checked"
  can be true (V17, D4 item a). Split into four lettered parts:
  - [ ] **M5.2a The outside gates confirmed.** Produces a record and no code: D4's result
    written into the Execution Log. **Depends on:** D4; open question 3; open question 1 (its
    meer half: what account a person presents to a meer). **Write-set:** this
    plan file. **Done when:** every item in D4, its items (a) to (c) included, is present with
    a test, or the task stops here. If it stops, M5.2b to M5.2d do not start, and whether
    `croft-social-v0.4.0` then ships with the relay alone is open question 10; this task does
    not decide it and records that the question was put. **Validation:** narrow.
  - [ ] **M5.2b The offer and the pull.** The selector offers a held message to the meer the
    recipient has declared, and a returning device pulls from its own meer. Whose declaration
    governs is the true-up's decision 27: the recipient's for a personal inbox (the CISS plan's
    default is a queue per person), the group's governance value for a group queue. An author
    who has declared a meer and writes to someone who has not gets no meer offer for that
    message. How the author's device learns of the recipient's declaration is D5's to find.
    **Call chain / Wiring test /
    Write-set:** D5 and D3. **Depends on:** M5.2a, M5.1e. **Risks:** the queue waiting on the
    meer. The helpers-off job is what catches this, and it has to be seen to: the
    delivery-engine plan's M1 adds the fixture and this part turns the switch for the meer (D7)
    and watches the `helpers-off` job go red, through a pushed PR on a throwaway branch, on a
    change that makes the queue wait on the meer. The meer learning group membership from
    what is presented at drain (the CISS plan authorizes on account identity, never MLS
    identity). A meer turned off while it holds copies, or while other people's devices still
    know of it: turning it off stops this device offering to it and pulling from it at once;
    copies it already holds stay until its declared window unless released, and whether "off"
    also releases them is open question 11. **Done when:** behavioural: with a meer declared
    by the recipient, a message to an absent member is taken by the meer and pulled on return;
    with none declared the path is unchanged; with the meer turned off again, nothing is
    offered or pulled and the screen says what is still held and until when; the `helpers-off`
    job has been seen red on a queue made to wait; verification: named by D5, plus the two
    pushed-PR run URLs in the Execution Log. **Validation:** broad.
  - [ ] **M5.2c The status and the screen.** `held by <helper>` on the author's screen, the
    declared retention window and the missed-mail service level shown. The status word is the
    spec-proposals plan's (M0.1 is the authority for the status words); `held by <helper>` is
    written here pending M0.1's walk and is replaced by whatever M0.1 lands. The same
    `android/social` rule as M5.1d applies: this part owns the engine call, the FFI surface and
    the journey test, and the meer part of social-app A5b owns the screen (the split is stated
    in M5.1d).
    *When the status starts and stops.* `held by <helper>` starts when the meer's accept
    receipt arrives (D4 item c names it), not when the offer is sent. It stops at the earlier
    of two things: the recipient's own device acknowledges, and the status becomes the
    delivered word of M0.1; or the meer's declared window passes by the author's own clock. A
    conforming meer has erased by then (decision 27, call 1), so the status may not go on
    saying `held by`. What it says instead is open question 9: M0.1's eight words have none
    for "a helper held it and the window closed", and its `lapsed` is defined for the author's
    own hold. Between accept and window the status rests on the receipt and the declared
    window, not on a live read of the meer: decision 27 (call 4) gives a meer no way to state
    history, and whether an author's device may ask "is it still there" is D4 item c. If it
    may not, a meer that accepts and then drops, or goes down, is not visible to the author
    before the window; the plan says so and does not hide it, and what the screen should
    claim in that stretch is the second half of open question 9.
    **Call chain / Wiring
    test / Write-set:** D3 and D5. **Depends on:** M5.2b, M0.1's vocabulary as landed; open
    question 9; D4 item c; the meer part of social-app A5b follows.
    **Risks:** helper custody rendered as delivery; custody rendered after the helper has
    erased, which is a stored fact shown as a live one (croft `CLAUDE.md`, the claiming rule).
    **Done when:** behavioural: the author sees
    `held by` and the helper's name, never "delivered", from the accept receipt until the
    recipient's own device acknowledges or the declared window passes by the author's clock,
    whichever is first, and after the window sees the status open question 9 settles;
    verification: named by D3, with a journey test that moves the clock past the window with
    no acknowledgement and reads the status. **Validation:** moderate.
  - [ ] **M5.2d B+8 at T2 and on the phones, and the window.** [device: android x2] One member
    uses the meer, others do not; a message held past the window is gone, checked in the meer's
    storage, and at that moment the author's screen is read too: it no longer says `held by`.
    A second rung turns the meer off after a message is held and re-runs the base case, as
    M5.1e does for the relay.
    *Tier (plan decision 31):* T2 and phones as written; at T1 only if the rig's scenario
    language can express a modelled holder (D7 answers; if it cannot, the stated reason is that
    a meer is a deployed service T1 has no actor for, and the need is handed to the test-rig
    plan as a named gap, not waved away).
    **Call chain / Wiring test / Write-set:** D7. **Depends on:** M5.2c; the meer part of
    social-app A5b before the phone run. **Risks:** "gone" read
    from the client and not from storage; "gone" from storage with the author's screen still
    saying held; a window too long to wait for (the wake-model clock of
    the rig, and a short declared window on the phones). A short window is only allowed where
    decision 27 allows it: a group queue's window is at least the group's liveness window, so
    the phone run uses a personal inbox with a short declared window, or a group whose liveness
    window is itself short, and says which. **Done when:** behavioural: as the
    Success above, the author's screen after the window and the off-then-base-case rung
    included; verification: the rig command D7 names, the storage read-back, and the screen
    read at the same moment.
    **Validation:** broad, with the external-write tier for anything written to a deployed meer.
- [ ] **M5.3 Profile rows per helper.** For relay, meer, discovery: what it gives, when it is
  needed, what the no-helper floor is. *Gates:* M5.2. Produces a document and no code.
  **Call chain:** none. **Wiring test:** a check that reads the profile. Discovery's build +
  broken-ref gate is not it: that gate follows references and never opens the helper rows, so
  it stays green with a row missing or naming a helper nothing offers. The check required here
  parses the helper rows of `implementation-profile.md` and fails when the set of helpers they
  name differs from the set the social app's helper settings offer; it is seen to fail once,
  with one row removed, before it is trusted. Its name, its file, and how it reads a discovery
  file and a croft list in one run (the two live in different repositories, and neither CI
  checks out the other today) are D7's to answer with D6; if no such check exists at M5 start,
  writing it is part of this task and counts in its write-set. The profile rows for the two
  cellular legs are written here and are not the spec-proposals plan's: the no-helper leg's
  evidence is the delivery-engine plan's M4.4, and the relay leg's is this plan's M5.1f.
  Three rows already speak for helpers (V20), so this task amends them as well as adding rows:
  D6 says which, and no helper fact is left stated twice with two values.
  **Depends on:** M5.2d (or open question 10, if the meer stopped at M5.2a); M5.1f; D6; D7;
  open question 4; the spec-proposals plan's open question 12, answered, since it decides the
  shape of the Deployment row this task amends; delivery-engine M4.4's recorded result
  for the no-helper leg.
  **Write-set:** discovery `beta/drystone-spec/implementation-profile.md` and its changelog (one
  unit); the profile-reading check, where D7 places it.
  **Risks:** a row for a helper nothing offers; a check that compares the profile with a list
  written for the check and not with what the app offers. **Done when:** behavioural: a reader
  finds, per helper, what it gives, when it is needed and the floor without it; verification:
  the profile-reading check green on the PR after it was seen red with a row removed, and
  discovery's gate green on the same PR. **Validation:** narrow.
- [ ] **M5.5 Push as a wake hint, measured (moved from the experiment set).** [device: android] *Probe:* only if
  the owner wants the number: high-priority FCM into a dozing phone; latency and downgrade rate.
  A new dependency and a large-provider helper, so it is declared, content-free and removable.
  *Gates:* the owner's go-ahead. A measurement, not a feature; nothing ships from it.
  **Call chain / Wiring test:** none (a probe; Discovery Exemption). **Depends on:** open
  question 5; the real-constraints plan's results, which are the dated "Measured" tables in
  `docs/PLATFORM-POSTURE.md` and say whether the question is still worth asking. **Write-set:**
  `docs/PLATFORM-POSTURE.md` alone: a dated "Measured" table of its own beside those, and the
  push section's line. The probe build lives on a throwaway branch, `claude/helpers-push-probe`, that is
  never opened as a pull request against `main` and is deleted when the table is written.
  **Risks:** the probe build's dependency reaching `main` or a
  release (V13 is the baseline to return to); a Google project and its key (locations only,
  never values) left standing after the number is in; a device registration token left valid
  on the provider's side; the probe app left installed on a phone. **Done when:** behavioural:
  latency and downgrade rate are recorded as
  `Measured`, with the phones and OS versions named, and the teardown is recorded line by
  line in the Execution Log: the branch deleted, the Google project deleted or its key
  revoked (by location), the probe app uninstalled from each phone, and the device registration tokens ended by the
  means the provider documents at that date (looked up then, not assumed here); verification: the dated
  table is in
  `docs/PLATFORM-POSTURE.md` on `main`, the dependency grep of V13 still returns 0 on `main`,
  and `git ls-remote --heads origin claude/helpers-push-probe` returns nothing. **Validation:** narrow.
  *Disposition:* throwaway.
- [ ] **M5.4 Release** `croft-social-v0.4.0`. [device: android x2] The release-path plan's dry-run tag first,
  `croft-social-dry-v0.4.0-rc.<N>` (its form is `croft-social-dry-v<versionName>-rc.<N>`),
  seen green and deleted; then the real tag. **Call chain:** a pushed tag → the release path's
  workflow (M0.5). **Wiring test:** the workflow's certificate-digest gate on the pushed tag,
  on the dry-run tag first.
  **Depends on:** M5.3; social-app A5b, both its parts (the helper screens are in the release; the relay part alone only if open question 10 is answered that way); M5.5 only if it ran. **Write-set:** `CHANGELOG.md`, the version file the
  release path names, `ops/RELEASING.md` if a step changed. **Risks:** a release that turns a
  helper on by default; a release cut while a check is red, which nothing but the person
  cutting it prevents today (V19, open question 12). **Done when:** behavioural: `croft-social-v0.4.0` installs from the
  release page on both phones over v0.3.0 with app data kept and every helper off; verification:
  the dry-run tag's workflow run, then the real tag's run and the digest match. **Validation:** broad.
- [ ] **M5.6 Close-out.** Outcome Summary; Status; deferred work filed where it belongs; the
  worktree removed; Discoveries, each answering "which pass should have caught this?".
  **Write-set:** this plan file; croft `TODO.md`; the parent's family table, where this plan's
  State cell is updated (a discovery PR).

**What we expect to learn or settle.** Whether the selector can be declared without the user
reading a protocol. What the meer's service level A–D looks like on a screen.

**Questions this milestone is expected to raise.** Push-to-wake through a helper versus the
principle (`PLATFORM-POSTURE.md:86-96`); recommendation: a hint only, declared, never a carriage.

**Exit.** B+8 at T2 and `Verified (rung A, two phones plus headless laptop peers)`; every helper
has a helpers-off run that passes on every change, and the `helpers-off` job has been seen red
once for each helper left on (M5.1e, M5.2b); the relay cellular leg recorded
(`Measured (rung A, one carrier)`, M5.1f); `croft-social-v0.4.0`. iOS: the owner said
"maybe our first stop after all this"; MR.8 states what iOS grants.

## Open Questions

1. **PHASE-GATED (M5.1b, and M5.2a for its meer half), owner.** How is a social-app user
   admitted by our enforcing relay: by signing in with an atproto account as the calling app
   does, by a new proof the admission service would have to learn (the persona root of M3.1),
   or not at all on our relay?
   Rationale: the pass today needs an atproto service-auth proof (V5) and the social app has no
   sign-in (V6); the answer decides whether M5.1 needs croft-stack work. What Pass 2 read in
   the admission source (V15, V16), so the options are weighed as they are: (a) the service
   takes two proof kinds today, the atproto one and a local key an operator configures per
   endpoint, which its source describes as the dev and staging one; an unknown proof is
   refused at parse. (b) The atproto option is more than a sign-in. The account must also
   publish this device's social endpoint id in its public records, or the pass is refused as
   unbound. That links a public account to a social device, where today a peer is learned
   only from a pairing code a person carries; the record belongs to connect's contract, and
   the account state to the session-state plan's `core/account-core`, accepted and not built.
   (c) A person who is not a member is carried for 256 KiB and then dropped, a figure the
   source calls a placeholder; so "prefer the relay for everything" is true only for a member
   or under a different budget, and who counts as a member for chat, and what a relayed chat
   may cost, are part of this question. The same question stands for the meer: its drain
   authorizes on a CISS account identity (the CISS plan, `:33-39`), and the social app has no
   account of any kind. What a persona root is
   and what it can sign is designed in the persona-identity plan (discovery
   `alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md`, tasks IF.1 to IF.8), which
   M3.1 is gated on; that plan asks nothing about relay admission, so this question stays here
   and stays open.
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
7. **ANSWERED 2026-12-21 (walk item P1-6), owner.** The question was a cycle: M5.1 gated on
   M4.7; M4.7 depends on M4.2 to M4.6; M4.4's second cellular leg needed a relay as a meeting
   point, which is the code M5.1c builds (not only M5.1a's ADR). Either that leg moved into
   this milestone, or M5.1a to M5.1c came forward ahead of M4.4. The four remaining walk items
   were put in one table with the reviewer's recommendation on each; the owner's answer,
   verbatim: "Accept all as recommended\"". The recommendation accepted for this item, as the
   ledger records it: "that leg moves into M5, beside the relay work. M4.4 keeps the leg that
   needs no relay; M4.7 no longer waits on M5." Applied: the leg is M5.1f, after M5.1e and
   before M5.2; M5.1 still gates on M4.7, and nothing in M4 depends on this plan.
8. **ANSWERED 2026-12-21 (walk item P1-1), owner.** What may start before the parent plan is
   ACCEPTED. The owner's answer, verbatim: "12", the option worded "looking may start, building
   waits: the witnessed run of today's app and the phone measurements that need no new probe
   app". Neither is in this plan, so every task here, D1 to D6 included, waits on ACCEPTED (and
   then on M4.7). The header's "Waits on" says so. (D7, split from D3 in Pass 2, waits the
   same way.)
9. **BLOCKING (for M5.2c; it does not hold M5.1), owner.** What does the author's screen say
   about a message a helper took, once the helper's declared window has passed and the
   recipient has not come back? Today the plan's status would go on saying
   `held by <helper>` for ever, after a conforming helper has erased the message. Two things
   are fixed by decisions already made and are not asked: the status may not keep claiming
   custody past the window (the true-up's decision 27, call 1, and the claiming rule), and the
   helper cannot be asked what happened (call 4). What is asked: (a) the words for "a helper
   held it and its window closed, not delivered", which M0.1's eight status words do not
   include (its `lapsed` is the author's own hold window; reusing it, adding a ninth word, or
   falling back to the author's own `held` are the choices, and the word is then M0.1's to
   land); (b) between accept and window the screen can know only "accepted, and kept until
   <time>", not that the helper still has it: is `held by <helper>` acceptable for that, or
   should the words say only what is known? Rationale: a status that outlives the thing it
   reports is the defect croft's claiming rule exists for, and the words a person sees are the
   owner's. Raised as a BLOCKER by Pass 2 (lens A).
10. **PHASE-GATED (M5.2a), owner.** If the meer's outside pieces are not built when the relay
   work is finished, may `croft-social-v0.4.0` ship with the relay alone and the meer's
   profile row reading "not offered", or does the release wait for the meer? Rationale: as
   written M5.4 waits on M5.3 and M5.3 on M5.2d, and the CISS plan schedules no build, so a
   finished relay setting could sit on `main` unreleased for as long as the meer takes.
11. **PHASE-GATED (M5.2b), owner.** When a person turns their meer off, are the copies it
   already holds released at once (the manifest release decision 27 allows as a MAY), or left
   until the declared window? Rationale: "removable" is this plan's promise for every helper;
   for the relay, off is immediate, and for a meer there is something left behind either way.
12. **ADVISORY here; one family-wide question, put to the owner by the main session.** croft
   `main` has no branch protection (V19), so no job in this plan, the `helpers-off` job
   included, can stop a merge by itself; today a red job holds a merge only if the person or
   session merging reads it. Should `main` get required checks, and if so which jobs?
   Rationale: the parent's promise that the base case "keeps passing" on every change rests
   on that job being read. The release-path plan carries the same fact as its Q3. This plan
   words its gates as what is true today and does not decide the question.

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
Decided by agent: the moved cellular leg is a sixth lettered part, M5.1f, and not a new
top-level id, because the owner's answer puts it "beside the relay work" and M5.1 is that work;
it sits after M5.1e because it needs the relay-on build proven on the phones, and no id was
renamed.
Decided by agent: M5.1f records into the S2 runbook, the file the delivery-engine plan's M4.4
records its leg in, because two legs of one decision read in one place.
Decided by agent: M5.3's wiring check is one that parses the profile's helper rows and is seen
red once; the broken-ref gate stays as a second verification only, because it never opens the
rows.
Decided by agent: M5.5 records into the "Measured" tables of `docs/PLATFORM-POSTURE.md` and
names no separate results file, because the real-constraints plan made those tables the one
citable home of its results.
Decided by agent (Pass 2): the guard on the default path is a new check read from the
endpoint and seen red once, and the two existing card tests are no longer cited as that guard,
because the card drops every non-IP address and so cannot show a relay (V18).
Decided by agent (Pass 2): how a second peer learns the relay is a seventh part, M5.1g, placed
between M5.1c and M5.1d, and not folded into M5.1c, because its honest write-set (pairing wire,
its pins, the card, the FFI record) would take M5.1c past three files; the letter g is used
because f was taken and no id is renamed.
Decided by agent (Pass 2): D3 is split; D7 carries the rig questions and the helper switch,
because the code trace and the rig trace read different plans' work and one task was carrying
both. M5.1e, M5.2d and M5.3's check cite D7.
Decided by agent (Pass 2): M5.1e and M5.2b each watch the `helpers-off` job go red through a
pushed PR, because the test-rig plan hands the helper switch to this milestone and its own red
run does not prove a helper dependency is caught.
Decided by agent (Pass 2): `held by <helper>` starts at the meer's accept receipt and stops at
the declared window by the author's clock, because decision 27 and the claiming rule leave no
other reading; the words shown after the window are not decided (open question 9).
Decided by agent (Pass 2): this plan names its side of the A5b cycle by its own part ids
(relay part after M5.1d and before M5.1e; meer part after M5.2c and before M5.2d's phone run
and M5.4) and leaves the split and its ids to the social-app plan, because that plan owns the
task.
Decided by agent (Pass 2): M5.1e gains a mixed-setting variant and an on-then-off rung, and
M5.2d an off rung, because Rollback claims "off restores the no-helper path" and nothing ran
it.
Decided by agent (Pass 2): M5.1f reads its result from a five-row table fixed before the run,
and none of the five blocks the release by itself, because a measurement with no reading rule
is decided after the fact.
Decided by agent (Pass 2): M5.5's probe lives on a throwaway branch that never becomes a pull
request, with a recorded teardown, because its write-set is one document and the build has to
live somewhere that cannot reach `main`.
Decided by agent (Pass 2): device tags are `android x2` for the two-phone runs (M5.1e, M5.2d,
M5.4), `android` for one-phone steps (M5.1b, M5.1d, M5.5) and `android=pixel` for M5.1f,
written bare on each bullet's first line, because the workspace test-bed rule puts the tag
there and names a device only when the check is about it.
Decided by agent: M5.1e is not run at T1, with the reason stated in the task; M5.2d's T1 run
depends on D7 (D3 before Pass 2 split it). Plan decision 31 asks for every rung at T1 and T2 or a stated reason.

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

### Pass 1: Gap-analysis step, walk answers applied — 2026-12-21
Run by a fresh agent applying the owner's recorded answers from the walk ledger
(`ROADMAP-DECISIONS.md`: "The Pass 1 walk: answers", "The Pass 1 walk: the last four items",
"Pass 2, carried items for other plans", and the two DRAFTED notes). No new decision is made
here beyond the "Decided by agent" lines. The gap-analysis step was re-run on the parts an
answer changed. Base: croft `origin/main` `a5a154f`, discovery `origin/main` `1c3be6b`; the work
is carried by croft PR 39 and discovery PR 89, both open. The family is twelve plans: the
parent, nine children, the people plan and the persona-identity plan.
Reverse search terms, with hits: `M5.1f` (0 files outside this one; the id is free);
`croft-social-dry-v` (release-path plan, and now this file); `Measured` tables (real-constraints
plan, its decision 22 and Exit, name `docs/PLATFORM-POSTURE.md` as the one home); `helpers` and
`M5.` in the people plan and the persona-identity plan (0 lines each); `relay` and `admi` in the
persona-identity plan (one line, V10 there, on a persona's device group, not relay admission);
`[device:` in this file before the change (0).
**Found:**
- P1-6: the cycle of open question 7 is answered; the relay-dependent cellular leg belongs here.
- P1-1: this plan's header did not name the parent's ACCEPTED among what it waits on.
- Carried item: M5.3's wiring test was the broken-ref gate, which does not read the profile.
- Carried item: M5.5 said "a results file beside MR's"; the citable home is the "Measured"
  tables in `docs/PLATFORM-POSTURE.md`.
- Carried item: M5.4 and Delivery shape named no dry-run tag.
- Carried item (device tags bare): this plan carried none; the moved leg brings the first.
- P1-2, P1-3: the ledger's lists of sibling changes for the people plan and the persona-identity
  plan do not name this plan. Open question 1 mentions the persona root, so it now names the
  persona-identity plan; it is not one of that plan's questions and stays open here.
- P1-5, P1-8, P1-9: nothing in this plan depends on M1's exit wording, on MH's invariants, or on
  phone data that is published; M5.1f and M5.5 record their own measured rows only.
- Stale base: croft `origin/main` was `97c41eb`; it is `a5a154f`, and the one file that differs
  is the social-app plan, so V1 to V14 stand as checked.
**Concurrency:**
- no changes — still one line, sequential; M5.1f is placed in it after M5.1e and before M5.2.
**Changed:**
- Header: Status; "Waits on" names the parent ACCEPTED with the owner's "12", and the cycle
  sentence is replaced by its settlement.
- New part M5.1f with full fields and a bare device tag; M5.1's split line, the Concurrency
  Map, Documentation Impact (the S2 runbook), Delivery shape (Device runs) and Exit agree.
- M5.3: the wiring check reads the profile and is seen red; Depends on gains M5.1f and D3; the
  cellular rows cite M4.4 for the no-helper leg and M5.1f for the relay leg.
- M5.5: write-set and verification use the "Measured" tables in `docs/PLATFORM-POSTURE.md`.
- M5.4 and Delivery shape (Releases): the dry-run tag form, run first.
- Open question 7 marked ANSWERED with the quote; open question 8 added, ANSWERED, for P1-1;
  open question 1 points at the persona-identity plan. Four "Decided by agent" lines added.
- Verified Assumptions: the base-moved note. Next pass: base, pull requests, open items, risks.
**Confirmed:**
- Dependencies are still acyclic. Within this plan: M5.1a → M5.1c; M5.1b and M5.1c → M5.1d → M5.1e → M5.1f; M5.2a to
  M5.2d after M5.1e; M5.3 after M5.2d and M5.1f; M5.4 after M5.3. Across plans: M5.1 gates on
  M4.7, and with the leg moved no M4 task depends on any task here (read in the ledger's
  answer; the delivery-engine plan's own text was being edited by its fork at the same time and
  still showed the old wording when this was written).
- Write-sets within three files: M5.1f one file; M5.5 one file; M5.3 the profile and its
  changelog as one unit plus the check; M5.4 unchanged.
- Nothing here depends on moved work: no task cites M1.5e, dormancy, re-entry, or an MH
  invariant; the only work that moved in relation to this plan moved into it.
- Not changed, and reported: M5.1e's phone run carries no device tag, as before; adding one was
  not among the recorded answers.

### Pass 2: Independent review — 2026-12-21
Reviewers: general-purpose, model fable passed explicitly, one per lens. Raw totals: A [1/7/5],
B [1/7/8], C [1/7/9]. Reports: `grounding/pass2/helpers-A.md`, `-B.md`, `-C.md` beside the
feature's worktree. The vetting was done by a fresh agent under the main session's brief
(`pass2-vet-brief.md`), not by the main session; every reviewer claim was re-opened in the
files before it entered the plan, and the main session spot-checks the result before
committing. Base at vetting: croft `origin/main` `a5a154f`, worktree HEAD `5f4a25a`; discovery
`origin/main` `1c3be6b`; croft-stack `96027e3` and CISS `7012c02` read from the shared
checkouts. Nothing was built or run; no request left the laptop except read-only `gh api`.
**Found (merged):**
- BLOCKER (A1). `held by <helper>` outlived the helper's erasure: M5.2c ended the status only
  at the recipient's acknowledgement, and M5.2d checked storage and not the screen. Re-checked:
  this plan's M5.2c and M5.2d as they stood; the true-up `:108` (calls 1 and 4); M0.1's list in
  the spec-proposals plan (`:330`, `:338`: `lapsed` is the author's own hold); social-app A5b
  `:633` ("only while a helper holds it"). Holds.
- BLOCKER (C1). The test relied on as the default path's guard cannot fail. Re-checked:
  `loopback_gossip.rs:175-191` reads `dial_card()`; `transport.rs:280-296` drops every non-IP
  address; `GossipTransport` has nine public methods and none exposes the endpoint. Holds, and
  it is wider than reported: `two_relay_modes.rs:72-84` reads the same card.
- BLOCKER (B1). A5b sits in a cycle: M5.1e waits on A5b (this plan's M5.1d), A5b on M5.2c
  (social-app `:636`), M5.2c on M5.2b, M5.2b on M5.1e. Re-checked in both files. Holds; this
  plan's previous "Dependencies are still acyclic" was wrong across plans.
- REVISE (A2, C2, merged). A relay cannot reach a second peer: the card and the pairing code
  carry IP addresses only. Re-checked: `transport.rs:79-84`, `:424-429`; `ffi/src/link.rs:27-32`;
  `pairing.rs:39`. Holds.
- REVISE (B2, C3, A6c, B3, merged). The admit takes two proof kinds; the atproto one needs a
  published endpoint record; a non-member gets 256 KiB. Re-checked in croft-stack `camp.rs` and
  `sponsorship.rs` (V15, V16; the reviewers' line numbers were one off in two places and are
  corrected there). Holds.
- REVISE (B4). The meer's drain needs an account identity the social app lacks. Re-checked:
  the CISS plan `:33-39`. Holds.
- REVISE (C4). CISS refuses, under test, a chain kind that offers erasure. Re-checked:
  `kind_spec.rs:150-156`, `:218-221`; the true-up `:108`. Holds.
- REVISE (A5, B7, merged). Nobody turns the helper switch or sees the helpers-off job refuse a
  helper. Re-checked: test-rig plan `:559-562`, `:574-576`, its open question 5. Holds.
- REVISE (A3). One peer on and one off is unspecified; the meer's declarer is unnamed.
  Re-checked in this plan and in decision 27. Holds.
- REVISE (A4). No task covers turning the meer off, and "off restores the no-helper path" is
  never run. Holds on reading Rollback against the tasks.
- REVISE (A6). M5.1f had no rule for reading its result, and no task builds the path signal it
  reads. Re-checked: `grep -rn -i 'path signal' plans/2026-12-21-*.md` hits this file alone.
  Holds.
- REVISE (A7). A meer stopped at M5.2a strands the finished relay behind M5.3 and M5.4.
  Re-checked: the CISS plan `:3-4` ("no implementation scheduled"). Holds; it is the owner's.
- REVISE (A8). M5.5 had no teardown. Holds.
- REVISE (B5). The enforcement matrix has no social rows and this plan named no home for its
  refusals. Re-checked: `grep -ci social docs/ENFORCEMENT-SCENARIOS.md` is 0; parent M0.7
  item 4. Holds.
- REVISE (B6). Device tags were left to this pass by the parent's M0.7 item 5. Re-checked
  there, and in `.claude/TESTBED.md` for the forms and the first-line rule. Holds.
- REVISE (B8). Three profile rows already speak for helpers; a group queue's window has a
  floor. Re-checked: the profile `:130`, `:133`, `:135`; the true-up `:108`; spec-proposals
  open question 12 (`:757`). Holds.
- REVISE (C5, C6). Two counts were wrong: `RelayMode` is 13 lines, not 12; `0005` is five
  lines, not three. Both re-run. Hold; neither conclusion changes.
- REVISE (C7). "Staging relay first" claimed more than staging shows. The half that is read
  from source (the local-key proof is described as the dev and staging one) holds; that
  staging is configured that way today was not read, and went to D2.
- REVISE (C8). D3 carried two unrelated traces. Holds.
- Found by the vetting itself: the Delivery shape called the helpers-off job "required", and
  croft `main` has no branch protection (`gh api .../branches/main/protection`: 404;
  `.../rulesets`: `[]`), so no job is required in GitHub's sense.
**Dropped:**
- C1's example of a sound signal, "as `two_relay_modes.rs:36` does for its second endpoint":
  that test reads the severed transport's dial card and nothing from either endpoint
  (`:72-84`). The finding stands; the example does not, and the signal to copy is the calling
  port's (`call-transport-iroh/src/endpoint.rs:112`, `:300-309`).
- B3's fix "reword the Goal". The Goal's "a user may prefer them for everything" is the
  milestone's own sentence and is kept; the budget is stated in Grounding and put to the owner
  inside open question 1.
- A2's and C2's certainty that the pairing wire must change. Whether two peers holding the same
  relay by setting can dial by endpoint id with no wire change was not probed; it is D1's
  item (3), and M5.1g's write-set is written both ways.
- C7's "staging admits by `localKey`" as a fact about the deployed staging service: unread; D2.
**Changed:**
- Status; Reasoning (one sentence on the window); Verified Assumptions (V1, V2 and V7
  corrected, V15 to V21 added, the base note); Documentation Impact (five entries);
  Delivery shape (Gates reworded to what is true without branch protection; Device runs;
  Production, the staging scope); Concurrency Map (M5.1g's place); Grounding (the proof kinds
  and the budget).
- Phase 0: D1 widened (endpoint signal, how a peer learns the relay); D2 widened (both proof
  kinds, the record, the budget, staging's configuration); D3 narrowed to app code and given
  the path signal; D7 new (the rig, the helper switch); D4 gains items (a) to (c); D5 gains
  the declarer and the clock; D6 lists the existing rows.
- M5.1: M5.1a (what the ADR must name); M5.1b (matrix rows, the record, the budget, staging
  scope, a tag); M5.1c (wiring test read from the endpoint, both halves, seen red; write-set
  narrowed); M5.1g new, with full fields; M5.1d (the path signal, the A5b split by this plan's
  part ids, a tag); M5.1e (mixed variant, on-then-off rung, the must-catch, D7, a tag);
  M5.1f (the result table, the path-signal dependency, the tag moved to the first line).
- M5.2: the two new gates; M5.2a (stops, and open question 10); M5.2b (the declarer, the
  must-catch, off); M5.2c (when the status starts and stops); M5.2d (the screen after the
  window, the off rung, the window floor, D7, a tag).
- M5.3 (amend as well as add; spec-proposals question 12; D7); M5.5 (throwaway branch,
  teardown, a tag); M5.4 (A5b's two parts, a tag, the red-check risk); Exit.
- Open Questions: 1 widened; 9 (BLOCKING for M5.2c), 10, 11 and 12 added. Ten "Decided by
  agent (Pass 2)" lines.
**Confirmed:**
- V3, V4, V5, V6, V8 to V14 as written, every cited line re-opened (lens C 9 to 16).
- M5.1f against the delivery-engine plan's M4.4 (`:1205-1218`): one leg each, the same
  carrier, M4.7 free of this plan (lenses A 11, B 9, C 17).
- The release order and the dry-run tag form against the release-path plan; M5.4's "every
  helper off" after the upgrade (A 12, B 14).
- `held by <helper>` is M0.1's word and "never called delivery" (A 13); M0.4 hands the helper
  and cellular rows to M5.3 with no second owner (B 10).
- The T2 wording, the MH.4 dependency and the T1 reason against the test-rig plan (B 13).
- Open pull requests are croft 39 and discovery 89; no `worktrees/helpers`, no claim file
  (B 16; croft's list re-read by the vetting agent).
- Not checked by anyone, and carried: anything live (an attach under enforce from the social
  transport, the budget drop, a meer's erasure).

## Execution Log

(empty)

## Next pass

Paste: `/phase-plan pass3 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-helpers.md`

- **Plan:** `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-helpers.md`
- **Base:** croft `origin/main` `a5a154f`; discovery `origin/main` `1c3be6b`. Re-check with
  `git -C <worktree> fetch origin main && git -C <worktree> rev-parse origin/main`. Sibling
  repos read in Pass 2: croft-stack `96027e3`, CISS `7012c02` (shared checkouts, read-only).
- **Pull requests:** croft 39 and discovery 89, open, carrying the family (twelve plans); not
  for merge until Pass 3 is on them, and the owner is asked before merging.
- **Branch and worktree:** `claude/drystone-apply`, `worktrees/drystone-apply/croft` (the plan
  text only; the build gets `worktrees/helpers/croft`).
- **Pass file:** `skills/phase-plan/pass3.md`. Pass 2's reviewers and its vetting agent were
  fresh; Pass 3 is run by a fresh agent too, and the main session re-checks before committing.
- **Standing commit OK:** none recorded.
- **Locked decisions:** parent decisions 1, 15, 20, 23, 31, 34; the walk answers P1-1 ("12")
  and P1-6 (the relay cellular leg is M5.1f); the true-up's owner decision 27 (erasure at the
  window is a MUST; presence is binary); the CISS decision of 2026-08-07; helper status is
  `held by <helper>`, never delivered; every helper is off by default and removable.
- **Open items:** open questions 1 to 5 and 9 to 12 (owner; 9 is BLOCKING for M5.2c, 12 is
  family-wide and asked by the main session); 6 is advisory; 7 and 8 are ANSWERED. D1 to D7
  (run at M5 start, after the parent is ACCEPTED and M4.7 has shipped). Changes this plan
  needs in other plans and has not made: the social-app plan splits A5b into a relay part and
  a meer part (being written there as A5b-i and A5b-ii; confirm the ids and which is which); the spec-proposals plan's M0.1 gains whatever word open question 9 settles; the
  delivery-engine plan's M4.4 names the runbook file.
- **Risk targets for the quality gates, in order:** (1) the parts Pass 2 added or rewrote and
  no reviewer has read: M5.1g (two write-sets, chosen by D1), M5.2c's start-and-stop rule,
  M5.1f's result table, D7; (2) wiring tests that are shapes and not names: every part from
  M5.1c on cites D1, D3, D5 or D7, and the gate on "no placeholder" has to tell a cited
  discovery task from a deferral; (3) the endpoint-level guard of M5.1c, the only check
  between the default path and a relay, which does not exist yet and must be seen red;
  (4) the two must-catch runs of the `helpers-off` job (M5.1e, M5.2b), which depend on a
  fixture the delivery-engine plan adds and a job the test-rig plan builds; (5) wording that
  implies a merge is blocked by a red job: no such thing is true on croft today (V19), and
  any sentence that says so is wrong until open question 12 is answered; (6) the cross-plan
  order M5.1d, A5b's relay part, M5.1e, M5.1f, M5.2a to M5.2c, A5b's meer part, M5.2d, M5.3,
  M5.4, which is acyclic only once the social-app plan makes the split; (7) the write-set
  limit on M5.1b and M5.1d, each of which gained work in Pass 2 (matrix rows; the path
  signal) and may need a further letter once D2 and D3 have run.
- **Next deliverable and done-when:** Pass 3's quality gates run on every task, each gate
  answered from the plan text or logged as a gap, and the result logged as
  `### Pass 3: Quality gates — [date]` with the plan's readiness stated.
