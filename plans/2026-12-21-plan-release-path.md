# The release path — signed social-app releases from CI, then the calling app

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. Pass 1 and its gap-analysis step done 2026-12-21;
next Pass 2. This is one plan of a family; it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestone M0 (task M0.5); every later release (`croft-social-v0.1.0` onward).
**Waits on:** the parent plan ACCEPTED (M0.6). Own worktree `worktrees/release-path/croft`, branch `claude/release-path` (neither exists yet, checked 2026-12-21; M0.5a creates them).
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

## Verified Assumptions

Checked 2026-12-21 against croft `origin/main` `97c41eb` (worktree HEAD `739c50a`) and the live
repository settings. Anything not listed here is unverified and appears as a discovery task or
an open question.

| # | Fact | How |
|---|---|---|
| V1 | The published v0.5.0 release carries one asset, `croft-call-0.5.0-rc.2-debug.apk`. | `gh release view v0.5.0 --repo CroftCommunity/croft --json assets` → one asset, that name. |
| V2 | croft has two workflows, `ci.yml` (name `gate`; jobs `gate`, `core-purity`, `ports-and-ffi`, `shell-apple`) and `security.yml`. Neither builds an APK or reads a secret. | `ls .github/workflows`; `ci.yml` read in full. |
| V3 | The repository has no environments, no rulesets and no Actions secrets, and `main` has no branch protection. The repository is public; the organisation is on the free plan. | `gh api repos/CroftCommunity/croft/environments` → `[]`; `…/rulesets` → `[]`; `gh secret list` → empty; `…/branches/main/protection` → 404 "Branch not protected"; `gh api repos/CroftCommunity/croft --jq .visibility` → `public`; `gh api orgs/CroftCommunity --jq .plan.name` → `free`. |
| V4 | `.gitignore` covers `*.apk` and `*.aab` and no keystore file. | `git check-ignore -q` on `x.jks`, `x.keystore`, `keystore.properties`, `android/keystore.properties` → exit 1 for all four. |
| V5 | `android/social/build.gradle.kts` has no `signingConfigs`, no `buildTypes`, `versionCode = 1`, `versionName = "0.1.0"`, `applicationId = "ing.croft.social"`. `android/app/build.gradle.kts` has no `signingConfigs` either. | File read in full; `grep -n 'signingConfig\|keystore\|buildTypes'` over both → no code hits. |
| V6 | The social manifest has no `allowBackup` attribute; the calling app's has `android:allowBackup="false"` (`android/app/src/main/AndroidManifest.xml:11`). | Both files read. |
| V7 | `env/build-croft-ffi-android.sh` hard-codes the macOS NDK host directory (`:46`, `…/prebuilt/darwin-x86_64`) and refuses when it is missing (`:48`); it has a `--no-emulator` flag; it copies the library into both `social` and `app`. On a Linux runner it refuses as written. | File read in full. |
| V8 | `env/toolchain.yml` pins `ndk;29.0.14206865` (`:71-72`) and `build-tools;35.0.0` (`:61`). | File read. |
| V9 | The social module compiles generated uniffi Kotlin from `ffi/kotlin/build/generated/uniffi`, so an APK build needs `env/gen-kotlin-bindings.sh` first; `make gate` runs it before Gradle (`Makefile:73-77`). | `android/social/build.gradle.kts` `sourceSets`; Makefile read. |
| V10 | `ops/RELEASING.md:3` says "croft has **no CI yet**"; `:34` says "Commands (manual, until CI exists)"; `:70` says candidates are debug-signed. | File read. |
| V11 | "CI-signed v0.5.0" stands in six places: `ops/JOURNAL.md:844`, `ops/RUNBOOK-two-device-call-test.md:950`, `:980`, `:1221`, `TODO.md:27`, `CroftC/.claude/CLAUDE.md:75`. | `grep -rnE 'CI-signed\|CI signed\|signed by CI'` over croft and `CroftC/.claude` → exactly these six outside `plans/`. |
| V12 | The triage queue still records the superseded decision ("from CI with the key that signed v0.5.0"). | discovery `alpha/plans/2026-09-14-plan-workspace-triage-queue.md:35`. |
| V13 | `.claude/VERSIONING.md:48` lists croft as a single-artifact repo; `:51` gives the multi-artifact tag form `<artifact>-vX.Y.Z`; `:54` says every release workflow gates tag == manifest version. `deployed-versions.sh:33-37` (`latest_tag`) matches `^${prefix}[0-9]`, default prefix `v`; `:39-48` (`manifest_version`) reads `android/app/build.gradle.kts` only. A `croft-social-v…` tag is already invisible to the croft row. | Files read. |
| V14 | `.claude/CHANGELOGS.md:20,55` gives the multi-artifact heading form `## [<artifact> X.Y.Z] — date` in one file. | File read. |
| V15 | croft-stack has three tag-triggered release workflows (`release-relay.yml`, `release-admit.yml`, `release-tally.yml`), SHA-pinned actions, `permissions: contents: write`, no `environment:`. They are the nearest sibling; none signs with a secret key. | `ls croft-stack/.github/workflows`; `release-relay.yml` read. |
| V16 | Parent decisions 7, 18 and 19 say what this plan says they say. Decision 19 covers checklist items 1–8; item 9 has no decision row. | Parent `:325`, `:336`, `:337`. |

