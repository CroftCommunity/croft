# Helpers — relay and meer as declared options, with the base case still passing

date: 2026-12-21
**Status: DRAFT.** Pass 3 done 2026-12-21: not ready as a whole (open question 9 is BLOCKING for M5.2c; every task waits on the parent ACCEPTED, on M4.7 and on Phase 0); per-task readiness is in the Pass 3 Review Log entry and in Next pass. The cross-plan reconcile of 2026-12-22 is applied (its Review Log entry); it changes no readiness. (Pass 1, its gap-analysis step and Pass 2 were done the same day, with the owner's walk answers applied.) Nothing below is started. This is one plan of a family; it was split out of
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
Pass 3 re-opened V1, V2, V4, V6, V7, V13 to V19 and V21 the same day at the worktree HEAD
`4dd0435` (croft `origin/main` still `a5a154f`; croft-stack and CISS unmoved) and added V22 to
V26.
The cross-plan reconcile of 2026-12-22 re-ran V19's probe, found it no longer true, and added
V27.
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
| V12 | Push is recorded as the owner's open values question, hint shape first | `docs/PLATFORM-POSTURE.md`, the section "The push dependency (open, and it is a values question)" (lines 86 to 96 as read 2026-12-21; cited by its heading from here on, because the real-constraints plan's tables will move the lines) |
| V13 | No push dependency exists in the Android build | `grep -rniE 'firebase|fcm|google-services' android --include='*.kts' --include='*.toml' --include='*.xml'` returns 0 lines |
| V14 | croft CI has no `schedule:` trigger on the gate workflow | `.github/workflows/ci.yml:10` (`pull_request`); `schedule` appears only in `security.yml:24` |
| V15 | The admission service accepts two proof kinds for a camping pass, and the atproto one also requires a published record | croft-stack `relay/source/crates/croft-relay-admit/src/camp.rs`: `:6-19` (two backends, atproto service-auth for production and a local keypair for "dev/staging"); `:152-159` (`CampProof` with `serviceAuth` and `localKey`); `:140` and `:151` (`deny_unknown_fields` on the request and on the proof, so an unknown proof field is refused at parse); `:215-217` (`localKey` returns `ProofUnsupported` when no local key is configured); `:268-282` (the proven DID's published `ing.croft.iroh.endpoint` records must list the camping endpoint, else `EndpointUnbound`). The social transport's endpoint id is derived from the key passed to `GossipTransport::start` (`ffi/src/link.rs:108`, `ports/transport-iroh/src/transport.rs:189-190`) |
| V16 | A camper who is not a member is carried on a byte budget, then dropped | croft-stack `camp.rs:284-293` (`is_member` gives `Sponsorship::Unlimited`, otherwise `Sponsorship::introduction()`); `sponsorship.rs:33` (`INTRODUCTION_BUDGET_BYTES = 256 * 1024`), `:13-17` (a placeholder, "not to deploy as a product promise"), `:27` ("a byte allowance, then a clean drop") |
| V17 | CISS forbids, under test, the combination the meer's queue is specified as | The true-up's owner decision 27 (`:108`) puts owner-declared retention "on the `queue` chain kind" with erasure a MUST. CISS `src/kind_spec.rs:150-156`: `Chain` retention with `Erasable` erasure is "self-contradictory"; the test at `:218-221` asserts it |
| V18 | Nothing a peer is handed today can carry a relay, and nothing the social transport exposes can show one | `ports/transport-iroh/src/transport.rs:280-296`: `dial_card()` keeps `TransportAddr::Ip` and drops every other address (`_ => None`); `:79-84` (`DialCard.addrs` is "`ip:port`. Never relay URLs"); `:424-429` (a card address that does not parse as a socket address is refused, `BadDialCard`); `ffi/src/link.rs:27-32` (the FFI record, "Never a relay URL"); `ports/transport-iroh/src/pairing.rs:39` (`BLOB_VERSION = 2`, pinned by `tests/pairing_pins.rs`). The public methods of `GossipTransport` are `start`, `dial_card`, `add_peer`, `neighbour_count`, `wait_for_peer`, `broadcast`, `next_artifact`, `endpoint_id_short` and `shutdown` (`grep -n 'pub fn' transport.rs`): none returns the endpoint's own address set or its relay state. The calling port does read relay state from the endpoint (`ports/call-transport-iroh/src/endpoint.rs:112`, `:300-309`, `home_relay_status()` and `online()`) |
| V19 | As read 2026-12-21, and no longer true (V27): croft `main` had no branch protection and the repository had no rulesets | `gh api repos/CroftCommunity/croft/branches/main/protection` returns 404 "Branch not protected"; `gh api repos/CroftCommunity/croft/rulesets` returns `[]` (2026-12-21). The release-path plan's V3 records the same reading of that date |
| V20 | Three profile rows already speak for helpers | discovery `beta/drystone-spec/implementation-profile.md:130` (Sealing ON, "Mode-1 deployment: non-member carriers exist"), `:133` (Deployment mode), `:135` (Retention, "≥ the liveness window") |
| V21 | croft's enforcement matrix has no social rows | `grep -ci social docs/ENFORCEMENT-SCENARIOS.md` returns 0 |
| V22 | The admit's camping refusals are eight, by name | croft-stack `camp.rs`, `grep -n 'CampRefusal::'` (26 lines, all read): `BadRequest`, `NoProof`, `ProofUnsupported`, `JwtInvalid`, `UnknownKey`, `EndpointUnbound`, `Replay`, `Unavailable`. A fake admit in this plan's tests refuses with these and no others. Which HTTP status and body each crosses the wire as is not read here; D2 reads it |
| V23 | The admit's configuration is not in git, so which proof kinds a deployed admit accepts cannot be read from a repository | croft-stack `services/croft-admit.toml:11-21`: the binary's config is `/opt/croft-admit/croft-admit.toml`, provisioned on the box once, "neither file enters git"; the same comment documents production as "no [[camp.local_keys]] in production: only the atproto proof backend", and the camp pass lifetime as `token_ttl_secs=43200`. croft-stack `TODO.md:219-220`: "A staging listener config wants `[camp]` with `[[camp.local_keys]]` pairing the test phones' endpoint ids". The admit logs the count at start (`main.rs:517-521`, `local_keys = …, "camp mint enabled"`), so the deployed state is readable from the service journal, by an operator, without opening the config. Not read in this pass (a host read) |
| V24 | The mutation tool is installed for the pinned toolchain | `PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH" cargo mutants --version` prints `cargo-mutants 27.1.0` (2026-12-21). The crate names are `transport-iroh` (`ports/transport-iroh/Cargo.toml:27`) and `croft-ffi` (`ffi/Cargo.toml:11`) |
| V25 | croft has two ways of testing against a relay today, and neither is an admitting relay inside `make gate` | `ports/call-transport-iroh/tests/relay_last_error.rs:1-25`: hermetic, a loopback listener that answers iroh's `GET /ping` probe and refuses everything else, so an attach is asked for and fails with a reason. `tests/live_s15_regression.rs:48,126`: `#[ignore]`, holds a real connection to staging (`relay.croft.ing:8444`) and reads its journal over ssh; not run by `make gate` or CI. No test in croft starts a relay that admits. Neither iroh dependency enables a test-utility feature (`grep -n features ports/*/Cargo.toml`) |
| V26 | The rig hands this plan two builds, not only a switch | test-rig plan, its Decided by agent 11: "The scenario format has no helper actor (a relay, a meer) at this plan's Exit; the helpers plan adds the actor type in its own task that first needs one, and the relay-on variant of `croft-peer` likewise"; its MH.6a: the `helpers-off` job is `cargo test -p croft-harness --test library` and `cargo test -p croft-peer --test library_t2`, "the place the helper switch and the no-relay assertion live from M5 on"; its D5 answers whether the partition block can leave a relay reachable. The rig's tracing sink to logcat is its MH.8 (E128); the part that puts it in the social app is MH.8b |
| V27 | Since 2026-12-22 croft `main` has branch protection with three required checks, and nothing else is required | `gh api repos/CroftCommunity/croft/branches/main/protection` (2026-12-22, 08:59 UTC-6): required status checks `gate`, `core-purity`, `ports-and-ffi`; `strict` false; `enforce_admins` false (the repository's admin can override); no required reviews; force pushes and deletions off. `gh api repos/CroftCommunity/croft/rulesets` still returns `[]`. Not required: `shell-apple` (the macOS job), `security / deps`, `security / secrets`, and `helpers-off`, which does not exist yet. The owner's decision is quoted in open question 12 |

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
  and test-rig plans add ADRs before this one. It is a record of its own, not an amendment of
  the ADR the test-rig plan's MH.3a writes for the transport seam (that plan leaves the choice
  to this one); D1 reads that ADR.
- `ports/transport-iroh/Cargo.toml:50-54` — the "nothing in src/" comment becomes wrong the
  moment a relay-attaching path exists; rewritten to state the new rule in M5.1c.
- `ports/call-transport-iroh/src/lib.rs:16` — its doc comment describes the social transport as
  severed "by construction"; reworded in M5.1c.
- `CLAUDE.md` (croft) — "no relay is contacted by construction rather than by care" stops being
  the whole truth; reworded in M5.1c, in the same commit (gate G2).
- `README.md:103` (croft) — the same sentence ("no relay is contacted by construction"); found
  by Pass 3's reverse search (`grep -n -i 'by construction'` over `README.md` and `docs/`),
  reworded in M5.1c with the others.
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
  social one is decided by delivery-engine D10 and identity-and-pairing D7, not here. D10 is
  now answered there (its Pass 3, decided by agent and open to the owner's override): a social
  matrix of its own, `docs/ENFORCEMENT-SCENARIOS-social.md`, with one walker,
  `ffi/tests/enforcement_matrix.rs`, both created by delivery-engine M1.9c-ii;
  identity-and-pairing D7 is still open. M5.1b
  writes its rows where those two put them; croft-stack's matrix gains rows only if open
  question 1 is answered with a new proof kind, and that is croft-stack's work.
- `docs/PLATFORM-POSTURE.md`, the section "The push dependency" — the push section gains the measured result or a line that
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
- `TODO.md` — rows for M5 opened when the plan starts (parent Documentation impact): in
  M5.1a's pull request, the first of this plan, and closed in M5.6.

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
  secrets. From the test-rig plan's MH.6a on, the all-helpers-off library runs as a further job,
  `helpers-off`, on every pull request. Three of these are required checks on croft `main`
  since 2026-12-22, by the owner's decision (open question 12, ANSWERED; V27): for `gate`,
  `core-purity` and `ports-and-ffi`, a required check: a red run blocks the merge (the
  repository's admin can override). The others run and report and block nothing: `shell-apple`
  (the macOS job) and the two security scans are advisory by the same decision, and
  `helpers-off` is not among the three (it does not exist yet; whether it joins them when
  MH.6a builds it is open question 13). For those, a red job holds a merge only because the
  person or session merging reads the checks first, and every "green on the PR" in this plan
  still means read before the merge command, on the commit being merged.
- **Test first, in every part that changes code** (M5.1b, M5.1c, M5.1g, M5.1d, M5.1e, M5.2b,
  M5.2c, M5.2d, and M5.3's check). The order inside a part is fixed: the wiring test and the
  named cases of its **Test first** line are written and each is seen to fail for the stated
  reason; then the least code that passes them; then `make gate`, named in the output, with
  the pinned toolchain first on PATH. A case that passes before the code exists is rewritten
  or dropped, not kept. Where a part's file names wait on a discovery task, the behaviours and
  boundary cases are still named in the part today; the discovery task supplies names and
  files, never the cases.
- **Mutation step.** M5.1b (if its client rule changes), M5.1c, M5.1g, M5.2b and M5.2c each
  end with `cargo mutants -p <crate> -f <the changed source file>` (V24) before the part is
  called done, run in a detached scratch worktree with no `CARGO_TARGET_DIR` override (a
  shared target directory gives false survivors). The green state is committed before the
  run. Each survivor is written in the Execution Log as equivalent, with the reason, or as a
  gap, with the test that closes it; a timeout is a kill. The score is not a target.
- **A check seen red by hand** (the off half of M5.1c, the row removed in M5.3) follows the
  same order: commit the green state, make the throwaway edit, see the red, run
  `git status --porcelain <path>` and restore with `git checkout HEAD -- <path>` only when
  the wanted state is in HEAD, then run the full gate again, not only the one test.
- **Logging.** The Rust ports log through `tracing`, as `transport.rs` does today (`debug` for
  a neighbour up or down, `warn` for a loss). Each part that changes runtime behaviour names
  its lines in a **Logging** field. Three rules hold for all of them: a pass, a proof, a
  token or a key is never logged at any level (the admit's own source marks them "Never
  logged"); a peer or an endpoint appears by its short id; a refusal is logged at `warn` with
  the admit's or the meer's refusal name, word for word. On a phone these lines are readable
  only through the logcat sink the test-rig plan's MH.8 builds (MH.8b puts it in the social
    app; V26); D7 confirms it is
  there, and a phone run without it reads the relay or meer journal alone and says so in its
  runbook entry.
- **Checkpoints.** Each lettered part ends with one Execution Log entry: the pull request
  number, the merge commit, the `gate` and `helpers-off` run URLs read on that commit, and
  the part's verification command with its result. After each merge, `make gate` is run on
  `origin/main` at the merge commit. The first part whose entry is missing or red is the one
  that broke; no later part starts on top of it. Phone runs add their dated runbook entry.
- **External writes.** Seven kinds of step write outside the laptop, and each uses the
  external-write tier (a dry run that shows exactly what would be written; a small supervised
  live run with every write read back; only then the full run), with the owner present for
  the supervised run on production:
  1. *A pass minted by the production admit* (M5.1b, and every later phone run). Dry run: the
     request printed with the proof redacted (endpoint id, proof kind), and the same request
     sent to staging. Supervised run: one device, one mint; read back the admit's journal line
     for it. Rerun: safe, a fresh proof each time (a replayed one is refused `Replay`, V22).
     Rollback: the pass ends by its lifetime (documented as 43200 s, V23); nothing else is
     kept.
  2. *A record published under a person's account* (M5.1b, only if open question 1 is
     answered with the atproto proof). Dry run: the record shown whole (collection
     `ing.croft.iroh.endpoint`, V15, its key and the endpoint id) to the owner before it is
     written, on a test account from the test bed. Supervised run: one record; read back by
     listing the account's records. Rollback: the record deleted and the delete read back the
     same way. It is public while it exists, and D2 says what else reads it.
  3. *An attach to the production relay and bytes carried through it* (M5.1d's phone step,
     M5.1e, M5.1f, M5.2d, M5.4). Dry run: the same run against staging, for what staging
     shows (Production, below). Before the supervised run the entry states how many messages
     of what size will be sent and compares the total with the non-member budget (V16).
     Supervised run: one message each way; read back the relay journal's attach line and its
     usage line for each device. Rerun: safe. Rollback: turning the setting off; the relay
     keeps journal lines only.
  4. *Bytes written to a deployed meer* (M5.2d only; M5.2b writes to none). Spelled out in
     M5.2d.
  5. *A throwaway pull request pushed to see a job red* (M5.1e, M5.2b). The branch is named
     `claude/helpers-red-<part>`, the pull request is opened as a draft titled as a red-run
     fixture, never merged, closed, and the branch deleted; read back with
     `gh pr view <n> --repo CroftCommunity/croft --json state` and
     `git ls-remote --heads origin 'claude/helpers-red-*'` returning nothing.
  6. *A tag and a release* (M5.4). The release-path plan's dry-run tag is the dry run.
  7. *A project, a key and messages at a push provider* (M5.5). Spelled out in M5.5.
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
  configured for cannot be read from a repository: the admit's config is provisioned on the
  box and is not in git (V23). Production is documented as the atproto proof alone. D2 reads
  staging's from the service's start line in its journal, a host read done with the owner's
  go-ahead for that read, and M5.1b's staging step is not run before D2 has it.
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
    `:300-309`), and the transport seam the test-rig plan's MH.3a left, with its ADR.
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
    the default path does with a card or a dial that names a relay it will not use. (5) Which
    relay M5.1c's and M5.1g's tests attach to inside `make gate`. None exists today: croft has
    a loopback listener that passes iroh's probe and refuses the attach, and an ignored live
    test against staging (V25). The on half of M5.1c needs a relay that admits, on loopback,
    started by the test. The draft names it (a relay iroh as pinned can start in-process, if
    it offers one, read in iroh's source at the pinned version and not assumed; else
    croft-stack's relay binary started by the test) and never names production or staging
    for a test `make gate` runs. If neither can be had hermetically, the on half is an
    ignored live test against staging with the journal read back, the off half and the
    asked-but-not-attached case stay hermetic (V25's listener serves them), and the ADR says
    which half is proven where. (6) The three states the endpoint signal must tell apart:
    no relay asked for; a relay asked for and not attached; attached. A signal with two
    values cannot serve M5.1d's screen. (7) If the pairing wire changes: what a build of this
    version does with a version-2 code and what an older build says about a newer one. The
    default written into the draft is the repository's pre-1.0 rule, no compatibility layer:
    each refuses the other's code in words that name the version, and the owner may ask for
    more.
  - **Ready:** when the parent is ACCEPTED, M4.7 has shipped and MH.3a's seam is on `main`.
    Items (1), (2), (4), (5) and (6) can be answered from files that exist today; (3) and (7)
    need open question 2 for whose relay. Answerable as written.
  - **Disposition:** throwaway (notes go into the ADR).
- [ ] **D2: What proof does the relay's admission accept for a camping pass, and can the social
  app present one?**
  - **Probe:** read croft-stack's admit service (the `/campToken` handler and its proof seam,
    `relay/source/crates/croft-relay-admit/src/camp.rs`, and `sponsorship.rs`), how each of
    the eight refusals (V22) crosses the wire (status and body, from the handler),
    `services/croft-admit.toml:11-21` for what production is documented to accept, the
    staging admit's "camp mint enabled" start line in its journal for the number of local
    keys it runs with (V23; a host read, by an operator or with the owner's go-ahead;
    locations and counts only, never values), `ports/call-session/src/admit.rs:21-30`,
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
    V15) is read from source and marked "not observed live". And M5.1b's write-set, call
    chain and wiring-test name for each answer open question 1 can take, so that the part is
    ready the day the answer comes.
  - **Ready:** the source half can be run the day the parent is ACCEPTED and M4.7 has
    shipped, and most of it is already in V15, V16, V22 and V23. The staging read needs the
    host. The half about "the identity M3.1 built" has nothing to open until M3.1 is on
    `main`. Answerable as written; it does not answer open question 1, it prices the options.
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
  - **Ready:** not before M4.7 has shipped: every file it would open is written by the
    delivery-engine, identity-and-pairing and social-app plans (V6). The question is specific
    (four write-sets, four test names, one signal), so it is answerable then; it is not
    answerable today and nothing in it can be moved forward.
  - **Disposition:** throwaway.
- [ ] **D7: What can the rig as built do for a helper-on run, and who turns the helpers-off
  switch?** Split from D3 in Pass 2: D3 traces app code, this traces the rig.
  - **Probe:** read, as built: the scenario library and the `helpers-off` job from the test-rig
    plan (MH.6a: `harness/tests/library.rs`, `.github/workflows/ci.yml`), that plan's partition
    block (MH.4a, and MH.4b for it at T2), its answer to its own open question 5 (what the job asserts before any helper
    exists), the must-catch fixture the delivery-engine plan's M1.3c-iii added for "the queue waits on
    a helper", and croft `HARNESS.md`.
  - **Success criteria:** (1) how the rig gives two T2 peers no direct path to each other while
    a relay stays reachable (the test-rig plan's T2 is several copies on one host, MH.4a
    waits on that plan's own open question 1 about a root command, and its D5 answers whether
    the block can be selective); (2) which relay a T2 run
    attaches to (never production from CI); (3) whether the scenario language can express a
    modelled holder for a meer at T1; (4) the helper switch: the test-rig plan hands it to this
    milestone ("the helper switch it turns by the helpers plan's M5"), so this task names the
    file and the line where "every helper off" is set for the library run, and the fixture that
    must turn the job red; (5) for M5.1e, M5.2d and M5.3's check, a write-set of named files,
    three at most each, and how M5.3's check reads a discovery file and a croft list in one
    run; (6) the two things the test-rig plan leaves for this plan to build (V26): the helper
    actor type in the scenario format (a relay for M5.1e, a modelled holder for M5.2d) and the
    relay-on variant of `croft-peer`. For each: the file, the test that fails without it, and
    whether it fits inside M5.1e or M5.2d within three files or needs a lettered part of its
    own, which is then added and logged; (7) the no-relay assertion of the `helpers-off` job:
    that it reads the endpoint signal of M5.1c and not a dial card (V18), by file and line;
    (8) that the logcat sink of MH.8 (its part MH.8b) is in the social app's build, by the line that installs
    it.
  - **Ready:** not before the test-rig plan's MH.4 (MH.4a and MH.4b), MH.6a and MH.8b and the
    delivery-engine plan's M1.3c-iii fixture are on `main`; two of its inputs are also open
    questions of the test-rig plan (its 5, and its 1, the root command MH.4a waits on). Item (3) is already answered
    in the negative by that plan (V26): the scenario format has no helper actor, and this
    plan adds one. Answerable then; item (6) is the one most likely to add a part.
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
    them. And, for the fakes: every refusal a meer returns to an offer and to a drain, by
    name and status, as built (today the custodial write is refused 403, V9), so the
    modelled holder of M5.2b and M5.2d refuses what the real one refuses; and whether a
    staging meer exists to dry-run M5.2d against.
  - **Ready:** it can be run today and would answer "no" to every item (V8, V9, V17: nothing
    is built, and the CISS plan schedules no build). It is run at M5.2a, not now, because
    its answer is only useful as of that date. Answerable as written, and its most likely
    result is that M5.2 stays gated.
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
    author's own hold), and which instant the window is counted from (the author's clock when
    the accept receipt arrives, or a time the receipt carries). That last one is not this
    plan's to choose: whose clock measures a window is the true-up's item 39, held open, and
    the spec-proposals plan's M0.2 carries it.
  - **Ready:** not before the delivery-engine plan's M1.3, M1.13 and M1.14 and the
    spec-proposals plan's M0.1 and M0.2 have landed. Answerable then.
  - **Disposition:** throwaway.
- [ ] **D6: What shape is a profile row after M0.4?**
  - **Probe:** read discovery `beta/drystone-spec/implementation-profile.md` as it stands at M5
    start (today three rows speak for helpers, V20: Sealing at `:130`, Deployment mode at
    `:133`, Retention at `:135`), the true-up's rewrites of the Deployment and Retention rows
    (its decisions 28 and 27), and the spec-proposals plan's answer to its open question 12.
  - **Success criteria:** the columns a per-helper row must fill, the names of the rows that
    exist, and for each existing row whether M5.3 amends it or leaves it.
  - **Ready:** not before the spec-proposals plan's M0.4 has reshaped the file and its open
    question 12 is answered. The three rows that exist today are read (V20). Answerable then.
  - **Disposition:** throwaway.

**Tasks.**
- [ ] **M5.1 Relay as a declared option in the social app.** *Probe:* an ADR first: the social
  transport guards by construction that "nothing in src/ may construct a relay-attaching
  endpoint" (`ports/transport-iroh/Cargo.toml:50-54`), and `RelayMode::Custom` reverses it. The
  camping pass needs an identity the social app cannot obtain today (no atproto identity); that
  is a named prerequisite. A setting; B0/B+1 across two networks, at T2 and then on phones.
  *Success:* helper-on variants pass BESIDE the helpers-off gate (MH.6a), which stays green.
  *Gates:* M4.7; the ADR; the pass prerequisite. Split into seven lettered parts: five because its
  honest write-set is far more than three files; a sixth, M5.1f, that arrived from the
  delivery-engine plan's M4.4 by the owner's answer to open question 7; and a seventh, M5.1g,
  added in Pass 2 for how a second peer learns the relay, which runs between M5.1c and M5.1d:
  - [ ] **M5.1a The ADR.** Produces a document and no code.
    **Call chain:** none (a decision record). **Wiring test:** none; the check that the record
    is connected is run in M5.1c's pull request: `grep -n 'docs/adr/<its number>'
    ports/transport-iroh/Cargo.toml ports/transport-iroh/src/transport.rs` returns at least one
    line there and none on the commit before, and the ADR's own Status line reads Accepted
    with a date. It fails if the code lands citing nothing, or the ADR is still Proposed.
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
    identity-and-pairing D7 name (Documentation Impact). **Test first:** the cases are the same whichever proof open
    question 1 chooses, and are written before the client code, through the FFI-facing entry
    point, against a fake admit that refuses with the eight names of V22, refuses an unknown
    field at parse, and keeps a list of every request it received: (1) setting off: the fake's
    request list is empty after start, after a send and after a restart; (2) setting on, a
    good proof: one request, a pass held, its end read from the wire's lifetime and not from
    a constant; (3) each of the eight refusals: its own words on the surface, no pass held, no
    attach attempted, and the base case still passes; (4) the pass's end, by an injected
    clock: one second before, valid and no request; at the end and one second after, a new
    request (the planning rule today is `camp_plan`, `ffi/src/rules.rs:163`); (5) the admit
    unreachable: `Unavailable` in words and a bounded number of requests in a fixed span, the
    count asserted (the calling app's own defect of this shape was ten refusals in ten
    seconds). A stub that always returns a pass fails (1), (3), (4) and (5). **Logging:**
    `info` when a pass is asked for and when one is held (endpoint short id, proof kind, the
    time it ends); `warn` with the refusal name; never the proof or the pass. **Depends on:** D2; open question 1;
    M3.1; delivery-engine D10 and identity-and-pairing D7 for where the matrix rows go.
    **Risks:** an identity added for the relay becomes required for the app; the base case must
    still need none. The atproto proof is more than a sign-in: it publishes the social
    endpoint id under the person's account, where today a peer is learned only from a carried
    pairing code (V15); that is a privacy cost the owner weighs in open question 1, not one
    this part accepts on its own. A pass for a non-member carries 256 KiB (V16): a chat that
    stays relayed stops there, so this part's screen wording cannot promise carriage.
    **Done when:** behavioural: the social app, with the relay setting on, holds a pass the
    production relay admits, and with the setting off asks for nothing; each refusal the admit
    can return is shown in words and has its matrix row; verification: named after D2, and it
    includes the matrix walker for the new rows, seen red once with one row's pin removed.
    **Validation:** broad, with the external-write tier (Delivery shape, External writes 1
    and 2). Staging first, for what staging can show (the transport attaching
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
    corrected. **Test first:** three states, not two (D1 item 6), each a case written and
    seen to fail before the construction exists: (1) started without the option: the signal
    says no relay was asked for, read at once and again after the patience the on half uses,
    so a late attach cannot slip past; (2) started with the option and the relay D1 item (5)
    names: the signal says attached, and names that relay; (3) started with the option and a
    relay that refuses (the probe-only listener of V25): the signal says asked and not
    attached, with the reason, the start does not fail, and the transport still pairs over a
    direct address; (4) started with the option and an address that is not a relay address:
    refused at start, in words. And one case on what comes along (the second risk below): with
    the option on, no discovery service is configured, read from the endpoint, so the relay
    map did not bring a preset with it. A stub that returns "none" always fails (2) and (3);
    one that returns "attached" whenever asked fails (3). **Logging:** `info` once at start
    (option on or off, the relay's host); `debug` on attach; `warn` on a refused or lost
    attach with the reason iroh gives.
    **Depends on:** M5.1a; D1. **Write-set:** `ports/transport-iroh/src/transport.rs` (the
    construction and the accessor for the signal), one test file under
    `ports/transport-iroh/tests/`, `ports/transport-iroh/Cargo.toml` (the comment), with the
    doc rewordings in Documentation Impact (the two of Pass 1 and the `loopback_gossip` doc
    comment) riding as part of the same atomic statement of the rule; if D1 chooses a sibling
    port the write-set is re-drawn. What a second peer is handed is not in this part; it is
    M5.1g. **Risks:** the default path silently gaining a relay, which before this part no test
    would notice; iroh's discovery preset coming along with the relay map.
    **Done when:** behavioural: a peer started with the option attaches to the relay and its
    endpoint says so, and a peer started without it contacts no relay; verification: named by
    D1, run under `make gate`, with the red run of the off half recorded in the Execution Log
    (the order of that red run is in Delivery shape); then the mutation step on
    `ports/transport-iroh/src/transport.rs`.
    Reaching a peer on another network is M5.1g's and M5.1e's to show, not this part's.
    **Validation:** moderate. Nothing in this part touches production or staging unless D1
    item (5) ends at the ignored live test, in which case that one test is run by hand
    against staging, its journal line read back, and the Execution Log says so.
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
    M5.1c). **Test first:** (1) both on, no usable address for each other, the relay of D1
    item (5): neighbours within a stated wait, and a message crosses; the same pair with the
    relay stopped does not become neighbours, so the pass is the relay's doing; (2) one on
    and one off: no neighbour, and each side's signal is unchanged; (3) a default-path peer
    handed what names a relay: the refusal's words, and its signal still says none asked;
    (4) only if the wire changes: a code of the new version round-trips with and without a
    relay in it; a version-2 code, a code one version ahead, and a code cut one byte short
    are each refused in words that name the reason (D1 item 7), and `tests/pairing_pins.rs`
    pins the new bytes; (5) a person already paired: the surface text D1 item (3) settles is
    asserted, not only that some text exists. **Logging:** `debug` when a peer is added with
    or without a relay; `warn` when a card is refused, with the reason and never the card.
    **Depends on:** M5.1c; D1; open question 2 (whose relay, since a person's own relay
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
    same thing contacts no relay; verification: named by D1, under `make gate`; then the mutation step on
    each source file changed (`pairing.rs` and `transport.rs` if the wire changes).
    **Validation:** moderate.
  - [ ] **M5.1d The setting.** [device: android] One setting, named for what it is, off by
    default, crossing the FFI to M5.1c and M5.1g, with the live signals the screen reads: that
    the relay admitted this device, and per peer whether the path in use is direct or through
    the relay (the path signal; D3 says whether one exists, and if none does it is built
    here). **Call chain / Wiring test / Write-set:** D3 (no settings surface exists
    today, V6). *Who writes `android/social`:* the social-app plan owns layout, wording and
    composables. The sibling task owns the engine call, the FFI surface and the journey test.
    Where both touch one Kotlin file, the sibling's wiring lands first and the social-app task
    follows. Here the sibling is this part and the social-app task is **A5b-i**, the
    relay setting's screen, which depends on M5.1d and on nothing later and is done before
    M5.1e's phone run. The meer setting and the status beside a message are **A5b-ii**, which
    depends on M5.2c and is done before M5.2d's phone run and before M5.4. The social-app
    plan carries both under those ids (re-read in Pass 3); where this plan says "the relay
    part" and "the meer part" of A5b, those are the ids.
    **Test first:** a journey test through the generated bindings, written before the FFI
    surface: (1) a fresh install and an upgrade from v0.3.0 both read the setting as off;
    (2) on, and the relay admits: the surface says admitted, from the endpoint signal;
    (3) on, and the attach is refused or the relay is down: the surface says on and not
    admitted, with the reason, and never "in use" (the stored value is on in both (2) and
    (3), so a surface that reads the stored value fails (3)); (4) per peer, three values and
    their words: direct, through the relay, no path; (5) on, restart, relay gone meanwhile:
    after restart the surface reads the signal again and says not admitted; (6) off: the
    signal returns to none asked within a stated wait, and the fake admit of M5.1b receives
    nothing after it. **Logging:** `info` when the setting changes and when the path kind to
    a peer changes (peer short id, the kind).
    **Depends on:** M5.1b, M5.1c, M5.1g; D3; social-app A5b-i (the relay part) follows this part's
    wiring and both are done before M5.1e's phone run. **Risks:** a stored "relay on"
    rendered as "relay in use"; the screen must read a live signal (croft `CLAUDE.md`, the
    claiming rule); "admitted" read as "this person is reachable", when the other person may
    have the relay off. **Done when:** behavioural: a person turns the relay on and the screen
    says whether the relay admitted this device and, per peer, whether there is a path and of
    which kind; turns it off and the device stops attaching, read from the endpoint signal of
    M5.1c; verification: named by D3, through the app's entry point. **Validation:** moderate (on the
    emulator, then one phone). The phone step attaches to a relay, so it is run against
    staging first and on production only as the supervised run of External writes 3.
  - [ ] **M5.1e Helper-on variants and the phone run.** [device: android x2] B0 and B+1 across
    two networks with the relay on, at T2, added beside the helpers-off library; then on the
    two phones. "Across two
    networks" is a fact of the phone run only: the test-rig plan's T2 is several copies on one
    host and provides no second network, so the T2 variant is "two peers with the direct path
    blocked and the relay reachable", which needs that plan's MH.4a block (D7 says how).
    *Tier (plan decision 31):* T2 and phones; not at T1, with the reason stated: T1 runs the
    session over a scripted link with no endpoint, so nothing can attach to a relay there, and
    a relayed link at T1 is indistinguishable from a link that is up.
    Three things are added to the two variants. (1) A mixed variant: one peer with the relay on
    and one with it off. The peer with it on is admitted and has no path to the other, and its
    screen says both; the peer with it off attaches to nothing and is unchanged. (2) An
    on-then-off rung, at T2 and on the phones: with the relay turned on and then off again, the
    base case (B0) passes as it did before the relay was ever on, which is what Rollback
    claims. (3) The must-catch for the helpers-off job. The test-rig plan's MH.6a says its own
    red run "does not prove that a helper dependency is caught" and hands the helper switch to
    this milestone. So this part sets the switch (the place D7 names) and watches the
    `helpers-off` job go red, through a pushed PR on a throwaway branch, on a change that
    leaves the relay on for the default path; `main` stays green. Both run URLs go in the
    Execution Log; the throwaway pull request is handled as External writes 5 says.
    (4) What the rig lacks and this plan builds (V26): a relay as an actor in the scenario
    format, and the relay-on variant of `croft-peer`. Both are code with a test first: a
    scenario that names a relay actor is refused by the format today and must then run; a
    scenario that names a helper the rig does not know is still refused, in words; and a
    relay-on peer reports its endpoint signal in the per-peer log the job uploads, which is
    what the no-relay assertion reads. D7 item (6) says whether these fit this part or need a
    lettered part before it.
    **Test first:** the order is: the relay actor and the relay-on peer, each with its
    failing test; the three variants written and seen to fail for want of a path; the switch
    and its red run; then the phones. The variants assert who read which message, as sets,
    and that the path was through the relay, read from the peer's signal, so a variant that
    passes over a direct path it was meant to have blocked fails.
    **Call chain / Wiring test / Write-set:** D7, the helper switch and its fixture included.
    **Depends on:** M5.1d; social-app A5b-i; the test-rig plan's MH.6a, MH.4a and MH.4b; D7. **Risks:** the
    variant replaces a helpers-off scenario instead of joining it; a relayed pass hides a broken
    direct path; a T2 variant with the direct path blocked sends every byte through the relay,
    so a run against a relay that budgets a non-member (V16) stops at 256 KiB, and the relay
    D7 names for T2 has to be one that does not, or the variant keeps under it and says so.
    **Done when:** behavioural: the two variants, the mixed variant and the on-then-off rung
    pass, the `helpers-off` job is green on the same commit, and that job has been seen red on
    a relay left on; verification: the rig command D7 names, plus the pushed PRs in which the
    `helpers-off` job is seen to run green and to run red. **Validation:** broad, with the external-write tier for
    the production relay (External writes 3: staging first, then one supervised message each
    way with the journal's attach and usage lines read back, then the rungs; the bytes the
    run will send are stated before it and kept under the budget of V16, or the entry says
    the budget was reached). The second network of the phone run is written in the runbook
    entry before the run begins; if it is the Pixel's mobile data, the run needs the Pixel as
    M5.1f does and the two are run in one borrowing. *Evidence:* the T2 half is tagged with
    its stand-ins (peers on one host, the relay D7 names); the phone half is
    `Verified (rung A, two phones)` with the relay named as ours and real, not a stand-in.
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
    fixed time for the path to become direct; both figures, the size of each message and the
    total set against the budget of V16 are written in the runbook entry before the run, not
    after. The run is the supervised run of External writes 3 and is not repeated at scale. Five results are possible, and each has its row and its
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
    **Test first:** at T2 against a modelled holder the rig runs on the laptop, which refuses
    what the real meer refuses as D4 reads it (a custodial write is refused 403 today, V9)
    and erases at its window; no deployed meer is written to in this part. The cases, each
    seen to fail before the offer exists: (1) recipient declared, recipient absent: the meer
    takes it and returns the accept receipt; (2) recipient not declared, author declared: no
    offer is made, read from the holder's request list being empty; (3) a group queue: the
    group's governance value governs, not either person's; (4) the meer refuses, and the
    meer is unreachable: the message stays in the author's own hold with the author's own
    status word, and delivery to a peer who is present is not delayed by a single tick (the
    queue does not wait); (5) the pull: a returning device gets its own messages and nobody
    else's, compared as sets; an empty queue; a pull after the window returns nothing and
    the surface says so; (6) off after a message is held: no offer and no pull from then on.
    A selector that offers to any declared meer fails (2) and (3); one that waits for the
    receipt fails (4). **Logging:** `info` for an offer, an accept, a pull (message short
    id, helper name, the window's end); `warn` for a refusal with the meer's refusal name;
    never message bytes.
    **Call chain / Wiring test /
    Write-set:** D5 and D3. **Depends on:** M5.2a, M5.1e; D4 (the refusals), D5, D7. **Risks:** the queue waiting on the
    meer. The helpers-off job is what catches this, and it has to be seen to: the
    delivery-engine plan's M1.3c-iii adds the fixture and this part turns the switch for the meer (D7)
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
    pushed-PR run URLs in the Execution Log (External writes 5); then the mutation step on
    the selector's source file D5 names. **Validation:** broad, on the laptop and in CI; the
    deployed meer is M5.2d's.
  - [ ] **M5.2c The status and the screen.** `held by <helper>` on the author's screen, the
    declared retention window and the missed-mail service level shown. The status word is the
    spec-proposals plan's (M0.1 is the authority for the status words); `held by <helper>` is
    written here pending M0.1's walk and is replaced by whatever M0.1 lands. The same
    `android/social` rule as M5.1d applies: this part owns the engine call, the FFI surface and
    the journey test, and social-app A5b-ii (the meer part) owns the screen (the split is stated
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
    **Test first:** the status is a small state machine over an injected clock (the core
    reads no clock), and its edges are named before it is written. With W the instant the
    declared window closes: (1) the offer sent and no receipt: not `held by`; (2) the receipt
    arrives: `held by` and the helper's name; (3) the clock one millisecond before W: still
    `held by`; at W and one millisecond after: not `held by`, and the word of open question
    9; (4) the recipient's acknowledgement before W: the delivered word of M0.1, and it does
    not change at W; (5) the acknowledgement after W: stated by M0.1's evidence rule for the
    delivered word, which this plan does not write; the case is in the test with the value
    that rule gives; (6) restart between receipt and W, and restart after W with the app
    closed across it: the status on reopening is computed from the stored receipt and the
    clock now, never from the status last shown; (7) no moment at which the word is
    "delivered" without an acknowledgement, asserted over every step of (1) to (6). The
    expected words come from M0.1 as landed and open question 9's answer, not from the code.
    From which instant W is counted is the true-up's item 39 (D5). **Logging:** `info` on
    each status change (message short id, from, to, the reason: receipt, acknowledgement or
    window).
    **Call chain / Wiring
    test / Write-set:** D3 and D5. **Depends on:** M5.2b, M0.1's vocabulary as landed; the
    spec-proposals plan's M0.2 (item 39, whose clock); open
    question 9; D4 item c; social-app A5b-ii follows.
    **Risks:** helper custody rendered as delivery; custody rendered after the helper has
    erased, which is a stored fact shown as a live one (croft `CLAUDE.md`, the claiming rule).
    **Done when:** behavioural: the author sees
    `held by` and the helper's name, never "delivered", from the accept receipt until the
    recipient's own device acknowledges or the declared window passes by the author's clock,
    whichever is first, and after the window sees the status open question 9 settles;
    verification: named by D3, with a journey test that moves the clock past the window with
    no acknowledgement and reads the status; then the mutation step on the source file that
    holds the status rule, where a survivor on the comparison at W is a gap, not an
    equivalent. **Validation:** moderate.
  - [ ] **M5.2d B+8 at T2 and on the phones, and the window.** [device: android x2] One member
    uses the meer, others do not; a message held past the window is gone, checked in the meer's
    storage, and at that moment the author's screen is read too: it no longer says `held by`.
    A second rung turns the meer off after a message is held and re-runs the base case, as
    M5.1e does for the relay.
    *Tier (plan decision 31):* T2 and phones as written; at T1 only if the rig's scenario
    language can express a modelled holder (D7 answers; if it cannot, the stated reason is that
    a meer is a deployed service T1 has no actor for, and the need is handed to the test-rig
    plan as a named gap, not waved away).
    The modelled holder becomes an actor in the scenario format here (V26), with its test
    first: a scenario naming a holder is refused today and must then run, and the holder
    erases at its window by the rig's clock. **Test first:** B+8 written at T2 and seen to
    fail before the actor exists; it asserts, as sets, which members' messages the meer
    held and which it never saw, that storage holds nothing of the message after the window
    (read from the holder's storage, not from the client), and the author's status at that
    moment.
    **Call chain / Wiring test / Write-set:** D7. **Depends on:** M5.2c; D4; D7;
    social-app A5b-ii before the phone run. **Risks:** "gone" read
    from the client and not from storage; "gone" from storage with the author's screen still
    saying held; a window too long to wait for (the wake-model clock of
    the rig, and a short declared window on the phones). A short window is only allowed where
    decision 27 allows it: a group queue's window is at least the group's liveness window, so
    the phone run uses a personal inbox with a short declared window, or a group whose liveness
    window is itself short, and says which. **Done when:** behavioural: as the
    Success above, the author's screen after the window and the off-then-base-case rung
    included; verification: the rig command D7 names, the storage read-back, and the screen
    read at the same moment.
    **Validation:** broad, with the external-write tier for the deployed meer, in this
    order. (1) Dry run: the run's writes listed before any is made (which queue, how many
    sealed messages, their sizes, the declared window, the account that writes), and the
    same run against a staging meer if D4 finds one; if none exists the entry says the dry
    run was the list alone. (2) Supervised run, the owner present: one message to one queue
    with a short declared window; every write read back from the meer's storage; the erasure
    at the window read back the same way; the meer's journal lines for the offer, the pull
    and the erasure recorded. (3) Only then B+8 on the phones. Reruns are safe (each run
    uses new messages and its own queue). Rollback for bytes already written is the manifest
    release where the meer offers it, else the declared window, and the entry records which;
    nothing is left past the window, and that is read back. What else a write sets off (the
    CISS meter is the known one, and its retention is one of the CISS plan's two open
    questions) is read by D4 and written in the entry. Writes are single messages, by hand;
    no batch.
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
  **Test first:** the check is written before the rows. It is red at the start for the
  right reason (helpers the app offers with no row), green when the rows are in, and red
  again with one row removed; it compares two sets and fails in both directions (a helper
  offered with no row; a row naming a helper not offered, unless the row says "not
  offered" in the form D6 fixes), and it fails, not passes, when either list cannot be
  read or is empty.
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
  and `git ls-remote --heads origin claude/helpers-push-probe` returns nothing. **Validation:** the external-write tier
  (External writes 7). Before anything is created, the provider's current documentation is
  read and its page and date written in the Execution Log: how a project and key are made
  and removed, and how a registration token is ended; nothing about the provider's interface
  is taken from memory. Dry run: the message that would be sent printed whole, and checked
  to carry no content (no data beyond a wake marker), with the number of sends and their
  spacing stated before the first. Supervised run, the owner present: one send, read back as
  the phone's own receipt line with its time. Then the series. Rollback is the teardown
  above, each line read back (the project or key shown gone by location; the app absent
  from `adb shell pm list packages` on each phone).
  *Disposition:* throwaway.
- [ ] **M5.4 Release** `croft-social-v0.4.0`. [device: android x2] The release-path plan's dry-run tag first,
  `croft-social-dry-v0.4.0-rc.<N>` (its form is `croft-social-dry-v<versionName>-rc.<N>`),
  seen green and deleted; then the real tag. **Call chain:** a pushed tag → the release path's
  workflow (M0.5; its part M0.5d is the signing workflow and its refusals). **Wiring test:** the workflow's certificate-digest gate on the pushed tag,
  on the dry-run tag first.
  **Depends on:** M5.3; social-app A5b-i and A5b-ii (the helper screens are in the release; A5b-i alone only if open question 10 is answered that way); M5.5 only if it ran. **Write-set:** `CHANGELOG.md`, the version file the
  release path names, `ops/RELEASING.md` if a step changed. **Risks:** a release that turns a
  helper on by default; a release cut while a check is red. `gate`, `core-purity` and
  `ports-and-ffi` are required checks on `main` since 2026-12-22 (V27): a red run of one of
  them blocks the merge (the repository's admin can override). `helpers-off` and the security
  scans are not among them (open question 13), and a tag is pushed, not merged, so for those
  jobs and for the tagged commit nothing but the person cutting the release prevents it. **Done when:** behavioural: `croft-social-v0.4.0` installs from the
  release page on both phones over v0.3.0 with app data kept and every helper off; verification:
  the dry-run tag's workflow run, then the real tag's run and the digest match;
  `git ls-remote --tags origin 'croft-social-dry-v0.4.0-rc.*'` returns nothing after the dry
  run is deleted. **Validation:** the external-write tier (External writes 6): the dry-run
  tag is the dry run; the real tag is pushed once, by the release path's workflow, with the
  `gate` and `helpers-off` runs read green on the tagged commit first; the release page's
  assets and digest are read back; the task is done at observed (installed on both phones
  and every helper read as off on each), not at tagged.
- [ ] **M5.6 Close-out.** Outcome Summary; Status; deferred work filed where it belongs; the
  worktree removed; Discoveries, each answering "which pass should have caught this?".
  **Write-set:** this plan file; croft `TODO.md`; the parent's family table, where this plan's
  State cell is updated (a discovery PR).

**What we expect to learn or settle.** Whether the selector can be declared without the user
reading a protocol. What the meer's service level A–D looks like on a screen.

**Questions this milestone is expected to raise.** Push-to-wake through a helper versus the
principle (`docs/PLATFORM-POSTURE.md`, the section "The push dependency"); recommendation: a hint only, declared, never a carriage.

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
12. **ANSWERED 2026-12-22, owner (was ADVISORY here; one family-wide question, put by the main
   session).** The question: croft `main` had no branch protection (V19), so no job in this
   plan could stop a merge by itself; should `main` get required checks, and if so which
   jobs? The owner's answer, verbatim: "sure, I'm fine w/ turning on branch protection, but
   it's just us for now so it's not a huge deal". As the ledger records it, the owner did not
   pick among the options put, and the reviewer's recommendation was applied: protection is
   ON for the code checks (`gate`, `core-purity`, `ports-and-ffi`), with the security scans
   and the macOS job left advisory and the repository's admin able to override. Read back the
   same day (V27). Applied here: Delivery shape (Gates), M5.4's Risks and Next pass. The
   release-path plan carries the same question as its Q3 and the test-rig plan as its open
   question 8.
13. **PHASE-GATED (M5.1e), owner; one family-wide question whose home is the test-rig plan's
   open question 10.** The `helpers-off` job does not exist yet and is not among the three
   required checks (V27). When the test-rig plan's MH.6a builds it, is it added to them?
   Rationale: the test-rig plan's open question 8 named it ("`helpers-off` once it exists"),
   the answer of 2026-12-22 covers the three checks that exist, and that plan now carries the
   remainder as its open question 10; the parent's promise that the base
   case "keeps passing" on every change, and this plan's Exit, rest on that job, which until
   it is required holds a merge only when it is read. This plan words the job as not required
   and does not decide it.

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
Decided by agent (Pass 3): the endpoint signal has three states (none asked; asked and not
attached; attached), because the screen of M5.1d has to tell a stored "on" from an attach, and
two values cannot.
Decided by agent (Pass 3): if the pairing wire changes, the default in D1's draft is no
compatibility layer (each version refuses the other's code in words), because that is the
repository's pre-1.0 rule; the owner may ask for more, and D1 records it if so.
Decided by agent (Pass 3): tests that `make gate` runs never attach to production or staging;
a relay for them runs on loopback, and if none can be had the on half is an ignored live test
against staging, said so in the ADR, because a gate that needs the network is not a gate.
Decided by agent (Pass 3): the red-run pull requests are drafts on branches named
`claude/helpers-red-<part>`, closed unmerged and deleted, because a red fixture left open reads
as work.
Decided by agent (Pass 3): M5.2b writes to no deployed meer (a modelled holder on the laptop
only); the deployed meer is first written in M5.2d, under the external-write tier, because
the offer rule can be proven without touching a service.
Decided by agent (Pass 3): the helper actor in the scenario format and the relay-on variant of
`croft-peer` are built in M5.1e (relay) and M5.2d (holder), as the test-rig plan's Decided by
agent 11 hands them over; D7 says whether either needs a lettered part of its own.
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

### Pass 3: Quality Gates — 2026-12-21
Run by a fresh agent (general-purpose, model fable) that did not write the plan; edits re-checked and committed by the main session.
Deliverable: the relay, then the meer, each a setting a person turns on, off by default and removable, released as `croft-social-v0.4.0`; observed as B+8 passing at T2 and on two phones with the `helpers-off` job green on the same commit and seen red once for each helper left on, the relay cellular leg recorded, and the profile's helper rows passing a check that reads them. Spot-check: croft worktree HEAD `4dd0435`, `origin/main` `a5a154f` (unmoved since Pass 2); discovery `origin/main` `1c3be6b`; croft-stack `96027e3` and CISS `7012c02` from the shared checkouts, read-only. Every line cited by V1, V2, V4, V6, V7, V13 to V19 and V21 was re-opened and says what the plan says. The social-app plan now carries A5b-i and A5b-ii; the test-rig plan's hand-over to this plan was read in full (V26). Nothing was built or run beyond the read-only commands listed below.
**TDD ordering:**
- No part that changes code said what is written first. A **Test first** field now sits in M5.1b, M5.1c, M5.1g, M5.1d, M5.1e, M5.2b, M5.2c, M5.2d and M5.3, and Delivery shape states the order once (test, seen red for the stated reason, least code, `make gate`).
- Behaviours and boundary cases are named in the plan today, although file and test names still wait on D1, D3, D5 and D7: the three states of the endpoint signal (M5.1c); the eight refusals and the pass's end at one second before, at, and after (M5.1b); the pairing code at version 2, one version ahead, and one byte short (M5.1g); the status one millisecond before, at, and after the window, and across a restart (M5.2c); the selector's six cases (M5.2b).
- A mutation step (`cargo mutants`, V24) closes M5.1b, M5.1c, M5.1g, M5.2b and M5.2c, with survivors triaged in the Execution Log.
**Tests that can fail:**
- Each Test first field says which stub it defeats (a signal that always says "none"; a surface that reads the stored setting; a selector that offers to any declared meer or waits on the receipt).
- Fakes refuse what the real service refuses: the fake admit uses the eight refusal names read from source (V22); the modelled holder refuses what D4 reads from CISS as built, and D4's criteria now ask for those names.
- The guard on the default path stays a check read from the endpoint and seen red once (Pass 2); Pass 3 added the second read after a wait, the case that no discovery preset came with the relay map, and the commit-first order for a red run made by hand. D7 item (7) requires the `helpers-off` job's no-relay assertion to read that signal and not a dial card.
- No relay that admits can be started inside `make gate` today (V25). D1 item (5) must name one; if none can be had, the on half is an ignored live test against staging and the ADR says so. This is the largest unknown left in M5.1c.
- Sets, not counts: the variants of M5.1e, the pull of M5.2b, B+8 in M5.2d and M5.3's check.
- Read-only commands dry-run now, with results: `grep -rn RelayMode ports bin ffi core --include='*.rs' | wc -l` (13); `grep -rn 'RelayMode::Custom'` (two lines: `call-transport-iroh/src/endpoint.rs:496` in `src/`, and `transport-iroh/tests/two_relay_modes.rs:55` in a test); the V6 grep (0 files); the V13 grep (0 lines); `grep -ci social docs/ENFORCEMENT-SCENARIOS.md` (0); `ls docs/adr` (0001 to 0004); `gh api repos/CroftCommunity/croft/branches/main/protection` (404, "Branch not protected"); `gh api repos/CroftCommunity/croft/rulesets` (`[]`); `gh pr list --repo CroftCommunity/croft --state open` (39 alone); `git ls-remote --heads origin claude/helpers-push-probe claude/helpers` (nothing); `cargo mutants --version` under the pinned toolchain (27.1.0). Not run: `make gate`, any test, any phone or host command.
**Observability:**
- A **Logging** field in M5.1b, M5.1c, M5.1g, M5.1d, M5.2b and M5.2c, and three rules in Delivery shape (no pass, proof or key at any level; short ids; refusal names word for word at `warn`).
- On a phone these lines need the logcat sink of the test-rig plan's MH.8; D7 item (8) confirms it, and a run without it says so.
**Debugging readiness:**
- Checkpoints added to Delivery shape: one Execution Log entry per lettered part (pull request, merge commit, the two run URLs read on that commit, the verification result), `make gate` on `origin/main` after each merge, and no part started on a red one.
- M5.1a's wiring check is now a command that can fail (the ADR cited by number in M5.1c's files, and its Status Accepted).
**Validation calibration:**
- The external-write tier was named once, for the meer. It now covers seven kinds of step (Delivery shape, External writes): a pass minted on production, a record published under an account, an attach to the production relay, a deployed meer, the red-run pull requests, the release, and the push provider. M5.1b, M5.1d, M5.1e, M5.1f, M5.2d, M5.4 and M5.5 cite it, each with its dry run, its supervised run with read-back, its rerun and its rollback.
- M5.2b is held to the laptop; M5.5 was "narrow" while creating a project at a provider and is now external-write, with the provider's documentation read first; M5.4 is done at observed, not at tagged.
- Bytes are counted against the 256 KiB budget before M5.1e's and M5.1f's runs.
**Concurrency honesty:**
- Map confirmed; sequential plan. No parallel set is proposed: M5.5 is disjoint in files and shares the phones.
**Discovery (if Phase 0 exists):**
- Every task has a question, a probe, success criteria and a disposition (all throwaway; none promotes code). Each now has a **Ready** line. Judged one by one:
  - D1: answerable as written, mostly from files that exist today; gained items (5) the test relay, (6) three states, (7) the wire-version default. Ready once MH.3's seam is on `main`.
  - D2: answerable; its source half is largely done (V15, V16, V22, V23). Resolved now: where the admit's configuration lives (on the box, not in git) and what production is documented to accept (the atproto proof alone). Not resolved: what staging runs with, which is a host read.
  - D3: specific, and not answerable until M4.7 has shipped; nothing in it can be moved forward.
  - D7: specific; not answerable until the test-rig plan's MH.4, MH.6 and MH.8 are on `main`. Its item (3) is already answered, in the negative, by that plan (V26), and item (6) may add a part.
  - D4: could be run today and would answer "not built" to every item; deliberately run at M5.2a. Its most likely result is that M5.2 stays gated.
  - D5, D6: specific; each waits on named tasks of other plans.
- No discovery task was moved out of Phase 0: the parts that could be read now were read and are V22 to V26.
**Coherence:**
- The plan still serves its Problem Statement; no scope was added except what the test-rig plan hands over (the helper actor and the relay-on peer, V26), which Pass 2 had not counted in M5.1e and M5.2d.
- Superseded text replaced: M5.1d's account of the A5b cycle (settled; A5b-i and A5b-ii exist); "which proof staging is configured for today is read by D2" (it cannot be read from a repository; V23); "named at the run" and "stated at the run" in M5.1e.
- Found and added: M5.2c's window is counted from an instant nobody has chosen; that is the true-up's item 39, held open, and M5.2c now depends on the spec-proposals plan's M0.2.
- Hedges left, each tied to a named discovery task or open question and none a free "TBD": the write-sets and test names of M5.1b (D2, open question 1), M5.1d, M5.2b and M5.2c (D3, D5), M5.1e and M5.2d (D7).
- Not done, because it is a restructure: M5.1b, M5.1d, M5.1e and M5.2d each carry more than three files' worth of work as now described. D2, D3 and D7 are told to split them and log it; the split is not made here.
- Wording on merges: no sentence says a red job blocks a merge (V19; open question 12, not decided here).
**Documentation impact:**
- Every listed file has the part that changes it. Added: `README.md:103`, which states the same no-relay sentence as `CLAUDE.md` and was not listed; `TODO.md` now names M5.1a's pull request. No closing docs task exists.
**Open owner questions:**
- BLOCKING: 9 (what the author's screen says once a helper's window has closed without delivery, and what it may claim before that). It holds M5.2c and the tasks after it; it does not hold M5.1.
- PHASE-GATED: 1 (M5.1b; M5.2a for the meer's account); 2 (M5.1a); 3 (M5.2a); 4 (M5.3); 5 (M5.5); 10 (M5.2a, and through it M5.3 and M5.4); 11 (M5.2b).
- ADVISORY: 6; 12 (family-wide, with the main session).
- Outside this plan and holding it: the parent ACCEPTED; the true-up's item 39 for M5.2c.
**Confirmed ready:** no. Open question 9 is BLOCKING and open. Apart from it: no task can start today, because every one, D1 to D7 included, waits on the parent ACCEPTED and on M4.7. When those are met, the order is D1 and D2, then M5.1a (after open question 2), and M5.1c and M5.1g are specified well enough to build once D1 has named the construction and the test relay. M5.1b is not ready until open question 1 is answered. M5.1d, M5.1e and all of M5.2 are not ready until D3, D5 and D7 have run and, for M5.2, until D4 finds the meer built. M5.1f and M5.5 are measurements and are ready when their gates open.

### Pass 3: Quality Gates, cross-plan reconcile — 2026-12-22
Run by a fresh agent with no prior context, under the main session's final reconcile brief; this file only, no git write, nothing built or run. Sources: the ledger (`ROADMAP-DECISIONS.md`: "Pass 2, carried items for other plans", every "From <plan> vetting, for other plans" bullet, "State: ALL THREE PASSES DONE", and the owner answers of 2026-12-22), and the newest Review Log entry of each of the eleven sibling plans, each opened as it reads now. Read-only probes: `gh api repos/CroftCommunity/croft/branches/main/protection` and `.../rulesets`; `grep` over the sibling plans for every task id this plan cites.
**Found:**
- Family fact, owner decision of 2026-12-22: branch protection is on for croft `main` for `gate`, `core-purity` and `ports-and-ffi`; the security scans and the macOS job are advisory. Read back live (V27). This plan still said no job stops a merge (V19, Delivery shape, M5.4, open question 12, Next pass).
- The `helpers-off` job is not among the three and does not exist yet; the test-rig plan's open question 8 named it, the answer does not cover it, and that plan now carries the remainder as its open question 10. Not this plan's to decide.
- From the social-app vetting: "every A5b names its part". M5.1d, M5.1e, M5.2c, M5.2d and M5.4 named the parts in words ("the relay part"), not by id.
- From the test-rig vetting: "required job" wording (already corrected in Pass 2, now changed again by the owner's decision); the helper actor and the relay-on peer (already V26, M5.1e, M5.2d); its D5 on a selective block (in V26, not in D7's item 1); and its MH.3a, which leaves to this plan whether the relay ADR amends the seam's ADR or stands alone.
- From the delivery-engine plan's Pass 3: its D10 is answered (a social enforcement matrix of its own, created by its M1.9c-ii); this plan still read as if both D10 and identity-and-pairing D7 were open.
- From the real-constraints plan (its open question 5): this plan cited `docs/PLATFORM-POSTURE.md` by line range in three places.
- Renamed or split sibling ids: the test-rig plan's MH.3, MH.4, MH.6 and MH.8 now have lettered parts, and the helper-dependency fixture is the delivery-engine plan's M1.3c-iii, which this plan called "the M1 fixture". V26 cited the test-rig plan by line number.
**Changed:**
- V19 marked as a reading of 2026-12-21, no longer true; V27 added. Delivery shape (Gates), M5.4's Risks and four lines of Next pass reworded: for the three checks, a required check: a red run blocks the merge (the repository's admin can override); the other jobs are still read. Open question 12 marked ANSWERED 2026-12-22 with the owner's words. Open question 13 added (PHASE-GATED, M5.1e): whether `helpers-off` joins the required checks, pointing at the test-rig plan's open question 10.
- A5b-i and A5b-ii cited by id in M5.1d, M5.1e, M5.2c, M5.2d and M5.4.
- Cited by the part that does the thing: MH.3a (D1), MH.4a and MH.4b (D7, M5.1e), MH.6a (Delivery shape, D7, M5.1, M5.1e), MH.8b (Logging, D7, V26), delivery-engine M1.3c-iii (D7, M5.2b), release-path M0.5d (M5.4). V26's two line numbers removed. D7 item (1) names the test-rig plan's D5 and its open question 1.
- Documentation Impact: the relay ADR is a record of its own, not an amendment of MH.3a's; the enforcement rows' home as delivery-engine D10 now answers it; `docs/PLATFORM-POSTURE.md` cited by section heading (also V12 and the milestone's question).
- Status line and the Verified Assumptions preamble note this entry.
**Confirmed:**
- Already agreeing, no edit: M5.3's wiring check reads the profile (spec-proposals vetting); the dry-run tag form in M5.4 and Delivery shape (release-path vetting); device tags bare, and M5.5 records into the "Measured" tables (real-constraints vetting); M5.1e depends on the relay screen and M5.2d and M5.4 on the meer screen, and M5.1f's sentence reads "the run depends on the screen" (social-app vetting; that plan's Pass 3 found the same); M5.1f beside the delivery-engine plan's M4.4, one leg each, with M4.7 free of this plan; M5.3 owning the per-helper and cellular rows (spec-proposals M0.4); the test-rig and release-path plans, as their own reconciles of the same day left them, word the three required checks and the `helpers-off` remainder as this plan now does; open question 1 as the home of relay admission (persona-identity; its IF.7c adds the pointer to the answer after its own walk, which is not owed now).
- Every sibling id this plan cites exists under that id as the siblings read now: test-rig MH.3a, MH.4a, MH.4b, MH.6a, MH.8, MH.8b, M2.2, D5; delivery-engine M1.3, M1.3c-iii, M1.13, M1.14, M1.9c-ii, M4.4, M4.7, D10; identity-and-pairing M3.1, D7; release-path M0.5, M0.5d; social-app A5a, A5b-i, A5b-ii; real-constraints MR.8; spec-proposals M0.1, M0.2, M0.4 and its open question 12; persona-identity IF.1 to IF.8; the parent's M0.7.
- Quality gates re-checked on the changed lines: dependencies are still acyclic (no arrow was added or turned; a parent id became the part that carries it); write-sets are still within three files (no write-set changed); nothing depends on moved work. No task id changed.
- Not applied, and why: the owner's answer 3 of 2026-12-22 ("let's assume any PR we put up is the for the purpose of being merged") is read by the ledger as "merge once its checks are green without asking", while the workspace's committed coordination rule still says ask; Next pass keeps "merge only on the owner's word" because the brief for this entry did not list that change and the rule file is the owner's to change.
- Still owed by other plans, unchanged: the delivery-engine plan's M4.4 write-set says "the runbook" without the file name; the social-app plan's A5b-i still says M5.1e's Depends-on "does not name A5b today".

## Execution Log

(empty)

## Next pass

Paste: `/phase-plan execute /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-helpers.md`

- **Plan:** the path above. **Pass file:** `skills/phase-plan/execute.md` in the installed
  coding-agents checkout. Pass 3 is done (2026-12-21); its Review Log entry is the start gate
  and it says "confirmed ready: no".
- **Base:** croft `origin/main` `a5a154f`, discovery `origin/main` `1c3be6b`; worktree HEAD at
  Pass 3 croft `4dd0435`; croft-stack `96027e3` and CISS `7012c02` (shared checkouts,
  read-only). Pull requests croft 39 and discovery 89 carry the family of twelve plans.
  Execution will be on a much later base, after four milestones of other plans: re-check with
  `git -C /Users/cpettet/git/chasemp/CroftC/croft rev-parse origin/main` and re-open every
  row of Verified Assumptions, V1, V2, V4, V6, V18 and V21 first, since the delivery-engine,
  identity-and-pairing, test-rig and social-app plans will have rewritten the files they cite.
- **Branch and worktree for the build:** `claude/helpers`,
  `/Users/cpettet/git/chasemp/CroftC/worktrees/helpers/croft`, created when M4.7 has shipped,
  with a `FEATURE.md`. It does not exist today. (The plan text lives on
  `claude/drystone-apply` until croft 39 lands.)
- **Commit OK:** none standing for this plan. Ask before each commit; push and open the pull
  request without asking; merge once its checks are green (parent decision 65, owner 2026-12-22), after reading the checks on the
  commit being merged (three checks are required on croft `main`, V27; `helpers-off` and the
  scans are not, so they are still read).
- **Locked decisions:** parent decisions 1, 15, 20, 23, 31, 34; the walk answers P1-1 ("12")
  and P1-6 (the relay cellular leg is M5.1f); the true-up's owner decision 27 (erasure at the
  window is a MUST; presence is binary), settled and not reopened; the CISS decision of
  2026-08-07; helper status is `held by <helper>`, never delivered; every helper is off by
  default and removable.
- **Before the first task starts, all of these:**
  1. The parent plan is ACCEPTED (owner, ledger P1-1, "12": nothing of this plan starts
     before it, the discovery tasks included).
  2. `croft-social-v0.3.0` has shipped (M4.7), and the test-rig plan's MH.3a, MH.4a, MH.4b,
     MH.6a and MH.8b are on `main`.
  3. Open question 9 is walked with the owner (BLOCKING; it holds M5.2c and what follows,
     and the plan is not "ready" while it is open). M5.1 may be started with 9 still open
     only if the owner says so.
  4. Open question 2 is answered before M5.1a; open question 1 before M5.1b.
- **Order of the first tasks:** the opening commit (`FEATURE.md`) → D1 and D2 (reading; D2's
  staging read needs the host) → their results into Verified Assumptions and the Review Log
  → M5.1a, the ADR, alone in its pull request with the `TODO.md` rows, accepted by the owner
  → M5.1c: the three-state tests, each seen to fail, then the construction, the red run of
  the off half, `make gate` named in the output, the mutation step → M5.1g the same way → D3
  and D7 → M5.1b (if open question 1 is answered) → M5.1d → A5b-i (the social-app plan) →
  M5.1e → M5.1f. Phase 0's results are a decision point: if D1, D2, D3 or D7 changes a
  task's shape or adds a lettered part, the owner reviews before the build goes on, and a
  part that was added gets the gap-analysis step and Pass 3 on itself.
- **Not executable yet, and what unblocks each:**
  - M5.1b: open question 1 and D2. Its call chain, wiring-test name and write-set are not
    written; its cases are.
  - M5.1d, M5.1e: D3 and D7; each is likely to split (the path signal; the relay actor and
    the relay-on peer of V26). Open question 13 (is `helpers-off` a required check) before
    M5.1e.
  - M5.2a to M5.2d: D4 finding every outside piece built (today none is, V8, V9, V17), open
    questions 1 (the meer's account), 3, 9 and 11, and the true-up's item 39 for the window's
    start. If M5.2a stops, open question 10 is put to the owner.
  - M5.3: D6, D7, open question 4, the spec-proposals plan's open question 12, M5.1f.
  - M5.5: open question 5 (the owner's go-ahead).
- **Open items carried to other plans:** the spec-proposals plan's M0.1 gains whatever word
  open question 9 settles; the delivery-engine plan's M4.4 names the runbook file; if D1
  changes the pairing code, the wire register gains the row.
- **Risks to watch in execution, in order:** (1) no admitting relay runs inside `make gate`
  today (V25), so M5.1c's on half may end as a live test; (2) the endpoint-level guard is
  the only check between the default path and a relay and must be seen red; (3) the two red
  runs of the `helpers-off` job depend on a fixture and a job other plans build; (4) a red
  `helpers-off` job or security scan stops no merge (only `gate`, `core-purity` and
  `ports-and-ffi` are required, V27; open question 13); (5) production is written to in M5.1b, M5.1d to M5.1f, M5.2d and
  M5.4, each under the external-write tier with the owner present for the supervised run.
- **Next deliverable and done-when:** Phase 0's D1 and D2 run, their answers written into
  Verified Assumptions with evidence and logged, and the ADR of M5.1a accepted on `main`.
