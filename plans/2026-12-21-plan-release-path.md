# The release path — signed social-app releases from CI, then the calling app

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. Pass 1 and its gap-analysis step done 2026-12-21;
Pass 2 done 2026-12-21; next Pass 3. This is one plan of a family; it was split out of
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
repository settings; re-checked the same day in Pass 2 against `origin/main` `a5a154f` (PR 38
merged; `git diff --stat 97c41eb origin/main` touches one plan file, so no cited code moved)
and worktree HEAD `4a7cb92`. Anything not listed here is unverified and appears as a discovery task or
an open question.

| # | Fact | How |
|---|---|---|
| V1 | The published v0.5.0 release carries one asset, `croft-call-0.5.0-rc.2-debug.apk`. | `gh release view v0.5.0 --repo CroftCommunity/croft --json assets` → one asset, that name. |
| V2 | croft has two workflows, `ci.yml` (name `gate`; jobs `gate`, `core-purity`, `ports-and-ffi`, `shell-apple`) and `security.yml`. Neither builds an APK or reads a secret. | `ls .github/workflows`; `ci.yml` read in full. |
| V3 | The repository has no environments, no rulesets and no Actions secrets, and `main` has no branch protection. The repository is public; the organisation is on the free plan. | `gh api repos/CroftCommunity/croft/environments` → `{"total_count":0,"environments":[]}`; `…/rulesets` → `[]`; `gh secret list` → empty; `…/branches/main/protection` → 404 "Branch not protected"; `gh api repos/CroftCommunity/croft --jq .visibility` → `public`; `gh api orgs/CroftCommunity --jq .plan.name` → `free`. |
| V4 | `.gitignore` covers `*.apk` and `*.aab` and no keystore file. | `git check-ignore -q <path>` run once per path (`-q` takes one pathname; with four it exits 128, "--quiet is only valid with a single pathname") on `x.jks`, `x.keystore`, `keystore.properties`, `android/keystore.properties` → exit 1 for each. |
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
| V16 | Parent decisions 7, 18 and 19 say what this plan says they say. Decision 19 covers checklist items 1–8; item 9 has no decision row. | Parent decision-log rows 7, 18, 19 (at `:385`, `:396`, `:397` on 2026-12-21; cite by row number, the lines move). |
| V17 | Repository Actions settings: `sha_pinning_required: true`, `default_workflow_permissions: read`. A job that publishes a release must therefore ask for `contents: write` itself. | `gh api repos/CroftCommunity/croft/actions/permissions` and `…/actions/permissions/workflow`, 2026-12-21. |
| V18 | The workspace changelog check takes every tag matching `^([A-Za-z0-9_.-]+-)?v[0-9]+\.[0-9]+\.[0-9]+` and demands a `## [<artifact> X.Y.Z]` section for it, skipping only tags containing `-rc.` or `-rc<digit>`. A plain `croft-social-dry-v0.1.0` tag would be flagged for a missing `## [croft-social-dry 0.1.0]` section for as long as it exists; `croft-social-dry-v0.1.0-rc.1` is skipped. | `CroftC/.claude/bin/changelog-shape.sh:44`, `:64`, `:66-68`; called from `workspace-audit.sh:1201`. |
| V19 | The social app's launcher label is the literal `Croft Social (dev)` for every build type today. | `android/social/src/main/AndroidManifest.xml:26`. |
| V20 | `ops/RELEASING.md` defines "Latest" as the newest validated calling build (`:15-29`, `:80`); `gh release create` marks a release Latest automatically unless told `--latest=false`, and with assets it creates a draft, uploads, then publishes. | File read; `gh release create --help` (flags `--latest`, `--draft`, `--prerelease`, `--verify-tag`). |
| V21 | `gh secret set` takes `--env <environment>` and reads the value from standard input when `--body` is absent. | `gh secret set --help`. |
| V22 | `env/build-croft-ffi-android.sh:53-56` refuses unless `rustup which rustc` resolves under `/.rustup/toolchains/`; `make gate` runs `env/android-local-properties.sh` before Gradle (`Makefile:76`). | Files read. |
| V23 | The workspace version register is already out of date for an unrelated row: `deployed-versions.sh --check` exits 1 (tally 0.1.0 → 0.2.0, `croft-tally-v0.2.1`), and a live meta-repo worktree `worktrees/usage-measurement/CroftC` exists. | `bash CroftC/.claude/bin/deployed-versions.sh --check`; `git -C CroftC worktree list`, 2026-12-21. |
| V24 | `CroftC/.claude/CLAUDE.md:102-103` still reads "(2) the v0.6.0 cut from CI with the key that signed v0.5.0" (the sentence wraps, so V11's grep does not see it); croft `TODO.md` has no `v0.6.0` row. | `sed -n '100,104p'`; `grep -n 'v0\.6\.0' TODO.md` → no hits. |
| V25 | CI-PATTERN rules that bind a publishing workflow: 4 (`concurrency` scoped), 5 (`permissions: contents: read` at workflow level, elevated only on the publishing job), 9 (a `workflow_dispatch` path that can publish). Its table lists croft with 1 workflow (there are 2). | `CroftC/.claude/CI-PATTERN.md:33-50`, `:113`. |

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
| I2 | `ops/RELEASING.md` | line 3 and § Commands stop saying there is no CI; a § Social releases section: the tag patterns, the secret NAMES, where the digest is recorded, the offline backup's existence, that a dry-run tag and its pre-release are always deleted after the run, and that social releases never take the "Latest" mark; § Signing rewritten so that "calling candidates are debug-signed, cut by hand" stays true until v0.6.0 and the social app's signing is described beside it | M0.5c (names, line 3, § Signing), M0.5h (the first run recorded under § Current) |
| I3 | `CHANGELOG.md` | `[Unreleased]` entry; the heading form for a second artifact (`## [croft-social X.Y.Z]`) | M0.5f |
| I4 | `docs/VERSIONING.md` | croft is a two-artifact repository; how `versionCode` is derived in CI | M0.5f |
| I5 | `ops/JOURNAL.md:844`, `ops/RUNBOOK-two-device-call-test.md:950,980,1221`, `TODO.md:27` | the "CI-signed" sentences gain a dated correction | M0.5g |
| I6 | `CroftC/.claude/VERSIONING.md:48`, `.claude/bin/deployed-versions.sh` with its test and the regenerated `DEPLOYED.md` | second artifact; a social row. A different repository (the `CroftC` meta-repo), so its own PR | M0.5e |
| I6b | `CroftC/.claude/CLAUDE.md:75` and `:102-103`, `CroftC/.claude/CI-PATTERN.md:113` | the sixth "CI-signed" sentence; the superseded "v0.6.0 cut from CI with the key that signed v0.5.0" (V24); the croft row's workflow count and its recorded rule-9 position (Q7) | M0.5e2 |
| I7 | `CLAUDE.md` (croft, `:74` "dev-only module"), `README.md:87`, `android/settings.gradle.kts:25`, `android/social/build.gradle.kts:1` | "dev-only" stops being true when the first social release is published. That release is the delivery-engine plan's M2.6, not this plan; the dry run here publishes a pre-release only. Handed to the delivery-engine plan's M2.6, which carries the wording fix with the first real release | not this plan; delivery-engine M2.6 |
| I8 | discovery `alpha/plans/2026-09-14-plan-workspace-triage-queue.md:35` | a supersession note pointing at parent decision 18 | not in any write-set here (a fourth repository); handed to the parent's M0.7 |
| I9 | `CroftC/.claude/TESTBED.md:51` (a reinstall resets identity) | re-worded only if M0.5h names the cause | M0.5h, PHASE-GATED on its result |
| I10 | `TODO.md` (croft) | a row for what the v0.6.0 cut needs from this path: a calling job in the release workflow, the `v*` pattern added to the environment and ruleset, and the planned uninstall on both phones with `self` re-published (`CroftC/.claude/TESTBED.md:48-51`). The triage queue row that held this is marked superseded by the parent's M0.7, so without this row the move has no home | M0.5g |

## Delivery shape

- **PRs:** three. PR 1 in croft from `claude/release-path` carries M0.5a–d, f, g, one commit per
  part. PR 2 in the `CroftC` meta-repo (worktree `worktrees/release-path/CroftC`) carries M0.5e
  and M0.5e2. PR 3 in croft carries M0.5h's manifest edit and run record, after the run. Merge
  order: PR 1 first (the workflow must be on `main` before a tag can run it; M0.5d's three
  refusal runs and M0.5h's passing run are therefore after-merge steps, and their Done-when lines
  are met after the merge, not in the PR); PR 2 before M0.5h's dry-run tags, so the generator has
  its social row when the first real tag exists; PR 3 last.
- **Claims:** besides `testbed--samsung` for M0.5h, two contested surfaces get a claim file in
  `CroftC/.coordination/claims/` before they are touched (`COORDINATION.md` § Claims): landing on
  croft `main` and on the meta-repo's `main`, and the release and version pins (the secret
  writes, the environment and ruleset, the tags). `ListAgents` first each time.
