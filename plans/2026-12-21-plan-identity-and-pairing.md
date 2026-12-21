# Identity and pairing — a persona root, signed clients, the one card, the archive, invitations

date: 2026-12-21
**Status: DRAFT.** Pass 1 and its gap-analysis step done 2026-12-21, and the owner's Pass 1 walk answers applied the same day; Pass 2 done 2026-12-21; next Pass 3. Nothing below is started. This is one plan of a family (twelve plans as of 2026-12-21: the parent, nine children, the people plan and the persona-identity plan); it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestone M3.
**Waits on:** the parent plan ACCEPTED (M0.6). Which work of the family may start earlier was walk item P1-1, ANSWERED 2026-12-21, the owner's word: "12", the option "looking may start, building waits". The only work that may start before ACCEPTED is the witnessed run and the reading tasks of the real-constraints plan; every task of this plan waits. Also: the delivery engine through M2; the persona-identity plan (discovery `alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md`, tasks IF.1 to IF.8), whose walked sections gate M3.1 (see M3.1); the rename of `DeviceId` to the spec's "client", which true-up item 10 files as croft work and which no plan or TODO carries yet (open question 2, which is that plan's question 7). This plan is the build half of what the true-up calls "identity flows from the persona" (items 10, 12, 13, 42); the persona-identity plan is the design half and builds nothing.
**Names used below:** "the persona-identity plan" is the discovery plan just named; "the people plan" is croft `plans/2026-12-21-plan-people.md` (tasks PP.1a, PP.1b, PP.2a, PP.2b, PP.3, PP.4), the home of the social graph for messaging; "the connections plan" is croft `plans/2026-10-07-plan-connections-core.md`, PARKED, the calling-side rule.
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
people plan owns and this plan's pairing record feeds. What a restore gives back inside a
group is not settled and is not designed here: open question 13.

## Reasoning

Parent plan decisions 9, 27, 30, 32, 33, 39. Pairing comes after the hostile network at the
owner's word ("after's fine"), and the whole scenario library re-runs on signed credentials when
it lands. Out of scope here, named so they are not lost, and since 2026-12-21 design questions
of the persona-identity plan: revoking one client credential (a stolen phone), root compromise
and rotation, invite expiry and replay policy, whether the root itself signs invites, and the
published record (did:webvh) that connect's E161 depends on.

## Verified Assumptions

Checked 2026-12-21 against the croft worktree at `739c50a` (croft `origin/main` was `97c41eb`)
and discovery `origin/main` `1c3be6b`. Base refreshed the same day: croft `origin/main` is now
`a5a154f` and the worktree HEAD `5f4a25a` (re-read in Pass 2; the `9053ca0` first written here
is an ancestor); `git diff --stat 97c41eb a5a154f` and `git diff --stat a5a154f HEAD` list plan
files under `plans/` only, so no file cited in V1 to V29 moved. V24 to V29 were added in Pass 2,
each opened by the vetting agent. discovery `origin/main` is still `1c3be6b`. This work is carried by two open pull
requests, croft 39 and discovery 89. Re-check before relying; anything not listed here is
unverified and is a discovery task (D1–D7) or an open question below.

| # | What | Evidence |
|---|---|---|
| V1 | The MLS credential is a bare `BasicCredential` whose identity bytes are the 32-byte principal; nothing signs it but the leaf's own key | `ports/keylayer-openmls/src/identity.rs:59-64` |
| V2 | `credential_principal` is called in exactly three places, each asking only "is this 32 bytes": a key package (`lib.rs:119-129`), a member lookup (`lib.rs:363`), a staged commit's `joiner_lineage` (`lib.rs:452-454`, carried out at `:481`). The read at `:452` is `processed.credential()`, the credential of the commit's sender (openmls 0.8.1 `src/framing/validation.rs:336`), which is the joiner only for an external commit; a leaf seated by an Add proposal is not read there. No descent is checked anywhere. These three are not every place a leaf is seated: see V24 | `ports/keylayer-openmls/src/lib.rs`; `credential_principal` at `identity.rs:109` |
| V3 | The session makes principal and device the same bytes: `PrincipalId::new(signer.device_id().0)` | `ffi/src/session.rs:138`; doc comment `:123-125` says they are "genuinely different" things collapsed for now. "The client key" is three keys in code today: the seed handed to `Session::open` makes the envelope signer and the `DeviceId` (`session.rs:136-137`); the same bytes are the iroh endpoint key (`SocialSurface.kt:111, 156` into `GossipLink.start`, `ports/transport-iroh/src/transport.rs:190-191`); the MLS leaf's signature key is a separate key minted inside the provider (`identity.rs:58, 88-103`), and `OpenMlsKeyLayer::persistent` takes only the principal (`lib.rs:560-563`) |
| V4 | The session registers `DeviceId(principal bytes)` → `PrincipalId(principal bytes)` for every seated member | `ffi/src/session.rs:384-392` |
| V5 | A device→principal seam already exists in the core as a registry: `CredentialResolver::resolve(device, principal)` | `core/social-tree-core/src/ports/mod.rs:100-101`; `RegistryCredentialResolver` at `ports/ed25519.rs:104-128` |
| V6 | Two `DeviceId` and two `PrincipalId` types exist (model and ports) | `core/social-tree-core/src/model.rs:62,74`; `ports/mod.rs:20,24` |
| V7 | The social app's identity is 32 random bytes in a plain file, `social/device.key` under the app's files directory | `android/social/src/main/java/ing/croft/social/SocialActivity.kt:190-195`; the store, `social/store.redb`, is in the same directory (`:66-67`) |
| V8 | `PairingBlob` version 2 is {dial card, key package, group id}; base32 without padding; a 4-byte blake3 checksum with the domain string `croft/s2/pairing-blob/v1` | `ports/transport-iroh/src/pairing.rs:39` (version), `:62-71` (struct), `:16-19` (base32), `:21-26, 93, 128, 260-265` (checksum); pins in `ports/transport-iroh/tests/pairing_pins.rs` (226 lines) |
| V9 | The transport crate treats the key package as opaque and states it must know nothing about MLS | `ports/transport-iroh/src/pairing.rs:28-30` |
| V10 | The FFI pairing entry points are `GossipLink::pairing_code` and `read_pairing_code` | `ffi/src/link.rs:148, 269`; pins `ffi/tests/link_pins.rs:83, 102`. `read_pairing_code` is a free function and touches no session |
| V11 | The app holds the paired peer in memory only and shows the code as selectable text | `SocialSurface.kt:44, 131-132, 148-149`; `SocialScreen.kt:321-322` (the "569-character" comment). `pairWith` sets `pairedPeer` on the read alone, before any contact (`SocialSurface.kt:147-149`) |
| V12 | The social manifest asks for INTERNET and ACCESS_NETWORK_STATE only; no CAMERA | `android/social/src/main/AndroidManifest.xml` (read in full). It sets no `allowBackup` (`grep -n allowBackup`, 0 hits; the calling app's manifest sets `false` at `android/app/src/main/AndroidManifest.xml:11`); the release-path plan's M0.5h adds `allowBackup="false"` to the social manifest before its dry run |
| V13 | croft has no QR, barcode, argon2 or BIP39 dependency | `grep -cE 'name = "(argon2\|bip39\|qrcode)"' Cargo.lock` → 0; `grep -rnE 'zxing\|mlkit\|barcode'` over croft → 0 hits |
| V14 | `zeroize` is in the lockfile only transitively; no croft crate names it. The existing signing key relies on ed25519-dalek's zeroize-on-drop | `Cargo.lock` (1 entry); `core/social-tree-core/src/ports/ed25519.rs:6` |
| V15 | `EncryptedSharedPreferences` + `MasterKey` is the calling app's pattern, on `androidx.security:security-crypto:1.1.0-alpha06`; the social module does not use it | `android/app/src/main/java/ing/croft/call/identity/IdentityStore.kt:17-23`; `android/app/build.gradle.kts:109` |
| V16 | `KeyCustody` is a name only: ADR-0003 Decision 5 names it as a separate future port and forbids a state-export method on `KeyLayer` | `docs/adr/0003-keylayer-port.md:110-120`; `core/social-tree-core/src/ports/keylayer.rs:23` |
| V17 | Device-local, never-folded facts already have a home: the group title table | `ports/store-redb/src/local.rs:16, 33`. A table is declared in `ports/store-redb/src/tables.rs` (`LOCAL_GROUP_TITLES` at `:214-215`) and listed in `ALL_TABLES` there (`:600-613`), so a new table is two files |
| V18 | A record offer is read without folding and accepted as a separate act | `ffi/src/session.rs:595` (`read_record`), `:705` (`accept_record`); invitation at `:898` (`invite`), `:980` (`accept_invite`) |
| V19 | The enforcement matrix and its Rust walker exist for calling rows; the walker reads `docs/ENFORCEMENT-SCENARIOS.md` for `RUST:` pins | `core/call-core/tests/enforcement_matrix.rs:32-33, 62-66` |
| V20 | The 2026-09-08 decision is as quoted, and carries a rule this plan must honour: "Do not offer to share a capability that cannot be revoked, or say plainly that it cannot" | `plans/2026-09-08-plan-one-stream-calling-and-chat.md:154-177`; the delivery-engine plan's M2.7 builds the take-back before the first release |
| V21 | The BIP39 spike exists and is in CI | discovery `alpha/experiments/bip39-recovery-roundtrip/`; `beta/impl/experiments/drystone-reviews-and-experiments-log.md:151` |
| V22 | The spec quotes in Grounding are at the lines now cited | discovery `beta/drystone-spec/part-2-certifiable-design.md:65, 194, 430, 768, 1156-1176`; `part-1-reasoning-underpinnings.md:165-167`; `implementation-profile.md:94, 139` |
| V23 | The repo's gate is `make gate`: `cargo test --workspace`, the Kotlin bindings, `./gradlew testDebugUnitTest` | `Makefile:73-77`; workspace members at `Cargo.toml:8` |
| V24 | The path the app runs to seat a member reads no credential on the joining side. Host: `Session::invite` (`ffi/src/session.rs:898`) → `principal_in_key_package` (`:907`; `lib.rs:119`) → `deposit_key_package` → `add_with_welcome`. Joiner: `Session::accept_invite` (`session.rs:980`) → `join_from_welcome` (`lib.rs:240-275`), which stages the Welcome and calls `into_group` (`:253`) without reading any member's credential. `Session::receive_sealed` (`:823`) → `open_sealed` → `keys.open` (`lib.rs:398`), which refuses anything that is not an application message (`:411-416`), so a session processes no commit. `stage_commit` (`lib.rs:435`) has no caller in `ffi/src`; its callers are tests (`core/social-tree-core/tests/keylayer_seam.rs`, `invite_seam.rs`; `ports/keylayer-openmls/tests/loopback_e2e.rs`) | `grep -rn stage_commit --include='*.rs' core ports ffi bin`; `grep -n 'keys\.' ffi/src/session.rs`; files read 2026-12-21. openmls 0.8.1 exposes `StagedWelcome::members` and `welcome_sender` (`src/group/mls_group/creation.rs:528, 513`) and `StagedCommit::add_proposals` (`staged_commit.rs:612`): read in the local registry, not built against |
| V25 | The MLS store keeps the leaf's signature and encryption key pairs as JSON in the app-private redb file | `ports/keylayer-openmls/src/store.rs:505-520` |
| V26 | A root-signed lineage claim was carried on an openmls 0.8.1 leaf in June: `LineageClaim { lineage_id, device_did, lineage_sig }` in a structured `BasicCredential` identity, read off another member's leaf and verified against the root's public key; a claim not signed by the named root is rejected; 4 tests green. The check is the application's ("MLS treats the identity bytes as opaque"). `CredentialType::Other` was accepted at group founding; whether a second member's client accepts it through add and commit validation was not exercised | discovery `alpha/Proofs/lineage-groups/T1_LINEAGE_CREDENTIAL_FINDINGS.md` (2026-06-16), test `crates/lineage-mls/tests/t1_lineage_credential.rs`. It does not record a byte length, a bound on identity length, croft's call sites, or openmls 0.10 |
| V27 | CI lints `ports/` crates one named arm at a time (`store-redb`, `croft-ffi`, `transport-iroh`, `call-transport-iroh`, `croft-arc`, `call-session`), and its own comment says an arm is added in the commit that adds the crate. The purity clippy (disallowed methods) runs for `social-tree-core` and `call-core` only; `chat-core` gets a wasm `cargo check` and has no `clippy.toml`, so a clock read in `chat-core` passes CI | `.github/workflows/ci.yml:84-119` (arms; note at `:88-91`), `:44, 57, 62`; `ls core/*/clippy.toml` → `call-core`, `social-tree-core` |
| V28 | Who builds a bare persona or opens a bare session today: `OpenMlsKeyLayer::new` / `persistent` / `Persona::new` in `ffi/src/session.rs`, `ports/keylayer-openmls/src/lib.rs`, `tests/loopback_e2e.rs`, `tests/restart_pins.rs`; `Session::open` in `ffi/src/lib.rs:465`, `ffi/tests/session_pins.rs` (15 calls), `tracing_pins.rs` (5), `record_pins.rs` (4), `sealed_timeline_pins.rs` (3), `ffi/examples/measure_artifacts.rs` (2); Kotlin `ChatSession.open` / `SocialSurface.open` in `SocialSurface.kt`, `SocialActivity.kt`, `SocialJourneyTest.kt`, `GossipWiringTest.kt`, `PairingJourneyTest.kt`. `ffi/tests/rules_pins.rs` opens no session | `grep -rlE 'OpenMlsKeyLayer::(new\|persistent)\|Persona::new'` and `grep -rn 'Session::open'` over `core ports ffi bin`; `grep -rln 'ChatSession.open\|SocialSurface.open' android/social/src` |
| V29 | `WIRE-REGISTER.md` scopes itself to "every serialized artifact this crate reads or writes" (`core/social-tree-core`), so a row for a format owned by `transport-iroh` or `key-custody` needs that sentence widened in the same edit | `core/social-tree-core/WIRE-REGISTER.md:3` |

Not verified, and carried as discovery tasks: the part of D1 that V26 does not answer (the
proof's byte length and any bound on identity length, which keys the root's signature must
cover, the sites confirmed by a build, and openmls 0.10); whether the card fits one QR (D2); the scanner and QR libraries (D3); every
name that M1, M2 and MH will create (D4); the Android custody medium (D5); the archive's
libraries and cost on the phones (D6); whether the enforcement walker can grade chat rows (D7).
D1 and D5 are run once, by the persona-identity plan's IF.D2, and cited from here as
"persona-identity IF.D2" (see Phase 0).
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
- `docs/ENFORCEMENT-SCENARIOS.md` — gains the descent refusal (M3.1b), the invitation rows and
  the row for "a card names what it grants before it is shown" (M3.7d; the 2026-09-08 decision
  says that rule "belongs in the matrix", V20); form depends on D7.
- `.github/workflows/ci.yml` — a clippy and a fmt arm for the new `key-custody` crate, in the
  commit that adds it (M3.5a); the purity clippy for `chat-core` (M3.7e). V27.
- `docs/PLATFORM-POSTURE.md` — read before any wording about backup or restore (M3.5c); changed
  only if the archive wording makes a claim it does not already cover.
- `CHANGELOG.md` — `[Unreleased]` entries written on the branch by each task a person can
  observe (M3.1d, M3.2b, M3.3b, M3.4a, M3.5c, M3.7c); collected at M3.6.
- `ops/RELEASING.md` — the `croft-social-v0.2.0` cut (M3.6).
- `core/social-tree-core/WIRE-REGISTER.md` — gains the pairing blob row, versions 2 and 3
  (M3.2a; parent decision 6, item 3). The archive (M3.5a) and the invitation package (M3.7a)
  are a stored format and a wire format; each adds its row in its own part (agent decision 8).
  Its opening sentence scopes the register to one crate (V29); M3.2a widens it in the same edit.
- `TODO.md` (croft) — the items this plan defers (revocation, rotation, the published record)
  are filed at M3.10.
- `android/social/src/main/AndroidManifest.xml` — the comment listing what is deliberately not
  requested gains the reason for CAMERA (M3.3b). Code, listed here because the comment is prose a
  reviewer reads.
- discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the family table's
  State cell for this plan (M3.10, by PR to discovery).
- Sibling plans that cite this plan's ids (the delivery-engine plan, the social-app plan, the
  people plan and the persona-identity plan; cited by task id, since their line numbers move):
  no id is renamed, so none goes stale. Lettered parts (M3.1a…) are additions under the same
  id. The people plan's PP.2a and PP.2b read M3.4a's record and listing; the persona-identity
  plan's IF.7a edits this plan's open questions and the M3.1 gate as each of its sections is
  walked.
- discovery `alpha/thinking/identity-flows-from-the-persona.md` — the persona-identity plan's
  design note, not yet written (its IF.1 creates it). Nothing here edits it; M3.1's gate reads
  its section states.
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
- **Calendar and external dependencies.** The parent ACCEPTED (P1-1, answered: building
  waits); the delivery-engine plan through M2; the test rig (MH); the persona-identity plan's
  walks (IF.1 before M3.1a, M3.1d and M3.5a; IF.2 before M3.1c, M3.5b, M3.5d, M3.9 and M3.6;
  IF.3 before M3.2a, M3.2b and M3.7a); the release-path plan's M0.5h, which sets
  `allowBackup="false"` on the social manifest, before M3.1d; the
  people plan's PP.2b before the social-app plan's A4 draws the people view; the `DeviceId`
  rename, which has no owner today (open question 2); the release path (M0.5) for M3.6. None
  has a date.
- **Manual steps.** The release tag for M3.6 is pushed by hand through the release path's
  workflow; the owner holds the signing backup. The dry-run tag that goes first has the form
  `croft-social-dry-v<versionName>-rc.<N>` (the release-path plan's Delivery shape), N counting
  up and never reused; for this release, `croft-social-dry-v0.2.0-rc.1` first. The dry-run tag
  and its pre-release are deleted after the run.
- **Rollback.** Each task is one merge commit and reverts alone until M3.1d lands (M3.1a to
  M3.1c add the signed path beside the bare one and change nothing a phone holds). After M3.1d a
  client's identity is a root and a credential: reverting the code does not give a phone back
  its earlier identity, so M3.1d and M3.1f ship together in one release and the release note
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
  "identity flows from the persona" was written as a DRAFT on 2026-12-21 (the persona-identity
  plan; design only; walk item P1-3). connect has nothing on did:webvh yet (E161 =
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
M3.1d, M3.2c, M3.3a, M3.3b, M3.4b, M3.4c, M3.5c and M3.7c land the surface method, the permission or
library, and the journey test, with whatever words a test needs marked provisional; the
social-app plan's A4 then draws the screens and settles the words; this plan's runs on phones
(M3.3c, M3.5d, M3.9) and its release (M3.6) come after A4. The dependency between the two
plans is by lettered part, never whole task to whole task. Since the walk's P1-2 answer the
facts of the people view are the people plan's: M3.4b is in the list above for the diagnostics
export only, and the read that hands a contact's pairing record to a screen is the people
plan's PP.2b.

#### Phase 0 — Discovery (no production code)

Run D2, D3, D6 and D7 before M3.1a. D1 and D5 are defined here and run once, read-only, by the
persona-identity plan's IF.D2, because the options put to the owner in that plan's walk depend
on them (that plan's agent decision 4); this plan does not repeat them and cites the result as
"persona-identity IF.D2". D1's first question is already answered by a June proof (V26), and the
sites were read in Pass 2 (V2, V24); what is left of D1 is a build, not a read, so it is run
here: once the parent is ACCEPTED, without waiting for the delivery engine, and before the
persona-identity plan's IF.3 walk, whose question 10 is asked only on D1's answer (agent
decision 22). The finding is sent back to that plan's note. The same holds for any part of D5
that IF.D2 records as "not answerable by reading". Run D4 when the delivery engine reaches M2 and the
test rig has exited, and again before any task whose fields cite it. Findings go into Verified
Assumptions; if a finding changes a task, the task is changed here and the change is logged.

- [ ] **D1: Where can an application refuse a credential in openmls 0.8.1, and what can a bare
  credential carry?** Partly answered 2026-12-21 from work already done; the rest is a build.
  - **Answered, by citation (V26):** identity bytes can carry the proof under openmls 0.8.1.
    discovery `alpha/Proofs/lineage-groups/T1_LINEAGE_CREDENTIAL_FINDINGS.md` (2026-06-16) put
    a root-signed claim in a structured `BasicCredential` identity, read it off another
    member's leaf, verified it against the root, and rejected a forged one. openmls does not
    check it; the application does. So open question 3 is not asked on 0.8.1's account. The
    parent's open question 6 already said this proof is "read first".
  - **Answered, by reading (V2, V24):** where croft reads or skips a credential today:
    `principal_in_key_package`, the member lookup in `enact_departure`, the sender of a staged
    commit, and, with no read at all, `join_from_welcome` and the Add proposals inside a
    staged commit. M3.1b lists them.
  - **Probe (what is left):** a scratch crate outside the repo, starting from the T1 test,
    that (1) records the byte length of (root public key, client public key, root signature)
    and whether openmls bounds identity length; (2) refuses a forged credential at each site
    above, including a Welcome whose tree holds a forged leaf (through
    `StagedWelcome::members` before `into_group`) and the added leaf of an Add commit
    (through `StagedCommit::add_proposals`); (3) says which bytes the root's signature must
    cover so that both the MLS leaf key and the device key are bound to the root (V3: they are
    different keys today); (4) repeats the build against openmls 0.10.0-rc.3, which croft
    `TODO.md` names as the next version and which is not in the local registry, so that step
    needs a fetch.
  - **Success criteria:** the byte length; the list of sites confirmed by a refusal at each,
    the Welcome path and the added leaf of an Add commit among them; the bytes the signature
    covers, or two shapes that both work, stated as a question for the persona-identity
    plan's IF.3 table before M3.1a starts; a yes or no for 0.10.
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
- [ ] **D5: Where does the root key rest on an Android phone?** Run once by persona-identity
  IF.D2; cited from there. D5 finds what the platform allows; which medium is chosen is that
  plan's question 2 (IF.1). Widened in Pass 2: D5 also says whether the root's bytes cross the
  FFI into Kotlin at all under each medium (they must, if an Android Keystore key wraps a key
  generated in Rust), and what the loader can tell apart when a wrapped root cannot be opened.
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
    time on the slower phone; the numbers recorded here as `Measured`. Timings only are
    recorded; no dump of either phone's state is taken or published (the walk's P1-9 rule for
    phone data would apply to one).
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

**Done when (Phase 0):** D2, D3, D6 and D7 have written their findings into Verified
Assumptions before M3.1a starts; D1's build has written its four results there before the
persona-identity plan's IF.3 walk; D5 is recorded there as "persona-identity IF.D2" with
that plan's evidence, plus any part run here; D4 before the first task that cites it.

#### M3.1 — Persona root and signed client credential

- [ ] **M3.1 Persona root and signed client credential.** *Probe:* RED-first in `keylayer-openmls`:
  root Ed25519 keypair in a `Zeroize` newtype; a client credential = client key + root signature
  over it; the credential-validation hook verifies descent; `PrincipalId` = root public key,
  `DeviceId` = client key. This carries out true-up items 10, 12, 13 and 42, which belong to the
  plan "identity flows from the persona". *Success:* a device-Group forms under
  lineage-restricted admission and rejects a non-descendant, on croft's stack; the FULL scenario
  library re-runs on signed credentials at T1 and T2 (plan decision 31); `Verified (rung A,
  loopback)`. *Gates:* the persona-identity plan
  (discovery `alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md`) exists as a
  DRAFT, met 2026-12-21, and the sections of its design note that M3.1 reads are WALKED: IF.1
  (the root) before M3.1a and M3.1d, IF.2 (devices) before M3.1c; the `DeviceId` rename as that
  plan's question 7 settles it.

  "The credential-validation hook" is the spec's phrase (§6.6.5). croft has no such hook today:
  credentials are read at three call sites that check length only (V2), and the path the app
  really runs to seat a member, `Session::accept_invite` into `join_from_welcome`, reads none
  (V24). M3.1b names every site that must check descent and D1's build confirms the list. The
  task is six parts. The signed path is added beside the bare one (M3.1a to M3.1c), the phone
  moves to it (M3.1d), the scenario library moves to it (M3.1e), and the bare path is then
  removed (M3.1f); changing the bare path in place would turn every suite red at once (V28)
  and no part could pass `make gate` alone (agent decision 15).
  The gate was first written as "the sibling plan exists as a DRAFT; the application pass for
  the DeviceId rename". The owner's answer to walk item P1-3 ("8", open question 1) had that
  plan written, and the ledger's reading keeps M3.1 "gated on its walked draft", so the gate
  now names the file and the walked sections; that plan's IF.7a keeps the section names here
  current as each walk ends. True-up item 10 files the rename as croft work and no plan or TODO
  carries it, so the application pass cannot meet that half; it is open question 2, the same
  question as the persona-identity plan's question 7.

- [ ] **M3.1a The root, the client credential and the descent check, as code with no caller
  yet.**
  **Goal:** a root key that signs a client key, and one function that says whether a credential
  descends from the root it names.
  **Changes:**
  - [ ] `ports/keylayer-openmls/src/identity.rs`: a root keypair newtype that derives `Zeroize`
    and `ZeroizeOnDrop` and has no `Debug` that prints the secret; a second `Persona`
    constructor that builds the credential from (root public key, client key, root signature)
    in the shape D1 fixed, beside `Persona::new` (`:38`) and `Persona::over` (`:54`), which
    stay; a new function that returns the principal only when the root's signature holds.
    `credential_principal` (`:109`) is not changed in this part (agent decision 15).
  - [ ] `ports/keylayer-openmls/Cargo.toml`: `zeroize` named directly (it is already in the
    lockfile, V14), with the reason in the commit.
  - [ ] `ports/keylayer-openmls/tests/descent_pins.rs` (new): the pins below.
  **Call chain:** none into the app yet. M3.1b is the first caller (the key layer) and M3.1c
  the first caller from a session. This part is not wired, and is not called done as a feature
  until M3.1c's pin through `Session::accept_invite` is green.
  **Wiring test:** in M3.1c. Within this part:
  `descent_pins.rs::a_credential_whose_signature_is_not_its_roots_is_refused_naming_descent`,
  through the new public function. RED at start (the function does not exist).
  **Depends on:** D1's build (the byte length and which bytes the signature covers; that the
  proof fits is V26); the persona-identity plan's IF.1 WALKED (its question 1, whether the root
  is in daily use, gates this part); open question 3 only if D1's build finds a bound that
  the proof exceeds.
  **Write-set:** `ports/keylayer-openmls/src/identity.rs`; `ports/keylayer-openmls/Cargo.toml`
  with `Cargo.lock` (one unit); `ports/keylayer-openmls/tests/descent_pins.rs`.
  **Risks:** "the client key" is three keys in code (V3): the MLS leaf's signature key, and
  the device key that signs envelopes and is also the iroh endpoint key. A credential that
  binds only the leaf key leaves the resolver's device-to-principal pair an assertion. Which
  bytes the signature covers is D1's third result and a row of the persona-identity plan's
  IF.3 table; this part builds what that row says and does not choose between two shapes
  itself. Secret material follows croft's rule: the root lives in the zeroizing newtype, is
  never logged, and a pin asserts that its `Debug` output and every error string carry none
  of its bytes.
  **Done when:**
  1. *Behavioural:* a credential signed by root R reads as principal R; one whose signature is
     forged, or signed by another root, is refused with a reason that names descent.
  2. *Verification:* `cargo test -p keylayer-openmls --test descent_pins`, and `make gate`
     green with every existing suite untouched.
  **Validation:** narrow. Unit tests; `cargo mutants` on `identity.rs` after green,
  survivors triaged in the Execution Log.

- [ ] **M3.1b The key layer refuses a non-descendant at every site that seats or accepts a
  leaf.**
  **Goal:** a key layer built over a signed persona seats no leaf, and joins no group, unless
  every credential it relies on descends from the root it names.
  **Changes:**
  - [ ] `ports/keylayer-openmls/src/lib.rs`: a constructor over a signed persona, beside `new`
    (`:84`) and `persistent` (`:560`), which stay until M3.1f. On a layer built that way
    descent is verified, and refused in words, at: `principal_in_key_package` (`:119`, the host
    about to add an invitee); `join_from_welcome` (`:240-275`), for every member of the
    Welcome's tree before `into_group` (`:253`); `stage_commit` (`:435`), for the sender's
    credential (`:452`) and for the key package of every Add proposal in the staged commit;
    the member lookup in `enact_departure` (`:363`). The openmls calls that expose the
    Welcome's members and a commit's Add proposals are named in V24 and confirmed by D1's
    build.
  - [ ] `ports/keylayer-openmls/tests/loopback_e2e.rs`: new cases on signed credentials: a
    joiner refuses a Welcome whose tree holds a leaf that does not descend from its root; a
    host refuses a key package whose credential is forged; a device-Group forms from two
    clients of one root and a client of another root is refused. The existing bare cases stay
    as they are until M3.1f.
  - [ ] `docs/ENFORCEMENT-SCENARIOS.md`: the descent refusal row with its `RUST:` pin, in the
    form D7 found.
  **Call chain:** the joiner: `Session::accept_invite` (`ffi/src/session.rs:980`) →
  `join_from_welcome` (`lib.rs:240`) → the descent check on each member → `into_group`. The
  host: `Session::invite` (`session.rs:898`) → `principal_in_key_package` (`:907`,
  `lib.rs:119`) → the descent check. `stage_commit` has no caller in `ffi/src` (V24): its
  check is reached by the loopback suite today and by whatever later carries commits to a
  session, which is not this plan's work. In this part the session still builds a bare layer,
  so the chain is live from the key layer down; M3.1c connects the session.
  **Wiring test:**
  `loopback_e2e.rs::a_joiner_refuses_a_welcome_whose_tree_holds_a_leaf_that_does_not_descend_from_its_root`,
  through `join_from_welcome`, the function `accept_invite` calls. RED at start. The pin
  through the session is M3.1c's, and this part is not called wired until that pin is green.
  **Depends on:** M3.1a, D7; D1's build for the confirmed list of sites.
  **Write-set:** `ports/keylayer-openmls/src/lib.rs`;
  `ports/keylayer-openmls/tests/loopback_e2e.rs`; `docs/ENFORCEMENT-SCENARIOS.md`.
  **Risks:** the wiring test first written for this part staged an external commit through
  `stage_commit`, which the app never calls, and would have gone green while a phone seated
  by a Welcome verified nobody (Pass 2, lens C). That case is kept as a case and is never the
  proof of wiring. A layer with two constructors is a downgrade path for as long as the bare
  one is reachable; M3.1f removes it and pins the removal. Verifying every member of a
  Welcome's tree costs time in proportion to the group's size; the cost is measured in the
  loopback case and recorded.
  **Done when:**
  1. *Behavioural:* on croft's stack a joiner refuses a Welcome from a tree that holds a
     non-descendant, a host refuses a forged key package, and a device-Group forms under
     lineage-restricted admission and rejects a non-descendant.
     `Verified (rung A, loopback; real openmls, in-process transport)`.
  2. *Verification:* `cargo test -p keylayer-openmls --test loopback_e2e` and
     `cargo test -p call-core --test enforcement_matrix` (or the walker D7 names).
  **Validation:** moderate. Tests plus the full `make gate`.

- [ ] **M3.1c The session opens signed; principal and device stop being the same bytes.**
  **Goal:** a session opened the new way has `PrincipalId` equal to the root public key and
  `DeviceId` equal to the client key, end to end through the FFI, and refuses a Welcome from
  a host that does not descend from its root.
  **Changes:**
  - [ ] `ffi/src/session.rs`, with its uniffi export in `ffi/src/lib.rs` (one unit: a session
    constructor and the line that exposes it): a second way to open a session, beside
    `Session::open` (`:127`), which is unchanged here and removed in M3.1f. It takes the
    client key and what open question 4 settles (the root-signed credential, or the root;
    the persona-identity plan's question 4), so its name and arguments are written when that
    walk has ended and not before. It builds the signed key layer of M3.1b, does not derive
    the principal from the device id (as `:138` does), and registers the real
    device-to-principal pairs (where `:384-392` registers asserted ones).
  - [ ] `ffi/tests/session_pins.rs`: a session opened signed refuses, in words, a Welcome
    from a host whose credential does not descend from its root; two sessions opened under
    one root with different client keys report one principal and two device ids; a record
    authored by one is accepted by the other as the same persona.
  - [ ] `CLAUDE.md` (croft): the identity sentence.
  **Call chain:** the Kotlin `ChatSession` constructor (generated by uniffi from `ffi/`) →
  the new open → the signed key layer → `Session::accept_invite` (`session.rs:980`) →
  `join_from_welcome` → the descent check; and the new open → `RegistryCredentialResolver`
  registration → the fold's `CredentialResolver::resolve`
  (`core/social-tree-core/src/ports/mod.rs:100`).
  **Wiring test:**
  `session_pins.rs::a_session_refuses_a_welcome_from_a_host_whose_credential_does_not_descend_from_its_root`,
  through `Session::accept_invite`, the path the app runs (agent decision 16); and
  `session_pins.rs::two_clients_of_one_root_are_one_principal_and_two_devices`. Both RED at
  start. The first is the wiring test of M3.1a and M3.1b as well.
  **Depends on:** M3.1b; the persona-identity plan's IF.2 WALKED (its questions 4 and 7: how a
  second device joins, and who carries the `DeviceId` rename; open questions 4 and 2 here).
  **Write-set:** `ffi/src/session.rs` with `ffi/src/lib.rs` (one unit);
  `ffi/tests/session_pins.rs`; `CLAUDE.md`.
  **Risks:** V6: two `DeviceId` types. The per-device lamport rule in the fold keys on device
  id; splitting device from principal is the first time two devices author for one principal in
  a session-level test, so a fold assumption that "one principal has one counter" would surface
  here. The suites and the example that call `Session::open` (V28) keep the bare open until
  M3.1f and are not touched here. The device key keeps its two uses, envelope signer and iroh
  endpoint key (V3); this part does not separate them.
  **Done when:**
  1. *Behavioural:* two clients of one persona are shown as one member and count once, and a
     session will not be seated by a host whose credential is not signed by the root it names.
  2. *Verification:* `cargo test -p croft-ffi --test session_pins` and `make bindings`.
  **Validation:** moderate. Tests, `make gate`, and the Kotlin JVM wiring test through the
  generated bindings.

- [ ] **M3.1d The phone generates and keeps the root.**
  **Goal:** the social app creates a root once, keeps it wrapped at rest, and opens its session
  the signed way, with a client credential the root signed.
  **Changes:**
  - [ ] The identity loader that today writes `social/device.key`
    (`SocialActivity.kt:190-195`) is replaced by the custody medium D5 named. On a files
    directory left by a v0.1.x build it deletes `device.key` (a secret in a plain file must
    not stay) and does with the old store what open question 16 settles. When a wrapped root
    is present and cannot be opened it says so in words and stops; it never makes a new
    persona silently.
  - [ ] The surface that opens the session (`SocialSurface.kt:59`) calls the signed open of
    M3.1c.
  - [ ] A JVM journey test: first launch creates a root; second launch reuses it and the
    principal shown is stable; a launch over a v0.1.x files directory leaves no `device.key`;
    a root that will not unwrap produces the words and no new persona (through a wrapper the
    test makes fail, since a JVM test has no Android Keystore).
  **Call chain:** `SocialActivity` launch → the identity loader → `SocialSurface` →
  the signed `ChatSession` constructor → the session's signed open (M3.1c).
  **Wiring test:** a journey test beside `SocialJourneyTest.kt`, named per D4, that fails if the
  loader hands back a different principal on the second launch.
  **Depends on:** M3.1c; D5 (as persona-identity IF.D2 records it); the persona-identity plan's
  IF.1 WALKED (its questions 2 and 3: where the root rests, and what a person sees at first
  run); D4 (file names); open question 16 (the earlier build's store); the release-path plan's
  M0.5h, which sets `allowBackup="false"` on the social manifest (V12), so that Android's own
  backup or a device-to-device transfer never carries a wrapped root to a phone that cannot
  open it. This part does not set it a second time; its journey for the unopenable root is
  the guard if that ever regresses.
  **Write-set:** per D4, three files: the loader, the surface, the journey test.
  **Risks:** a JVM test has no Android Keystore, so the wrapping itself is first exercised on a
  device (M3.3c is the first device run that would show it). A phone that carries a v0.1.x
  install starts as a new persona (Decided by agent 2). Secret material on the Kotlin side:
  where D5 finds that root or client-key bytes must cross the FFI, they are held only in a
  `ByteArray` that is overwritten after use, never in a `String`, never logged and never in
  saved state; the app logs its whole state today, draft text included
  (`SocialActivity.kt:157-160`), so the journey test asserts that no log line carries key
  bytes.
  **Done when:**
  1. *Behavioural:* a fresh install shows one stable persona across restarts; the root and the
     device key are in no plain file; a phone updated from v0.1.x holds no `device.key`. The
     MLS store still keeps the leaf's key pairs in the app-private redb file (V25); this plan
     does not change that and does not claim otherwise (agent decision 23).
  2. *Verification:* `cd android && ./gradlew :social:testDebugUnitTest`; then on the emulator,
     install the v0.1.0 build, launch it, install this build over it, launch, and
     `adb shell run-as ing.croft.social ls files/social` shows no `device.key` (run on a
     fresh install the check cannot fail, so it is run over the old build).
  **Validation:** moderate. Tests plus the emulator update run.

- [ ] **M3.1e The scenario library re-runs on signed credentials (plan decision 31).**
  **Goal:** every scenario the test rig holds passes at T1 and T2 with signed credentials, or
  its failure is a finding.
  **Changes:** per D4. The library and its runners are built by the test-rig plan; this part
  changes how the library's personas are made, and nothing else.
  **Call chain:** per D4 (the library's entry point at each tier).
  **Wiring test:** the library itself, run with its personas made the signed way: RED at start
  because its persona builder makes bare ones (per D4), GREEN when every scenario runs signed.
  M3.1f then removes the bare builder, so a scenario cannot slip back.
  **Depends on:** M3.1c; the test rig's exit; D4.
  **Write-set:** per D4.
  **Risks:** the library may be large enough that this part needs to split by tier.
  **Done when:**
  1. *Behavioural:* the full library is green at T1 and T2 on signed credentials, each rung
     named, or a stated reason per rung that cannot run (plan decision 31).
  2. *Verification:* the two commands D4 records.
  **Validation:** broad. The two tiers' end states compared as MH.5 does.

- [ ] **M3.1f The bare path is removed.**
  **Goal:** no way is left to build a key layer or open a session on an unsigned credential.
  **Changes:** every remaining user of the bare constructors moves to the signed ones, then
  the bare ones are deleted: `Session::open`, the bare forms of `OpenMlsKeyLayer::new` and
  `persistent`, `Persona::new`'s bare credential, and `credential_principal`. The users
  counted on 2026-12-21 (V28) are two key-layer test files, four `ffi/tests/` files, one
  example, `ffi/src/lib.rs:464-465`, and three Kotlin test files. That is more than three
  files, so the part runs as numbered steps of at most three files each, listed by a fresh
  `grep -rlE` before it starts; each step is green on its own because both paths exist until
  the last step, and the last step is the deletion.
  **Call chain:** none added; this part removes one.
  **Wiring test:** the last step's
  `descent_pins.rs::a_bare_thirty_two_byte_credential_is_refused_wherever_a_credential_is_read`,
  RED before the deletion; and the compiler, which refuses any call left to a deleted
  constructor.
  **Depends on:** M3.1d, M3.1e.
  **Write-set:** stated per step before the part starts; three files at most in each.
  **Risks:** `tests/persistence_pins.rs` and `tests/fold_harness/` build personas by other
  routes that the V28 grep did not match; the fresh grep is by type, not by constructor name.
  **Done when:**
  1. *Behavioural:* a credential that is 32 bare bytes is refused at every site of M3.1b,
     with no constructor that turns the check off.
  2. *Verification:* `grep -rnE 'credential_principal|Session::open\(' core ports ffi bin`
     returns nothing outside history; `make gate`.
  **Validation:** moderate.

#### M3.2 — The one card, with its chat section

- [ ] **M3.2 The one card, with its chat section (plan decision 30).** *Probe:* the owner decided
  on 2026-09-08 "one card, with either capability omittable"
  (`croft/plans/2026-09-08-plan-one-stream-calling-and-chat.md:154-177`): one format, two
  optional sections, one encoder, one scanner, each section with its own version. Chat pairing
  is the chat section: root public key + a signature over (client key, dial card) that a reader
  can trace to that root. Which key makes that signature, the root itself or the client
  credential, is not fixed here: it is the row "the card's chat section" of the
  persona-identity plan's IF.3 table (open question 14). The card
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
    the row with versions 2 and 3, and widens the opening sentence, which scopes the register
    to its own crate (V29), to name the formats of other crates it lists.
  **Call chain:** `GossipLink::pairing_code` (`ffi/src/link.rs:148`) → `encode_blob`
  (`pairing.rs`) → the card encoder; `read_pairing_code` (`link.rs:269`) → the card decoder.
  **Wiring test:** `ffi/tests/link_pins.rs::a_pairing_code_round_trips_through_the_boundary_types`
  (`:83`) goes RED when the format changes and GREEN when the FFI reads the card; it is in
  M3.2b's write-set, so within this part the proof is
  `pairing_pins.rs::a_version_two_blob_is_refused_naming_the_older_build`, and the part is not
  called wired until M3.2b.
  **Depends on:** M3.1a (the proof's length), D2. Open question 5 (who owns the card format;
  the persona-identity plan's question 11, walked in IF.3). The people plan's open question 3
  offers "a name they assert on their card (identity-and-pairing M3.2)" as one option; if
  that is the answer the chat section gains a name field and D2's length changes, so this
  part reads that question's state before it pins the length.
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
  **Goal:** a card read by the app has had its signature over (client key, dial card)
  verified back to the root it names, and the reader is told what the card grants.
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
  **Depends on:** M3.2a, M3.1c; open question 14 (which key signs the chat section: the
  persona-identity plan's question 1, walked in IF.1, and its IF.3 table row). A dial card
  carries addresses (`ports/transport-iroh/src/pairing.rs:62-64`), so a root signature over
  it needs the root each time a code is shown; that is a fact for that walk, not a choice
  made here.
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
  [device: android x2]. *Success:* two fresh installs pair by camera on the two phones.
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

- [ ] **M3.3c Two fresh installs pair by camera on the two phones.** [device: android x2]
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

  Since the walk's P1-2 answer, the people plan is the home of the social graph for messaging.
  This task stores the record and puts it in the export. What a person in the graph is, and the
  read that puts "how and when" on a contact, are the people plan's PP.2a and PP.2b, which read
  this record; the social-app plan's A4 draws the screen.

- [ ] **M3.4a The record is stored and read back.**
  **Goal:** a pairing leaves a durable local fact: whose root, which client, when, how.
  **Changes:**
  - [ ] `ports/store-redb/src/local.rs`, with the table's declaration and its `ALL_TABLES`
    entry in `ports/store-redb/src/tables.rs` (one unit, V17; agent decision 18): a
    `PairingRecord` table beside the group title (`local.rs:16, 33`); the provenance is a
    closed set of three values (scan, typed, archive). One record per (root, client): a
    second read of the same card keeps the first time and method (agent decision 19).
  - [ ] `ffi/src/session.rs`: writing the record when a card is accepted, with the time passed
    in by the shell (the core reads no clock); listing records.
  - [ ] `ffi/tests/session_pins.rs`: the record survives closing and reopening the store; all
    three provenances are stored and none changes what the session will accept; the same
    card read twice leaves one record.
  **Call chain:** a new session method → `local.rs`. Nothing in the app calls it in this
  part: `pairWith` today only sets a field in memory and `read_pairing_code` touches no
  session (V10, V11). M3.4c is the caller, and this part is not called wired until M3.4c's
  journey test is green.
  **Wiring test:** `session_pins.rs::a_pairing_survives_restart_with_how_and_when`. RED at start.
  **Depends on:** M3.2b; open question 13; D4 for how M2.7's take-back stores a peer, which this record
  "inherits" (delivery-engine plan, M2.7). The people plan's PP.2a and PP.2b depend on this
  part as built.
  **Write-set:** `ports/store-redb/src/local.rs` with `ports/store-redb/src/tables.rs` (one
  unit); `ffi/src/session.rs`; `ffi/tests/session_pins.rs`.
  **Risks:** the record is written when a card is read and its signature verified, which is
  before any contact: a photographed or old card still leaves a record. The record states
  that act and nothing more. No surface may read "reachable" or "connected" from it;
  croft's rule is that such a claim comes from a live signal. Whether a person not yet
  reached is shown differently is the people plan's (PP.2a) and the social-app plan's A4.
  Open question 13 may add a field (how to reach the person after a restore); this part
  waits on it. If M2.7 already made a peer table, this is a widening of that table, not a second
  one; D4 settles it before the part starts. The people plan owns the facts and rules of the
  people view (parent decision 50; walk item P1-2); this record feeds it and is not a graph
  edge. The record's fields, its three provenance values and the listing are what PP.2a and
  PP.2b read, so a change to any of them after this part lands is a change to the people plan
  too. The removed-peers set of M2.7a is read by the people plan's PP.1b; widening that table
  here must keep that read working.
  **Done when:**
  1. *Behavioural:* after a restart the app still knows who was paired, when and how.
  2. *Verification:* `cargo test -p croft-ffi --test session_pins`.
  **Validation:** moderate.

- [ ] **M3.4b The record is in the diagnostics export and on the contact.**
  **Goal:** a phone's exported state includes its pairings. The half of the title that puts how
  and when on the contact is built by the people plan's PP.2b (the read across the FFI) and
  drawn by the social-app plan's A4; one plan builds that read, and it is not this one.
  **Changes:** per D4: the pairing records added to the export (the export is the delivery
  engine's M1.7). No surface method for the contact is added here.
  **Call chain / Wiring test / Write-set:** per D4.
  **Depends on:** M3.4a; M1.7. Not A4 and not the people plan: nothing here waits on either,
  and A4's people part waits on PP.2b, not on this part.
  **Risks:** the export must not carry key material; a pairing record holds public keys only,
  and the test asserts that.
  **Done when:**
  1. *Behavioural:* an export taken after pairing lists the pairing, with its date and method.
     That the contact shows them as context, with no control that depends on them, is PP.2b's
     and A4's to show and is checked on phones in M3.3c's run.
  2. *Verification:* the export's test command per D4.
  **Validation:** moderate.

- [ ] **M3.4c The app writes the record when a card is read.**
  **Goal:** a pairing made in the app, by typing or by camera, leaves M3.4a's record.
  **Changes:** per D4, at most three files: the surface's `pairWith` (`SocialSurface.kt:147`
  today) calls M3.4a's session method with the method used (typed or scan) and the time read
  by the shell; the generated binding; a journey test.
  **Call chain:** the pairing screen or the scan screen → the surface's `pairWith(code)` →
  `readPairingCode` → the session's record method (M3.4a) → `local.rs`.
  **Wiring test:** a journey test beside `PairingJourneyTest.kt`, named per D4: pair, close
  the surface, open it on the same store, and the pairing is listed with its method. RED at
  start. It is the wiring test of M3.4a as well.
  **Depends on:** M3.4a; D4. Before M3.3b's scan screen exists the method recorded is
  "typed"; M3.3b's journey test asserts "scan" for a scanned card. Not A4: this part lands
  first.
  **Write-set:** per D4.
  **Risks:** `pairWith` also starts the link when the code names a group
  (`SocialSurface.kt:151-158`); a refusal there must not leave a record that says more than
  "a card was read".
  **Done when:**
  1. *Behavioural:* after pairing on the emulator and restarting the app, the pairing is
     still listed, with how and when.
  2. *Verification:* `cd android && ./gradlew :social:testDebugUnitTest`.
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

  Pass 2 found that this Success cannot be met by the tasks below as first written: nothing
  in the family builds how a restored client gets back into a group (who commits the Add,
  and how the new client's key package reaches them), and the run exported from a phone that
  kept running, which is not a lost phone. Whether getting back into groups is part of this
  release is the owner's (open question 13). Until it is answered the parts below claim only
  what they build: the persona and the pairing records come back; group membership is not
  claimed.

- [ ] **M3.5a The archive format: seal and open.**
  **Goal:** bytes in, a passphrase-sealed portable file out, and back, with a version byte.
  **Changes:**
  - [ ] A new crate for the custody port's adapter (`ports/key-custody/`: its `Cargo.toml`, the
    workspace `Cargo.toml` member line, `Cargo.lock`, and its clippy and fmt arms in
    `.github/workflows/ci.yml` are one unit, the crate's registration; V27, agent decision 20)
    with the argon2 crate D6 chose.
  - [ ] `ports/key-custody/src/lib.rs`: seal and open; the passphrase, the derived key and
    the plaintext buffer in zeroizing newtypes, none with a `Debug` that prints it; wrong
    passphrase, truncation and an unknown version each refused in words that carry no secret
    bytes. The format has a versioned section for identity mappings that holds no entries in
    this version (agent decision 17).
  - [ ] `ports/key-custody/tests/archive_pins.rs`.
  - [ ] An ADR recording the custody seam's design (the adr agent), superseding ADR-0003
    Decision 5's "named, not designed"; it is the fourth file, so it lands as the first commit
    of M3.5b's PR if it cannot ride as part of the crate's unit.
  **Call chain:** none into the app yet; M3.5b is the caller. This part is not wired, and is
  not called done as a feature until M3.5b's wiring test is green.
  **Wiring test:** `ffi/tests/custody_pins.rs` in M3.5b. Within this part:
  `archive_pins.rs::a_wrong_passphrase_is_refused_and_reveals_nothing`.
  **Depends on:** M3.1a, D6; the persona-identity plan's IF.1 WALKED (its question 2, where the
  root rests, gates what the archive must be able to take out).
  **Write-set:** the crate's registration unit (manifests, lockfile, CI arms);
  `ports/key-custody/src/lib.rs`; `ports/key-custody/tests/archive_pins.rs`.
  **Risks:** a hand-rolled container is the classic mistake; the format is a documented
  composition of the D6 crates and nothing invented. The spec requires ciphertext only at rest
  and "exactly the lost principal's authority and never more" (§7.3.9).
  **Done when:**
  1. *Behavioural:* a sealed archive opens only with its passphrase and says which version
     wrote it.
  2. *Verification:* `cargo test -p key-custody` (crate name fixed in this part).
  **Validation:** narrow, plus `cargo mutants` on the crate.

- [ ] **M3.5b Export and import through the session.**
  **Goal:** the session exports the root and the pairing records, with the mappings section
  empty (agent decision 17), and a store imports them and comes up as the same persona with a
  new client key.
  **Changes:** `ffi/src/custody.rs` (new) with its line in `ffi/src/lib.rs` (one unit);
  `ffi/tests/custody_pins.rs`; `ports/keylayer-openmls/src/identity.rs` if the root must be
  read out through a custody-only path (ADR-0003 forbids an export method on `KeyLayer`, V16).
  **Call chain:** the app's "back up" → a new FFI export call → session state → `key-custody`
  seal; the app's "restore" → import → open → a new client key signed by the restored root →
  `Session::open`.
  **Wiring test:** `custody_pins.rs::an_imported_archive_is_the_same_persona_on_a_new_client`:
  export from one temp store, import into another, assert equal principal, different device id,
  pairing records present, and that a message sealed before the import does not open on the
  restored client (the limit of plan decision 32, asserted, not just stated). Further pins in
  the same file: an import that is stopped partway reopens as "not restored" and can be run
  again (the step that makes the persona usable is written last; agent decision 21);
  importing the same archive twice gives the same persona and one client key; an import onto
  a store that already holds a persona does not replace it without the explicit choice open
  question 15 settles.
  **Depends on:** M3.5a, M3.4a, M3.1c. Open question 4 (where the root lives; the
  persona-identity plan's question 4, IF.2). What a mapping is belongs to that plan's
  question 14 (IF.5) and is not fixed here: the section is empty until that answer, and its
  entry format then arrives as a new format version under M1.8's test. Open question 13
  (whether the archive must also carry how to reach each person) and open question 15 (a
  persona already on the phone).
  **Write-set:** `ffi/src/custody.rs` with `ffi/src/lib.rs`; `ffi/tests/custody_pins.rs`;
  `ports/keylayer-openmls/src/identity.rs`.
  **Risks:** M3.1d makes a root at first launch, so every restore on a phone meets a persona
  that already exists; refusing outright would make restore impossible and replacing without
  asking could discard a root that has already paired. The rule is open question 15; the
  invariant that it is never silent is pinned here either way. Root bytes read out for the
  archive stay in the zeroizing newtype of M3.1a through the custody-only path and are not
  copied into a plain buffer.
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
  so no storage permission is added. After writing, the surface opens the written file with
  the passphrase just given and reports "saved" only if it opens (croft's rule: never report
  an outcome that was not observed).
  **Call chain:** the screen → the surface → the FFI export or import.
  **Wiring test:** per D4; it fails if restore completes without the limit sentence having been
  shown.
  **Depends on:** M3.5b; `docs/PLATFORM-POSTURE.md` read first. Not A4: this part lands first
  and A4 depends on it; the limit sentence is provisional until A4 settles it.
  **Write-set:** per D4.
  **Risks:** the passphrase is typed on a phone keyboard. It is not part of the state the app
  logs (`SocialActivity.kt:157-160` logs the whole state today, draft text included), is not
  kept in saved UI state, and crosses the FFI as bytes that are overwritten after the call;
  the journey test asserts that no log line and no saved state carries it. How the text field
  avoids holding it as a `String` longer than the call is found at D4, in the module as
  rebuilt. Showing how old an archive is, and how many pairings were made since, is A4's to
  decide and draw.
  **Done when:**
  1. *Behavioural:* on the emulator, back up to a file, clear the app's data, restore, and the
     same persona is shown.
  2. *Verification:* `cd android && ./gradlew :social:testDebugUnitTest`; the emulator run
     recorded in the Execution Log.
  **Validation:** moderate.

- [ ] **M3.5d The restore run: Samsung to a wiped emulator.** [device: android]
  **Goal:** the device proof of the archive.
  **Changes:** a runbook section with the run's result; no code.
  **Call chain / Wiring test:** none (a device run); connected by the runbook entry cited from
  the Execution Log.
  **Depends on:** M3.5c; the social-app plan's A4 (the backup and restore screens); M1.13
  (reconciliation) per D4; open question 13 (what a restore gives back inside a group); open
  question 11 (a device-Group must exist for the re-admission
  half; decided with the persona-identity plan's question 4); that plan's question 6 (what a
  restore is when the root was lost or stolen); a TESTBED claim and the device queue.
  **Write-set:** `ops/RUNBOOK-s2-two-device-sealed-chat.md`.
  **Risks:** "the device-Group re-admits the restored client" needs a device-Group to exist,
  which is M3.9's subject (open question 11), and needs a way back into a group that no task
  builds (open question 13). The run has two rungs. Second phone: the Samsung keeps running.
  Lost phone: the Samsung's social app is stopped before the import and stays stopped to the
  end of the rung, so the restored client is alone; no phone is wiped for this (agent
  decision 24).
  **Done when:**
  1. *Behavioural:* export on the Samsung, import on a wiped emulator, on both rungs: the
     same persona and the same pairing records are shown, and the runbook records what each
     group shows on the restored client and on the other member's phone. `Verified (rung A;
     the restore target is an emulator, named)`. Re-admission and convergence by
     reconciliation are added to this line only by the answer to open question 13; until then
     they are not claimed and the Exit says so.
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
  The words are the root: they cross uniffi as a string and are on screen, so the screen that
  shows them sets `FLAG_SECURE` (no screenshot, no recents thumbnail), offers no copy to the
  clipboard, and the words are in no log line and no saved state; the pin asserts the last
  two.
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
  published record is outside this plan (the persona-identity plan, IF.5). Whether the root
  itself signs invites, which keeps the root in routine use on a phone, is an open question for
  the persona-identity plan (its question 8); so are invite expiry and replay windows (its
  question 9). *Success:* one test per row, an ENFORCEMENT
  matrix row and pin per refusal, both states of the unsigned setting covered; the screens and
  wording are a task in the UI plan and go through `DESIGN.md`. *Gates:* M3.1, M3.4.

  "The UI plan" is the social-app plan, task A4, which draws the invitation screens after
  M3.7c lands (the rule above). The table's fifth row cannot be built or
  tested until "fresh" has a definition, and the first four rows need to know which key signed
  the package; both are questions of the persona-identity plan (its questions 9 and 8, walked
  in IF.3). Open questions 6 and 7 here point there, stay open, and gate M3.7a.

- [ ] **M3.7a The signed invitation package.**
  **Goal:** an invitation is one package whose signature binds the Welcome and the record offer
  to a persona.
  **Changes:** the package format and its verification, in the crate and files open questions
  6 and 7 and D1 settle; pins for round trip, a swapped Welcome, a swapped signer.
  **Call chain:** `Session::invite` (`ffi/src/session.rs:898`) → the signer → the package;
  reading: a new session call beside `read_record` (`:595`) → verify → claims.
  **Wiring test:** an `ffi/tests/` pin, `an_invitation_whose_welcome_was_swapped_is_refused`.
  **Depends on:** M3.1c; open questions 6 and 7, which are answered by the persona-identity
  plan's IF.3 walk (its questions 9 and 8).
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
  **Depends on:** M3.7e; M3.7a for the facts' definitions; open question 6 for "fresh" (the
  persona-identity plan's question 9).
  **Write-set:** `core/chat-core/src/invite.rs` with `core/chat-core/src/lib.rs` (one unit);
  `core/chat-core/tests/invite_rows.rs`.
  **Risks:** the table has a dash in some cells; the exhaustive test is what proves no
  combination falls between rows. The purity lint that would catch a clock read in this
  module does not run on `chat-core` today (V27); M3.7e turns it on first.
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
  outcome and the setting); `ports/store-redb/src/local.rs` with its table in
  `ports/store-redb/src/tables.rs` (one unit; the setting); an `ffi/tests/` pin
  file with one test per row through the session, and one more for the in-room case: an
  invitation from a signer whose card was read by scan a moment earlier is offered as the
  table's second row, with "scan" as the method shown.
  **Call chain:** an invitation arriving → the session's reader → facts → `chat_core` decision
  → outcome → the surface.
  **Wiring test:** `ffi/tests/invite_pins.rs::an_unsigned_invitation_is_refused_until_the_setting_is_turned_on`.
  RED at start.
  **Depends on:** M3.7a, M3.7b, M3.4a.
  **Write-set:** `ffi/src/session.rs`; `ports/store-redb/src/local.rs` with
  `ports/store-redb/src/tables.rs` (one unit); `ffi/tests/invite_pins.rs`.
  **Risks:** croft's rule that a surface never reports an outcome it did not observe: "held" must
  be a stored state a restart keeps, not a screen state.
  **Done when:**
  1. *Behavioural:* each of the five rows, sent to a session, produces its outcome; the setting
     defaults to off on a fresh store and survives restart.
  2. *Verification:* `cargo test -p croft-ffi --test invite_pins`.
  **Validation:** moderate.

- [ ] **M3.7d The refusals, and the grants-named rule, are in the enforcement matrix.**
  **Goal:** each refusing row has a matrix row and a pin the walker checks, and so does the
  rule that a card names what it grants before it is shown.
  **Changes:** `docs/ENFORCEMENT-SCENARIOS.md` rows, including one for the grants-named rule
  whose pin is M3.2c's journey test (the 2026-09-08 decision says the rule "belongs in the
  matrix"; it lands here because M3.2c's write-set is full and this part already edits the
  file; agent decision 25); the walker or its chat counterpart per D7.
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

- [ ] **M3.7e The chat pond's purity is linted in CI.** Runs before M3.7b.
  **Goal:** a clock read or other forbidden call in `core/chat-core` fails CI, as it does in
  `social-tree-core` and `call-core`.
  **Changes:** `core/chat-core/clippy.toml` (new), carrying the disallowed-methods list the
  two other cores use; a clippy arm for `chat-core` in the `core-purity` job of
  `.github/workflows/ci.yml`, in the form of the `call-core` arm (`:62`).
  **Call chain:** a pull request → the `core-purity` job → `cargo clippy -p chat-core`.
  **Wiring test:** the gate watched through a pushed pull request, both ways: a branch that
  adds a clock read to `chat-core` is refused by the job, and the branch without it passes.
  The refused run is linked from the Execution Log.
  **Depends on:** nothing in this plan.
  **Write-set:** `core/chat-core/clippy.toml`; `.github/workflows/ci.yml`.
  **Risks:** `chat-core` has never been linted with `-D warnings` in CI, so the first run may
  be red for reasons that are not purity; those are fixed in this part or the part splits.
  **Done when:**
  1. *Behavioural:* CI refuses a clock read in `chat-core`.
  2. *Verification:* the two runs above, by link.
  **Validation:** moderate.

#### M3.9 — The ring on hardware

- [ ] **M3.9 The ring on hardware (plan decision 27).** *Probe:* no first-draft task formed a
  device-Group on a device. One phone plus `croft-peer` on the laptop as one persona; then both
  phones as one persona plus `croft-peer`. [device: android x2]. A desktop chat app is later
  work this rung moves onto when it exists (roadmap note, not a task here). *Success:* sent on
  one appears on all; a client held back catches up from a sibling; `Verified (rung A; clients
  named: which phones, plus a headless laptop peer without a phone's background limits)`.
  *Gates:* M3.1, M3.5.

  **Goal:** one persona on two and then three real clients.
  **Changes:** runbook rungs and results; whatever `croft-peer` needs to act as a client of a
  persona (per D4). No task above gives a second device a credential under the first device's
  root: M3.1 creates a root on one device and M3.5 moves the whole root. How a second device
  joins a persona is open question 4 (the persona-identity plan's question 4, walked in IF.2),
  and its answer may add a task before this one. This plan names no primary device: which
  device of a ring is primary, who states it, and whether the spec says so are the
  persona-identity plan's questions 12 and 13 (IF.4), and this run forms the ring without
  deciding any of them.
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
  **Depends on:** M3.1f (no release carries the bare path), M3.3c, M3.4c, M3.5d, M3.7d, M3.9;
  open question 13 (what the release says a restore gives back); the social-app plan's A4, whose people part waits
  on the people plan's PP.2b and no longer on a parked plan (open question 10, answered); open
  question 9 (the persona-identity plan's question 5: may a release add devices before one can
  be removed); the
  release path (M0.5), whose M0.5d refuses a tag that does not equal the module's `versionName`
  (`android/social/build.gradle.kts:36`, `0.1.0` today), so the bump is part of this task; the delivery engine's
  M2.7 still present (no release offers pairing without a take-back, V20).
  **Write-set:** `CHANGELOG.md`; `android/social/build.gradle.kts`; `ops/RELEASING.md`.
  **Risks:** the release-path plan's checklist item 9 (does an in-place update keep app data)
  decides whether v0.1.0 phones keep anything at all across this update.
  **Done when:**
  1. *Behavioural:* both phones run v0.2.0 installed from the release page and pair by camera;
     one then joins the other's group from that scan, with the invitation offered as the
     table's second row; and a phone updated from v0.1.0 holds no `device.key`
     (`adb shell run-as ing.croft.social ls files/social`).
  2. *Verification:* the release's asset digest equals the recorded one; `.claude/DEPLOYED.md`
     regenerated shows the tag.
  **Validation:** external write: the dry-run tag first, in the form
  `croft-social-dry-v<versionName>-rc.<N>` (here `croft-social-dry-v0.2.0-rc.1`, N counting up
  and never reused; the tag and its pre-release deleted after the run, per the release-path
  plan's Delivery shape), then the real tag, the published asset read back.

- [ ] **M3.10 Close-out.** Outcome summary against the Exit below, each line with its A.9 tag;
  this file's Status; the parent's family table row (a discovery PR); deferred work filed in
  croft `TODO.md` (revocation, rotation, invite expiry if still open, the published record,
  wrapping the MLS store's key pairs at rest (V25, agent decision 23),
  each citing the persona-identity plan's section where one answers it);
  the worktree removed; and Discoveries, each answering "which pass should have caught this?".
  **Write-set:** this plan file; `TODO.md`; the parent plan (in discovery).
  **Done when:** the Status line says COMPLETE with the release tag, and nothing in Open
  Questions is still tagged BLOCKING or PHASE-GATED.

**Out of scope here, and design questions of the persona-identity plan (plan decision 32; open
question 1, answered).** Revoking one client credential (a stolen phone), its question 5;
persona root compromise or rotation, its question 6; invite expiry and replay policy, its
question 9; whether the root signs invites, its question 8. The primary device of a ring is
also not this plan's: its questions 12 and 13. That plan designs and builds nothing; a build
task that an answer calls for is added to this plan by its IF.7a, with full fields, when the
answer exists. None is written here ahead of the answer.

**What we expect to learn or settle.** Whether bare-signature credentials can carry a descent
proof the hook validates, or the wire-freeze needs a credential type. Whether a QR can carry the
card at a usable ECC. The archive format, which becomes the one thing a user must keep.

**Questions this milestone is expected to raise.** The published record (did:webvh mapping the
atproto DID to the root) is outside this plan; the persona-identity plan's IF.5 owes its design
(that plan's IF.D3 and questions 14 to 17) and connect's E161 depends on it. How much of the trust reasoning a screen must show for a person to decide well.

**Exit.** Pairing by camera with descent proven on the path the app runs (a Welcome from a
host that does not descend is refused through `Session::accept_invite`), `Verified (rung A, two
named phones)`; archive round trip `Verified (rung A, emulator restore target named)`, which
means the persona and the pairing records come back, and means membership of a group only if
open question 13 is answered that way and its tasks are built; the ring on hardware per M3.9;
`croft-social-v0.2.0` published.

## Open Questions

Each is the owner's unless it says otherwise. Tags: BLOCKING (before any task starts),
PHASE-GATED (before the named task), ADVISORY.

Answered in the owner's Pass 1 walk on 2026-12-21 (worktree ledger `ROADMAP-DECISIONS.md`,
"The Pass 1 walk: answers"); the owner's words are quoted exactly:

- **P1-1, what may start before the parent is ACCEPTED. ANSWERED 2026-12-21:** "12". Option 12
  was "looking may start, building waits". Every plan of the family waits on the parent
  ACCEPTED except the witnessed run and the reading tasks of the real-constraints plan.
  Nothing in this plan starts before ACCEPTED.
- **P1-2, where the people in one's graph live. ANSWERED 2026-12-21:** "I think 5 and that
  includes 4 potentially?". Option 5 was a new people plan; it is written (croft
  `plans/2026-12-21-plan-people.md`) and is the home of the social graph for messaging. The
  connections plan stays PARKED as the calling-side rule. See open question 10 and M3.4.
- **P1-3, the plan M3.1 was gated on. ANSWERED 2026-12-21:** "8". Option 8 was to write it as
  its own plan now, design only. See open question 1.

Questions 2 to 7, 9 and 11 below are the same questions as ones the persona-identity plan now
asks, with its Phase 0 facts behind them. Each is walked there, once, and stays open here
until that plan's IF.7a carries the answer back. Old walk items P1-4 and P1-7 are that plan's
questions 4 and 12.

1. **Which plan is "identity flows from the persona"?** M3.1 was gated on that plan existing as
   a DRAFT when the family had ten plans and none of them was it. **ANSWERED 2026-12-21 (walk
   item P1-3), the owner's word:** "8". Option 8 was to write it as its own plan now, design
   only. It is written: discovery `alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md`,
   a DRAFT with Pass 1 done, tasks IF.1 to IF.8 and discovery IF.D1 to IF.D3, twenty design
   questions with their own walk. The ledger's reading: M3.1 "stays gated on its walked draft".
   M3.1's gate now names the file and the sections (see M3.1). The phrase "the identity plan"
   was used two ways in the family; this file says "this plan" for itself and "the
   persona-identity plan" for the other. No longer blocking as a question; the walks it names
   are dependencies of M3.1a, M3.1c and M3.1d.
2. **The `DeviceId` rename has no owner.** True-up item 10 files it as croft work ("a croft TODO
   to rename `DeviceId` to the spec's 'client' across crates and the FFI"). It is not in croft
   `TODO.md`, no plan of the family carries it, and it is 156 lines (170 occurrences, re-counted
   in Pass 2) in 19 files, so it
   cannot meet the three-file rule as one task. Options: one mechanical pull request accepted as
   an exception; or M3.1c proceeds on the old name and the rename is dropped from this plan's
   gates. The same question as the persona-identity plan's question 7 (IF.2); walked there.
   Open. **PHASE-GATED (M3.1c).**
3. **If a bare credential cannot carry the descent proof** (D1's finding), the credential type
   changes, which is a wire-format choice ahead of the wire-freeze. The same question as the
   persona-identity plan's question 10 (IF.3); walked there. Open. **PHASE-GATED (M3.1a)**;
   asked only if D1 says no. On openmls 0.8.1 the June proof says yes (V26); what could still
   say no is a length bound or openmls 0.10, both in D1's build.
4. **How does a second device join a persona?** Nothing in M3.1 gives a second phone, or
   `croft-peer`, a credential under the first phone's root. Two readings fit the plan: the root
   is copied to each device through the archive (M3.9 is gated on M3.5, which suggests this), or
   the root stays on the device that made it and signs a credential for each new device in an
   add-a-device exchange (the spec's "scanning a code, that the principal then attests", and
   `alpha/thinking/multi-device.md` §10.1, "independent device keys"). The answer fixes what
   `Session::open` takes (M3.1c), what the archive contains (M3.5b) and whether M3.9 needs a new
   task before it. This was walk item P1-4; by agent decision stated to the owner it moved into
   the persona-identity plan's walk and is that plan's question 4 (IF.2). Walked there. Open.
   **PHASE-GATED (M3.1c, M3.5b, M3.9)**; M3.1a and M3.1b do not depend on it. (The tag was
   written BLOCKING "for M3.1c onward", which is this file's PHASE-GATED; agent decision 12.)
5. **Who owns the one card's format?** The 2026-09-08 decision is one card for calling and chat.
   The calling half is the connect contract's; the social app deliberately does not speak that
   contract (`ports/transport-iroh/src/pairing.rs:7-12`). M3.2a as written builds the envelope
   and the chat section in croft and leaves the calling section to the one-stream plan's R6.
   Whether the envelope itself belongs in connect's contract is undecided. The same question as
   the persona-identity plan's question 11 (IF.3); walked there. Open. **PHASE-GATED (M3.2a).**
6. **What makes an invitation stale?** The table refuses a package that is "replayed or
   expired", and the plan deferred expiry and replay policy to a plan that did not exist. The
   fifth row cannot be built or tested without a definition. The same question as the
   persona-identity plan's question 9 (IF.3); walked there. Open. **PHASE-GATED (M3.7a).**
7. **Which key signs an invitation?** The root, which keeps the root in daily use on a phone, or
   the client credential, whose descent a reader can check. The same question as the
   persona-identity plan's question 8 (IF.3); walked there. Open. **PHASE-GATED (M3.7a).**
8. **Are the 24 words in v0.2.0?** M3.5f is optional in the task's own text and is not in the
   release's gates. **ADVISORY.**
9. **Does v0.2.0 ship without a way to revoke one device?** Revoking a stolen phone's credential
   is out of scope here by parent decision 32. The 2026-09-08 rule says not to offer a capability
   that cannot be taken back, "or say plainly that it cannot". v0.2.0 would add devices to a
   persona with no revocation. Options: ship and say so on the screen and in the release note;
   or hold the ring (M3.9) out of the release until revocation is planned. The same question as
   the persona-identity plan's question 5 (IF.2); walked there. Open. **PHASE-GATED (M3.6).**
10. **Does v0.2.0 wait on the parked social-graph plan?** The social-app plan's A4 depended on
    the connections plan being walked and accepted, for the people view, and M3.3c, M3.5d and
    M3.6 here depend on A4, so the release waited on a plan that is PARKED. **ANSWERED
    2026-12-21 (walk item P1-2), the owner's words:** "I think 5 and that includes 4
    potentially?". Option 5 was a new people plan that owns the paired-person facts and rules,
    with the connections plan left PARKED as the calling-side rule; "includes 4" is read in the
    ledger as: the people plan is written so that an atproto follow can become a second kind of
    connection in the same graph later. So v0.2.0 does not wait on a parked plan. It waits on
    A4, whose people part waits on the people plan's PP.2b, which waits on M3.4a here. The
    people plan has its own open questions (its 3 and 4 gate PP.2) and they are walked there.
11. **M3.5 and M3.9 each need the other's result.** M3.5's Success says "the device-Group
    re-admits the restored client" on hardware. The first task that forms a device-Group on
    hardware is M3.9, and M3.9 is gated on M3.5 (a to d). M3.1b forms one at loopback only. So
    M3.5d as written can prove that persona and pairings survive a restore, and cannot prove
    re-admission. Options: M3.9's first rung (one phone plus `croft-peer` as one persona) moves
    ahead of M3.5d, which needs open question 4 answered first; or M3.5d's success is narrowed
    to persona and pairings and the re-admission half moves into M3.9. Not resolved here: the
    persona-identity plan's question 4 (IF.2) names this choice as a consequence of its answer,
    and it is decided with that answer. Open. **PHASE-GATED (M3.5d).**
12. **Which device of a ring is the primary one?** Not this plan's question, and no task here
    decides it; recorded because a reader looking for it in the plan that forms the ring
    (M3.9) found nothing. It lives in the persona-identity plan: its question 12 (what a ring
    is before signed credentials) and question 13 (whether the primary-device fact is written
    into the spec and who states it), both walked in IF.4. If the answer needs a signed
    statement from a client or the root, the build task arrives here through IF.7a.
    **ADVISORY** for this plan.
13. **What does a restore give back inside a group?** The Pass 2 BLOCKER (lens A). Facts: the
    Problem Statement says a lost phone loses everything. A restored client is a new leaf and
    can open nothing sealed before it rejoined (parent decision 32). To be in a group again, a
    member of that group must add the new leaf, which needs the new client's key package to
    reach that member and that member to commit the Add. No task in the family builds this: the
    archive holds the root, mappings and pairing records; a pairing record holds no address
    (M3.4a); peers are found only from a code a person carries (croft `CLAUDE.md`); and the
    parent says "ordinary commits have no carriage in the client at all" (parent, Problem
    Statement). The restore run as first written exported from a phone that kept running, so
    the lost-phone case was never run. Options: (a) v0.2.0 restores the persona and the people
    only; each group is entered again by a fresh invitation from a member; the screen and the
    release note say so; M3.5's Success and the Exit are narrowed to that. (b) Getting back
    into groups is part of v0.2.0; its design belongs to the persona-identity plan's IF.2,
    whose Goal names "a restored one" (its question 6 covers a lost root, and no question there
    asks this one yet); the build tasks arrive here through IF.7a before M3.5b, and the archive
    may have to carry how to reach each person, which changes M3.4a's record. The mechanism is
    not designed in this plan. Open. **PHASE-GATED (M3.4a, M3.5b, M3.5d, M3.6).** It is the
    review's BLOCKER and is tagged PHASE-GATED because this file keeps BLOCKING for "before any
    task starts" and M3.1 to M3.3 do not depend on the answer (the reasoning of agent decision
    12).
14. **Which key signs the card's chat section?** The root itself, or the client credential
    whose descent a reader checks. A root signature over a dial card needs the root each time a
    code is shown, because the card carries addresses; if the root stays on the first device
    (one option of the persona-identity plan's question 4), a second phone could not show a
    card at all. The persona-identity plan's IF.3 table has the row "the card's chat section"
    with its signer not yet filled, and its question 1 (is the root in daily use) bounds the
    answer. No numbered question there asks it by name. Walked there. Open. **PHASE-GATED
    (M3.2b).**
15. **What happens to a persona already on the phone when an archive is restored?** M3.1d makes
    a root at first launch, so every restore meets one. Options: replace it after asking when
    it has paired with nobody and joined nothing, and refuse in words otherwise; always ask; or
    first run offers "restore" before any root is made, which is the persona-identity plan's
    question 3 (what a person sees at first run). Never silent, whichever is chosen. Open.
    **PHASE-GATED (M3.5b, M3.5c).**
16. **What happens to the earlier build's groups and messages when a phone updates to v0.2.0?**
    A v0.1.x install starts as a new persona (agent decision 2). Its key file and its store sit
    in one directory (V7), and the new persona cannot author into the old groups. M3.1d deletes
    the old key file either way. For the store: clear it and say so in words; or leave the file
    unopened so it can still be exported for diagnosis. The data is on the owner's phones. The
    release-path plan's checklist item 9 measures whether an update keeps app data at all.
    Open. **PHASE-GATED (M3.1d).**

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
   other by lettered part. This plan's wiring parts (M3.1d, M3.2c, M3.3a, M3.3b, M3.4b, M3.4c,
   M3.5c, M3.7c) come first, A4 depends on those parts only, and this plan's phone runs (M3.3c, M3.5d,
   M3.9) and release (M3.6) depend on A4; because whole-task dependencies in both directions
   were a cycle.
10. Decided by agent (cross-plan ruling R6): the ownership rule for `android/social` stated
    under Tasks, because two plans claimed the same Kotlin files with no line between them.
11. Decided by agent (cross-plan ruling R4): no ADR in this plan is given a number or a numbered
    filename; each takes the next free number at write time, because ADR-0005 belongs to the
    accepted session-state plan. (This plan named none; confirmed.)
12. Decided by agent: open question 4's tag is PHASE-GATED (M3.1c, M3.5b, M3.9), not BLOCKING,
    because this file defines BLOCKING as "before any task starts", M3.1a and M3.1b do not
    depend on the answer, and the persona-identity plan tags the same question PHASE-GATED.
13. Decided by agent: M3.4b keeps the export and the contact read is built by the people plan's
    PP.2b, because the people plan's hand-off says one of the two plans builds that read and
    the walk's P1-2 answer made that plan the home of the graph.
14. Decided by agent: where the persona-identity plan's read-only IF.D2 cannot answer a part of
    D1 or D5, that part alone is run here before M3.1a, because D1's probe includes a scratch
    build that a read cannot replace and M3.1a's shape depends on its result.
15. Decided by agent (Pass 2): the signed path is added beside the bare one in M3.1a to M3.1c
    and the bare one is removed in M3.1f, because changing `credential_principal` or
    `Session::open` in place turns every suite that builds a persona red at once (V28) and no
    part could pass `make gate` alone.
16. Decided by agent (Pass 2): the wiring test for descent goes through `Session::accept_invite`,
    because that is the path the app runs to seat a member, and `stage_commit`, where the test
    was first placed, has no caller in the FFI (V24).
17. Decided by agent (Pass 2): the archive has a versioned section for identity mappings that
    holds no entries in v0.2.0, because no task in the family creates a mapping before the
    persona-identity plan's IF.5 and what a mapping is is that plan's question 14; the entry
    format arrives later as a new format version.
18. Decided by agent (Pass 2): a table's use in `local.rs` and its declaration and `ALL_TABLES`
    entry in `tables.rs` are one unit of a write-set, because the store's own test refuses a
    table that is declared and not listed.
19. Decided by agent (Pass 2): one pairing record per (root, client), the first read's time and
    method kept, and no surface reads reachability from a record, because the record is written
    before any contact and croft's rule forbids reporting an outcome that was not observed.
20. Decided by agent (Pass 2): a new crate's CI arms are part of the unit that registers the
    crate, because `ci.yml`'s own note says an arm arrives in the commit that adds the crate.
21. Decided by agent (Pass 2): an import is all or nothing as seen at the next open, with the
    step that makes the persona usable written last, because an import writes to more than one
    store and a kill between them must not leave half a persona.
22. Decided by agent (Pass 2): D1's remaining build runs once the parent is ACCEPTED, without
    waiting for the delivery engine, because it is a throwaway crate outside the repository and
    the persona-identity plan's IF.3 walk needs its answer before this plan's tasks start.
23. Decided by agent (Pass 2): M3.1d's claim is scoped to the root and the device key, and the
    MLS store's key pairs stay in the app-private redb file as today (V25), because wrapping
    openmls's storage is a different piece of work; it is filed in `TODO.md` at M3.10.
24. Decided by agent (Pass 2): the lost-phone rung of M3.5d stops the source phone's app before
    the import and keeps it stopped, and wipes no phone, because to every other client a
    stopped phone and a lost one look the same, and wiping a phone is the owner's call.
25. Decided by agent (Pass 2): the matrix row for the grants-named rule lands in M3.7d, because
    M3.2c's write-set is full and M3.7d already edits that file; M3.2c's journey test is the
    pin from the day it lands.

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

### Pass 1: Gap-analysis step, walk answers applied — 2026-12-21

Run by a fresh agent applying recorded owner decisions; no question was put to the owner.
Source: the worktree ledger `ROADMAP-DECISIONS.md`, sections "The Pass 1 walk: answers", "The
Pass 1 walk: the last four items", "Pass 2, carried items for other plans", and the two DRAFTED
notes (the people plan; the persona-identity plan). The people plan and the persona-identity
plan were read for every line that names this plan. Base: croft `origin/main` `a5a154f`,
worktree HEAD `9053ca0`; discovery `origin/main` `1c3be6b`, worktree HEAD `6ee6724`; open pull
requests croft 39 and discovery 89 carry this work.

**Found:**
- P1-1, answered "12": this plan already waited on the parent ACCEPTED and held no open
  question on it; the header called it "an owner question in the walk".
- P1-2, answered "I think 5 and that includes 4 potentially?": the people plan exists. This
  file called the graph's home "the social-graph plan" in Approach, M3.4a and open question
  10. The people plan's PP.2b and this plan's M3.4b both described the read that hands a
  contact's record to a screen; the people plan's hand-off says one plan builds it.
- P1-3, answered "8": the persona-identity plan exists as a DRAFT. Open question 1 was BLOCKING
  on a plan that is now written. That plan names this plan's open questions 2 to 7, 9 and 11
  as its questions 7, 10, 4, 11, 9, 8, 5 and (as a consequence of 4) 4, and gates M3.1a,
  M3.1c, M3.1d, M3.2a, M3.5a, M3.5b, M3.5d, M3.6, M3.7a, M3.7b and M3.9 on named walks. Its
  IF.D2 runs this plan's D1 and D5 once, read-only.
- P1-4 and P1-7 moved into that plan's walk (its questions 4 and 12). Open question 4 here is
  the old P1-4.
- P1-5, P1-6 and P1-8: nothing in this plan depends on dormancy or re-entry, on M4.4's
  cellular leg, or on which task adds a test-rig invariant. Checked by reading every Depends-on
  line: the delivery-engine ids this plan cites are M1.7, M1.8, M1.9, M1.13, M2.2 and M2.7,
  none of them moved work.
- P1-9: this plan reads no phone data dump. D6 times argon2 on the two phones and records
  timings only; a line says so.
- Carried items: four device tags sat inside code spans, where `.claude/bin/device_queue.py`
  skips them; M3.6 said "the dry-run tag first" without the form; this plan did not mention a
  primary device (the spec-proposals vetting counted 0 hits); "MR's results file" does not
  appear in this plan (grep, 0 hits), so that item has nothing to change here.
- Open question 4 was tagged BLOCKING "for M3.1c onward", which is this file's PHASE-GATED.

**Concurrency:**
- No change; the map stays sequential, for the same reason.

**Changed:**
- Header: Status; Waits-on carries P1-1's answer with the quote and names the persona-identity
  plan; a line fixes the three plan names used below. The family is twelve plans.
- Verified Assumptions: base refreshed (`a5a154f`; the two diffs list plan files only, so V1 to
  V23 stand); D1 and D5 marked as run once by persona-identity IF.D2.
- Phase 0: the run order, D1, D5 and the Done-when say IF.D2 runs D1 and D5 once and this plan
  cites the result; a part IF.D2 cannot answer by reading is run here (agent decision 14).
- M3.1's gate names the persona-identity plan's file and the walked sections; M3.1a, M3.1c and
  M3.1d name the walk each waits on. M3.2a, M3.5a, M3.5b, M3.5d, M3.7, M3.7a, M3.7b, M3.9 and
  M3.6 name the persona-identity question that each open question now is.
- M3.4, M3.4a and M3.4b name the people plan. M3.4b keeps the export and no longer adds the
  contact read, which is PP.2b's (agent decision 13).
- M3.6's Validation and Delivery shape's Manual steps carry the dry-run tag form
  `croft-social-dry-v<versionName>-rc.<N>`.
- The four device tags are written bare.
- The primary device: M3.9, the out-of-scope paragraph and new open question 12 say it lives in
  the persona-identity plan's questions 12 and 13.
- Open questions: 1 and 10 ANSWERED with date and quote; 2 to 7, 9 and 11 point at the
  persona-identity question and stay open; 4 retagged (agent decision 12); a block at the top
  records P1-1, P1-2 and P1-3. Agent decisions 12 to 14 added.
- Grounding, Reasoning, Documentation Impact, Delivery shape's calendar line and the two
  closing paragraphs no longer call the persona-identity plan unwritten.
- Next pass: base, open items and risk targets.

**Confirmed (the gap-analysis step re-run on the parts an answer changed):**
- Dependencies are still acyclic. Persona-identity IF.D2 → IF.1 → M3.1a → M3.1b; IF.2 → M3.1c
  → M3.1d and M3.1e; IF.3 → M3.2a and M3.7a. None of IF.1 to IF.6 depends on a task of this
  plan; IF.7a edits this file after a walk and is not a dependency of any walk. M3.4a → PP.2a
  → PP.2b → A4's people part → M3.3c, M3.5d, M3.6; PP.2 also waits on PP.1, which waits on the
  delivery engine's M2.1 and M2.7a, which this plan already waits on (the engine through M2).
  Nothing in the people plan or the persona-identity plan waits on M3.3c, M3.5d, M3.6 or M3.9.
- Write-sets: no write-set grew. M3.4b's shrank by the surface method; it is still "per D4".
  Every other part is unchanged and within three files.
- Nothing here depends on work the walk moved (P1-5, P1-6, P1-8).
- No task id was renamed or added; siblings' citations of M3.x still resolve.
- The social-app plan (as read at the time of this entry, while another agent was editing it)
  names the people plan's PP.2b for A4's people part, which agrees with this plan. It still
  lists M3.4b among the parts that write wiring into `android/social`; after agent decision 13
  M3.4b is the export only, and whether the export touches that module is D4's to find.
  Reported, not fixed here.

**Left open:** open questions 2 to 7, 9 and 11, walked in the persona-identity plan; open
question 8 (the 24 words), this plan's own, ADVISORY.

### Pass 2: Independent review — 2026-12-21

Reviewers: general-purpose, model fable passed explicitly, one per lens. Raw totals: A [1/8/6],
B [0/9/8], C [1/6/7]. Reports: worktree-local `grounding/pass2/identity-and-pairing-A.md`, `-B.md`,
`-C.md`. The vetting was done by a fresh agent under the main session's brief, which re-opened
every cited file before a claim entered the plan; the main session spot-checks the result before
committing. Base at vetting: croft `origin/main` `a5a154f`, worktree HEAD `5f4a25a`; discovery
`origin/main` `1c3be6b`, worktree HEAD `2e7dbea`.

**Found (merged):**
- BLOCKER, C1: M3.1b placed the descent check and its wiring test at `stage_commit`, which the
  app never calls, and the joining side reads no credential. Re-checked: `grep -rn stage_commit`
  over `core ports ffi bin` (tests and the trait only); `ffi/src/session.rs:823-871, 980-991`;
  `lib.rs:240-275, 398-416, 435-454`; openmls 0.8.1 `validation.rs:336` for whose credential
  `:452` reads. Holds in full. V24.
- BLOCKER, A1: the lost-phone case is never run and nothing builds the way back into a group.
  Re-checked: M3.5's text; M3.4a's record fields; parent Problem Statement ("ordinary commits
  have no carriage in the client at all"); the persona-identity plan's IF.2 and its questions 4
  to 7 (no question asks it). Holds. It is product scope, so it is open question 13.
- C2: "the client key" is three keys. Re-checked `session.rs:136-138`, `SocialSurface.kt:111,
  156`, `transport.rs:190-191`, `identity.rs:58, 88-103`, `lib.rs:560-563`. Holds. V3.
- C3: M3.1a, b and c could not each pass the gate. Re-checked by listing every user of the bare
  constructors (V28). Holds; lens C's counts match, and `rules_pins.rs` opens no session.
- C4: a new table is two files. Re-checked `tables.rs:214-215, 600-613`. Holds.
- C5: nothing in the app calls M3.4a. Re-checked `SocialSurface.kt:147-158`, `link.rs:269`.
  Holds.
- C6 with B9(b): the new crate needs CI arms, and `chat-core` has no purity lint. Re-checked
  `ci.yml:40-64, 77-119`; `ls core/*/clippy.toml`. Holds. V27.
- C7: worktree HEAD; `DeviceId` is 156 lines and 170 occurrences (re-counted over Rust, Kotlin,
  UDL and Swift); `WIRE-REGISTER.md:3` scopes itself to one crate; `Persona::over` is
  `identity.rs:54` and `persistent` is `lib.rs:560`. All four hold.
- A2: every restore meets an existing persona, and that path had a Risk and no test. Holds
  (M3.1d's own text). What the rule is: open question 15.
- A3: an interrupted or repeated import was unspecified. Holds (plan text).
- A4: the update from v0.1.x leaves `device.key` and the old store, and the emulator check ran
  on a fresh install. Re-checked `SocialActivity.kt:66-67, 190-195`. Holds. The store's fate is
  open question 16.
- A5: "no key material is in a plain file" was false. Re-checked `store.rs:505-520`. Holds. V25.
- A6 with B3: Android's own backup could carry a wrapped root. Re-checked both manifests. Holds
  as a fact; the fix is already a step of the release-path plan (its M0.5h), which this plan
  now cites.
- A7: a stale card still writes a pairing. Re-checked `SocialSurface.kt:147-149`. Holds.
- A8 with B8: secret handling had risks and no checks. Re-checked `SocialActivity.kt:157-160`
  (the state log includes draft text). Holds.
- A9: an export is never re-opened after it is written. Holds (plan text).
- B1: M3.2 fixed the card's signer, which the persona-identity plan leaves open. Re-checked its
  IF.3 wiring check (the row "the card's chat section") and question 1; `pairing.rs:62-64`.
  Holds.
- B2: M3.5b sealed "signed identity mappings" that nothing defines before it. Re-checked that
  plan's question 14, which gates other plans and not M3.5b. Holds.
- B4: D1's first question was answered in June. Re-checked by reading discovery
  `alpha/Proofs/lineage-groups/T1_LINEAGE_CREDENTIAL_FINDINGS.md` in full and listing
  `crates/lineage-mls/tests/`. Holds for "identity bytes can carry the proof under 0.8.1"; it
  does not give a length, a bound, croft's sites or 0.10. V26.
- B5: the build half of D1 had no time that serves the walk. Holds (plan text against the
  persona-identity plan's question 10).
- B6: the grants-named rule "belongs in the matrix" and had no row. Re-checked
  `plans/2026-09-08-plan-one-stream-calling-and-chat.md:169-174`. Holds.
- B7: the in-room scan had no test; the delivery-engine plan calls M3.7 "the QR invite".
  Re-checked that plan's M4.6. Holds.
- B9(a): the people plan's open question 3 offers a name asserted on the card. Re-checked;
  holds. B9(c): the calendar line omitted IF.2's later gates. Holds.

**Dropped:**
- Lens C's wording that `open` (the sealed-message path) is a site that "seats or accepts a
  leaf": it refuses every non-application message (`lib.rs:411-416`) and seats nothing, so it
  is not in M3.1b's list. The rest of that finding stands.
- Lens A's fix "M3.1d sets `allowBackup`": not applied here, because the release-path plan's
  M0.5h already sets it and one plan should. The finding itself stands and is cited.
- Lens A's "show the export date and the pairings made since" and "store a not-yet-reached
  state": not applied here; both are what a screen shows, which is the social-app plan's A4
  and the people plan's PP.2a. Listed for those plans.
- Lens C's statement that openmls 0.10 is absent from the local registry is not dropped; it was
  re-checked (`ls ~/.cargo/registry/src/*/openmls-*` lists 0.8.1 only) and is in D1.

**Changed:**
- Status; base facts (worktree HEAD); V2, V3, V7, V10, V11, V12, V17 corrected or widened; V24
  to V29 added.
- D1: its first question resolved by citing the June proof; the remainder narrowed to a build
  with four results, the Welcome path and the added leaf of an Add commit among them, and
  timed before the persona-identity plan's IF.3 walk. D5 widened (root bytes across the FFI;
  an unopenable root).
- M3.1: six parts. M3.1a adds the check as a new function with no caller; M3.1b checks at
  every site that seats or accepts a leaf, `join_from_welcome` first among them; M3.1c opens
  the session signed and carries the wiring test through `Session::accept_invite`; M3.1d moves
  the phone, deletes the old key file, refuses to mint over an unopenable root, and states its
  claim truthfully; M3.1f (new) removes the bare path. Rollback line moved to M3.1d.
- M3.2, M3.2b: the signer of the chat section is no longer fixed; open question 14. M3.2a
  reads the people plan's question on an asserted name, and widens the register's scope line.
- M3.4a: `tables.rs` in its unit; one record per (root, client); not called wired until M3.4c.
  M3.4c (new): the app writes the record.
- M3.5: a note that its Success is conditional. M3.5a: CI arms in the registration unit, the
  plaintext buffer zeroized, an empty versioned mappings section. M3.5b: pins for a stopped
  import, a repeated import and an import over an existing persona. M3.5c: verify after write;
  the passphrase is in no log and no saved state, asserted. M3.5d: two rungs, one of them the
  lost phone; re-admission no longer claimed. M3.5f: `FLAG_SECURE`, no clipboard, no log.
- M3.7b depends on new M3.7e (the purity lint for `chat-core`); M3.7c gains `tables.rs` and
  the in-room pin; M3.7d gains the grants-named row.
- M3.6: depends on M3.1f, M3.4c and open question 13; its phone check covers the in-room
  invitation and the updated phone's key file.
- Exit; Documentation Impact (`ci.yml`, the matrix, the register); Delivery shape's calendar
  line; the ownership list (M3.4c); open questions 13 to 16; agent decisions 15 to 25; Next
  pass.

**Confirmed:**
- V1, V4 to V6, V8, V9, V13 to V16, V18 to V23 as lens C read them; V8's lines and the 226-line
  pin file; D1's four openmls line cites.
- Every gate the persona-identity plan states for an M3 task appears in that task's Depends-on
  (lens B, its eleven questions); the people plan's PP.2a and PP.2b read M3.4a and exactly one
  plan builds the contact read; the social-app plan's A4 agrees on the part-level order; the
  release-path dry-run tag form and M0.5d; the test-rig and delivery-engine ids cited here.
- Wrong passphrase, truncation and unknown version each have a refusal and a pin; a swapped
  address in a card is refused; the export asserts public keys only; a `versionName`-only bump
  is enough for M3.6 (lens A).
- Dependencies are still acyclic after the changes: M3.7e has no dependency; M3.1f follows
  M3.1d and M3.1e; M3.4c follows M3.4a; nothing new waits on A4 except the runs and the
  release that already did.

**For other plans and tooling (not edited here):**
- The persona-identity plan: IF.D2 should read the June proof before D1; a question on what a
  restore gives back inside a group (open question 13 here) belongs in IF.2; the IF.3 table's
  "client credential" row should say which keys the signature binds (V3) and its "card's chat
  section" row is this plan's open question 14; its question 14 should name M3.5b; it says
  this plan has "eleven open questions" and it now has sixteen.
- The delivery-engine plan: M4.6 cites "M3.7 (the QR invite)"; the QR is M3.3 and M3.7 is the
  signed invitation.
- The social-app plan: its list of this plan's wiring parts gains M3.4c; A4 is asked whether an
  archive's age and a not-yet-reached person are shown.
- The people plan: PP.2a reads one record per (root, client) and must not read reachability
  from it; open question 13 may add a field to the record.
- The parent: its line that M3.2 "does not yet name" the register row is stale.
- Tooling: `ci.yml` has no clippy or fmt arm for `ports/keylayer-openmls` either (seen while
  re-checking V27; not this plan's to fix).

## Execution Log

Empty. Nothing is started.

## Next pass

Paste into a fresh session:

`/phase-plan pass3 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-identity-and-pairing.md`

- **Plan:** `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-identity-and-pairing.md`
- **Base:** croft `origin/main` `a5a154f` (re-check: `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft rev-parse origin/main`);
  discovery `origin/main` `1c3be6b`. Open pull requests croft 39 and discovery 89 carry the
  family, which is twelve plans.
- **Branch and worktree:** `claude/drystone-apply`,
  `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft` (plans only; the build gets
  its own worktree, § Delivery shape).
- **Pass file:** `skills/phase-plan/pass3.md`.
- **Standing commit OK:** none recorded for this plan. Push and open a PR without asking; ask
  before merging.
- **Locked decisions:** parent decisions 9, 27, 30, 31, 32, 33, 39 and 50; the 2026-09-08 one
  card; true-up items 10, 12, 13 and 42; the walk's answers P1-1 ("12": building waits on the
  parent ACCEPTED), P1-2 (the people plan is the home of the graph; the connections plan stays
  PARKED) and P1-3 ("8": the persona-identity plan is its own design-only plan and M3.1 is
  gated on its walked sections). The plan stays DRAFT until the parent is ACCEPTED.
- **Open items:** open questions 1 and 10 are ANSWERED. Questions 2 to 7, 9 and 11 are
  PHASE-GATED, open, and walked in the persona-identity plan (its questions 7, 10, 4, 11, 9, 8,
  5, and 4 again). Four are new from Pass 2 and are the owner's, all PHASE-GATED: 13 (what a
  restore gives back inside a group; the review's BLOCKER), 14 (which key signs the card's chat
  section; walked in the persona-identity plan), 15 (a persona already on the phone at
  restore), 16 (the earlier build's store on update). 8 and 12 are ADVISORY. Twenty-five agent
  decisions await override; 15 to 25 are Pass 2's. D2 to D7 are not run; D1 is half answered
  (V26) and its build is not run; D5 is run by persona-identity IF.D2.
- **Risk targets for the quality gates:**
  1. Wiring: M3.1a and M3.1b have no caller from the app until M3.1c, and M3.4a none until
     M3.4c. Is each named pin really through the entry point the app runs
     (`Session::accept_invite`; the surface's `pairWith`), and does anything stop M3.1c or M3.4c
     from being skipped?
  2. Size: M3.1f runs as steps of three files each, counted by grep before it starts. Is that
     honest, or is it the size rule avoided? M3.1c, M3.4a, M3.5a and M3.7c each count a
     two-file unit as one.
  3. The two-constructor interval (M3.1b to M3.1f): can a release or a phone reach the bare
     path during it? M3.6 depends on M3.1f; check nothing else ships in between.
  4. Tests that prove a negative: "no log line carries the passphrase", "no key bytes in an
     error string", "never mints silently". Does each have a fixture it must refuse and one it
     must pass?
  5. The parts whose fields are "per D4" (M3.1d, M3.1e, M3.2c, M3.3a, M3.3b, M3.4b, M3.4c,
     M3.5c, M3.5e): can Pass 3's gates be answered for them at all before D4, and if not, is
     that stated per gate and not papered over?
  6. Open question 13: every task that would change with its answer (M3.4a, M3.5b, M3.5d,
     M3.6, the Exit) cites it. Check none claims re-admission ahead of the answer.
  7. M3.7e's proof is a refused pull request. Is a gate watched failing through CI planned for
     the `key-custody` arms too (M3.5a)?
  8. Secret material: every part that holds the root, the passphrase, the derived key, the
     archive plaintext or the 24 words names the type that holds it and a test (M3.1a, M3.1d,
     M3.5a, M3.5b, M3.5c, M3.5f). Check the Kotlin side, which `Zeroize` does not reach.
- **Deliverable and done-when:** a `### Pass 3` entry in the Review Log in the skill's format,
  each quality gate answered per task or its gap written as an open question or a discovery
  item, and the Status line moved on.
