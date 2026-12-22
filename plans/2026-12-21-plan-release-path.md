# The release path — signed social-app releases from CI, then the calling app

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. Pass 1 and its gap-analysis step done 2026-12-21;
Pass 2 done 2026-12-21; Pass 3 done 2026-12-21; Q5 answered by the owner the same day: this plan waits on
the parent's ACCEPTED and starts after it. Cross-plan reconcile 2026-12-22 (Q3 answered by the owner;
sibling ids and hand-offs brought into agreement). This is one plan of a family; it was split out of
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
and worktree HEAD `4a7cb92`; and again in Pass 3 against `origin/main` `a5a154f` (unchanged) and
worktree HEAD `b62c14c`, when V26 to V33 were added from discovery tasks run by reading.
Anything not listed here is unverified and appears as a discovery task or an open question.

| # | Fact | How |
|---|---|---|
| V1 | The published v0.5.0 release carries one asset, `croft-call-0.5.0-rc.2-debug.apk`. | `gh release view v0.5.0 --repo CroftCommunity/croft --json assets` → one asset, that name. |
| V2 | croft has two workflows, `ci.yml` (name `gate`; jobs `gate`, `core-purity`, `ports-and-ffi`, `shell-apple`) and `security.yml`. Neither builds an APK or reads a secret. | `ls .github/workflows`; `ci.yml` read in full. |
| V3 | The repository has no environments, no rulesets and no Actions secrets, and `main` has no branch protection. The repository is public; the organisation is on the free plan. | `gh api repos/CroftCommunity/croft/environments` → `{"total_count":0,"environments":[]}`; `…/rulesets` → `[]`; `gh secret list` → empty; `…/branches/main/protection` → 404 "Branch not protected"; `gh api repos/CroftCommunity/croft --jq .visibility` → `public`; `gh api orgs/CroftCommunity --jq .plan.name` → `free`. The branch-protection half of this row is as read on 2026-12-21 and is replaced by V34; the rest was read again on 2026-12-22 and stands. |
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
| V26 | (D4, run in Pass 3.) The published v0.5.0 asset is signed by this laptop's Android debug keystore: one signer, `C=US, O=Android, CN=Android Debug`, certificate SHA-256 `c847c33126c7c553c069192e3dabac639207e7cb0bd9590dfc1db92a346ace22`; the laptop's `~/.android/debug.keystore` (alias `androiddebugkey`) prints the same 32 bytes. The two tools print one digest in two forms: `apksigner` as 64 lowercase hex characters, `keytool` as upper-case pairs joined by colons (`C8:47:C3:…:CE:22`). | `gh release download v0.5.0 --repo CroftCommunity/croft` into an empty scratch directory; `apksigner verify --print-certs <apk>` (build-tools 35.0.0) → exit 0 and four lines: `Signer #1 certificate DN: …`, `Signer #1 certificate SHA-256 digest: <64 hex>`, `Signer #1 certificate SHA-1 digest: …`, `Signer #1 certificate MD5 digest: …`; `keytool -list -v -keystore ~/.android/debug.keystore -storepass android` → `SHA256: C8:47:…:CE:22`. 2026-12-21. |
| V27 | (D4.) `apksigner sign` takes each password from a named environment variable: `--ks-pass env:<NAME>` and `--key-pass env:<NAME>`. Without `--key-pass` it tries the store password and then PROMPTS, which on a runner is a hang, so both flags are always given. | `apksigner sign --help` (build-tools 35.0.0), 2026-12-21. |
| V28 | (D1.) `ubuntu-latest` is Ubuntu 26.04. Its published image (version `20261214.36.1`) carries NDK `29.0.14206865` (not the default; the default is `27.3.13750724`), so its path is `/usr/local/lib/android/sdk/ndk/29.0.14206865`; build-tools `35.0.0` (so `/usr/local/lib/android/sdk/build-tools/35.0.0/apksigner` and `zipalign`); `ANDROID_SDK_ROOT` and `ANDROID_HOME` both `/usr/local/lib/android/sdk`, which is what both `env/` scripts read first; rustup 1.29.3 with Rust 1.100.1 as its default, so the pinned 1.97.1 and its Android target are installed by `rustup show` reading `rust-toolchain.toml`, the step `ci.yml`'s `gate` job already uses before `make gate` (which runs `env/android-local-properties.sh`). No `sdkmanager` install is needed. A published list, not a run: M0.5b's first green job is the observation. | `actions/runner-images` `README.md:23` (the label) and `images/ubuntu/Ubuntu2604-Readme.md:9,125-128,224,231,236-241`, read through `gh api`; `.github/workflows/ci.yml`; 2026-12-21. |
| V29 | `android/social/src/main/jniLibs/*/libcroft_ffi.so` is ignored by git, so an APK assembled on a runner without the FFI build step contains no native library. That is the refuse fixture for M0.5b's contains-the-library step. | `git check-ignore -v android/social/src/main/jniLibs/arm64-v8a/libcroft_ffi.so` → `.gitignore:36`. |
| V30 | (D2 a, b.) "Running a workflow that references an environment that does not exist will create an environment with the referenced name", with no protection rules or secrets. "Secrets stored in an environment are only available to workflow jobs that reference the environment", and where approval is required not until a reviewer approves. Deployment branch and tag rules, environment secrets and required reviewers are all available to a public repository on a free plan; a tag pattern is entered as its own rule and matched against the run's `GITHUB_REF`. The documentation does not say what a run on a non-matching ref looks like. | GitHub Docs, "Managing environments for deployment" and "Deployments and environments" reference, read 2026-12-21. |
| V31 | (D2 c.) A ruleset's rules ("Restrict creations", "Restrict updates", "Restrict deletions"; each lets only bypass actors do that to a matching tag) apply to every pattern the ruleset targets, and rulesets that target the same tag are added together, most restrictive wins. Two patterns treated differently therefore need TWO rulesets. Rulesets are available on croft as it stands. | GitHub Docs, "Available rules for rulesets" and "About rulesets", read 2026-12-21; `gh api repos/CroftCommunity/croft/rulesets` → `[]` (HTTP 200) where the private `croft-stack` answers 403 "make this repository public to enable this feature". |
| V32 | (D2 d.) `github.run_number` "begins at 1 for the workflow's first run, and increments with each new run. This number does not change if you re-run the workflow run." The documentation says nothing about a renamed or recreated workflow file. | GitHub Docs, contexts reference, read 2026-12-21. |
| V33 | `chasemp` is the only collaborator on croft, with the admin role. No second human account exists to play "someone outside the bypass list". | `gh api repos/CroftCommunity/croft/collaborators`, 2026-12-21. |
| V34 | Since the owner's decision of 2026-12-22 (Q3), croft `main` has branch protection with three required checks, `gate`, `core-purity` and `ports-and-ffi`: a red run blocks the merge (the repository's admin can override, `enforce_admins` is off). `shell-apple`, `security / deps` and `security / secrets` are not required and stay advisory. The branch need not be up to date before merging (`strict: false`); force pushes and deletion of `main` are off. It is classic branch protection, not a ruleset: the repository still has no rulesets, so the two tag rulesets of M0.5d will be its only ones and their read-backs are unchanged. It says nothing about tags, environments or secrets. | `gh api repos/CroftCommunity/croft/branches/main/protection` → `required_status_checks.contexts` `["gate","core-purity","ports-and-ffi"]`, `strict` false, `enforce_admins.enabled` false, `allow_force_pushes.enabled` false, `allow_deletions.enabled` false; `gh api repos/CroftCommunity/croft/rulesets` → `[]`; `gh api repos/CroftCommunity/croft/rules/branches/main` → `[]`. 2026-12-22. |

Not observed live (carried as risks): a signing step refusing on a wrong digest; an environment
refusing a ref, and where that refusal appears; a ruleset refusing a tag push, and its wording;
what `github.run_number` does after a workflow file is renamed; what a half-finished
`gh release create` leaves; an in-place update keeping or losing app data. The first three are
watched in M0.5d, the last in M0.5h.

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
| I7 | `CLAUDE.md` (croft, `:74` "dev-only module"), `README.md:87`, `android/settings.gradle.kts:25`, `android/social/build.gradle.kts:1` | "dev-only" stops being true when the first social release is published. That release is the delivery-engine plan's M2.6c (the real tag), not this plan; the dry run here publishes a pre-release only. Handed to the delivery-engine plan's M2.6a, which lands the wording fix before any tag of that release | not this plan; delivery-engine M2.6a |
| I8 | discovery `alpha/plans/2026-09-14-plan-workspace-triage-queue.md:35` | a supersession note pointing at parent decision 18 | not in any write-set here (a fourth repository); handed to the parent's M0.7 |
| I9 | `CroftC/.claude/TESTBED.md:51` (a reinstall resets identity) | re-worded only if M0.5h names the cause | M0.5h, PHASE-GATED on its result |
| I10 | `TODO.md` (croft) | a row for what the v0.6.0 cut needs from this path: a calling job in the release workflow, the `v*` pattern added to the environment and ruleset, and the planned uninstall on both phones with `self` re-published (`CroftC/.claude/TESTBED.md:48-51`). The triage queue row that held this is marked superseded by the parent's M0.7, so without this row the move has no home | M0.5g |

## Delivery shape