- **Dry-run tags:** the form is `croft-social-dry-v<versionName>-rc.<N>` (for example
  `croft-social-dry-v0.1.0-rc.1`), N counting up, never reused. The version step strips the
  prefix and the `-rc.<N>` suffix and compares what is left with `versionName`. The `-rc.` part
  is what keeps the workspace changelog check from demanding a section for it (V18), and a new
  N is a new workflow run, so `versionCode` rises (D2 confirms the run-number behaviour). A
  dry-run tag and its pre-release are always deleted after the run that needed them
  (`gh release delete <tag> --cleanup-tag --yes`); none is ever kept. Sibling release tasks
  that say "the dry-run tag first" (delivery-engine M2.6b, M4.7; identity-and-pairing M3.6;
  helpers M5.4) use this form with their own version and the next N.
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
  with `gh release delete <tag> --cleanup-tag`. A run that aborts while publishing can leave a
  draft release or a release without its asset (V20): delete that release, then re-run the job
  (a re-run keeps its run number, so `versionCode` is unchanged). A real `croft-social-v*` tag
  is never deleted and re-pushed: the ruleset forbids it (M0.5d), because the same version
  would then name two different files. A leaked or lost key before the first real social
  release is replaced by generating a new one and re-recording the digest; after a real release
  it is not replaceable without every installed copy being uninstalled, which is why the offline
  backup is a checklist step.

## Concurrency Map

All parts sequential: each part reads what the prior wrote (the ignore rows before any keystore
exists; the unsigned build before signing; the recorded digest before the gate that compares
against it; the workflow on `main` before the tag). M0.5e and M0.5e2 are in another repository and could be
written at any time, but they land in the stated order, so nothing is declared parallel.

## Tasks

M0.5 below is the task as agreed, unchanged apart from two corrected citations. Its nine checklist
steps are carried out as the lettered parts M0.5a–i (with M0.5e2 beside M0.5e) that follow it,
after Phase 0. Where a part below is more specific than the checklist text (for example, where
the secrets are stored, or the dry-run tag's form), the part is the plan.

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
    Also from the same list and the scripts: whether build-tools `35.0.0` with `apksigner` and
    `zipalign` is present and at what path (M0.5d signs and checks with them); how the pinned
    Rust toolchain is installed so that `rustup which rustc` resolves under
    `/.rustup/toolchains/` (the script refuses otherwise, V22); and that
    `env/android-local-properties.sh` works on the runner (it runs before Gradle in `make gate`).
  - **Success criteria:** a yes with the path, or the install command and its measured time, for
    the NDK and for build-tools; the toolchain install step that satisfies the script's check.
  - **Disposition:** throwaway. *Feeds:* M0.5b, M0.5d.
- [ ] **D2: What do a tag ruleset and an environment restrict on a public repository in a
  free-plan organisation, and what does a refusal look like?**
  - **Probe:** GitHub's documentation for rulesets (tag targets, who may create a matching tag)
    and for environments (deployment tag patterns, required reviewers, whether environment
    secrets are withheld from a run on a non-matching ref). Record the plan-tier limits.
  - **Success criteria:** for each of "a tag created by someone outside the bypass list" and "a
    run on a ref outside the environment's pattern": refused or not, and the exact place the
    refusal appears. This fixes what "an unprotected ref is refused" means in the Exit.
    Pass 2's reviewers relied on the following from memory; each is confirmed here from the
    documentation before the step that depends on it, and none is a fact of this plan until
    then: (a) a job that names an environment which does not exist gets one created
    automatically, with no protection (so the environment must exist before the workflow
    merges); (b) environment secrets are available only to a job that declares that
    environment and passes its rules; (c) a ruleset can treat two tag patterns differently
    (creation restricted on both; update and deletion forbidden on `croft-social-v*`, deletion
    allowed on `croft-social-dry-v*`); (d) `github.run_number` rises with each new run of a
    workflow, stays the same on a re-run, and starts again if the workflow file is renamed or
    recreated; (e) listing secret names needs rights a pull-request job's token does not have;
    (f) what a half-finished `gh release create` leaves behind.
  - **Disposition:** throwaway. *Feeds:* M0.5c, M0.5d, M0.5h, open questions Q2 and Q7.
- [ ] **D3: Does `./gradlew :social:assembleRelease` produce an APK today, unsigned?**
  - **Probe:** in the release-path worktree, after `make bindings` and `make ffi-android`
    (with `--no-emulator`), run it and list the outputs. No `buildTypes` block exists (V5), so
    this runs on Android's defaults.
    Then `zipalign -c -v 4` on that output (M0.5d signs it with `apksigner` directly, which
    needs an aligned file).
  - **Success criteria:** an `…-release-unsigned.apk` containing `lib/arm64-v8a/libcroft_ffi.so`,
    its exact file name, and whether it is already aligned; or the first error.
  - **Disposition:** throwaway. *Feeds:* M0.5b.
- [ ] **D4: Which certificate signed the published v0.5.0 asset, and how is a digest read?**
  - **Probe:** download the asset of V1 into an empty scratch directory; run
    `apksigner verify --print-certs` from build-tools 35.0.0 on it and
    `keytool -list -v -keystore ~/.android/debug.keystore -storepass android` on this laptop;
    compare the SHA-256 lines. This re-measures the plan's central fact (measured earlier in the
    authoring session, not re-run in Pass 1 or Pass 2; `ops/JOURNAL.md:844` still asserts the
    opposite) and fixes the digest command's output shape. Also read `apksigner sign --help`
    for the form that takes passwords from environment variables, which M0.5d's signing step
    uses.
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
**Wiring test:** `for f in x.jks x.keystore keystore.properties android/keystore.properties; do
git check-ignore -q "$f" || exit 1; done` (one path per call: `-q` refuses several, V4).
RED today (exit 1 at the first path, V4); GREEN when the loop exits 0.
**Depends on:** parent M0.6 (ACCEPTED).
**Write-set:** `.gitignore`.
**Risks:** a keystore under another extension (`.p12`, `.pfx`). Step 2 keeps the file outside
every repository, which is the real control; these rows are the backstop.
**Done when:** 1. *Behavioural:* a keystore file dropped into the tree does not appear in
`git status`. 2. *Verification:* the wiring command above exits 0.
**Validation:** narrow. The command is the test.

