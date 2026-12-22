# croft

The Croft client. One shared functional core, thin per-platform shells.

**Status: the core is real through P4 — the governance fold plus the admission machinery, with real openmls behind the KeyLayer port (both admission paths green at loopback); the android app runs and is released.**
`core/social-tree-core` — the Drystone social-tree substrate (the governance
fold, CONTESTED, charter-quorum resolution, the wire codecs) — landed at E117
Phase 2, extracted from the discovery corpus's mutation-vetted experiment and
pure by mechanical enforcement (no storage, no clock; wasm32 and
no-default-features CI arms). `make gate` is armed (G6) and green; CI runs the
same gate (G7). The layering — foundation vs ponds, the two admissions, the
effect-composition rule — is ADR-0002. Three per-pond cores stand on it: `core/call-core`,
`core/chat-core` and `core/feed-core`. The **android app** — the inherited
croftcall client — builds, launches, and is published as **`v0.5.0`** (Latest):
it camps on the croft relay (`relay.croft.ing:8443`), reports the live
connection path, redeems exchange invite links, and proves caller identity
via atproto OAuth, surfacing derived callability on the callee card
(Phase 11 M1–M3). Rungs 0–3 and those milestones validated on real devices
2026-08-17. **Phase 11 M4 (call-time admission) is complete and released in
`v0.5.0`** (CHANGELOG `[0.5.0]`): the mint client, proof acquisition,
mint-at-dial and camp-at-attach, with a first-class workflow test harness;
both proof paths (ticket possession and OAuth-proven identity) were
device-validated 2026-08-21, including live revocation ("this invite has
been revoked", no dial) and recovery (see
`plans/2026-08-20-1-plan-m4-call-time-admission.md` and
`ops/RUNBOOK-two-device-call-test.md` §11). **On `main` the app is rebuilt on
the shared core** (D3, 2026-09-21: its camp and dial decisions are
`call-core`'s, its endpoint is `call-transport-iroh`'s, through `croft-ffi`;
runbook §17). No release carries that yet — `v0.5.0` predates it, and the
next cut is `v0.6.0`.

**The calling arc runs from a laptop, against production, with no phone (R1–R3 of the
call-core plan, 2026-09-14/15).** `core/call-core` holds the camp and dial rules as a pure
pond graded by the same enforcement matrix as the Kotlin; `ports/call-transport-iroh` is
the calling endpoint as a sibling port with "a dial never lowers admission" enforced at
the endpoint (ADR-0004); and **`croft-arc`** is the headless instrument that walks the
whole arc — sign in with an app password, publish this device's `ing.croft.iroh.endpoint`
record under its own rkey, self-mint a camping pass at `admit.croft.ing`, camp on
`relay.croft.ing:8443`, then wait to be dialled or dial a named peer, hold, hang up —
printing each step with the endpoint's short id so a run lays beside the relay journal:

```sh
CROFT_ARC_HANDLE=… CROFT_ARC_APP_PASSWORD=… cargo run -p croft-arc -- callee --wait 120
CROFT_ARC_HANDLE=… CROFT_ARC_APP_PASSWORD=… cargo run -p croft-arc -- call <handle> --device croft-arc
```

Credentials are needed only on the first run (the session, key and pass persist under
`~/.local/state/croft-arc`); a dead session is refused with words, never rendered as
signed in. RUN, not inferred: two `croft-arc` processes on one laptop earned
`admitted … sponsorship=BudgetBytes(262144)` on the production journal, connected through
the relay, and hung up with the E129 endings verbatim (`bin/croft-arc/tests/live_arc.rs`,
`:live`). D3 (2026-09-21) then moved the Android app onto this core.

**The same arc from a macOS window (R4, 2026-09-15).** `shell/apple` is `shell/`'s first
occupant: a SwiftPM package — `CroftCall` the SwiftUI window, `CroftCallKit` the controller
it drives, `CroftFFI` uniffi's generated Swift over `libcroft_ffi` — over `ports/call-session`,
the arc's steps as a library the binary and the window both drive. Sign in, Camp, Dial or
Answer calls, Hang up; the screen shows the session line and the presence line as the core
worded them (`camped on …` / `NOT camped on any relay; calls cannot reach this endpoint`)
and re-asks the endpoint every five seconds. RUN against production from the buttons:
`admitted … sponsorship=` for the window's endpoint on the Camp click, a call to the arc,
*call ended: you hung up*.

```sh
make shell-apple                      # build the cdylib, generate Swift bindings, run the shell's tests
shell/apple/.build/arm64-apple-macosx/debug/CroftCall
# two instances on one laptop: CROFT_CALL_STATE_DIR=… CROFT_CALL_LABEL=… (see shell/apple/README.md)
```

**The Android calling app runs on the core (D3, 2026-09-21).** `android/app`'s `CampAdmission`
and `DialAdmission` delegate to `call-core` through the generated Kotlin bindings, and
`CallPeer` holds `CallEndpoint` over `ports/call-transport-iroh` — upstream iroh-ffi is gone
from the APK. Two generated inputs the build needs: `make bindings` (the Kotlin source and the
desktop cdylib the JVM tests load) and `make ffi-android` (the arm64 `.so`, dlopen'd on the
attached phone). Device-verified on production (runbook §17).

**The core is now reachable from a shell (P7 S0, 2026-08-26).** `ffi/` is no
longer a placeholder: a Kotlin JVM test drives create-group → send → project
through the generated uniffi bindings, over `chat-core`'s update/project loop
and the promoted `ports/store-redb`, and the arm64 emulator loads the
cross-compiled `libcroft_ffi.so` and resolves its symbols. `make bindings` runs
the first; `make ffi-android` runs the second and refuses to pass on a
non-arm64 device or with no device attached. Before D3 nothing in the android app called
any of it; since D3 the calling app loads `libcroft_ffi.so` for its call path only.