Not observed live (carried as risks): a signing step refusing on a wrong digest; an environment
refusing a ref; an in-place update keeping or losing app data.

## Documentation Impact

Search terms and hits (2026-12-21, croft + discovery + `CroftC/.claude` + croft-stack):
`croft-social-v` (croft 4 plan files, discovery 1, others 0), `allowBackup` (croft 2), `keystore.properties`
and `.jks` (this plan and the parent only), `release.yml` (croft 0), `apksigner` (croft 0),
`RELEASING.md` (11 files), `no CI yet|until CI exists` (2 lines, both `ops/RELEASING.md`),
`CI-signed` (the six of V11), `dev-only|DEV-ONLY|Croft Social (dev)` (6 files).

| # | File | What changes | Task |
|---|---|---|---|
| I1 | `.gitignore` | keystore rows | M0.5a |
| I2 | `ops/RELEASING.md` | line 3 and § Commands stop saying there is no CI; a § Social releases section: the tag patterns, the secret NAMES, where the digest is recorded, the offline backup's existence; § Signing rewritten | M0.5c (names, line 3), M0.5h (the first run recorded under § Current) |
| I3 | `CHANGELOG.md` | `[Unreleased]` entry; the heading form for a second artifact (`## [croft-social X.Y.Z]`) | M0.5f |
| I4 | `docs/VERSIONING.md` | croft is a two-artifact repository; how `versionCode` is derived in CI | M0.5f |
| I5 | `ops/JOURNAL.md:844`, `ops/RUNBOOK-two-device-call-test.md:950,980,1221`, `TODO.md:27` | the "CI-signed" sentences gain a dated correction | M0.5g |
| I6 | `CroftC/.claude/VERSIONING.md:48`, `.claude/bin/deployed-versions.sh` with its test and the regenerated `DEPLOYED.md`, `CroftC/.claude/CLAUDE.md:75` | second artifact; a social row; the sixth sentence. A different repository (the `CroftC` meta-repo), so its own PR | M0.5e |
| I7 | `CLAUDE.md` (croft, `:74` "dev-only module"), `README.md:87`, `android/settings.gradle.kts:25`, `android/social/build.gradle.kts:1` | "dev-only" stops being true when the first social release is published. That release is the delivery-engine plan's M2.6, not this plan; the dry run here publishes a pre-release only. Handed to the delivery-engine plan's M2.6, which carries the wording fix with the first real release | not this plan; delivery-engine M2.6 |
| I8 | discovery `alpha/plans/2026-09-14-plan-workspace-triage-queue.md:35` | a supersession note pointing at parent decision 18 | not in any write-set here (a fourth repository); handed to the parent's M0.7 |
| I9 | `CroftC/.claude/TESTBED.md:51` (a reinstall resets identity) | re-worded only if M0.5h names the cause | M0.5h, PHASE-GATED on its result |

## Delivery shape

- **PRs:** two. PR 1 in croft from `claude/release-path` carries M0.5a–d, f, g, h, one commit per
  part. PR 2 in the `CroftC` meta-repo carries M0.5e. Merge order: PR 1 parts a–d and f, g land
  first (the workflow must be on `main` before a tag can run it); PR 2 before the dry-run tag of
  M0.5h, so the generator has its social row when the tag exists. M0.5h's manifest edit and run
  record land as a second croft PR after the run.