- **PRs:** three. PR 1 in croft from `claude/release-path` carries M0.5a–d, f, g, one commit per
  part, plus the RED commits M0.5b and M0.5d name: a test or a check is pushed before the code
  it grades, its red `release-social / build` run is the evidence that it can fail, and the run
  id goes into the Execution Log beside the green one. PR 2 in the `CroftC` meta-repo (worktree `worktrees/release-path/CroftC`) carries M0.5e
  and M0.5e2. PR 3 in croft carries M0.5h in two commits that land at two times, because a tag
  builds what is on `main`: the manifest edit is pushed and merged BEFORE M0.5h's first tag (the
  dry run must be of the build that has it), and the run record is pushed to a second small pull
  request after the run. Merge order: PR 1 first (the workflow must be on `main` before a tag
  can run it; M0.5d's refusal runs and M0.5h's passing run are therefore after-merge steps, and
  their Done-when lines are met after the merge, not in the PR); PR 2 before M0.5h's dry-run
  tags, so the generator has its social row when the first real tag exists; PR 3's manifest
  commit before those tags too; the run record last.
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
  (`gh release delete <tag> --cleanup-tag --yes`); none is ever kept. "The run that needed
  them" is the whole device run, and this plan sets no shorter limit: the delivery-engine
  plan keeps its M4 dry-run build on the phones through M4.3b and M4.6, which take days, and
  deletes that tag once M4.7's real tag is read back. Nothing here is in the way of that: a
  dry tag is outside the lock ruleset, the changelog check and the version register (M0.5d,
  V18, M0.5e). Sibling release tasks
  that say "the dry-run tag first" (delivery-engine M2.6b, M4.7; identity-and-pairing M3.6;
  helpers M5.4) use this form with their own version and the next N.
- **Probe refs (M0.5d only):** two refusals belong to GitHub's settings and not to the workflow
  file, so they are watched from refs made for the purpose and removed in the same task: a
  branch `claude/release-path-probe` (never merged, deleted after its run) and a tag
  `croft-social-lockprobe-v0.0.0-rc.1`. Neither matches `croft-social-v*` or
  `croft-social-dry-v*`, so neither starts the release job on `main`; the `-rc.` keeps the
  changelog check quiet (V18) and the version register reads only `croft-social-v` (M0.5e).
