# Identity and pairing — a persona root, signed clients, the one card, the archive, invitations

date: 2026-12-21
**Status: DRAFT.** Pass 1 and its gap-analysis step done 2026-12-21; next Pass 2. Nothing below is started. This is one plan of a family; it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestone M3.
**Waits on:** the parent plan ACCEPTED (M0.6; which work of the family may start earlier is an owner question in the walk, and nothing in this plan is a candidate); the delivery engine through M2; the rename of `DeviceId` to the spec's "client", which true-up item 10 files as croft work and which no plan or TODO carries yet (open question 2). This plan is the client half of what the true-up calls "identity flows from the persona" (items 10, 12, 13, 42); the spec half is applied by the application pass in discovery.
**Standing principle (first line of every milestone):** all with local authority, REQUIRING no
central authority or processing, BUT able to leverage it when desired.
**Evidence:** every Success and Exit states `tag (fidelity rung, stand-ins)` in the spec's A.9
terms (plan decision 23). **Paths:** paths are relative to this repository (croft) unless they start `alpha/` or `beta/`, which are in discovery; `§` and `P2:` cite the Drystone spec in discovery `beta/drystone-spec/`.

## Problem Statement

Identity in the social app is a throwaway 32-byte device key in a plain file, and principal id
equals device id. There is no persona root, no signed client credential, no descent verified, no
archive and no camera pairing. Pairing is a typed 569-character code. An invitation to a group
rides gossip with nothing binding it to a person the newcomer knows. A lost phone loses
everything.

## Approach

A root key the person holds; client credentials it signs; the one pairing card decided on
2026-09-08 with a chat section; camera scan; a pairing record that says how and when; a
protected archive; invitations decided by a table with one outcome per row; the own-device ring
formed on hardware. Pairing with a person is also adding them to one's social graph, which the
social-graph plan owns and this plan's pairing record feeds.

## Reasoning

Parent plan decisions 9, 27, 30, 32, 33, 39. Pairing comes after the hostile network at the
owner's word ("after's fine"), and the whole scenario library re-runs on signed credentials when
it lands. Out of scope here and still owed by this plan's next revision, named so they are not
lost: revoking one client credential (a stolen phone), root compromise and rotation, invite
expiry and replay policy, whether the root itself signs invites, and the published record
(did:webvh) that connect's E161 depends on.

## Verified Assumptions

Checked 2026-12-21 against the croft worktree at `739c50a` (croft `origin/main` `97c41eb`; the
only difference is the social-app plan file) and discovery `origin/main` `1c3be6b`. Re-check
before relying; anything not listed here is unverified and is a discovery task (D1–D7) or an open
question below.

| # | What | Evidence |
|---|---|---|
| V1 | The MLS credential is a bare `BasicCredential` whose identity bytes are the 32-byte principal; nothing signs it but the leaf's own key | `ports/keylayer-openmls/src/identity.rs:59-64` |
| V2 | Credentials are read in exactly three places, each asking only "is this 32 bytes": a key package (`lib.rs:119-129`), a member lookup (`lib.rs:363`), a staged commit's `joiner_lineage` (`lib.rs:452-454`, carried out at `:481`). No descent is checked anywhere | `ports/keylayer-openmls/src/lib.rs`; `credential_principal` at `identity.rs:109` |
| V3 | The session makes principal and device the same bytes: `PrincipalId::new(signer.device_id().0)` | `ffi/src/session.rs:138`; doc comment `:123-125` says they are "genuinely different" things collapsed for now |
| V4 | The session registers `DeviceId(principal bytes)` → `PrincipalId(principal bytes)` for every seated member | `ffi/src/session.rs:384-392` |
| V5 | A device→principal seam already exists in the core as a registry: `CredentialResolver::resolve(device, principal)` | `core/social-tree-core/src/ports/mod.rs:100-101`; `RegistryCredentialResolver` at `ports/ed25519.rs:104-128` |
| V6 | Two `DeviceId` and two `PrincipalId` types exist (model and ports) | `core/social-tree-core/src/model.rs:62,74`; `ports/mod.rs:20,24` |
| V7 | The social app's identity is 32 random bytes in a plain file, `social/device.key` under the app's files directory | `android/social/src/main/java/ing/croft/social/SocialActivity.kt:190-195` |
| V8 | `PairingBlob` version 2 is {dial card, key package, group id}; base32 without padding; a 4-byte blake3 checksum with the domain string `croft/s2/pairing-blob/v1` | `ports/transport-iroh/src/pairing.rs:39` (version), `:62-71` (struct), `:16-19` (base32), `:21-26, 93, 128, 260-265` (checksum); pins in `ports/transport-iroh/tests/pairing_pins.rs` (226 lines) |
| V9 | The transport crate treats the key package as opaque and states it must know nothing about MLS | `ports/transport-iroh/src/pairing.rs:28-30` |
| V10 | The FFI pairing entry points are `GossipLink::pairing_code` and `read_pairing_code` | `ffi/src/link.rs:148, 269`; pins `ffi/tests/link_pins.rs:83, 102` |
| V11 | The app holds the paired peer in memory only and shows the code as selectable text | `SocialSurface.kt:44, 131-132, 148-149`; `SocialScreen.kt:321-322` (the "569-character" comment) |
| V12 | The social manifest asks for INTERNET and ACCESS_NETWORK_STATE only; no CAMERA | `android/social/src/main/AndroidManifest.xml` (read in full) |
| V13 | croft has no QR, barcode, argon2 or BIP39 dependency | `grep -cE 'name = "(argon2\|bip39\|qrcode)"' Cargo.lock` → 0; `grep -rnE 'zxing\|mlkit\|barcode'` over croft → 0 hits |
| V14 | `zeroize` is in the lockfile only transitively; no croft crate names it. The existing signing key relies on ed25519-dalek's zeroize-on-drop | `Cargo.lock` (1 entry); `core/social-tree-core/src/ports/ed25519.rs:6` |
| V15 | `EncryptedSharedPreferences` + `MasterKey` is the calling app's pattern, on `androidx.security:security-crypto:1.1.0-alpha06`; the social module does not use it | `android/app/src/main/java/ing/croft/call/identity/IdentityStore.kt:17-23`; `android/app/build.gradle.kts:109` |
| V16 | `KeyCustody` is a name only: ADR-0003 Decision 5 names it as a separate future port and forbids a state-export method on `KeyLayer` | `docs/adr/0003-keylayer-port.md:110-120`; `core/social-tree-core/src/ports/keylayer.rs:23` |
| V17 | Device-local, never-folded facts already have a home: the group title table | `ports/store-redb/src/local.rs:16, 33` |
| V18 | A record offer is read without folding and accepted as a separate act | `ffi/src/session.rs:595` (`read_record`), `:705` (`accept_record`); invitation at `:898` (`invite`), `:980` (`accept_invite`) |
| V19 | The enforcement matrix and its Rust walker exist for calling rows; the walker reads `docs/ENFORCEMENT-SCENARIOS.md` for `RUST:` pins | `core/call-core/tests/enforcement_matrix.rs:32-33, 62-66` |
| V20 | The 2026-09-08 decision is as quoted, and carries a rule this plan must honour: "Do not offer to share a capability that cannot be revoked, or say plainly that it cannot" | `plans/2026-09-08-plan-one-stream-calling-and-chat.md:154-177`; the delivery-engine plan's M2.7 builds the take-back before the first release |
| V21 | The BIP39 spike exists and is in CI | discovery `alpha/experiments/bip39-recovery-roundtrip/`; `beta/impl/experiments/drystone-reviews-and-experiments-log.md:151` |
| V22 | The spec quotes in Grounding are at the lines now cited | discovery `beta/drystone-spec/part-2-certifiable-design.md:65, 194, 430, 768, 1156-1176`; `part-1-reasoning-underpinnings.md:165-167`; `implementation-profile.md:94, 139` |
| V23 | The repo's gate is `make gate`: `cargo test --workspace`, the Kotlin bindings, `./gradlew testDebugUnitTest` | `Makefile:73-77`; workspace members at `Cargo.toml:8` |

Not verified, and carried as discovery tasks: how openmls 0.8.1 lets an application refuse a
credential (D1); whether the card fits one QR (D2); the scanner and QR libraries (D3); every
name that M1, M2 and MH will create (D4); the Android custody medium (D5); the archive's
libraries and cost on the phones (D6); whether the enforcement walker can grade chat rows (D7).
Failure behaviour of the camera on the two phones is not observed live.

## Documentation Impact

Reverse search run 2026-12-21 (terms and hit counts in the Review Log). Each update is scheduled
in the task that makes the reference stale.

- `CLAUDE.md` (croft) — the S2 paragraph says peers are learned "only from a pairing code a
  person carries" and describes "the two-code pairing exchange"; stale at M3.2b (the card) and
  M3.3b (the camera). The status sentence about identity is stale at M3.1c.
- `ops/RUNBOOK-s2-two-device-sealed-chat.md` — rungs 3–4 type a pairing code; M3.3c adds the
  camera rungs beside them and M3.9 adds the ring rungs. Existing rungs are not rewritten.
- `docs/adr/0003-keylayer-port.md` — Decision 5 says the custody seam is "named, not designed".
  M3.5a designs it, so M3.5a records an ADR (the adr agent) that supersedes that sentence.
- `docs/ENFORCEMENT-SCENARIOS.md` — gains the invitation rows and the descent refusal (M3.1b,
  M3.7d); form depends on D7.
- `docs/PLATFORM-POSTURE.md` — read before any wording about backup or restore (M3.5c); changed
  only if the archive wording makes a claim it does not already cover.
- `CHANGELOG.md` — `[Unreleased]` entries written on the branch by each task a person can
  observe (M3.1d, M3.2b, M3.3b, M3.4a, M3.5c, M3.7c); collected at M3.6.
- `ops/RELEASING.md` — the `croft-social-v0.2.0` cut (M3.6).
- `core/social-tree-core/WIRE-REGISTER.md` — gains the pairing blob row, versions 2 and 3
  (M3.2a; parent decision 6, item 3). The archive (M3.5a) and the invitation package (M3.7a)
  are a stored format and a wire format; each adds its row in its own part (agent decision 8).
- `TODO.md` (croft) — the items this plan defers (revocation, rotation, the published record)
  are filed at M3.10.
- `android/social/src/main/AndroidManifest.xml` — the comment listing what is deliberately not
  requested gains the reason for CAMERA (M3.3b). Code, listed here because the comment is prose a
  reviewer reads.
- discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the family table's
  State cell for this plan (M3.10, by PR to discovery).