- **Gate:** croft's declared gate is `make gate`, run with
  `PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"` (bare `cargo` is
  Homebrew's). CI jobs on every PR: `gate`, `core-purity`, `ports-and-ffi`, `shell-apple`,
  `security / deps`, `security / secrets`. The meta-repo's check is
  `bash .claude/bin/workspace-audit.sh` and `bash .claude/bin/test-deployed-versions.sh`.
- **Manual, external and owner-present steps:** generating the keystore; writing four Actions
  secrets; creating the `release` environment and the tag ruleset; pushing the dry-run tag;
  installing on the Samsung (TESTBED claim `testbed--samsung`, then
  `bash .claude/bin/device-queue.sh --have samsung`). Each is named in its task as an external
  write: stated first, done supervised, read back.
- **Calendar:** none. **Unattended jobs:** none; the workflow runs only on a pushed tag.
- **Rollback:** a workflow or script change reverts by PR. A published pre-release is deleted
  with `gh release delete <tag> --cleanup-tag`. A leaked or lost key before the first real social
  release is replaced by generating a new one and re-recording the digest; after a real release
  it is not replaceable without every installed copy being uninstalled, which is why the offline
  backup is a checklist step.

## Concurrency Map

All parts sequential: each part reads what the prior wrote (the ignore rows before any keystore
exists; the unsigned build before signing; the recorded digest before the gate that compares
against it; the workflow on `main` before the tag). M0.5e is in another repository and could be
written at any time, but it lands in the stated order, so nothing is declared parallel.

## Tasks

M0.5 below is the task as agreed, unchanged apart from two corrected citations. Its nine checklist
steps are carried out as the lettered parts M0.5a–i that follow it, after Phase 0.

- [ ] **M0.5 The release path, as a checklist with refusals (plan decisions 18, 19).** Own
  worktree `worktrees/release-path/croft`, branch `claude/release-path`.
  *Facts:* the published v0.5.0 asset is `croft-call-0.5.0-rc.2-debug.apk`, signed by this
  laptop's Android debug keystore; CI never signed it. "CI-signed v0.5.0" is written in six
  places and wrong in all six (`ops/JOURNAL.md:844`,
  `ops/RUNBOOK-two-device-call-test.md:950,980,1221`, `TODO.md:27`,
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
     (`deployed-versions.sh:33-37`, called for croft at `:85`, takes the newest `^v[0-9]` tag) and CHANGELOGS are updated for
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


### Phase 0: Discovery

No production code. Each finding goes into Verified Assumptions before the part that needs it.

- [ ] **D1: Does GitHub's `ubuntu-latest` runner carry NDK `29.0.14206865`, and at what path?**
  - **Probe:** read the runner image's published software list for the current `ubuntu-latest`;
    if it is absent or a different version, confirm `sdkmanager "ndk;29.0.14206865"` is the
    install path. No workflow is pushed to find out.
  - **Success criteria:** a yes with the path, or the install command and its measured time.
  - **Disposition:** throwaway. *Feeds:* M0.5b.
- [ ] **D2: What do a tag ruleset and an environment restrict on a public repository in a
  free-plan organisation, and what does a refusal look like?**
  - **Probe:** GitHub's documentation for rulesets (tag targets, who may create a matching tag)
    and for environments (deployment tag patterns, required reviewers, whether environment
    secrets are withheld from a run on a non-matching ref). Record the plan-tier limits.
  - **Success criteria:** for each of "a tag created by someone outside the bypass list" and "a
    run on a ref outside the environment's pattern": refused or not, and the exact place the
    refusal appears. This fixes what "an unprotected ref is refused" means in the Exit.
  - **Disposition:** throwaway. *Feeds:* M0.5d, open question Q2.
- [ ] **D3: Does `./gradlew :social:assembleRelease` produce an APK today, unsigned?**
  - **Probe:** in the release-path worktree, after `make bindings` and `make ffi-android`
    (with `--no-emulator`), run it and list the outputs. No `buildTypes` block exists (V5), so
    this runs on Android's defaults.
  - **Success criteria:** an `…-release-unsigned.apk` containing `lib/arm64-v8a/libcroft_ffi.so`,
    or the first error.
  - **Disposition:** throwaway. *Feeds:* M0.5b.
- [ ] **D4: Which certificate signed the published v0.5.0 asset, and how is a digest read?**
  - **Probe:** download the asset of V1 into an empty scratch directory; run
    `apksigner verify --print-certs` from build-tools 35.0.0 on it and
    `keytool -list -v -keystore ~/.android/debug.keystore -storepass android` on this laptop;
    compare the SHA-256 lines. This re-measures the plan's central fact (measured earlier in the
    authoring session, not re-run in Pass 1) and fixes the digest command's output shape.
  - **Success criteria:** the two SHA-256 digests printed side by side, equal or not.
  - **Disposition:** keep-as-fixture: the `apksigner` output shape becomes the fixture for
    M0.5d's digest script. *Feeds:* M0.5d, M0.5g (the correction's wording).

**Done when:** D1–D4 are recorded in Verified Assumptions and Q2 has its facts.

### M0.5a — Keystore files cannot be committed (checklist step 1)

**Goal:** before any keystore exists anywhere, git refuses to see one. Also creates the worktree.
**Changes:**
- [ ] `git -C croft worktree add ../worktrees/release-path/croft -b claude/release-path`, with
  its `FEATURE.md`.
- [ ] `.gitignore`: rows `*.jks`, `*.keystore`, `keystore.properties`.
**Call chain:** `git status` / `git add <path>` in the repository → `.gitignore` → the new rows.
**Wiring test:** `git check-ignore -q x.jks x.keystore keystore.properties android/keystore.properties`.
RED today (exit 1 for all four, V4); GREEN when it exits 0.
**Depends on:** parent M0.6 (ACCEPTED).
**Write-set:** `.gitignore`.
**Risks:** a keystore under another extension (`.p12`, `.pfx`). Step 2 keeps the file outside
every repository, which is the real control; these rows are the backstop.
**Done when:** 1. *Behavioural:* a keystore file dropped into the tree does not appear in
`git status`. 2. *Verification:* the wiring command above exits 0.
**Validation:** narrow. The command is the test.

### M0.5b — CI builds the social APK, unsigned (checklist step 6, first half)

**Goal:** a GitHub runner cross-compiles `libcroft_ffi.so` and assembles the social release
APK. This is the thing that has never existed (V2).
**Changes:**
- [ ] `env/build-croft-ffi-android.sh`: the NDK host directory is chosen from the host
  (`darwin-x86_64` or `linux-x86_64`), refusing on any other; the macOS path is unchanged.
- [ ] `android/social/build.gradle.kts`: a `release` build type; `versionCode` and `versionName`
  taken from Gradle properties when given, the literals otherwise; a `signingConfigs.release`
  that reads its four values from environment variables and is attached only when all four are
  present (an unsigned build otherwise, never a debug-signed "release").