- **Gate:** croft's declared gate is `make gate`, run with
  `PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"` (bare `cargo` is
  Homebrew's). CI jobs on every PR: `gate`, `core-purity`, `ports-and-ffi`, `shell-apple`,
  `security / deps`, `security / secrets`. Of these, `gate`, `core-purity` and `ports-and-ffi`
  are required checks on `main` since 2026-12-22 (Q3, V34): a red run blocks the merge (the
  repository's admin can override). `shell-apple` and the two security scans are advisory.
  This plan's own `release-social / build` check (M0.5b) is not among the three, so its red
  runs block nothing by themselves: the RED commits of M0.5b and M0.5d turn only that check
  red, and PR 1 is merged with it green on the session's rule and the owner's word. The
  meta-repo's check is
  `bash .claude/bin/workspace-audit.sh` and `bash .claude/bin/test-deployed-versions.sh`.
- **Manual, external and owner-present steps:** generating the keystore; writing four Actions
  secrets; creating the `release` environment and the two tag rulesets; pushing the dry-run
  tags and the two probe refs of M0.5d;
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

- [x] **D1: Does GitHub's `ubuntu-latest` runner carry NDK `29.0.14206865`, and at what path?**
  - **Result (Pass 3, by reading; V28):** yes, at `/usr/local/lib/android/sdk/ndk/29.0.14206865`;
    build-tools `35.0.0` is present; the pinned Rust comes from `rustup show`; nothing is
    installed with `sdkmanager`. Left for execution: nothing to probe. M0.5b's first green job
    is where the published list is seen to be true, and if the image has moved by then the job
    fails at the script's own "NDK toolchain missing" line, which names the path.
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
- [x] **D2: What do a tag ruleset and an environment restrict on a public repository in a
  free-plan organisation, and what does a refusal look like?**
  - **Result (Pass 3, by reading):** (a) confirmed, V30; (b) confirmed, V30; (c) confirmed with
    a change, V31: two rulesets, not one with two rules; (d) confirmed for new runs and re-runs,
    V32; the documentation is silent on a renamed file, so M0.5f states the never-rename rule
    as a precaution and not as a known fact; (e) dropped: the secrets API documentation does
    not say whether a job token may list secret names, and no step depends on the answer
    (M0.5c's list is owner-run, its CI check reads two files); (f) is V20 plus § Delivery
    shape's rollback line, and stays "not observed live". What each refusal LOOKS like is not
    in the documentation: M0.5d watches both (refusals 4 to 6) and records the wording.
    Left for execution: nothing to probe before M0.5c.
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
- [x] **D3 — ✅ ANSWERED 2026-12-22: yes.** On `main` at `68cd186`, after `make bindings` and
  `make ffi-android`: `./gradlew :social:assembleRelease` succeeds on Android's defaults and
  writes `android/social/build/outputs/apk/release/social-release-unsigned.apk` (30,200,107
  bytes), which contains `lib/arm64-v8a/libcroft_ffi.so` (22,491,000 bytes).
  `zipalign -c -v 4` (build-tools 35.0.0) reports "Verification succesful", exit 0, so the
  file is already aligned; `zipalign -c -P 16 -v 4` also passes, so the native libraries sit
  at 16 KB offsets inside the package. `apksigner verify --print-certs` on it prints two
  lines, "DOES NOT VERIFY" and "ERROR: Missing META-INF/MANIFEST.MF", exit code 1; that text
  is committed as `.github/scripts/fixtures/apksigner-verify-unsigned.txt`.
  Three things the probe found that the task did not ask: (1) `make ffi-android` exits
  non-zero when no emulator is running, after building and installing the library, so the
  workflow must pass `--no-emulator` as this task already says; (2) the package also carries
  `libjnidispatch.so` for six other ABIs (armeabi, armeabi-v7a, mips, mips64, x86, x86_64),
  about 0.8 MB of libraries for platforms `libcroft_ffi.so` is not built for; (3) the 16 KB
  check above is the package's zip alignment only. The Pixel's warning of 2026-12-22 ("isn't
  16 KB compatible … RELRO alignment check failed", `ops/RUNBOOK-s2-two-device-sealed-chat.md`)
  is about the load segments inside `libcroft_ffi.so` and `libjnidispatch.so`, which this
  check does not read; `TODO.md` carries it.
  **D3: Does `./gradlew :social:assembleRelease` produce an APK today, unsigned?**
  - **Probe:** in the release-path worktree, after `make bindings` and `make ffi-android`
    (with `--no-emulator`), run it and list the outputs. No `buildTypes` block exists (V5), so
    this runs on Android's defaults.
    Then `zipalign -c -v 4` on that output (M0.5d signs it with `apksigner` directly, which
    needs an aligned file).
    Then `apksigner verify --print-certs` on the same unsigned file, keeping its exact output
    and exit code: that text is the unsigned fixture of M0.5d's script test, so the fixture is
    what the real tool says and not a guess at it.
  - **Success criteria:** an `…-release-unsigned.apk` containing `lib/arm64-v8a/libcroft_ffi.so`,
    its exact file name, and whether it is already aligned; the unsigned verify output and exit
    code; or the first error.
  - **Disposition:** keep-as-fixture for the unsigned verify output (a text file under
    `.github/scripts/fixtures/`, part of M0.5d's test unit); the build output itself is
    throwaway. *Feeds:* M0.5b, M0.5d. Not run in Pass 3: it is a build, and planning passes do
    not build.
- [x] **D4: Which certificate signed the published v0.5.0 asset, and how is a digest read?**
  - **Result (Pass 3, run; V26, V27):** the laptop's debug keystore signed it; the two digests
    are equal. The plan's central fact is now measured. The four-line `apksigner` output of V26
    is the signed fixture's shape. Left for execution: nothing.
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

**Done when:** D1–D4 are recorded in Verified Assumptions and Q2 has its facts. After Pass 3
only D3 is left to run; D1, D2 and D4 are recorded (V26 to V32).

### M0.5a — Keystore files cannot be committed (checklist step 1)

**Goal:** before any keystore exists anywhere, git refuses to see one. Also creates the worktree.
**Changes:**
- [ ] `git -C croft worktree add ../worktrees/release-path/croft -b claude/release-path`, with
  its `FEATURE.md`.
- [ ] `.gitignore`: rows `*.jks`, `*.keystore`, `keystore.properties`.
**Call chain:** `git status` / `git add <path>` in the repository → `.gitignore` → the new rows.
**Wiring test:** `for f in x.jks x.keystore keystore.properties android/keystore.properties; do
git check-ignore -q "$f" || exit 1; done` (one path per call: `-q` refuses several, V4).
RED today (exit 1 at the first path, V4; re-run in Pass 3, each of the four paths exits 1);
GREEN when the loop exits 0. The other side, which must stay true so the rows are not simply
"ignore everything": `git check-ignore -q android/social/build.gradle.kts` and
`git check-ignore -q android/social/release-signer.sha256` each exit 1 (not ignored; M0.5c
commits the second). Order: the loop is run and seen to fail in the new worktree before the
rows are written.
**Depends on:** parent M0.6 (ACCEPTED).
**Write-set:** `.gitignore`.
**Risks:** a keystore under another extension (`.p12`, `.pfx`). Step 2 keeps the file outside
every repository, which is the real control; these rows are the backstop.
**Done when:** 1. *Behavioural:* a keystore file dropped into the tree does not appear in
`git status` (watched once: `touch x.jks; git status --porcelain x.jks` prints nothing; the file
is then removed). 2. *Verification:* the wiring command above exits 0 and the two not-ignored
reads exit 1.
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
  `Cargo.toml`, `Cargo.lock`, `rust-toolchain.toml`, `ops/RELEASING.md` (everything the library
  and the APK are built from, the scripts the job tests, and the document M0.5c's names check
  reads). Steps: `rustup show` to install the pinned toolchain so the script's rustup check
  passes (V22, V28), the NDK and build-tools already on the image (V28; nothing installed),
  `env/build-croft-ffi-android.sh --no-emulator`, `env/gen-kotlin-bindings.sh`,
  `env/android-local-properties.sh`, `./gradlew :social:assembleRelease`, then a step that
  fails unless the APK contains `lib/arm64-v8a/libcroft_ffi.so`. Actions pinned by SHA (the
  repository requires it, V17), `timeout-minutes` set, a per-ref `concurrency` group on this job
  (`.claude/CI-PATTERN.md` rules 4 and 8, `.claude/SUPPLY-CHAIN.md`).
**Call chain:** a pushed PR → `release-social.yml` job `build` →
`env/build-croft-ffi-android.sh --no-emulator` → `cargo build --release -p croft-ffi --target
aarch64-linux-android` → `android/social/src/main/jniLibs/arm64-v8a/libcroft_ffi.so` →
`env/gen-kotlin-bindings.sh` → `./gradlew :social:assembleRelease` → the unsigned APK.
**Wiring test:** the `build` job on this part's own PR, with its contains-the-library step.
**Order, test first, each push a run that is watched (run ids to the Execution Log):**
1. *RED 1, the job exists and the script is unchanged.* The workflow is pushed with all its
   steps; the job fails at the script's "NDK toolchain missing: …/darwin-x86_64" line (V7; that
   refusal comes before any rustup call). Shows: the job runs the real script on a pull request.
2. *RED 2, the contains-the-library step can refuse.* The script's host fix is pushed, with the
   `env/build-croft-ffi-android.sh` step left out of the workflow for this one commit. Gradle
   assembles an APK with no native library (V29) and the job must fail AT the contains step,
   with its line `release-social: REFUSED contains-library: lib/arm64-v8a/libcroft_ffi.so not
   in <apk>`. If the job is green here, the step is vacuous and is fixed before going on.
3. *GREEN.* The step is restored; the job passes and its listing names the library.
The contains step refuses on three things, each with its own line: no file matches
`*-release-unsigned.apk`; more than one matches; the one APK lacks the library. It reads the
APK's own listing (`unzip -l`), never the `jniLibs` directory, because the question is what
shipped inside the file.
**The script's host refusal has both fixtures in the same job:** the pass is the build itself
on Linux (and `make ffi-android` on this laptop for macOS, unchanged); the refuse is one extra
step that runs the script with a stub `uname` first on `PATH` printing `FreeBSD`, and fails
unless the script exits non-zero with `refusing: unsupported host FreeBSD (darwin and linux
only)`. Watched red in RED 1 (the unchanged script does not print that line).
**Logging:** the job prints, as plain lines a reader of the run can search for, the NDK path it
used, `rustup which rustc`, the APK's file name and size, and the listing line for the library;
the script keeps `set -euo pipefail` and gains no `set -x`.
**Depends on:** M0.5a; D1, D3; Q6 (whether the release build keeps the application id the
development build uses; it decides one line of the `release` build type).
**Write-set:** `env/build-croft-ffi-android.sh`, `android/social/build.gradle.kts`,
`.github/workflows/release-social.yml`.
**Risks:** the script also installs the library into `android/app` (V7); harmless in CI, and the
calling APK is not built here. A release build may strip or shrink differently from debug
(D3 says). The job is slow (a full release build of the iroh stack); size the timeout from the
first run. The emulator load is skipped in CI: "it built" is not "it loads", and the load is
proven only by M0.5h's install. The social-app plan's A1b also edits this module's manifest and
resources. Only A1b's release-label check waits on this part (it needs the `release` build
type); its debug label waits on nothing here and may land first. M0.5h's one-attribute
manifest edit rebases over whichever of the two landed.
**Done when:** 1. *Behavioural:* a PR touching the social app, the core, the ports or the
scripts shows a `release-social / build` check that produced an unsigned APK with the native
library inside. 2. *Verification:* `gh pr checks <n> --repo CroftCommunity/croft` shows `build`
pass, and the job log's listing line names `lib/arm64-v8a/libcroft_ffi.so`; the Execution Log
holds the two red run ids and the green one, each with the step it stopped at.
**Checkpoint:** after GREEN, `make ffi-android` on this laptop still passes (the macOS path is
unchanged) and `make gate` is green, before M0.5c begins.
**Validation:** moderate. The check is watched failing twice for two different stated reasons,
then passing; `make gate` locally under the pinned toolchain because the Gradle file changed.

### M0.5c — The key exists, outside every repository, and its names are recorded (steps 2, 3)

**Goal:** one release key, in GitHub Actions secret storage, with one offline backup held by the
owner, and a written record of names and of the certificate digest.
**Changes, in this order:**
- [ ] The `release` environment is created first, restricted to the two tag patterns per D2 and
  configured per Q2, before any secret exists and before any workflow names it (V30: a
  workflow that names a missing environment gets one created for it with no protection). So
  M0.5b's workflow file, which lands earlier, has no `environment:` line at all; M0.5d adds it.
  *(external write, owner-approved; the name, the two tag patterns and the Q2 setting stated
  first, then created, then read back with `gh api repos/CroftCommunity/croft/environments`
  (one environment, `release`, its deployment policy set to selected patterns) and
  `gh api repos/CroftCommunity/croft/environments/release/deployment-branch-policies` (exactly
  two rules, both of type tag, `croft-social-v*` and `croft-social-dry-v*`, and no branch
  rule). Both read-only commands return "no environment" today, V3.)*
- [ ] The real keystore is generated in a directory outside `~/git` with the owner present; it
  never enters a working tree. *(external, owner-present; Q1)*
- [ ] The owner takes the offline backup of the real key, and confirms it opens.
- [ ] `android/social/release-signer.sha256`: the REAL key's certificate SHA-256 digest, one
  line of exactly 64 lowercase hex characters, the form `apksigner` prints. `keytool` prints the
  same bytes as upper-case pairs joined by colons (V26), so the line is written by lower-casing
  and removing the colons, and M0.5d's script refuses a file in any other shape (it does not
  tidy one up). The owner reads the `keytool` line aloud or on screen against the file before
  it is committed; that comparison is the only independent source for this value. A digest is
  public by nature (it is in every APK), so it is committed. The throwaway key's digest is
  never recorded anywhere: M0.5d's third refusal means something only because this file names
  the real key from its first commit.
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
  Added by the spec alignment pass (2026-12-22, AL-57): the section also carries one rule
  for what a release may say. No release text of the social app (release notes, the
  `CHANGELOG.md` entry, the README) claims wire interoperability with any other
  implementation, because the profile says "until the `[gates-release]` register is pinned,
  no implementation can claim wire interoperability" (profile:98-99), and a deviation is "a
  declared attribute on the sheet, never a silent exception" (P2:1688). The rule lifts when
  the register is pinned, by an edit to this section that cites the pin.
**Call chain:** none in code yet; M0.5d's workflow reads the four names and the digest file. Until
then this part is connected only by `ops/RELEASING.md` naming them.
**Wiring test:** two reads. (1) Owner-run, local, with the session watching:
`gh secret list --env release --repo CroftCommunity/croft` lists exactly the four names
`ops/RELEASING.md` records, and `gh secret list --repo CroftCommunity/croft` (repository level)
lists none. RED today (V3: no environment, no secrets). This cannot run in a pull-request job
(it is kept out of CI on purpose; whether a job token could list names is not documented, D2
(e)). (2) In CI, from M0.5d on: a check in `.github/scripts/test-check-signer.sh` that the SET
of names in `ops/RELEASING.md` § Social releases equals the SET of `secrets.*` names
`release-social.yml` reads (sets compared, not counts; `secrets.GITHUB_TOKEN` excluded by
name); it needs no secret and no API call. It has both fixtures: against the two real files it
must pass; against a copy of the document with one name removed, and against a copy with one
extra name, it must refuse and print the name that differs. It is RED in the `build` job when
first pushed in M0.5d, because the workflow then reads no secret and the document names four.
**Preconditions, each a read that is made before the write it guards, so the order cannot be
skipped quietly:** before the keystore is generated, M0.5a's loop exits 0 on the branch and the
target directory is outside every repository (`git -C <dir> rev-parse` fails); before the
digest file is committed, the owner has said the backup opens (recorded in the Execution Log
with the time, no location beyond what Q1 allows); before any secret is written, the two
environment reads above show `release` with its two tag rules; after the secrets are written,
the two `gh secret list` reads.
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
2. *Verification:* the two `gh secret list` reads above; the two environment reads; the digest
file matches `^[0-9a-f]{64}$` and is one line; `git log -p origin/main..HEAD` on the branch,
read in full and not through `head`, shows no keystore and no value.
**Validation:** external write. Each write is stated first with exactly what will be created
(names and patterns, never values), done with the owner watching, and read back before the
next one starts. Re-running any step is safe: `gh secret set` overwrites, and the environment
call is idempotent.

### M0.5d — Signing, behind refusals (steps 4, 5, and the rest of 6)

**Goal:** a pushed `croft-social-v*` tag builds, signs, checks the signer against the recorded
digest, checks the tag against the manifest version, and publishes; anything else is refused.
**Changes:**
- [ ] **First, and pushed alone so its red run is seen:** `.github/scripts/test-check-signer.sh`
  with its fixture files under `.github/scripts/fixtures/`, run by the `build` job on every PR
  that touches the paths of M0.5b (which include `.github/scripts/**`). At this commit the two
  scripts below do not exist and the workflow reads no secret, so the `build` job is red at this
  step for three stated reasons (signer script missing, version script missing, names differ).
  It drives each script only through its command line, the same one the workflow uses, with a
  stub `apksigner` first on `PATH` that prints a fixture's text and returns its exit code. The
  stub answers as the real tool was seen to answer: the signed text is V26's four lines, the
  unsigned text and exit code are D3's recording. Named cases for `check-signer.sh`, each
  saying what it catches:
  1. signed by the recorded digest → exit 0, prints `release-social: signer ok <digest>`;
  2. the same output with ONE hex character of the digest changed → non-zero, both digests
     printed (catches a comparison that always passes, or one that compares a prefix);
  3. the unsigned fixture (the tool's non-zero exit) → non-zero, "no signer" (catches reading
     text and ignoring the tool's exit code);
  4. the tool exits 0 but prints no `SHA-256 digest` line → non-zero (catches "empty equals
     empty" when the digest file is also empty);
  5. two signers (`Signer #1` and `Signer #2`), the first one the recorded digest → non-zero,
     "expected exactly one signer" (catches reading only the first line);
  6. the recorded digest appears only on the `SHA-1` or `MD5` line → non-zero (catches a loose
     match on any line);
  7. the digest file missing, empty, two lines, in upper case, or in `keytool`'s colon form →
     non-zero each, naming the file and the shape wanted (`^[0-9a-f]{64}$`, one line); the
     script refuses and does not tidy the value;
  8. no APK path given, or a path that does not exist → non-zero.
  Named cases for `check-tag-version.sh <tag> <gradle file>` (the gradle literal is
  `versionName = "0.1.0"` today, V5): `croft-social-v0.1.0` passes; `croft-social-dry-v0.1.0-rc.1`
  and `-rc.12` pass; and each of these is refused with the tag and the `versionName` printed:
  `croft-social-v0.1.1`, `croft-social-v0.1.0.1`, `croft-social-v0.1`, `croft-social-v0.1.0-rc.1`
  (a real tag never carries a candidate suffix: the register would read it as a release),
  `croft-social-dry-v0.1.0` (a dry tag always carries one, V18), `croft-social-dry-v0.1.0-rc.`,
  `croft-social-dry-v0.1.0-rc.x`, `v0.1.0`, an empty tag, and a gradle file with no
  `versionName` line or with two.
  Plus the names check of M0.5c (2) with its three fixtures.
- [ ] `.github/scripts/check-signer.sh <apk>`: runs `apksigner verify --print-certs`, requires
  exit 0 and exactly one signer, compares that signer's `SHA-256 digest` line with
  `android/social/release-signer.sha256`, and exits non-zero with both digests printed on any
  difference. `set -euo pipefail`; no fallback of any kind.
- [ ] `.github/scripts/check-tag-version.sh <tag> <gradle file>`: the version rule of step 2
  below as a script, so its edges are tested on every pull request and not only when a tag is
  pushed.
- [ ] **Mutation step, before this part is called done** (shell has no mutation tool here, so
  by hand): the green state is committed first; `git status --porcelain .github/scripts` prints
  nothing; then one change at a time, the test run after each, and the file put back with
  `git checkout HEAD -- <path>` only after that status check is empty again. At least: the
  digest comparison made always-true; the exit-code check on `apksigner` removed; the
  one-signer check removed; the match loosened from the `SHA-256` line to any line; the
  digest-file shape check removed; in the version script, the `-rc.<N>` requirement on dry tags
  removed and the comparison changed from equal to prefix. Every one must turn
  `test-check-signer.sh` red. A survivor is either given a named case above or written down as
  equivalent with the reason, in the Execution Log. The full test is run once more after the
  last restore.
- [ ] `.github/workflows/release-social.yml`: job `release` on `push: tags: [croft-social-v*,
  croft-social-dry-v*]`, `environment: release`, job-level `permissions: contents: write`
  (required: the default is read, V17), a `concurrency` group keyed on the tag with
  cancel-in-progress off, `fetch-depth: 0` on checkout. Steps, in order:
  1. refuse unless the tagged commit is an ancestor of `origin/main`
     (`git merge-base --is-ancestor "$GITHUB_SHA" origin/main`; exit 1 is the refusal, and any
     other non-zero exit, such as a missing ref, is also a failure, with its own words);
  2. refuse unless the tag's version (prefix and any `-rc.<N>` stripped) equals the social
     `versionName` (VERSIONING.md:54), by `check-tag-version.sh`;
  3. refuse if a release already exists for this tag, a draft included (`gh release view`;
     only "release not found" lets the run continue, and any other failure of that command,
     such as a network error, stops the run rather than being read as "none exists");
  4. build exactly as M0.5b, with NO secret in the environment of any build step, so no cargo
     build script, proc-macro or Gradle plugin ever runs with the key or its passwords in reach;
  5. one signing step, the only step that is given the four secrets: decode the keystore into
     `$RUNNER_TEMP`, `apksigner sign` (build-tools 35.0.0, `--ks-pass env:<NAME>` and
     `--key-pass env:<NAME>` both always given, V27) on the unsigned APK found by glob
     (`*-release-unsigned.apk`, D3; exactly one match or the step refuses). The step first
     refuses, naming the secret by NAME only, if any of the four is empty (an empty secret is
     how a run outside the environment looks from inside). No `set -x` in this step;
  6. `check-signer.sh` on the signed file;
  7. then, and only then, `gh release create <tag> --verify-tag --latest=false` with the APK
     (a `croft-social-dry-v*` tag adds `--prerelease`). Social releases never take the "Latest"
     mark, which `ops/RELEASING.md` keeps for the newest validated calling build (V20).
  No step echoes, uploads as an artifact, or logs the keystore; the decoded keystore is removed
  in an `always()` step. The workflow has no `workflow_dispatch` trigger (Q7).
  **What the run says, so a failure can be traced from the run page alone:** every refusal is
  one line of the form `release-social: REFUSED <step name>: <reason> (tag=<tag> sha=<sha>)`,
  written to the log and to the run's summary (`$GITHUB_STEP_SUMMARY`), and the step names are
  fixed words (`ancestor`, `tag-version`, `existing-release`, `signing-inputs`, `signer`) so
  the Verification below can look for them. A passing run's summary states the tag, the commit,
  `versionName`, `versionCode`, the APK's name and SHA-256, and the signer digest. Nothing
  secret is ever in a line: names and digests only.
- [ ] Two tag rulesets and not one, because a ruleset applies all its rules to all its patterns
  and has one bypass list (V31). `release-tags-create` targets `croft-social-v*` and
  `croft-social-dry-v*`: creation restricted to its bypass list (who is on it is Q2's answer).
  `release-tags-lock` targets `croft-social-v*`: update and deletion restricted, with an EMPTY
  bypass list, so nobody, an administrator included, can re-point or remove a published
  version without first editing the ruleset, which is a visible act. Dry tags are in no
  deletion rule, because they are always deleted after their run. For refusal 6 below the lock
  ruleset briefly also targets `croft-social-lockprobe-v*`; that pattern is removed in the same
  task. *(external write, owner-approved: each ruleset's name, targets, rules and bypass
  list stated first, then created, then read back with
  `gh api repos/CroftCommunity/croft/rulesets` and `…/rulesets/<id>`: enforcement `active`,
  target `tag`, the stated patterns and rules. Today that call returns `[]`, V3, read again
  2026-12-22, V34: the required checks on `main` are classic branch protection and not a
  ruleset, so these two are the repository's only rulesets, they target tags only, and
  neither repeats or touches what protects `main`.)*
- [ ] Last, after the six refusals are watched: the four environment secrets are overwritten
  with the real key's values from stdin (`gh secret set <NAME> --env release`), and
  `gh secret list --env release` is read back (the updated-at times move; the repository-level
  list is still empty). That read-back proves the write happened, not that the values are
  right: the proof is M0.5h's passing run, and the laptop's copy of the real keystore is kept
  until then. *(external write, owner-present)*
**Call chain:** `git push origin croft-social-dry-v0.1.0-rc.<N>` → `release-social.yml` job
`release` → environment `release` admits the run → ancestor check → version check →
existing-release check → unsigned build → the signing step (the only one with secrets) →
`.github/scripts/check-signer.sh` → `gh release create`.
**Wiring test:** the job itself, watched through pushed refs: seven refusals in all, set out in
the table below. The first three are the workflow's own steps, each with its own
dry-run tag (`-rc.1`, `-rc.2`, `-rc.3`): (1) a tag on a commit not on `main` → refused at the
ancestor step; (2) a tag whose version disagrees with `versionName` → refused at the version
step; (3) a correct tag on `main` while the environment secrets still hold M0.5c's throwaway
keystore → signed by the wrong key, refused at `check-signer.sh` before anything is published.
Each refusal is a red run with the step named. Because (2) and (3) must get past step 1, a
vacuous ancestor refusal (for example from a shallow checkout) would show up as (2) or (3)
failing at the wrong step. The passing run is M0.5h.
**Each refusal and the run that shows its other side.** A refusal with only a red fixture
could be refusing everything; one with only a green fixture could be refusing nothing.

| # | Refusal | Must refuse, watched through | Must pass, watched through |
|---|---|---|---|
| 1 | tagged commit not on `main` (step `ancestor`) | `-rc.1` pushed on a branch commit | `-rc.2` and `-rc.3` get past it |
| 2 | tag and `versionName` differ (step `tag-version`) | `-rc.2`: for this run only, the tag names a version the gradle file does not have (for example `croft-social-dry-v0.1.9-rc.2`) | `-rc.3` gets past it; the edges are the script cases above, in the `build` job |
| 3 | wrong signer (step `signer`) | `-rc.3`, signed by the throwaway key | M0.5h's first run, signed by the real key |
| 4 | the environment keeps the key from a ref outside its two tag patterns | a push of branch `claude/release-path-probe`, which carries one extra workflow file, `release-probe.yml`, that exists on that branch only (so the release workflow's own run counter is untouched). It starts on that branch push, names `environment: release`, and its only step tests whether the keystore secret, read by its recorded name, is empty, printing `probe: secret empty` or `probe: SECRET PRESENT` (never the value). Wanted: the job is stopped by the environment before any step, or the step prints `empty`. `SECRET PRESENT` means the control is dark: stop, the throwaway key is all that was exposed, and the environment is fixed and the probe repeated before any real key is written | `-rc.2` and `-rc.3` on `main` reach their steps, and `-rc.3` signs, so a matching tag is given the secrets |
| 5 | only the bypass list can create a release tag (ruleset `release-tags-create`) | the same probe branch has a second job, with no environment and `permissions: contents: write`, that tries `git push origin croft-social-dry-v0.0.0-rc.99` as the workflow's own token, which is on no bypass list (the only human with write access is the owner, V33, so the job token is the one outside actor there is). Wanted: the push is rejected and the job prints the rejection. If it succeeds the control is dark: the tag is deleted, the ruleset fixed, the probe repeated. A tag pushed by that token starts no workflow | the owner's own pushes of `-rc.1` to `-rc.3` are accepted |
| 6 | a published tag cannot be moved or deleted (ruleset `release-tags-lock`) | with `croft-social-lockprobe-v*` added to the lock ruleset's targets, the owner pushes `croft-social-lockprobe-v0.0.0-rc.1`, then tries `git push --delete` and a forced re-point; both must be rejected, and the wording is recorded. Then the probe pattern is removed from the ruleset, the tag deleted, and the ruleset read back showing `croft-social-v*` alone | the dry tags, which the lock ruleset does not target, are deleted without complaint at the end of this task |
| 7 | a release already exists (step `existing-release`) | not here: M0.5h re-runs its first green run after it has published, and that re-run must stop at this step | every run above gets past it |

Refusals 4 to 6 run while the environment still holds the throwaway key. The probe branch and
its workflow copy are never merged; the branch is deleted after its run and
`git ls-remote origin 'refs/heads/claude/release-path-probe' 'refs/tags/croft-social-lockprobe-*' 'refs/tags/croft-social-dry-*'`
prints nothing before the real key is written.
**Depends on:** M0.5b, M0.5c; D1 (build-tools on the runner), D2, D3 (the unsigned fixture), D4; Q2.
**Write-set:** `.github/workflows/release-social.yml`; the check scripts as one atomic unit
(`.github/scripts/check-signer.sh`, `.github/scripts/check-tag-version.sh`,
`.github/scripts/test-check-signer.sh` and its `fixtures/` directory: two small scripts and
the one test that grades both, which land together or not at all).
**Shared-state contract:** the workflow never runs on `pull_request` with secrets in scope (the
`build` job has none); no build step has a secret in its environment; refusal runs use only
`croft-social-dry-v*` tags, which are deleted after (`git push --delete`), and publish nothing;
the probe branch is never merged and never opened as a pull request; the real key is not in
GitHub while any probe ref exists.
**Risks:** a workflow edited on a branch and tagged there would run the branch's copy of the
workflow; the ancestor check is inside that copy, so the real control is the environment and the
ruleset, which is why refusals 4 to 6 exist: the documentation says what those settings are
for (V30, V31) and not what a refusal looks like, so each is watched. A third-party action in the signing job could read
the secrets; the job uses only `actions/checkout` and `actions/setup-java`, SHA-pinned, and
neither runs in the signing step. If `check-signer.sh` itself were broken, refusal (3) would
publish a throwaway-signed pre-release on a dry tag that nobody installs; it is removed by
delete, and no `croft-social-v*` tag is pushed before delivery-engine M2.6c.
**What the pull request proves, and what it cannot.** PR 1's own checks prove the two scripts
(every named case, in the `build` job, red first) and that the workflow file parses. They do
not prove one refusal of the release job: that job cannot run until the file is on `main`. So
this part is in two halves with a checkpoint between them. *Before merge:* the red `build` run
with the test alone, the green one with the scripts, the mutation step. *After merge, in this
order:* the two rulesets created and read back; refusals 1 to 3 by dry tags; refusals 4 to 6
by the probe refs; every probe and dry ref gone; only then the real key written.
**Done when (met after PR 1 has merged; the tags must point at `main`):** 1. *Behavioural:*
six wrong attempts are refused, each for its stated reason and at its stated place, and none
publishes or prints key material; refusal 7 is owed to M0.5h and named there. 2.
*Verification:* `gh run list --workflow release-social.yml --repo CroftCommunity/croft` shows
the three failed runs; `gh run view <id> --log-failed`, read in full, shows for each the line
`release-social: REFUSED <step>` with the step of the table (`ancestor`, `tag-version`,
`signer`) and no later step run; the probe run's log shows `probe: secret empty` or the
environment's own refusal, and the rejected tag push; the owner's terminal output for refusal
6 is pasted into the Execution Log; `gh release list` shows nothing new;
`bash .github/scripts/test-check-signer.sh` passes locally and in the `build` job; the
`git ls-remote` line above prints nothing; the Execution Log holds every run id.
**Validation:** broad. Enforcement code: both fixtures through the mechanism that runs it, which
here is a pushed tag for the workflow's own steps, a pushed branch for the environment, and a
pushed tag from an outside actor for the rulesets. External writes (rulesets, tags, the probe
branch, the secrets): each stated first, done supervised, read back.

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
**Wiring test:** new cases in `test-deployed-versions.sh`, which runs the generator itself
against a fixture workspace, written and seen RED before the generator changes. Each names
what it catches: (1) with tags `v0.5.0` and `croft-social-v0.1.0` in the fixture's croft, the
body has a social row showing `croft-social-v0.1.0` and the calling row still shows `v0.5.0`
(catches the new prefix swallowing or replacing the calling row); (2) with
`croft-social-dry-v0.1.0-rc.1` and `croft-social-lockprobe-v0.0.0-rc.1` also present, neither
appears anywhere in the body (catches a prefix match that is too loose); (3) with no
`croft-social-v` tag at all, the social row is present and its tag cell is the generator's
existing "none" form, not an error and not a missing row (the state from this part until
delivery-engine M2.6c); (4) with `croft-social-v0.1.0` and `croft-social-v0.2.0`, the row shows `0.2.0`. The
expected cells are written by hand in the test from the fixture's tags, not copied from the
generator's output.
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
empty until delivery-engine M2.6c publishes one. 2. *Verification:* `bash .claude/bin/test-deployed-versions.sh`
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
that") return nothing, and `grep -c 'one new release key' .claude/CLAUDE.md` returns at least
1 (the replacement uses those words, so deleting the sentence outright does not pass). RED
today: one hit each for the first two (lines 75 and 102, re-run in Pass 3) and none for the
third.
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
  workflow file `release-social.yml` is never renamed or recreated. GitHub documents the
  counter as per workflow, rising with each new run and unchanged by a re-run (V32), and does
  not say what a rename does; if the counter started again, phones would refuse the next build
  as a downgrade, so the rule is kept as a precaution and says so. M0.5h's read of
  `versionCode` on the phone is where a counter going backwards would first be seen.
- [ ] `CHANGELOG.md`: the `[Unreleased]` entry for this plan's work; a note that social releases
  use `## [croft-social X.Y.Z]` headings (V14); and the split rule for a file that two artifacts
  share: at a social cut, only the entries whose bold lead begins "Social app" move under the
  new `## [croft-social X.Y.Z]` heading; calling-app entries stay under `[Unreleased]` until the
  calling cut (today that section holds the calling app's D3 entries, pending v0.6.0).
**Call chain:** documents only. `release-social.yml`'s version step (M0.5d) is what enforces the
rule the document states.
**Wiring check (documents, so a check that can fail in place of a test):**
`grep -n 'release-social.yml' docs/VERSIONING.md` and `grep -n 'croft-social' CHANGELOG.md
docs/VERSIONING.md` each print at least one line. RED today (no hits in either file, run in
Pass 3). The checks that catch these documents drifting later are
`bash <CroftC>/.claude/bin/changelog-shape.sh <croft dir>` in the workspace audit and M0.5d's
version refusal.
**Depends on:** M0.5d (documents what the workflow does).
**Write-set:** `docs/VERSIONING.md`, `CHANGELOG.md`.
**Risks:** none beyond drift from the workflow; written in the same PR.
**Done when:** 1. *Behavioural:* a reader can tell which tag releases which app, and which
changelog entries a social cut takes. 2. *Verification:* the two greps above print lines, and
`bash <CroftC>/.claude/bin/changelog-shape.sh <croft dir>` prints no `FLAG` line (run in Pass 3
against the worktree: exit 0, six `NOTE` lines, no `FLAG`; that is the baseline).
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
**Wiring check:** the correction marker is the literal text `Correction (` followed by the
date, placed on the SAME line as the phrase it corrects (the check is line by line, so a
marker on the next line does not count). Then
`grep -rnE 'CI-signed|CI signed|signed by CI' ops TODO.md | grep -v 'Correction ('` (the same
pattern as V11) prints nothing, the unfiltered grep still prints five lines (the original
words stay; a count of zero would mean they were deleted, which is the wrong fix), and
`grep -n 'v0\.6\.0' TODO.md` prints the new row. RED today, re-run in Pass 3: five uncorrected
lines (`ops/JOURNAL.md:844`, the runbook's `:950`, `:980`, `:1221`, `TODO.md:27`); no row.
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
  calling app (V6). It is here, before the data check, because it changes what survives. It is
  merged to `main` before the tag below is pushed (§ Delivery shape). Its check, RED today
  (`grep -n allowBackup android/social/src/main/AndroidManifest.xml` prints nothing, run in
  Pass 3): after the green run, the manifest inside the APK downloaded from the release page is
  dumped with `aapt2` from build-tools 35.0.0 and shows `allowBackup` false. The source grep
  alone would not show that the published file carries it.
- [ ] Push the next dry-run tag (say `croft-social-dry-v0.1.0-rc.4`) from a commit on `main`.
  *(external write: a pre-release)* This is the first run signed with the real key. If it goes
  red at the signing step or at `check-signer.sh`, the real secrets were written wrongly: they
  are rewritten from the laptop's copy of the real keystore, which still exists for exactly this
  reason, and the run is repeated with the next N.
- [ ] Refusal 7 of M0.5d's table, owed here because it needs a published release to exist: the
  green run above is re-run as it stands (`gh run rerun <id> --repo CroftCommunity/croft`). The
  re-run must go red at step `existing-release` with its `REFUSED` line, and
  `gh release view <tag> --json assets,isDraft,isPrerelease` must show the same one asset as
  before, not two and not a replaced one. A re-run that goes green, or that fails anywhere
  else, is a defect in step 3 and is fixed before the phone is touched.
- [ ] [device: android=samsung] On the Samsung (TESTBED claim, device queue): uninstall the debug-signed social app,
  download the pre-release APK from the release page in the phone's browser and install it,
  create some state (a group and a message). Then push a second dry-run tag (`-rc.5`) from the
  same commit: a new run, so a higher `versionCode` with the same `versionName`. Install that
  build over the first and read the state back.
- [ ] Only now, after a green run signed by the real key: the laptop's copy of the real keystore
  is deleted, with the owner present. From here the offline backup is the only copy outside
  GitHub.
- [ ] Both dry-run tags and their pre-releases are deleted
  (`gh release delete <tag> --cleanup-tag --yes`).
- [ ] `ops/RELEASING.md` § Current: the run recorded (tags, digest, device, the launcher label
  the phone showed, what survived, and what the phone showed at install).
**What the owner sees, written down before the run:** on the release page, a pre-release with
one APK, not marked Latest (v0.5.0 keeps that mark). On the phone, the launcher label depends
on whether the social-app plan's A1b is on `main` at the tagged commit: if it is, a release
build reads "Croft" (A1b gives the release and the development build their own labels); if it
is not, the label is still "Croft Social (dev)" even though this is a release build (V19).
Which of the two is expected is stated before the run, and the label seen goes into the run
record: where the module had no release variant before M0.5b, this install is where A1b's
release label is checked, and that plan ticks A1b's release half from this record (social-app
Decided by agent 18). The "dev-only" wording changes with delivery-engine M2.6a. Installing from
the browser is expected to ask for permission to install unknown apps and may show a Play
Protect prompt; both are recorded as seen, since neither has been observed for this app.
**Call chain:** the M0.5d chain, ending at `gh release create` → the release page → the phone's
browser → the installer → `SocialActivity` reading its redb store.
**Wiring test:** the passing run of `release-social.yml` on the dry-run tag, with
`check-signer.sh` printing the recorded digest. It is the pass side of refusals 1, 2, 3 and 7
of M0.5d's table, and it can fail: at `signing-inputs` or `signer` if the real secrets were
written wrongly, which the first bullet above plans for. The digest it prints is compared with
the committed file and, independently of the workflow, with `apksigner verify --print-certs`
run on this laptop against the APK downloaded from the release page.
**Checkpoints, in order, each read before the next step:** the run is green and its summary
shows the recorded digest; the re-run is red at `existing-release`; the phone shows the first
build's `versionCode`; the second run is green with a higher run number; the phone shows the
second build's `versionCode`; the state read-back is written down; only then the laptop
keystore is deleted and the tags removed.
**Depends on:** M0.5a–g on `main`; M0.5e on the meta-repo's `main`; Q6 (if the release build
shares the development build's application id, this run's uninstall is what it costs).
**Write-set:** `android/social/src/main/AndroidManifest.xml`, `ops/RELEASING.md`.
**Risks:** the in-place update loses data for a reason nobody has named (the runbook §16 cause
was recorded as a signer difference and the signers were the same). If it does, the first real
release (delivery-engine M2.6c) is blocked until the cause is known, and that is a finding, not
a failure of this plan. Either way the result is a fact two siblings wait for: the people
plan's Open Question 9 (what happens to the people already listed when a phone updates) and
identity-and-pairing M3.6's risk both cite checklist step 9, and they read it from the run
record in `ops/RELEASING.md` § Current. The Samsung's existing social app is debug-signed, so the first install is necessarily an
uninstall; its test state is lost and that is stated before the run.
What an uninstall costs is test data only for as long as the app holds no persona root
(spec alignment pass, 2026-12-22, AL-36). Once the identity-and-pairing plan's M3 gives a
phone a root key, the root is the person's identity (owner, 2026-12-22: "root key is the
identity, DID is an address"), and an uninstall with no archive loses the persona, not test
data: the spec's recovery from losing every device needs "the backed-up parent-key
material" (P2:1164), and the true-up's floor is an archive that "carries the root and the
signed identity mappings" (TU:123). So the run record in `ops/RELEASING.md` § Current says
which of the two this run was ("no persona root on the phone; test data only"), and every
later release's run says the same of itself.
**Done when:** 1. *Behavioural:* the Samsung runs a social app installed from the release page,
signed by the recorded key, and an update over it either keeps its data or the loss is recorded
with what was observed. 2. *Verification:* before the tags are deleted,
`gh release view croft-social-dry-v0.1.0-rc.5` shows a pre-release with one APK, not Latest, and
`apksigner verify --print-certs` on the downloaded asset prints the digest in
`android/social/release-signer.sha256`; `adb shell dumpsys package ing.croft.social` (or the
application id Q6 settles) shows the second build's `versionCode` above the first's, and each
equal to its run's number as the run summary states it; the re-run's log shows
`release-social: REFUSED existing-release`; the run record in `ops/RELEASING.md`; afterwards
`gh release list` shows no dry-run release and
`git ls-remote --tags origin 'croft-social-dry-*'` prints nothing.
**Validation:** external write and device run: stated, supervised, read back. The states are
built, merged, published as a pre-release, and observed on the phone; this part is done only
at observed, with the run ids recorded.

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
  the environment is created in M0.5c, before any secret is written. Both choices are available
  to this repository on its present plan (V30). The same answer names who is on the list of
  people allowed to create a release tag (M0.5d's first ruleset); today that can only be you
  (V33).
- **Q3 (owner; ANSWERED 2026-12-22, was ADVISORY).** Asked, once for the whole family, whether
  to turn branch protection on for croft `main` (it had none, V3), the owner answered *"sure,
  I'm fine w/ turning on branch protection, but it's just us for now so it's not a huge
  deal"*. It is on (V34): `gate`, `core-purity` and `ports-and-ffi` are required checks, so a
  red run blocks the merge (the repository's admin can override); the security scans and the
  macOS job stay advisory. For this plan: the workflow's ancestor step still checks that a
  tagged commit is on `main`, and those three checks are now what restricts what reaches
  `main`. No task here creates or changes that setting; the `release` environment (M0.5c) and
  the two tag rulesets (M0.5d) are separate settings beside it. As asked on 2026-12-21: turn
  protection on (required checks before merge) as part of this work, or leave it as it is.
- **Q4 (owner; ADVISORY).** Checklist step 9 (an update keeps app data) was added by the reviewer
  and is not covered by decision 19, which names items 1–8. Keep it in this plan? *Why advisory:*
  it costs one extra install on the Samsung and guards the first real release. Since the
  siblings' reviews, two other plans read its result: the people plan's Open Question 9 and
  identity-and-pairing M3.6 (M0.5h, Risks).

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
  Beside the choice (spec alignment pass, 2026-12-22, AL-36): the wipe is priced above as
  lost test identity and groups, which is true today. Once persona roots exist
  (identity-and-pairing M3), the same uninstall with no backup archive loses the persona
  itself, since the root key is the identity and the archive is what carries it (TU:123;
  P2:1164). With one shared id, every switch between a development and a release build
  would then need an archive export first. The question is still yours; this is one more
  cost of the shared id to weigh.
- **Q7 (owner; ADVISORY).** The workspace's CI rule 9 says every publishing workflow keeps a
  manual start button that can really publish, for the day GitHub stops delivering pushes. For
  a workflow that holds the signing key that button has a cost: a manually started run sits on
  a branch, so the protected environment would have to hand the key to branch runs as well as
  tag runs. As written the plan has no manual button and records that as a deliberate
  exception for this one workflow. Keep the exception, or add the button? *Why advisory:* the
  release path works either way; the plan takes the narrower route until you say otherwise.

- **Q5 (owner; ANSWERED 2026-12-21, was BLOCKING; walk item P1-1).** Asked what may start
  before the parent is ACCEPTED (everything waits; looking may start and building waits, meaning
  the witnessed run of today's app and the phone measurements that need no new probe app; or
  looking and spec drafting may start), the owner answered *"12"*, the second. This plan builds,
  so it waits on ACCEPTED, as its header already said. M0.5a's "Depends on" stands.

Decided by agent:
- One ownership rule for `android/social`, stated identically in every plan that writes it: "The
  social-app plan owns layout, wording and composables. The sibling task owns the engine call,
  the FFI surface and the journey test. Where both touch one Kotlin file, the sibling's wiring
  lands first and the social-app task follows." This plan writes the module's build file, its
  manifest and one digest file (M0.5b, M0.5c, M0.5h) and no Kotlin, because the release
  configuration is the release path's; the social-app plan's A1b (the name "Croft" on a release
  build) needs the `release` build type M0.5b creates for its release-label check only, so
  that check follows M0.5b (or is read at M0.5h's install); A1b's debug label does not wait.
- Every later release task bumps the social `versionName` to its tag in the same change, because
  the workflow refuses a tag that differs from it (M0.5d): delivery-engine M2.6a (v0.1.0) and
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
  tag to `main`. What reaches `main` is, since 2026-12-22, held by three required checks (Q3,
  V34); before that date `main` was unprotected and this step was the only tie.
- Journal and runbook sentences are corrected by a dated note beside them, not rewritten,
  because those files record what was believed on the day.
- M0.5 is split into parts a–i (with M0.5e2); its nine checklist steps and its text are unchanged above them.
- Added in Pass 3, each open to override:
  - Two rulesets, not one: creation restricted on both tag patterns with the Q2 bypass list, and
    a separate lock on `croft-social-v*` with an empty bypass list, because a ruleset has one
    bypass list for all its rules (V31) and the person who may create a release tag should not
    thereby be able to move one.
  - The environment and the rulesets are each watched refusing, from a probe branch and a probe
    tag made for the purpose and removed in the same task, while only the throwaway key is in
    GitHub. Without that, the two controls the plan calls "the real control" would have been
    trusted on their configuration alone.
  - The outside actor for the tag-creation refusal is the workflow's own job token, because the
    owner is the only person with write access (V33).
  - The version rule is a script (`check-tag-version.sh`) with its edges tested on every pull
    request, and the two check scripts with their one test file count as one unit in M0.5d's
    write-set.
  - A real `croft-social-v*` tag never carries `-rc.<N>` and a dry tag always does; both are
    refusals of the version script.
  - The digest file holds the `apksigner` form (64 lowercase hex); the script refuses any other
    shape and does not normalise.
  - The already-published refusal is watched by re-running M0.5h's first green run.
  - M0.5h's manifest edit merges before its tags and its run record after, as two landings.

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

### Pass 3: Quality Gates — 2026-12-21
Run by a fresh agent (general-purpose, model fable) that did not write the plan; edits re-checked and committed by the main session.
Deliverable: a pushed dry-run tag yields a signed social APK on a pre-release whose signer
digest equals the committed one, installed on the Samsung from the release page, with every
refusal on the way watched refusing and watched passing through a pushed ref; observed in the
run pages, the release page and the phone. Spot-check: croft `origin/main` `a5a154f`
(unchanged since Pass 2), worktree HEAD `b62c14c`; `android/social/build.gradle.kts`, the
social manifest, `env/build-croft-ffi-android.sh`, `ci.yml`, `Makefile`, `rust-toolchain.toml`,
`.gitignore` read; live settings re-read (no environment, ruleset or secret; one release
asset; `sha_pinning_required`; default token permission read; one collaborator).
**TDD ordering:**
- M0.5d wrote the two scripts before their test. Now the test and its fixtures are pushed
  alone first, its red `build` run is the evidence, then the scripts; the names check is red at
  the same push.
- M0.5b had one red run that stopped before the step it was meant to prove. Now three pushes:
  red at the script's NDK refusal, red AT the contains-the-library step (the FFI step left out
  for one commit, V29), then green.
- M0.5a, M0.5e, M0.5e2, M0.5f, M0.5g, M0.5h: each check is stated as run and seen red before
  the edit, with today's red result recorded where it could be run now.
- § Delivery shape allowed one commit per part, which left no room for a red commit; it now
  names the RED commits and where their run ids go.
**Tests that can fail:**
- Enforcement fixtures, the owner's rule. Found with one side missing: the
  already-published refusal (no refuse fixture); the contains-the-library step (never watched
  refusing); the script's unsupported-host refusal (no fixture at all); the names check (no
  refuse fixture); the ignore rows (no "not ignored" side); and the environment and the tag
  ruleset, which the plan itself calls the real control and which had no fixture of either
  kind. Each now has both, in M0.5d's table of seven refusals, M0.5b, M0.5c and M0.5a, and
  each is watched through a pushed tag, a pushed branch or a pull-request job.
- `check-signer.sh`: eight named cases (one changed hex character, unsigned, no digest line,
  two signers, digest on the SHA-1 line only, five bad shapes of the digest file, no APK) in
  place of "one passes, one refuses"; the version rule became `check-tag-version.sh` with
  twelve named tags; a hand mutation step with its restore rule closes the part.
- Fixtures come from the real tool: the signed shape is V26 (run today); the unsigned shape is
  recorded by D3, not invented. The stub `apksigner` returns the real exit codes.
- The names check compares sets, not counts. M0.5e's expected cells are written by hand.
- M0.5g's "correction marker" was undefined, so its check could not be run; it is now a
  literal on the same line, and the check also fails if the original words are deleted.
  M0.5e2 gained a positive grep so that deleting the sentence does not pass.
- Dry-run now, read-only: M0.5a's loop (exit 1 on all four paths); M0.5g's grep (five lines)
  and the `v0.6.0` grep (none); M0.5e2's two greps (lines 75 and 102); M0.5f's greps (none);
  `changelog-shape.sh` on the worktree (exit 0, six NOTE, no FLAG); `gh api` reads of
  environments, rulesets, secrets, Actions permissions, collaborators; `gh release view
  v0.5.0`; `git ls-remote --tags origin 'croft-social-*'` (nothing). Not run:
  `test-deployed-versions.sh`, `workspace-audit.sh`, `make gate` (tests and builds).
**Observability:**
- Every refusal prints one fixed-form line, `release-social: REFUSED <step>: <reason>`, to
  the log and the run summary, with fixed step words the Verification lines look for; a
  passing run's summary states tag, commit, version, APK hash and signer digest. No `set -x`
  in the signing step; names and digests only.
- The signing step refuses on an empty secret, naming it by name: that is how a run outside
  the environment looks from inside.
- `gh release view` in step 3 and `git merge-base` in step 1 no longer read an unrelated
  failure as "refused" or as "none exists".
**Debugging readiness:**
- Checkpoints added: after M0.5b (laptop `make ffi-android` and `make gate`); M0.5c's
  preconditions, each a read before the write it guards; M0.5d's before-merge and after-merge
  halves in a stated order; M0.5h's seven ordered checkpoints. Run ids go to the Execution Log.
**Validation calibration:**
- External writes (environment, deployment patterns, rulesets, secrets, tags, probe refs) each
  have what is stated first and the exact read-back command; two were missing (the ruleset,
  the environment's tag patterns; the endpoint for the second was confirmed from GitHub's REST
  documentation).
- M0.5d says plainly what PR 1's checks prove (the scripts) and what they cannot (any refusal
  of the release job). M0.5h is done at observed, not at merged.
**Concurrency honesty:**
- Map confirmed; sequential plan. The probe refs add no parallel work.
**Discovery (if Phase 0 exists):**
- D1 resolved by reading (V28): the runner has the pinned NDK and build-tools; no install step.
- D2 resolved by reading (V30 to V32) with one change to the plan: one ruleset cannot treat
  two patterns differently, so there are two. Item (e) dropped, nothing depends on it. What a
  refusal looks like is not documented and is watched in M0.5d.
- D4 run (V26, V27): the v0.5.0 asset's signer is the laptop debug keystore, digests equal.
  The plan's central fact is measured for the first time since the authoring session.
- D3 not run (a build); it gained one output, the unsigned verify text, and its disposition is
  now keep-as-fixture for that text. It is the only discovery task left for execution.
**Coherence:**
- The plan still solves the stated problem; nothing added serves anything but the deliverable.
- Found: M0.5h's manifest edit was in a pull request that lands after the run, so the dry run
  would have built an APK without it. § Delivery shape now lands it before the tags.
- Found: M0.5c wrote the digest from `keytool`, whose form differs from `apksigner`'s (V26); a
  correct key would have been refused. The file's form is now fixed and the script refuses
  any other.
- Found: M0.5b's workflow could have named the environment before it existed (V30); stated
  that it does not until M0.5d.
- Hedges: "may get an unprotected one made for it" is now a fact (V30); "is believed to start
  again" is now "undocumented, kept as a precaution"; "D2 confirms" references point at the
  V rows. The ENFORCEMENT-SCENARIOS matrix was considered and not applied: that rule is
  for enforcing network surfaces, and this workflow's refusals are listed in M0.5d's table.
- Possible restructure, not done, for the owner or the main session: M0.5d now holds the
  scripts, the workflow, two rulesets, six watched refusals and the key overwrite. It reads in
  order, but a split into "scripts and workflow" and "settings and refusal runs" would be
  cleaner.
**Documentation impact:**
- Every row of the table has a task; no end-of-plan docs task exists. `ops/RELEASING.md`
  joined the `build` job's path filter, since the names check reads it. No new document.
**Confirmed ready:** no. Q5 (BLOCKING) is open: whether this plan may start before the parent
is ACCEPTED; M0.5a depends on it. PHASE-GATED and still open: Q6 before M0.5b; Q1 and Q2
before M0.5c (Q2 also names the tag-creation bypass list used in M0.5d). ADVISORY: Q3, Q4, Q7.
Everything else is ready: with Q5 answered, D3 and M0.5a can start.

*Main session, after the pass, 2026-12-21:* the owner answered Q5 the same day (this plan waits on the parent's ACCEPTED). No BLOCKING question remains; D3 and M0.5a start once the parent is ACCEPTED.

### Pass 3: Quality Gates, cross-plan reconcile — 2026-12-22
Run by a fresh agent that wrote none of the plans. Input: every item the other plans' reviews
recorded for this plan (the ledger's "for other plans" bullets, its carried Pass 2 items and
its state sections; the newest Review Log entry of each sibling; the parent's M0.7 row 5),
each read against the sibling as it reads now, and the owner's answer of 2026-12-22 on
branch protection. Live settings re-read the same day, read-only (V34). No task id changed.
**Found:**
- Branch protection (the family-wide question, this plan's Q3; test-rig Open Question 8,
  helpers and delivery-engine point at Q3). Answered by the owner and turned on. This plan
  said `main` was unprotected in V3, Q3, § Delivery shape's Gate line and one agent decision.
- Social-app (its Pass 2 vetting and its Pass 3 "owed by sibling plans"): this plan said A1b
  as a whole follows M0.5b, twice, where only A1b's release-label check does; and M0.5h told
  the owner to expect "Croft Social (dev)" on the release build, which is wrong once A1b has
  landed. Social-app's agent decision 18 reads the release label at M0.5h's install.
- Delivery-engine (its vetting): its M2.6 is now parts a, b, c. This plan cited "M2.6" for
  three different things: the wording hand-off and the version bump (M2.6a), and the first
  real tag (M2.6c). Checked by grep: M2.6a, M2.6b, M2.6c, M4.7, identity-and-pairing M3.6,
  helpers M5.4, social-app A1b, the parent's M0.6 and M0.7 all exist under those ids.
- Delivery-engine (its vetting and Pass 3, risk target 8): can a dry-run build stay installed
  for the days M4.3b and M4.6 take before its tag is deleted. That plan answers yes and says
  this plan's text does not shorten it; this plan did not say so itself.
- People (its vetting): checklist step 9's result is a fact its Open Question 9 needs;
  identity-and-pairing M3.6 cites the same step. This plan named neither reader.
- Parent M0.7 row 5: this plan's one device task carried no device tag.
**Changed:**
- Q3 marked ANSWERED 2026-12-22 with the owner's words; V34 added and V3 pointed at it; the
  Gate line names the three required checks and says `release-social / build` is not one of
  them; the agent decision on the ancestor step reworded. M0.5d's ruleset read-back says the
  two tag rulesets stay the repository's only rulesets and do not repeat what protects `main`.
- M0.5b Risks and the ownership agent decision: only A1b's release-label check waits on
  M0.5b. M0.5h: the expected label is stated for both cases and the label seen is recorded.
- I7, M0.5d Risks, M0.5e (twice), M0.5h Risks and the version-bump agent decision cite M2.6a
  or M2.6c, whichever does the thing.
- § Delivery shape, dry-run tags: "the run that needed them" is the whole device run, with
  the delivery-engine plan's M4 case named.
- M0.5h Risks and Q4 name the people plan's Open Question 9 and identity-and-pairing M3.6 as
  readers of step 9's result.
- M0.5h's Samsung bullet carries a bare device tag for that phone.
- Header and § Next pass updated (Q3 is no longer open).
**Not applied:**
- Splitting M0.5d in two (this plan's own Pass 3 suggestion, repeated in the ledger): a
  restructure, the owner's to approve.
- Whether `release-social / build` should become a fourth required check: not asked of the
  owner and not decided here; the answer given covers three checks and this plan words the
  job as advisory.
**Confirmed:**
- Already agreeing: the dry-tag form with delivery-engine M2.6b and M4.7, identity-and-pairing
  M3.6 and helpers M5.4; Q6's tag and gate as social-app cites them; the `android/social`
  ownership rule, word for word; I8 at the parent's M0.7 row 1; Q5 and the header on walk
  item P1-1; `allowBackup` in M0.5h as identity-and-pairing V12 cites it; no device tag in a
  code span; no sibling cited by line number.
- Quality gates re-checked on the changed lines: dependencies still acyclic (the A1b
  wording removes an ordering, it adds none; no "Depends on" line changed); every write-set
  unchanged and within three files; nothing depends on moved work (no task moved, and no
  task waits on branch protection). The red commits of M0.5b and M0.5d turn only
  `release-social / build` red, so the three required checks do not stand in their way.

### Spec alignment pass — 2026-12-22
Run by a fresh agent under the main session's brief
(`worktrees/drystone-apply/grounding/align-apply/BRIEF.md` and its `ADDENDUM.md`), from
`worktrees/drystone-apply/ALIGNMENT-ITEMS.md`; this file only, no git write, nothing built or
run. Each spec line cited was opened and its words found there. No task id was added,
removed or renamed. One line per item:

- AL-36: an uninstall is priced as lost test data only while no persona root exists; once
  one does, an uninstall with no archive loses the persona (TU:123, P2:1164). Where: M0.5h
  Risks (the run record says which case the run was); Q6, as one more cost of the shared
  application id. Q6 stays the owner's.
- AL-57: `ops/RELEASING.md` § Social releases gains the rule that no release text claims
  wire interoperability until the `[gates-release]` register is pinned (profile:98-99,
  P2:1688). Where: M0.5c, the `ops/RELEASING.md` bullet. Checkable by
  `grep -n 'wire interoperability' ops/RELEASING.md` in M0.5c's own read of that file.
- AL-32 (decided by the owner 2026-12-22, from the addendum): "root key is the identity, DID
  is an address". This plan asks nothing about identifiers; the sentence is used once, in
  the AL-36 note above.

**Owner decisions of 2026-12-22 that do not touch this plan:** AL-5 (seal late, then never
again), AL-42 and AL-43 (personal inboxes only, the outer seal first), AL-44 (the relay is
fallback carriage for chat; its stub listener is a deploy step of the helpers plan, not a
release of this one).

**Items found wrong on re-check:** none. The alignment report's note that
`allowBackup="false"` agrees with P2:1172 needed no edit and none was made.

## Execution Log

(empty)

## Next pass

Paste: `/phase-plan execute /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-release-path.md`

- **Plan:** the path above. **Pass file:** `skills/phase-plan/execute.md`. All three planning
  passes are in the Review Log; the newest entry is
  `Pass 3: Quality Gates, cross-plan reconcile — 2026-12-22`.
- **Base:** croft `origin/main` `a5a154f`; re-check with
  `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft rev-parse origin/main`
  and, if it has moved, `git diff --stat a5a154f origin/main` over the files the Verified
  Assumptions cite. The plan itself is carried by croft #39 (branch `claude/drystone-apply`).
- **Branch / worktree for the build:** `claude/release-path` in
  `/Users/cpettet/git/chasemp/CroftC/worktrees/release-path/croft`, and for the meta-repo part
  `/Users/cpettet/git/chasemp/CroftC/worktrees/release-path/CroftC`. Neither exists; M0.5a and
  M0.5e create them. Probe refs of M0.5d: `claude/release-path-probe`,
  `croft-social-lockprobe-v0.0.0-rc.1`, both removed in that task.
- **Commit OK:** none standing. Push and open pull requests without asking; merge once checks are green (parent decision 65, owner 2026-12-22);
  every external write (environment, rulesets, secrets, tags, probe refs, the phone) is stated
  first and done with the owner present.
- **Locked decisions:** parent decisions 7, 18, 19 (one new key in GitHub Actions secret storage
  signs both apps; this workflow signs social only on `croft-social-v*`; the calling app moves
  at v0.6.0; names recorded, values never; one offline backup held by the owner).
- **Must be true before the first task starts:** the parent plan ACCEPTED (Q5, answered by the
  owner 2026-12-21: this plan waits on it). Nothing else blocks the start.
- **Must be answered before a named task:** Q6 before M0.5b (does the development build get its
  own application id); Q1 before M0.5c (when the key is made, where the backup lives); Q2
  before M0.5c (an approval click on every signing run or not, and who may create a release
  tag). Advisory, no task waits: Q4, Q7. Q3 is answered (2026-12-22): `main` requires
  `gate`, `core-purity` and `ports-and-ffi` before a merge (V34).
- **Order of the first tasks:** (1) claim files for landing on croft `main` and for the release
  pins, `ListAgents` first; (2) M0.5a, which creates the worktree and lands the ignore rows;
  (3) D3, the one discovery task left, in that worktree (it also records the unsigned verify
  output M0.5d's test needs); (4) M0.5b, three watched pushes: red, red, green; (5) M0.5c with
  the owner present; (6) M0.5d before merge (test alone and red, scripts, mutation step), then
  PR 1 merges, then its after-merge half. M0.5e and M0.5e2 land in the meta-repo before
  M0.5h's tags; M0.5f and M0.5g ride in PR 1.
- **Risk targets for execution:** the two red runs of M0.5b each stop at the stated step and
  not earlier; `SECRET PRESENT` or an accepted probe tag in M0.5d stops the task before the
  real key is written; the digest file is in `apksigner` form; the manifest edit is on `main`
  before M0.5h's first tag; no probe or dry ref remains when the real key goes in.
- **Deliverable and done-when:** the Exit above, observed: a green dry run signed by the
  recorded key, installed on the Samsung from the release page, seven refusals each watched on
  both sides, run ids in the Execution Log.