### M0.5b — CI builds the social APK, unsigned (checklist step 6, first half)

**Goal:** a GitHub runner cross-compiles `libcroft_ffi.so` and assembles the social release
APK, unsigned. This is the thing that has never existed (V2).
**Changes:**
- [ ] `env/build-croft-ffi-android.sh`: the NDK host directory is chosen from the host
  (`darwin-x86_64` or `linux-x86_64`), refusing on any other; the macOS path is unchanged.
- [ ] `android/social/build.gradle.kts`: a `release` build type; `versionCode` and `versionName`
  taken from Gradle properties when given, the literals otherwise. No `signingConfigs` block:
  Gradle never sees the key, so the release build is always unsigned and can never be a
  debug-signed "release". Signing is one separate step in M0.5d.
- [ ] `.github/workflows/release-social.yml`: workflow-level `permissions: contents: read`
  (CI-PATTERN rule 5, V25); job `build` on `pull_request`, paths: the workflow,
  `.github/scripts/**`, `env/**`, `android/social/**`, `ffi/**`, `core/**`, `ports/**`,
  `Cargo.toml`, `Cargo.lock`, `rust-toolchain.toml` (everything the library and the APK are built
  from, and the scripts the job tests). Steps: pinned toolchain installed so the script's
  rustup check passes (D1, V22), NDK and build-tools per D1,
  `env/build-croft-ffi-android.sh --no-emulator`, `env/gen-kotlin-bindings.sh`,
  `env/android-local-properties.sh`, `./gradlew :social:assembleRelease`, then a step that
  fails unless the APK contains `lib/arm64-v8a/libcroft_ffi.so`. Actions pinned by SHA (the
  repository requires it, V17), `timeout-minutes` set, a per-ref `concurrency` group on this job
  (`.claude/CI-PATTERN.md` rules 4 and 8, `.claude/SUPPLY-CHAIN.md`).
**Call chain:** a pushed PR → `release-social.yml` job `build` →
`env/build-croft-ffi-android.sh --no-emulator` → `cargo build --release -p croft-ffi --target
aarch64-linux-android` → `android/social/src/main/jniLibs/arm64-v8a/libcroft_ffi.so` →
`env/gen-kotlin-bindings.sh` → `./gradlew :social:assembleRelease` → the unsigned APK.
**Wiring test:** the `build` job on this part's own PR, with its contains-the-library step. RED
at start: watched once with the script unchanged, where it refuses with "NDK toolchain missing"
(V7; that refusal comes before any rustup call). GREEN when the job passes and the listing shows
the library.
**Depends on:** M0.5a; D1, D3; Q6 (whether the release build keeps the application id the
development build uses; it decides one line of the `release` build type).
**Write-set:** `env/build-croft-ffi-android.sh`, `android/social/build.gradle.kts`,
`.github/workflows/release-social.yml`.
**Risks:** the script also installs the library into `android/app` (V7); harmless in CI, and the
calling APK is not built here. A release build may strip or shrink differently from debug
(D3 says). The job is slow (a full release build of the iroh stack); size the timeout from the
first run. The emulator load is skipped in CI: "it built" is not "it loads", and the load is
proven only by M0.5h's install. The social-app plan's A1b also edits this module's manifest and
resources; it follows this part (it needs the `release` build type), and M0.5h's one-attribute
manifest edit rebases over whichever of the two landed.
**Done when:** 1. *Behavioural:* a PR touching the social app, the core, the ports or the
scripts shows a `release-social / build` check that produced an unsigned APK with the native
library inside. 2. *Verification:* `gh pr checks <n> --repo CroftCommunity/croft` shows `build`
pass, and the job log's listing line names `lib/arm64-v8a/libcroft_ffi.so`.
**Validation:** moderate. The check is watched failing first, then passing; `make gate` locally
under the pinned toolchain because the Gradle file changed.

### M0.5c — The key exists, outside every repository, and its names are recorded (steps 2, 3)

**Goal:** one release key, in GitHub Actions secret storage, with one offline backup held by the
owner, and a written record of names and of the certificate digest.
**Changes, in this order:**
- [ ] The `release` environment is created first, restricted to the two tag patterns per D2 and
  configured per Q2, before any secret exists and before any workflow names it (D2 (a): a
  workflow naming a missing environment may get an unprotected one made for it). *(external
  write, owner-approved; names stated first, then created, then read back with
  `gh api repos/CroftCommunity/croft/environments`)*
- [ ] The real keystore is generated in a directory outside `~/git` with the owner present; it
  never enters a working tree. *(external, owner-present; Q1)*
- [ ] The owner takes the offline backup of the real key, and confirms it opens.
- [ ] `android/social/release-signer.sha256`: the REAL key's certificate SHA-256 digest, one
  line, read locally with `keytool`. A digest is public by nature (it is in every APK), so it is
  committed. The throwaway key's digest is never recorded anywhere: M0.5d's third refusal means
  something only because this file names the real key from its first commit.