- [ ] `.github/workflows/release-social.yml`: job `build` on `pull_request` (paths: the workflow,
  `env/`, `android/social/`, `ffi/`) — pinned toolchain, NDK per D1,
  `env/build-croft-ffi-android.sh --no-emulator`, `env/gen-kotlin-bindings.sh`,
  `./gradlew :social:assembleRelease`, then a step that fails unless the APK contains
  `lib/arm64-v8a/libcroft_ffi.so`. Actions pinned by SHA, `timeout-minutes` set
  (`.claude/CI-PATTERN.md`, `.claude/SUPPLY-CHAIN.md`).
**Call chain:** a pushed PR → `release-social.yml` job `build` →
`env/build-croft-ffi-android.sh --no-emulator` → `cargo build --release -p croft-ffi --target
aarch64-linux-android` → `android/social/src/main/jniLibs/arm64-v8a/libcroft_ffi.so` →
`env/gen-kotlin-bindings.sh` → `./gradlew :social:assembleRelease` → the APK.
**Wiring test:** the `build` job on this part's own PR, with its contains-the-library step. RED
at start: watched once with the script unchanged, where it refuses with "NDK toolchain missing"
(V7). GREEN when the job passes and the listing shows the library.
**Depends on:** M0.5a; D1, D3.
**Write-set:** `env/build-croft-ffi-android.sh`, `android/social/build.gradle.kts`,
`.github/workflows/release-social.yml`.
**Risks:** the script also installs the library into `android/app` (V7); harmless in CI, and the
calling APK is not built here. A release build may strip or shrink differently from debug
(D3 says). The job is slow (a full release build of the iroh stack); size the timeout from the
first run. The emulator load is skipped in CI: "it built" is not "it loads", and the load is
proven only by M0.5h's install.
**Done when:** 1. *Behavioural:* a PR touching the social app shows a `release-social / build`
check that produced an APK with the native library inside. 2. *Verification:*
`gh pr checks <n> --repo CroftCommunity/croft` shows `build` pass, and the job log's listing
line names `lib/arm64-v8a/libcroft_ffi.so`.
**Validation:** moderate. The check is watched failing first, then passing; `make gate` locally
under the pinned toolchain because the Gradle file changed.

### M0.5c — The key exists, outside every repository, and its names are recorded (steps 2, 3)

**Goal:** one release key, in GitHub Actions secret storage, with one offline backup held by the
owner, and a written record of names and of the certificate digest.
**Changes:**
- [ ] The keystore is generated in a directory outside `~/git` with the owner present; it never
  enters a working tree. *(external, owner-present; Q1)*
- [ ] The owner takes the offline backup of the real key.
- [ ] Four secrets are written from stdin with `gh secret set <NAME> --repo CroftCommunity/croft`
  (keystore as base64, store password, key alias, key password). Their FIRST values are a
  throwaway keystore made for the purpose, not the real key, so that M0.5d can watch the digest
  refusal through a real tag on `main` before the real key is ever in GitHub. *(external write:
  names stated first, then written, then `gh secret list` read back; values never echoed)*
- [ ] `android/social/release-signer.sha256`: the certificate's SHA-256 digest, one line. A
  digest is public by nature (it is in every APK), so it is committed.
- [ ] `ops/RELEASING.md`: line 3 and § Commands corrected (V10); a § Social releases section with
  the secret names, the digest file's path, and the fact of the offline backup. Values never.
