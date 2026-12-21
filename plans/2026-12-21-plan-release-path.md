# The release path — signed social-app releases from CI, then the calling app

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. This is one plan of a family; it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestone M0 (task M0.5); every later release (`croft-social-v0.1.0` onward).
**Waits on:** the parent plan ACCEPTED (M0.6). Own worktree `worktrees/release-path/croft`, branch `claude/release-path`.
**Standing principle (first line of every milestone):** all with local authority, REQUIRING no
central authority or processing, BUT able to leverage it when desired.
**Evidence:** every Success and Exit states `tag (fidelity rung, stand-ins)` in the spec's A.9
terms (plan decision 23). **Paths:** paths are relative to this repository (croft) unless they start `alpha/` or `beta/`, which are in discovery; `§` and `P2:` cite the Drystone spec in discovery `beta/drystone-spec/`.

## Problem Statement

Nothing publishes the social app. No release workflow has ever existed, CI cannot build an APK
(no NDK cross-compile of `libcroft_ffi.so`), the `social` module has no release config, and
`.gitignore` does not cover keystore files. The published calling release v0.5.0 was signed by a
laptop debug keystore, while six documents say CI signed it, and an owner decision of 2026-09-28
("from CI with the key that signed v0.5.0") was made on that wrong fact.

## Approach

One new release key, kept in GitHub Actions secret storage with one offline backup held by the
owner, signs both apps. This plan's workflow signs the social app only, on its own tag pattern;
the calling app moves to the same key at the v0.6.0 cut with a planned uninstall on both phones.
The task is a checklist in which each skipped step is a refusal, and the refusals are watched
through the mechanism that runs them (a pushed tag), not a hand-run script.

## Reasoning

The owner chose this on 2026-12-21 with the fact corrected (parent plan decisions 18, 19; "a is
fine"; "make sure you use github secret storage"). A release every milestone forces signing,
versioning and changelog questions early, and installing from the release page is the honest
form of "two phones running the published build". Only two test phones carry the calling app
today, so a signer change will never be cheaper.

## Tasks

- [ ] **M0.5 The release path, as a checklist with refusals (plan decisions 18, 19).** Own
  worktree `worktrees/release-path/croft`, branch `claude/release-path`.
  *Facts:* the published v0.5.0 asset is `croft-call-0.5.0-rc.2-debug.apk`, signed by this
  laptop's Android debug keystore; CI never signed it. "CI-signed v0.5.0" is written in six
  places and wrong in all six (`ops/JOURNAL.md:844`,
  `ops/RUNBOOK-two-device-call-test.md:950,980,1221`, `TODO.md:21`,
  `CroftC/.claude/CLAUDE.md:75`). The triage queue's decision of 2026-09-28 ("from CI with the
  key that signed v0.5.0") is SUPERSEDED by the owner on 2026-12-21 with that premise corrected:
  one new release key signs both apps; this workflow signs the social app only; the calling app
  moves to the same key at the v0.6.0 cut with a planned uninstall on both phones.
  *Checklist, in order, each a refusal if skipped:*
  1. `.gitignore` rows for `*.jks`, `*.keystore`, `keystore.properties` land first.
  2. The keystore is generated outside every repository and never sits in a working tree.
  3. Secrets go into GitHub Actions secret storage from stdin (owner: *"make sure you use github
     secret storage"*); names recorded in `ops/RELEASING.md`, values never; one offline backup
     held by the owner.
  4. Signing runs only from a protected `release` environment and a tag ruleset; no step echoes,
     uploads or logs the keystore.
  5. A certificate-digest gate: the built APK's signer is compared with a recorded digest before
     anything is published.
  6. The workflow builds and signs `social` only, on `croft-social-v*`. CI cannot build an APK
     today (no NDK cross-compile of `libcroft_ffi.so`); that is the first thing this task builds.
  7. `.claude/VERSIONING.md` (croft is listed single-artifact), the `DEPLOYED.md` generator
     (`deployed-versions.sh:29-33` takes the newest `^v[0-9]` tag) and CHANGELOGS are updated for
     a second artifact; the dry run uses a tag the generator ignores.
  8. The six "CI-signed" sentences are corrected; the social manifest gains
     `allowBackup="false"`; `ops/RELEASING.md:3` stops saying croft has no CI.
  9. Before the first social release, a check that an in-place update keeps app data (the
     runbook §16 cause of "a reinstall wipes identity" was recorded as a signer difference; the
     signers were the same, so the cause is unknown).
  *Success:* a dry-run tag produces a signed social APK attached to a pre-release, its digest
  matching the recorded one, installed on the Samsung from the release page; a push from an
  unprotected ref is refused (watched through a pushed tag, not a hand-run script). Not a
  normative claim and carries no A.9 tag. *Disposition:* promote. *Gates:* M0.6.

**Exit.** A dry-run tag produces a signed social APK whose certificate digest matches the
recorded one, installed on the Samsung from the release page; an unprotected ref is refused; the
six sentences are corrected. Not a normative claim; carries no A.9 tag.
