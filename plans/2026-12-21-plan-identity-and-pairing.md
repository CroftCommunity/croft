# Identity and pairing — a persona root, signed clients, the one card, the archive, invitations

date: 2026-12-21
**Status: DRAFT.** Pass 1 and its gap-analysis step done 2026-12-21, and the owner's Pass 1 walk answers applied the same day; Pass 2 done 2026-12-21; Pass 3 done 2026-12-21 (ready to start at Phase 0 and M3.7e once the parent is ACCEPTED; eleven parts are named not ready in its Review Log entry); cross-plan reconcile 2026-12-22; next is execution, which waits on the parent ACCEPTED. Nothing below is started. This is one plan of a family (twelve plans as of 2026-12-21: the parent, nine children, the people plan and the persona-identity plan); it was split out of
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
published record (did:webvh) that connect's E161 depends on. Since the spec alignment pass of
2026-12-22 two of these are answered by the spec and are no longer open as design questions:
an invitation is single-use and never lapses by a clock (P2:1802, P2:1813, P2:1827; M3.7 and
open question 6), and each client signs what it says while the root signs only client
credentials (P2:192, P2:194, TU:94; open questions 7 and 14).

## Verified Assumptions

Checked 2026-12-21 against the croft worktree at `739c50a` (croft `origin/main` was `97c41eb`)
and discovery `origin/main` `1c3be6b`. Base refreshed the same day: croft `origin/main` is now
`a5a154f` and the worktree HEAD `5f4a25a` (re-read in Pass 2; the `9053ca0` first written here
is an ancestor); `git diff --stat 97c41eb a5a154f` and `git diff --stat a5a154f HEAD` list plan
files under `plans/` only, so no file cited in V1 to V29 moved. V24 to V29 were added in Pass 2,
each opened by the vetting agent. discovery `origin/main` is still `1c3be6b`. Pass 3 re-read the
base the same day: croft `origin/main` `a5a154f`, worktree HEAD `1c34eac`;
`git diff --stat a5a154f 1c34eac` lists nine files, all under `plans/`, so no cited code moved.
V28 was corrected and V30 to V32 added in Pass 3. This work is carried by two open pull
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
| V28 | Who builds a bare persona or opens a bare session today: `OpenMlsKeyLayer::new` / `persistent` / `Persona::new` in `ffi/src/session.rs`, `ports/keylayer-openmls/src/lib.rs`, `tests/loopback_e2e.rs`, `tests/restart_pins.rs`; `Session::open` in `ffi/src/lib.rs:465`, `ffi/tests/session_pins.rs` (15 calls), `tracing_pins.rs` (5), `record_pins.rs` (4), `sealed_timeline_pins.rs` (3), `ffi/examples/measure_artifacts.rs` (2); Kotlin `ChatSession.open` / `SocialSurface.open` in `SocialSurface.kt`, `SocialActivity.kt`, `SocialJourneyTest.kt`, `GossipWiringTest.kt`, `PairingJourneyTest.kt`. `ffi/tests/rules_pins.rs` opens no session. Corrected in Pass 3: the Kotlin grep was run over `android/social/src` only and missed `ffi/kotlin/src/test/kotlin/WiringTest.kt` (7 uses of `ChatSession`; it is the JVM wiring test `make bindings` runs); `tests/restart_pins.rs` holds 18 of the key-layer constructor calls and `loopback_e2e.rs` 4. The full list by file is V31 | `grep -rlE 'OpenMlsKeyLayer::(new\|persistent)\|Persona::new'` and `grep -rn 'Session::open'` over `core ports ffi bin`; `grep -rln 'ChatSession.open\|SocialSurface.open' android/social/src` |
| V30 | The Rust matrix walker resolves a `RUST:<path>::<fn>` pin by joining the path to `core/call-core` and looking for the text `fn <name>(` in that file; the document's grammar says "path relative to `core/call-core`". It checks that a named test exists, not that it passes. It asserts the set of pins is not empty, and pins the count of Kotlin-only rows (13), which may only shrink. Nothing in it is specific to calling rows except the base directory, so a pin in `ports/keylayer-openmls` or `ffi/tests` resolves today only if written with `../../` in the path, which the grammar does not describe. There is no social or chat row in the matrix today | `core/call-core/tests/enforcement_matrix.rs` (100 lines, read in full in Pass 3; `:18` the count, `:36-55` the pin parser, `:70-83` the existence check); `docs/ENFORCEMENT-SCENARIOS.md:14-24`; `grep -n 'social\|chat' docs/ENFORCEMENT-SCENARIOS.md` → 0 rows |
| V31 | Every user of the bare path, by file, on 2026-12-21 at `1c34eac`. Key layer: `ports/keylayer-openmls/tests/loopback_e2e.rs` (4 calls), `tests/restart_pins.rs` (18); `src/lib.rs` (the two constructors, 4 uses of `credential_principal`), `src/identity.rs` (its definition); `ffi/src/session.rs` (one `persistent` call inside `Session::open`). `tests/persistence_pins.rs` uses the storage type only and `tests/fold_harness/mod.rs` names neither `Persona` nor `OpenMlsKeyLayer` (0 hits), so neither builds a persona. The core's `keylayer_seam.rs`, `invite_seam.rs` and `admission_pins.rs` use the port trait, not this adapter. FFI: `ffi/tests/session_pins.rs` (15), `tracing_pins.rs` (5), `record_pins.rs` (3), `sealed_timeline_pins.rs` (3), `ffi/examples/measure_artifacts.rs` (2), `ffi/src/lib.rs:464-465` (the export). Kotlin: `ffi/kotlin/src/test/kotlin/WiringTest.kt` (7), `android/social` tests `SocialJourneyTest.kt` (6), `PairingJourneyTest.kt` (6), `GossipWiringTest.kt` (1), and main `SocialSurface.kt:58-59` and `SocialActivity.kt` (1). The calling side's `CallSession::open` (14 lines in `ffi/src/call.rs`, `ffi/tests/call_pins.rs`, `bin/croft-arc/src/arc.rs`, `ports/call-session/tests/session_steps.rs`) is a different type and is not part of the bare path, but it matches the pattern `Session::open\(` | `grep -rnE '(^\|[^A-Za-z_])Session::open\(' core ports ffi bin` → 29 lines in 6 files; `grep -rnE 'credential_principal' core ports ffi bin` → 5 lines in 2 files; `grep -rnE 'Session::open\(' core ports ffi bin` → 43 lines (the 14 extra are `CallSession::open`); `grep -rnE 'OpenMlsKeyLayer::(new\|persistent)\(\|Persona::(new\|over)\(' core ports ffi bin`; `grep -rnE 'ChatSession\(\|ChatSession\.open\|SocialSurface\.open\|SocialSurface\(' --include='*.kt' android ffi` → 22 lines in 6 files. Run in Pass 3 |
| V32 | The workspace decision index has no prior art for a QR drawer, a scanner, argon2 or BIP39 | `grep -niE 'qr\|zxing\|barcode\|scanner\|argon\|bip39\|mlkit' /Users/cpettet/git/chasemp/CroftC/.claude/DECISIONS.md` → 0 hits on those terms (one unrelated row matched "scanner" as osv-scanner). The pairing code is uppercase base32, chosen so the blob fits QR alphanumeric mode (`ports/transport-iroh/src/pairing.rs:16-19`) |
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
  says that rule "belongs in the matrix", V20); form depends on D7. Since the delivery-engine
  plan's D10 was answered, the home of social rows is that plan's
  `docs/ENFORCEMENT-SCENARIOS-social.md` (created by its M1.9c-ii); D7 says what that changes
  for these rows.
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
- A new ADR under `docs/adr/` for the custody seam, numbered at write time (agent decision
  11): M3.5a, as the first commit of its pull request.
- `.gitleaks-extra.toml` (croft root; does not exist today) — a dated path entry for the
  fixture archive, only if `security / secrets` flags it: M3.5e.
- `core/chat-core/clippy.toml` (new): M3.7e. Configuration, listed because `ci.yml`'s comments
  describe where the purity lints live and M3.7e extends that comment.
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
  design note, not yet written (its IF.4 creates it, being the first section walked; IF.1
  adds section 1). Nothing here edits it; M3.1's gate reads
  its section states.
- New files this plan adds have no references yet: grepped `PairingRecord` (2 hits, this plan
  and the parent), `allow unsigned invitations` (4 hits, this plan, the parent, the review),
  `KeyCustody` (4 croft hits, listed in V16), `croft-social-v0.2.0` (2 hits, this plan).

## Delivery shape

- **Pull requests.** One per lettered task, each on its own branch from a worktree
  (`worktrees/identity-and-pairing/croft`, branch `claude/identity-and-pairing`), merged with a
  merge commit and a `land:` subject; push and open without asking, merge once checks are green (parent decision 65, owner 2026-12-22). The plan
  is too large for the default single PR: it spans four crates, the Android module and two
  device runs, and each lettered task leaves the system working.