**Call chain:** none in code yet; M0.5d's workflow reads the four names and the digest file. Until
then this part is connected only by `ops/RELEASING.md` naming them, and M0.5d's wiring test is
what proves the names are the ones the workflow reads.
**Wiring test:** `gh secret list --repo CroftCommunity/croft` lists exactly the four names
`ops/RELEASING.md` records, checked by a line in M0.5d's script test that reads the names from
the document. RED today (V3: no secrets).
**Depends on:** M0.5a (the ignore rows are on the branch before a keystore exists); Q1.
**Write-set:** `ops/RELEASING.md`, `android/social/release-signer.sha256`.
**Shared-state contract:** no file under any git working tree ever holds the keystore or a
password; no shell history line holds a password (stdin only); the session writes locations and
names, never values.
**Risks:** the only copy lost before the backup is taken; a password in a terminal scrollback.
The key cannot be changed after a real release without an uninstall on every device.
**Done when:** 1. *Behavioural:* the repository has four named secrets (holding the throwaway
key until M0.5d's last step), the owner holds a backup of the real one, and a reader of `ops/RELEASING.md` can name them and find the digest. 2. *Verification:*
`gh secret list` output matches the names in the document; `git log -p` on the branch shows no
keystore and no value.
**Validation:** external write. Stated, supervised, read back.

### M0.5d — Signing, behind refusals (steps 4, 5, and the rest of 6)

**Goal:** a pushed `croft-social-v*` tag builds, signs, checks the signer against the recorded
digest, checks the tag against the manifest version, and publishes; anything else is refused.
**Changes:**
- [ ] `.github/scripts/check-signer.sh`: reads `apksigner verify --print-certs` output for an
  APK, compares its SHA-256 with `android/social/release-signer.sha256`, exits non-zero with
  both digests printed on a mismatch or when no signer is found.
- [ ] `.github/scripts/test-check-signer.sh`: two fixtures, one it must pass and one it must
  refuse (the D4 output shape, and the same with a different digest), plus an unsigned-APK
  fixture; run by the `build` job on every PR.
- [ ] `.github/workflows/release-social.yml`: job `release` on `push: tags: [croft-social-v*,
  croft-social-dry-v*]`, `environment: release`, `permissions: contents: write`. Steps: refuse
  unless the tagged commit is an ancestor of `origin/main`; refuse unless the tag's version
  equals the social `versionName` (VERSIONING.md:54); build as M0.5b with the four secrets in
  the environment; `check-signer.sh`; then, and only then, `gh release create` (a
  `croft-social-dry-v*` tag always publishes a pre-release). No step echoes, uploads as an
  artifact, or logs the keystore; the decoded keystore lives in `$RUNNER_TEMP` and is removed in
  an `always()` step.
- [ ] The `release` environment (secrets moved from repository level to it; tag pattern per D2)
  and a tag ruleset for both patterns. *(external write, owner-approved; Q2)*
- [ ] Last, after the three refusals are watched: the four secrets are overwritten with the real
  key's values from stdin, `gh secret list` is read back (the updated-at times move), and the
  laptop's copy of the real keystore is deleted. *(external write, owner-present)*
**Call chain:** `git push origin croft-social-dry-v0.1.0` → `release-social.yml` job `release` →
environment `release` releases the secrets → ancestor check → version check → build → sign
(`signingConfigs.release`, M0.5b) → `.github/scripts/check-signer.sh` → `gh release create`.
**Wiring test:** the job itself, watched through pushed tags, three times: (1) a tag on a commit
not on `main` → refused at the ancestor step; (2) a tag whose version disagrees with
`versionName` → refused at the version step; (3) a correct tag on `main` while the secrets still hold
M0.5c's throwaway keystore → signed by the wrong key, refused at `check-signer.sh` before
anything is published. Each
refusal is a red run with the step named. The passing run is M0.5h.
**Depends on:** M0.5b, M0.5c; D2, D4; Q2.
**Write-set:** `.github/workflows/release-social.yml`, `.github/scripts/check-signer.sh`,
`.github/scripts/test-check-signer.sh`.
**Shared-state contract:** the workflow never runs on `pull_request` with secrets in scope (the
`build` job has none); refusal runs use only `croft-social-dry-v*` tags, which are deleted after
(`git push --delete`), and publish nothing.
**Risks:** a workflow edited on a branch and tagged there would run the branch's copy of the
workflow; the ancestor check is inside that copy, so the real control is the environment and the
ruleset (D2 says exactly what they refuse). A third-party action in the signing job could read
the secrets; the job uses only `actions/checkout` and `actions/setup-java`, SHA-pinned.
**Done when:** 1. *Behavioural:* three wrong pushes are refused, each for its stated reason, and
none publishes or prints key material. 2. *Verification:* `gh run list --workflow
release-social.yml --repo CroftCommunity/croft` shows the three failed runs;
`gh run view <id> --log-failed` shows the named step for each; `gh release list` shows nothing
new; `bash .github/scripts/test-check-signer.sh` passes locally and in the `build` job.
**Validation:** broad. Enforcement code: both fixtures through the mechanism that runs it, which
here is a pushed tag.

### M0.5e — The workspace registers know croft has two artifacts (step 7, meta-repo)

**Goal:** the version register and the scheme say what is true once a social tag exists.
**Changes (in the `CroftC` meta-repo, its own worktree and PR):**
- [ ] `.claude/VERSIONING.md`: croft moves from single-artifact to two artifacts (`vX.Y.Z` the
  calling app, `croft-social-vX.Y.Z` the social app); `croft-social-dry-v*` named as ignored.
- [ ] `.claude/bin/deployed-versions.sh` with `test-deployed-versions.sh` and the regenerated
  `DEPLOYED.md` (one atomic unit): a croft social row from `latest_tag croft croft-social-v` and
  the social module's `versionName`; a test row proving a `croft-social-dry-v…` tag is ignored.
- [ ] `.claude/CLAUDE.md:75`: "where v0.5.0 was CI-signed" corrected.
**Call chain:** `bash .claude/bin/deployed-versions.sh` → `body()` → the new row →
`latest_tag croft croft-social-v`; `workspace-audit.sh` check 18 compares the result with
`DEPLOYED.md`.
**Wiring test:** a new case in `test-deployed-versions.sh` asserting the generated body has a
social row and that a `croft-social-dry-v0.1.0` tag does not appear in it. RED before the
generator changes.
**Depends on:** nothing in croft; lands before M0.5h's tag.
**Write-set:** `.claude/VERSIONING.md`, `.claude/bin/deployed-versions.sh` (+ its test and
`DEPLOYED.md`), `.claude/CLAUDE.md`.
**Risks:** the generator writes beside the script, into whichever checkout runs it; run it from
the meta-repo worktree. A peer session editing `.claude/CLAUDE.md` § Current focus: `ListAgents`
first.
**Done when:** 1. *Behavioural:* asking "what is released" shows the social app as its own line,
empty until M2.6 publishes one. 2. *Verification:* `bash .claude/bin/test-deployed-versions.sh`
and `bash .claude/bin/workspace-audit.sh` pass.
**Validation:** narrow. The generator's test and the audit.

### M0.5f — croft's own version and changelog rules for a second artifact (step 7, croft)

**Goal:** croft's policy documents describe two artifacts before a second one is published.
**Changes:**
- [ ] `docs/VERSIONING.md`: the social artifact, its tag pattern, and that `versionCode` in CI
  is the workflow run number passed as a Gradle property (derived, never decided, monotonic).
- [ ] `CHANGELOG.md`: the `[Unreleased]` entry for this plan's work; a note that social releases
  use `## [croft-social X.Y.Z]` headings (V14).
**Call chain:** documents only. `release-social.yml`'s version step (M0.5d) is what enforces the
rule the document states.
**Wiring test:** none of its own; the check that catches these being wrong is
`bash .claude/bin/changelog-shape.sh` in the workspace audit and M0.5d's version refusal.
**Depends on:** M0.5d (documents what the workflow does).
**Write-set:** `docs/VERSIONING.md`, `CHANGELOG.md`.
**Risks:** none beyond drift from the workflow; written in the same PR.
**Done when:** 1. *Behavioural:* a reader can tell which tag releases which app. 2.
*Verification:* `bash .claude/bin/changelog-shape.sh` passes for croft.
**Validation:** narrow.

### M0.5g — The "CI-signed" sentences are corrected (step 8, croft)

**Goal:** no croft document says CI signed v0.5.0.
**Changes:**
- [ ] `ops/JOURNAL.md:844`, `ops/RUNBOOK-two-device-call-test.md:950,980,1221`, `TODO.md:27`:
  each sentence gains a dated correction beside it (the journal and runbook are records of what
  was believed on the day, so the original words stay and the correction is marked), with D4's
  measured digests as the evidence.
**Call chain:** documents only.
**Wiring test:** `grep -rnE 'CI-signed|CI signed' ops TODO.md` returns only lines that carry the
correction marker. RED today (five uncorrected lines).
**Depends on:** D4.
**Write-set:** `ops/JOURNAL.md`, `ops/RUNBOOK-two-device-call-test.md`, `TODO.md`.
**Risks:** line numbers drift (one already did: `TODO.md:21` became `:27` on 2026-12-21);
re-grep at execution, do not trust the numbers.
**Done when:** 1. *Behavioural:* the wrong fact cannot be read without its correction. 2.
*Verification:* the grep above.
**Validation:** narrow.

### M0.5h — The dry run, on the Samsung, and whether an update keeps data (step 9, Success)

**Goal:** the whole path observed once, end to end, by installing from the release page.
**Changes:**
- [ ] `android/social/src/main/AndroidManifest.xml`: `android:allowBackup="false"`, matching the
  calling app (V6). It is here, before the data check, because it changes what survives.
- [ ] Push `croft-social-dry-v0.1.0` from a commit on `main`. *(external write: a pre-release)*
- [ ] On the Samsung (TESTBED claim, device queue): uninstall the debug-signed social app,
  install the pre-release APK from the release page, create some state (a group and a message),
  then install a second dry-run build with a higher `versionCode` over it and read the state back.
- [ ] `ops/RELEASING.md` § Current: the run recorded (tag, digest, device, what survived).
**Call chain:** the M0.5d chain, ending at `gh release create` → the release page → the phone's
browser → the installer → `SocialActivity` reading its redb store.
**Wiring test:** the passing run of `release-social.yml` on the dry-run tag, with
`check-signer.sh` printing the recorded digest.
**Depends on:** M0.5a–g on `main`.
**Write-set:** `android/social/src/main/AndroidManifest.xml`, `ops/RELEASING.md`.
**Risks:** the in-place update loses data for a reason nobody has named (the runbook §16 cause
was recorded as a signer difference and the signers were the same). If it does, the first real
release (M2.6) is blocked until the cause is known, and that is a finding, not a failure of this
plan. The Samsung's existing social app is debug-signed, so the first install is necessarily an
uninstall; its test state is lost and that is stated before the run.
**Done when:** 1. *Behavioural:* the Samsung runs a social app installed from the release page,
signed by the recorded key, and an update over it either keeps its data or the loss is recorded
with what was observed. 2. *Verification:* `gh release view croft-social-dry-v0.1.0` shows a
pre-release with one APK; `apksigner verify --print-certs` on the downloaded asset prints the
digest in `android/social/release-signer.sha256`; the run record in `ops/RELEASING.md`.
**Validation:** external write and device run: stated, supervised, read back.

### M0.5i — Close-out

Outcome Summary; Status; the pre-release and dry-run tags pruned or kept (stated); deferred work
(the calling app's move to this key at v0.6.0, the triage queue's supersession note at the
parent's M0.7, the "dev-only" wording at the delivery-engine plan's M2.6); the State cell of this
plan's row in the parent's table of the family updated; removal of `worktrees/release-path`; Discoveries, each answering
"which pass should have caught this?".

**Exit.** A dry-run tag produces a signed social APK whose certificate digest matches the
recorded one, installed on the Samsung from the release page; an unprotected ref is refused; the
six sentences are corrected. Not a normative claim; carries no A.9 tag.

## Open Questions

- **Q1 (owner; PHASE-GATED, before M0.5c).** The release key has to be made with you present,
  because you hold the one offline backup. When do we do that, and where will the backup live
  (a location, never the contents)? *Why gated:* M0.5c cannot start without it; nothing before
  it needs it.
- **Q2 (owner; PHASE-GATED, before M0.5d).** Should every signing run wait for your approval
  click in GitHub before the key is released to it, or is restricting who can push a release tag
  enough? *Why gated:* it decides how the `release` environment is configured; D2 supplies what
  each choice actually refuses.
- **Q3 (owner; ADVISORY).** `main` has no branch protection at all (V3). The workflow checks that
  a tagged commit is on `main`, but nothing restricts what reaches `main`. Turn protection on
  (required checks before merge) as part of this work, or leave it as it is? *Why advisory:* the
  release path works either way; it is a hardening choice outside the eight agreed items.
- **Q4 (owner; ADVISORY).** Checklist step 9 (an update keeps app data) was added by the reviewer
  and is not covered by decision 19, which names items 1–8. Keep it in this plan? *Why advisory:*
  it costs one extra install on the Samsung and guards the first real release.

- **Q5 (owner; BLOCKING for the start, walked as P1-1).** This plan's header says it waits on the
  parent being ACCEPTED. The family disagrees about which plans do (the real-constraints and
  spec-proposals plans leave it open; the test-rig, social-app and identity plans wait). The
  owner is being asked what may start before ACCEPTED; until answered, this plan waits, as its
  header says. *Why blocking:* M0.5a's "Depends on" is that gate.

Decided by agent:
- One ownership rule for `android/social`, stated identically in every plan that writes it: "The
  social-app plan owns layout, wording and composables. The sibling task owns the engine call,
  the FFI surface and the journey test. Where both touch one Kotlin file, the sibling's wiring
  lands first and the social-app task follows." This plan writes the module's build file, its
  manifest and one digest file (M0.5b, M0.5c, M0.5h) and no Kotlin, because the release
  configuration is the release path's; the social-app plan's A1b (the name "Croft" on a release
  build) needs the `release` build type M0.5b creates, so A1b follows M0.5b.
- Every later release task bumps the social `versionName` to its tag in the same change, because
  the workflow refuses a tag that differs from it (M0.5d): delivery-engine M2.6 (v0.1.0) and
  M4.7 (v0.3.0), identity-and-pairing M3.6 (v0.2.0), helpers M5.4 (v0.4.0). The version file is
  `android/social/build.gradle.kts`; those tasks name it in their own write-sets.
- No ADR is planned here; if one is written it takes the next free number at write time (ADR-0005
  belongs to the accepted session-state plan).
- The dry run uses its own tag pattern, `croft-social-dry-v*`, because the checklist requires a
  tag the version register ignores and a refusal watched through a pushed tag; a
  `croft-social-v…-rc` tag would be read by the register as a release.
- The certificate digest is a committed file (`android/social/release-signer.sha256`), because a
  change to which key is trusted should be a reviewed diff, and a digest is not a secret.
- `versionCode` in CI is the workflow run number, because `docs/VERSIONING.md` says it is
  derived, never decided, and must only increase.
- The workflow refuses a tag whose commit is not on `main`, because nothing else ties a release
  to reviewed code while `main` is unprotected.
- Journal and runbook sentences are corrected by a dated note beside them, not rewritten,
  because those files record what was believed on the day.
- M0.5 is split into parts a–i; its nine checklist steps and its text are unchanged above them.

## Review Log

### Pass 1: Gap-analysis step — 2026-12-21
Run in the session that wrote this plan, after compaction; not a fresh context (owner's
choice, flow item 3).
Reverse search terms: `croft-social-v`, `croft-social-dry-v`, `allowBackup`,
`keystore.properties`, `.jks`, `release.yml`, `release-social`, `apksigner`, `check-signer`,
`release-signer`, `certificate digest`, `worktrees/release-path`, `claude/release-path`, `M0.5`,
`CI-signed`, `RELEASING.md`, `no CI yet`, `dev-only`; in croft, discovery, `CroftC/.claude` and
croft-stack, all file types; hit counts in § Documentation Impact (the new names
`croft-social-dry-v`, `release-social`, `check-signer`, `release-signer`: 0 hits anywhere).
Base: croft `origin/main` `97c41eb`; worktree HEAD `739c50a`.
**Found:**
- `TODO.md:21` no longer holds the "CI-signed" sentence; the dependency fix of 2026-12-21 moved
  it to `:27`.
- `deployed-versions.sh:29-33` was the wrong range; `latest_tag` is `:33-37`.
- The worktree and branch the header names do not exist yet.
- The repository has no environment, ruleset, secret or branch protection (V3); the plan named
  the first two as if configuring them were a detail. They are external writes with owner
  choices (Q2) and an unverified behaviour (D2).
- `env/build-croft-ffi-android.sh` refuses on Linux as written (V7); this is the concrete form of
  "CI cannot build an APK".
- The workspace rule "every release workflow gates tag == manifest version"
  (VERSIONING.md:54) was not in the checklist; added to M0.5d.
- "A tag the generator ignores" contradicted "watched through a pushed tag" once the generator
  gains a social row; resolved by a separate dry-run tag pattern.
- Step 7 and the sixth sentence are in the `CroftC` meta-repo, a different repository from the
  worktree this plan names; they need their own PR (M0.5e).
- The triage queue's superseded decision (discovery) and the "dev-only" wording (croft, four
  files) are made stale by this work and sit in no write-set here; both reported to the parent.
