# croft — agent directives

## Identity (workspace architecture)

**Scope:** THE Croft Call client — shared Rust functional core + android/web/apple shells (docs/adr/0001–0003).
**Not this repo:** the contract (consumer of connect's); admission decisions (croft-stack); storage accounting (CISS).
**Provides:** the client apps. **Consumes:** connect contract, relay admission, the key layer over MLS.
Card + altitudes: `CroftC/.claude/ARCHITECTURE.md`.

The Croft client: one shared Rust core, thin per-platform shells. These sit **on
top of** the global coding-agents practices (`~/.claude/coding-agents/`) — TDD,
type safety, fail-loud — and add only what is specific here. Git identity:
chasemp (`chase@owasp.org`, `github-personal`).

**Status: the shared core is real; the android app runs and is released.**
`core/social-tree-core` holds the governance fold and the admission
machinery (E117 P1–P4: CONTESTED, real Ed25519, §7.6.4 removal kinds, the
token/admission facts), `ports/keylayer-openmls` realizes the KeyLayer port
on real openmls — both admission paths green end-to-end at loopback
(`ports/keylayer-openmls/tests/loopback_e2e.rs`); **`shell/` has its first
occupant — `shell/apple`, the macOS calling window (R4, 2026-09-15)**. **P7 S0 landed 2026-08-26 and the core is now reachable from a
shell.** `ports/store-redb` is the redb store, promoted out of the discovery
corpus and re-earning its 58 tests here rather than inheriting them; `ffi/`
holds the uniffi surface — one `ChatSession` object with the substrate
instance and its ports beside it, driving `chat-core`'s update/project loop.
Both halves of that phase were RUN, not inferred: a Kotlin JVM test does
create-group → send → project through the generated bindings (7/7,
`make bindings`), and the arm64 emulator `dlopen`s the cross-compiled
`libcroft_ffi.so` and resolves our symbol (`make ffi-android`). Refusals cross
as typed Kotlin exceptions carrying their detail — **corrected by S1**: uniffi
builds a generated exception's `message` from the variant's FIELDS, so the
fieldless variants (`NoGroupSelected`, `EmptyDraft`) crossed with an EMPTY
message until every variant gained a `reason` field. The typed exception was
always there; the sentence was not. **Until D3 (2026-09-21) the calling app called none
of it** — the P7 standing constraint held every phase additive while croftcall baked; since
D3 the calling app runs on `call-core` through `croft-ffi`, and the chat surface stays out
of its APK. **R1 landed
2026-09-14 (`core/call-core`):** the camp and dial admission rules now exist in Rust as
a pure pond, a port of `CampAdmission.kt` / `DialAdmission.kt`, graded by the same
`docs/ENFORCEMENT-SCENARIOS.md` rows (`RUST:` pins beside `PIN:`, walked by
`core/call-core/tests/enforcement_matrix.rs`). **R2 landed
2026-09-14 (`ports/call-transport-iroh`, ADR-0004):** the calling endpoint lifecycle —
bind with a persisted key, camp with a pass, dial, accept, hang up — as a SIBLING port of
`transport-iroh` (whose relay severance stays structural), with R0's rule enforced at the
endpoint through `call_core::dial::rebind`. The §15 defect is now a `cargo test`: the
`:live` regression reproduced it against a port without the rule (ten `no_token` refusals
in ten seconds on the staging journal) and not against the port with it. **R3 landed
2026-09-15 (`bin/croft-arc`):** the headless arc — app-password session (refused with words
when dead, never rendered as signed in), this device's endpoint record under its own rkey,
a self-minted camping pass, camp, dial or wait, hang up — RUN against production with no
phone: two processes on one laptop earned `admitted … sponsorship=BudgetBytes(262144)`,
connected through the relay, and hung up with the endings verbatim. R1's rules and R2's
port now have a production caller, so the expiry clause is discharged. **R4 landed
2026-09-15 (`shell/apple` + `ports/call-session` + `ffi` `CallSession`):** the arc's steps
became a library both drivers share, the calling object crossed the FFI beside `ChatSession`
(one cdylib, both iroh integrations), and a SwiftUI window RAN the arc on production from
buttons — sign in, camp (`admitted … sponsorship=`), dial the arc, hang up, the screen
reading what the core worded. The call-core-and-apple-shell plan is complete. **D3 landed
2026-09-21: the Android calling app runs on the core.** Its camp and dial decisions are
`call-core`'s and its endpoint is `call-transport-iroh`'s, both through `croft-ffi`'s
generated Kotlin; `computer.iroh` and `libiroh_ffi.so` are gone from the APK (one iroh per
phone). Device-verified on the Pixel against production in both directions (runbook §17:
camped under enforce, one-tap call, incoming call, both E129 endings verbatim, no relay
line after the admit); phone-to-phone over our port on both sides RAN the same evening
(runbook §17, both directions, `118102b`), and the relayed call — Pixel on LTE, Samsung on
Wi-Fi — on 2026-09-23 (runbook §17, `ce9d0bc`). The shipped v0.5.0 still carries upstream iroh-ffi and the §15 dial defect; the
release that carries D3 is v0.6.0, the owner's cut. **The backbone moved under it
2026-09-24 with no client change: relay + admit v0.2.1** (croft-stack — jsonwebtoken 11 for
the camping pass, k256/p256 0.14 for the service-auth proof), staging first, then
production; the Samsung camped through the new admit on 8443 the next morning
(`denied no_token` ×3 → `admitted … BudgetBytes(262144)`, croft-stack
`sessions/2026-09-24-crypto-majors-v0.2.1.md`).
**P7 S1 landed 2026-08-27: the surface exists and runs on a device.**
`android/social/` is a SEPARATE dev-only module (owner chose a module over a
product flavor, so `:app`'s variant names and every runbook command stay
exactly as they are) with its own applicationId, so both apps sit on one device
without replacing each other. It was driven on the arm64 emulator end to end —
found a group, selected, typed, sent, read the line back through the real
bindings over a real redb store — and the calling app's APK contains **zero**
entries matching `ing/croft/social` or `libcroft_ffi`, with its native
libraries unchanged. 164 calling-app tests green and untouched, 26 social tests
green, nothing skipped. E116's four presentation obligations are landed and
pinned. **P7 S2 CLOSED 2026-09-08/09: sealed chat runs between two real phones.**
MLS state **persists** (openmls's `StorageProvider` over redb,
`ports/keylayer-openmls/src/store.rs` — the probe P0-2 required found upstream's
sqlite provider does **not** support wasm32, so it would have capped S5), and
sealed chat crosses the FFI with the JVM checkpoint green. The transport is
**iroh-gossip, Rust-side** (`ports/transport-iroh`) with `RelayMode::Disabled`
and no discovery service: peers are learned only from a pairing code a person
carries, so no relay is contacted by construction rather than by care. Q2's
stated premise was FALSE — this workspace had no iroh, and the Kotlin artifact
the calling app carries ships zero gossip classes — and the owner chose to
honour Q2 in Rust anyway (2026-08-27); measured cost, `libcroft_ffi.so` 6.3 MB
-> 29.6 MB. A group's **record** travels as a third artifact kind, offered
inline or by locator (the locator form is decoded and refused; no fetcher is
written because nothing can exercise one yet). Accepting a record is a **bounded
exchange, not a scan**: `readRecord` reports what it claims and folds nothing,
`acceptRecord` folds, and a person decides between them — declining is a real
outcome. **Rungs 1-6 of `ops/RUNBOOK-s2-two-device-sealed-chat.md` are GREEN on
hardware** and recorded there: both apps installed with the calling app
fingerprinted untouched, real MLS at epoch 0, the two-code pairing exchange, the
epoch advancing 0 -> 1, sealed messages crossing BOTH ways with the sender's
principal rendered from inside the envelope, and — rung 6, the one the phase
exists for — both devices force-stopped and relaunched, after which the
restarted host sealed a message the OTHER device opened. The run found **six
defects no tier below it could reach**, two of them silent on the device that
had the problem (no INTERNET permission; a pairing code that could not carry the
group id; a Welcome-seated device that never persisted its group id; a host with
no credential for its own invitee, forgotten again on restart; the composer
behind the keyboard; Send under the navigation bar) — each now fixed with a test
that fails without the fix. **E141 is confirmed on hardware and is not a bug:**
the two phones name the same group differently, because titles are local truth
and are never folded. Not run: **rung 7**, the departure and token-return arc,
which is still not built. **The owner's baseline ran 2026-12-22 on `main`** (same runbook,
"The owner's baseline"): with one group the exchange is green both ways; a second group made
on a phone silently breaks the first (the sender is told nothing, the other phone refuses
on a group-ID mismatch); a message sent while the other app is stopped shows as sent and is
lost; and after a restart the two phones do not find each other. Those three are the
"before" the delivery engine is measured against.
 The **android