**The surface exists and runs (P7 S1, 2026-08-27).** `android/social/` is a
separate dev-only app module, driven end to end on the arm64 emulator: found a
group, selected it, sent a message, read it back off the timeline through the
real bindings. It carries E116's four presentation obligations — the factual
fork statement, the exposure disclosure, the three response registers with mute
the lightest, and returner-side "admission voided" legibility — each pinned by
tests that also check what the words must NOT say. The calling app's APK
contains none of it, because the code is not in that module's dependency graph.

**Sealed chat runs between two real phones (P7 S2, closed 2026-09-08/09).**
MLS state persists across restarts — openmls's `StorageProvider` implemented
over redb — and the invite path folds the governance decision first, minting its
enactment slip from that folded state, so the crypto cannot seat someone the
record never admitted.

The transport is **iroh-gossip, device to device**, with the relay disabled and
no discovery service: a phone learns where to reach another only from a pairing
code a person carried across, so no relay is contacted by construction rather
than by care. An invite hands over two things — the MLS Welcome, and the
group's **record** as replayable signed assertions, because a Welcome alone
seats a device in the lockbox and leaves it absent from the record. Accepting
that record is a bounded exchange rather than a scan: the joining phone is shown
what the record claims, and folds nothing until a person accepts. Declining is a
real outcome.

Rungs 1–6 of `ops/RUNBOOK-s2-two-device-sealed-chat.md` are **green on
hardware** and recorded there — including rung 6, where both phones are
force-stopped and the restarted one seals a message the *other* device opens.
The run found six defects no lower test tier could reach, two of them silent on
the device that had the problem. Rung 7, the departure and token-return arc, is
**not built and not run**. The owner's baseline of 2026-12-22 (same runbook) re-ran the
exchange on `main`: green with one group; a second group on a phone silently breaks the
first; a message sent to a stopped app shows as sent and is lost.

## The shape

```
SHARED (pure, no I/O, no async, no clock — WASM-clean)
  core/      per-pond domain cores:  (state, intent) -> (state, effects)
  shell/     cross-platform composition — owns the "rendered principal" seam
  design/    tokens and primitives
  ports/     the I/O contracts as traits; held by the shell, never called by a core
             — plus their realizations, which are NOT pure and say so:
             keylayer-openmls (MLS), store-redb (durable local state)

PER-PLATFORM SHELLS (thin — the only place platform code lives)
  web/       leptos/wasm + effects
  android/   kotlin + effects          ← first target
  apple/     swift + effects           ← follows android
  ffi/       uniffi bindings for the mobile shells — one ChatSession object
             holding the substrate instance with its ports beside it
```

Effects are **data**, never function calls. A core emits an effect request; its
shell performs it and feeds the result back as a new intent. That is what keeps
the core pure, synchronous, testable, and WASM-clean.

The full reasoning is `docs/adr/0001-client-architecture.md`. It is adopted, not
invented here — the decision was made in `discovery` on 2026-06-22 and
demonstrated in code across three platforms before this repo existed.

## What continuity means here

You get **logic continuity, not UI continuity.** Every shell consumes the same
core verbatim, so behaviour cannot drift between web, Android and Apple. The UI
is deliberately native per platform: desktop reuses the web shell because it is a
browser engine anyway, mobile does not, because lifecycle, background execution
and P2P cannot be driven from a webview.

## Calling is a capability, not a pond

A pond has a timeline, a population, an idiom. Calling has none — it is an
**action on a principal**. So it lives in `core/call-core/` and attaches to the
shell's *rendered principal* seam: wherever a view model carries a DID, the call
affordance can attach. One seam, not one integration per pond.

The directory site that resolves handle → endpoint is a separate thing that
stands on its own (`CroftCommunity/connect`); calling here is the integration
with it, not a copy of it.

## Platform posture

Read `docs/PLATFORM-POSTURE.md` before promising anything about background
behaviour. Short version: iOS cannot hold a background socket, so device-to-device
P2P is opportunistic, never deterministic, and the honest promise is **best
effort, stated plainly — and not forever.**

## Environment

`env/` is the toolchain as code: pinned versions, checksums, one command up, and a
verify step that **refuses** rather than warns.

```
make bootstrap     # zero -> working, idempotent
make verify        # diffs installed against declared; exits non-zero on drift
make emulator      # create/boot the AVD from its definition
make emulator-nuke # destroy it — restoring is meant to be a non-event
```

The point of pinning is not rigidity. It is that a wrecked environment is one
command from restored, so experiments stop being scary.

## How this repo keeps its own records

The infrastructure is treated as a product in its own right, because scaffolding
that grows without a record becomes archaeology.

| File | Answers |
|---|---|
| `CHANGELOG.md` | what changed for a consumer |
| `ops/JOURNAL.md` | what we did to the environment, and **why** — failures included |
| `docs/VERSIONING.md` | three clocks: the product, the contract, the toolchain |
| `CLAUDE.md` → Commit gates | what must be true to commit, and when each gate turns on |

The journal's rule is the one that carries the weight: **record the reason, not
just the command.** A command without its why is archaeology; a reason without its
command is a story.

Gates **ratchet** — each is recorded alongside the trigger that turns it on, so
the repo neither pretends to enforce what it cannot yet run, nor drifts to 1.0
with no gates at all.

## Licence

AGPL-3.0, matching the rest of the Croft estate.