- **Merge order.** As listed under Tasks; the dependency lines are the order.
- **Gates.** croft's declared gate is `make gate`, run under the pinned toolchain
  (`PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"`, resolved through
  `rustup which`, never bare `cargo`). CI runs `core-purity`, `ports-and-ffi`, `shell-apple`,
  `gate`, `security / deps`, `security / secrets`. Since the owner's decision of 2026-12-22
  (the release-path plan's Q3 and V34) `gate`, `core-purity` and `ports-and-ffi` are required
  checks on croft `main`: a red run blocks the merge (the repository's admin can override).
  `shell-apple` and the two security scans stay advisory. A new dependency (D3, D6) passes
  `.claude/SUPPLY-CHAIN.md` before it is added and `security / deps` after.
- **Device runs.** M3.3c, M3.5d and M3.9 need a `testbed--<resource>` claim and a seat in the
  device queue (`bash .claude/bin/device-queue.sh --have samsung`). Locations only, never values.
- **Calendar and external dependencies.** The parent ACCEPTED (P1-1, answered: building
  waits); the delivery-engine plan through M2; the test rig (MH); the persona-identity plan's
  walks (IF.1 before M3.1a, M3.1d and M3.5a; IF.2 before M3.1c, M3.4a (through open question 13, that plan's question 22), M3.5b,
  M3.5d, M3.9 and M3.6;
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
  The shipped "M3 identity proof" is the atproto DID via OAuth for calling, not a persona root: it proves control of an address, and the identity is the root key (the owner, 2026-12-22; TU:94).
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

**How every part is run (added in Pass 3; each part's own fields say what is particular to it).**

1. *Test first.* A part starts by writing its named tests and watching each fail for the
   reason it names, before any production line. The test names in a part's Changes and Wiring
   test are the list; a behaviour with no named test is not built. A test's expected value is
   written by hand from this plan, the spec or a published vector, never copied from the
   output of the code under test.
2. *A test that proves an absence has a control.* "No log line carries the passphrase", "no
   error string carries key bytes", "no plain file holds the root", "the export holds no key
   material": each such assertion is a search, and a search that cannot find anything is green
   for nothing. Each one runs twice in the same test: once over the real output, where it must
   find nothing, and once over a control that must be found (a value the code is allowed to
   print, such as the public key or a marker line, or a deliberately leaky stand-in the test
   builds). The search looks for the raw bytes, their lower-case and upper-case hex, their
   base32 and base64, and Rust's `Debug` form of a byte slice.
3. *Secret material.* A secret is the root's private half, a client or device private key, the
   passphrase, the key derived from it, the archive's plaintext, and the 24 words. On the Rust
   side each lives in a newtype that derives `Zeroize` and `ZeroizeOnDrop`, has no `Debug`,
   `Display` or `Serialize` that prints it, and is never passed to `tracing`. Each part that
   introduces one names three tests: it is never logged (rule 2, over a `tracing` capture of
   the kind `ffi/tests/tracing_pins.rs:16-38` already builds); it is never left on disk in the
   clear (rule 2, over every file under the test's temporary directory); and it is wiped (a
   compile-time bound that the type is `ZeroizeOnDrop`, and a test that calling `zeroize`
   leaves the buffer all zeros). `Zeroize` does not reach Kotlin or the copies uniffi makes;
   what can be claimed there is D8's to find, and until D8 is run no part claims that a secret
   that crossed the FFI was wiped on the far side.
4. *Logging.* A refusal is a `tracing::warn!` with `target: "croft.ffi"` (or the crate's own
   target below the FFI) and a `reason` field, the pattern at `ffi/src/session.rs:131, 319`;
   a success is `debug!`. A log line may carry a public key, a principal, a device id, a
   count, a version or an epoch; it never carries a secret. On the Kotlin side a refusal is
   `Log.w(TAG, "refused: …")`, the pattern at `SocialActivity.kt:161`. Each part that adds a
   refusal names its line in its fields.
5. *Checkpoints.* Each lettered part is one pull request and one entry in the Execution Log:
   the commit, the `make gate` result, and for a logic-heavy part the `cargo mutants` survivors
   with each one triaged as equivalent or a real gap. The green state is committed before any
   mutation run. A part marked "not wired until" another part keeps its checkbox open until
   that other part's wiring test is green; the checkbox, not the merge, is what a later part's
   Depends-on reads.
6. *Fields that say "per D4".* Such a part does not start until D4 has replaced those fields in
   this file with a named file, function, test and command, and the quality gates (test-first
   order, tests that can fail, documentation) have been re-read against the replaced part and
   logged in the Review Log. Until then the part is not ready, and the Pass 3 entry says so by
   name.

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
    whether the scanner needs Google Play services on the phone. `.claude/DECISIONS.md` was
    checked for prior art in Pass 3 and has none (V32).
  - **Success criteria:** one named library for each job with its licence and its reason, or an
    open question for the owner if every usable scanner needs a Google service on the phone;
    and whether one library does both jobs, which fixes M3.3b's write-set.
  - **Disposition:** throwaway.
- [ ] **D4: What did M1, M2 and MH actually build?**
  - **Probe:** read the merged code for: the scenario library's entry point and its command at
    T1 and T2 (the test-rig plan's MH.6a for the library and its gate, MH.5 for the two-tier comparison); `bin/croft-peer` and its command line (the test-rig plan's M2.2a); the reconciliation
    entry point (the delivery-engine plan's M1.13c); the diagnostics export and its format (M1.7a); the format-versioning
    test (M1.8); where the local take-back stores a removed peer (M2.7a); and the Android file
    layout after the social-app plan's A1–A3. Added in Pass 3: how many scenarios the library
    holds and how long one tier takes, which decides whether M3.1e runs as one part or one per
    tier; which Kotlin tests call the surface's opener and its pairing methods after the
    rebuild (today's are V31); whether the diagnostics export is written from Rust or from the
    Android module (which decides whether M3.4b touches `android/social` at all); and what the
    rebuilt module uses for a text field, and whether that component can hand over what was
    typed without making a `String` (for M3.5c's passphrase).
  - **Success criteria:** every task field below that says "per D4" is replaced by a named file,
    function, test and command, and each of the four added questions has an answer. The
    parts that wait on it, with what each needs: M3.1d (the loader, the surface, the journey
    test), M3.1e (the library's persona builder and its two commands), M3.2c and M3.4c (the
    surface, the screen state, the journey test), M3.3a and M3.3b (the composable and the two
    tests), M3.4b (the export's writer, its test and command), M3.5c (the surface, the screen
    state, the journey test, the text field), M3.5e (the versioning test's file and command),
    M3.9 (`croft-peer`'s command line), M3.1f step 4 (the Kotlin test files). Each of these
    is a question the merged code answers by reading, so the deferral is specific; none of
    them can be answered today because the code is not written.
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
    another crate, and how the delivery engine's M2.7b row (the first chat refusal) was added.
    The delivery-engine plan's D10 asks where social refusals are pinned and the parent's M0.7
    names a social section of the matrix; read both findings first and do not decide it a
    third time.
  - **Success criteria:** the exact row format and walker for an invitation refusal, or the
    finding that a second walker is needed, with its crate.
  - **Disposition:** throwaway.
  - **Read half done in Pass 3 (V30):** the walker and the document were read in full. Today's
    walker accepts a pin in another crate only through a `../../` path the grammar does not
    describe, checks that a pin's test exists and not that it passes, and the matrix has no
    chat row. What is left is not a probe: it is the delivery-engine plan's D10 answer (widen
    the matrix with a third pin kind, or a social matrix file), which this plan reads and does
    not decide. M3.1b is the first part of this plan that needs it.
  - **D10's answer, read 2026-12-22 (cross-plan reconcile):** that plan answered D10 in its
    Pass 3, as an agent decision open to the owner's override: the social side gets a matrix
    of its own, `docs/ENFORCEMENT-SCENARIOS-social.md`, with one walker,
    `ffi/tests/enforcement_matrix.rs`, which reads `RUST:<path>::<fn>` pins relative to
    `ffi/`; its M1.9c-ii creates both and its M2.7b adds the take-back row. So where M3.1b,
    M3.7d and Documentation Impact name `docs/ENFORCEMENT-SCENARIOS.md` and the `call-core`
    walker for a chat refusal, the file and the walker meant are those two, and the command
    is that walker's (`cargo test -p croft-ffi --test enforcement_matrix`), unless the owner
    overrides D10. One thing that answer does not settle for this plan, and which this probe
    settles before M3.1b starts by reading the walker as merged: M3.1b's pin is in
    `ports/keylayer-openmls/tests/loopback_e2e.rs`, outside `ffi/`, so the descent row is
    pinned either to M3.1c's `ffi/tests/session_pins.rs` test (the row then lands with
    M3.1c) or by a path that leaves `ffi/`, if the walker as built allows one. Not chosen
    here; the write-sets of M3.1b and M3.7d are restated when it is.
- [ ] **D8: What copies of a secret does uniffi make, and can any be wiped?** (Added in
  Pass 3.) Run before M3.1c.
  - **Probe:** read the uniffi version in `Cargo.lock`, in the local registry: how a `Vec<u8>`
    argument, a `Vec<u8>` return and a `String` return cross (which buffers are allocated on
    each side, and whether any is zeroed when freed); read the generated Kotlin for
    `ChatSession.open` to see what it does with the `ByteArray` it is handed.
  - **Success criteria:** for each direction, the list of copies and which of them croft code
    can overwrite; a sentence for each of M3.1c, M3.1d, M3.5b, M3.5c and M3.5f saying what
    that part may claim about a secret after the call returns. If a copy cannot be wiped, the
    part's Done-when says so in words and claims no more.
  - **Disposition:** throwaway.
- [ ] **D9: How does a test stop an import partway without a test-only branch in production
  code?** (Added in Pass 3.) Run before M3.5b.
  - **Probe:** read `ports/keylayer-openmls/tests/persistence_pins.rs` (it runs a child
    process, `:251`, and reopens the store, `:277`) and the delivery engine's crash tests as
    merged; say whether a kill can be placed between the import's writes from outside, or
    whether the reachable test is the weaker one: a store that holds the restored root and
    lacks the last-written marker opens as "not restored".
  - **Success criteria:** the named technique for M3.5b's interrupted-import pin, or the
    weaker property stated as the pin, with the reason.
  - **Disposition:** keep-as-fixture if it produces a harness; otherwise throwaway.
- [ ] **D10: Is `chat-core` clean under the purity lint today?** (Added in Pass 3.) Run before
  M3.7e.
  - **Probe:** in a scratch copy, add the disallowed-methods list of
    `core/call-core/clippy.toml` to `core/chat-core` and run
    `cargo clippy -p chat-core --all-targets -- -D warnings --force-warn missing_docs` under
    the pinned toolchain; count the findings by lint.
  - **Success criteria:** zero findings, or the list, with each one marked "purity" or "other"
    and M3.7e's write-set restated to include the files that must change (splitting M3.7e if
    that is more than three).
  - **Disposition:** throwaway.

**Done when (Phase 0):** D8 before M3.1c, D9 before M3.5b and D10 before M3.7e have written
their findings into Verified Assumptions; D7's remainder is the delivery-engine plan's D10,
cited before M3.1b. D2, D3, D6 and D7 have written their findings into Verified
Assumptions before M3.1a starts; D1's build has written its four results there before the
persona-identity plan's IF.3 walk; D5 is recorded there as "persona-identity IF.D2" with
that plan's evidence, plus any part run here; D4 before the first task that cites it.

#### M3.1 — Persona root and signed client credential

- [ ] **M3.1 Persona root and signed client credential.** *Probe:* RED-first in `keylayer-openmls`:
  root Ed25519 keypair in a `Zeroize` newtype; a client credential = client key + root signature
  over it; the credential-validation hook verifies descent; `PrincipalId` = root public key,
  `DeviceId` = client key (this is this version's realization: the spec's identifier for a
  persona is its lineage, "the durable cryptographic identity a persona presents across
  device changes and key rotations", P2:2006, with its own derived identifier, P2:145; how
  `PrincipalId` maps to that identifier is filed with the persona-identity plan and not
  settled here). The root key is the identity; a DID is an address (the owner, 2026-12-22:
  "root key is the identity, DID is an address"). True-up decision 13 stands, "DID =
  locator, root = standing" (TU:94); the older sentence at P2:510 that calls the DID the
  identity is being corrected through the messaging-spec-proposals plan. So nothing in this
  plan keys a person, a pairing record, a credential or a vote by a DID, and an atproto DID
  reaches a persona only through a mapping the persona signs (the persona-identity plan's
  IF.5). This carries out true-up items 10, 12, 13 and 42, which belong to the
  plan "identity flows from the persona". *Success:* a device-Group forms under
  lineage-restricted admission and rejects a non-descendant, on croft's stack; the FULL scenario
  library re-runs on signed credentials at T1 and T2 (plan decision 31); `Verified` at loopback
  grade (rung A). *Gates:* the persona-identity plan
  (discovery `alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md`) exists as a
  DRAFT, met 2026-12-21, and the sections of its design note that M3.1 reads are WALKED: IF.1
  (the root) before M3.1a and M3.1d, IF.2 (devices) before M3.1c; the `DeviceId` rename as that
  plan's question 7 settles it.

  What the device-Group is (spec alignment, 2026-12-22). It is "an ordinary first-order
  Group" that "adds no leaf-to-leaf hierarchy" (P2:764), with admission restricted to one
  root "by default" (P2:768). Other phones know two clients are one persona by following
  each client's credential back to its root (P2:186), and lineage is "not a maintained
  registry" (P2:2006), so no task here records a ring as a fact of its own. That every
  member is you is "a dial, not a fixed truth" (P1:435), which is why the same-root rule is
  an explicit argument (agent decision 28). Any ring formed before this task lands is the
  interim non-conformance the true-up records (TU:93), and is labelled so.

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
  current as each walk ends. That plan gates a consumer on an answer, not on a section (its
  Delivery shape, "What a consumer waits on"): a gate in this file that names a walk with a
  question is met when that question reads ANSWERED in the design note on discovery's main,
  and a gate that names a whole walk is met when every question of that section is ANSWERED
  or DEFERRED by the owner (its question 10 alone may read NOT ASKED, on D1's result). No
  answer id exists yet, because the note is not written, so none is cited here; IF.7a writes
  each id (`IF-<section>.<n>`) into the gate it meets. True-up item 10 files the rename as croft work and no plan or TODO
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
  - [ ] `ports/keylayer-openmls/tests/descent_pins.rs` (new), written first and watched
    failing: a credential signed by root R reads as principal R (the case that must pass);
    refused, each naming descent: one bit flipped in the signature; one bit flipped in the
    client key; one bit flipped in the root public key; a credential validly signed by a
    second root but naming the first; the signature of another client of the same root; a
    credential one byte short and one byte long of the length D1 fixed; an empty identity; and
    32 bare bytes, which the new function refuses as "not a signed credential" (the bare
    reader still accepts them until M3.1f). The expected results are written by hand; the
    signatures in the fixtures are made by the test with `ed25519-dalek`, not by the function
    under test. Secret pins (rule 3 above): `the_root_is_never_printed` (the `Debug` of every
    public type that holds the root, and every error string this file can produce, searched
    for the root's private bytes, with the root's public key as the control that must be
    found); `the_root_is_wiped` (the `ZeroizeOnDrop` bound and the all-zeros check). This
    part writes nothing to disk, so it has no on-disk pin; M3.1d and M3.5a have theirs.
  **Logging:** none added; this part has no caller. The refusal's reason is carried in the
  error type and is logged by M3.1b and M3.1c, which call it.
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
  **Test first, with the edges named:** the three cases above are written and watched failing
  before `lib.rs` changes. For the Welcome: a tree of three members with the non-descendant
  first, in the middle and last (three cases, so a check that reads only the sender or only
  the first leaf fails one of them), and a tree where every member descends, which must be
  joined (the case that must pass). For a group of several personas the rule is "each
  credential's signature holds for the root that credential names"; for a device-Group it is
  also "that root is mine". The second rule is passed to the key layer as an explicit
  argument when the group is made or joined and is never inferred from the group's contents
  (agent decision 28); what marks a stored group as a device-Group is the persona-identity
  plan's question 12 (IF.4) and is not settled here. Device-Group edges: two clients of one
  root join; a client of a second root with a valid credential under that second root is
  refused with a reason that names lineage, not descent; a forged credential is refused
  naming descent. For the host: a key package with a forged credential, and one with a valid
  credential, which is accepted. For `stage_commit`: the sender forged; one forged Add among
  two valid ones.
  **Logging:** each refusal is a `warn!` naming the site (`welcome`, `key_package`, `commit`,
  `departure`), the reason (descent or lineage) and the refused leaf's index and public
  principal; a join is a `debug!` with the member count checked. The time the Welcome check
  takes on the three-member tree and on the largest tree the loopback suite builds is printed
  by the test and copied into the Execution Log (the cost named under Risks).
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
  **Depends on:** M3.1a; D7's read half (V30) and the delivery-engine plan's D10 answer, which
  fixes the row's form and which walker reads it; D1's build for the confirmed list of sites.
  If D10 has not been answered when this part is otherwise ready, the row waits and the part
  is not called done: the refusal is not left out of the matrix and no third decision is
  made here.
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
     `Modeled (rung A, loopback; real openmls, in-process transport stands in for the network)`.
  2. *Verification:* `cargo test -p keylayer-openmls --test loopback_e2e` and
     `cargo test -p call-core --test enforcement_matrix` (or the walker D10 names). The matrix
     row is enforcement: it is watched refusing once, through the gate that runs it (the row
     written with its pin's test renamed makes the walker fail under `make gate`), then
     passing. The walker proves the pin exists, not that it passes (V30); the pin itself is
     run by the first command.
  **Validation:** moderate. Tests plus the full `make gate`; `cargo mutants` on the descent
  and lineage checks in `lib.rs` after green (a check at four sites is where one site is most
  easily left unguarded), survivors triaged in the Execution Log.

- [ ] **M3.1c The session opens signed; principal and device stop being the same bytes.**
  **Goal:** a session opened the new way has `PrincipalId` equal to the root public key and
  `DeviceId` equal to the client key, end to end through the FFI, and refuses a Welcome from
  a host that does not descend from its root. `PrincipalId` as the root public key is this
  version's realization of the spec's lineage identity (P2:2006, P2:145); the doc comment on
  the signed opener says so, and the mapping is filed with the persona-identity plan (see
  M3.1). The same doc comment says the root key is the identity and that a DID, where one
  is mapped, is an address (TU:94); the session's signed opener takes no DID.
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
    authored by one is accepted by the other as the same persona. Written first and watched
    failing. Further cases in the same file: a session opened signed accepts a Welcome from a
    host that does descend (the case that must pass); the principal reported is the root's
    public key and is not equal to the device id; a client key offered with a credential
    signed by a different root is refused at open, in words; a key of the wrong length is
    refused as today (`session.rs:131`). Secret pin (rule 3): over a `tracing` capture of a
    signed open and a refused open, no line carries the client's private key or, if open
    question 4 has the root passed in, the root's; the control is the device id, which the
    "session opened" line does carry (`session.rs:199`).
  - [ ] `CLAUDE.md` (croft): the identity sentence.
  **Logging:** the refused Welcome is a `warn!` with the reason from M3.1b; the refused open
  is a `warn!` naming which check failed; the signed open is the existing `debug!` with the
  principal added beside the device.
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
  second device joins, and who carries the `DeviceId` rename; open questions 4 and 2 here); D8
  (what may be claimed about key bytes that crossed uniffi).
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
  - [ ] The surface gains a second opener that calls the signed open of M3.1c, beside the one
    at `SocialSurface.kt:58-59`, which stays: three existing test files call it thirteen times
    (V31), and changing it in place would put them in this part's write-set. The activity
    uses the new opener; the old one is removed in M3.1f (step 4).
  - [ ] A JVM journey test, written first and watched failing: first launch creates a root;
    second launch reuses it and the principal shown is stable; a launch over a v0.1.x files
    directory leaves no `device.key`; a root that will not unwrap produces the words and no
    new persona (through a wrapper the test makes fail, since a JVM test has no Android
    Keystore). The cases that prove an absence each carry their control (rule 2): "never
    mints silently" is run with a wrapper that fails (no second root is created, the words
    are shown, the wrapped blob on disk is byte-for-byte what it was) and with a wrapper that
    works (the same root is returned), and also with no blob at all on a first launch (a root
    is created; this is the one case where making one is right). "No plain file holds a
    key" searches every file under the test's files directory for the root's and the device
    key's bytes: the test's wrapper must transform what it stores, the search must find
    nothing, and the same search over a v0.1.x directory must find `device.key`'s bytes (the
    control). "No log line carries key bytes" is over the test's log capture, with the
    principal as the control. Wipe: the `ByteArray` handed to the wrapper and to the FFI is
    all zeros after the loader returns, read through the reference the test's wrapper kept;
    what that proves about copies uniffi made is D8's finding and is stated with it.
  **Logging:** `Log.w` for an unopenable root (the reason class only: missing key, wrong key,
  corrupt blob, as far as D5 says the platform tells them apart); `Log.d` for "root created"
  and "root loaded" with the principal. The state line at `SocialActivity.kt:157-160` gains
  no field that holds key material.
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
  **Risks:** the library's size is not known until it exists; D4 records its scenario count and
  one tier's run time, and this part is one part if both tiers change the same three files or
  fewer, and one part per tier otherwise. A scenario that cannot run signed is a finding with
  its reason, not a skip.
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
  were listed by file in Pass 3 (V31): the grep this part first left to its start was run
  then. They are more than three files, so the part runs as six numbered steps, each its own
  commit and each green under `make gate` because both paths exist until step 5:
  1. `ports/keylayer-openmls/tests/loopback_e2e.rs`, `tests/restart_pins.rs` (22 calls): the
     bare cases move to signed personas.
  2. `ffi/tests/session_pins.rs`, `ffi/tests/tracing_pins.rs`, `ffi/tests/record_pins.rs`
     (23 calls).
  3. `ffi/tests/sealed_timeline_pins.rs`, `ffi/examples/measure_artifacts.rs`,
     `ffi/kotlin/src/test/kotlin/WiringTest.kt` (the JVM wiring test `make bindings` runs).
  4. The three Kotlin test files of `android/social` that call the surface's bare opener
     (today `SocialJourneyTest.kt`, `PairingJourneyTest.kt`, `GossipWiringTest.kt`; the names
     after the rebuild are D4's), then the bare opener itself if it fits; otherwise the opener
     goes with step 5.
  5. `ffi/src/session.rs` with `ffi/src/lib.rs` (one unit): `Session::open` and its export are
     deleted, with the surface's bare opener if step 4 left it. The compiler and
     `make bindings` are the check.
  6. `ports/keylayer-openmls/src/lib.rs`, `src/identity.rs`, `tests/descent_pins.rs`: the pin
     below is written and watched failing, then the bare constructors and
     `credential_principal` are deleted.
  The list is re-read by the same greps (V31's evidence column) on the day the part starts,
  because the delivery engine, the test rig and the social-app plan add callers before then;
  a new caller joins the step whose crate it is in, and a step that would pass three files
  splits.
  **Call chain:** none added; this part removes one.
  **Wiring test:** the last step's
  `descent_pins.rs::a_bare_thirty_two_byte_credential_is_refused_wherever_a_credential_is_read`,
  RED before the deletion; and the compiler, which refuses any call left to a deleted
  constructor.
  **Depends on:** M3.1d, M3.1e.
  **Write-set:** the six steps above; three files at most in each.
  **Risks:** `tests/persistence_pins.rs` and `tests/fold_harness/` were read in Pass 3 and
  build no persona (V31), so they are in no step. The list is today's and the part is far
  off; the re-read at its start is what keeps it true. Six commits under one task id is the
  size rule applied per step, not avoided: each step is a mechanical move of callers that is
  green alone, and only steps 5 and 6 delete anything.
  **Done when:**
  1. *Behavioural:* a credential that is 32 bare bytes is refused at every site of M3.1b,
     with no constructor that turns the check off. The pin has one case per site (key
     package, Welcome member, commit sender, Add proposal, departure lookup), and a signed
     credential passes at each (the case that must pass).
  2. *Verification:* `grep -rnE 'credential_principal|(^|[^A-Za-z_])Session::open\(' core ports ffi bin`
     returns nothing (34 lines today, V31; the pattern first written here, `Session::open\(`
     alone, also matches the calling side's `CallSession::open`, which stays, so it could
     never have returned nothing); the Kotlin grep of V31 finds no call to the bare opener;
     `make gate`.
  **Validation:** moderate. `cargo mutants` on `identity.rs` and the credential checks of
  `lib.rs` is run again after step 6, because the logic M3.1a and M3.1b audited has changed.

#### M3.2 — The one card, with its chat section

- [ ] **M3.2 The one card, with its chat section (plan decision 30).** *Probe:* the owner decided
  on 2026-09-08 "one card, with either capability omittable"
  (`croft/plans/2026-09-08-plan-one-stream-calling-and-chat.md:154-177`): one format, two
  optional sections, one encoder, one scanner, each section with its own version. Chat pairing
  is the chat section: root public key + a signature over (client key, dial card) that a reader
  can trace to that root. Which key makes that signature, the root itself or the client
  credential, is not fixed here: it is the row "the card's chat section" of the
  persona-identity plan's IF.3 table (open question 14). The spec's answer, recorded at the
  alignment pass of 2026-12-22: an assertion is "authored and signed per client" and the
  root's one job is to sign each client's credential (P2:192, P2:194; TU:94), so the chat
  section is signed by the client key and traced to the root through the credential. What
  that walk still decides is whether a root signature is added beyond that. The key package
  in the card is used once (P2:1462-1463): each showing of the card carries a new one, and a
  second use of one showing is refused with words (owner's direction 2026-12-22, alignment
  item AL-22 option (a); the test is in M3.2b). The card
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
    or under the D2 figure. Written first and watched failing, with the edges named: the
    version 2 fixture is today's pinned bytes kept as a literal (so the refusal is tested
    against what an old build really made, not against this encoder's idea of it); an
    envelope version one above the newest is refused with "made by a newer build", a
    different sentence from the older-build one; a chat section whose own version is one
    above the newest is reported as present and unreadable, and the card's other sections
    still read; a card with no section is refused; a card with the same section twice is
    refused; a substitution at the first, a middle and the last character each fail the
    checksum; a card one character over the D2 figure is refused at encode with the two
    lengths in the error; proof bytes of length zero and of the D1 length both round trip
    unchanged (the crate does not interpret them).
  **Logging:** none in the transport crate beyond what it has; the reasons are in the error
  type and the FFI logs them (M3.2b).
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
  2. *Verification:* `cargo test -p transport-iroh --test pairing_pins`. This runs the crate
     alone; the proof through the entry point is M3.2b's `link_pins` test, and this part's
     checkbox stays open until it is green.
  **Validation:** narrow, plus `cargo mutants` on `pairing.rs` after green (an encoder and
  decoder), survivors triaged in the Execution Log.

- [ ] **M3.2b The chat section is signed and checked across the FFI.**
  **Goal:** a card read by the app has had its signature over (client key, dial card)
  verified back to the root it names, and the reader is told what the card grants.
  **Changes:**
  - [ ] `ffi/src/link.rs`: `pairing_code` takes the proof from the session;
    `read_pairing_code` verifies it and returns the root, the client, and the list of sections
    present.
  - [ ] `ffi/tests/link_pins.rs`: a card whose signature does not cover its dial card is
    refused; the sections are reported. Written first and watched failing. The cases: a
    genuine card reads and reports root, client and sections (the case that must pass); the
    address inside a genuine card swapped; the client key swapped; the root swapped for a
    second root; the proof bytes emptied; the proof of one card placed on another card of
    the same root. Each is refused with a reason a person can act on, and each refusal is a
    `warn!` with that reason (the logging for this part).
  - [ ] In the same file, two tests for the use-once key package (added at the spec
    alignment pass, 2026-12-22; P2:1462-1463, "KeyPackages are single-use and SHOULD NOT be
    reused"; no last-resort package is declared, P2:2822 calls that trade an open thread).
    `each_showing_of_the_card_carries_a_new_key_package`: two calls to `pairing_code` on one
    session return cards whose key packages differ. `a_second_use_of_one_showing_is_refused_with_words`:
    two readers each build an invitation on the key package of the same shown card; the
    shower accepts the first and the second is refused with a reason that says the code was
    already used and a new one must be shown, as a `warn!`. Each is written first and watched
    failing on its assertion. What openmls 0.8.1 does with a key package that was already
    consumed is observed by that failing run and recorded in the Execution Log, not assumed
    here. If the refusal with words needs a line in `ffi/src/session.rs`, that is a fourth
    file for this part: it is reported to the main session before the part starts and is
    not absorbed silently (rule 6 under Tasks).
  - [ ] `CLAUDE.md` (croft): the pairing sentences.
  **Call chain:** the app's "show my code" → `GossipLink::pairing_code` → session proof → card
  encoder; the app's "read a code" → `read_pairing_code` → verify → `PairingCode`.
  **Wiring test:** `link_pins.rs::a_card_whose_signature_does_not_cover_its_dial_card_is_refused`.
  RED at start.
  **Depends on:** M3.2a, M3.1c; open question 14 (which key signs the chat section: the
  persona-identity plan's question 1, walked in IF.1, and its IF.3 table row, which is asked
  as a cell of its question 8's walk). A dial card
  carries addresses (`ports/transport-iroh/src/pairing.rs:62-64`), so a root signature over
  it needs the root each time a code is shown; that is a fact for that walk, not a choice
  made here.
  **Write-set:** `ffi/src/link.rs`; `ffi/tests/link_pins.rs`; `CLAUDE.md`.
  **Risks:** the Kotlin tests `PairingJourneyTest.kt` and `GossipWiringTest.kt` call
  `pairingCode` and `readPairingCode` (V10, V11) and go red with the signature; they are
  repaired in M3.2c. M3.2a's own text says the FFI round-trip pin (`link_pins.rs:83`) goes
  red when the format changes and green in this part. So none of M3.2a, M3.2b and M3.2c
  passes `make gate` alone as written. Decided in Pass 3 (agent decision 26): the three land
  as one pull request of three commits in order, each commit with its own three-file
  write-set, `make gate` required at the pull request's head, and the tests that are red
  after commits one and two named here in advance (the FFI round trip after the first; the
  two Kotlin tests after the second). The other way to do it, the card added beside the old
  blob and the old blob removed in a later part as M3.1 does, needs a new lettered part and
  is a restructure; it is reported to the main session and not applied.
  **Done when:**
  1. *Behavioural:* swapping the address inside a genuine card makes it unreadable, with a
     reason; a card shown twice carries two key packages, and one showing seats its owner
     once.
  2. *Verification:* `cargo test -p croft-ffi --test link_pins`, which includes the two
     use-once tests by name.
  **Validation:** moderate. Tests plus `make bindings`.

- [ ] **M3.2c The app says what a card grants before it shows it.**
  **Goal:** before a code is on screen the person has read which capabilities it carries.
  **Changes:** per D4, three files: the surface method that produces the card, the pairing
  screen's state (the fact "the grant line has been shown"), the pairing journey test. The
  composable, its wording and its layout are the social-app plan's task A4, which follows.
  **Call chain:** the pairing screen → the surface's `pairingCode()` → `GossipLink::pairing_code`.
  **Wiring test:** a journey test, named per D4, that fails if the code is produced before the
  grant line has been shown. Written first. It has both cases: asking for the code before the
  grant line is shown yields no code and a state that says why; asking after yields the code;
  and the sections named on the grant line are the set the card reports (compared as sets,
  so a card that gained a section without the line naming it fails).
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
  denied permission falls back to typing with words. Written first; its cases: a scanned
  card pairs; a scanned code that is not a card (a web address) gets the same refusal a typed
  one gets; a scanned version 2 code gets the older-build words; permission denied once and
  denied for good each fall back to typing with words; the scan result is handed over once
  even if the scanner reports the same code twice. `Log.w` on each refusal with its reason.
  **Call chain:** the scan screen → the scanner's result → the surface's `pairWith(code)`
  (`SocialSurface.kt:148` today) → `readPairingCode`.
  **Wiring test:** per D4; RED at start.
  **Depends on:** M3.3a, D3.
  **Write-set:** the manifest; the scan screen; the journey test (the dependency line is in the
  file M3.3a already edits; D3's finding says whether one library does both jobs. If it does,
  this write-set is these three files; if it does not, the scanner's dependency line is a
  fourth file and the part is two commits: the dependency with the manifest, then the screen
  with its test).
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
  entry with date, build and both serials' roles, cited from this plan's Execution Log. It
  can fail: a rung is recorded green only when the receiving phone shows the other's persona
  and a message sealed after the scan opens there; a rung that did not is recorded red with
  what was seen. Each phone's `adb logcat` for the app's tag is saved for the run and its
  path recorded (a location, never a value), and is searched for the device key's and the
  root's bytes with rule 2's control: the first run on hardware of M3.1d's wrapping.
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
    card read twice leaves one record. Written first and watched failing. The edges: the
    same (root, client) read again by another method keeps the first time and method; the
    same root with a second client is a second record; two roots are two records; the listing
    is compared as a set of (root, client, method, time), not as a count; a stored
    provenance value outside the three is a loud error on read, not a default; the time is
    the value the caller passed, at zero and at a large value, and the core read no clock.
    One more, added at the spec alignment pass (2026-12-22):
    `a_pairing_time_changes_nothing_the_session_accepts`, the same card accepted with the
    time at zero and at a large value leaves the session accepting and refusing exactly the
    same things, compared over the invitation rows M3.7c pins once they exist and over the
    record listing until then.
  - [ ] The clock use is declared (spec alignment, 2026-12-22). The settled clock rule
    allows a node its own clock as a private input only where "such uses MUST be few,
    declared on the profile, and able to affect only whether and when a node is heard,
    never the authority or validity of what it says". The pairing time is one such use and
    less than that: this device's own clock, read by the shell at the moment a card is
    read, stored as context, shown only to this device's own user, never sent, never
    compared with another device's time, and an input to no decision (plan decision 39;
    a claimed time is "never a protocol fact", P2:154). Its row is handed to the
    messaging-spec-proposals plan's M0.4, whose list of declared clock uses carries it; the
    row is not written into the profile from here.
  **Logging:** `debug!` when a record is written or found already present, with the root and
  client public keys and the method; `warn!` on the unreadable-provenance error.
  **Call chain:** a new session method → `local.rs`. Nothing in the app calls it in this
  part: `pairWith` today only sets a field in memory and `read_pairing_code` touches no
  session (V10, V11). M3.4c is the caller, and this part is not called wired until M3.4c's
  journey test is green.
  **Wiring test:** `session_pins.rs::a_pairing_survives_restart_with_how_and_when`. RED at start.
  **Depends on:** M3.2b; open question 13 (walked as the persona-identity plan's question 22,
  IF.2); D4 for how M2.7a's take-back stores a peer, which this record
  "inherits" (delivery-engine plan, M2.7a). The people plan's PP.2a and PP.2b depend on this
  part as built.
  **Write-set:** `ports/store-redb/src/local.rs` with `ports/store-redb/src/tables.rs` (one
  unit); `ffi/src/session.rs`; `ffi/tests/session_pins.rs`.
  **Risks:** the record is written when a card is read and its signature verified, which is
  before any contact: a photographed or old card still leaves a record. The record states
  that act and nothing more. No surface may read "reachable" or "connected" from it;
  croft's rule is that such a claim comes from a live signal. Whether a person not yet
  reached is shown differently is the people plan's (PP.2a) and the social-app plan's A4.
  Open question 13 may add a field (how to reach the person after a restore); this part
  waits on it. If M2.7a already made a peer table, this is a widening of that table, not a second
  one; D4 settles it before the part starts. The people plan owns the facts and rules of the
  people view (parent decision 50; walk item P1-2); this record feeds it and is not a graph
  edge. The record's fields, its three provenance values and the listing are what PP.2a and
  PP.2b read, so a change to any of them after this part lands is a change to the people plan
  too. The removed-peers set of M2.7a is read by the people plan's PP.1b; widening that table
  here must keep that read working.
  **Done when:**
  1. *Behavioural:* after a restart the app still knows who was paired, when and how.
  2. *Verification:* `cargo test -p croft-ffi --test session_pins`; and
     `grep -n -i 'pairing time' ../discovery/alpha/plans/2026-12-21-plan-messaging-spec-proposals.md`
     (from the croft worktree, the discovery worktree beside it) prints the declared row in
     M0.4's list, or the Execution Log names the pull request that adds it.
  **Validation:** moderate.

- [ ] **M3.4b The record is in the diagnostics export and on the contact.**
  **Goal:** a phone's exported state includes its pairings. The half of the title that puts how
  and when on the contact is built by the people plan's PP.2b (the read across the FFI) and
  drawn by the social-app plan's A4; one plan builds that read, and it is not this one.
  **Changes:** per D4: the pairing records added to the export (the export is the delivery
  engine's M1.7a). No surface method for the contact is added here.
  **Call chain / Wiring test / Write-set:** per D4.
  **Depends on:** M3.4a; the delivery-engine plan's M1.7a (the part that writes the export). Not A4 and not the people plan: nothing here waits on either,
  and A4's people part waits on PP.2b, not on this part.
  **Risks:** the export must not carry key material; a pairing record holds public keys only,
  and the test asserts that by rule 2: the export of a session whose private keys the test
  knows is searched for each of them and finds none, and the same search finds the paired
  root's public key (the control). The test is written first and is red while the export
  lists no pairing. Whether this part touches `android/social` at all depends on where M1.7
  writes the export, which D4 reads.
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
  start. It is the wiring test of M3.4a as well. Its other cases: a code that is refused
  (bad checksum, older build, bad signature) leaves no record; a code that reads and whose
  link then fails to start leaves a record that says a card was read and nothing more; the
  method stored is the one the screen used.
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
  only. Stated in the task and on the screen: a restored client is a new leaf and the live
  message keys from before it rejoined are not restored, so in this version it does not open
  what was sealed before it rejoined; it recovers history only by reconciliation from a
  ring sibling or a member (plan decision 32). The first draft said "can never open". That
  said more than the spec (corrected at the alignment pass, 2026-12-22): a member has "the
  history of a Group you are a member of, for the period of your membership" (P2:276), old
  content returns out of band, "never re-injecting into the live MLS stream" (P2:1227), and
  the spec keeps "a re-grantable archival key so a returner can read the dormancy gap"
  (P2:2271). Reading one's own earlier history after a restore is intended by the spec and
  is not built here; the screen says this version does not bring old messages back, and
  does not say it is impossible. *Success:* export on the Samsung, wipe an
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

  What the spec says about that return (spec alignment, 2026-12-22). It is the member's own
  right and must not wait on someone else: "a member's right to return must not depend on
  an active member paying for it" (P2:1803), and Croft's profile declares the token door,
  issued at join, with "self-service (returner fires its own external commit)"
  (profile:123-128). The token is bound to the lineage and not the device because "a device
  binding would break the legitimate new-device return" (P2:2219). So "a member must add
  the new client" is not a fact of the design; it is the state of this code, in which no
  token is issued at join (see M3.7a).

  What the archive holds, and what it does not (spec alignment, 2026-12-22). In: the root;
  the signed identity mappings section, present and empty in this version (agent decision
  17; TU:123 says "the archive carries the root and the signed identity mappings"); the
  pairing records. Out, each named so that nobody reads the archive as carrying it: the
  re-entry token a member "holds ... in their own store" (P2:2227), which this code does
  not mint; "the MLS re-provision material" (P2:1168); any group state; any message. Sealed
  as ciphertext only, never with a decryptor beside it (P2:1172). Whether the archive
  should carry the token and the re-provision material is asked in the persona-identity
  plan's archive question (IF.2); until that is answered a restore gives back the persona
  and the people, and not the means to re-enter a group unaided. M3.5b pins the list.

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
  - [ ] `ports/key-custody/tests/archive_pins.rs`, written first and watched failing. The
    cases: seal then open with the same passphrase returns the same bytes and the writing
    version (the case that must pass); a passphrase wrong by one character, and the right
    one with a trailing space, are refused; an empty passphrase is refused at seal, because
    an archive sealed under it is not ciphertext in any useful sense (§7.3.9; anything
    stricter is open question 17); truncation to zero bytes, to the header alone, and by one
    byte; one bit flipped in the ciphertext, in the salt, in the stored KDF settings and in
    the version byte, each refused (the header is authenticated, not just read); version
    zero and one above the newest refused by name; KDF settings in the header below the
    floor or above the ceiling D6 recorded are refused before any memory is allocated (an
    archive must not be able to make a phone allocate without bound); sealing the same
    bytes twice gives two different files (a fresh salt and nonce). One fixture is a
    published argon2id test vector, so the expected key comes from outside this code.
    Secret pins (rule 3): the sealed file and every error string are searched for the
    passphrase, the derived key and any eight-byte run of the plaintext, with the version
    byte and the salt as the control; no file other than the archive appears in the test's
    directory; the three newtypes are `ZeroizeOnDrop` and read all zeros after `zeroize`.
  - [ ] An ADR recording the custody seam's design (the adr agent), superseding ADR-0003
    Decision 5's "named, not designed". It is the first commit of this part's pull request,
    before the crate, and is this part's fourth write-set entry: an exception to the
    three-file rule taken because it is a document the code then implements and holds no
    code (agent decision 27).
  **Logging:** `warn!` for each refusal with its class (wrong passphrase or damaged, which
  an authenticated format cannot tell apart and does not pretend to; truncated; unknown
  version; settings out of range); `debug!` for a seal or an open with the version and the
  byte count. Never the passphrase, the key or the plaintext.
  **Call chain:** none into the app yet; M3.5b is the caller. This part is not wired, and is
  not called done as a feature until M3.5b's wiring test is green.
  **Wiring test:** `ffi/tests/custody_pins.rs` in M3.5b. Within this part:
  `archive_pins.rs::a_wrong_passphrase_is_refused_and_reveals_nothing`.
  **Depends on:** M3.1a, D6; the persona-identity plan's IF.1 WALKED (its question 2, where the
  root rests, gates what the archive must be able to take out).
  **Write-set:** the crate's registration unit (manifests, lockfile, CI arms);
  `ports/key-custody/src/lib.rs`; `ports/key-custody/tests/archive_pins.rs`; the ADR.
  **The CI arms are enforcement and are watched refusing.** On this part's pull request, one
  pushed commit adds a deliberate clippy finding to `ports/key-custody` and one a formatting
  fault; the `ports-and-ffi` job is watched red on each, the two runs are linked from the
  Execution Log, and both commits are reverted before the merge, when the job is watched
  green. An arm that was never seen red is not counted as a gate (croft's G7).
  **Risks:** a hand-rolled container is the classic mistake; the format is a documented
  composition of the D6 crates and nothing invented. The spec requires ciphertext only at rest
  and "exactly the lost principal's authority and never more" (§7.3.9).
  **Done when:**
  1. *Behavioural:* a sealed archive opens only with its passphrase and says which version
     wrote it.
  2. *Verification:* `cargo test -p key-custody` (crate name fixed in this part). This runs
     the crate alone; the proof through the entry point is M3.5b's `custody_pins`, and this
     part's checkbox stays open until it is green.
  **Validation:** narrow, plus `cargo mutants` on the crate, survivors triaged in the
  Execution Log.

- [ ] **M3.5b Export and import through the session.**
  **Goal:** the session exports the root and the pairing records, with the mappings section
  empty (agent decision 17), and a store imports them and comes up as the same persona with a
  new client key.
  **Changes:** `ffi/src/custody.rs` (new) with its line in `ffi/src/lib.rs` (one unit);
  `ffi/tests/custody_pins.rs`; `ports/keylayer-openmls/src/identity.rs` if the root must be
  read out through a custody-only path (ADR-0003 forbids an export method on `KeyLayer`, V16).
  **Call chain:** the app's "back up" → a new FFI export call → session state → `key-custody`
  seal; the app's "restore" → import → open → a new client key signed by the restored root →
  the signed open of M3.1c (`Session::open` is the bare open and is gone by the release).
  **Wiring test:** `custody_pins.rs::an_imported_archive_is_the_same_persona_on_a_new_client`:
  export from one temp store, import into another, assert equal principal, different device id,
  pairing records present, and that a message sealed before the import does not open on the
  restored client (the limit of plan decision 32, asserted, not just stated; what it pins is
  that the live-plane keys are not restored, and the test's name and its comment say that
  and do not say "never": `an_imported_archive_does_not_restore_live_message_keys` if it is
  split out). One pin added at the spec alignment pass (2026-12-22):
  `the_archive_holds_the_root_the_records_and_an_empty_mappings_section_and_nothing_else`,
  which opens an exported archive and compares the set of sections it holds with that list
  (so a token, re-provision material or group state appearing in it, or the mappings
  section going missing, fails). Further pins in
  the same file: an import that is stopped partway reopens as "not restored" and can be run
  again (the step that makes the persona usable is written last; agent decision 21);
  importing the same archive twice gives the same persona and one client key; an import onto
  a store that already holds a persona does not replace it without the explicit choice open
  question 15 settles. All are written first and watched failing. How the interrupted import
  is produced is D9's finding; if D9 finds only the weaker property reachable, the pin says
  which property it proves. The pairing records are compared as sets before and after. The
  wrong-passphrase and damaged-file refusals of M3.5a are each repeated here through the FFI
  call, and each leaves the target store exactly as it was (its files compared byte for
  byte). Secret pins (rule 3): over a `tracing` capture of an export and an import, no line
  carries the root, the passphrase or the derived key, with the principal as the control;
  after an export the test's directory holds the archive and the stores and no other file,
  and no file but the stores' own holds a private key in the clear (the MLS store's key
  pairs are the stated exception, V25); the root read out for the archive never leaves the
  M3.1a newtype, which the compiler shows by the custody function's signature.
  **Logging:** `debug!` for export and import with the archive version and the count of
  pairing records; `warn!` for each refusal with its class, and for an import found
  unfinished at open.
  **Depends on:** M3.5a, M3.4a, M3.1c; D8 (what may be claimed about the passphrase after
  the call) and D9. Open question 4 (where the root lives; the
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
     without the live message keys from before it rejoined, so it does not open what was
     sealed then; the archive holds the root, the pairing records and an empty mappings
     section, and nothing else.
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
  and A4 depends on it; the limit sentence is provisional until A4 settles it. Whatever A4
  settles, the sentence says that this version does not bring earlier messages back after a
  restore; it does not say they can never be read (M3.5; P2:276, P2:2271). The journey test
  fails if the sentence shown contains "never".
  **Write-set:** per D4.
  **Risks:** the passphrase is typed on a phone keyboard. It is not part of the state the app
  logs (`SocialActivity.kt:157-160` logs the whole state today, draft text included), is not
  kept in saved UI state, and crosses the FFI as bytes that are overwritten after the call;
  the journey test asserts that no log line and no saved state carries it, by rule 2: the
  passphrase is a marker string the test chose, the log capture and the saved-state bundle
  are searched for it, and the control is a second marker the test types into the draft
  field, which today's state line does print. The same test asserts that a wrong passphrase
  at restore shows words and changes nothing, that "saved" is not reported when the written
  file does not open (the test's file sink truncates it), and that it is reported when it
  does. What the text field holds while a person types, and whether it can hand the
  characters over without a `String`, is one of D4's added questions; a JVM `String` cannot
  be wiped, so if the field makes one this part says so in its Done-when and claims only: no
  log, no saved state, and the bytes handed to the FFI overwritten after the call (with D8's
  limit).
  **Logging:** `Log.d` for "backup written and re-opened" with the byte count; `Log.w` for a
  refused restore with its class and for a backup that did not re-open. Showing how old an archive is, and how many pairings were made since, is A4's to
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
  the Execution Log. It can fail: a rung is green only when the emulator shows the same
  principal the Samsung showed and the same set of pairing records, compared entry by entry.
  The passphrase for the run is made up for the run and protects nothing kept; both sides'
  `adb logcat` for the app's tag is saved (path recorded, a location only) and searched for
  that passphrase and for the root's bytes with rule 2's control. The archive file is deleted
  from the emulator and from wherever the Samsung saved it when the run ends, and the runbook
  says so.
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
  **Risks:** a fixture archive in the repository may look like a secret to a scanner. It is
  committed, not generated in the test, because the point is bytes that this version wrote
  and a later version must still open. The root inside it is made for the fixture and is
  used nowhere else; the passphrase is in the test in the clear. If `security / secrets`
  flags the file on this part's pull request, a path entry with a dated reason goes into
  `.gitleaks-extra.toml` (the file `security.yml:12` names for this) in the same pull
  request, as part of the fixture's unit. The test is written first and is red until the
  fixture exists; it also asserts that the fixture does not open under a wrong passphrase,
  so a test that opened nothing would not pass.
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
  **What this part builds and what it does not (Pass 3).** Its three files are Rust. It
  builds the encoding and the FFI call. The screen that shows the words, with `FLAG_SECURE`
  and no clipboard, is in no part's write-set: this part's is full, and the rule under Tasks
  gives the surface method and its journey test to this plan, not to A4. So if open question
  8 is answered yes, a lettered part for the Kotlin side is added before M3.6 (a change to
  the plan's structure, reported in the Pass 3 entry and not made here); if it is answered
  no, this part is not built for v0.2.0. Tests, written first: the published BIP39 vectors
  for 24 words (expected values from outside this code); a phrase with one word changed
  fails its checksum; 23 and 25 words, a word not in the list, and mixed case and extra
  spaces each have a stated result; words made from a root decode to that root and to the
  same principal. Secret pins (rule 3): no `tracing` line carries the words or the root,
  with the principal as the control; the phrase is built on the Rust side in a zeroizing
  string; the copy uniffi hands to Kotlin and the JVM `String` it becomes cannot be wiped,
  and D8 says what may be claimed. `Log` lines: the fact that words were shown or entered,
  never a word.
  **Done when:**
  1. *Behavioural:* 24 words restore the same root on a fresh store.
  2. *Verification:* `cargo test -p croft-ffi --test custody_pins`.
  **Validation:** narrow.

#### M3.7 — The persona-bound invite

- [ ] **M3.7 The persona-bound invite, as a decision table (plan decisions 9, 33).** *Probe:* the
  first draft's five paths overlapped and left gaps. One outcome per row:

  | Package signed? | Signer paired? | Signer's membership checkable? | Package still good? (unused, and its seat not lapsed) | Outcome |
  |---|---|---|---|---|
  | no | — | — | — | refused with a reason. With the local setting "allow unsigned invitations" ON (off by default, on the model of Android's "install unknown apps"): a strong warning, then the person may proceed |
  | yes | yes (scan / typed / archive, shown) | yes | yes | offered: "Alice, whom you paired with on <date> by <how>, invites you to <group>, N members"; accepting redeems an admission the group already decided and committed; it starts no vote |
  | yes | yes | no | yes | held; shown as from a paired person whose membership cannot be checked; accepting is an explicit choice |
  | yes | no | — | yes | held, shown as from a person you have not paired with; accepting is an explicit trust decision, never a default |
  | yes | any | any | no (replayed, or lapsed) | refused with a reason, which says which of the two |

  The fourth column, corrected at the spec alignment pass (2026-12-22). It was "Package
  fresh?", with "expired" as one way to fail it. An invitation is "a key-bound, single-use
  invitation artifact" (P2:1802) and has no lifetime by any clock: "Invite lifecycle
  unifies with liveness rather than adding an expiry system", "any lapse is denominated in
  epochs or governance generations, never wall-clock" (P2:1813), and a design that
  "Denominates any admission-relevant lifetime in wall-clock time" is disqualified
  (P2:1827). So the column is false in exactly two cases. *Replayed:* the single-use
  artifact was already consumed, which this phone reads from its own store of invitations
  it has redeemed. *Lapsed:* the invitation's unused seat was removed by the group's
  ordinary liveness-window machinery, which this phone reads from the group record as it
  has folded it (Croft declares "ordinary liveness window (no faster lapse)", profile:127).
  Neither is computed from a time, no time limit is offered on an invitation or on
  admission, and no shell clock is an input. A package whose seat cannot be read from any
  record this phone holds is not thereby lapsed. An invitation that is held without acting
  (rows three and four) can lapse while it is held; it then reads as row five the next time
  it is opened.

  The second row, corrected at the same pass. It read "accepting proceeds to chain
  admission under the charter's add threshold". The order is the other way round: "a
  Welcome exists only after its commit" (P2:2245), and member-initiated admission passes
  "through a governable proposal phase before anything changes" (P2:1806). By the time a
  person holds an invitation the group has decided and the Add is committed.

  Row four said "unvouched" for "not paired". A vouch is a different thing in the spec
  (P1:172-173), and no row says or implies that the system verified anyone (P2:228,
  P2:2948): the rows show the person's own pairing act, and how it happened, as context.

  The in-room scan is the second row with the room as the channel. An invite found through a
  published record is outside this plan (the persona-identity plan, IF.5). Whether the root
  itself signs invites, which keeps the root in routine use on a phone, is an open question for
  the persona-identity plan (its question 8), narrowed by the spec to whether a root
  signature is added to the client's (open question 7). Invite expiry and replay windows
  (its question 9) are answered by the spec: single use, and no lapse by clock (above; open
  question 6). *Success:* one test per row, an ENFORCEMENT
  matrix row and pin per refusal, both states of the unsigned setting covered; the screens and
  wording are a task in the UI plan and go through `DESIGN.md`. *Gates:* M3.1, M3.4.

  "The UI plan" is the social-app plan, task A4, which draws the invitation screens after
  M3.7c lands (the rule above). The table's fifth row could not be built or
  tested until its fourth column had a definition, and the first four rows need to know which
  key signed the package; both were questions of the persona-identity plan (its questions 9
  and 8, walked in IF.3). Since the spec alignment pass (2026-12-22) both have the spec's
  answer written here: the column's definition is above, and the client key signs (open
  question 7). Open questions 6 and 7 are narrowed to what is left with the owner, and M3.7a
  still waits on that plan's IF.3 walk for those two remaining points and for its crate and
  files.

- [ ] **M3.7a The signed invitation package.**
  **Goal:** an invitation is one package whose signature binds the Welcome and the record offer
  to a persona.
  **Changes:** the package format and its verification, in the crate and files open questions
  6 and 7 and D1 settle; pins for round trip, a swapped Welcome, a swapped signer. The
  signer is the inviting client's key, traced to the persona through the root-signed
  credential (P2:192, P2:194; TU:94).
  **How the package relates to the spec's admission rules (spec alignment, 2026-12-22).**
  The spec has eight rules for admission, A1 to A8 (P2:1802-1809). The package is a
  carrier and is none of the spec's artifacts by itself. The single-use, key-bound
  invitation artifact of A1 (P2:1802) is the Welcome inside it; the package adds a
  signature that names the inviter and binds the Welcome to the record offer. The package
  is not the invitation's governance fact and not the admission fact: those are deposited
  on the group's chain by the Add commit that seats the member ("the natural point to emit
  the invitation's governance fact (who invited, who committed, at what position) and, at
  this setting, to mint the invitee's token", P2:2227), and A8 requires that "a merge that
  would not emit its fact MUST be refused" (P2:1809). So a package's signature is never
  read as evidence that an admission happened; the folded record is. Which code emits the
  two facts when `Session::invite` commits the Add is not known from this plan: D4 reads
  it (`core/social-tree-core`'s admission module holds the fact types) and the answer is
  written here before this part starts. If no path emits them, this part does not invent
  one: the gap is named in the Execution Log against the parent's backlog row E163, and
  M3.7c's Done-when says so. The token a joiner should receive at join (profile:124,
  "at-join") is not minted by any task of this plan; that is declared, not built.
  **Call chain:** `Session::invite` (`ffi/src/session.rs:898`) → the signer → the package;
  reading: a new session call beside `read_record` (`:595`) → verify → claims.
  **Wiring test:** an `ffi/tests/` pin, `an_invitation_whose_welcome_was_swapped_is_refused`.
  Written first, with: a genuine package reads and names its signer (the case that must
  pass); the Welcome swapped; the record offer swapped; the signer's key swapped; the
  signature emptied; the package truncated. Each refusal is a `warn!` with its reason.
  **Readiness (Pass 3):** not ready. Its crate, its files and its signer are all unanswered
  (open questions 6 and 7), so the test-first order and the write-set cannot be judged yet;
  when the persona-identity plan's IF.7a brings the answers, this part's fields are
  completed and the quality gates re-read against it, as rule 6 under Tasks says for D4.
  **Depends on:** M3.1c; open questions 6 and 7, which are answered by the persona-identity
  plan's IF.3 walk (its questions 9 and 8) for what the spec leaves to the owner; D4 for
  which code emits the invitation fact and the admission fact.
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
  **Changes:** a module in `core/chat-core/src/` (pure, no clock: the fourth fact, "still
  good", arrives as a fact the session read from stored state, namely that this package has
  not been redeemed here and that its seat is not removed in the folded record; no shell
  computes it and no time enters it, P2:1813, P2:1827) with its line in `lib.rs`; `core/chat-core/tests/invite_rows.rs`, one test
  per row and both states of the setting, plus a test that every combination of inputs maps to
  exactly one outcome.
  **Call chain:** the session's invitation reader (M3.7a) → the decision function → the
  outcome the surface renders. Wired in M3.7c.
  **Wiring test:** in M3.7c. Within this part: the exhaustive-rows test.
  **Depends on:** M3.7e; M3.7a for the facts' definitions; open question 6 for the fourth
  fact, whose definition is now the spec's (the persona-identity plan's question 9 keeps
  only the owner's confirmation of the declared dial).
  **Write-set:** `core/chat-core/src/invite.rs` with `core/chat-core/src/lib.rs` (one unit);
  `core/chat-core/tests/invite_rows.rs`.
  **Risks:** the table has a dash in some cells; the exhaustive test is what proves no
  combination falls between rows. Counted in Pass 3: four yes/no facts are sixteen
  combinations, and the table as written covers each exactly once (row one, unsigned,
  eight; row five, signed and not still good, four; row two, one; row three, one; row four,
  two). With the setting that is thirty-two inputs. The test holds all thirty-two expected
  outcomes as a literal table written by hand from the rows above, not computed by a second
  function; it asserts that the setting changes the outcome for the eight unsigned inputs
  and for no other; and the tests are written and watched failing before the module exists. The purity lint that would catch a clock read in this
  module does not run on `chat-core` today (V27); M3.7e turns it on first.
  **Done when:**
  1. *Behavioural:* every combination of the four facts and the setting yields one outcome, and
     the five rows yield the outcomes written above.
  2. *Verification:* `cargo test -p chat-core --test invite_rows`; `cargo mutants` on the
     module, since a decision table is where a green suite most easily hides a hole; and
     `grep -n -i -E 'expir|clock|timestamp|duration|fresh' core/chat-core/src/invite.rs`
     prints nothing (no time, and no word for one, is an input to the decision).
  **Validation:** narrow, with the mutation audit.

- [ ] **M3.7c The session applies the decision, with the setting stored on the device.**
  **Goal:** an incoming invitation is refused, offered or held as the table says, and the
  "allow unsigned invitations" setting is a stored local fact that is off unless turned on.
  **Changes:** `ffi/src/session.rs` (compute the facts: signed, signer paired from M3.4a's
  records, membership checkable from the offered record, still good, which is read from
  two stored things and no clock: this store's set of redeemed invitations, and the seat's
  state in the folded record; call the function; expose the
  outcome and the setting); `ports/store-redb/src/local.rs` with its table in
  `ports/store-redb/src/tables.rs` (one unit; the setting); an `ffi/tests/` pin
  file with one test per row through the session, and one more for the in-room case: an
  invitation from a signer whose card was read by scan a moment earlier is offered as the
  table's second row, with "scan" as the method shown. Four more, added at the spec
  alignment pass (2026-12-22), each written first and watched failing:
  `an_invitation_already_redeemed_here_is_refused_as_replayed` (the same package presented
  again after it was accepted; the reason says replayed);
  `an_invitation_whose_seat_was_removed_is_refused_as_lapsed` (the folded record shows the
  never-active seat removed; the reason says lapsed, and differs from the replayed one);
  `no_clock_value_changes_an_invitation_outcome` (the session has no time argument on this
  path, shown by the call's signature, and a held invitation reopened after the test's fake
  shell clock is moved a year either way gives the same outcome);
  `accepting_an_invitation_adds_no_proposal_and_leaves_its_admission_fact` (accepting the
  second-row invitation authors no proposal and no vote from the joiner, and the folded
  record then holds the admission fact for the seat, or, if D4 found that nothing emits
  it, the test is not written and this part's Done-when carries the sentence M3.7a names).
  **Call chain:** an invitation arriving → the session's reader → facts → `chat_core` decision
  → outcome → the surface.
  **Wiring test:** `ffi/tests/invite_pins.rs::an_unsigned_invitation_is_refused_until_the_setting_is_turned_on`.
  RED at start.
  **Depends on:** M3.7a, M3.7b, M3.4a.
  **Write-set:** `ffi/src/session.rs`; `ports/store-redb/src/local.rs` with
  `ports/store-redb/src/tables.rs` (one unit); `ffi/tests/invite_pins.rs`.
  **Risks:** croft's rule that a surface never reports an outcome it did not observe: "held" must
  be a stored state a restart keeps, not a screen state. Pins for that, written first with
  the per-row tests: a held invitation is still held after the store is closed and reopened;
  the setting reads off on a fresh store, on after it is turned on, on after a restart, and
  off again after it is turned off; an unsigned invitation is refused with the setting off
  and warned with it on, and a signed one behaves the same in both (so a setting that
  loosened anything else fails). Every refusal and every hold is a `warn!` naming the row;
  an offer is a `debug!`. Mutation testing for the decision itself is M3.7b's; here the
  per-row tests through the session are what show the session passes the right facts.
  **Done when:**
  1. *Behavioural:* each of the five rows, sent to a session, produces its outcome; the setting
     defaults to off on a fresh store and survives restart; row five is reached only by a
     replayed package or a lapsed seat, never by a time; accepting redeems a committed
     admission and starts no vote.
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
  2. *Verification:* the walker's command per D7 and the delivery-engine plan's D10; watched
     failing once, then passing, through the gate that runs it: one pushed commit on this
     part's pull request renames a pinned invitation test, the `gate` job is watched red, the
     run is linked from the Execution Log, and the commit is reverted. The walker proves a
     pin exists, not that it passes (V30), so the count of chat rows and the rows' pins are
     both asserted, and the pins themselves run in `make gate`.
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
  **Depends on:** D10. No other task of this plan.
  **Write-set:** `core/chat-core/clippy.toml`; `.github/workflows/ci.yml`; any file D10 lists.
  **Risks:** `chat-core` has never been linted with `-D warnings` in CI, so the first run may
  be red for reasons that are not purity. D10 counts them before this part starts and
  restates the write-set, so the part begins knowing whether it is two files or more.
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
  and its answer may add a task before this one. The spec's way to add a device is that an
  existing device attests the new one ("scanning a code, that the principal then attests",
  P2:194; the joining leaf "must prove cryptographic descent from the persona's rooting
  key", P2:768), and it places the backup under losing every device (P2:1164); so the task
  that answer adds is expected to be an attest exchange, and this run's gate on M3.5 is for
  the restore rung, not because the archive is how a second device joins. This plan names no primary device: which
  device of a ring is primary, who states it, and whether the spec says so are the
  persona-identity plan's questions 12 and 13 (IF.4), and this run forms the ring without
  deciding any of them.
  **Call chain:** per D4 and open question 4.
  **Wiring test:** none for the run itself; the loopback form of it is M3.1b's device-Group
  test, and the laptop form is a `croft-peer` scenario per D4.
  **Depends on:** M3.1 (all parts), M3.5 (a–d), open question 4, `croft-peer` (test rig M2.2),
  reconciliation (M1.13); a TESTBED claim and the device queue; and the social-app plan's
  open question on who builds the screen a second device is added from (recorded in the
  worktree ledger as that plan's Q8, "before M3.9"), since no part here or there draws it.
  **Readiness (Pass 3):** not ready, and not for want of D4 alone: how a second device gets a
  credential is unanswered (open question 4), so this task has no call chain, no test for
  its loopback form beyond M3.1b's, and no write-set past the runbook. When the answer
  arrives through IF.7a (which files a stub in this plan's open questions and writes no
  task) the build parts it needs are written here, by this plan's own session, ahead of this
  run with full fields, and the gap-analysis step and the quality gates are run on them.
  **The run can fail, and is observed:** a rung is green only when a message sent on one
  client is read on each other client by name, and the held-back client shows it after
  catching up; each client's log (logcat for a phone, standard error for `croft-peer`) is
  saved and its path recorded, a location only.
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
  decides whether v0.1.0 phones keep anything at all across this update. Agent decision 2 (a
  v0.1.x install starts as a new persona) meets the people plan's open question 9 (what
  happens to the people already in a list when the phone updates from the first release);
  that question is walked in the people plan and its answer is read before the release note
  is written. The bare path cannot ship beside the signed one: between M3.1b and M3.1f both
  exist in the tree, this task depends on M3.1f, and any other social release cut in that
  interval (the delivery engine's or the helpers', through the same release path) is cut
  from a tree where no phone code calls the signed path before M3.1d and none calls the bare
  one after M3.1f; a release cut between M3.1d and M3.1f would carry both, so none is cut
  there, and the release-path checklist is where that is checked.
  **Phase states:** built, merged, deployed (the tag's workflow run, by run id), observed
  (both phones installed from the release page and the Done-when seen on them). The task is
  done only at observed.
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
  croft `TODO.md` (revocation, rotation, the owner's confirmation of the declared invite-lapse dial if still owed (profile:127; an invitation has no expiry by clock, M3.7), the published record,
  wrapping the MLS store's key pairs at rest (V25, agent decision 23),
  each citing the persona-identity plan's section where one answers it);
  the worktree removed; and Discoveries, each answering "which pass should have caught this?".
  **Write-set:** this plan file; `TODO.md`; the parent plan (in discovery).
  **Done when:** the Status line says COMPLETE with the release tag, and nothing in Open
  Questions is still tagged BLOCKING or PHASE-GATED.

**Out of scope here, and design questions of the persona-identity plan (plan decision 32; open
question 1, answered).** Revoking one client credential (a stolen phone), its question 5;
persona root compromise or rotation, its question 6; invite expiry and replay policy, its
question 9 (answered by the spec since 2026-12-22, open question 6); whether the root signs
invites, its question 8 (narrowed by the spec, open question 7). The primary device of a ring is
also not this plan's: its questions 12 and 13. That plan designs and builds nothing, and writes no
build task into a sibling: where an answer calls for one, its IF.7a files a stub in this plan's
open questions (the answer id, what is owed, which task it would gate), and this plan's own
session writes the task with full fields and runs the gap-analysis step and Pass 3 on it. None
is written here ahead of the answer.

**What we expect to learn or settle.** Whether bare-signature credentials can carry a descent
proof the hook validates, or the wire-freeze needs a credential type. Whether a QR can carry the
card at a usable ECC. The archive format, which becomes the one thing a user must keep.

**Questions this milestone is expected to raise.** The published record (did:webvh mapping the
atproto DID, an address, to the root, the identity; TU:94) is outside this plan; the persona-identity plan's IF.5 owes its design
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
until that plan's IF.7a carries the answer back. Since that plan's Pass 3 the same holds for
question 13 (its question 22, in IF.2) and question 14 (a cell of its question 8's walk, in
IF.3). Old walk items P1-4 and P1-7 are that plan's
questions 4 and 12.

1. **Which plan is "identity flows from the persona"?** M3.1 was gated on that plan existing as
   a DRAFT when the family had ten plans and none of them was it. **ANSWERED 2026-12-21 (walk
   item P1-3), the owner's word:** "8". Option 8 was to write it as its own plan now, design
   only. It is written: discovery `alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md`,
   a DRAFT with Pass 1 done, tasks IF.1 to IF.8 and discovery IF.D1 to IF.D3, twenty design
   questions with their own walk when this was answered (twenty-two since its Pass 3). The ledger's reading: M3.1 "stays gated on its walked draft".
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
   **Narrowed 2026-12-22 by the spec.** The spec's add-a-device path is the second reading:
   an existing device attests the new one ("Adding a device or a client is the deliberate,
   high-trust act, for example scanning a code, that the principal then attests", P2:194),
   and the new leaf "must prove cryptographic descent from the persona's rooting key"
   (P2:768). The backup is the spec's answer to losing every device (P2:1164), not its way
   to add one; the same line says recovery "never re-materializes the whole authority as a
   single stealable point", which is the cost to weigh against the first reading. The spec
   does not say in so many words that a root may never be copied to a second device, and
   the two alignment reports differed on how firmly it rules that out; this plan records
   both and does not settle it. What is left with the owner: where the root rests between
   attestations (on one device, on each, or split among them), and whether the "reassemble
   from k of the persona's own nodes" shape is wanted (P2:1166).
   **PHASE-GATED (M3.1c, M3.5b, M3.9)**; M3.1a and M3.1b do not depend on it. (The tag was
   written BLOCKING "for M3.1c onward", which is this file's PHASE-GATED; agent decision 12.)
5. **Who owns the one card's format?** The 2026-09-08 decision is one card for calling and chat.
   The calling half is the connect contract's; the social app deliberately does not speak that
   contract (`ports/transport-iroh/src/pairing.rs:7-12`). M3.2a as written builds the envelope
   and the chat section in croft and leaves the calling section to the one-stream plan's R6.
   Whether the envelope itself belongs in connect's contract is undecided. The same question as
   the persona-identity plan's question 11 (IF.3); walked there. Open. **PHASE-GATED (M3.2a).**
6. **What makes an invitation stale?** The table refused a package that is "replayed or
   expired", and the plan deferred expiry and replay policy to a plan that did not exist. The
   fifth row cannot be built or tested without a definition. The same question as the
   persona-identity plan's question 9 (IF.3). **ANSWERED BY CITATION 2026-12-22 (spec
   alignment; the owner was told of it that day).** An invitation works once and has no
   lifetime by any clock. It is "a key-bound, single-use invitation artifact" (P2:1802).
   "Invite lifecycle unifies with liveness rather than adding an expiry system: a
   committed-but-unredeemed invite is a never-active leaf, expired by the ordinary
   liveness-window machinery", and "any lapse is denominated in epochs or governance
   generations, never wall-clock" (P2:1813). A design that "Denominates any
   admission-relevant lifetime in wall-clock time" is disqualified (P2:1827). So an
   invitation is stale in two cases only, replayed or lapsed, both read from stored state
   (M3.7). No time limit, and no count of uses, is offered; offering a count would be a
   departure from the spec and would go through the messaging-spec-proposals plan. One
   thing is left with the owner, and it does not gate the build: confirming Croft's
   declared dial, "ordinary liveness window (no faster lapse)" (profile:127). **PHASE-GATED
   (M3.7a)** for that confirmation only.
7. **Which key signs an invitation?** The root, which keeps the root in daily use on a phone, or
   the client credential, whose descent a reader can check. The same question as the
   persona-identity plan's question 8 (IF.3); walked there. **Narrowed 2026-12-22 by the
   spec.** The inviting client signs with its own key: "an assertion is authored and signed
   per client ... The client-to-principal binding is a credential, not key-sharing"
   (P2:192). A reader accepts that the client speaks for the persona because "the principal
   signs each client's credential, and a verifier accepts 'this client is principal P' by
   validating that credential chain" (P2:194); true-up decision 13, "the root signs each
   client credential" (TU:94); membership is "by signed credential" (P2:184) and the profile
   pins the "bare-signature credential" (profile:139). The root's one job is certifying
   clients. What is left with the owner: whether a root signature is added to an invitation
   beyond what the spec requires. A change of credential format would be a wire row on the
   profile. Open for that point. **PHASE-GATED (M3.7a).**
8. **Are the 24 words in v0.2.0?** M3.5f is optional in the task's own text and is not in the
   release's gates. Pass 3 found that a yes adds work no part holds: M3.5f builds the
   encoding and the FFI call, and the screen that shows the words (no screenshot, no
   clipboard) has no part. So the answer decides whether a part is added before the
   release. Proposed tag, for that reason: **PHASE-GATED (M3.5f, M3.6)** (was ADVISORY).
   Open.
9. **Does v0.2.0 ship without a way to revoke one device?** Revoking a stolen phone's credential
   is out of scope here by parent decision 32. The 2026-09-08 rule says not to offer a capability
   that cannot be taken back, "or say plainly that it cannot". v0.2.0 would add devices to a
   persona with no revocation. Options: ship and say so on the screen and in the release note;
   or hold the ring (M3.9) out of the release until revocation is planned. The same question as
   the persona-identity plan's question 5 (IF.2); walked there. **Narrowed 2026-12-22 by the
   spec: the mechanism exists, and only the release timing is the owner's.** "the lost
   client is revoked by ordinary two-phase expulsion" (P2:1164), under a threshold "counted
   by distinct persona (by lineage), never by client: the default is 1-of-any" (P2:428), so
   the persona removes its own lost client from each group as one act under that group's
   rule and is itself untouched. The device-Group keeps "the ongoing ability to cut *future*
   convergence" (P2:768), and any default delegation "MUST be revocable" (P1:479), which
   stands beside the choice to ship devices first. The word is "revoked", never "banned": a
   ban covers the whole lineage ("Bans are lineage-scoped and cover all of a lineage's
   clients", P2:2022) and "a self-authored *ban* is malformed" (P2:1327). The spec has no
   removal kind scoped to one client; filing that is the messaging-spec-proposals plan's,
   not a task here. Open for the timing. **PHASE-GATED (M3.6).**
10. **Does v0.2.0 wait on the parked social-graph plan?** The social-app plan's A4 depended on
    the connections plan being walked and accepted, for the people view, and M3.3c, M3.5d and
    M3.6 here depend on A4, so the release waited on a plan that is PARKED. **ANSWERED
    2026-12-21 (walk item P1-2), the owner's words:** "I think 5 and that includes 4
    potentially?". Option 5 was a new people plan that owns the paired-person facts and rules,
    with the connections plan left PARKED as the calling-side rule; "includes 4" is read in the
    ledger as: the people plan is written so that an atproto follow can become a second kind of
    connection in the same graph later. So v0.2.0 does not wait on a parked plan. It waits on
    A4, whose people part waits on the people plan's PP.2b, which waits on M3.4a here. The
    people plan has its own open questions (its 3, 4 and 9 gate PP.2) and they are walked there.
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
    statement from a client or the root, IF.7a files a stub here and this plan's session
    writes the build task.
    **ADVISORY** for this plan.
13. **What does a restore give back inside a group?** The Pass 2 BLOCKER (lens A). Facts: the
    Problem Statement says a lost phone loses everything. A restored client is a new leaf and
    does not hold the live message keys from before it rejoined, so in this version it opens
    nothing sealed before then (parent decision 32; the spec intends the same persona to read
    its earlier history by another route, which is not built: M3.5). To be in a group again
    in this code, a
    member of that group must add the new leaf, which needs the new client's key package to
    reach that member and that member to commit the Add. That is the state of the code and
    not the spec's design (corrected at the alignment pass, 2026-12-22): the spec makes
    return the member's own right, "a member's right to return must not depend on an active
    member paying for it" (P2:1803), and Croft's profile declares the token door, issued at
    join, with "self-service (returner fires its own external commit)" (profile:123-128);
    the token is bound to the lineage because "a device binding would break the legitimate
    new-device return" (P2:2219). The token that path needs is not minted by this code
    (M3.7a) and the archive does not carry one (M3.5). No task in the family builds this: the
    archive holds the root, mappings and pairing records; a pairing record holds no address
    (M3.4a); peers are found only from a code a person carries (croft `CLAUDE.md`); and the
    parent says "ordinary commits have no carriage in the client at all" (parent, Problem
    Statement). The restore run as first written exported from a phone that kept running, so
    the lost-phone case was never run. Options: (a) v0.2.0 restores the persona and the people
    only; each group is entered again by a fresh invitation from a member; the screen and the
    release note say so; M3.5's Success and the Exit are narrowed to that. Worded honestly
    since 2026-12-22, option (a) is "declare door C on the profile" in place of the declared
    door B: "(C) invite ... surrenders self-service" (P2:2241), which is a change to a
    profile row and is said as one. (b) Getting back
    into groups is part of v0.2.0; its design belongs to the persona-identity plan's IF.2,
    whose Goal names "a restored one" (its question 6 covers a lost root); the build tasks are
    written here, from the stub IF.7a files, before M3.5b, and the archive
    may have to carry how to reach each person, which changes M3.4a's record. The mechanism is
    not designed in this plan. When this question was written no question of that plan asked
    it. Since that plan's Pass 3 it is its question 22, with these two options in the same
    words, walked once in IF.2 after its question 6; it is not put a second time from this
    plan, and IF.7a carries the answer back here (that plan's agent decision 18). Open. **PHASE-GATED (M3.4a, M3.5b, M3.5d, M3.6).** It is the
    review's BLOCKER and is tagged PHASE-GATED because this file keeps BLOCKING for "before any
    task starts" and M3.1 to M3.3 do not depend on the answer (the reasoning of agent decision
    12).
14. **Which key signs the card's chat section?** The root itself, or the client credential
    whose descent a reader checks. A root signature over a dial card needs the root each time a
    code is shown, because the card carries addresses; if the root stays on the first device
    (one option of the persona-identity plan's question 4), a second phone could not show a
    card at all. The persona-identity plan's IF.3 table has the row "the card's chat section"
    with its signer not yet filled, and its question 1 (is the root in daily use) bounds the
    answer. Since that plan's Pass 3 it is asked by name, as a cell of its question 8's walk
    (IF.3), in its own message. Walked there. **Narrowed 2026-12-22 by the spec**, on the
    same lines as open question 7: the client that shows the card signs its chat section
    with its own key, and a reader traces that key to the root through the root-signed
    credential (P2:192, P2:194; TU:94). So a second phone can show a card whether or not it
    holds the root. What is left with the owner: whether a root signature is added beyond
    that, and whether a "primary device" mark enters the spec (that plan's question 13).
    Open for those points. **PHASE-GATED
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
17. **Is there a rule for the archive's passphrase beyond "not empty"?** (Added in Pass 3.)
    The archive holds the root, and its only protection is the passphrase a person types on
    a phone. M3.5a refuses an empty one, because that would not be ciphertext in any useful
    sense. Anything more is product behaviour: a minimum length, a strength meter, a
    generated passphrase offered, or no rule and a plain warning. Each changes what a person
    sees at backup, and a rule that is too strict means people skip the backup. Open.
    **PHASE-GATED (M3.5c)**: the screen state is where the rule is applied; the format in
    M3.5a is the same under every answer.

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
   core rules forbid a clock and the fourth fact can be passed in as a fact. Reworded at the
   spec alignment pass (2026-12-22): that fact is "still good", meaning not replayed and not
   lapsed, and the session reads it from stored state (its redeemed invitations, and the
   seat in the folded record). It is never a freshness the shell computes from a clock: an
   invitation has no wall-clock lifetime (P2:1813, P2:1827).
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
    format arrives later as a new format version. Said against the true-up (spec alignment,
    2026-12-22): true-up decision 42 says "the archive carries the root and the signed
    identity mappings" (TU:123). v0.2.0 meets the first half and carries the second as a
    section with no entries, because no mapping exists yet; that is declared in the release
    note and is not a claim that mappings are backed up. What else the archive does not
    hold is listed in M3.5.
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
26. Decided by agent (Pass 3): M3.2a, M3.2b and M3.2c land as one pull request of three
    commits with `make gate` required at its head, because the plan's own text has the FFI
    round-trip pin red after the first and two Kotlin tests red after the second, so none
    passes the gate alone. The other way (the card beside the old blob, and a removal part)
    is a restructure and is the main session's or the owner's to choose.
27. Decided by agent (Pass 3): the custody ADR is the first commit of M3.5a's pull request and
    a fourth write-set entry, because a design record should exist before the code that
    follows it and it holds no code; this replaces "the first commit of M3.5b's PR if it
    cannot ride".
28. Decided by agent (Pass 3): the same-root rule of a device-Group is passed to the key layer
    as an explicit argument and never inferred from a group's contents, because a rule that
    is inferred can be switched off by whoever shapes the contents. What marks a stored group
    as a device-Group stays the persona-identity plan's question 12.
29. Decided by agent (Pass 3): M3.1d adds a signed opener to the surface beside the bare one,
    which M3.1f removes, because three existing test files call the bare opener thirteen
    times and changing it in place would break M3.1d's three-file write-set (the reasoning
    of decision 15, one layer up).
30. Decided by agent (Pass 3): the fixture archive of M3.5e is committed, not generated in the
    test, because its purpose is bytes an old version wrote; a scanner allowlist entry is
    added only if the scanner flags it.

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

### Pass 3: Quality Gates — 2026-12-21

Run by a fresh agent (general-purpose, model fable) that did not write the plan; edits re-checked and committed by the main session.

Deliverable: a person holds a persona root that signs each client, pairs by camera with a
card that proves descent, keeps a passphrase-sealed archive that brings the persona and its
pairings back, and gets invitations decided by a five-row table; observed as
`croft-social-v0.2.0` installed from the release page on both phones, pairing by camera, with
a Welcome from a host that does not descend refused through `Session::accept_invite`.
Spot-check: croft `origin/main` `a5a154f`, worktree HEAD `1c34eac` (nine files changed since
`a5a154f`, all under `plans/`); discovery `origin/main` `1c3be6b`, worktree HEAD `2e7dbea`.
Lines re-opened and found as cited: `identity.rs:38, 54, 59-64, 109`; `lib.rs:84, 119, 240,
253, 363, 435, 452, 560`; `session.rs:127, 138, 595, 705, 898, 907, 980, 1014`;
`link.rs:148, 269`; `link_pins.rs:83`; `Makefile:73-77`; `ci.yml:44-62, 84-119`;
`SocialActivity.kt:157-161`; `SocialSurface.kt:58-59`; `build.gradle.kts:36`. The pinned
toolchain resolves (`rustup which cargo` → `1.97.1-aarch64-apple-darwin`).

**TDD ordering:**
- No part said "written first". A rule for every part now does (rule 1 under Tasks), and each
  part that names tests says they are written and watched failing before its production
  change.
- Named behaviours and edges added where a part had one happy-path test: M3.1a (nine
  credential cases), M3.1b (a forged leaf first, middle and last; descent against lineage;
  the host; the commit), M3.1c, M3.1d, M3.2a (older and newer versions, section edges, the
  length edge), M3.2b, M3.2c, M3.3b, M3.4a, M3.4c, M3.5a (passphrase, truncation, bit flips,
  KDF settings floor and ceiling), M3.5b, M3.5c, M3.5f, M3.7a, M3.7b, M3.7c.
- Verification through the entry point: M3.1a, M3.1b, M3.2a, M3.4a and M3.5a verify a crate
  alone by design; each now says its checkbox stays open until the named pin through the
  session or the surface is green (rule 5). That is what stops M3.1c or M3.4c being skipped.
- M3.1f's verification grep could never have returned nothing: `Session::open\(` also matches
  the calling side's `CallSession::open` (14 lines). Replaced with a bounded pattern; 34
  lines today.
- M3.1d as written changed the surface's opener in place, which three existing test files
  call thirteen times; it now adds a signed opener beside it (agent decision 29).
- M3.2a, M3.2b and M3.2c cannot each pass `make gate`; the "merge as one PR if" hedge is
  replaced by a decision (agent decision 26) and a restructure candidate is reported.

**Tests that can fail:**
- Every test that proves an absence now has a control that must be found (rule 2): the
  root's `Debug` and error strings (M3.1a), log lines (M3.1c, M3.1d, M3.5b, M3.5c, M3.5f),
  files on disk (M3.1d, M3.5a, M3.5b), the export (M3.4b), logcat on hardware (M3.3c, M3.5d).
  "Never mints silently" has a failing wrapper, a working wrapper and a first launch.
- Expected values from outside the code: hand-made signatures in M3.1a, a published argon2id
  vector in M3.5a, the BIP39 vectors in M3.5f, a literal thirty-two-row table in M3.7b
  (counted: the table covers all sixteen fact combinations exactly once), the version 2 blob
  as literal bytes in M3.2a.
- Sets, not counts: pairing records (M3.4a, M3.5b, M3.5d), the card's sections (M3.2c).
- Enforcement watched refusing through what runs it: the `key-custody` CI arms on a pushed
  pull request (M3.5a, was missing), the matrix row (M3.1b, M3.7d), alongside M3.7e which
  already had it.
- Mutation steps added: M3.1b, M3.2a, and again after M3.1f; M3.1a, M3.5a and M3.7b had one.
- Dry-run, read-only, 2026-12-21: `grep -rnE 'credential_principal|Session::open\(' core ports ffi bin`
  → 48 lines (so "returns nothing" was unreachable; see above);
  `grep -n allowBackup android/social/src/main/AndroidManifest.xml` → 0;
  `grep -cE 'name = "(argon2|bip39|qrcode)"' Cargo.lock` → 0;
  `grep -n pairing core/social-tree-core/WIRE-REGISTER.md` → 0; `ls core/*/clippy.toml` →
  `call-core`, `social-tree-core`; `grep -n versionName android/social/build.gradle.kts` →
  `:36`, `0.1.0`; the V28 greps, which found the gap now in V31. Not run, because they build
  or need a device: every `cargo test`, `cargo clippy`, `cargo mutants`, `make gate`,
  `make bindings`, `./gradlew`, `adb`.

**Observability:**
- A logging rule for every part (rule 4), following the patterns already in
  `ffi/src/session.rs` and `SocialActivity.kt`, and a Logging line in M3.1a to M3.1d, M3.2a,
  M3.2b, M3.3b, M3.4a, M3.5a to M3.5c, M3.5f, M3.7a, M3.7c. A secret is never a log field;
  public keys, counts, versions and reason classes are.
- Device runs save each client's log and record its path, a location only.

**Debugging readiness:**
- One pull request and one Execution Log entry per lettered part, with the gate result and
  the triaged mutation survivors (rule 5). M3.1f is six commits, each green alone.
- M3.6 gains its phase states and is done only at observed.

**Validation calibration:**
- Tiers are as declared and fit their scope. Added: mutation to M3.1b and M3.2a; the two
  red-run links to M3.5a; the pull-request red run to M3.7d. M3.6 already had the dry-run tag
  first and the asset read back.
- The two-constructor interval: nothing ships with both paths if no social release is cut
  between M3.1d and M3.1f; M3.6 says so and names where it is checked.

**Concurrency honesty:**
- Map confirmed; sequential plan. Candidates not applied: M3.7e depends on nothing but D10 and
  could run beside M3.1; it and M3.5a both edit `ci.yml`, so they could not run beside each
  other.

**Discovery (if Phase 0 exists):**
- Every task has a disposition. D7's read half resolved now (V30); its remainder is the
  delivery-engine plan's D10 answer. D3's prior-art check resolved now (V32). The grep
  M3.1f left to its start was run now (V31) and turned into six listed steps.
- Not resolvable by reading today: D1's build, D2 (needs a host code from a JVM run), D3's
  comparison, D5 (the persona-identity plan's IF.D2), D6 (phones).
- Added: D8 (what uniffi copies of a secret can be wiped; before M3.1c), D9 (how a test stops
  an import partway; before M3.5b), D10 (is `chat-core` lint-clean today; before M3.7e).
- "Per D4": D4's probe gained four questions and now lists each waiting part with what it
  needs. Each deferral is a question the merged code answers by reading, so each is
  specific; none is answerable today. Rule 6 says those parts do not start until their
  fields are replaced and the gates re-read.
- Ready, once the walk or discovery each names has ended (fields complete, gates answered):
  M3.7e, M3.1a, M3.1b, M3.1c, M3.1f, M3.2a, M3.2b, M3.4a, M3.5a, M3.5b, M3.7b, M3.7c, M3.7d,
  M3.3c, M3.5d, M3.6, M3.10; M3.5f for its Rust half.
- Not ready, fields still unnamed until D4: M3.1d, M3.1e, M3.2c, M3.3a, M3.3b, M3.4b, M3.4c,
  M3.5c, M3.5e. Not ready until an owner answer brings the fields: M3.7a (open questions 6
  and 7), M3.9 (open question 4).

**Coherence:**
- The plan still solves its Problem Statement, with one stated exception it already carried:
  "a lost phone loses everything" is answered for the persona and the pairings and not for
  group membership (open question 13). No scope beyond the deliverable was found.
- Hedges settled: M3.1f's "fresh grep" (run; V31); M3.2b's "merge as one PR if" (decision
  26); M3.5a's ADR "if it cannot ride" (decision 27); M3.5e's "allowlisted or generated"
  (decision 30); M3.1e's "may need to split" and M3.3b's "otherwise this part splits" (each
  now decided by a named discovery result); M3.7e's "or the part splits" (D10); M3.5c's
  text-field question (D4).
- Superseded text replaced: M3.5b's call chain ended at the bare `Session::open`; V28's
  Kotlin count; M3.1f's Risk about two test files, which were read and build no persona.
- Secret material, per part: M3.1a, M3.1c, M3.1d, M3.5a, M3.5b, M3.5c and M3.5f each name the
  holder and the three tests (never logged, not on disk in the clear, wiped). Two honest
  limits are now written and not papered over: nothing can wipe a JVM `String` or the copies
  uniffi makes (D8 decides what may be claimed), and the MLS store's key pairs stay in the
  clear in the app-private store (V25, already stated).
- M3.5f builds no screen, and none of its requirements (no screenshot, no clipboard) has a
  part; open question 8's answer decides whether one is added. Its tag is proposed
  PHASE-GATED.
- Carried from the ledger: M3.6 reads the people plan's question 9 before the release note;
  M3.9 names the social-app plan's question on the second-device screen.

**Documentation impact:**
- Each listed document has a task that updates it in the part that makes it stale. Added:
  the custody ADR (M3.5a), `.gitleaks-extra.toml` if needed (M3.5e), `chat-core`'s
  `clippy.toml` (M3.7e). No "docs phase" at the end; M3.10 files deferred work only.

**Needs the main session or the owner (not done here):**
- A restructure candidate: the card added beside the old blob with a removal part, in place
  of decision 26's single pull request.
- A part for the Kotlin side of the 24 words, if open question 8 is yes.
- Build parts for adding a second device, when open question 4 is answered (M3.9).

**Owner questions open:** none BLOCKING. PHASE-GATED, with the task each gates: 2 (M3.1c),
3 (M3.1a, only if D1 says no), 4 (M3.1c, M3.5b, M3.9), 5 (M3.2a), 6 and 7 (M3.7a), 8
(M3.5f, M3.6; proposed in this pass), 9 (M3.6), 11 (M3.5d), 13 (M3.4a, M3.5b, M3.5d, M3.6),
14 (M3.2b), 15 (M3.5b, M3.5c), 16 (M3.1d), 17 (M3.5c; new in this pass). ADVISORY: 12.
Agent decisions 26 to 30 are this pass's and await override.

**Confirmed ready:** yes, to start, and only at its start: once the parent is ACCEPTED,
Phase 0 (D1's build, D2, D3, D8, D10) and M3.7e may begin. Every other build part waits on
the walk or discovery it names, and the eleven parts listed above as not ready are not
confirmed by this pass: each is re-gated when its fields are written.

### Pass 3: Quality Gates, cross-plan reconcile — 2026-12-22

Run by a fresh agent with no part in writing this plan. Sources: the worktree ledger
(`ROADMAP-DECISIONS.md`: every "for other plans" bullet, "Pass 2, carried items for other
plans", "State: ALL THREE PASSES DONE"), and the newest Review Log entry of each sibling plan
as it stood on disk on 2026-12-22 (the persona-identity, people, release-path and
spec-proposals plans already carried their own reconcile entry; the others their Pass 3
entry). Only this file was edited. No design question was answered and no task id changed.

**Found:**
- From the persona-identity plan's Pass 3 and its reconcile entry, five items for this plan,
  all still true of this file: open questions 13 and 14 said no question there asks them
  (they are its question 22, in IF.2, and a cell of its question 8's walk, in IF.3);
  Documentation Impact said its IF.1 creates the design note (IF.4 does); the out-of-scope
  paragraph said IF.7a adds a build task here "with full fields" (IF.7 files a stub and the
  consuming plan's session writes the task); the gates name walks where that plan gates a
  consumer on an answer id; open question 1 said that plan has twenty design questions (it
  has twenty-two).
- That plan's reconcile entry also records a disagreement on who walks open question 13:
  this file's Next pass listed it as this plan's own to walk. This file's own text settles
  it: question 13 sent the design there on the stated ground that "no question there asks
  this one yet", and that ground is gone, since its question 22 asks it with the same two
  options and carries the answer back by IF.7a. So it is walked there, once. The main
  session may rule otherwise; nothing is asked twice in either case.
- The delivery-engine plan answered its D10 in its Pass 3 (an agent decision, open to
  override): a social matrix, `docs/ENFORCEMENT-SCENARIOS-social.md`, and one walker,
  `ffi/tests/enforcement_matrix.rs`, with pins relative to `ffi/`, both created by its
  M1.9c-ii. This file still described D10 as unanswered and named the calling matrix for
  its chat rows.
- Sibling tasks this file cites by a whole id that are now lettered parts: the
  delivery-engine plan's M1.7 (the export is M1.7a), M1.13 (the entry point is M1.13c), M2.7
  (the removed-peers store is M2.7a, the matrix row M2.7b); the test-rig plan's M2.2 (the
  binary is M2.2a) and MH.6 (the library and its check are MH.6a).
- The people plan's open question 9 is BLOCKING for its PP.2a and PP.2b; open question 10
  here said only its 3 and 4 gate PP.2.
- Branch protection (the owner's answer of 2026-12-22, recorded as the release-path plan's
  Q3 and V34): this file asks no question about it and has no "nothing stops the merge"
  wording (`grep -n -i 'branch protection\|nothing stops\|cannot merge'`, 0 hits before this
  entry). Its Gates line listed the CI jobs without saying which bind.

**Changed:**
- Open question 13: walked as the persona-identity plan's question 22 (IF.2), once; its tag
  and the tasks it gates are unchanged. The Open Questions preamble, M3.4a's Depends-on, the
  Delivery shape calendar line (IF.2 before M3.4a) and Next pass say the same.
- Open question 14 and M3.2b's Depends-on: asked as a cell of that plan's question 8's walk.
- Documentation Impact: IF.4 creates the note. The out-of-scope paragraph, open questions 12
  and 13 and M3.9's Readiness: IF.7a files a stub; this plan's session writes the task.
- M3.1's gate note: a gate here is met by the named question's answer, as that plan's
  Delivery shape says; no answer id exists yet, so none is cited, and IF.7a writes them.
- Open question 1: twenty questions when answered, twenty-two now. Open question 10: the
  people plan's 3, 4 and 9 gate PP.2.
- D7: D10's answer recorded as read; the file and walker a chat row uses; and the one point
  it leaves for this plan (M3.1b's pin is outside `ffi/`), not chosen here. Documentation
  Impact and Next pass point at it.
- Cited ids: M1.7a, M1.13c, M2.7a, M2.7b, M2.2a and MH.6a where one part does the thing
  (D4, D7, M3.4a, M3.4b). Whole-task cites that mean the whole task are kept (M1.13 and M2.2
  in M3.5d and M3.9, M2.7 in V20 and M3.6, M1.9 in M3.9).
- Delivery shape, Gates: the three required checks and the advisory ones, citing the
  release-path plan.
- Status line and Next pass (open question 13's walker; the newest log entry; D10).

**Confirmed (already agreeing, no edit):**
- Ledger items: a primary device is named (open question 12, M3.9, the out-of-scope
  paragraph); M3.6 uses the dry-run tag form `croft-social-dry-v<versionName>-rc.<N>`; the
  four device tags are bare (a grep for the tag finds four lines, none in a code span);
  agent decision 2 meets the people plan's open question 9 in M3.6's Risks; M3.9 names the
  social-app plan's open question on the second-device screen (its question 8, still under
  that number); agent decisions 14 and 22 put D1's build before the IF.3 walk, which that
  plan needs only for its question 10; no cite of the delivery-engine plan's M2.6 here, so
  its split into M2.6a to M2.6c touches nothing; "MR's results file" does not appear.
- The helpers plan's item on the wire register (a row if its D1 changes the pairing code) is
  that plan's M5.1g to make; M3.2a's row for versions 2 and 3 stands.
- Every gate the persona-identity plan's questions name for a task here is in that task's
  Depends-on: questions 1 (M3.1a, M3.1d), 2 (M3.1d, M3.5a), 3 (M3.1d), 4 (M3.1c, M3.5b,
  M3.9), 5 (M3.6), 6 (M3.5d), 7 (M3.1c), 8 (M3.7a, M3.2b), 9 (M3.7a, M3.7b), 10 (M3.1a), 11
  (M3.2a), 22 (M3.4a, M3.5b, M3.5d, M3.6).
- Every sibling id cited outside the Review Log exists in its plan under that id today, by
  grep for the heading: delivery-engine D10, M1.7a, M1.8, M1.9, M1.13, M1.13c, M2.7, M2.7a,
  M2.7b; test-rig M2.2, M2.2a, MH.5, MH.6a; release-path M0.5, M0.5d, M0.5h and checklist
  items 5 and 9; people PP.1b, PP.2a, PP.2b and its open questions 3 and 9; social-app A1 to
  A4 and its open question 8; persona-identity IF.1 to IF.5, IF.7a, IF.D2, IF.D3 and
  questions 1 to 14 and 22; the parent's M0.6 and M0.7.
- Quality gates re-checked on the changed lines. Dependencies are still acyclic: the one
  dependency made explicit is IF.2 before M3.4a, which open question 13 already implied, and
  nothing in the persona-identity plan waits on a task here except its question 10 on D1's
  build, which waits on nothing of that plan. Write-sets are still within three files: no
  write-set line changed; D7's note says M3.1b's and M3.7d's are restated when the pin's
  home is settled, with the same number of files. Nothing here depends on moved work.
- Verdict unchanged: ready to start at Phase 0 and M3.7e once the parent is ACCEPTED; no
  owner question is BLOCKING.

**Not applied, and why:**
- Where M3.1b's descent row is pinned under D10's answer (M3.1c's session test, or a path
  out of `ffi/`): an engineering choice that depends on the walker as merged and on whether
  the owner overrides D10; left to D7.
- The restructure candidates of the Pass 3 entry are untouched.

### Spec alignment pass — 2026-12-22

Applied from `ALIGNMENT-ITEMS.md` (the worktree root), one line per item. Every spec line
cited was opened and the quoted words found there. No task id changed and no task was added,
merged or removed.

- AL-4: M3.4a declares the pairing time as a clock use (this device's own clock, context
  only, never sent, an input to no decision), hands its row to the messaging-spec-proposals
  plan's M0.4, and gains the test `a_pairing_time_changes_nothing_the_session_accepts` and a
  grep in its Verification.
- AL-17 and Minor 12: M3.7 row four reads "from a person you have not paired with" in place
  of "unvouched"; a note under the table says no row implies the system verified anyone.
- AL-22, option (a): M3.2 says each showing of the card carries a new key package and a
  second use of one showing is refused with words; M3.2b gains two named tests and its
  Done-when names them.
- AL-23: M3.7's fourth column is "still good" (not replayed, not lapsed), row five's
  "expired" is gone, and the note under the table gives the two cases and where each is
  read. M3.7b no longer takes a "fresh" fact a shell computed, and its Verification greps
  the module for any word for time. M3.7c gains three tests (replayed, lapsed, no clock
  value changes an outcome). Agent decision 5 reworded. Open question 6 marked answered by
  citation (P2:1802, P2:1813, P2:1827), with the declared dial (profile:127) left for the
  owner to confirm. Reasoning, M3.7's lead, M3.10 and the out-of-scope paragraph updated to
  match. No time limit on an invitation or on admission remains offered anywhere in this
  plan, and no shell clock decides admission.
- AL-24: M3.7 row two says accepting redeems an admission already decided and committed;
  the note says rows three and four can lapse while held; M3.7c gains the test that
  accepting authors no proposal.
- AL-25: open questions 7 and 14 narrowed (the client signs; the root certifies clients);
  M3.2's lead and M3.7a's Changes carry the same answer. Left with the owner: an added root
  signature, and the primary-device mark.
- AL-26: M3.7a states how the package relates to A1, to the invitation fact and to the
  admission fact, and that the at-join token is not minted here; D4 is to read which code
  emits the facts; M3.7c gains the admission-fact test, or the declared gap against the
  parent's E163.
- AL-27: M3.5's lead, M3.5b's wiring test and Done-when, M3.5c's limit sentence and open
  question 13 now say the live-plane keys are not restored and that reading earlier
  history is intended by the spec and not built here. "Can never open" is kept only where
  the lead quotes the first draft.
- AL-28: open question 4 narrowed (attestation is the spec's add-a-device path; the backup
  is for losing every device), with the two reports' difference in strength recorded and
  not settled; M3.9 says the task the answer adds is expected to be an attest exchange.
- AL-29: open question 9 narrowed (two-phase expulsion of the lost client, counted by
  persona; "revoked", not "banned"); release timing stays the owner's.
- AL-30: open question 13 and M3.5's lead say that return is the member's own right and
  that "a member must add the new client" is this code's state, not the design; option (a)
  is worded as declaring door C on the profile.
- AL-31: M3.1 says the device-Group is an ordinary Group with lineage-restricted admission
  by default, that no ring is recorded as its own fact, and that a ring before M3.1 is the
  interim non-conformance of TU:93.
- AL-32 (decided by the owner 2026-12-22, after this pass began: "root key is the identity,
  DID is an address"; true-up decision 13, TU:94, stands, and P2:510's wording is being
  corrected through the messaging-spec-proposals plan). M3.1 and M3.1c call `PrincipalId` =
  root public key "this version's realization", file its mapping to the spec's lineage
  identifier with the persona-identity plan, and state that the root key is the identity
  and a DID an address; the HAVE line on the shipped OAuth proof and the published-record
  line under the Exit say the same.
- AL-36 and Minor 13: M3.5 lists what the archive holds and does not hold; agent decision
  17 is said against TU:123; M3.5b gains the pin
  `the_archive_holds_the_root_the_records_and_an_empty_mappings_section_and_nothing_else`.

Nothing is awaiting the owner. The five items first held were decided on 2026-12-22
(`grounding/align-apply/ADDENDUM.md` in the worktree). AL-32 is applied above. AL-5 (seal
late, then never again), AL-42 and AL-43 (personal inboxes only; the outer seal built
first) and AL-44 (the relay as fallback carriage for chat, behind a stub admission) name
no task of this plan and change no line of it: no task here holds, seals or re-seals a
message, runs a helper, or touches relay admission. M3.5b's pin that a message sealed
before an import does not open on the restored client is unaffected by AL-5, since it is
about which keys a restored client holds and not about when a message is sealed.

Not applied, and why: AL-52's labelling of loopback results does not name this plan, so
M3.1's "`Verified` at loopback grade (rung A)" was left as it reads; it is reported to the main
session. AL-23's parent-side edit (row 32) and AL-26's line in the parent's backlog row E163
and on the profile are other files' edits.

## Execution Log

Empty. Nothing is started.

## Next pass

Paste into a fresh session, after the parent plan is ACCEPTED:

`/phase-plan execute /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-identity-and-pairing.md`

- **Plan:** `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-identity-and-pairing.md`
- **Base:** croft `origin/main` `a5a154f`, plans branch HEAD `1c34eac` at Pass 3 (re-check:
  `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft rev-parse origin/main`);
  discovery `origin/main` `1c3be6b`. Open pull requests croft 39 and discovery 89 carry the
  family, which is twelve plans. Every line cite in Verified Assumptions is re-read against
  the base on the day execution starts; the delivery engine and the social-app rebuild land
  first and will have moved them.
- **Branch and worktree:** the plan file lives on `claude/drystone-apply`,
  `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft`. The build gets its own:
  `worktrees/identity-and-pairing/croft`, branch `claude/identity-and-pairing` (§ Delivery
  shape); one pull request per lettered part, except M3.2a to M3.2c, which are one (agent
  decision 26).
- **Pass file:** `skills/phase-plan/execute.md`. The Review Log's newest entry is
  `Pass 3: Quality Gates, cross-plan reconcile — 2026-12-22`.
- **Standing commit OK:** none recorded for this plan. Push and open a PR without asking; ask
  before merging.
- **Gate:** `make gate`, under the pinned toolchain
  (`PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"`).
- **Locked decisions:** parent decisions 9, 27, 30, 31, 32, 33, 39 and 50; the 2026-09-08 one
  card; true-up items 10, 12, 13 and 42; the walk's answers P1-1 ("12": building waits on the
  parent ACCEPTED), P1-2 (the people plan is the home of the graph) and P1-3 ("8": the
  persona-identity plan is design only and M3.1 is gated on its walked sections).
- **What must be true before the first task starts:**
  1. The parent plan is ACCEPTED (P1-1). Nothing here starts before that, discovery included.
  2. No BLOCKING question is open. Nothing else is needed for Phase 0 and M3.7e.
- **Order of the first tasks:**
  1. Phase 0, the parts that need no other plan: D1's build (before the persona-identity
     plan's IF.3 walk), D3, D8, D10; D2 once D1 has the proof's length.
  2. M3.7e (the purity lint for `chat-core`), after D10. It depends on no other task.
  3. Then wait: M3.1a needs the persona-identity plan's IF.1 WALKED and D1's results; M3.1b
     needs the delivery-engine plan's D10 answer for the matrix row (given in that plan's
     Pass 3: a social matrix and its walker, created by its M1.9c-ii; D7 here records it and
     what is left); M3.1c needs IF.2 WALKED
     (open questions 2 and 4) and D8. D6 needs the phones. D4 runs when the delivery engine
     reaches M2 and the test rig has exited.
  4. After that the order under Tasks holds: M3.1a, M3.1b, M3.1c, M3.1d, M3.1e, M3.1f, then
     M3.2, M3.3, M3.4, M3.5, M3.7, M3.9, M3.6, M3.10.
- **Not ready, and why (re-gate each when its fields are written; rule 6 under Tasks):**
  M3.1d, M3.1e, M3.2c, M3.3a, M3.3b, M3.4b, M3.4c, M3.5c and M3.5e wait on D4 for their file,
  test and command names. M3.7a waits on open questions 6 and 7 for its crate and signer.
  M3.9 waits on open question 4 for how a second device joins.
- **Open questions, all the owner's, none BLOCKING:** PHASE-GATED 2 (M3.1c), 3 (M3.1a, only if
  D1 says no), 4 (M3.1c, M3.5b, M3.9), 5 (M3.2a), 6 and 7 (M3.7a), 8 (M3.5f, M3.6), 9 (M3.6),
  11 (M3.5d), 13 (M3.4a, M3.5b, M3.5d, M3.6), 14 (M3.2b), 15 (M3.5b, M3.5c), 16 (M3.1d),
  17 (M3.5c). ADVISORY 12. Questions 2 to 7, 9, 11, 13 and 14 are walked in the
  persona-identity plan (13 as its question 22, 14 as a cell of its question 8) and arrive
  through its IF.7a; 8, 15, 16 and 17 are this plan's own to walk.
  Thirty agent decisions await override; 26 to 30 are Pass 3's.
- **For the main session before it commits this pass:** the restructure candidates in the
  Pass 3 entry (a removal part for the old pairing blob in place of decision 26; a Kotlin
  part for the 24 words if question 8 is yes; build parts for a second device after question
  4). None was applied.
- **Deliverable and done-when:** `croft-social-v0.2.0` installed from the release page on both
  phones, pairing by camera, a non-descendant host refused through `Session::accept_invite`,
  the archive round trip on the emulator, the ring on hardware; each Exit line with its A.9
  tag in M3.10's outcome summary, and this file's Status COMPLETE.