- Sibling plans that cite this plan's ids (the delivery-engine plan and the social-app plan;
  cited by task id, since their line numbers move): no id is renamed, so none goes stale. Lettered
  parts (M3.1a…) are additions under the same id.
- New files this plan adds have no references yet: grepped `PairingRecord` (2 hits, this plan
  and the parent), `allow unsigned invitations` (4 hits, this plan, the parent, the review),
  `KeyCustody` (4 croft hits, listed in V16), `croft-social-v0.2.0` (2 hits, this plan).

## Delivery shape

- **Pull requests.** One per lettered task, each on its own branch from a worktree
  (`worktrees/identity-and-pairing/croft`, branch `claude/identity-and-pairing`), merged with a
  merge commit and a `land:` subject; push and open without asking, ask before merging. The plan
  is too large for the default single PR: it spans four crates, the Android module and two
  device runs, and each lettered task leaves the system working.
- **Merge order.** As listed under Tasks; the dependency lines are the order.
- **Gates.** croft's declared gate is `make gate`, run under the pinned toolchain
  (`PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"`, resolved through
  `rustup which`, never bare `cargo`). CI runs `core-purity`, `ports-and-ffi`, `shell-apple`,
  `gate`, `security / deps`, `security / secrets`. A new dependency (D3, D6) passes
  `.claude/SUPPLY-CHAIN.md` before it is added and `security / deps` after.
- **Device runs.** M3.3c, M3.5d and M3.9 need a `testbed--<resource>` claim and a seat in the
  device queue (`bash .claude/bin/device-queue.sh --have samsung`). Locations only, never values.
- **Calendar and external dependencies.** The delivery-engine plan through M2; the test rig
  (MH); the `DeviceId` rename, which has no owner today (open question 2); the release path (M0.5) for
  M3.6. None has a date.
- **Manual steps.** The release tag for M3.6 is pushed by hand through the release path's
  workflow; the owner holds the signing backup.
- **Rollback.** Each task is one merge commit and reverts alone until M3.1c lands. After M3.1c a
  client's identity is a root and a credential: reverting the code does not give a phone back
  its earlier identity, so M3.1c and M3.1d ship together in one release and the release note
  says a v0.1.x install starts as a new persona (Decided by agent 2, below). The archive format
  (M3.5a) is a stored format from the day v0.2.0 ships: it carries a version byte and is covered
  by the format-versioning test the delivery engine builds (M1.8).
- **Unattended jobs.** None.

## Concurrency Map

All tasks sequential: every task from M3.1b on reads the credential that M3.1a defines, the
card (M3.2) carries it, and the archive, the invitation and the ring all write through
`ffi/src/session.rs`, which is one file.

## Phases

### M3 — Pairing that asserts a persona

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** A persona root the user holds, client credentials it signs, a QR that carries the
assertion, a camera to read it, a protected archive, and the device-Group admitted by lineage.

**Grounding.**
- HAVE: `PairingBlob` v2 {dial card, key package, group id}, base32 + blake3 checksum, QR-shaped,
  pinned (`ports/transport-iroh/src/pairing.rs:62-71, 16-19, 21-26, 260-265`; `tests/pairing_pins.rs`); FFI `pairing_code` /
  `read_pairing_code`; `PairingPanel` typed text with the comment "a 569-character code is not
  something anyone should have to read aloud if a camera works" (`SocialScreen.kt:321-322`);
  `pairedPeer` in memory only. Credential = `BasicCredential(principal bytes)`; `joiner_lineage` is
  the asserted 32 bytes, no chain verified (`ports/keylayer-openmls/src/identity.rs:59-64`; `lib.rs:452-454`). Key storage
  pattern: `EncryptedSharedPreferences` + `MasterKey` in the calling app (`android/app/src/main/java/ing/croft/call/identity/IdentityStore.kt:17-23`). ADR-0003
  Decision 5 names `KeyCustody` as a future port. No BIP39 anywhere in croft; a discovery spike
  did a 24-word + XSalsa20-Poly1305 round trip (discovery `beta/impl/experiments/drystone-reviews-and-experiments-log.md:151`).
  The shipped "M3 identity proof" is the atproto DID via OAuth for calling, not a persona root.
  `alpha/thinking/multi-device.md §10.1` (DECIDED 2026-06-16): independent device keys each with a
  credential signed by the lineage root; optional HD seed as lose-all-devices backup only.
- PLANNED: true-up item 42 (archive = root + signed identity mappings, HIGH priority); items 12,
  13 (root signs client credentials; signing over derivation; "one persona one vote the backstop");
  38 (published record); one-stream R6 (desktop QR a phone scans, "largely UI work"). The plan
  "identity flows from the persona" is not written. connect has nothing on did:webvh yet (E161 =
  connect #10; its TODO expects a croft S3 proposal).
- SPEC SAYS: a persona is "a root key pair standing for a single cryptographic lineage" (Part 2
  l.65); the principal key is its own CA for its clients, and adding a device is "the deliberate,
  high-trust act, for example scanning a code, that the principal then attests" (§4.5.1:194); a
  scan "binds existing trust to a key" (Part 1 §2.0:165-167); thresholds count personae by
  lineage, "more devices does not grant more rights" (l.430); device-Group admission is
  lineage-restricted at the credential-validation hook (§6.6.5:768, `Verified`); recovery backs up
  to "an air-gapped QR or printed sheet, a file export, or a blind encrypted-blob-vault", ciphertext
  only, memory-hard KDF, portable, restores "exactly the lost principal's authority and never more"
  (§7.3.9:1156-1176). Left to the implementation: root format, credential wire format, custody
  medium, archive format, KDF.
- PRACTICALS VS PROTOCOL: Android has no persona concept; the OS keystore protects a device key
  and cannot export it, so the root must be generated in software, wrapped by the OS key at rest,
  and exportable only through the archive. The spec's "principal signs each client's credential"
  needs a credential type openmls can validate at the hook: bare-signature today (profile l.94,
  139), so the descent proof rides in the credential identity bytes or an extension until the
  wire-freeze pin.

**Tasks.** Each task is the skill's "phase". Ids are unchanged; where a task's honest write-set
is more than three files it is split into lettered parts under the same id, each with its own
fields. Test commands run from the croft root under the pinned toolchain; `make gate` is the
gate for every merge. File names under `android/social/` are today's files: the social-app plan
rebuilds that module in place before M3 starts, so every Android write-set is re-read by D4
before its task begins.

**Who owns what in `android/social` (one rule, stated the same in every plan of the family that
writes the module).** The social-app plan owns layout, wording and composables. The sibling task
owns the engine call, the FFI surface and the journey test. Where both touch one Kotlin file,
the sibling's wiring lands first and the social-app task follows. For this plan that means:
M3.1d, M3.2c, M3.3a, M3.3b, M3.4b, M3.5c and M3.7c land the surface method, the permission or
library, and the journey test, with whatever words a test needs marked provisional; the
social-app plan's A4 then draws the screens and settles the words; this plan's runs on phones
(M3.3c, M3.5d, M3.9) and its release (M3.6) come after A4. The dependency between the two
plans is by lettered part, never whole task to whole task.

#### Phase 0 — Discovery (no production code)

Run D1, D2, D3, D5, D6 and D7 before M3.1a. Run D4 when the delivery engine reaches M2 and the
test rig has exited, and again before any task whose fields cite it. Findings go into Verified
Assumptions; if a finding changes a task, the task is changed here and the change is logged.

- [ ] **D1: Where can an application refuse a credential in openmls 0.8.1, and what can a bare
  credential carry?**
  - **Probe:** read `openmls-0.8.1/src/credentials/` and
    `src/group/mls_group/processing.rs` (the functions that hand back a `Credential` at
    `:364-376, 418-426, 459, 508`) and the key-package validation path; then a scratch crate
    outside the repo that builds a `BasicCredential` whose identity bytes are
    (root public key, client public key, root signature over the client key), adds it to a
    group, and refuses a forged one at each point a credential is read (V2). Record the byte
    length, and whether openmls bounds identity length. Repeat the build against
    openmls 0.10.0-rc.3, which croft `TODO.md` names as the next version.
  - **Success criteria:** a list of the exact call sites at which croft must verify descent so
    that no credential reaches the fold unverified, and a yes or no on "identity bytes can carry
    the proof under 0.8.1 and under 0.10".
  - **Disposition:** throwaway.
- [ ] **D2: Does the card fit one QR code at a usable error-correction level?**
  - **Probe:** from `ports/transport-iroh/tests/pairing_pins.rs:58` and a host code produced by
    `GossipLink::pairing_code` in a JVM test, record today's length (the code comment says 569
    characters); add the D1 proof length and a section header; compare with the QR alphanumeric
    capacities at levels L, M and Q for the version a phone camera focuses at arm's length.
  - **Success criteria:** a table of length against capacity, and the chosen level, or the
    finding that the card needs two codes or a smaller key package.
  - **Disposition:** keep-as-fixture (the table goes into this plan and the length becomes a pin
    in M3.2a).
- [ ] **D3: Which libraries draw and read the code?**
  - **Probe:** under `.claude/SUPPLY-CHAIN.md`, compare candidates for drawing a QR and for
    scanning one on Android: licence, size added to the APK, last release, open advisories, and
    whether the scanner needs Google Play services on the phone. Check `.claude/DECISIONS.md`
    for prior art first.
  - **Success criteria:** one named library for each job with its licence and its reason, or an
    open question for the owner if every usable scanner needs a Google service on the phone.
  - **Disposition:** throwaway.
