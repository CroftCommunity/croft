# Identity and pairing — a persona root, signed clients, the one card, the archive, invitations

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. This is one plan of a family; it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestone M3.
**Waits on:** the delivery engine through M2; the application pass for the `DeviceId` rename. This plan is the client half of what the true-up calls "identity flows from the persona" (items 10, 12, 13, 42); the spec half is applied by the application pass in discovery.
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

### M3 — Pairing that asserts a persona

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** A persona root the user holds, client credentials it signs, a QR that carries the
assertion, a camera to read it, a protected archive, and the device-Group admitted by lineage.

**Grounding.**
- HAVE: `PairingBlob` v2 {dial card, key package, group id}, base32 + blake3 checksum, QR-shaped,
  pinned (`pairing.rs:62-71, 15-19, 282-287`; `pairing_pins.rs`); FFI `pairing_code` /
  `read_pairing_code`; `PairingPanel` typed text with the comment "a 569-character code is not
  something anyone should have to read aloud if a camera works" (`SocialScreen.kt:321-322`);
  `pairedPeer` in memory only. Credential = `BasicCredential(principal bytes)`; `joiner_lineage` is
  the asserted 32 bytes, no chain verified (`identity.rs:59-64`; `lib.rs:452-454`). Key storage
  pattern: `EncryptedSharedPreferences` + `MasterKey` (`IdentityStore.kt:17-23`). ADR-0003
  Decision 5 names `KeyCustody` as a future port. No BIP39 anywhere in croft; a discovery spike
  did a 24-word + XSalsa20-Poly1305 round trip (`drystone-reviews-and-experiments-log.md:151`).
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
  lineage, "more devices does not grant more rights" (l.431); device-Group admission is
  lineage-restricted at the credential-validation hook (§6.6.5:768, `Verified`); recovery backs up
  to "an air-gapped QR or printed sheet, a file export, or a blind encrypted-blob-vault", ciphertext
  only, memory-hard KDF, portable, restores "exactly the lost principal's authority and never more"
  (§7.3.9:1156-1170). Left to the implementation: root format, credential wire format, custody
  medium, archive format, KDF.
- PRACTICALS VS PROTOCOL: Android has no persona concept; the OS keystore protects a device key
  and cannot export it, so the root must be generated in software, wrapped by the OS key at rest,
  and exportable only through the archive. The spec's "principal signs each client's credential"
  needs a credential type openmls can validate at the hook: bare-signature today (profile l.94,
  139), so the descent proof rides in the credential identity bytes or an extension until the
  wire-freeze pin.

**Tasks.**
- [ ] **M3.1 Persona root and signed client credential.** *Probe:* RED-first in `keylayer-openmls`:
  root Ed25519 keypair in a `Zeroize` newtype; a client credential = client key + root signature
  over it; the credential-validation hook verifies descent; `PrincipalId` = root public key,
  `DeviceId` = client key. This carries out true-up items 10, 12, 13 and 42, which belong to the
  plan "identity flows from the persona". *Success:* a device-Group forms under
  lineage-restricted admission and rejects a non-descendant, on croft's stack; the FULL scenario
  library re-runs on signed credentials at T1 and T2 (plan decision 31); `Verified (rung A,
  loopback)`. *Gates:* the sibling plan exists as a DRAFT; the application pass for the DeviceId
  rename.
- [ ] **M3.2 The one card, with its chat section (plan decision 30).** *Probe:* the owner decided
  on 2026-09-08 "one card, with either capability omittable"
  (`croft/plans/2026-09-08-plan-one-stream-calling-and-chat.md:154-177`): one format, two
  optional sections, one encoder, one scanner, each section with its own version. Chat pairing
  is the chat section: root public key + root signature over (client key, dial card). The card
  says what it grants before it is shown. Refuse the old chat blob loudly; QR capacity measured.
  *Success:* pins for round trip, corruption, downgrade and section omission; the card fits one
  QR at the chosen ECC. *Gates:* M3.1.
- [ ] **M3.3 QR display and camera scan on Android.** *Probe:* the scanner dependency under
  SUPPLY-CHAIN rules; `CAMERA` permission; show-and-scan both ways; a JVM journey test.
  `[device: android x2]`. *Success:* two fresh installs pair by camera on the two phones.
  *Gates:* M3.2.
- [ ] **M3.4 The pairing as a human act, stored.** *Probe:* a `PairingRecord` in `local.rs`
  (renamed from the first draft's `Binding`, which collided with E120's binding as a fold fact
  and ADR-0002's connections module): whose root, which client, when (local clock), how (scan /
  typed / archive); shown on the contact; never folded. All three provenances are legitimate
  pairings (plan decision 39; owner: *"they are legit pairings all, even if they have additional
  context"*); provenance and date are shown as context, never used as a gate. *Success:* the
  record survives restart and is in the diagnostics export. *Gates:* M3.2.
- [ ] **M3.5 The protected archive (item 42, HIGH).** *Probe:* `KeyCustody` port around
  export/import: root + signed identity mappings + pairing records, sealed under a passphrase
  with a memory-hard KDF (argon2id), portable file; BIP39 as an optional encoding of the root
  only. Stated in the task and on the screen: a restored client is a new leaf and can never
  open anything sealed before it rejoined; it recovers history only by reconciliation from a
  ring sibling or a member (plan decision 32). *Success:* export on the Samsung, wipe an
  emulator, import, the device-Group re-admits the restored client and the ring converges by
  M1.13; the archive opens under a newer app version by the M1.8 migration test; `Verified (rung
  A; the restore target is an emulator, named)`. *Gates:* M3.1.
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
- [ ] **M3.9 The ring on hardware (plan decision 27).** *Probe:* no first-draft task formed a
  device-Group on a device. One phone plus `croft-peer` on the laptop as one persona; then both
  phones as one persona plus `croft-peer`. `[device: android x2]`. A desktop chat app is later
  work this rung moves onto when it exists (roadmap note, not a task here). *Success:* sent on
  one appears on all; a client held back catches up from a sibling; `Verified (rung A; clients
  named: which phones, plus a headless laptop peer without a phone's background limits)`.
  *Gates:* M3.1, M3.5.
- [ ] **M3.6 Release** `croft-social-v0.2.0`. *Gates:* M3.3, M3.5, M3.7, M3.9.

**Out of scope here, named for the identity plan (plan decision 32).** Revoking one client
credential (a stolen phone); persona root compromise or rotation; invite expiry and replay
policy; whether the root signs invites.

**What we expect to learn or settle.** Whether bare-signature credentials can carry a descent
proof the hook validates, or the wire-freeze needs a credential type. Whether a QR can carry the
card at a usable ECC. The archive format, which becomes the one thing a user must keep.

**Questions this milestone is expected to raise.** The published record (did:webvh mapping the
atproto DID to the root) is outside this plan; the identity plan owes it and connect's E161
depends on it. How much of the trust reasoning a screen must show for a person to decide well.

**Exit.** Pairing by camera with descent proven, `Verified (rung A, two named phones)`; archive
round trip `Verified (rung A, emulator restore target named)`; the ring on hardware per M3.9;
`croft-social-v0.2.0` published.