- The central fact (v0.5.0 signed by the laptop debug keystore) was not re-measured in this
  pass; it is D4, not a Verified Assumption.
- Decision 19 covers checklist items 1–8; item 9 has no decision row (Q4).
**Concurrency:**
- No changes: one line, sequential, with the reason.
**Changed:**
- Added Verified Assumptions, Documentation Impact, Delivery shape, Concurrency Map, Phase 0
  (D1–D4), parts M0.5a–i with the per-phase fields, Open Questions, Execution Log, Next pass.
- Corrected the two citations above in place; noted the missing worktree in the header.
**Confirmed:**
- The asset name of v0.5.0; the six "CI-signed" locations (one renumbered); `ops/RELEASING.md:3`;
  the missing keystore ignore rows; the missing `allowBackup`; VERSIONING.md listing croft as
  single-artifact; parent decisions 7, 18, 19 as cited.

### Pass 1: Gap-analysis step, cross-plan re-check — 2026-12-21
Input: the fresh agent's cross-plan agreement check (worktree grounding `review-2/K`), findings
that name this plan re-read against this file. Same session as the entry above; not a fresh
context.
**Found:**
- Finding 6 (waiting on ACCEPTED): confirmed. This plan states the wait (header, M0.5a); the
  family does not agree on it. Left for the owner (walk item P1-1); recorded as Q5.