- [ ] Four secrets are written from stdin into the `release` ENVIRONMENT, never at repository
  level: `gh secret set <NAME> --env release --repo CroftCommunity/croft` (V21; keystore as
  base64, store password, key alias, key password). A repository-level secret would be readable
  by any workflow on any branch push. Their FIRST values are a throwaway keystore made for the
  purpose, not the real key, so that M0.5d can watch the digest refusal through a real tag on
  `main` before the real key is ever in GitHub. *(external write: names stated first, then
  written, then read back; values never echoed)*
- [ ] `ops/RELEASING.md`: line 3 and § Commands corrected (V10); § Signing rewritten (I2); a
  § Social releases section with the secret names, that they live in the `release` environment,
  the digest file's path, the dry-run tag rule (§ Delivery shape), that social releases never
  take the "Latest" mark, and the fact of the offline backup. Values never.
**Call chain:** none in code yet; M0.5d's workflow reads the four names and the digest file. Until
then this part is connected only by `ops/RELEASING.md` naming them.
**Wiring test:** two reads. (1) Owner-run, local, with the session watching:
`gh secret list --env release --repo CroftCommunity/croft` lists exactly the four names
`ops/RELEASING.md` records, and `gh secret list --repo CroftCommunity/croft` (repository level)
lists none. RED today (V3: no environment, no secrets). This cannot run in a pull-request job
(no rights to list secrets there; D2 (e)). (2) In CI, from M0.5d on: a check in
`.github/scripts/test-check-signer.sh` that the names in `ops/RELEASING.md` are exactly the
`secrets.*` names `release-social.yml` reads; it needs no secret and no API call.
**Depends on:** M0.5a (the ignore rows are on the branch before a keystore exists); D2; Q1; Q2.
**Write-set:** `ops/RELEASING.md`, `android/social/release-signer.sha256`.
**Shared-state contract:** no file under any git working tree ever holds the keystore or a
password; no shell history line holds a password (stdin only); the session writes locations and
names, never values; no secret is ever set at repository level.
**Risks:** the only copy lost before the backup is taken; a password in a terminal scrollback.
The key cannot be changed after a real release without an uninstall on every device. The laptop's
copy of the real keystore stays (outside every repository) until M0.5h's run has proven the real
secrets work; it is deleted there, not here.
**Done when:** 1. *Behavioural:* the `release` environment holds four named secrets (the
throwaway key until M0.5d's last step), the repository level holds none, the owner holds a
backup of the real one, and a reader of `ops/RELEASING.md` can name them and find the digest.
2. *Verification:* the two `gh secret list` reads above; `git log -p` on the branch shows no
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
  fixture, plus the names check of M0.5c (2); run by the `build` job on every PR that touches
  the paths of M0.5b (which include `.github/scripts/**`).
- [ ] `.github/workflows/release-social.yml`: job `release` on `push: tags: [croft-social-v*,
  croft-social-dry-v*]`, `environment: release`, job-level `permissions: contents: write`
  (required: the default is read, V17), a `concurrency` group keyed on the tag with
  cancel-in-progress off, `fetch-depth: 0` on checkout. Steps, in order:
  1. refuse unless the tagged commit is an ancestor of `origin/main`;
  2. refuse unless the tag's version (prefix and any `-rc.<N>` stripped) equals the social
     `versionName` (VERSIONING.md:54);
  3. refuse if a release already exists for this tag, a draft included (`gh release view`);
  4. build exactly as M0.5b, with NO secret in the environment of any build step, so no cargo
     build script, proc-macro or Gradle plugin ever runs with the key or its passwords in reach;
  5. one signing step, the only step that is given the four secrets: decode the keystore into
     `$RUNNER_TEMP`, `apksigner sign` (build-tools 35.0.0, passwords passed by environment
     variable, D4) on the unsigned APK found by glob (`*-release-unsigned.apk`, D3);
  6. `check-signer.sh` on the signed file;
  7. then, and only then, `gh release create <tag> --verify-tag --latest=false` with the APK
     (a `croft-social-dry-v*` tag adds `--prerelease`). Social releases never take the "Latest"
     mark, which `ops/RELEASING.md` keeps for the newest validated calling build (V20).
  No step echoes, uploads as an artifact, or logs the keystore; the decoded keystore is removed
  in an `always()` step. The workflow has no `workflow_dispatch` trigger (Q7).
- [ ] A tag ruleset with a different rule per pattern (D2 (c)): on `croft-social-v*`, creation
  restricted to the bypass list and no update or deletion, so a published version can never be
  re-pointed; on `croft-social-dry-v*`, creation restricted and deletion allowed, because dry
  tags are always deleted after their run. *(external write, owner-approved; Q2)*
- [ ] Last, after the three refusals are watched: the four environment secrets are overwritten
  with the real key's values from stdin (`gh secret set <NAME> --env release`), and
  `gh secret list --env release` is read back (the updated-at times move; the repository-level
  list is still empty). That read-back proves the write happened, not that the values are
  right: the proof is M0.5h's passing run, and the laptop's copy of the real keystore is kept
  until then. *(external write, owner-present)*
**Call chain:** `git push origin croft-social-dry-v0.1.0-rc.<N>` → `release-social.yml` job
`release` → environment `release` admits the run → ancestor check → version check →
existing-release check → unsigned build → the signing step (the only one with secrets) →
`.github/scripts/check-signer.sh` → `gh release create`.
**Wiring test:** the job itself, watched through pushed tags, three times, each with its own
dry-run tag (`-rc.1`, `-rc.2`, `-rc.3`): (1) a tag on a commit not on `main` → refused at the
ancestor step; (2) a tag whose version disagrees with `versionName` → refused at the version
step; (3) a correct tag on `main` while the environment secrets still hold M0.5c's throwaway
keystore → signed by the wrong key, refused at `check-signer.sh` before anything is published.
Each refusal is a red run with the step named. Because (2) and (3) must get past step 1, a
vacuous ancestor refusal (for example from a shallow checkout) would show up as (2) or (3)
failing at the wrong step. The passing run is M0.5h.
**Depends on:** M0.5b, M0.5c; D1 (build-tools on the runner), D2, D4; Q2.
**Write-set:** `.github/workflows/release-social.yml`, `.github/scripts/check-signer.sh`,
`.github/scripts/test-check-signer.sh`.
**Shared-state contract:** the workflow never runs on `pull_request` with secrets in scope (the
`build` job has none); no build step has a secret in its environment; refusal runs use only
`croft-social-dry-v*` tags, which are deleted after (`git push --delete`), and publish nothing.
**Risks:** a workflow edited on a branch and tagged there would run the branch's copy of the
workflow; the ancestor check is inside that copy, so the real control is the environment and the
ruleset (D2 says exactly what they refuse). A third-party action in the signing job could read
the secrets; the job uses only `actions/checkout` and `actions/setup-java`, SHA-pinned, and
neither runs in the signing step. If `check-signer.sh` itself were broken, refusal (3) would
publish a throwaway-signed pre-release on a dry tag that nobody installs; it is removed by
delete, and no `croft-social-v*` tag is pushed before M2.6.
**Done when (met after PR 1 has merged; the tags must point at `main`):** 1. *Behavioural:*
three wrong pushes are refused, each for its stated reason, and none publishes or prints key
material. 2. *Verification:* `gh run list --workflow release-social.yml --repo
CroftCommunity/croft` shows the three failed runs; `gh run view <id> --log-failed` shows the
named step for each; `gh release list` shows nothing new;
`bash .github/scripts/test-check-signer.sh` passes locally and in the `build` job; the three dry
tags are gone (`git ls-remote --tags origin 'croft-social-dry-*'` prints nothing).
**Validation:** broad. Enforcement code: both fixtures through the mechanism that runs it, which
here is a pushed tag.

### M0.5e — The workspace registers know croft has two artifacts (step 7, meta-repo)

**Goal:** the version register and the scheme say what is true once a social tag exists.
**Changes (in the `CroftC` meta-repo, worktree `worktrees/release-path/CroftC`, its own PR):**
- [ ] `.claude/VERSIONING.md`: croft moves from single-artifact to two artifacts (`vX.Y.Z` the
  calling app, `croft-social-vX.Y.Z` the social app); `croft-social-dry-v*` named as ignored.
- [ ] `.claude/bin/deployed-versions.sh` with `test-deployed-versions.sh` and the regenerated
  `DEPLOYED.md` (one atomic unit): a croft social row from `latest_tag croft croft-social-v` and
  the social module's `versionName`; the test's fixture workspace gains a `croft` repository
  with tags and a social Gradle file (it has none today: the fixture builds only croft-stack);
  a test row proving a `croft-social-dry-v…` tag is ignored.
**Call chain:** `bash .claude/bin/deployed-versions.sh` → `body()` → the new row →
`latest_tag croft croft-social-v`; `workspace-audit.sh` check 18 compares the result with
`DEPLOYED.md`.
**Wiring test:** a new case in `test-deployed-versions.sh` asserting the generated body has a
social row and that a `croft-social-dry-v0.1.0-rc.1` tag does not appear in it. RED before the
generator changes.
**Depends on:** nothing in croft; lands before M0.5h's tags. The register is already out of
date for an unrelated row (V23, the tally session's): this part regenerates after that
session's change has landed, or, if it has not, names in its commit the tally rows the
regeneration carries along. `ListAgents` and the `worktrees/usage-measurement/CroftC` owner
first.
**Write-set:** `.claude/VERSIONING.md`, `.claude/bin/deployed-versions.sh` (+ its test and
`DEPLOYED.md`).
**Risks:** the generator writes beside the script, into whichever checkout runs it; run it from
the meta-repo worktree.
**Done when:** 1. *Behavioural:* asking "what is released" shows the social app as its own line,
empty until M2.6 publishes one. 2. *Verification:* `bash .claude/bin/test-deployed-versions.sh`
and `bash .claude/bin/workspace-audit.sh` pass (check 18 green, which it is not today, V23).
**Validation:** narrow. The generator's test and the audit.

### M0.5e2 — The meta-repo's sentences about signing and CI say what is true (step 8, meta-repo)

**Goal:** the workspace's auto-loaded orientation no longer says CI signed v0.5.0, no longer
plans the v0.6.0 cut on that key, and describes croft's workflows as they are.
**Changes (same meta-repo worktree and PR as M0.5e, its own commit):**
- [ ] `.claude/CLAUDE.md:75`: "where v0.5.0 was CI-signed" corrected.
- [ ] `.claude/CLAUDE.md:102-103`: "(2) the v0.6.0 cut from CI with the key that signed v0.5.0"
  replaced by the decision as it stands (parent decision 18: one new key signs both apps; the
  calling app moves to it at v0.6.0 with a planned uninstall on both phones) (V24).
- [ ] `.claude/CI-PATTERN.md:113`: the croft row's workflow count, and the release workflow's
  position on rule 9 as answered in Q7.
**Call chain:** documents only; `.claude/CLAUDE.md` is loaded into every session in the workspace.
**Wiring test:** `grep -nE 'CI-signed|CI signed|signed by CI' .claude/CLAUDE.md` and
`grep -n 'key that' .claude/CLAUDE.md` (the wrapped sentence's first line ends "with the key
that") return nothing. RED today (one hit each).
**Depends on:** D4 (the correction's evidence); Q7 for the CI-PATTERN line only.
**Write-set:** `.claude/CLAUDE.md`, `.claude/CI-PATTERN.md`.
**Risks:** a peer session editing `.claude/CLAUDE.md` § Current focus: `ListAgents` first.
**Done when:** 1. *Behavioural:* a new session reading the orientation is told the true signer
of v0.5.0 and the current plan for v0.6.0. 2. *Verification:* the two greps above;
`bash .claude/bin/workspace-audit.sh` passes.
**Validation:** narrow.

### M0.5f — croft's own version and changelog rules for a second artifact (step 7, croft)

**Goal:** croft's policy documents describe two artifacts before a second one is published.
**Changes:**
- [ ] `docs/VERSIONING.md`: the social artifact, its tag pattern and the dry-run form; that
  `versionCode` in CI is the workflow run number passed as a Gradle property (derived, never
  decided, monotonic); and the one way that number can go backwards, recorded as a rule: the
  workflow file `release-social.yml` is never renamed or recreated, because the counter is
  believed to start again and phones would refuse the next build as a downgrade (D2 (d)
  confirms).
- [ ] `CHANGELOG.md`: the `[Unreleased]` entry for this plan's work; a note that social releases
  use `## [croft-social X.Y.Z]` headings (V14); and the split rule for a file that two artifacts
  share: at a social cut, only the entries whose bold lead begins "Social app" move under the
  new `## [croft-social X.Y.Z]` heading; calling-app entries stay under `[Unreleased]` until the
  calling cut (today that section holds the calling app's D3 entries, pending v0.6.0).
**Call chain:** documents only. `release-social.yml`'s version step (M0.5d) is what enforces the
rule the document states.
**Wiring test:** none of its own; the check that catches these being wrong is
`bash .claude/bin/changelog-shape.sh` in the workspace audit and M0.5d's version refusal.
**Depends on:** M0.5d (documents what the workflow does).
**Write-set:** `docs/VERSIONING.md`, `CHANGELOG.md`.
**Risks:** none beyond drift from the workflow; written in the same PR.
**Done when:** 1. *Behavioural:* a reader can tell which tag releases which app, and which
changelog entries a social cut takes. 2. *Verification:* `bash .claude/bin/changelog-shape.sh`
passes for croft.
**Validation:** narrow.

### M0.5g — The "CI-signed" sentences are corrected (step 8, croft)

**Goal:** no croft document says CI signed v0.5.0, and the calling app's move to the new key has
a home.
**Changes:**
- [ ] `ops/JOURNAL.md:844`, `ops/RUNBOOK-two-device-call-test.md:950,980,1221`, `TODO.md:27`:
  each sentence gains a dated correction beside it (the journal and runbook are records of what
  was believed on the day, so the original words stay and the correction is marked), with D4's
  measured digests as the evidence.
- [ ] `TODO.md`: a row for what the v0.6.0 cut needs from this path (I10).
**Call chain:** documents only.
**Wiring test:** `grep -rnE 'CI-signed|CI signed|signed by CI' ops TODO.md` (the same pattern as
V11) returns only lines that carry the correction marker, and `grep -n 'v0\.6\.0' TODO.md`
returns the new row. RED today (five uncorrected lines; no row, V24).
**Depends on:** D4.
**Write-set:** `ops/JOURNAL.md`, `ops/RUNBOOK-two-device-call-test.md`, `TODO.md`.
**Risks:** line numbers drift (one already did: `TODO.md:21` became `:27` on 2026-12-21);
re-grep at execution, do not trust the numbers.
**Done when:** 1. *Behavioural:* the wrong fact cannot be read without its correction, and the
next reader of croft's to-do list sees what v0.6.0 owes the release path. 2. *Verification:* the
two greps above.
**Validation:** narrow.

### M0.5h — The dry run, on the Samsung, and whether an update keeps data (step 9, Success)

**Goal:** the whole path observed once, end to end, with the real key, by installing from the
release page.
**Changes:**
- [ ] `android/social/src/main/AndroidManifest.xml`: `android:allowBackup="false"`, matching the
  calling app (V6). It is here, before the data check, because it changes what survives.
- [ ] Push the next dry-run tag (say `croft-social-dry-v0.1.0-rc.4`) from a commit on `main`.
  *(external write: a pre-release)* This is the first run signed with the real key. If it goes
  red at the signing step or at `check-signer.sh`, the real secrets were written wrongly: they
  are rewritten from the laptop's copy of the real keystore, which still exists for exactly this
  reason, and the run is repeated with the next N.
- [ ] On the Samsung (TESTBED claim, device queue): uninstall the debug-signed social app,
  download the pre-release APK from the release page in the phone's browser and install it,
  create some state (a group and a message). Then push a second dry-run tag (`-rc.5`) from the
  same commit: a new run, so a higher `versionCode` with the same `versionName`. Install that
  build over the first and read the state back.
- [ ] Only now, after a green run signed by the real key: the laptop's copy of the real keystore
  is deleted, with the owner present. From here the offline backup is the only copy outside
  GitHub.
- [ ] Both dry-run tags and their pre-releases are deleted
  (`gh release delete <tag> --cleanup-tag --yes`).
- [ ] `ops/RELEASING.md` § Current: the run recorded (tags, digest, device, what survived, and
  what the phone showed at install).
**What the owner sees, written down before the run:** on the release page, a pre-release with
one APK, not marked Latest (v0.5.0 keeps that mark). On the phone, the launcher label is still
"Croft Social (dev)" even though this is a release build (V19): the name changes with the
social-app plan's A1b, and the "dev-only" wording with delivery-engine M2.6a. Installing from
the browser is expected to ask for permission to install unknown apps and may show a Play
Protect prompt; both are recorded as seen, since neither has been observed for this app.
**Call chain:** the M0.5d chain, ending at `gh release create` → the release page → the phone's
browser → the installer → `SocialActivity` reading its redb store.
**Wiring test:** the passing run of `release-social.yml` on the dry-run tag, with
`check-signer.sh` printing the recorded digest.
**Depends on:** M0.5a–g on `main`; M0.5e on the meta-repo's `main`; Q6 (if the release build
shares the development build's application id, this run's uninstall is what it costs).
**Write-set:** `android/social/src/main/AndroidManifest.xml`, `ops/RELEASING.md`.
**Risks:** the in-place update loses data for a reason nobody has named (the runbook §16 cause
was recorded as a signer difference and the signers were the same). If it does, the first real
release (M2.6) is blocked until the cause is known, and that is a finding, not a failure of this
plan. The Samsung's existing social app is debug-signed, so the first install is necessarily an
uninstall; its test state is lost and that is stated before the run.
**Done when:** 1. *Behavioural:* the Samsung runs a social app installed from the release page,
signed by the recorded key, and an update over it either keeps its data or the loss is recorded
with what was observed. 2. *Verification:* before the tags are deleted,
`gh release view croft-social-dry-v0.1.0-rc.5` shows a pre-release with one APK, not Latest, and
`apksigner verify --print-certs` on the downloaded asset prints the digest in
`android/social/release-signer.sha256`; `adb shell dumpsys package ing.croft.social` (or the
application id Q6 settles) shows the second build's `versionCode` above the first's; the run
record in `ops/RELEASING.md`; afterwards `gh release list` shows no dry-run release.
**Validation:** external write and device run: stated, supervised, read back.

### M0.5i — Close-out

Outcome Summary; Status; confirmation that no dry-run tag or pre-release remains (they are
always deleted, never kept); deferred work
(the calling app's move to this key at v0.6.0, now a croft `TODO.md` row from M0.5g; the triage
queue's supersession note at the parent's M0.7; the "dev-only" wording at the delivery-engine
plan's M2.6a); the State cell of this
plan's row in the parent's table of the family updated; the claim files removed; removal of
`worktrees/release-path` (both members); Discoveries, each answering
"which pass should have caught this?".

**Exit.** A dry-run tag produces a signed social APK whose certificate digest matches the
recorded one, installed on the Samsung from the release page; an unprotected ref is refused; the
six sentences are corrected. Not a normative claim; carries no A.9 tag.

## Open Questions

- **Q1 (owner; PHASE-GATED, before M0.5c).** The release key has to be made with you present,
  because you hold the one offline backup. When do we do that, and where will the backup live
  (a location, never the contents)? *Why gated:* M0.5c cannot start without it; nothing before
  it needs it.
- **Q2 (owner; PHASE-GATED, before M0.5c).** Should every signing run wait for your approval
  click in GitHub before the key is released to it, or is restricting who can push a release tag
  enough? *Why gated:* it decides how the `release` environment is configured, and since Pass 2
  the environment is created in M0.5c, before any secret is written; D2 supplies what each
  choice actually refuses.
- **Q3 (owner; ADVISORY).** `main` has no branch protection at all (V3). The workflow checks that
  a tagged commit is on `main`, but nothing restricts what reaches `main`. Turn protection on
  (required checks before merge) as part of this work, or leave it as it is? *Why advisory:* the
  release path works either way; it is a hardening choice outside the eight agreed items.
- **Q4 (owner; ADVISORY).** Checklist step 9 (an update keeps app data) was added by the reviewer
  and is not covered by decision 19, which names items 1–8. Keep it in this plan? *Why advisory:*
  it costs one extra install on the Samsung and guards the first real release.

- **Q6 (owner; PHASE-GATED, before M0.5b).** Today the development build and the future release
  build of the social app are the same app to Android (`ing.croft.social`), so only one of them
  can be on a phone at a time, and switching between them is an uninstall that wipes the app's
  identity and groups. Once M0.5h (and later every real release) installs the release build on
  the Samsung, each return to a development build for a device run costs that wipe, and the
  social-app plan's A1b expects both phones to show "Croft (dev)". The alternative is one line:
  the development build gets its own id (for example `ing.croft.social.dev`), so both sit side
  by side, as the calling and social apps already do. Which do you want? No existing decision
  settles it. *Why gated:* it is one line in the build file M0.5b writes, and it changes what
  you see on your phones.
- **Q7 (owner; ADVISORY).** The workspace's CI rule 9 says every publishing workflow keeps a
  manual start button that can really publish, for the day GitHub stops delivering pushes. For
  a workflow that holds the signing key that button has a cost: a manually started run sits on
  a branch, so the protected environment would have to hand the key to branch runs as well as
  tag runs. As written the plan has no manual button and records that as a deliberate
  exception for this one workflow. Keep the exception, or add the button? *Why advisory:* the
  release path works either way; the plan takes the narrower route until you say otherwise.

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
  `croft-social-v…-rc` tag would be read by the register as a release. Since Pass 2 the full
  form is `croft-social-dry-v<versionName>-rc.<N>`: the counter lets one version have as many
  dry runs as the refusals and the update check need, and the `-rc.` part is what the workspace
  changelog check already skips (V18), so that script needs no change. Dry tags and their
  pre-releases are always deleted after the run.
- Gradle never signs. The release build is unsigned and one workflow step signs it with
  `apksigner`, because that is the only arrangement in which no build script, proc-macro or
  Gradle plugin runs with the key in reach. It also removes the question of what a partial set
  of signing variables does.
- The secrets live in the `release` environment from their first write, never at repository
  level, and the environment is created before the secrets and before the workflow that names
  it, because a repository-level secret is readable by any workflow on any branch push.
- The laptop's copy of the real keystore is deleted only after M0.5h's green run with the real
  key, because the read-back after writing the secrets proves the write and not the values.
- Social releases are published with `--latest=false`, because `ops/RELEASING.md` already
  defines "Latest" as the newest validated calling build.
- croft's changelog does not declare `Contexts:` in this plan, because the workspace check
  would then grade every existing unprefixed entry in the file; the two artifacts are told
  apart by section heading and by the "Social app" lead on entries (M0.5f). Override welcome.
- The meta-repo work is two parts, M0.5e (the register and its generator) and M0.5e2 (three
  sentences), because together they were five files.
- The certificate digest is a committed file (`android/social/release-signer.sha256`), because a
  change to which key is trusted should be a reviewed diff, and a digest is not a secret.
- `versionCode` in CI is the workflow run number, because `docs/VERSIONING.md` says it is
  derived, never decided, and must only increase.
- The workflow refuses a tag whose commit is not on `main`, because nothing else ties a release
  to reviewed code while `main` is unprotected.
- Journal and runbook sentences are corrected by a dated note beside them, not rewritten,
  because those files record what was believed on the day.
- M0.5 is split into parts a–i (with M0.5e2); its nine checklist steps and its text are unchanged above them.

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

### Pass 2: Independent review — 2026-12-21
Reviewers: general-purpose, model fable passed explicitly, one per lens. Raw totals: A [0/8/3],
B [0/8/10], C [0/9/12]. Reports kept in the worktree's `grounding/pass2/` (lens B's was read
from the hand-back message). Vetting was done by the session that wrote this plan (a fork of
it), not a fresh context; every claim below was re-checked against the files or the live
settings before it entered the plan, and reviewer claims marked "from memory" entered only as
items for D1, D2, D3 or D4 to confirm.
**Found (merged):**
- The second dry-run build had no tag it could use (A1, B1, C4). Re-checked: `versionName` is
  `"0.1.0"` (`android/social/build.gradle.kts:36`), the version step refuses any other, and a
  re-run keeps its run number. The plain dry tag would also be flagged by the workspace
  changelog check while it exists (`changelog-shape.sh:44,64`, read).
- The real keystore's laptop copy was deleted before the real secrets were proven (A2).
  Re-checked in the plan text: the only read-back was `gh secret list`, which shows times, not
  values.
- The real-key overwrite did not name the environment, and M0.5c wrote the first secrets at
  repository level (A3, C2a). Re-checked: `gh secret set --help` shows `--env`; the plan's
  commands had only `--repo`.
- The four secrets were in the environment of the whole build (A4). Re-checked in the plan text.
- M0.5c did not say which key's digest is committed (C5); if it were the throwaway's, the third
  refusal would pass and publish.
- M0.5a's wiring test could not go green (C1). Re-run: `git check-ignore -q` with four paths
  exits 128.
- M0.5c's names check was placed in a pull-request job that cannot list secrets (C2b; the
  rights question is from memory and went to D2 (e)); the fix needs no API call.
- The `build` job's path filter missed `core/`, `ports/`, the lock and toolchain files and
  `.github/scripts/` (C3). Re-checked against the script: the library is built from the whole
  workspace.
- Abort, rerun and double-push were unspecified (A5); the ruleset wording contradicted the
  plan's own tag deletions (A6). `gh release create --help` confirms the draft-then-publish
  sequence; ruleset semantics went to D2 (c).
- What the owner sees was not written down (A7). Re-checked: the label is the literal
  `Croft Social (dev)` (`AndroidManifest.xml:26`); `ops/RELEASING.md:15-29,80` defines Latest;
  `gh release create --help` shows `--latest=false`.
- Delivery shape put M0.5h in two PRs; M0.5d's Done-when is only reachable after merge; the
  run-number reset on a renamed workflow (A8; the last is from memory, D2 (d)).
- The calling app's move to the new key had no receiving task, and a second superseded sentence
  was missed (B2). Re-read: `CroftC/.claude/CLAUDE.md:102-103`; `grep v0\.6\.0 TODO.md` empty.
- Two artifacts share one `[Unreleased]` with no split rule (B3). Re-read:
  `changelog-shape.sh:86-111` grades every entry once `Contexts:` is declared.
- CI-PATTERN rules 4, 5 and 9 were not addressed (B4). Re-read `CI-PATTERN.md:33-50,113`.
- `DEPLOYED.md` is already stale for the tally rows (B5). Re-run:
  `deployed-versions.sh --check` exits 1.
- Development and release builds share one application id (B6). Re-checked: no
  `applicationIdSuffix` anywhere; the social-app plan's A1b expects "Croft (dev)" on both phones.
- No claim for landing on `main` or for the release pins (B7). Re-read `COORDINATION.md:365-366`.
- D1 was too narrow (C7). Re-read the script `:53-56` and `Makefile:76`.
- M0.5e's write-set was five files and its test fixture has no croft repository (C8).
  Re-read `test-deployed-versions.sh:19-26`.
- M0.5g's grep was narrower than V11's (C9).
- Stale base and citations (B8, C6): `origin/main` is `a5a154f`, HEAD `4a7cb92`; the parent's
  rows 7, 18, 19 are at `:385`, `:396`, `:397`; the environments call returns an object.
**Dropped:**
- B1's proposal to add `changelog-shape.sh` and its test to M0.5e. The finding holds; the fix
  is not needed, because the chosen dry-tag form carries `-rc.`, which that script already
  skips (`:64`).
- A10's caveat about a partial set of signing variables, and risk target 5: no longer
  applicable, since Gradle has no signing configuration at all.
- B4's alternative of adding a manual dispatch path: not applied; it is the owner's choice (Q7),
  and the plan takes the narrower route meanwhile.
**Changed:**
- Dry-run tags are `croft-social-dry-v<versionName>-rc.<N>`, stated once in § Delivery shape;
  M0.5d's three refusals and M0.5h's two builds each take their own N; dry tags and
  pre-releases are always deleted after their run.
- M0.5b: no `signingConfigs`; wider path filter; workflow-level `contents: read`; concurrency;
  `android-local-properties.sh` step; depends on Q6.
- M0.5c: the environment is created first; secrets go into it and never to repository level;
  the digest file is the real key's; § Signing assigned here; the wiring test is two reads
  (owner-run list, and a names check in CI); depends on D2 and Q2.
- M0.5d: seven ordered steps with one signing step that alone holds secrets; an
  existing-release refusal; `--verify-tag --latest=false`; per-pattern ruleset; the overwrite
  names the environment; the laptop copy's deletion moved to M0.5h; Done-when marked
  after-merge; no manual trigger.
- M0.5e split into M0.5e and M0.5e2; the fixture gap, the stale register and the meta-repo
  worktree named.
- M0.5f: the changelog split rule and the never-rename rule for the workflow file.
- M0.5g: the same grep as V11; the v0.6.0 row in croft `TODO.md` (I10).
- M0.5h: two dry tags, the recovery path if the real secrets are wrong, the deletion of the
  laptop copy after the green run, what the owner sees, the read of `versionCode` on the phone.
- D1, D2, D3, D4 widened; V3, V4, V16 corrected; V17 to V25 added; Delivery shape gains three
  PRs, claims, the dry-tag rule and the half-published rollback.
- Open Questions: Q2 now gates M0.5c; Q6 (shared application id) and Q7 (manual start) added.
  Seven agent decisions added.
**Confirmed:**
- The throwaway-then-real order (risk target 6): no window in which a real tag publishes a
  throwaway-signed APK unless the digest gate itself fails, which the third refusal tests; no
  `croft-social-v*` tag is pushed before M2.6.
- A vacuous ancestor refusal would be exposed by refusals (2) and (3).
- V1, V2, V3, V5 to V15 as cited (lens C re-ran each); the six "CI-signed" locations; the five
  RED lines of M0.5g; the release lockfile configuration exists; `versionCode` as run number
  agrees with `docs/VERSIONING.md:61-67`; siblings M2.6a, M3.6, M4.7, M5.4 each name the version
  bump; no other open PR, worktree or claim touches this scope.
- Not re-measured by anyone: which certificate signed v0.5.0. It stays D4.

## Execution Log

(empty)

## Next pass

Paste: `/phase-plan pass3 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-release-path.md`

- **Plan:** the path above. **Pass file:** `skills/phase-plan/pass3.md`.
- **Base:** croft `origin/main` `a5a154f` (PR 38 merged); worktree HEAD `4a7cb92` plus this
  pass's edit; re-check with
  `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft rev-parse origin/main`.
  PRs open and carrying this work: croft #39, discovery #89.
- **Branch / worktree:** `claude/drystone-apply`, `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft`
  (plan edits only; the build's own worktrees, `worktrees/release-path/croft` and
  `worktrees/release-path/CroftC`, are created at M0.5a and M0.5e).
- **Commit OK:** none standing. The main session commits plan edits; push and PR without asking,
  ask before merging.
- **Locked decisions:** parent decisions 7, 18, 19 (one new key in GitHub secret storage signs
  both apps; this workflow signs social only on `croft-social-v*`; the calling app moves at
  v0.6.0; names recorded, values never; one offline backup held by the owner).
- **Open items:** Q1, Q2 (both before M0.5c), Q3, Q4, Q5 (in the owner walk as P1-1), Q6
  (before M0.5b), Q7; D1–D4, with D2 now carrying six reviewer claims that were from memory.
- **Risk targets for Pass 3 (quality gates), in order:** (1) TDD ordering in M0.5d: the script
  test and its three fixtures exist and fail before `check-signer.sh` is written, and the names
  check fails before the workflow reads the secrets; (2) can each wiring test fail: M0.5a's
  loop, M0.5b's contains-the-library step, M0.5e2's two greps, M0.5g's two greps, and the three
  refusal runs, each for the stated reason and not an earlier one; (3) mutation resistance of
  `check-signer.sh` (a comparison that always passes, an empty digest file, an APK with two
  signers); (4) the steps that are external writes (environment, secrets, ruleset, tags) each
  have a stated read-back, and M0.5c's order (environment, key, backup, digest, secrets) cannot
  be run out of order without a refusal; (5) the parts whose Done-when is only reachable after
  merge (M0.5d, M0.5h) are honest about what the PR's own checks prove; (6) the three-file
  limit after this pass's edits (M0.5b, M0.5d at three; M0.5e's atomic unit).
- **Deliverable and done-when:** a `Pass 3: Quality Gates` entry in the Review Log, with every
  gate answered from the plan text or turned into a change, and no BLOCKING question left
  unwalked.