app** — the inherited croftcall client — builds, launches, and is published as
**`v0.5.0`** (Latest, 2026-08-28 — call-time admission end to end; the
prior **`v0.4.0`**): camps on **our relay** (`relay.croft.ing:8443`),
reports the live connection path, redeems exchange invite links (Phase 11
M1, contract §6), and proves caller identity via **atproto OAuth**
(Phase 11 M3: sign-in from the This-device card → durable `provenDid` →
a derived callability line on the callee card). Rungs 0–3 of the
two-device ladder and Phase 11 M1–M3 are all validated on real devices,
2026-08-17 (`ops/RUNBOOK-two-device-call-test.md` §8/§5-rung-3;
`plans/2026-08-17-2-plan-m3-identity-proof.md` close-out). **M4 is
complete and released in v0.5.0** (plan `plans/2026-08-20-1-plan-m4-call-time-admission.md`;
CHANGELOG `[0.5.0]`). How it got there: D3
is decided, the relay side is built (croft-stack Phase 8 — `/grantCall`
mints sponsorship+scope tokens), and client chunks M4a+M4b are landed
with the **workflow harness** (`android/.../workflow/` — journey tests
over the real ports against `FixtureExchange`; first-class per the plan).
M4c (mint-at-dial) is landed, and **M4d's first device run is done
2026-08-21** (runbook §11): real mint from a phone, minted-token dial
(EndpointId stable), live revocation refused with words, recovery.
O1 was decided AND built 2026-08-21/23 (croft-stack: `/campToken`
behind a pluggable proof seam; the TLS staging listener enforces live
on relay.croft.ing:8444 running the v0.2.0 candidate), and **M4e
(camp-at-attach) landed under tests 2026-08-23**: `CampAdmission` +
`Admit.campToken` + the ViewModel trigger — the pass is the cache
(wire `expiresIn`), refusals camp tokenless with words. **The three
call-endings landed under tests 2026-08-23 (E129)**: the app holds the
live Connection, a closed()-watcher ends the state honestly (before it,
a remote ending left the UI stuck at Connected), Hang up closes with
"you ended the call", and Ended keeps the endpoint bound — still
camped, still callable. **The §12 enforce rehearsal RAN
2026-08-24, all rungs green** (runbook §12 results): refusal on
hardware, the self-minted camping pass admitted with attribution, the
first fully-enforced call (both sides holding passes), the endings'
words verbatim on both screens, and the sign-out negative. The run's
find — a refresh-token race between the foreground refresh and the camp
mint — was reproduced in the harness and fixed the same session
(single-use rotation in the fixture, `freshAccessToken` serialized).
The operational distance then closed (2026-08-25/26): **v0.5.0 is
released** (promoted from rc.2 2026-08-28 after the published APK passed
the two-device production test), croft-admit is ACTIVE on the box, and
§13 steps 2+4 RAN. E153 (2026-08-28/30) then corrected the record: the
attributed `usage` lines proved tokens were PRESENTED, not verified —
production was silently running relay v0.1.1, which refused every pass.
Fixed (the genuine v0.2.0 converged, `8e287cb7…`), and the same night —
**2026-08-30 — THE ENFORCE FLIP: production `relay.croft.ing:8443` runs
`admission = "enforce"`**, flipped on fresh evidence (a production-minted
pass admitted via probe AND a real 0.5.0-rc.2 client refusing→minting→
`admitted … sponsorship=`) and verified live after (tokenless refused
with words; signed-in re-mint admitted; signed-out honestly unreachable).
Tokenless clients (≤v0.4.0) no longer reach the relay — v0.5.0
camp-at-attach is the client. Full record:
croft-stack `sessions/2026-08-30-enforce-flip.md`.
E135(a) (screen honesty) is FIXED and device-verified both ways 2026-08-28: `Endpoint.online()` is the reachability truth (`addr().relayUrl()` and `watchHomeRelay` were refuted on hardware — JOURNAL 2026-08-28); the
**enforcement scenario matrix** is landed and gated in BOTH repos
(`docs/ENFORCEMENT-SCENARIOS.md` here + croft-stack's, each walked by a
test). Remaining, in order: the session-state work (E135(b) reframed as client
session state, with E113 — `plans/2026-09-28-plan-session-state.md`, ACCEPTED
2026-10-26); the v0.6.0 cut; E128 (the logcat tracing sink the Pixel relay flap needs to
name its reason), then the flap run again; then E125 (E126 and E127 are
done — discovery `alpha/ROADMAP_TODO.md`). §13 step 3 is retired as written: a staging
run is scoped to the wrong-key refusal only. Do not
describe anything else here as working until it has been run.