- Finding 17 (one-sided hand-offs): confirmed for both rows. I7 ("dev-only" wording) and I8 (the
  triage queue's supersession note) said "reported to the parent" and named no receiving task.
- Finding 20 (version bump): confirmed. M0.5d refuses a tag that differs from the social
  `versionName`; this plan did not say which later tasks must therefore bump it.
- Finding 25 (checklist step 9 has no decision row): confirmed; it was already Q4. No change.
- Not in the check, found while re-reading: the social-app plan's A1b needs the `release` build
  type that M0.5b creates, and neither plan ordered the two.
**Changed:**
- I7 now hands to delivery-engine M2.6 and I8 to the parent's M0.7, by task id; the close-out
  names both and gains the parent's State-cell update.
- Agent decisions added: the family's one ownership rule for `android/social` and what this plan
  writes there; the version-bump hand-off to M2.6, M3.6, M4.7, M5.4; no numbered ADR; A1b after
  M0.5b.
- Q5 added.
**Confirmed:**
- No finding refuted. This plan names no ADR number, cites no sibling plan by line number, and
  uses none of the status words; release tags v0.1.0 to v0.4.0 and `croft-social-dry-v*` agree
  with the family (check item 30).

## Execution Log

(empty)

## Next pass

Paste: `/phase-plan pass2 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-release-path.md`

- **Plan:** the path above. **Pass file:** `skills/phase-plan/pass2.md`.
- **Base:** croft `origin/main` `97c41eb`; re-check with
  `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft rev-parse origin/main`.
- **Branch / worktree:** `claude/drystone-apply`, `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft`
  (plan edits only; the build's own worktree is created in M0.5a).
- **Commit OK:** none standing. The main session commits plan edits; push and PR without asking,
  ask before merging.
- **Locked decisions:** parent decisions 7, 18, 19 (one new key in GitHub secret storage signs
  both apps; this workflow signs social only on `croft-social-v*`; the calling app moves at
  v0.6.0; names recorded, values never; one offline backup held by the owner).
- **Open items:** Q1–Q5 (Q5 is in the owner walk now as P1-1); D1–D4.
- **Risk targets for Pass 2, in order:** (1) M0.5d's claim that the refusals hold when a tag
  points at a branch that edited the workflow itself; (2) whether environment and ruleset
  protections exist on this plan tier (D2) and whether "an unprotected ref is refused" is
  testable as written; (3) the split's write-sets, especially M0.5e's atomic unit and the
  meta-repo PR order against the dry-run tag; (4) M0.5h's data check: what exactly would
  distinguish "update kept data" from "a fresh install"; (5) the `signingConfigs` behaviour when
  some but not all four variables are present; (6) the throwaway-then-real secret order of
  M0.5c and M0.5d: is there a window in which a real tag could be signed by the throwaway key and
  published (the digest gate is what stops it; attack that).
- **Deliverable and done-when:** a `### Pass 2: Independent review — <date>` entry with each
  reviewer claim re-checked by the main session, and every BLOCKER resolved or walked.