- [ ] **D4: What did M1, M2 and MH actually build?**
  - **Probe:** read the merged code for: the scenario library's entry point and its command at
    T1 and T2 (the test-rig plan's MH.6 for the library and its gate, MH.5 for the two-tier comparison); `bin/croft-peer` and its command line (M2.2); the reconciliation
    entry point (M1.13); the diagnostics export and its format (M1.7); the format-versioning
    test (M1.8); where the local take-back stores a removed peer (M2.7); and the Android file
    layout after the social-app plan's A1–A3.
  - **Success criteria:** every task field below that says "per D4" is replaced by a named file,
    function, test and command.
  - **Disposition:** throwaway.
- [ ] **D5: Where does the root key rest on an Android phone?**
  - **Probe:** read the current AndroidX documentation for `security-crypto` (the calling app
    pins `1.1.0-alpha06`, V15) and for Android Keystore key wrapping; confirm whether
    `EncryptedSharedPreferences` is still supported, and what the supported way is to wrap a
    software Ed25519 key with a hardware-backed key that cannot leave the phone.
  - **Success criteria:** the custody medium named, with the API calls and the minimum Android
    version, and a statement of what a reinstall and an in-place update do to the wrapped key
    (the release-path plan's checklist item 9 measures the update case).
  - **Disposition:** throwaway.
- [ ] **D6: What does the archive cost?**
  - **Probe:** under `.claude/SUPPLY-CHAIN.md`, choose the argon2 and BIP39 crates (the
    discovery spike `alpha/experiments/bip39-recovery-roundtrip/` is the reference, V21); time
    argon2id at candidate memory and iteration settings on the Samsung and the Pixel (a device
    run: TESTBED claim and device queue first).
  - **Success criteria:** crate names with licences; one parameter set that takes under a stated
    time on the slower phone; the numbers recorded here as `Measured`.
  - **Disposition:** keep-as-fixture (the parameter set and the timings).
- [ ] **D7: Can the enforcement matrix grade a chat row?**
  - **Probe:** read `core/call-core/tests/enforcement_matrix.rs` in full and
    `docs/ENFORCEMENT-SCENARIOS.md`; confirm whether the walker accepts rows whose pin is in
    another crate, and how the delivery engine's M2.7 row (the first chat refusal) was added.
    The delivery-engine plan's D10 asks where social refusals are pinned and the parent's M0.7
    names a social section of the matrix; read both findings first and do not decide it a
    third time.
  - **Success criteria:** the exact row format and walker for an invitation refusal, or the
    finding that a second walker is needed, with its crate.
  - **Disposition:** throwaway.

**Done when (Phase 0):** D1, D2, D3, D5, D6 and D7 have written their findings into Verified
Assumptions before M3.1a starts; D4 before the first task that cites it.

#### M3.1 — Persona root and signed client credential

- [ ] **M3.1 Persona root and signed client credential.** *Probe:* RED-first in `keylayer-openmls`:
  root Ed25519 keypair in a `Zeroize` newtype; a client credential = client key + root signature
  over it; the credential-validation hook verifies descent; `PrincipalId` = root public key,
  `DeviceId` = client key. This carries out true-up items 10, 12, 13 and 42, which belong to the
  plan "identity flows from the persona". *Success:* a device-Group forms under
  lineage-restricted admission and rejects a non-descendant, on croft's stack; the FULL scenario
  library re-runs on signed credentials at T1 and T2 (plan decision 31); `Verified (rung A,
  loopback)`. *Gates:* the sibling plan exists as a DRAFT; the application pass for the DeviceId
  rename.

  "The credential-validation hook" is the spec's phrase (§6.6.5). croft has no such hook today:
  credentials are read at three call sites that check length only (V2). D1 names the call sites
  that must check descent. The task is five parts.
  The gate above names "the application pass" for the `DeviceId` rename; true-up item 10 files
  that rename as croft work and no plan or TODO carries it, so the gate as written cannot be
  met by the application pass (open question 2).

- [ ] **M3.1a The root, the client credential and the descent check, as code with no caller
  yet in the app.**
  **Goal:** a root key that signs a client key, and one function that says whether a credential
  descends from the root it names.
  **Changes:**
  - [ ] `ports/keylayer-openmls/src/identity.rs`: a root keypair newtype that derives `Zeroize`
    and `ZeroizeOnDrop` and has no `Debug` that prints the secret; `Persona::over` builds the
    credential from (root public key, client key, root signature) in the shape D1 fixed;
    `credential_principal` returns the principal only when the signature holds.
  - [ ] `ports/keylayer-openmls/Cargo.toml`: `zeroize` named directly (it is already in the
    lockfile, V14), with the reason in the commit.
  - [ ] `ports/keylayer-openmls/tests/descent_pins.rs` (new): the pins below.
  **Call chain:** `Session::open` (`ffi/src/session.rs:127`) → `OpenMlsKeyLayer::persistent`
  (`:152`) → `Persona::over` (`identity.rs:56`) → the new credential builder. Reading:
  `Session::invite` (`session.rs:898`) → `principal_in_key_package` (`lib.rs:119`) →
  `credential_principal` (`identity.rs:109`) → the new descent check.
  **Wiring test:** `descent_pins.rs::a_key_package_whose_credential_is_not_signed_by_its_root_is_refused`,
  through `OpenMlsKeyLayer::principal_in_key_package`, the entry the host calls when it invites.
  RED at start (today any 32 bytes pass).
  **Depends on:** D1. The gates stated in M3.1 (the sibling plan as a DRAFT; the application
  pass for the rename) cannot be met as written — see open questions 1 and 2.
  **Write-set:** `ports/keylayer-openmls/src/identity.rs`; `ports/keylayer-openmls/Cargo.toml`
  with `Cargo.lock` (one unit); `ports/keylayer-openmls/tests/descent_pins.rs`.
  **Risks:** D1 may find that identity bytes cannot carry the proof, which changes this task to
  an extension or a different credential type and is a wire decision for the owner (open
  question 3). Every existing test builds a `Persona` from a bare principal; they need a root,
  so the constructor change touches the loopback suite's helpers, counted in M3.1b.
  **Done when:**
  1. *Behavioural:* a key package made by a client whose credential was signed by root R reads
     as principal R; one whose signature is forged, or signed by another root, is refused with a
     reason that names descent.
  2. *Verification:* `cargo test -p keylayer-openmls --test descent_pins`.
  **Validation:** narrow. Unit and wiring tests; `cargo mutants` on `identity.rs` after green,
  survivors triaged in the Execution Log.

- [ ] **M3.1b Admission refuses a non-descendant.**
  **Goal:** no commit that seats a leaf is staged unless the leaf's credential descends from the
  root it names.
  **Changes:**
  - [ ] `ports/keylayer-openmls/src/lib.rs`: every call site D1 listed verifies descent
    (`:119-129`, `:363`, `:452-454` today) and refuses in words.
  - [ ] `ports/keylayer-openmls/tests/loopback_e2e.rs`: both admission paths run on signed
    credentials; a new case where a device-Group forms from two clients of one root and a client
    of another root is refused.
  - [ ] `docs/ENFORCEMENT-SCENARIOS.md`: the descent refusal row with its `RUST:` pin, in the
    form D7 found.
  **Call chain:** an incoming commit → `Session::receive_sealed` or `accept_invite`
  (`session.rs:823, 980`) → `KeyLayer::stage_commit` → `lib.rs:452` → the descent check from
  M3.1a.
  **Wiring test:** `loopback_e2e.rs::a_device_group_refuses_a_leaf_that_does_not_descend_from_its_root`.
  RED at start.
  **Depends on:** M3.1a, D7.
  **Write-set:** `ports/keylayer-openmls/src/lib.rs`;
  `ports/keylayer-openmls/tests/loopback_e2e.rs`; `docs/ENFORCEMENT-SCENARIOS.md`.
  **Risks:** `tests/persistence_pins.rs`, `tests/restart_pins.rs` and `tests/fold_harness/`
  build personas too. If they need more than the constructor default, this part splits again
  before it starts (the size rule), and the split is logged.
  **Done when:**
  1. *Behavioural:* on croft's stack a device-Group forms under lineage-restricted admission and
     rejects a non-descendant. `Verified (rung A, loopback; real openmls, in-process transport)`.
  2. *Verification:* `cargo test -p keylayer-openmls --test loopback_e2e` and
     `cargo test -p call-core --test enforcement_matrix` (or the walker D7 names).
  **Validation:** moderate. Tests plus the full `make gate`.

- [ ] **M3.1c The session holds a root and a client key; principal and device stop being the
  same bytes.**
  **Goal:** `PrincipalId` is the root public key and `DeviceId` is the client key, end to end
  through the FFI.
  **Changes:**
  - [ ] `ffi/src/session.rs`: `Session::open` takes the client key and the root-signed
    credential (or the root, per open question 4); `:138` stops deriving the principal from the
    device id; `:384-392` registers the real device→principal pairs.
  - [ ] `ffi/tests/session_pins.rs`: two sessions opened under one root with different client
    keys report one principal and two device ids; a record authored by one is accepted by the
    other as the same persona.
  - [ ] `CLAUDE.md` (croft): the identity sentence.
  **Call chain:** the Kotlin `ChatSession` constructor (generated by uniffi from `ffi/`) →
  `Session::open` (`session.rs:127`) → `RegistryCredentialResolver` registration (`:384-392`)
  → the fold's `CredentialResolver::resolve` (`core/social-tree-core/src/ports/mod.rs:100`).
  **Wiring test:** `session_pins.rs::two_clients_of_one_root_are_one_principal_and_two_devices`.
  RED at start.
  **Depends on:** M3.1b; the `DeviceId` rename, which has no owner today (open question 2).
  **Write-set:** `ffi/src/session.rs`; `ffi/tests/session_pins.rs`; `CLAUDE.md`.
  **Risks:** V6: two `DeviceId` types. The per-device lamport rule in the fold keys on device
  id; splitting device from principal is the first time two devices author for one principal in
  a session-level test, so a fold assumption that "one principal has one counter" would surface
  here. `ffi/tests/sealed_timeline_pins.rs`, `record_pins.rs` and `rules_pins.rs` open sessions
  and may need the new constructor; if so the part splits before it starts.
  **Done when:**
  1. *Behavioural:* two clients of one persona are shown as one member and count once.
  2. *Verification:* `cargo test -p croft-ffi --test session_pins` and `make bindings`.
  **Validation:** moderate. Tests, `make gate`, and the Kotlin JVM wiring test through the
  generated bindings.

- [ ] **M3.1d The phone generates and keeps the root.**
  **Goal:** the social app creates a root once, keeps it wrapped at rest, and opens its session
  with a client credential the root signed.
  **Changes:**
  - [ ] The identity loader that today writes `social/device.key`
    (`SocialActivity.kt:190-195`) is replaced by the custody medium D5 named.
  - [ ] The surface that opens the session (`SocialSurface.kt`) passes the new arguments.
  - [ ] A JVM journey test: first launch creates a root; second launch reuses it; the principal
    shown is stable.
  **Call chain:** `SocialActivity` launch → the identity loader → `SocialSurface` →
  `ChatSession(...)` → `Session::open`.
  **Wiring test:** a journey test beside `SocialJourneyTest.kt`, named per D4, that fails if the
  loader hands back a different principal on the second launch.
  **Depends on:** M3.1c, D5, D4 (file names).
  **Write-set:** per D4, three files: the loader, the surface, the journey test.
  **Risks:** a JVM test has no Android Keystore, so the wrapping itself is first exercised on a
  device (M3.3c is the first device run that would show it). A phone that carries a v0.1.x
  install starts as a new persona (Decided by agent 2).
  **Done when:**
  1. *Behavioural:* a fresh install shows one stable persona across restarts, and no key
     material is in a plain file.
  2. *Verification:* `cd android && ./gradlew :social:testDebugUnitTest`, then on the emulator
     `adb shell run-as ing.croft.social ls files/social` shows no `device.key`.
  **Validation:** moderate. Tests plus one emulator launch.

- [ ] **M3.1e The scenario library re-runs on signed credentials (plan decision 31).**
  **Goal:** every scenario the test rig holds passes at T1 and T2 with signed credentials, or
  its failure is a finding.
  **Changes:** per D4. The library and its runners are built by the test-rig plan; this part
  changes how the library's personas are made, and nothing else.
  **Call chain:** per D4 (the library's entry point at each tier).
  **Wiring test:** the library itself: it is RED the moment M3.1c lands if any scenario builds a
  bare-principal persona, and GREEN when all run signed.
  **Depends on:** M3.1c; the test rig's exit; D4.
  **Write-set:** per D4.
  **Risks:** the library may be large enough that this part needs to split by tier.
  **Done when:**
  1. *Behavioural:* the full library is green at T1 and T2 on signed credentials, each rung
     named, or a stated reason per rung that cannot run (plan decision 31).
  2. *Verification:* the two commands D4 records.
  **Validation:** broad. The two tiers' end states compared as MH.5 does.

#### M3.2 — The one card, with its chat section

- [ ] **M3.2 The one card, with its chat section (plan decision 30).** *Probe:* the owner decided
  on 2026-09-08 "one card, with either capability omittable"
  (`croft/plans/2026-09-08-plan-one-stream-calling-and-chat.md:154-177`): one format, two
  optional sections, one encoder, one scanner, each section with its own version. Chat pairing
  is the chat section: root public key + root signature over (client key, dial card). The card
  says what it grants before it is shown. Refuse the old chat blob loudly; QR capacity measured.
  *Success:* pins for round trip, corruption, downgrade and section omission; the card fits one
  QR at the chosen ECC. *Gates:* M3.1.

- [ ] **M3.2a The card format and its chat section, in the transport crate.**
  **Goal:** one encoded card with optional sections, each with its own version byte; the
  version 2 blob refused by name.
  **Changes:**
  - [ ] `ports/transport-iroh/src/pairing.rs`: the card envelope; the chat section carries what
    `PairingBlob` carries today plus opaque proof bytes (the crate still knows nothing about
    MLS or signatures, V9); a version 2 blob is refused with words that say "made by an older
    build".
  - [ ] `ports/transport-iroh/tests/pairing_pins.rs`: round trip; corruption; a version 2 blob
    refused; a chat-only card and a card with an unknown section both read; encoded length at
    or under the D2 figure.
  - [ ] `core/social-tree-core/WIRE-REGISTER.md`: the card joins the register as the pairing
    blob's version 3 (parent decision 6, item 3). The register has no pairing row today
    (`grep -n pairing core/social-tree-core/WIRE-REGISTER.md`, 0 hits, 2026-12-21), so this adds
    the row with versions 2 and 3.
  **Call chain:** `GossipLink::pairing_code` (`ffi/src/link.rs:148`) → `encode_blob`
  (`pairing.rs`) → the card encoder; `read_pairing_code` (`link.rs:269`) → the card decoder.
  **Wiring test:** `ffi/tests/link_pins.rs::a_pairing_code_round_trips_through_the_boundary_types`
  (`:83`) goes RED when the format changes and GREEN when the FFI reads the card; it is in
  M3.2b's write-set, so within this part the proof is
  `pairing_pins.rs::a_version_two_blob_is_refused_naming_the_older_build`, and the part is not
  called wired until M3.2b.
  **Depends on:** M3.1a (the proof's length), D2. Open question 5 (who owns the card format).
  **Write-set:** `ports/transport-iroh/src/pairing.rs`;
  `ports/transport-iroh/tests/pairing_pins.rs`; `core/social-tree-core/WIRE-REGISTER.md`.
  **Risks:** the calling section is the connect contract's ground (`docs/CONTRACT.md`; the
  crate's own comment at `pairing.rs:7-12` says reusing the contract's encoding would make this
  app a contract consumer). This part writes the envelope and the chat section only.
  **Done when:**
  1. *Behavioural:* a card with only a chat section encodes, fits the D2 capacity and decodes;
     an old code is refused in words a person can act on.
  2. *Verification:* `cargo test -p transport-iroh --test pairing_pins`.
  **Validation:** narrow.

- [ ] **M3.2b The chat section is signed and checked across the FFI.**
  **Goal:** a card read by the app has had its root signature over (client key, dial card)
  verified, and the reader is told what the card grants.
  **Changes:**
  - [ ] `ffi/src/link.rs`: `pairing_code` takes the proof from the session;
    `read_pairing_code` verifies it and returns the root, the client, and the list of sections
    present.
  - [ ] `ffi/tests/link_pins.rs`: a card whose signature does not cover its dial card is
    refused; the sections are reported.
  - [ ] `CLAUDE.md` (croft): the pairing sentences.
  **Call chain:** the app's "show my code" → `GossipLink::pairing_code` → session proof → card
  encoder; the app's "read a code" → `read_pairing_code` → verify → `PairingCode`.
  **Wiring test:** `link_pins.rs::a_card_whose_signature_does_not_cover_its_dial_card_is_refused`.
  RED at start.
  **Depends on:** M3.2a, M3.1c.
  **Write-set:** `ffi/src/link.rs`; `ffi/tests/link_pins.rs`; `CLAUDE.md`.
  **Risks:** the Kotlin tests `PairingJourneyTest.kt` and `GossipWiringTest.kt` call
  `pairingCode` and `readPairingCode` (V10, V11) and go red with the signature; they are
  repaired in M3.2c, so M3.2b and M3.2c merge as one PR if the gate cannot be green between
  them.
  **Done when:**
  1. *Behavioural:* swapping the address inside a genuine card makes it unreadable, with a
     reason.
  2. *Verification:* `cargo test -p croft-ffi --test link_pins`.
  **Validation:** moderate. Tests plus `make bindings`.

- [ ] **M3.2c The app says what a card grants before it shows it.**
  **Goal:** before a code is on screen the person has read which capabilities it carries.
  **Changes:** per D4, three files: the surface method that produces the card, the pairing
  screen's state (the fact "the grant line has been shown"), the pairing journey test. The
  composable, its wording and its layout are the social-app plan's task A4, which follows.
  **Call chain:** the pairing screen → the surface's `pairingCode()` → `GossipLink::pairing_code`.
  **Wiring test:** a journey test, named per D4, that fails if the code is produced before the
  grant line has been shown.
  **Depends on:** M3.2b; D4. Not A4: this part lands first and A4 depends on it.
  **Write-set:** per D4.
  **Risks:** this is the "grants must be named" rule of the 2026-09-08 decision (V20); the
  words this part's test needs are provisional and marked so until A4 settles them.
  **Done when:**
  1. *Behavioural:* on the emulator, the pairing screen names "chat" as what the card shares
     before any code is drawn.
  2. *Verification:* `cd android && ./gradlew :social:testDebugUnitTest`, and a capture of the
     screen handed over as a full path.
  **Validation:** moderate.

#### M3.3 — QR display and camera scan on Android

- [ ] **M3.3 QR display and camera scan on Android.** *Probe:* the scanner dependency under
  SUPPLY-CHAIN rules; `CAMERA` permission; show-and-scan both ways; a JVM journey test.
  `[device: android x2]`. *Success:* two fresh installs pair by camera on the two phones.
  *Gates:* M3.2.

  The social-app plan's A4 also lists "camera pairing". Decided by agent 3: this plan owns the
  capability (the libraries, the permission, turning a scan into a read card); A4 owns how the
  screen looks and reads.

- [ ] **M3.3a The card drawn as a QR code.**
  **Goal:** the card from M3.2 is on screen as a code a camera can read.
  **Changes:** the QR library from D3 in `android/social/build.gradle.kts` (with the lockfile
  or verification metadata the module keeps, one unit); the function that turns a card into a
  code matrix and the plainest composable that shows it (its look is A4's to change); a JVM
  test that decodes the drawn matrix back to the same card text.
  **Call chain:** the pairing screen → the surface's `pairingCode()` → the drawing composable.
  **Wiring test:** per D4, a test that renders the pairing screen's state and decodes the
  matrix; RED at start.
  **Depends on:** M3.2c, D2, D3.
  **Write-set:** `android/social/build.gradle.kts` (and its lock, one unit); the composable and
  the test, named per D4.
  **Risks:** a code that is dense enough to hold the card may not focus (D2).
  **Done when:**
  1. *Behavioural:* the emulator shows a code; a second device's stock camera reads back text
     equal to the card.
  2. *Verification:* `cd android && ./gradlew :social:testDebugUnitTest`; `make screenshot`.
  **Validation:** moderate.

- [ ] **M3.3b The camera reads a card.**
  **Goal:** a scan produces the same result as pasting the text, through the same reader.
  **Changes:** `android/social/src/main/AndroidManifest.xml` (CAMERA, with its reason in the
  comment that lists what is not requested); the scanner from D3; the scan screen and its
  journey test, which feeds a decoded string and asserts `pairWith` is reached and that a
  denied permission falls back to typing with words.
  **Call chain:** the scan screen → the scanner's result → the surface's `pairWith(code)`
  (`SocialSurface.kt:148` today) → `readPairingCode`.
  **Wiring test:** per D4; RED at start.
  **Depends on:** M3.3a, D3.
  **Write-set:** the manifest; the scan screen; the journey test (the dependency line is in the
  file M3.3a already edits and rides with the manifest as one unit only if D3 chose one
  library for both jobs; otherwise this part splits).
  **Risks:** a JVM test cannot open a camera; permission denial and a camera in use are not
  observed live until M3.3c.
  **Done when:**
  1. *Behavioural:* a scanned card and a typed card reach the same reader and the same refusals.
  2. *Verification:* `cd android && ./gradlew :social:testDebugUnitTest`.
  **Validation:** moderate.

- [ ] **M3.3c Two fresh installs pair by camera on the two phones.** `[device: android x2]`
  **Goal:** the device proof.
  **Changes:** `ops/RUNBOOK-s2-two-device-sealed-chat.md` gains the camera rungs and their
  results; no code. Any defect found gets a test that fails without its fix, in its own PR.
  **Call chain:** none added; this run exercises M3.1d through M3.3b on hardware.
  **Wiring test:** none (a device run). The check that the output is connected is the runbook
  entry with date, build and both serials' roles, cited from this plan's Execution Log.
  **Depends on:** M3.3b; the social-app plan's A4 (the pairing screens a person uses on the
  phones); a TESTBED claim and the device queue.
  **Write-set:** `ops/RUNBOOK-s2-two-device-sealed-chat.md`.
  **Risks:** the six S2 defects were all invisible below hardware; expect more.
  **Done when:**
  1. *Behavioural:* two fresh installs pair by camera in both directions, each showing the
     other's persona, and a sealed message crosses.
  2. *Verification:* the runbook rungs, run and recorded. `Verified (rung A, two named phones)`.
  **Validation:** broad.

#### M3.4 — The pairing as a human act, stored

- [ ] **M3.4 The pairing as a human act, stored.** *Probe:* a `PairingRecord` in `local.rs`
  (renamed from the first draft's `Binding`, which collided with E120's binding as a fold fact
  and ADR-0002's connections module): whose root, which client, when (local clock), how (scan /
  typed / archive); shown on the contact; never folded. All three provenances are legitimate
  pairings (plan decision 39; owner: *"they are legit pairings all, even if they have additional
  context"*); provenance and date are shown as context, never used as a gate. *Success:* the
  record survives restart and is in the diagnostics export. *Gates:* M3.2.

- [ ] **M3.4a The record is stored and read back.**
  **Goal:** a pairing leaves a durable local fact: whose root, which client, when, how.
  **Changes:**
  - [ ] `ports/store-redb/src/local.rs`: a `PairingRecord` table beside the group title
    (`:16, 33`); the provenance is a closed set of three values (scan, typed, archive).
  - [ ] `ffi/src/session.rs`: writing the record when a card is accepted, with the time passed
    in by the shell (the core reads no clock); listing records.
  - [ ] `ffi/tests/session_pins.rs`: the record survives closing and reopening the store; all
    three provenances are stored and none changes what the session will accept.
  **Call chain:** the surface's `pairWith(code)` → a new session method → `local.rs`.
  **Wiring test:** `session_pins.rs::a_pairing_survives_restart_with_how_and_when`. RED at start.
  **Depends on:** M3.2b; D4 for how M2.7's take-back stores a peer, which this record
  "inherits" (delivery-engine plan, M2.7).
  **Write-set:** `ports/store-redb/src/local.rs`; `ffi/src/session.rs`;
  `ffi/tests/session_pins.rs`.
  **Risks:** if M2.7 already made a peer table, this is a widening of that table, not a second
  one; D4 settles it before the part starts. The social-graph plan owns the facts and rules of
  the people view (parent decision 50); this record feeds it and is not a graph edge.
  **Done when:**
  1. *Behavioural:* after a restart the app still knows who was paired, when and how.
  2. *Verification:* `cargo test -p croft-ffi --test session_pins`.
  **Validation:** moderate.

- [ ] **M3.4b The record is in the diagnostics export and on the contact.**
  **Goal:** a phone's exported state includes its pairings; the person sees how and when on the
  contact.
  **Changes:** per D4: the pairing records added to the export (the export is the delivery
  engine's M1.7) and a surface method that hands a contact's record to the screen. The contact
  screen that shows it is the social-app plan's A4, which follows.
  **Call chain / Wiring test / Write-set:** per D4.
  **Depends on:** M3.4a; M1.7. Not A4: this part lands first and A4 depends on it.
  **Risks:** the export must not carry key material; a pairing record holds public keys only,
  and the test asserts that.
  **Done when:**
  1. *Behavioural:* an export taken after pairing lists the pairing; the surface hands the
     screen the date and method. That the contact shows them as context, with no control that
     depends on them, is observed when A4 lands and is checked again in M3.3c's run.
  2. *Verification:* the export's test command per D4.
  **Validation:** moderate.

#### M3.5 — The protected archive

- [ ] **M3.5 The protected archive (item 42, HIGH).** *Probe:* `KeyCustody` port around
  export/import: root + signed identity mappings + pairing records, sealed under a passphrase
  with a memory-hard KDF (argon2id), portable file; BIP39 as an optional encoding of the root
  only. Stated in the task and on the screen: a restored client is a new leaf and can never
  open anything sealed before it rejoined; it recovers history only by reconciliation from a
  ring sibling or a member (plan decision 32). *Success:* export on the Samsung, wipe an
  emulator, import, the device-Group re-admits the restored client and the ring converges by
  M1.13; the archive opens under a newer app version by the M1.8 migration test; `Verified (rung
  A; the restore target is an emulator, named)`. *Gates:* M3.1.

- [ ] **M3.5a The archive format: seal and open.**
  **Goal:** bytes in, a passphrase-sealed portable file out, and back, with a version byte.
  **Changes:**
  - [ ] A new crate for the custody port's adapter (`ports/key-custody/`: its `Cargo.toml`, the
    workspace `Cargo.toml` member line and `Cargo.lock` are one unit) with the argon2 crate D6
    chose.
  - [ ] `ports/key-custody/src/lib.rs`: seal and open; the passphrase and the derived key in
    zeroizing newtypes; wrong passphrase, truncation and an unknown version each refused in
    words.
  - [ ] `ports/key-custody/tests/archive_pins.rs`.
  - [ ] An ADR recording the custody seam's design (the adr agent), superseding ADR-0003
    Decision 5's "named, not designed"; it is the fourth file, so it lands as the first commit
    of M3.5b's PR if it cannot ride as part of the crate's unit.
  **Call chain:** none into the app yet; M3.5b is the caller. This part is not wired, and is
  not called done as a feature until M3.5b's wiring test is green.
  **Wiring test:** `ffi/tests/custody_pins.rs` in M3.5b. Within this part:
  `archive_pins.rs::a_wrong_passphrase_is_refused_and_reveals_nothing`.
  **Depends on:** M3.1a, D6.
  **Write-set:** the crate manifest unit; `ports/key-custody/src/lib.rs`;
  `ports/key-custody/tests/archive_pins.rs`.
  **Risks:** a hand-rolled container is the classic mistake; the format is a documented
  composition of the D6 crates and nothing invented. The spec requires ciphertext only at rest
  and "exactly the lost principal's authority and never more" (§7.3.9).
  **Done when:**
  1. *Behavioural:* a sealed archive opens only with its passphrase and says which version
     wrote it.
  2. *Verification:* `cargo test -p key-custody` (crate name fixed in this part).
  **Validation:** narrow, plus `cargo mutants` on the crate.

- [ ] **M3.5b Export and import through the session.**
  **Goal:** the session exports root, signed identity mappings and pairing records, and a fresh
  store imports them and comes up as the same persona with a new client key.
  **Changes:** `ffi/src/custody.rs` (new) with its line in `ffi/src/lib.rs` (one unit);
  `ffi/tests/custody_pins.rs`; `ports/keylayer-openmls/src/identity.rs` if the root must be
  read out through a custody-only path (ADR-0003 forbids an export method on `KeyLayer`, V16).
  **Call chain:** the app's "back up" → a new FFI export call → session state → `key-custody`
  seal; the app's "restore" → import → open → a new client key signed by the restored root →
  `Session::open`.
  **Wiring test:** `custody_pins.rs::an_imported_archive_is_the_same_persona_on_a_new_client`:
  export from one temp store, import into another, assert equal principal, different device id,
  pairing records present, and that a message sealed before the import does not open on the
  restored client (the limit of plan decision 32, asserted, not just stated).
  **Depends on:** M3.5a, M3.4a, M3.1c. Open question 4 (where the root lives) decides what
  "signed identity mappings" contains.
  **Write-set:** `ffi/src/custody.rs` with `ffi/src/lib.rs`; `ffi/tests/custody_pins.rs`;
  `ports/keylayer-openmls/src/identity.rs`.
  **Risks:** an import onto a phone that already has a persona must refuse or ask, never
  overwrite silently.
  **Done when:**
  1. *Behavioural:* a wiped store restored from an archive is the same persona, as a new leaf,
     and cannot read what was sealed before it rejoined.
  2. *Verification:* `cargo test -p croft-ffi --test custody_pins`.
  **Validation:** moderate.

- [ ] **M3.5c Back up and restore on the phone.**
  **Goal:** a person saves the archive to a place they choose and restores from it, and the
  screen states the limit in words.
  **Changes:** per D4, three files: the surface methods, the backup and restore screen's state
  with a plain screen to drive it (composable, words and layout are A4's, which follows), a
  journey test. The file leaves the app through the system file picker,
  so no storage permission is added.
  **Call chain:** the screen → the surface → the FFI export or import.
  **Wiring test:** per D4; it fails if restore completes without the limit sentence having been
  shown.
  **Depends on:** M3.5b; `docs/PLATFORM-POSTURE.md` read first. Not A4: this part lands first
  and A4 depends on it; the limit sentence is provisional until A4 settles it.
  **Write-set:** per D4.
  **Risks:** the passphrase is typed on a phone keyboard; it must not be logged or kept in
  saved UI state.
  **Done when:**
  1. *Behavioural:* on the emulator, back up to a file, clear the app's data, restore, and the
     same persona is shown.
  2. *Verification:* `cd android && ./gradlew :social:testDebugUnitTest`; the emulator run
     recorded in the Execution Log.
  **Validation:** moderate.

- [ ] **M3.5d The restore run: Samsung to a wiped emulator.** `[device: android]`
  **Goal:** the device proof of the archive.
  **Changes:** a runbook section with the run's result; no code.
  **Call chain / Wiring test:** none (a device run); connected by the runbook entry cited from
  the Execution Log.
  **Depends on:** M3.5c; the social-app plan's A4 (the backup and restore screens); M1.13
  (reconciliation) per D4; open question 11 (a device-Group must exist for the re-admission
  half); a TESTBED claim and the device queue.
  **Write-set:** `ops/RUNBOOK-s2-two-device-sealed-chat.md`.
  **Risks:** "the device-Group re-admits the restored client" needs a device-Group to exist,
  which is M3.9's subject; if M3.9 has not run, this run proves persona and pairings only and
  says so, and the Done-when below is then not met. This is open question 11.
  **Done when:**
  1. *Behavioural:* export on the Samsung, import on a wiped emulator, the restored client is
     re-admitted and converges by reconciliation. `Verified (rung A; the restore target is an
     emulator, named)`.
  2. *Verification:* the runbook rungs, run and recorded.
  **Validation:** broad.

- [ ] **M3.5e An archive from this version opens under a newer one.**
  **Goal:** the archive is covered by the format-versioning test.
  **Changes / Call chain / Wiring test / Write-set:** per D4 (the test is the delivery engine's
  M1.8); a committed fixture archive made by this version, with a fixed test passphrase that
  protects nothing real.
  **Depends on:** M3.5a; M1.8.
  **Risks:** a fixture archive in the repository looks like a secret to a scanner; it is
  allowlisted by path with a dated reason, or generated in the test from fixed bytes.
  **Done when:**
  1. *Behavioural:* the versioning test opens the committed v0.2.0 archive.
  2. *Verification:* the M1.8 test command per D4.
  **Validation:** narrow.

- [ ] **M3.5f The root as words (optional encoding).**
  **Goal:** the root alone can be written down as a BIP39 phrase and read back.
  **Changes:** the BIP39 crate from D6 in `ports/key-custody`; encode and decode with the
  standard test vectors; an FFI call and its pin.
  **Call chain:** the backup screen → FFI → `key-custody`.
  **Wiring test:** `custody_pins.rs::the_root_round_trips_as_words`.
  **Depends on:** M3.5b, D6. Open question 8 (whether this is in v0.2.0).
  **Write-set:** `ports/key-custody/src/lib.rs` (with the manifest unit);
  `ffi/src/custody.rs`; `ffi/tests/custody_pins.rs`.
  **Risks:** words restore the root only: no pairings, no mappings. The screen must say so.
  **Done when:**
  1. *Behavioural:* 24 words restore the same root on a fresh store.
  2. *Verification:* `cargo test -p croft-ffi --test custody_pins`.
  **Validation:** narrow.

#### M3.7 — The persona-bound invite

- [ ] **M3.7 The persona-bound invite, as a decision table (plan decisions 9, 33).** *Probe:* the
  first draft's five paths overlapped and left gaps. One outcome per row:

  | Package signed? | Signer paired? | Signer's membership checkable? | Package fresh? | Outcome |
  |---|---|---|---|---|
  | no | — | — | — | refused with a reason. With the local setting "allow unsigned invitations" ON (off by default, on the model of Android's "install unknown apps"): a strong warning, then the person may proceed |
  | yes | yes (scan / typed / archive, shown) | yes | yes | offered: "Alice, whom you paired with on <date> by <how>, invites you to <group>, N members"; accepting proceeds to chain admission under the charter's add threshold |
  | yes | yes | no | yes | held; shown as from a paired person whose membership cannot be checked; accepting is an explicit choice |
  | yes | no | — | yes | held, shown as unvouched; accepting is an explicit trust decision, never a default |
  | yes | any | any | no (replayed or expired) | refused with a reason |

  The in-room scan is the second row with the room as the channel. An invite found through a
  published record is outside this plan (the identity plan). Whether the root itself signs
  invites, which keeps the root in routine use on a phone, is an open question for the identity
  plan; so are invite expiry and replay windows. *Success:* one test per row, an ENFORCEMENT
  matrix row and pin per refusal, both states of the unsigned setting covered; the screens and
  wording are a task in the UI plan and go through `DESIGN.md`. *Gates:* M3.1, M3.4.

  "The UI plan" is the social-app plan, task A4, which draws the invitation screens after
  M3.7c lands (the rule above). The table's fifth row cannot be built or
  tested until "fresh" has a definition, and the first four rows need to know which key signed
  the package; both are named above as questions for a plan that does not exist yet. They are
  open questions 6 and 7 here and gate M3.7a.

- [ ] **M3.7a The signed invitation package.**
  **Goal:** an invitation is one package whose signature binds the Welcome and the record offer
  to a persona.
  **Changes:** the package format and its verification, in the crate and files open questions
  6 and 7 and D1 settle; pins for round trip, a swapped Welcome, a swapped signer.
  **Call chain:** `Session::invite` (`ffi/src/session.rs:898`) → the signer → the package;
  reading: a new session call beside `read_record` (`:595`) → verify → claims.
  **Wiring test:** an `ffi/tests/` pin, `an_invitation_whose_welcome_was_swapped_is_refused`.
  **Depends on:** M3.1c; open questions 6 and 7.
  **Write-set:** not fixed until the two questions are answered; at most three files, or the
  part splits.
  **Risks:** today a Welcome and a record travel as separate artifacts over gossip (the S2
  record offer); binding them changes what the host sends, so `accept_invite` (`:980`) and
  `accept_record` (`:705`) callers change together.
  **Done when:**
  1. *Behavioural:* an invitation names its signer's persona, verifiably, before anything is
     accepted.
  2. *Verification:* the pin's command, `cargo test -p croft-ffi --test <file>`.
  **Validation:** moderate.

- [ ] **M3.7b The decision, as a pure function with one test per row.**
  **Goal:** the table above is code: four yes/no facts and the setting in, one of the five
  outcomes out.
  **Changes:** a module in `core/chat-core/src/` (pure, no clock: "fresh" arrives as a fact the
  shell computed) with its line in `lib.rs`; `core/chat-core/tests/invite_rows.rs`, one test
  per row and both states of the setting, plus a test that every combination of inputs maps to
  exactly one outcome.
  **Call chain:** the session's invitation reader (M3.7a) → the decision function → the
  outcome the surface renders. Wired in M3.7c.
  **Wiring test:** in M3.7c. Within this part: the exhaustive-rows test.
  **Depends on:** M3.7a for the facts' definitions; open question 6 for "fresh".
  **Write-set:** `core/chat-core/src/invite.rs` with `core/chat-core/src/lib.rs` (one unit);
  `core/chat-core/tests/invite_rows.rs`.
  **Risks:** the table has a dash in some cells; the exhaustive test is what proves no
  combination falls between rows. `core-purity` must stay green.
  **Done when:**
  1. *Behavioural:* every combination of the four facts and the setting yields one outcome, and
     the five rows yield the outcomes written above.
  2. *Verification:* `cargo test -p chat-core --test invite_rows`; `cargo mutants` on the
     module, since a decision table is where a green suite most easily hides a hole.
  **Validation:** narrow, with the mutation audit.

- [ ] **M3.7c The session applies the decision, with the setting stored on the device.**
  **Goal:** an incoming invitation is refused, offered or held as the table says, and the
  "allow unsigned invitations" setting is a stored local fact that is off unless turned on.
  **Changes:** `ffi/src/session.rs` (compute the facts: signed, signer paired from M3.4a's
  records, membership checkable from the offered record, fresh; call the function; expose the
  outcome and the setting); `ports/store-redb/src/local.rs` (the setting); an `ffi/tests/` pin
  file with one test per row through the session.
  **Call chain:** an invitation arriving → the session's reader → facts → `chat_core` decision
  → outcome → the surface.
  **Wiring test:** `ffi/tests/invite_pins.rs::an_unsigned_invitation_is_refused_until_the_setting_is_turned_on`.
  RED at start.
  **Depends on:** M3.7a, M3.7b, M3.4a.
  **Write-set:** `ffi/src/session.rs`; `ports/store-redb/src/local.rs`;
  `ffi/tests/invite_pins.rs`.
  **Risks:** croft's rule that a surface never reports an outcome it did not observe: "held" must
  be a stored state a restart keeps, not a screen state.
  **Done when:**
  1. *Behavioural:* each of the five rows, sent to a session, produces its outcome; the setting
     defaults to off on a fresh store and survives restart.
  2. *Verification:* `cargo test -p croft-ffi --test invite_pins`.
  **Validation:** moderate.

- [ ] **M3.7d The refusals are in the enforcement matrix.**
  **Goal:** each refusing row has a matrix row and a pin the walker checks.
  **Changes:** `docs/ENFORCEMENT-SCENARIOS.md` rows; the walker or its chat counterpart per D7.
  **Call chain:** the walker reads the document and requires each named pin to exist.
  **Wiring test:** the walker itself, which fails when a row names a pin that does not exist.
  **Depends on:** M3.7c, D7.
  **Write-set:** `docs/ENFORCEMENT-SCENARIOS.md`; the walker file per D7.
  **Risks:** a walker that grades an empty set is green for nothing; the count of chat rows is
  pinned.
  **Done when:**
  1. *Behavioural:* deleting an invitation pin makes the matrix test fail.
  2. *Verification:* the walker's command per D7; watched failing once, then passing.
  **Validation:** narrow.

#### M3.9 — The ring on hardware

- [ ] **M3.9 The ring on hardware (plan decision 27).** *Probe:* no first-draft task formed a
  device-Group on a device. One phone plus `croft-peer` on the laptop as one persona; then both
  phones as one persona plus `croft-peer`. `[device: android x2]`. A desktop chat app is later
  work this rung moves onto when it exists (roadmap note, not a task here). *Success:* sent on
  one appears on all; a client held back catches up from a sibling; `Verified (rung A; clients
  named: which phones, plus a headless laptop peer without a phone's background limits)`.
  *Gates:* M3.1, M3.5.

  **Goal:** one persona on two and then three real clients.
  **Changes:** runbook rungs and results; whatever `croft-peer` needs to act as a client of a
  persona (per D4). No task above gives a second device a credential under the first device's
  root: M3.1 creates a root on one device and M3.5 moves the whole root. How a second device
  joins a persona is open question 4, and its answer may add a task before this one.
  **Call chain:** per D4 and open question 4.
  **Wiring test:** none for the run itself; the loopback form of it is M3.1b's device-Group
  test, and the laptop form is a `croft-peer` scenario per D4.
  **Depends on:** M3.1 (all parts), M3.5 (a–d), open question 4, `croft-peer` (test rig M2.2),
  reconciliation (M1.13); a TESTBED claim and the device queue.
  **Write-set:** `ops/RUNBOOK-s2-two-device-sealed-chat.md`; further files per D4 and open
  question 4.
  **Risks:** the per-device ordering rule in the fold is fatal on a gap today
  (`ffi/src/session.rs:1014`); the delivery engine's M1.9 changes it, and this is the first run
  where several devices of one persona author into one group on hardware.
  **Done when:**
  1. *Behavioural:* sent on one client appears on all; a client held back catches up from a
     sibling. `Verified (rung A; clients named)`.
  2. *Verification:* the runbook rungs, run and recorded.
  **Validation:** broad.

#### M3.6 — Release, and M3.10 — Close-out

- [ ] **M3.6 Release** `croft-social-v0.2.0`. *Gates:* M3.3, M3.5, M3.7, M3.9.
  **Goal:** the M3 work is published and installed on both phones from the release page.
  **Changes:** `CHANGELOG.md` (the `[Unreleased]` entries collected under the version, with the
  sentence that a v0.1.x install starts as a new persona); the social module's version;
  `ops/RELEASING.md` if the cut differed from what it says.
  **Call chain:** a pushed `croft-social-v0.2.0` tag → the release-path plan's workflow → the
  signed APK on the release page.
  **Wiring test:** the workflow's certificate-digest gate (release-path checklist item 5),
  watched through the pushed tag.
  **Depends on:** M3.3c, M3.5d, M3.7d, M3.9; the social-app plan's A4 (open question 10); the
  release path (M0.5), whose M0.5d refuses a tag that does not equal the module's `versionName`
  (`android/social/build.gradle.kts:36`, `0.1.0` today), so the bump is part of this task; the delivery engine's
  M2.7 still present (no release offers pairing without a take-back, V20).
  **Write-set:** `CHANGELOG.md`; `android/social/build.gradle.kts`; `ops/RELEASING.md`.
  **Risks:** the release-path plan's checklist item 9 (does an in-place update keep app data)
  decides whether v0.1.0 phones keep anything at all across this update.
  **Done when:**
  1. *Behavioural:* both phones run v0.2.0 installed from the release page and pair by camera.
  2. *Verification:* the release's asset digest equals the recorded one; `.claude/DEPLOYED.md`
     regenerated shows the tag.
  **Validation:** external write: the dry-run tag first, then the real tag, the published asset
  read back.

- [ ] **M3.10 Close-out.** Outcome summary against the Exit below, each line with its A.9 tag;
  this file's Status; the parent's family table row (a discovery PR); deferred work filed in
  croft `TODO.md` (revocation, rotation, invite expiry if still open, the published record);
  the worktree removed; and Discoveries, each answering "which pass should have caught this?".
  **Write-set:** this plan file; `TODO.md`; the parent plan (in discovery).
  **Done when:** the Status line says COMPLETE with the release tag, and nothing in Open
  Questions is still tagged BLOCKING or PHASE-GATED.

**Out of scope here, named for the unwritten plan "identity flows from the persona" (plan
decision 32; open question 1).** Revoking one client
credential (a stolen phone); persona root compromise or rotation; invite expiry and replay
policy; whether the root signs invites.

**What we expect to learn or settle.** Whether bare-signature credentials can carry a descent
proof the hook validates, or the wire-freeze needs a credential type. Whether a QR can carry the
card at a usable ECC. The archive format, which becomes the one thing a user must keep.

**Questions this milestone is expected to raise.** The published record (did:webvh mapping the
atproto DID to the root) is outside this plan; that unwritten plan owes it and connect's E161
depends on it. How much of the trust reasoning a screen must show for a person to decide well.

**Exit.** Pairing by camera with descent proven, `Verified (rung A, two named phones)`; archive
round trip `Verified (rung A, emulator restore target named)`; the ring on hardware per M3.9;
`croft-social-v0.2.0` published.

## Open Questions

Each is the owner's unless it says otherwise. Tags: BLOCKING (before any task starts),
PHASE-GATED (before the named task), ADVISORY.

1. **Which plan is "identity flows from the persona"?** M3.1 is gated on that plan existing as a
   DRAFT, and the parent's order table repeats the gate (parent, row 6 of § Approach). The family
   table lists ten plans and none of them is it; true-up item 42 calls it a discovery plan that
   is not written. Either this plan is its client half and the gate is dropped, or a new plan is
   written first. The phrase "the identity plan" is used two ways in the family: the parent
   (its order table and its decision 32) means the unwritten plan, and the delivery-engine plan
   means this file. Until the owner answers, this file says "this plan" for itself and names
   the unwritten one in full. In the owner walk now (P1-3). **BLOCKING** — nothing in M3.1 may
   start while its own gate cannot be met.
2. **The `DeviceId` rename has no owner.** True-up item 10 files it as croft work ("a croft TODO
   to rename `DeviceId` to the spec's 'client' across crates and the FFI"). It is not in croft
   `TODO.md`, no plan of the family carries it, and it is 156 occurrences in 19 files, so it
   cannot meet the three-file rule as one task. Options: one mechanical pull request accepted as
   an exception; or M3.1c proceeds on the old name and the rename is dropped from this plan's
   gates. **PHASE-GATED (M3.1c).**
3. **If a bare credential cannot carry the descent proof** (D1's finding), the credential type
   changes, which is a wire-format choice ahead of the wire-freeze. **PHASE-GATED (M3.1a)**;
   asked only if D1 says no.
4. **How does a second device join a persona?** Nothing in M3.1 gives a second phone, or
   `croft-peer`, a credential under the first phone's root. Two readings fit the plan: the root
   is copied to each device through the archive (M3.9 is gated on M3.5, which suggests this), or
   the root stays on the device that made it and signs a credential for each new device in an
   add-a-device exchange (the spec's "scanning a code, that the principal then attests", and
   `alpha/thinking/multi-device.md` §10.1, "independent device keys"). The answer fixes what
   `Session::open` takes (M3.1c), what the archive contains (M3.5b) and whether M3.9 needs a new
   task before it. **BLOCKING** for M3.1c onward; M3.1a and M3.1b do not depend on it.
5. **Who owns the one card's format?** The 2026-09-08 decision is one card for calling and chat.
   The calling half is the connect contract's; the social app deliberately does not speak that
   contract (`ports/transport-iroh/src/pairing.rs:7-12`). M3.2a as written builds the envelope
   and the chat section in croft and leaves the calling section to the one-stream plan's R6.
   Whether the envelope itself belongs in connect's contract is undecided. **PHASE-GATED (M3.2a).**
6. **What makes an invitation stale?** The table refuses a package that is "replayed or
   expired", and the plan defers expiry and replay policy to a plan that does not exist. The
   fifth row cannot be built or tested without a definition. **PHASE-GATED (M3.7a).**
7. **Which key signs an invitation?** The root, which keeps the root in daily use on a phone, or
   the client credential, whose descent a reader can check. **PHASE-GATED (M3.7a).**
8. **Are the 24 words in v0.2.0?** M3.5f is optional in the task's own text and is not in the
   release's gates. **ADVISORY.**
9. **Does v0.2.0 ship without a way to revoke one device?** Revoking a stolen phone's credential
   is out of scope here by parent decision 32. The 2026-09-08 rule says not to offer a capability
   that cannot be taken back, "or say plainly that it cannot". v0.2.0 would add devices to a
   persona with no revocation. Options: ship and say so on the screen and in the release note;
   or hold the ring (M3.9) out of the release until revocation is planned. **PHASE-GATED (M3.6).**
10. **Does v0.2.0 wait on the parked social-graph plan?** The social-app plan's A4 depends on
    the social-graph (connections) plan being walked and accepted, for the people view. M3.3c,
    M3.5d and M3.6 here depend on A4. As the family reads today, the v0.2.0 release therefore
    waits on a plan that is PARKED. Either A4 is split so that the pairing, backup and
    invitation screens do not wait on the people view, or the release waits. This is part of
    the owner walk now (P1-2). **PHASE-GATED (M3.6).**
11. **M3.5 and M3.9 each need the other's result.** M3.5's Success says "the device-Group
    re-admits the restored client" on hardware. The first task that forms a device-Group on
    hardware is M3.9, and M3.9 is gated on M3.5 (a to d). M3.1b forms one at loopback only. So
    M3.5d as written can prove that persona and pairings survive a restore, and cannot prove
    re-admission. Options: M3.9's first rung (one phone plus `croft-peer` as one persona) moves
    ahead of M3.5d, which needs open question 4 answered first; or M3.5d's success is narrowed
    to persona and pairings and the re-admission half moves into M3.9. Not resolved here.
    **PHASE-GATED (M3.5d).**

Decided by agent (listed so the owner can override):

1. Decided by agent: task ids are kept and large tasks are split into lettered parts under the
   same id, because sibling plans cite the ids.
2. Decided by agent: no migration of a pre-M3 identity; a v0.1.x install starts as a new persona
   and the release note says so, because the project is pre-1.0 and the old identity is a random
   key with no root to descend from.
3. Decided by agent: this plan owns the camera capability and the social-app plan's A4 owns the
   screen and its words, because parent decision 50 draws the same line for the people view.
4. Decided by agent: the card's codec stays in `ports/transport-iroh` with the proof as opaque
   bytes, and signing and verifying happen at the FFI, because that crate states it must know
   nothing about MLS (V9).
5. Decided by agent: the invitation decision is a pure function in `core/chat-core`, because the
   core rules forbid a clock and "fresh" can be passed in as a fact.
6. Decided by agent: the archive adapter is a new crate, `ports/key-custody`, because ADR-0003
   Decision 5 forbids growing an export surface on `KeyLayer`.
7. Decided by agent: every Android file name is re-read at D4, because the social-app plan
   rebuilds the module before M3 starts.
8. Decided by agent: a format and its row in `core/social-tree-core/WIRE-REGISTER.md` are one
   unit of a write-set (M3.2a, M3.5a, M3.7a), because the register is the pin that makes a
   format change visible and landing one without the other leaves it false.
9. Decided by agent (cross-plan ruling R1): this plan and the social-app plan depend on each
   other by lettered part. This plan's wiring parts (M3.1d, M3.2c, M3.3a, M3.3b, M3.4b, M3.5c,
   M3.7c) come first, A4 depends on those parts only, and this plan's phone runs (M3.3c, M3.5d,
   M3.9) and release (M3.6) depend on A4; because whole-task dependencies in both directions
   were a cycle.
10. Decided by agent (cross-plan ruling R6): the ownership rule for `android/social` stated
    under Tasks, because two plans claimed the same Kotlin files with no line between them.
11. Decided by agent (cross-plan ruling R4): no ADR in this plan is given a number or a numbered
    filename; each takes the next free number at write time, because ADR-0005 belongs to the
    accepted session-state plan. (This plan named none; confirmed.)

## Review Log

### Pass 1: Gap-analysis step — 2026-12-21

Run in the session that wrote this plan, after compaction; not a fresh context (owner's choice,
flow item 3).

Reverse search terms, over the croft worktree, the discovery worktree and the sibling plans
(source, Kotlin, markdown, manifests, lockfiles; build output excluded), croft hits / discovery
hits: `PairingRecord` 1/1; `allow unsigned invitations|unsigned invit` 1/3;
`croft-social-v0.2.0` 2/0; `croft-social-v` 10/2; `argon2` 1/3; `bip39|BIP39` 2/124;
`croft-peer` 4/2; `KeyCustody` 4/8; `did:webvh` 3/199; `CAMERA` 1/1;
`zxing|mlkit|ML Kit|barcode` 0/17; `EncryptedSharedPreferences` 21/10; `Zeroize` 1/77;
`device.key` 34/125; `lineage-restricted` 2/24; `struct DeviceId|struct PrincipalId` 4/1;
`DeviceId` in croft code 156 occurrences in 19 files; `diagnostics export` across the family 5.
Base: croft `origin/main` `97c41eb`, worktree HEAD `739c50a`; discovery `origin/main` and
worktree HEAD `1c3be6b`.

**Found:**
- The plan had none of: Verified Assumptions, Documentation Impact, Delivery shape, a
  Concurrency Map, per-task call chains, wiring tests, write-sets, a close-out, tagged open
  questions, a Review Log, an Execution Log, a Next pass section.
- "The credential-validation hook" does not exist in croft. Credentials are read at three call
  sites that check length only (V2). The task now says so and D1 finds the real call sites.
- M3.1's own gate cannot be met: the plan it waits on is not written and is not one of the ten
  (open question 1).
- The header said the application pass does the `DeviceId` rename. True-up item 10 files the
  rename as croft work; it is in no TODO and no plan (open question 2).
- No task gives a second device a credential under an existing root, yet M3.9 forms a ring of
  two and three clients (open question 4).
- M3.5's Success needs a device-Group to re-admit the restored client, and M3.9, which first
  forms one on hardware, is gated on M3.5. Not circular at loopback (M3.1b forms one), but the
  hardware claim in M3.5d depends on the answer to open question 4; M3.5d states its fallback.
- M3.7's fifth row has no definition of "fresh", and its signing key is undecided; both were
  deferred to the unwritten plan (open questions 6 and 7).
- "The UI plan" in M3.7 is the social-app plan's A4; A4 and M3.3 both name camera pairing
  (Decided by agent 3).
- M3.4's "diagnostics export" is built by the delivery engine's M1.7; the dependency is now
  stated.
- The one card's calling section is the connect contract's ground (open question 5).
- The 2026-09-08 decision carries a take-back rule. M2.7 covers a paired peer; nothing covers a
  device added to a persona (open question 9).
- New dependencies are implied and were unnamed: a QR drawer, a scanner, argon2, BIP39, and
  `zeroize` named directly (D3, D6; V13, V14).
- The calling app's key-storage library is an alpha pin (V15); whether it is still the
  supported medium is unverified (D5).
- Value domains: the pairing provenance is a closed set of three (scan, typed, archive); the
  invitation outcome is a closed set of five; the unsigned setting is two-valued and defaults
  off. M3.7b adds a test that every input combination maps to exactly one outcome.
- Neighbours: no open pull request touches these files (croft #38 is the social-app plan file
  only). `worktrees/release-path/croft` is named by the release-path plan and does not exist
  yet. No live peer session holds croft's identity or pairing code (ListAgents, 2026-12-21).
- Hedges run or converted: "QR capacity measured" is D2; "the scanner dependency under
  SUPPLY-CHAIN rules" is D3; "or an extension until the wire-freeze pin" is D1 and open
  question 3.

**Concurrency:**
- No parallel set declared. One line added; the reason is the shared credential and the shared
  `ffi/src/session.rs`.

**Changed:**
- Status line; header's Waits-on corrected for the rename's home.
- Grounding citations corrected in place: `pairing.rs` checksum and base32 lines
  (`:62-71, 16-19, 21-26, 260-265`, was `:62-71, 15-19, 282-287`, the last being a test helper);
  the experiments log's full path; Part 2 line 430 (was 431, a blank line); §7.3.9 range
  1156-1176 (was 1156-1170); `IdentityStore.kt` and `local.rs` given their full paths.
- Added: Verified Assumptions (V1–V23), Documentation Impact, Delivery shape, Concurrency Map,
  Phase 0 (D1–D7), per-task fields, M3.10 Close-out, Open Questions (9, tagged), seven
  agent decisions, this log, an empty Execution Log, Next pass.
- Split under the same ids: M3.1 into a–e; M3.2 into a–c; M3.3 into a–c; M3.4 into a–b; M3.5
  into a–f; M3.7 into a–d. M3.9 and M3.6 are not split. The original task text is kept above
  each group.

**Confirmed:**
- Every other file and line the plan cites was opened and says what the plan says (V1–V23).
- Parent decisions 9, 27, 30, 31, 32, 33 and 39 exist in the parent's log and read as cited.
- The sibling plans' references to M3.3, M3.4, M3.5 and M3.7 still resolve; no id was renamed.
- The standing principle holds for every task: nothing here needs a server; the camera, the
  archive and the invitation all work between devices and a file.

### Pass 1: Gap-analysis step, cross-plan re-check — 2026-12-21

Run in the session that wrote this plan, not a fresh context. Input: a fresh agent's cross-plan
agreement check of the ten plans (worktree-local, `grounding/review-2/K-cross-plan-agreement-check.md`),
findings numbered 1 to 28. Every finding naming this plan was opened on both sides before acting.

**Found:**
- Finding 1 (cycle with the social-app plan's A4): confirmed. M3.2c, M3.4b and M3.5c depended on
  A4 while A4 depends on M3.3, M3.4, M3.5 and M3.7 whole. Also confirmed: v0.2.0 sat behind the
  parked social-graph plan through A4, and this plan never said so.
- Finding 5 ("the identity plan" means two things): confirmed. This file used the phrase for
  the unwritten plan in two paragraphs.
- Finding 6 (waiting on ACCEPTED): confirmed in part. The plan did wait (Next pass said so) but
  the header's Waits-on did not.
- Finding 9 (`android/social` claimed twice): confirmed; M3.1d writes the module and no rule
  said who owns what.
- Finding 13, item 3 (pairing blob v3 and the wire register): confirmed; this plan never named
  `core/social-tree-core/WIRE-REGISTER.md`, and the register has no pairing row today.
- Finding 18 (the enforcement matrix's social section decided in three places): confirmed for
  this plan's D7.
- Finding 20 (version bump): this plan already names the version file; confirmed consistent.
  The file and line are now cited.
- Finding 26: `Link::pairing_code` is `GossipLink::pairing_code` (`ffi/src/link.rs:76, 148`),
  confirmed; "test rig MH.5" for the library is partly wrong (MH.6 is the library gate, MH.5
  the two-tier comparison), confirmed; the header and M3.1's gates disagreed on who does the
  `DeviceId` rename, confirmed.
- Finding 28 (State cell at close-out): this plan already does it (M3.10); nothing to change.
- From this plan's own Pass 1 report: M3.5's hardware success needs a device-Group and M3.9,
  the first to form one on hardware, is gated on M3.5. Confirmed.

**Concurrency:**
- No change; the map stays sequential. The order across the two plans is now by part.

**Changed:**
- Header Waits-on names the parent's ACCEPTED.
- The ownership rule for `android/social` added under Tasks (ruling R6).
- M3.2c, M3.4b and M3.5c no longer depend on A4; M3.3c, M3.5d and M3.6 do (ruling R1). M3.3a
  and the three parts above say which half of the screen work is theirs.
- M3.2a gains the wire-register row, in its Changes and write-set (now three files).
- M3.6 names the `versionName` bump and the release path's refusal.
- "The identity plan" replaced by the unwritten plan's full name where this file meant it;
  open question 1 records the two uses.
- `GossipLink::pairing_code` wherever the plan wrote the method on `Link`; D4's test-rig ids; D7 points at the delivery-engine
  plan's D10 and the parent's M0.7; sibling line-number cites in Documentation Impact replaced
  by plan names.
- The `DeviceId` rename's gate reworded in M3.1's note, M3.1a, M3.1c and Delivery shape.
- Open questions 10 (v0.2.0 behind the parked social-graph plan) and 11 (M3.5 and M3.9) added;
  agent decisions 8 to 11 added.

**Confirmed:**
- No ADR number or numbered ADR filename appears in this plan (finding 7 does not touch it).
- No status word is restated here differently from the spec-proposals plan's (finding 11 does
  not touch it); this plan uses none.

**Left for the owner (not resolved here):** finding 5 (open question 1, in the walk); finding 6
as it applies to the family (the walk's first item); the social-graph half of finding 1 (open
question 10, in the walk).

## Execution Log

Empty. Nothing is started.

## Next pass

Paste into a fresh session:

`/phase-plan pass2 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-identity-and-pairing.md`

- **Plan:** `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-identity-and-pairing.md`
- **Base:** croft `origin/main` `97c41eb` (re-check: `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft rev-parse origin/main`);
  discovery `origin/main` `1c3be6b`.
- **Branch and worktree:** `claude/drystone-apply`,
  `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft` (plans only; the build gets
  its own worktree, § Delivery shape).
- **Pass file:** `skills/phase-plan/pass2.md`. Reviewers run on the session's model, passed
  explicitly.
- **Standing commit OK:** none recorded for this plan. Push and open a PR without asking; ask
  before merging.
- **Locked decisions:** parent decisions 9, 27, 30, 31, 32, 33, 39 and 50; the 2026-09-08 one
  card; true-up items 10, 12, 13 and 42. The plan stays DRAFT until the parent is ACCEPTED.
- **Open items:** open questions 1 and 4 are BLOCKING and unanswered; 2, 3, 5, 6, 7, 9, 10 and
  11 are PHASE-GATED; 8 is ADVISORY. Eleven agent decisions await override. D1–D7 are not run.
- **Risk targets for Pass 2 to attack first:**
  1. M3.1a–c: is "identity bytes carry the proof" sound, and are the three call sites in V2
     really all of them? Read `ports/keylayer-openmls/src/lib.rs` in full.
  2. Open question 4: read the spec's §4.5.1 and §6.6.5 and say which reading it requires.
  3. M3.7: does the five-row table cover every combination, and does binding a Welcome to a
     record change what `accept_invite` and `accept_record` must do today?
  4. The write-sets marked "per D4": is deferring them honest, or does it hide work that can be
     named now?
  5. The split of M3.5: can M3.5a land with no caller without becoming the dead code the skill
     warns about?
  6. The part-level order with the social-app plan's A4 (agent decision 9): read A4 as it now
     stands and confirm no cycle remains, and that M3.2c, M3.4b and M3.5c can each pass a
     journey test before any A4 screen exists.
- **Deliverable and done-when:** a `### Pass 2: Independent review — <date>` entry with each
  reviewer's findings re-checked by the main session, BLOCKER and REVISE items folded into the
  tasks or walked with the owner.