## Read before writing code

1. `docs/adr/0001-client-architecture.md` — the shape, and why. Adopted from
   `discovery`, where it was Accepted 2026-06-22 and demonstrated in code first.
2. `docs/PLATFORM-POSTURE.md` — **before writing any user-facing claim about
   background, offline, or P2P.** The constraints there are platform policy, not
   gaps to engineer around.
3. `docs/CONTRACT.md` — the calling contract lives in `CroftCommunity/connect`,
   not here. This repo consumes it.

## The rules that are load-bearing

- **The core stays pure.** No I/O, no async, no clock, WASM-clean. One `async fn`
  in a core destroys the property that makes the whole architecture testable, and
  a clock read is the classic slow rot. If a core needs the time, it is an
  effect.
- **Effects are data.** `update` is `(model, intent) -> (model, Vec<effect>)`. A
  core emits a request; the shell performs it and feeds the result back as a new
  intent. An awaited port call cannot satisfy that signature — that is the point.
- **Ports are held by the shell, never called by a core.**
- **Per-pond cores.** Do not grow a god-core. A pond's concerns live in its own
  core, never smeared across a shared one.
- **Calling is a capability, not a pond**, and attaches to the *rendered
  principal* seam. If you find yourself integrating calling into a specific
  pond's core, stop — that is the wrong seam and it will multiply.

- **A surface never claims a capability it has not confirmed, and never reports
  an outcome it did not observe.** Two halves of one rule, and both halves have
  cost us device runs.

  *Claiming.* Derive the claim from a live signal, never from stored intent.
  `Endpoint.online()` is reachability; `addr().relayUrl()` is the relay we
  *asked* for and keeps saying so while an enforcing relay refuses every attach
  (E135(a), refuted on hardware 2026-08-28). A cached OAuth session is not a
  session — a dead refresh token still rendered as `Signed in` while the phone
  was unreachable (§15.2).

  *Reporting.* The absence of an error is not evidence of an effect. An
  operation that returns a count must have that count read: an Accept that folds
  nothing is a different outcome from an Accept that folds everything, and
  rendering them the same is the same lie in miniature.

  **Why this is a rule and not four bug fixes.** Four defects across two
  independent sessions share one shape — the device with the problem believes it
  is fine and the peer experiences only absence (P7 S2: a Welcome-seated phone
  that forgot its group on restart, a host with no credential for its own
  invitee; §15: the two above). Every one cost a two-device run to find, because
  a surface reporting from its own optimism is green at every tier below
  hardware. Calling learned this and has the rule; the social side met the same
  shape twice without it.

  **How to satisfy it.** Ask what would be true if the capability had silently
  lapsed, and make the surface read *that*. If the answer is "nothing observable
  would differ", the signal does not exist yet and building it is the work — do
  not paper it with a stored flag.

## Commit gates — a ratchet, not a wall

Gates here **tighten as the repo gains the capability to enforce them**. Writing a
gate you cannot yet run is theatre; skipping the ratchet is how a repo arrives at
1.0 with no gates at all. So each is recorded with the trigger that turns it on.

**Enforced now:**

- **G1 — the commit says why.** Descriptive prose in the house voice, naming the
  reasoning and anything that turned out false. Not Conventional Commits; the
  estate's history reads as prose and consistency beats convention here.
- **G2 — no claim that something runs until it has been run.** The README, the
  changelog and this file track what runs and what does not — the android app runs
  and is published as `v0.5.0`; on `main` it runs on the shared core (D3, 2026-09-21,
  runbook §17), which no release carries until `v0.6.0`. When that changes,
  the change ships in the same commit as the thing that made it true.
- **G3 — checksums never regress.** Once a value replaces `UNSET`, a commit that
  reintroduces `UNSET` is a defect, not a rollback.
- **G4 — environment changes are journalled.** `ops/JOURNAL.md`, with the reason
  and the outcome including failures.

**Turns on when there is code to run it against:**

- **G5 — `make verify` green.** Trigger: `make bootstrap` has been run
  successfully once, by anyone. Until then a fresh clone cannot pass it and it
  would only train people to skip gates.
- **G6 — `make gate` green** (verify + `cargo test` + unit tests). Trigger: the
  first core lands.
- **G7 — CI runs the same `make gate`.** Trigger: G6. The workspace rule from
  `.claude/CI-PATTERN.md` applies — a workflow without a `pull_request` trigger is
  a notification, not a gate, and a gate nobody has watched fail is
  indistinguishable from one that is not wired. **Watch it fail before trusting
  it.**
- **G8 — contract compatibility.** Trigger: the first shipped app that speaks the
  deep link. A contract change then requires a stated version and a visible
  degrade path (`docs/VERSIONING.md` clock 2).

If you find yourself wanting to skip a gate, the honest move is to move it back
down the ratchet with a recorded reason — not to bypass it quietly.

## The environment refuses, it does not warn

`env/` declares the toolchain; `env/verify.sh` **exits non-zero** on drift. That
is deliberate: `fun` shipped `.nvmrc` *and* an `engines` field, both of which only
warned, and a developer ran the wrong Node for a full day while CI stayed green.

- `make bootstrap` — zero → working, idempotent
- `make verify` — refuses on drift; run it when anything is strange
- `make emulator` / `make emulator-nuke` — the AVD is a definition, not a pet

**Never type a checksum from memory.** `make record-checksums` fetches them from
the publisher. A guessed checksum looks like verification and performs none —
that is strictly worse than the honest `UNSET` that fails the gate.

**Resolve Rust through `rustup which`, never bare `cargo`.** Homebrew's cargo
shadows rustup on PATH and has no wasm std. `rust-toolchain.toml` pins the
channel; it exists because `verify.sh` caught this repo resolving to `stable` on
its very first run.

## The emulator: what it can and cannot tell you

`arm64-v8a` is **required, not preferred**. An x86_64 image can mask a native
library packaging bug that arm64 reproduces — precisely the class of bug in the
inherited croftcall client. A wrong ABI makes the emulator lie.

It **can** answer: startup and linkage failures, UI, deep-link intent handling,
anything relay-mediated. It **cannot** answer whether a real call connects —
emulator networking is NAT'd through the host, so direct holepunching is
unrepresentative and emulator-to-emulator is a topology that exists nowhere.
**Emulator is the iteration surface; two real devices are the proof.**

`make screenshot` captures the screen from a *headless* emulator, so UI can be
inspected without a window and without a human. Reserve human eyes for judgment —
feel, layout, whether it is right — not for confirming something drew.

## The android app (inheritance complete)

`croft/android` is **the** Croft Call app. The croftcall client inherited from
`CroftCommunity/connect` now lives here and launches (the E100 launch crash was
rooted — see `discovery` ROADMAP_TODO **E100**; `make crash` reads the buffer if
it recurs). `connect/android` is **retired** as a stopgap — its last release is
connect **v0.2.0**, no further development there. The two apps are now one.

Contract **v2** (per-device `listRecords` + the capability model) is landed and
canonical on connect `main`; `DeepLink` here captures its `device`/`grant` params.
The client's Phase 11 work is specified in `CroftCommunity/connect`
`docs/PHASE11-HANDOFF.md`; of its items, ticket redemption (M1, v0.3.0),
the callability resolver (M2), OAuth identity proof (M3, v0.4.0) and
call-time admission (M4, v0.5.0, with croft-stack's relay enforcing since
2026-08-30) are **shipped and device-validated** — the engine lives in
`android/.../caps/` behind injected `Http`/`HttpForm` ports, effects at
the edges. Build against v2, never the
single-record shape.

## Concurrent sessions (workspace norm)

Multiple agent sessions share the `CroftC/` workspace. Do multi-turn work in a dedicated
worktree — `git -C croft worktree add ../worktrees/<feature>/croft -b claude/<feature>` —
never in this checkout (loose files get swept into unrelated commits; stage by path, never
`git add -A`). Contested surfaces here — claim in `CroftC/.coordination/claims/` before
touching: **landing on `main`**, the contract consumption surface (`docs/CONTRACT.md` — connect owns the canonical contract). Full protocol and the reasons behind it: `CroftC/.claude/COORDINATION.md`.
