# The social app — our own Android shell, built milestone by milestone

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. Pass 1 and its gap-analysis step done 2026-12-21, and the answers of the Pass 1 walk applied the same day; Pass 2 done 2026-12-21; Pass 3 done 2026-12-21, with a cross-plan reconcile on 2026-12-22; the spec alignment pass applied 2026-12-22 (its Review Log entry); next is execution, which waited on the parent ACCEPTED (§ Next pass; the parent was ACCEPTED 2026-12-22). This is one plan of a family of twelve (the parent, nine children, the people plan and the persona-identity plan); it was written beside the split of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** every parent milestone that has a screen: MR.0, M1.16, M2.6, M2.7, M3.3, M3.4, M3.5, M3.7, M4.3, M4.4, M4.7, M5.
**Waits on:** the parent plan ACCEPTED, before any task below starts, the up-front study (A0) included. ANSWERED 2026-12-21 (walk item P1-1), the owner's word: "12", which was the option "looking may start, building waits"; the looking it allows is the real-constraints plan's witnessed run of today's app (MR.0) and its reading tasks, and nothing in this plan. Also waits, task by task, on the sibling parts each task names, among them the people plan's PP.1b (for A3) and PP.2b (for A4's people part). This plan was walked with the owner on 2026-12-21, six items, one per message; the answers are parent plan decisions 45–51 and are quoted in § Approach. It stays DRAFT until the owner accepts it.
**Standing principle (first line of every milestone):** all with local authority, REQUIRING no
central authority or processing, BUT able to leverage it when desired.
**Evidence:** every Success and Exit states `tag (fidelity rung, stand-ins)` in the spec's A.9
terms (plan decision 23). **Paths:** paths are relative to this repository (croft) unless they start `alpha/` or `beta/`, which are in discovery; `§` and `P2:` cite the Drystone spec in discovery `beta/drystone-spec/`.

## Problem Statement

The social app is ten Kotlin files and about 2,000 lines (`android/social`). It pairs by a typed
569-character code, shows one send state ("sending", for a line the sender's own store has not
yet sequenced) and nothing that says whether anyone received the message, has no status for a
held message, no screen for the people one has paired with, and a fork banner that blocks
sending. The parent plan's milestones each need something on
screen and no plan owned the screens: status strings were one task in the engine plan and
everything else was a sentence saying "goes through DESIGN.md" (review UI/UX section).

The owner (2026-12-21): *"when you are signing to exchange with a person you are really adding
them to your own social graph, we want that view as well."*

## Approach

**Decided by the owner, 2026-12-21.**
1. Our own app, from scratch, on the Rust core we already have: *"can we just use lessons from
   their app to start our own from scratch and put in only what we need for each milestone but
   lean on their UI/UX thinking?"*
2. The reference for flow and usability is ArcaneChat (and Delta Chat, which it is built on):
   *"our best bet … as a starting place for app design on android in terms of flow and
   usability, it's open, simple but has real features."*
3. The graph of people is a first-class view (quoted above).

**Decided in the walk of 2026-12-21 (parent plan decisions 45–51).**

4. **Rebuilt in place** ("a"). The app is rebuilt inside the existing `android/social` module,
   keeping the module, its app identity `ing.croft.social` and its five test files. Every
   screen is new; each existing test keeps passing or is deliberately rewritten. "From scratch"
   means the screens, not the project folder.
5. **The eventual single app** ("a"). Navigation is rooted on people and conversations, with a
   reserved place for a call action on a person. No calling work is in this plan. The calling
   app carries on and retires when the one-stream plan's fifth phase (R5, "call from a chat
   member list") lands calling here; which app identity survives is decided then.
6. **Named "Croft"** ("a"), with "(dev)" on development builds, beside "Croft Call" until
   calling folds in.
7. **Croft's existing visual language, carried to Android** ("d"): the tectonic palette in
   light and dark, its recorded contrast ratios, and the copy rules of the workspace design
   document (`CroftC/.claude/DESIGN.md` → croft-pwa `docs/DESIGN.md`). Layout and flow are
   informed by ArcaneChat; colour, wording and empty states are ours.
8. **The flow study** ("b and sure to installed on test device but then I think still a will
   need to ahppen in smaller scopes as we go through and learn for each milestone"): one
   written study of all seven flows up front; ArcaneChat may be installed on a test device
   with a throwaway relay account for it; then each milestone re-studies, in a smaller scope,
   the flows it builds, revising the up-front notes with what has been learned.
9. **The people view is split by kind** ("a"). The people plan
   (`plans/2026-12-21-plan-people.md`) owns the facts and rules: what a person in your graph
   is, how they are added and removed, what each relationship grants. This plan owns the
   screen, its layout and its wording.
   *Which plan that is, ANSWERED 2026-12-21 (walk item P1-2).* In the walk of this plan the
   reviewer told the owner the parked connections plan
   (`plans/2026-10-07-plan-connections-core.md`) was the family's social-graph plan. That was
   the reviewer's error: it holds only atproto follows between accounts, plus mute. Asked
   again with three options, the owner answered: "I think 5 and that includes 4 potentially?"
   Option 5 was a new small people plan owning the paired-person facts and rules; option 4
   was widening the connections plan so a pairing is a second kind of connection. So the
   people plan is the home of the graph for messaging, written so that an atproto follow can
   become a second kind of connection in it later; the connections plan stays PARKED as the
   calling-side rule. The split by kind ("a") is unchanged.
10. **Only what each milestone needs** ("a"), in this order:

    | Parent milestone | What the app gains |
    |---|---|
    | before any | the up-front study of all seven flows; the Croft theme in the `social` module; an empty shell named "Croft (dev)" |
    | MR | nothing new; the owner sees the current app send and receive, lose a message, and fail to reconnect (MR.0) |
    | M1 | a chat list and a conversation view; the status words beside each message (M1.16) |
    | M2 | a simple people list on the people plan's facts (PP.1b): the people you have paired with, each with "remove" (M2.7); reconnection after a restart with nothing to tap; the first published version (M2.6) |
    | M3 | pairing by camera with the one card (M3.3); the full people view on the people plan's facts (PP.2b); how and when you paired, on each person (M3.4); invitation screens per M3.7's table; backup and restore (M3.5) |
    | M4 | the background setting with plain wording per choice (M4.3); "no path to this person right now" only when true (M4.4) |
    | M5 | one setting per helper, each named for what it is; the "no path" sentence proven again with the relay on, since the relay leg of the cellular run is M5's (walk item P1-6) |
    | later (one-stream R5) | the call action on a person |

    The simple people list in M2 was the reviewer's proposed change, accepted: local take-back
    lands before the first release, and "remove" needs a home. It also puts the first trace of
    the social graph on screen in the first release.

**Standing rules.**
- Read their apps for approach; never copy code or layout files. ArcaneChat's and Delta Chat's
  files are GPL-3.0, Briar's GPL-3.0-or-later, and none enters this tree. A flow we adopt is
  written up in our own words before it is built.
- The seven flows: (1) chat list and conversation layout, including how a message's status is
  shown; (2) onboarding; (3) adding a second device by scanning a code on the same network;
  (4) the ladder of background-connection settings; (5) mutual scanning to add a person
  (Briar); (6) introducing two of your contacts with accept or decline (Briar); (7) how an
  optional helper is presented (Briar).
- Workspace rules apply as written: `DESIGN.md`, `MOCKS.md` (the approved frame is a capture of
  the engine, Current beside Proposed, handed over as a full path on disk), accessibility, and
  the 44px tap floor.

## Reasoning

The fork was measured before it was set aside (worktree note
`grounding/review-2/J-arcanechat-android-measured.md`): ArcaneChat's screens reach its engine
through about 137 distinct calls, mostly generic chat operations, so putting our core under
their shell is a bounded job. The owner chose our own app instead. What that buys: no 79,000
lines of Java beside our Kotlin, no second licence in the tree, no features on screen that the
core cannot honour, and each milestone's surface stays as small as the milestone. What it costs:
the polish their app already has is earned again, one flow at a time. None of the surveyed
messengers was found to have a social-graph view, so that part is new under any choice.

## Verified Assumptions

Checked 2026-12-21 against the worktree `worktrees/drystone-apply/croft` at `739c50a` (then
croft PR 38's head; `origin/main` was `97c41eb`). Base refreshed the same day when the walk
answers were applied: croft `origin/main` is `a5a154f` and the worktree HEAD is `9053ca0`, on
croft PR 39 (open; discovery PR 89 carries the discovery half). `git diff --stat 739c50a HEAD
-- android ffi core Makefile docs README.md .github` prints nothing, so every file and line
cited below reads as it did; what moved between the two bases is plan files only.
Re-read at the Pass 2 vetting, 2026-12-21: croft `origin/main` is still `a5a154f`, the worktree
HEAD is `5f4a25a` (`9053ca0` is an ancestor), the same `git diff --stat 739c50a HEAD` over the
same paths prints nothing, and `git log --oneline a5a154f..origin/main -- android/social ffi
plans` prints nothing. Items 16 to 19 were added at that vetting.
Re-read at Pass 3, 2026-12-21: croft `origin/main` is still `a5a154f`, the worktree HEAD is
`4dd0435`, the same `git diff --stat 739c50a HEAD` over the same paths prints nothing, and the
same `git log` over `android/social ffi plans` prints nothing. Items 20 to 24 were added then.
Anything not listed here is unverified.

1. **The module is ten Kotlin files, 2,073 lines: five source, five test.** `wc -l` over
   `android/social/src`: `FfiRefusal.kt` 33, `Rendering.kt` 274, `SocialActivity.kt` 198,
   `SocialScreen.kt` 345, `SocialSurface.kt` 412; tests `E116ObligationsTest.kt` 159,
   `GossipWiringTest.kt` 225, `PairingJourneyTest.kt` 157, `RenderingTest.kt` 150,
   `SocialJourneyTest.kt` 120. 38 test functions in all.
2. **App identity and label today.** `applicationId = "ing.croft.social"`
   (`android/social/build.gradle.kts:32`); `android:label="Croft Social (dev)"`
   (`android/social/src/main/AndroidManifest.xml:26`); the same words are a second, hardcoded
   title line (`SocialScreen.kt:62`). The module has no `strings.xml`, no `src/debug` source
   set and no release configuration.
3. **The theme today is the platform's.** `Theme.CroftSocial` has the parent
   `android:Theme.Material.Light.NoActionBar` (`res/values/themes.xml:5`); the screens use
   `MaterialTheme`'s defaults with no colour scheme of ours (`SocialScreen.kt`, 25 uses of `MaterialTheme.`).
4. **The call chain every screen hangs from.** `SocialActivity.onCreate`
   (`SocialActivity.kt:32`) → `SocialViewModel` (`:63`) → `SocialSurface` (`SocialSurface.kt:58`,
   `state()` at `:264`) → the generated `ChatSession` bindings (the uniffi object is
   `ffi/src/lib.rs:455-485`: `open` `:464`, `dispatch` `:479`, `view` `:485`; it wraps
   `session::Session` in `ffi/src/session.rs`: `open` `:127`, `dispatch` `:263`, `view` `:307`;
   a new read such as the people plan's lands in `lib.rs`) → `Rendering` → `SocialScreen`
   (`SocialScreen.kt:42`). The activity's content is an inline `setContent` block whose first
   line is `viewModel()` (`SocialActivity.kt:34-50`); there is no separate content function,
   and `SocialViewModel` opens a redb store through the native library and starts a pump
   thread when it is made.
5. **The only send state is "sending".** `Rendering.kt:65` adds the word while
   `entry.pending`; `pending` is `lamport == MessageLine::OPTIMISTIC`
   (`core/chat-core/src/project.rs:40`). No state says held, offered or delivered.
6. **A fork blocks the composer.** `SocialScreen.kt:113`:
   `enabled = state.forkBanner == null && …`; the banner is not dismissible (`:64-68`), and
   `Rendering.kt:73-80` calls it the §7.6 hard stop.
7. **Pairing is typed text.** `SocialScreen.kt:321` ("a 569-character code"); `PairingPanel`
   at `:304`; no `CAMERA` permission in the manifest.
8. **No test in the module reaches a composable.** `grep` for `SocialScreen`, `SocialActivity`,
   `setContent`, `composeTestRule`, `Robolectric` over `android/social/src/test`: 0 hits. All 38
   tests drive `SocialSurface` and `Rendering`. `android/social/build.gradle.kts` has no
   Robolectric and no Compose UI test dependency; `android/app/build.gradle.kts:125` has
   `org.robolectric:robolectric:4.14.1`. The module locks its dependencies
   (`android/social/gradle.lockfile`, 201 lines).
9. **The gate.** `make gate` (`Makefile:73-77`) runs `verify`, the Rust tests,
   `env/gen-kotlin-bindings.sh`, `env/android-local-properties.sh` (`:76`), then
   `cd android && ./gradlew testDebugUnitTest`, which covers
   both modules. The social tests need the generated bindings and the desktop cdylib first
   (`build.gradle.kts` `sourceSets` and `jna.library.path`). CI runs the same in job `gate`
   (`.github/workflows/ci.yml:15-32`).
10. **No make target installs or captures the social app.** `make install`, `run`, `logcat`
    target `ing.croft.call` (`Makefile:43-54`); `make screenshot` writes `/tmp/croft-screen.png`
    from whatever is on screen. The social install is four hand commands in
    `ops/RUNBOOK-s2-two-device-sealed-chat.md:99-102`: `make ffi-android` first (it builds the
    native library the APK loads), then the assemble and the two installs. Neither `aapt` nor
    `aapt2` is on `PATH` on this laptop; `aapt2` is at
    `~/Library/Android/sdk/build-tools/35.0.0/aapt2`.
11. **The palette and its checks.** croft-pwa `docs/DESIGN.md:41-62`: ten tokens with recorded
    ratios (ink on bg 14.58:1 down to accent 4.90:1), a dark theme that re-tunes each token,
    raw hex only in `tokens.css`. The asserting test is croft-pwa
    `tests/unit/brand-tokens.test.ts` (it recomputes WCAG ratios per pair for both themes).
    Its eight pairs (`:40-48`) name three tokens that are not among the table's ten:
    `accent-ink`, `active-ink` and `danger-ink`. So the pairs need thirteen values a theme.
    `DESIGN.md` also fixes: two themes and no "auto", the default from the device and the choice
    from the person; display type Lora, body Inter.
12. **Android and the workspace rules.** croft-pwa `docs/ACCESSIBILITY.md:143-156`: the
    standard applies to non-web surfaces; croft has no accessibility gate; the asks when a
    screen grows are `contentDescription` on icon-only controls,
    `minimumInteractiveComponentSize` respected, no content text below 12sp.
    `MOBILE-FIRST.md:71-73`: the tap floor is 44. `CroftC/.claude/MOCKS.md` rule 3 wants a
    repo-owned hermetic capture script and a manifest; its per-repo table has no croft row and
    croft has no `mocks` directory. The same file also wants: each mock's captures in their own
    directory `<mocks dir>/snaps/<mock-slug>/` with their own manifest (rule 3); `mock-version`
    and `mock-baseline` in the mock page (rules 1 and 2); the Proposed frame a capture of the
    branch, named by `mock-proposal`, with a drawn frame allowed only as a labelled sketch
    (P1, rule 8); and a population built to stress the surface (P2).
13. **The one-stream plan's R5** is "the rendered-principal seam: call from a chat member list"
    (`plans/2026-09-08-plan-one-stream-calling-and-chat.md:101,121`), not started.
14. **Every sibling task this plan names exists**, each in exactly one plan: MR.0
    (real-constraints); M1.3, M1.15, M1.16, M2.1, M2.6, M2.7, M4.3, M4.4 (delivery-engine);
    M3.3, M3.4, M3.5, M3.7 (identity-and-pairing); M0.1 (spec-proposals); PP.1b, PP.2b
    (people; `grep -n 'PP\.[12]b' plans/2026-12-21-plan-people.md` shows both as tasks with
    fields). Read again at the Pass 2 vetting, with the parts first named then: M2.1c, M4.3b
    (delivery-engine); M3.9 (identity-and-pairing); M5.1d, M5.1e, M5.1f, M5.2b, M5.2c, M5.2d
    (helpers); M0.5b, M0.5h and Q6 (release-path). Read again at the cross-plan reconcile,
    2026-12-22, each by `grep` for its task line in the sibling as it then read: every id
    this plan cites outside its Review Log is a task or part there under that id, with the
    parts first named then: M2.1c-i, M2.6b and M2.6c (delivery-engine); M3.4c
    (identity-and-pairing).
15. **`docs/` in croft** holds `CONTRACT.md`, `ENFORCEMENT-SCENARIOS.md`, `PLATFORM-POSTURE.md`,
    `VERSIONING.md` and `adr/`; the README lists documents in a table (`README.md:195`).
16. **What today's one screen carries** (`SocialScreen.kt:61-117`): its own
    `fillMaxSize().systemBarsPadding()` (`:61`) and its own title line (`:62`); the fork banner;
    the refusal notice; the record offer card with accept and decline; the group list with
    create-group; the pairing panel (this device's code, a typed code from the other device,
    the peer count, invite); the members panel; the timeline; the composer. The activity passes
    nine callbacks into it (`SocialActivity.kt:37-48`). The comment at `SocialScreen.kt:55-60`
    says the navigation-bar defect the padding fixes does not show on the emulator, only on a
    phone with gesture navigation.
17. **When the screen is redrawn.** Only after a person's action (`act`, `SocialActivity.kt`)
    and when the pump handled at least one inbound artifact (`:127-131`). Nothing republishes on
    a change that brings no artifact; `peerCount` is read when the state is built
    (`SocialSurface.kt:281`). The link to a group starts when the group is selected
    (`SocialActivity.kt:80-83`), not at launch.
18. **An update keeps the app's data.** The store is `filesDir/social/store.redb` and the device
    key `filesDir/social/device.key` (`SocialActivity.kt:66,190`); `adb install -r` keeps both,
    an uninstall removes both.
19. **`design/` in croft** is named for "tokens and primitives" (`README.md:124`) and holds
    only `.gitkeep`. `CroftC/.claude/SHARED-CODE.md` rule 4: a copy of our own code is a
    register row plus a TODO.
20. **What the module's build file already has, and lacks** (`android/social/build.gradle.kts`,
    read in full at Pass 3). It applies `com.android.application` (`:19`) and has no
    `buildTypes` block, no signing and no `applicationIdSuffix`; `versionName` is `0.1.0`
    (`:36`). Unit tests already include Android resources (`:58`) and return default values
    (`:59`). The test dependencies are JUnit 4.13.2, `kotlin("test")` and the plain JNA jar
    (`:102,113,119`); there is no Robolectric and no Compose UI test artifact. `:app` has
    Robolectric 4.14.1 (`android/app/build.gradle.kts:125`) and no Compose UI test artifact.
    Every configuration is locked and the regenerate command is
    `./gradlew :<module>:dependencies --write-locks` (`android/build.gradle.kts:18-22`).
    Whether a release variant can be built today is not claimed from this reading; D1 runs it.
21. **A skipped test task can report success.** The build file's own comment
    (`android/social/build.gradle.kts:68-86`) records that Gradle skipped the test task when
    only the native library changed and reported a pass, and declares the two inputs that
    stop it. So a green exit code is read together with the test report, never alone.
22. **How the module logs today.** `android.util.Log` with the tag `croft.social`
    (`SocialActivity.kt:177`): a debug line after every action (`:154-160`) and after every
    pump tick that handled something (`:139-144`), a warn line for a refusal (`:161`,
    `SocialSurface.kt:115-118`). The `state:` line prints the draft text being typed
    (`:160`). `make logcat` filters to `ing.croft.call` (`Makefile:53`) and does not show
    this tag.
23. **What the existing tests can already build without a screen.** Two real surfaces in one
    JVM, paired by code, with an offered record accepted or declined and messages both ways
    (`PairingJourneyTest.kt:36,101`; `GossipWiringTest.kt:76`); a refusal notice from a
    mistyped code (`PairingJourneyTest.kt:129`). No test reaches a fork through a surface:
    the fork banner is only built from a hand-written string
    (`E116ObligationsTest.kt:30`, `RenderingTest.kt:93`). The composer's rule is
    `enabled = state.forkBanner == null && state.groups.any { it.selected }`
    (`SocialScreen.kt:113`).
24. **The workspace rules a screen here is held to, read at Pass 3.** `MOBILE-FIRST.md:18-25`:
    the three widths are 320, 360 and 390, and 320 is the one that breaks things;
    its section "Provoke the failure": a fit check against tame content proves nothing, the
    fixtures are built to provoke the failure. `ACCESSIBILITY.md`: live regions for
    anything that changes without a navigation, reduced motion honoured, a name on every
    icon-only control. `MOCKS.md` check 44 (`CroftC/.claude/bin/workspace-audit.sh:1219-1248`)
    flags any `*.html` under a `mocks` directory without an integer `mock-version`, a
    resolving `mock-baseline` and a `<title>` ending in the same `vN`; rule 6 wants the full
    path on disk; P3 wants a decision that changes at build time written back into the mock.
    The pinned Rust toolchain `1.97.1-aarch64-apple-darwin` is installed
    (`~/.rustup/toolchains`), and `aapt2` is an executable at the path item 10 names.

Not observed live, carried as risks: the current app has not been run by this pass; what the
owner sees at MR.0 is that plan's evidence, not this one's.

## Documentation Impact

Reverse search of every name this plan adds or changes is in the Review Log. By file:

- `docs/FLOW-STUDY.md` (new) — the seven notes; A0. Each later task's re-study revises its
  sections in the same landing.
- `README.md` — a row for `docs/FLOW-STUDY.md` in the documents table; A0.
- `CHANGELOG.md` `[Unreleased]` — the app is named "Croft", themed and shelled (A1d); one entry
  per later task that changes what a person sees (A2, A3, A4, A5a, A5b-i, A5b-ii), written on
  the branch.
- `CLAUDE.md` (croft) — the paragraph at `:73-80` describes `android/social` as a separate
  dev-only module driven end to end on the emulator (it has no "single screen" wording; a
  search for it finds nothing). What it says the surface is goes stale when A2 replaces the
  screen; A2 updates it (rule G2: the claim ships with the thing that made it true).
- The words "dev-only" and "dev social app" in `CLAUDE.md:74`, `README.md:86-87`,
  `android/social/build.gradle.kts:1` and `SocialActivity.kt:24` — not this plan's: the
  release-path plan hands that wording to the delivery-engine plan's M2.6a, the task that makes
  it false. No task here edits them.
- `android/social/src/main/res/values/themes.xml:2-4` — the comment says the theme deliberately
  has the calling app's parent so the two look like one product. Stale once A1a draws our own
  scheme. It is corrected by the part that edits that file (A1c-ii, if the dark-launch flash
  needs the window theme changed); otherwise A1d files it in `TODO.md`.
- `TODO.md` (croft) and `CroftC/.claude/SHARED-CODE.md` § Register of copies (meta-repo, its
  own PR) — the colour values in `CroftTheme.kt` are a hand copy of croft-pwa `tokens.css`
  (rule 4: a register row plus a TODO). Both lines are written in A1d.
- `ops/RUNBOOK-s2-two-device-sealed-chat.md` — its rungs describe the current single screen.
  A2 changes what those steps look like; A2 adds a dated note at the top naming the commit the
  rungs were run at, and does not rewrite recorded results.
- `docs/PLATFORM-POSTURE.md` — owned by M4.3 (delivery-engine); A5a's wording must match it and
  A5a edits nothing there.
- `CroftC/.claude/MOCKS.md` (meta-repo, its own PR) — a croft row in the per-repo table, in the
  landing that adds the first capture script (A1d).
- `CroftC/.claude/TESTBED.md` (meta-repo) — one line that ArcaneChat is installed on a named
  test phone for the study and where its throwaway account is kept (location only); A0.
- croft-pwa `docs/ACCESSIBILITY.md` § Non-web surfaces — says croft/android is one Compose
  screen with no gate. Stale once A1c-i adds a second surface; a follow-up line there is filed
  in `TODO.md` by A1d, not edited from this plan (another repo's canonical document).
- `mocks/` (new directory in croft; `MOCKS.md` rule 5 names it) — created by A1d with
  `mocks/snaps/shell/`; A2 adds `mocks/conversations.html`, its claims file and
  `mocks/snaps/conversations/`. Searched at Pass 3: croft has no `mocks` directory, and the
  README's list of top-level directories (`README.md:118-124`) has no line for one. That
  line is written in A2's mock part, with the first mock page, and D3 counts it in that
  part's write-set; A1d is already at three entries and adds captures only. The row for the conversations mock in `MOCKS.md` § "What is not met yet" is written in
  A2's meta-repo PR.
- `android/social/build.gradle.kts` and `gradle.lockfile` — the test artifacts D1 names,
  in the harness commit before A1a, with the reason for each beside it as the file's other
  dependencies have.
- "Croft Social (dev)": 2 tracked files in croft (`AndroidManifest.xml:26`, `SocialScreen.kt:62`),
  0 in any markdown, 0 in discovery, 0 in `CroftC/.claude`. Both handled (A1b the label,
  A1c-ii the title line).
- `Theme.CroftSocial`: 2 files (`AndroidManifest.xml:27`, `themes.xml:5`). Not renamed.

## Delivery shape

- **Where.** A new worktree `worktrees/social-app/croft`, branch `claude/social-app`, with its
  `FEATURE.md`. It does not exist yet. The plan file itself is edited on
  `claude/drystone-apply` until then.
- **Pull requests.** One per task: A0; A1 (five commits: A1a, A1b, A1c-i, A1c-ii, A1d, each
  green); then one per later task as its gates open, A5b-i and A5b-ii each its own. Each rebased on `origin/main`, merged with a merge commit and a
  `land:` subject. Push and open without asking; merge once checks are green (parent decision 65, owner 2026-12-22).
- **The gate.** croft's declared gate is `make gate`, run with
  `PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"` from the worktree,
  and named in the PR. CI: `gate`, `core-purity`, `ports-and-ffi`, `shell-apple`,
  `security / deps`, `security / secrets`. By the owner's decision of 2026-12-22, branch
  protection is on for croft `main` for the three code checks, `gate`, `core-purity` and
  `ports-and-ffi`: each is a required check, and a red run blocks the merge (the
  repository's admin can override). `shell-apple` and the two security scans stay advisory:
  a red run of one of those is read and reported and does not block. A dependency added to `social` updates
  `android/social/gradle.lockfile` in the same commit and is read against `SUPPLY-CHAIN.md`
  before it is added.
- **Device and emulator runs.** Any run on a phone claims `testbed--<device>` and seats the
  queue (`bash .claude/bin/device-queue.sh --have samsung`) first. Captures come from the arm64
  emulator, not a phone. Because the emulator does not show the navigation-bar defect
  (Verified Assumption 16) and phones differ in font, font scale and density, A1c-ii and every
  later task with a phone run also take a screenshot on the phone; from A2 on it is laid
  beside the approved frame, and a mismatch reopens the mock.
- **Test-first, in every part (Pass 3).** The order inside each part: (1) the tests the part
  names are written and run before any production line, and each is seen to fail for the
  reason its line gives ("RED because"); where the first failure is only "does not compile",
  one assertion failure is also seen before the code is called written; (2) the code; (3)
  `make gate`; (4) the test report is read, not the exit code alone
  (`android/social/build/test-results/testDebugUnitTest/*.xml`: the new titles are present,
  failures 0, skipped 0, and the module's total is today's 38 plus what this plan has added
  so far), because a skipped test task can report a pass (Verified Assumption 21). Expected
  values come from outside the code under test: colours from croft-pwa `tokens.css` at a
  recorded sha, contrast floors checked against worked WCAG values, status words from the
  M0.1 document, posture strings from `docs/PLATFORM-POSTURE.md`. A part whose code branches
  (a mapping from a state to words, a row with three or four states) ends with a mutation
  step before it is called done: there is no Kotlin mutation tool in this repository, so it
  is three to five named mutants run by hand, each on a committed green state, each restored
  with `git checkout HEAD -- <path>` only after `git status --porcelain <path>` shows the
  mutant is the file's only change, the whole module suite re-run after each restore, and
  every survivor written in the Execution Log as equivalent or a real gap (Decided by agent
  23).
- **The claim rule, tested in every part that shows a state (Pass 3).** croft's rule is that
  a surface never claims a capability it has not confirmed and never reports an outcome it
  did not observe. Its home in the spec is the true-up's owner decision 31, a MUST: "a client
  MUST NOT present an identity, reachability or admission state it has not confirmed against
  a live signal" (TU:112). That decision names identity, reachability and admission; croft's
  rule is wider (it also covers a message's status and an action's outcome), and this plan
  holds every screen to the wider one. Each part that shows a state has at least one test built to fail when the
  screen is optimistic: it puts the engine in the state where the thing did not happen (a
  send with no neighbour, a "remove" the engine refuses, a failed read, a switch turned on
  while the relay refuses, a signal not yet heard) and asserts the screen says that and does
  not show the hoped-for words. Where they exist, three states are told apart: true, false,
  and not yet known; not yet known shows neither sentence. A value the screen has no words
  for fails loud: the mapping is an exhaustive `when` with no `else`, and a test compares
  the set of words it can produce with the set in the M0.1 document (sets, not counts). No
  test of a state passes by the test itself calling `state()`; the state reaches the screen
  the way it does on a phone.
- **Accessibility and fit, tested in every part that adds or moves a control (Pass 3).** One
  test a screen, at the level D1 allows, over the stress population of D2 (the longest
  persona name, the longest status word, an empty state): every node with a click action
  has a text label or a `contentDescription` and touch bounds of at least 48dp each way
  (Material's minimum, above the workspace floor of 44); no content text is set below 12sp;
  whatever changes with nothing tapped (the refusal notice, a status word, the "no path"
  sentence) is a polite live region; and at 320dp, 360dp and 390dp wide, at font scale 1.0
  and at the largest the system offers, every control the screen owns is still displayed
  and no two clickable nodes overlap. Its RED is a control built without a label or below
  the size, seen to fail once. If D1's outcome is (c), the same facts are read on the
  emulator from `adb shell uiautomator dump` by the capture script. No part adds an
  animation of its own; one that does honours the system's animator scale and says so. This
  is croft's first accessibility check in a gate (Verified Assumption 12).
- **Phone checks for what the emulator cannot show (Pass 3).** In any part that adds or
  moves a text field, a bottom-anchored control or a full-height screen, on the Samsung with
  gesture navigation: (1) keyboard down, `adb shell uiautomator dump`: the lowest control's
  bottom edge is above the navigation bar's top edge, both numbers written down (the rung 5
  defect was recorded this way: Send at y 2199 to 2256, the bar from 2205); (2) keyboard up:
  the focused field and its Send or confirm control are inside the visible window, by the
  same dump and a screenshot; (3) the top bar's text is below the status bar's bottom edge;
  (4) a cold start in dark mode, looked at for a light flash; (5) the same screen at the
  largest font scale. A second phone in the run is checked in its own navigation mode,
  which is recorded.
- **Logging (Pass 3).** The module's pattern is kept (Verified Assumption 22). Each part
  extends it: a debug line when the place in front changes (`place: <name>`), one when the
  theme is applied (`theme: dark=<bool> source=device|stored`), and the `state:` line gains
  the fields the new screen shows, as counts and state names only (a count per status word,
  the people count, `noPath=true|false|unknown`, the posture asked for and the posture in
  effect, the relay switch and whether it admitted). A failed read or a refused action is a
  warn line with the engine's words and is also shown on screen, never one without the
  other. No line this plan adds carries a message body, a draft, a persona name or a
  pairing code (Decided by agent 26); the draft text in today's line is Open Question 11.
  The log is read with `adb logcat -d -s croft.social`, since `make logcat` shows the
  calling app only.
- **Checkpoints (Pass 3).** One commit a part, each with a green gate, and before the next
  part starts: the test totals from the report; `git show --stat HEAD` read in full against
  the part's write-set (nothing outside it, and no file from another project's app); the
  debug build launched on the emulator and its `place:` line read in the log. Each goes in
  the Execution Log with the part id and the commit, and a phone run adds the device, its
  navigation mode, the font scale and the screenshot paths. Phone screenshots are committed
  under `mocks/snaps/<slug>/phone/` and listed in that set's manifest, beside the frame
  they are compared with (Decided by agent 24). A break found later is located by the part
  commits: `git bisect` over the task's branch with
  `cd android && ./gradlew :social:testDebugUnitTest`.
- **Contested surface.** `android/social/**` is also written by sibling tasks: the
  delivery-engine plan's M1.16, M2.7c and M4.3a; the identity-and-pairing plan's M3.1d, M3.2c,
  M3.3a, M3.3b, M3.4b, M3.4c, M3.5c and M3.7c; the test-rig plan's MH.8b; the helpers plan's M5.1d
  and M5.2c; the release-path plan's M0.5b, M0.5c and M0.5h (the build file, the manifest and
  a digest file, no Kotlin); and the release tasks that bump the module's version in
  `build.gradle.kts` (delivery-engine M2.6a and M4.7, identity-and-pairing M3.6, helpers
  M5.4). The people plan's PP.1b
  and PP.2b write no file in the module: their part ends at the generated binding for the
  people read, and the journey test that reads it is A3's and A4's (as that plan's Delivery
  shape says). The ownership rule, stated
  the same way in every plan that writes the module: "The social-app plan owns layout, wording
  and composables. The sibling task owns the engine call, the FFI surface and the journey test.
  Where both touch one Kotlin file, the sibling's wiring lands first and the social-app task
  follows." Several sibling parts say they land a plain composable of their own so their
  journey test has something to drive (identity-and-pairing M3.3a "the plainest composable",
  M3.3b's scan screen, M3.5c "a plain screen"; delivery-engine M1.16 writes `Rendering.kt`).
  That is read as inside the rule: a sibling part may land the plainest composable its test
  needs, marked provisional, and the social-app task that follows replaces it (Decided by
  agent 16). The test-rig plan's MH.8b depends on this plan only if that plan's Q6 is
  answered "wait for the rebuilt app", and then on A1c-i, the last A1 part that edits
  `SocialActivity.kt`, and no later one (that plan now names A1c-i itself), because M2.6 gates on MH.8 and on A3 and a wait for the whole rebuild would be a
  circle (which lands first is still that plan's Q6, the owner's). While any sibling holds a
  worktree on croft, the two sessions message each other before either edits the module
  (COORDINATION rule 3).
- **Other repositories.** The `MOCKS.md` and `TESTBED.md` lines are PRs to the CroftC meta-repo.
- **Release.** This plan cuts no release and has no release task. The first published build
  is M2.6 through the release-path plan's workflow. The family's dry-run tag form,
  `croft-social-dry-v<versionName>-rc.<N>`, belongs to the sibling release tasks (M2.6b, M3.6,
  M4.7, M5.4); no task here writes a tag.
- **Rollback.** No task here changes the store's format; the app's redb store is untouched by
  this plan. Beyond that, by case:
  (1) before the first release (the delivery-engine plan's M2.6), a task is undone by
  reverting its merge commit, newest first: the tasks stack on the same files, so reverting A1
  under a landed A2 is not a clean revert and is not attempted;
  (2) after M2.6, rollback of anything a person has installed is a new release, as the
  delivery-engine plan's Delivery shape says; an installed build is not downgraded in place;
  (3) A5a stores two preferences (the theme choice, the background choice); a build without
  A5a ignores them, and a revert of A5a says so in its commit;
  (4) reverting A3 would leave M2.7c's "remove" with no screen and M2.6b's run without
  what it depends on, so A3 is fixed forward once M2.6b's run has started;
  (5) the meta-repo rows (`MOCKS.md`, `TESTBED.md`, `SHARED-CODE.md`) and ArcaneChat on the
  test phone are outside any croft revert; each is undone by hand, and A6 lists them.
- **Calendar.** None. A0 needs the owner to read two notes; A1d and later need the owner to
  look at captures.

## Concurrency Map

All tasks sequential: each one edits the files the one before it left (`SocialActivity.kt`, the
shell, the screens), A1 needs A0's chat-list note, and A2, A3, A4, A5a, A5b-i and A5b-ii each
wait on a different sibling plan's parts (A3 and A4 on the people plan's PP.1b and PP.2b among
them).
A0 alone could run beside sibling plans' work, since it writes only documents; it still waits on
the parent ACCEPTED (walk item P1-1).

## Phases

"Task" is this plan's word for a phase. None starts before the parent plan is ACCEPTED, the
discovery tasks and A0 included (walk item P1-1, answered "12": the looking that may start
early is the real-constraints plan's, not this one's). Each has a Success that can be checked.

### Phase 0: Discovery

- [ ] **D1: How is a screen in `social` proven to be wired, at the tier the gate runs?**
  Today no test reaches a composable (Verified Assumption 8), so a new screen could be drawn,
  tested through `Rendering`, and never shown.
  - **Probe:** in the task worktree, add Robolectric 4.14.1 (the version `:app` already uses)
    and the Compose UI test artifact from the BOM the module pins to `social`'s test classpath;
    write one test that sets `SocialScreen` with a hand-built `SurfaceState` and asserts a text
    node; run `./gradlew :social:testDebugUnitTest`. Read each added artifact against
    `SUPPLY-CHAIN.md` (licence, advisories, what the lockfile gains) and record the lockfile
    line count before and after.
    *Second probe (Pass 2):* that first test proves a composable can be rendered, not that
    the activity shows it: a test that itself wraps `CroftTheme { SocialScreen(...) }` stays
    green if `SocialActivity` never calls `CroftTheme` or `CroftShell`. So also launch
    `SocialActivity` itself under Robolectric, with the desktop cdylib on `jna.library.path`
    as the journey tests have it (the view model opens the store through the native library,
    Verified Assumption 4), and assert a text node of the real screen.
    *Also to record, none of it known today:* which Gradle configurations' lock state the
    added artifacts change (the build locks every configuration, `android/build.gradle.kts:21`;
    a reviewer expects a test-manifest artifact on the debug classpath as well as the test
    one, which this probe confirms or refutes; `:app` has Robolectric and no Compose UI test
    artifact, so there is no precedent in the repository); and whether `:social` already has
    a release variant before the release-path plan's M0.5b (`./gradlew :social:tasks --all`,
    read for `Release`), which decides whether A1b can test the release label itself.
    *Third probe (Pass 3):* a test that launches the activity and finds a text node still
    passes if the activity never applies the theme, so also find out how a drawn colour is
    read through the activity: capture the root to an image under Robolectric's native
    graphics mode and read the background pixel. Record whether that works, and whether
    Robolectric 4.14.1 runs against the module's `compileSdk = 35` as it stands or needs an
    SDK pinned for the tests. If no pixel can be read on the JVM, the theme's wiring proof
    is the capture script's pixel check on the emulator (A1d) under every outcome below.
    *What is promoted, and how.* The harness lands as its own commit before A1a with one
    test of today's screen through the activity. That test describes code that already
    works, so it cannot begin RED; it is seen to fail once with the asserted title text
    changed to one the screen does not have, the output goes in the Execution Log, and it
    lands asserting today's title. Each added artifact's lock lines land in the same commit
    (`./gradlew :social:dependencies --write-locks`, Verified Assumption 20).
  - **Success criteria:** one of three recorded outcomes, with the dependency list and its
    reasons. (a) The activity launches under Robolectric: A1a's and A1c-i's wiring tests go
    through the activity. (b) Only a composable renders: tests at that level are kept as
    tests of the screen, they are not called wiring tests, and the proof that the activity
    shows the theme and the shell is the A1d capture. (c) Neither works: every screen stays a
    thin function over a pure state object tested on the JVM and the proof of wiring is the
    emulator capture.
  - **Disposition:** `promote` — the harness and its first test land in A1a.
- [ ] **D2: Where do hermetic captures of an Android surface come from?** MOCKS rule 3 wants a
  repo-owned script, a named population that is not a live account, standard frames, and a
  refusal on uncommitted UI files; croft has none of these (Verified Assumptions 10, 12).
  - **Probe:** `make ffi-android` first (the native library under `jniLibs` is not tracked, and
    an APK assembled without it installs and cannot load the core; Verified Assumption 10),
    then on the arm64 emulator (`make emulator`) install `social-debug.apk`, seed a
    store by a fixed script, set the theme with the platform's night-mode switch, capture with
    `adb exec-out screencap`; record the emulator's pixel size and density and how it maps to
    the 390 × 844 frame.
    *Added in Pass 2.* Name the seeding mechanism, which is not known today: the store is
    private to the app, and A2's Proposed frame needs a two-party state on one emulator (a
    message that reads `held` and one that reads `delivered to <persona>`). Candidates to try,
    none assumed: a store file built on the laptop by a fixed script and pushed with
    `adb shell run-as`; a second peer on the laptop driving the emulator's app. Say what the
    population is and that it is no live account, and build it to stress the surface (MOCKS
    P2): the longest persona name the app allows and the longest status word of the
    spec-proposals plan's M0.1 list (today `received on another of <persona>'s devices`), and
    an empty state. Record where a capture set lives: `mocks/snaps/<mock-slug>/` with its own
    manifest, one directory a mock (MOCKS rule 3).
    *Added in Pass 3.* Also try, and record the result of, the checks the script will make
    without a person looking: `adb shell uiautomator dump` read for a named text node and
    for a control's bounds in dp, and one background pixel of a capture compared with a
    known colour value. And record how the script will know it failed: no emulator
    attached, an emulator that is not arm64, no native library under `jniLibs`, the app not
    in front after launch, a capture of zero bytes. Each of those is a refusal with words
    and a non-zero exit in A1d, never an empty or stale set.
  - **Success criteria:** two captures (light, dark) of the same seeded state taken twice with
    identical bytes or a named reason they differ; the frame mapping written down; the seeding
    mechanism named and shown to put a two-party state on screen, or a recorded reason it
    cannot, in which case A2's Proposed frame cannot be captured as the mock rules require and
    that goes to the owner before A2's mock is drawn.
  - **Disposition:** `promote` — the script lands in A1d.
- [ ] **D3–D6: per-milestone surface tracing (run at the start of A2, A3, A4, and A5a, A5b-i
  and A5b-ii, not now; D6 is run three times, once for each part of A5).**
  The engine surfaces those tasks draw do not exist yet (no status field crosses `ffi` today,
  Verified Assumption 5; no people list, no `PairingRecord`, no setting). D4 reads what the
  people plan's PP.1b landed, D5 what PP.2b landed, D6's second run what the helpers plan's
  M5.1d landed and its third what M5.2c landed (the relay leg of the cellular run, its M5.1f,
  runs after A5b-i). For each task:
  - **Probe:** read the `ffi` surface and the journey tests the gating sibling tasks landed;
    list the files the screen needs; re-run the gap-analysis step on that task.
    *Added in Pass 2, for every run:* (1) read the screen being replaced as well as the
    sibling's surface, and confirm the table in § "Today's controls and where each one lives"
    row by row against the code as it then stands: every control reachable before the task is
    reachable after it, or its row names the replacement that landed; (2) trace what makes
    the screen redraw for each state the task shows. Today only an action or an inbound
    artifact does (Verified Assumption 17), so a state that changes with no artifact (a path
    lost, a peer gone, a helper dropping) is not redrawn. Name the event that republishes it
    and which plan's part provides it; if none does, that is a finding for the sibling plan
    before the screen is built, not something the screen papers over.
    *Added in Pass 3, for every run:* (3) for each state the task shows, write the title of
    the test that fails when the screen is optimistic, and the engine state that test
    builds (§ Delivery shape, the claim rule); if the sibling's surface cannot be put in
    that state from a test (no way to withhold an acknowledgement, no way to make a read
    fail, no way to make the relay refuse), that is a finding for the sibling plan, and the
    task does not start on a fake that accepts everything; (4) name the task's accessibility
    and fit test and its edits to the controls test; (5) say which of the five phone checks
    apply to the screens the task adds; (6) list the branching code the task adds and the
    hand mutants its mutation step will run.
    *Added by the spec alignment pass, 2026-12-22:* (7) at D3, and again at each later run:
    which freshness state the view carries for a whole conversation and for the chat list.
    The spec requires one: a participant "**MUST NOT** display a view as "current" unless
    it is both caught up to the best-seen tip **and** has heard a beacon within the tier's
    freshness horizon; otherwise the view **MUST** surface as "behind" or "unverified."
    Silence **MUST NOT** be rendered as currency" (P2:1180). The state is the delivery-engine
    plan's to carry and the word is the spec-proposals plan's M0.1; D3 names the field and
    the event that republishes it, and if the view carries none that is a finding for the
    delivery-engine plan before A2 is built (A2 test 9); (8) at D3: whether the engine
    accepts a send in a group with an open contradiction. A2 test 6 needs it to; if the
    engine refuses, that is a finding for the delivery-engine plan before the composer's
    rule is changed, and not a reason to keep the block on screen; (9) at D6's third run:
    the three observed events `held by <helper>` rests on (the helper's accept receipt
    arriving, the recipient's acknowledgement arriving, the declared window passing on this
    phone's own clock), each by the field or event M5.2c carries it in (A5b-ii test 2).
  - **Success criteria:** the task's Call chain, Wiring test and Write-set name real files and
    test titles, each part within three files, with a Review Log entry; the controls table
    confirmed; for each state shown, the redraw trigger named, and at least one wiring test
    of the task goes through the view model (or the activity, per D1), not through
    `SocialSurface.state()` called by the test, because a test that calls `state()` itself
    stays green when the screen is never told to redraw.
  - **Disposition:** `throwaway` (knowledge only).

### A0 The up-front flow study

- [ ] **A0 The up-front flow study.** *Probe:* a written note per flow for all seven, in our own
  words: what it does step by step, what we keep, what we change, why. Sources: their source
  and help pages, and ArcaneChat running on the Samsung or the emulator with a throwaway relay
  account ([device: android], TESTBED claim and device queue first; the account's credentials
  are never committed; never the Pixel, which is the owner's personal phone, borrowed a run at
  a time). *Success:* seven notes in `docs/`, none quoting their code or layouts; the
  owner has read the chat-list and people notes. *Gates:* parent ACCEPTED.

**Goal:** the lessons we are leaning on are written down before any screen is drawn.
**Call chain:** none; this task produces a document and no code. What keeps it connected: the
README's documents table lists it, and A1c-i, A2, A3, A4, A5a, A5b-i and A5b-ii each cite the
section they build from and revise it in their own landing. Flow 2 (onboarding) is studied here
and no later task re-studies or builds it: decision 10's table gives it no milestone, and
whether one gains it is Open Question 9.
**Wiring test:** none (no code). The check that it is not orphaned is the README row plus the
citations above; the broken-reference habit applies (every path in it resolves).
**Depends on:** parent ACCEPTED. For the device part: a `testbed--<device>` claim and a seat in
the device queue.
**Write-set:** `docs/FLOW-STUDY.md` (seven sections, one per flow; the Approach's "one written
study" and this task's "seven notes" are the same file), `README.md` (one table row). In the
CroftC meta-repo, by its own PR: `.claude/TESTBED.md` (one line).
**Risks:** a note drifts into paraphrasing their layout closely enough to be a copy; the rule is
steps and reasons in our words, no file of theirs open while writing. Their app's account
creation uses a public relay of theirs; no name, address or other detail of the owner's goes
into it. ArcaneChat left installed on the Samsung changes that phone's state for other runs;
the TESTBED line records it and it is removed when A5b-ii closes.
**Done when:**
1. *Behavioural:* a person can open one file and read, for each of the seven flows, what their
   app does, what we keep, what we change and why; the owner has read the chat-list and people
   sections (recorded in the Execution Log with the date).
2. *Verification:* `grep -c '^## Flow [1-7]' docs/FLOW-STUDY.md` prints 7;
   `grep -c 'FLOW-STUDY' README.md` prints 1 or more; `grep -c '^```' docs/FLOW-STUDY.md`
   prints 0 (no fenced block); every backticked path in the file that starts `android/`,
   `docs/`, `plans/`, `ops/` or `env/` exists (a loop over them with `test -e`, printing
   each one that does not; it must print nothing, and is first shown to print a line for a
   made-up path); `git show --stat HEAD` lists `docs/FLOW-STUDY.md` and `README.md` and
   nothing else. Dry-run at Pass 3, before the file exists: the first command fails with
   "No such file" and exit 2, the second prints 0, and on a scratch file with two flow
   headings and one fenced block the first and third print 2 and 2, so each can fail.
**Order of work (Pass 3).** The checks above are written into the pull request description
before the notes are, so the note is written against them. Each section ends with the same
four headings (what their app does, what we keep, what we change, why), and a later task's
re-study edits its section in that task's own landing, with the date.
**Validation:** narrow (a document). The owner's read is the gate. The one outward act is
the throwaway account on a public relay of theirs: made once, with a person watching,
nothing of the owner's entered, its location (not its credentials) on the TESTBED line, and
deleted at A6 if their app offers deletion, or recorded there as left behind.

### A1 Theme and shell (five parts)

- [ ] **A1 Theme and shell.** *Probe:* RED-first: the tectonic tokens as a Compose theme, light
  and dark, with each text/background pair's contrast asserted in a test as croft-pwa's
  `brand-tokens` does; the app label "Croft (dev)"; an empty two-tab shell (conversations,
  people). The five existing test files keep passing or are rewritten with the reason stated.
  *Success:* the gate is green; a capture of the engine in both themes, handed over as a full
  path. *Gates:* A0's chat-list note.

Split in Pass 1 because the honest write-set is eleven files, and A1c split again in Pass 2
(the hosted screen draws its own title and its own system-bar padding, so the shell part
has to touch `SocialScreen.kt` too). Each part leaves the app launching and the existing 38
tests green. Through all of A1 every control of today's screen stays where it is, inside the
Conversations place (§ "Today's controls and where each one lives").

- [ ] **A1a The Croft theme, applied.**
  **Goal:** the app draws in the tectonic palette, light and dark, following the device.
  **Changes:** the tokens for both themes as plain values with the role each plays (the ten
  of the design table plus the three `-ink` tokens the contrast pairs name, Verified
  Assumption 11; the values are read from croft-pwa `tokens.css` when the part starts), and a
  Compose colour scheme built from them; `SocialActivity` sets its content inside it.
  **Call chain:** `SocialActivity.onCreate` (`SocialActivity.kt:32`) → `CroftTheme` (new) →
  `SocialScreen`.
  **Wiring test:** per D1's outcome. (a) If the activity launches under Robolectric: `the
  activity's content is drawn with the Croft scheme in light and in dark` (launches
  `SocialActivity` and reads a themed colour). (b) or (c) If only a composable renders, or
  nothing does: the A1d capture in both themes is the wiring proof and this part is not done
  until A1d is; a test that wraps `CroftTheme` around a screen itself is kept as a test of the
  scheme and is not counted as the wiring test (there is no separate content function to
  render through, Verified Assumption 4). RED at start either way: there is no scheme of ours
  today.
  **Tests first (Pass 3), in `CroftThemeTest`, each RED before `CroftTheme.kt` has a value:**
  1. `every text and background pair meets its floor in light and in dark`: the eight pairs
     of croft-pwa `brand-tokens.test.ts:40-48` (ink on bg, ink-muted on bg, ink on surface,
     link on bg, accent-ink on accent, active-ink on active, danger-ink on danger at 4.5;
     focus on bg at 3), read from the scheme's roles as the screens use them, sixteen
     assertions, each named in its failure message.
  2. `the contrast function agrees with worked values`: black on white is 21; `#767676` on
     white passes 4.5 and `#777777` on white fails it. Without this the function could be
     wrong in the direction that passes everything, and the floor could be `>` where it
     should be `>=`.
  3. `the colour values are the ones in croft-pwa tokens.css`: the thirteen values a theme,
     compared by name as a set with a table typed into the test from `tokens.css` at a sha
     the test's comment records. Two hand copies checking each other catch a slip in
     either; they do not catch the web tokens moving later, which the register row says.
  4. `the device's night mode picks the scheme, and there are only two`: light gives the
     light values, night the dark ones.
  5. The wiring test above, by the means D1's third probe found: the background pixel of
     the launched activity equals our `bg` in each mode. It first asserts that our `bg`
     differs from Material's default background in both modes, so it cannot pass by
     coincidence, and it is the test that fails if `SocialActivity` does not call
     `CroftTheme`.
  **Mutation step:** by hand, on the committed green state: the floor comparison `>=` made
  `>`; the light and dark tables swapped; one pair dropped from the list; the activity's
  `CroftTheme` call removed. Each must turn a named test red.
  **Logging:** `theme: dark=<bool> source=device`, once when the content is set.
  **Depends on:** A0's chat-list section; D1; Open Question 1 (type).
  **Write-set:** `android/social/src/main/java/ing/croft/social/CroftTheme.kt` (new),
  `android/social/src/test/java/ing/croft/social/CroftThemeTest.kt` (new),
  `android/social/src/main/java/ing/croft/social/SocialActivity.kt`. If D1 adds dependencies:
  `android/social/build.gradle.kts` with `gradle.lockfile` as one unit, which makes this part
  four files, so the harness then lands as its own commit before A1a.
  Decided by agent 17: the values live in `CroftTheme.kt` in the module, not in `design/`,
  because `design/` is an empty placeholder among the shared Rust directories with nothing
  that carries a value from it to Kotlin, and inventing that carrier is not this part's job.
  They are a hand copy of croft-pwa's tokens, so A1d writes the register row and the TODO
  that `SHARED-CODE.md` rule 4 asks for (Documentation Impact).
  **Risks:** a pair passes on the web tokens and fails after Material maps roles differently;
  the test asserts the pairs as the scheme uses them, not as `tokens.css` names them. Nothing
  re-checks the copy when the web tokens are re-tuned; the register row and the TODO are the
  only guard, and they say so. The
  window theme stays `Material.Light` (`themes.xml:5`), so a dark-mode launch may flash light
  before the first frame; looked for in A1c-ii's emulator and phone run and fixed there if
  seen.
  **Done when:**
  1. *Behavioural:* the installed app shows the stone-wall colours in light mode and the
     night palette when the device is in dark mode, with no setting to touch.
  2. *Verification:* `make gate` green, and
     `cd android && ./gradlew :social:testDebugUnitTest --tests '*CroftThemeTest*'` showing
     every text/background pair at or above its floor (4.5:1 for text, 3:1 for the focus ring, as croft-pwa `brand-tokens.test.ts:40-48`) in both themes.
  **Validation:** moderate: tests, then the emulator in both modes.
- [ ] **A1b The name.**
  **Goal:** the launcher says "Croft (dev)" on a development build and "Croft" on a release
  build.
  **Changes:** the label becomes a string resource with a development override.
  **Call chain:** the Android launcher → `AndroidManifest.xml` `android:label` → the resource
  for the build type.
  **Wiring test:** `the installed app is labelled "Croft (dev)" on a debug build` (reads the
  application's label through the platform, per D1's harness; without it, read from the built
  APK in the verification command below).
  **Tests first (Pass 3):** the test asserts the whole string, `Croft (dev)`, and is RED
  because the label today is `Croft Social (dev)` (Verified Assumption 2). A label typed
  into the manifest as the literal `Croft (dev)` would pass that test and ship the wrong
  name on a release build, so the release half is what catches it: where D1 finds a release
  variant, `./gradlew :social:assembleRelease` and the same `aapt2 dump badging` on the
  unsigned release APK must read `application-label:'Croft'`, seen wrong first (it reads
  `Croft Social (dev)` today). Where D1 finds none, that catch is the M0.5h install, as
  Depends on says, and the box is not ticked before it.
  **Depends on:** A1a; D1 (whether `:social` has a release variant today). The debug label
  waits on nothing else. The release label is this part's too, but where it is checked
  depends on D1: if a release variant exists today, `AppLabelTest` reads the release resource
  as well and nothing waits; if it does not, the release label is checked by the release-path
  plan's M0.5h install, the first time a release build of this app is put on a phone, and
  A1b's box is not ticked for the release half until that run records the label it saw
  (Decided by agent 18; this replaces "whichever lands second checks").
  **Write-set:** `android/social/src/main/AndroidManifest.xml`; the string pair
  `android/social/src/main/res/values/strings.xml` and
  `android/social/src/debug/res/values/strings.xml` (new; one unit, because they give one
  resource name its two values and neither is correct alone);
  `android/social/src/test/java/ing/croft/social/AppLabelTest.kt` (new).
  **Risks:** the release-path plan now states the same order from its side (read at the
  cross-plan reconcile, 2026-12-22): only A1b's release-label check waits on its M0.5b, the
  debug label may land first, and its M0.5h says before the run which label is expected,
  "Croft" if A1b is on `main` at the tagged commit, and records the label seen, from which
  A1b's release half is ticked. The development and release
  builds share one application id today, so a phone holds one of them at a time; whether the
  development build gets its own id is the release-path plan's open question Q6 (the owner's,
  PHASE-GATED there, before M0.5b). Until a release build is installed on a phone this does
  not bite; after it, "both phones show Croft (dev)" below is true only if Q6 gives the
  development build its own id, or the release build has been uninstalled for the run, and
  that uninstall removes the app's store and device key, so the phone's identity, groups and
  pairings go with it (Verified Assumption 18). If Q6 gives the development build its own id,
  the launcher then shows "Croft" and "Croft (dev)" side by side and this part's Done-when is
  read per build.
  **Done when:**
  1. *Behavioural:* both phones' launchers show "Croft (dev)" beside "Croft Call" (subject to
     the release-path plan's Q6, as Risks says).
  2. *Verification:* `make gate` green including `AppLabelTest`;
     `./gradlew :social:assembleDebug` then
     `~/Library/Android/sdk/build-tools/35.0.0/aapt2 dump badging android/social/build/outputs/apk/debug/social-debug.apk`
     read for `application-label` (neither `aapt` nor `aapt2` is on `PATH`, Verified
     Assumption 10).
  **Validation:** narrow.
- [ ] **A1c The two-tab shell (two parts).** Split in Pass 2: the hosted screen applies its
  own `systemBarsPadding()` and draws its own title (Verified Assumption 16), so a shell with
  a top bar and tabs around it means a second title and a second pass of padding unless
  `SocialScreen.kt` changes too, and that is a fourth file.
- [ ] **A1c-i The shell, hosting today's screen.**
  **Goal:** the app opens on a shell with two text-labelled places, Conversations and People.
  **Changes:** a shell composable with the app name in its top bar. Until A2 replaces it, the
  Conversations place hosts the existing screen with every one of its controls, so everything
  that works today still works (MR.0 can run before or after this). The People place says the
  people list is not built yet and that pairing is in Conversations for now. It does not say
  there is nobody: a phone updated over its existing data already has paired peers
  (Verified Assumption 18), nothing reads them for this place until the people plan's PP.1b,
  and the repository's rule is that a surface never reports an outcome it did not observe.
  **Call chain:** `SocialActivity.onCreate` → `CroftTheme` → `CroftShell` (new) → `SocialScreen`
  in the Conversations place.
  **Wiring test:** `the shell opens on Conversations and shows the existing screen; People says
  the list is not built yet` (through the activity if D1's outcome is (a); otherwise a pure
  shell-state test, which is a test of the shell and not the wiring proof, plus the A1d
  capture).
  **Tests first (Pass 3), in `CroftShellTest`, each RED because there is no shell:**
  1. The wiring test above.
  2. `People says the list is not built yet, with and without paired peers`: the same exact
     sentence when the peer count is 0 and when it is 1, and no count, no "nobody" and no
     "no one" in the place. This is the test that fails if the place is optimistic about
     an empty graph.
  3. `every control of today's screen is reached and used from Conversations`: the controls
     test (§ "Today's controls", rows 2 to 9). Rows 4 to 9 are driven on two real surfaces
     as `PairingJourneyTest` builds them (Verified Assumption 23): create a group, read
     this device's code, type the other's, see the peer count change, invite, accept on one
     pair and decline on another, see the member, send, read the line. Row 3 is the
     mistyped code's notice. Row 2 cannot be reached through a surface from Kotlin today,
     so it is driven with a hand-built state, and it names the edges of the composer's
     rule: Send is off with a fork and a selected group, off with no fork and no selected
     group, on with no fork and a selected group. The test holds the nine row ids as a set
     and fails if the set it exercised is not that set. The first of those edges is today's
     behaviour, pinned so that A1 moves nothing. It is not what the spec allows (a fork must
     not switch off sending; Open Question 3, closed 2026-12-22), and A2's test 6 rewrites
     it RED-first and changes the line.
  4. `switching to People and back keeps the draft and the selected group`.
  5. The accessibility and fit test for the shell (§ Delivery shape).
  **Logging:** `place: conversations|people` on every change of place.
  **Depends on:** A1b.
  **Write-set:** `android/social/src/main/java/ing/croft/social/CroftShell.kt` (new),
  `android/social/src/test/java/ing/croft/social/CroftShellTest.kt` (new),
  `android/social/src/main/java/ing/croft/social/SocialActivity.kt`.
  **Risks:** an icon-only tab would be the first unlabelled control in croft
  (`ACCESSIBILITY.md:143-156`); the tabs carry text. For this one commit the app shows two
  title lines and may pad the system bars twice; accepted because A1 is one pull request and
  A1c-ii follows in it, and nothing is installed on a phone between the two.
  **Done when:**
  1. *Behavioural:* a person can move between Conversations and People, and can still create
     a group, pair by typed code, invite, accept or decline a record, send and read from
     Conversations.
  2. *Verification:* `make gate` green: the new shell test and all 38 existing tests.
  **Validation:** narrow: tests, then the emulator: open, switch places.
- [ ] **A1c-ii The screen hands its title and its insets to the shell.**
  **Goal:** one title, one pass of system-bar padding, and the composer still above the
  keyboard and above the navigation bar on a real phone.
  **Changes:** `SocialScreen` loses its title line and its own `systemBarsPadding()`; the shell
  owns the insets for whatever it hosts. Same behaviour as today for every control, the
  padding moved, nothing else.
  **Call chain:** `SocialActivity.onCreate` → `CroftTheme` → `CroftShell` (owns the insets) →
  `SocialScreen`.
  **Wiring test:** `the hosted screen draws no title of its own and the app name appears once`
  (RED at start: there are two; at the level D1 allows). What no JVM test and no emulator can
  see is the navigation-bar overlap, so the proof of the insets is the phone run below.
  **Tests first (Pass 3):** the title test above, written and seen red before
  `SocialScreen.kt` is touched; the controls test of A1c-i, which must stay green with no
  row edited (this part moves padding and removes a title, and reaches no control
  differently). On the Samsung, before the new build is installed, the `state:` log line of
  the installed build is read for its group and timeline counts; after `install -r` the
  same line must show the same counts, which is how "its existing group and its lines
  still there" is checked and not only looked at. Then the five phone checks of § Delivery
  shape, each with its numbers or its screenshot. Check 1 is the one the rung 5 defect
  would fail; if the padding is lost in the move it fails here and nowhere earlier.
  **Depends on:** A1c-i.
  **Write-set:** `android/social/src/main/java/ing/croft/social/SocialScreen.kt`,
  `android/social/src/main/java/ing/croft/social/CroftShell.kt`,
  `android/social/src/test/java/ing/croft/social/CroftShellTest.kt`. If the dark-launch flash
  is seen, `res/values/themes.xml` with its night variant is a fourth file and lands as its
  own commit after this one.
  **Risks:** the composer sits above the keyboard only because of `adjustResize` and the
  padding being moved here (found on hardware, rung 5); a bottom bar can break that again.
  An update installed over existing data must still show the existing group and its lines.
  **Done when:**
  1. *Behavioural:* on the Samsung, with gesture navigation, a person opens the updated app
     over its existing data, finds the existing group and its lines still there, types with
     the keyboard up, sends, and switches places, with Send fully above the navigation bar
     and one title on screen.
  2. *Verification:* `make gate` green; a screenshot from the phone of the composer with the
     keyboard up, kept with the run's record.
  **Validation:** moderate: tests, the emulator, then one run on the Samsung
  [device: android] (TESTBED claim and device queue first; installed with `install -r` over
  the development build, never over a released one).
- [ ] **A1d Captures and the record.**
  **Goal:** the owner can look at the app in both themes from files, and the repository records
  the change.
  **Changes:** the capture script from D2; the changelog entry; the TODO line for the copied
  colour values.
  **Call chain:** `env/social-snaps.sh` → `make ffi-android` and the debug build → emulator →
  the installed debug build → PNG files and their manifest.
  **Wiring test:** the script itself, run twice on a clean tree, and refused once on a tree with
  an uncommitted UI file (the refusal is watched, not assumed).
  **Tests first (Pass 3).** The script is enforcement code, so its fixtures come before its
  captures, each watched through `bash env/social-snaps.sh` itself: (1) refused, with the
  file named, on a tree with an uncommitted file under `android/social/src/main`; (2)
  refused with words and a non-zero exit for each failure D2 recorded (no emulator, an
  emulator that is not arm64, no native library, the app not in front, a capture of zero
  bytes); (3) passes on a clean tree, twice, with the two sets compared as D2 found they
  can be. It takes `--as current|proposed`, `--out <dir>` and `--tag <word>` from its first
  version, because A2's mock needs Current and Proposed from one script (MOCKS rule 8), and
  its manifest names a baseline sha and a population for each file and merges on a re-run.
  Its checks of the running app, which are the wiring proof of A1a and A1c wherever D1 left
  one to the emulator: the two place labels are present and the app name appears once
  (from `uiautomator dump`), and the background pixel equals our `bg` in light and in
  dark. Those checks are run first against a build of `origin/main` as it stands before
  A1, where they must fail. The emulator is not in `make gate` or in CI, so this proof
  exists only when the script is run; each run's output goes in the Execution Log.
  **Depends on:** A1c-ii; D2.
  **Write-set:** `env/social-snaps.sh` with `mocks/snaps/shell/manifest.json` and the PNGs it
  writes there (one unit: the script and its output; a capture set has its own directory and
  manifest, MOCKS rule 3); `CHANGELOG.md`; `TODO.md` (the copied colour values, and the
  `themes.xml` comment if no part corrected it). In the CroftC meta-repo, by its own PR: the
  croft row in `.claude/MOCKS.md` and the row in `.claude/SHARED-CODE.md` § Register of copies.
  **Risks:** an emulator capture is not byte-stable (clock, animation); D2 names what differs.
  These are captures of the shell handed over to look at, not a mock: A1 proposes nothing to
  choose between (Decided by agent 5), so there is no mock page, no Proposed frame and no
  `mock-version` here. The first mock page is A2's.
  **Done when:**
  1. *Behavioural:* the owner is handed full paths to a light and a dark capture of the shell
     and has looked at them.
  2. *Verification:* `bash env/social-snaps.sh` exits 0 and lists the files; each listed
     file exists and is not empty, and the manifest names each with its sha and population;
     the refusals above seen; `make gate` green. The Samsung screenshots of A1c-ii are
     committed here under `mocks/snaps/shell/phone/` and listed in the manifest. The
     changelog line follows `CroftC/.claude/CHANGELOGS.md` (`scope: sentence`).
  **Validation:** moderate. The paths are printed in full and the files opened in Brave for
  the owner (`open -a "Brave Browser" <path>`); a hosted page is not used.

### Today's controls and where each one lives, task by task

Added in Pass 2. A2 replaces today's single screen, and before this table nothing said where
the things on it go between A2 and the task that replaces each. The rule, which every task
below is held to: **a control a person can reach today stays reachable, with the words and
behaviour it has today, until the task that lands its replacement, and no task removes one
without naming that replacement.** No row adds behaviour the app does not have today. Rows
cite Verified Assumption 16. D3 to D6 confirm the table against the code before each task.

| # | On today's screen | A1 (all parts) | A2 | A3 | A4 | Replaced by |
|---|---|---|---|---|---|---|
| 1 | Title line | removed in A1c-ii; the shell's top bar carries the name | — | — | — | the shell (A1c-i) |
| 2 | Fork banner, not dismissible, blocks the composer | in Conversations, unchanged | the banner is kept, shown on the conversation of the group it is about; from here it no longer blocks that conversation's composer (A2 test 6: sending stays available during a fork, P2:1080, P2:1150, P2:1184) and turns off only the controls that start a group decision in that group | kept as A2 left it | kept as A2 left it | the block on the composer: removed in A2 (Open Question 3, closed 2026-12-22). The banner's words and the fork screen: nothing yet, Open Question 7 |
| 3 | Refusal notice | in Conversations, unchanged | kept, shown above whichever place is in front, since refusals come from pairing as well as from sending | kept | kept | not replaced |
| 4 | Record offer card: accept or decline a group's record | in Conversations, unchanged | kept, shown above the chat list (a person who is joining has no conversation yet) | kept | replaced | A4's invitation screens (on M3.7c) |
| 5 | Group list, and create-group | in Conversations, unchanged | the group list becomes the chat list; create-group stays a control on it | kept | kept | the chat list (A2) |
| 6 | Pairing panel: this device's code, typing the other device's code, the peer count | in Conversations, unchanged | kept as the same composable with the same words, on a plain screen reached by a text-labelled control from the chat list and from an open conversation (Decided by agent 14) | kept; the people list (A3) links to it | camera pairing lands; whether the typed code stays beside it is the identity-and-pairing plan's (its pairing provenance has three values: scan, typed, archive) and A4 removes nothing that plan keeps | A4's pairing screens (on M3.3a, M3.3b) |
| 7 | Invite (a button of the pairing panel, enabled when a group is selected) | in Conversations, unchanged | kept with the pairing panel, row 6 | kept | replaced | A4's invitation screens (on M3.7c) |
| 8 | Members panel | in Conversations, unchanged | kept as the same composable, on the same plain screen as row 6, for the open conversation | kept | kept | not replaced in this plan (the one-stream plan's R5 calls from a member list) |
| 9 | Timeline and composer | in Conversations, unchanged | the conversation view | kept | kept | the conversation view (A2) |

**How the table is enforced (Pass 3).** By one test, not by this prose: the controls test,
`every control of today's screen is reached and used`, written in A1c-i (its fields are
there) and kept in `CroftShellTest.kt`. Every part from A1c-ii to A4 runs it and may edit a
row only in the part the "Replaced by" column names, in the same commit that lands the
replacement, by changing how that row's control is reached and never by deleting the row.
The test holds the row ids as a set, so a row quietly dropped fails it. In a part that
moves a control it is RED first: the row is rewritten for the new route before the screen
is, and seen to fail because the route does not exist yet. A row whose control is retired
(1 in A1c-ii; 4, 6 and 7 in A4) is replaced by a row for the thing that took its place, and
the part's Review or Execution Log entry names both. If D1's outcome is (b), the test
renders the shell with callbacks wired to real surfaces; if (c), the same walk is done on
the emulator by the capture script's `uiautomator` checks and run in every part's
Verification, and the part says in its Execution Log entry that the walk is not in the
gate.

What the table does not settle, and no task assumes: a designed first-run or onboarding flow.
After A2 a fresh install opens on an empty chat list with create-group and the control that
leads to the pairing panel, which is today's first run in the new layout. Whether a milestone
gains more than that is Open Question 9, the owner's.

### A2 M1's surface

- [ ] **A2 M1's surface.** The chat list, the conversation view and the status words, on the
  delivery-engine plan's M1.16. A smaller re-study of flow 1 first. *Gates:* M1.3, M1.15, the
  spec-proposals plan's M0.1.

**Goal:** a person sees their conversations as a list, opens one, and reads beside each message
which of the status words is true of it, and can still do everything today's screen lets them
do.
**Call chain:** starts as Verified Assumption 4; from `SocialSurface.state()` on it depends on
what M1.16 lands. Traced by D3.
**Wiring test:** not nameable today (D3). Its shape, two tests: (1) a journey test through the
view model and the rendered conversation that shows a message as `held` and then
`delivered to <persona>`, where the second state is reached by the screen being told to redraw,
not by the test calling `state()` (Verified Assumption 17; D3 names the trigger); (2) a journey
test that, from a fresh store, creates a group, reaches the pairing panel, pairs by typed code,
invites, accepts the record and sends, each through the control the table above gives it. The
status words are the spec-proposals plan's M0.1 list, used exactly and no other; they are
written here pending M0.1's walk and are corrected to its result before A2 starts.
**Tests first (Pass 3).** Final titles are D3's; the behaviours and their edges are fixed
here, and each is RED before its screen exists:
1. *Held is said when nothing has left.* A message sent with no neighbour reads `held` and
   no other status word. A screen that shows a hopeful word for a new line fails this.
2. *Delivery is said only on the engine's word.* With a neighbour present and the
   recipient's acknowledgement withheld, the line reads whatever word M1.16 carries for
   that state and never `delivered to <persona>`; when the acknowledgement arrives the line
   changes with the screen being told, not asked. A screen that always says delivered
   fails the first half and one that always says held fails the second. If M1.16's surface
   gives a test no way to withhold the acknowledgement, D3 reports that before A2 starts.
3. *No word when the engine gives none.* A line whose status the view does not carry shows
   no status word, and the set of words the screen can produce equals the set in the M0.1
   document.
4. *A group shows a count.* If M1.16 carries the per-member count, 0 of n, 1 of n and n of
   n each read as a count and never as a single delivered mark.
5. *The chat list.* No conversation (the empty sentence, shown only when the read
   succeeded), one, and many; the longest title; opening one shows its own lines.
6. *A fork pauses group decisions, never sending.* With a hand-built state (no test
   reaches a fork through a surface, Verified Assumption 23): in the conversation of the
   contested group the composer is on and a message typed there is sent; the controls
   that start a group decision in that group (today Invite, row 7 of the controls table)
   are off, with the banner shown; another conversation's composer and controls are on;
   and the other two edges of the composer's rule from A1c-i still hold (off with no
   selected group, on with one). This is a change of code and not only of layout. Today's
   rule is `enabled = state.forkBanner == null && state.groups.any { it.selected }`
   (`android/social/src/main/java/ing/croft/social/SocialScreen.kt:113`, Verified
   Assumptions 6 and 23). First the row 2 edge of the controls test is rewritten from
   "Send is off with a fork and a selected group" to "Send is on with a fork and a
   selected group", and seen to fail against that line; then the
   `state.forkBanner == null` term is taken out of the composer's rule, in
   `SocialScreen.kt` or in the conversation composable that holds the rule by then (D3
   names the file, and it is in this task's write-set). The spec, opened and read
   2026-12-22: "Reads and content-plane operations **MUST** use best-known state and
   **MUST NOT** be gated" (P2:1080); the gate "**MUST NOT** be extended to reads or to the
   content plane" (P2:1150); "Ordinary content has no such precondition" (P2:1184).
   If the engine refuses a send in a contested group, D3 item (8) has reported it to the
   delivery-engine plan before this test is written.
7. *The controls test,* with rows 5, 6, 8 and 9 rewritten for their new routes first
   (wiring test 2 above is this test from a fresh store).
8. *The accessibility and fit test* for each new screen, at 320dp with the longest persona
   name and the longest status word, at both font scales.
9. *A view that may be behind says so* (added 2026-12-22, alignment item AL-18; P2:1180,
   quoted in D3 to D6). When the view the engine hands over carries "behind" or
   "unverified", the chat list and the open conversation show the word M0.1 lands for it;
   when it carries current, they show none; when it carries nothing yet (a fresh launch,
   before the first signal), nothing on screen says or implies that the view is up to
   date. A screen that shows no word in the behind state fails the first, and one that
   draws a "current" claim of its own fails the third. The state is the delivery-engine
   plan's and the word is M0.1's. If D3 item (7) finds the view carries no such state,
   this test cannot be written; the finding goes to the delivery-engine plan before A2
   starts, A2 draws no freshness claim in its place, and the changelog entry of each
   release cut before the state exists says the view cannot yet say it is behind.
10. *Contested, muted and counted survive the rebuild* (added 2026-12-22, alignment item
   AL-21). Today's screen shows these and the controls test tracks controls, not states,
   so each is pinned on the new screens, through the view model: (a) a member who is the
   subject of an open contradiction reads `membership pending resolution` (today's
   words, `Rendering.kt:47`), never as a plain member and never as absent: the subject
   "projects as neither member nor not-member but `CONTESTED`", "Visible by default, not a
   dial" (P2:1066); (b) a line from an author this person has muted stays in the
   conversation and stays marked `muted` (`Rendering.kt:57-66`), since a mute "changes no
   shared state" and "affects only what the muting persona renders" (P2:1349); (c)
   wherever a count of members is drawn, a contested subject is not inside it unmarked:
   with two seated members and one contested the screen does not read as three members.
   RED because the new conversation and members screens do not exist; a screen that
   drops the label, drops the muted line or counts three fails one each.
**Mutation step:** the status mapping is branching code. By hand: two words swapped; the
"no status" case given a default word; the acknowledgement condition dropped; the fork
check read from the wrong conversation; the fork term put back into the composer's rule;
the behind state mapped to no word; a contested subject counted as seated. Each must turn
a named test red.
**Logging:** `place:` gains the conversation and the pairing screen; the `state:` line
gains a count per status word for the open conversation.
**Phone checks:** all five of § Delivery shape, for the conversation's composer, the
create-group field and the typed-code field (a 569-character code with the keyboard up).
**The mock, checked and not only made:** before the page is handed over,
`grep -c 'name="mock-version"\|name="mock-baseline"\|name="mock-proposal"' mocks/conversations.html`
prints 3, both shas resolve (`git cat-file -e <sha>`), the `<title>` ends in the same `vN`
as the meta, and the Revisions block has a line for it (check 44 reads these once the page
is on main; before that they are read by hand). The claims are matched by a loop over
`mocks/conversations.claims.json` that searches `android/social/src/test` for each test
title and prints every title it does not find; it must print nothing, and is first shown
to print a line for a made-up title (Decided by agent 25). A decision the owner changes
while looking is written back into the page's decisions table in the same landing (P3).
**Depends on:** M1.16 (and through it M1.3, M1.15), M0.1, A1, D2 (the seeding mechanism), D3.
M1.16 lands first: it owns the engine call, the FFI surface and the journey test for the
status words; A2 follows with the layout, the composables and the wording on screen (the
ownership rule in § Delivery shape).
The first mock under `MOCKS.md` is this task's, and it is made as that file says: a drawn
frame may be shown first while the direction is chosen, labelled SKETCH; the frame the owner
approves is Current beside Proposed, both captured by A1d's script from the same population,
Current from `origin/main` and Proposed from the A2 branch, pushed, so the screens exist on
the branch before the approval and the approval comes before they land. The page lives at
`mocks/conversations.html` with its captures in `mocks/snaps/conversations/` and its own
manifest; it carries `mock-version`, `mock-baseline` and `mock-proposal`, opens with the count
and the questions, and is handed over as a full path on disk. Its population is D2's, built
to stress the row: the longest persona name and the longest status word. Each promise the
Proposed frame makes is a line in `mocks/conversations.claims.json` naming the test that proves
it (rule 7, the recommended shape outside fun). The Proposed frame shows every row of the
controls table, so the owner approves where the pairing panel, the members panel and the
record offer sit and may move them.
**Write-set:** traced by D3; expected to split by screen (chat list with create-group;
conversation with the status line; the plain screen holding the pairing and members panels;
the mock page with its captures and claims as one unit). `CLAUDE.md` and the S2 runbook note
are in it (Documentation Impact).
**Risks:** the status words may not fit beside a message at phone width in both themes (Open
Question 4; the mock answers it, under the load above, and the phone screenshots check the
answer at the phone's own font and at the largest font scale). Two plans write the status
words on this surface (the ownership rule; Decided by agent 3). The composer is blocked on a
fork today and this task removes the block (test 6; Open Question 3, closed). Nothing builds
the fork screen until M0.3 is walked (Open Question 7), so from A2 the banner still carries
today's words, which name one exit and no parties; Question 7 records what the spec fixes
for that screen.
Three smaller points the spec bounds (added 2026-12-22). No task here draws a time beside
a message. If D3 or the mock adds one, it is this phone's own reading (when this phone
sent or received the line), or it is shown as the author's claim: a claimed time is "an
explicitly author-asserted value, never a protocol fact" (P2:154), and the test for it
asserts that changing the claimed time changes neither the order of the lines nor any
status word. A conversation's title, and the name in `delivered to <persona>`, are this
phone's own labels for a group and for a key: the binding of a key to a person is "a
**utility judgment** supplied by a human act" (P2:574), titles are local and never folded
(croft `CLAUDE.md`, E141), and no screen presents either as the group's or the person's
own name for itself. And the profile's presentation rider (profile:165-175) has four
items whose words are tested today (`E116ObligationsTest`) and drawn on no screen. Who
draws each (AL-21): item 1, the factual fork statement, and the fork register of item 3
are the fork-surface task Open Question 7 adds to this plan; item 2, the exposure
disclosure, and item 4, the returner's "admission voided" notice, are this plan's screens
in that same task, on states the delivery-engine plan's M1.12e carries; the mute register
of item 3 needs a way to set a mute, which no shell has, and its screen is added here when
the people plan names the task that exports mute to a shell; the governance register of
item 3 is the invitation and removal controls of A3 and A4. Until each exists, a release
says in its notes which rider items it does not draw.
A control dropped in the move from one screen to several is the failure this task is most
exposed to; the second wiring test and D3's row-by-row check are the guard.
**Done when:**
1. *Behavioural:* on the emulator and on both phones, with both apps left running, a message
   sent while the other phone is out of reach (its Wi-Fi off) reads `held`, and reads
   `delivered to <persona>` after it is back in reach (words pending M0.1's walk). If today's
   link needs the conversation opened again on the phone that was away, that tap is allowed
   here and written down; reconnecting after a restart with nothing tapped is M2.1's and A3's,
   not claimed in M1. And every control in the table above is reached and used once on a
   fresh install.
2. *Verification:* `make gate` green with the wiring tests D3 names; the owner-approved mock's
   claims each matched to a test title; a screenshot from each phone of a conversation with
   both status words, at the phone's default font scale and at its largest, laid beside the
   approved frame. A mismatch reopens the mock.
**Validation:** broad: tests, emulator captures, then the two phones [device: android x2]
(TESTBED claim and device queue first).

### A3 M2's surface

- [ ] **A3 M2's surface.** The simple people list with "remove" (M2.7); nothing to tap after a
  restart (M2.1). A smaller re-study of flow 5 first. *Gates:* M2.1, M2.7 (its parts a to c; see
  Depends on), the people plan's PP.1b.

**Goal:** People lists everyone paired with, each with "remove", and the app needs no tap to
find a peer again after a restart.
**Call chain / Wiring test / Write-set:** traced by D4 against what M2.1, M2.7 and the people
plan's PP.1b land. What is known today of the chain: the People place of the shell (A1c-i) →
`SocialSurface` → the people read PP.1b puts across the FFI (that plan names it
`ChatSession::people()`; it does not exist yet). Shape of the wiring test: the People screen
lists the people that read returns and no others; remove a person on the screen, they leave the
list, and the journey test shows their next offer refused with the reason M2.7 gives; and when
the read fails (PP.1b raises an error and never returns an empty list for a failed read), the
screen says the list could not be read and does not say there is nobody. The "not built yet"
words of A1c-i go in this task.
**Tests first (Pass 3).** Final titles are D4's; each is RED before the People screen
exists:
1. *The list is the read.* The names on screen, as a set, equal what the people read
   returns: none missing, none extra (sets, not a count).
2. *Empty and unreadable are different sentences.* A read that succeeds with nobody shows
   the empty sentence; a read that fails shows that the list could not be read, logs the
   engine's words at warn, and shows no empty sentence. One person and many are also drawn.
3. *"Remove" is believed only when the engine says so.* When the engine refuses the
   removal, the person stays in the list and the refusal's words are shown; when it
   accepts, the person leaves only after the next read no longer returns them. A screen
   that takes the row away on the tap fails the first half.
4. *"Remove" asks first, and says what it is.* The confirmation says it is local and is not
   removal from a shared group; cancelling changes nothing; removing the last person
   leaves the empty sentence. It also says, in one plain sentence asserted whole by the
   test, that the person keeps everything they already have (the messages already sent
   to them, and their place in any group the two share), and no word on the screen
   suggests the person was cut off from what they hold or that their copy was deleted
   (added 2026-12-22, alignment item AL-39). The spec's bound: authority reaches "never
   into what the member already holds" (P2:1329); removal "protects the future, not the
   past" (P2:446); and a client "**MUST NOT** present phase 1 as cryptographic exclusion"
   (P2:1513). Whether and how a removal is undone is the people plan's open question 2,
   narrowed by the same item; this screen draws no undo ahead of it.
5. *Nothing to tap after a restart.* Through the view model: with a group already in the
   store, and with no call to select a group, a message from the peer appears in the
   state. RED today, since the link starts on selection (Verified Assumption 17).
6. *The controls test* with row 6's route from the people list added, and *the
   accessibility and fit test* for the People screen.
**Mutation step:** by hand: the failed-read branch made to return an empty list; the
refused removal made to drop the row; the set comparison made a count.
**Logging:** `place: people`; the `state:` line gains the people count and
`peopleRead=ok|failed`; a refused removal is a warn line.
**Phone checks:** 1, 3 and 5 of § Delivery shape for the list (its last row and "remove"
above the navigation bar), and 2 for any field the screen has.
**Depends on:** M2.1; the delivery-engine plan's M2.7a, M2.7b and M2.7c (the local act and its
refusal, the enforcement row, the binding and the "remove" action), not all of M2.7; the people
plan's PP.1b (who is in the list: a peer you paired with and have not removed, read across the
FFI; it lands with PP.1a's rules page in one pull request); A2; D4. PP.1b owns the read and the
rule behind it; A3 owns the screen and draws nothing the read does not return.
In the other direction, as the delivery-engine plan reads since its Pass 2: M2.7d is the
take-back scenario on the laptop, depends on M2.7c and does not wait on A3; the phone rung of
take-back is a rung of M2.6b's run on the dry-run build, and M2.6b depends on A3 on main; the
real tag, M2.6c, follows a green M2.6b. So the first release waits on A3 through M2.6b.
M2.7c's wiring lands first and A3 follows with the
screen (the ownership rule in § Delivery shape).
**Risks:** "remove" is destructive; the wording says what it does and what it does not (it is
local; it is not removal from a shared Group). A list of people keyed by a hex string is not a
people view; how a person is named and how the list is ordered are the people plan's open
question 3 (the owner's, before PP.1a for order and PP.2a for names), not decided here: D4
reads what PP.1b returns and A3 shows that. The delivery-engine plan's M2.1c-i builds the
no-path state in this milestone; A3 draws no sentence for it, because decision 10's table
puts it in M4 (that plan now says the same: "A3 does not draw it"), so from M2.1c-i until A5a
the state is in the view and in that plan's log and nothing on screen reads it. The pairing panel stays
where A2 put it and the people list links to it (controls table, row 6); typed pairing is
how a person is added in the first release.
**Done when:**
1. *Behavioural:* a person can see who they have paired with, remove one, and see that person's
   messages stop arriving; after force-stopping both apps and reopening, the conversation
   resumes with nothing tapped.
2. *Verification:* `make gate` green with D4's wiring test; phone screenshots beside the
   approved frame, as A2.
**Validation:** broad, as A2: tests, emulator captures, then the two phones
[device: android x2] (TESTBED claim and device queue first).

### A4 M3's surface

- [ ] **A4 M3's surface.** Camera pairing, the full people view, the pairing record on a
  person, invitation screens, backup and restore. Re-study of flows 3, 5 and 6. *Gates:* the
  identity-and-pairing plan's engine and FFI parts (listed in Depends on) and, for the people
  view, the people plan's PP.2b.

**Goal:** pairing by camera, a people view that shows who each person is and how and when they
were paired, invitations handled per M3.7's table, and backup and restore.
**Call chain / Wiring test / Write-set:** traced by D5. This is five surfaces and will be at
least five parts (A4a–A4e), named then.
**Tests first (Pass 3).** D5 names the parts and the final titles; no part is accepted
from D5 without these behaviours, each RED before its screen exists:
- *Camera pairing.* A person appears only when the people read returns them, not when the
  camera has read a code; a card the engine refuses shows the refusal's words and adds
  nobody; camera permission denied says so and leaves whatever other way to pair the
  identity-and-pairing plan keeps; the card drawn as a code is the engine's bytes, checked
  by reading it back.
- *The pairing record on a person.* Each of the provenance values that plan defines (scan,
  typed, archive) has its own words; a person with no record is still listed and still
  removable, shows no "how and when", and never a default. No words on the row say or
  imply that Croft checked who the person is: the provenance reads as this person's own
  act with how it happened as context (for a scan, that you paired with them in person
  on this phone), and the set of strings the people view can produce, compared as a set
  by the test, contains no "verified" (added 2026-12-22, alignment item AL-17) (the people plan's PP.2a lists
  such a peer with both absent; what that row says after an update from the first release
  is the people plan's open question 9, the owner's, BLOCKING there for PP.2).
- *Invitations.* An accept that folds nothing and an accept that folds are drawn
  differently, from the count the engine returns; a decline is a shown outcome. A title on
  an invitation is labelled as the name the inviter's phone uses for the group, never as
  the group's own name: titles are this phone's or that phone's labels and are never
  folded (E141; P2:574), and the test asserts the label is there (added 2026-12-22).
- *Backup and restore.* "Backed up" is said only after the export returns and what it
  wrote is read back; a cancelled export says nothing was written; a wrong or damaged file
  is refused with words; what a restore brought back is read from the store, not assumed.
- *The controls test:* rows 4, 6 and 7 rewritten in the part that replaces each.
- *The accessibility and fit test* for every new screen; the scan screen's controls are
  text-labelled.
Each part with branching code ends with the mutation step, its mutants listed by D5.
**Logging:** `place:` for each new screen; pairing, invitation, export and import outcomes
as state names and counts, a refusal at warn. No card, code or name is logged.
**Phone checks:** all five, and four things only a phone shows: the camera preview and the
scan frame clear of the status bar, the cut-out and the navigation bar; a real camera
reading a real screen in a dim room and a bright one; the system's permission dialog; the
system's file chooser for the backup file.
**Depends on:** by lettered part, not by whole task. A4 needs the identity-and-pairing plan's
engine and FFI parts only: M3.2b (the card's chat section checked across the FFI), M3.3a and
M3.3b (the card drawn as a code; the camera reads a card), M3.4a (the pairing record stored and
read back), M3.5b (export and import through the session), M3.7c (the session applies the
invitation decision). Also A3 and D5. In the other direction, that plan's parts that put words
on a screen or run on phones depend on A4: M3.3c, M3.5d, and M3.6 (the
`croft-social-v0.2.0` release). That plan also places its M3.9 (the ring on hardware: two
phones as one persona, a gate of M3.6) after A4, and M3.9 needs a person to put a second
phone into a persona. No part of A4 draws that screen (Risks, below), so M3.9 has no screen
owner today: Open Question 8. That plan's M3.2c, M3.4c (the app writes the pairing record
when a card is read) and M3.5c write wiring into the module
and land before A4, which depends on them; its M3.4b is now the diagnostics export only (the
contact read is the people plan's PP.2b), and whether M3.4b touches the module at all is that
plan's D4 (reconciled with that plan's own Depends-on lines
by the main session, 2026-12-21). So neither plan waits on the other whole: engine parts, then
A4's parts, then the on-phone parts and the release. Where an engine part and an A4 part touch
one Kotlin file, the engine part's wiring lands first (the ownership rule in § Delivery shape).
D5 confirms this part list against that plan as it then reads.
A4's part that draws the full people view also depends on the people plan's PP.2b (each
person's row with how and when they were paired, read across the FFI from M3.4a's record), in
place of "the social-graph plan walked and accepted" (Open Question 2, answered). Only that
part waits on it. The other A4 parts (camera pairing, invitations, backup and restore) do not
depend on the people plan. The release `croft-social-v0.2.0` (M3.6) waits on all of A4 and so
on PP.2b through the people-view part; whether a release may go out with the M2 list and
without the full view is not decided here and no task assumes it.
**Risks:** a camera permission and a scanner dependency arrive with M3.3; the manifest's
comment says a permission we cannot justify is not added, so the justification is written
there. The people view's facts belong to the people plan; a screen drawn before PP.2b lands
would invent them, and that plan's open questions 3 and 4 (how a person is named; whether mute,
block and remove are one thing or three) are the owner's and shape what the row shows.
Whether the row carries any mark about a person beyond the provenance is the
persona-identity plan's question 15 (PHASE-GATED there; it informs this view and gates no
part of A4): until its answer is carried here by that plan's IF.7c, the row shows the
provenance as recorded and claims nothing more. The spec bounds any answer (alignment
item AL-17): no mark may say the system verified a person. The spec avoids "verified"
because it "would imply the system did the verifying" (P2:228); "to *recognize* is to
decide to *treat as*, never to *verify*" (P2:2948); a scan "does not *establish* trust;
it **binds existing trust to a key**" (P1:166-167); and any such signal "**MUST** be
graded, **MUST** be indexed by purpose" (P1:172). So whatever is shown is worded as the
person's own act, and what stays the owner's is whether any mark is shown and for which
purposes. The
re-study of flow 3 (adding a second device) is study only: how a second device joins a persona
is the persona-identity plan's question 4 (discovery
`alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md`), open in that plan's own walk,
and no part of A4 draws a second-device screen ahead of it (Open Question 8 carries the gap).
Rows 4, 6 and 7 of the controls table are replaced here: each A4 part that lands a
replacement removes the old control in the same part and not before, and the typed code is
removed only if the identity-and-pairing plan does not keep it.
**Done when:**
1. *Behavioural:* two fresh installs pair by pointing cameras at each other; each person's
   entry shows how and when; an invitation is accepted or declined on screen; a backup restores
   on a wiped phone.
2. *Verification:* `make gate` green with D5's wiring tests, one per part; phone screenshots
   beside the approved frame, as A2.
**Validation:** broad, on both phones [device: android x2] (TESTBED claim and device queue
first).

### A5 M4's and M5's surfaces (three parts)

- [ ] **A5 M4's and M5's surfaces.** The background setting, the "no path" wording, one setting
  per helper. Re-study of flows 4 and 7. *Gates:* MR's numbers (the Measured tables in
  `docs/PLATFORM-POSTURE.md`); M4.3; the helpers plan.

Split after the cross-plan check (finding 2): as one task it needed both M4's and the helpers
plan's work while the M4 release (M4.7) needed it and the helpers plan waits on M4.7, which is a
circle. The M4 surfaces and the helper surfaces are separate parts with separate gates. Split
again in Pass 2: the helper part as one task sat in a second circle inside the helpers plan
(its M5.1e phone run wants the relay screen done; its M5.2c, which the meer screen needs,
comes after M5.2b, which waits on M5.1e), so the relay screen and the meer screen are A5b-i
and A5b-ii.

- [ ] **A5a M4's surfaces: the settings place, the background choice, "no path".**
  **Goal:** a settings place with the background choice worded plainly and a theme choice, and
  "no path to this person right now" shown only when true.
  **Changes:** a settings place reached from the shell; the background (posture) choice, each
  option saying what it costs and what it gets; the stored theme choice (Decided by agent 4);
  the "no path" sentence on a conversation. Re-study of flow 4 first.
  **Call chain:** starts as Verified Assumption 4; from the shell on it depends on what M4.3a
  (the posture mechanism behind a setting) and the delivery-engine plan's M2.1c-i (the no-path
  state carried in the view when true) land. M4.4 lands no code: it is a measurement, the
  Pixel on LTE with no helper, read from the log; neither it nor this part waits on the
  other, and its runbook also records what the screen showed if this part has landed.
  Traced by D6, first run.
  **Wiring test:** not nameable today (D6). Its shape: a journey test that changes the
  background choice on the settings screen and reads the mechanism's state back through the
  session, and one, through the view model, that shows the "no path" sentence when the view
  carries M2.1c-i's state and removes it when the state clears, with the screen told to redraw
  and not asked (Verified Assumption 17; D6 names the event that republishes on a path lost
  or found, and if no part provides one that is a finding for the delivery-engine plan before
  this part is built).
  **Tests first (Pass 3).** Final titles are D6's; each is RED before its screen exists:
  1. *"No path" has three states.* The view says there is no path: the sentence shows. The
     view says there is one: it does not. The view has not said yet (a fresh launch, before
     the first signal): it does not show, and nothing on screen implies a path either. A
     sentence drawn from "no helper is on", or shown by default until a peer is heard,
     fails one of the three.
  2. *It comes and goes untouched.* Through the view model, the state flips with no action
     from the test and the screen follows, in both directions.
  3. *The background choice shows what is in effect, not what was picked.* With the choice
     stored as on and the mechanism reporting that the service is not running or the
     exemption was not granted, the screen says the choice is not in effect. With the
     mechanism reporting it running, it says so. A row that reads the stored preference
     fails the first.
  4. *The theme choice.* Before any choice the device decides; a stored light or dark
     overrides the device in both directions; there is no third stored value.
  5. *The wording check (the last part).* The set of posture strings on screen equals the
     set of product strings in `docs/PLATFORM-POSTURE.md`, read from that file by the
     test; RED while the provisional strings stand, and nothing marked provisional remains.
  6. *The controls test* with a route to the settings place, and *the accessibility and
     fit test* for it; the "no path" sentence is a polite live region.
  **Mutation step:** by hand: the unknown state folded into "no path"; the row made to read
  the stored choice; the stored theme ignored; one posture string altered.
  **Logging:** `place: settings`; the `state:` line gains `noPath=true|false|unknown` and
  the posture asked for and in effect; the delivery-engine plan's M2.1c-i writes the same
  state to its own log target, so the two lines can be read side by side on a phone.
  **Phone checks:** 1, 3 and 5 for the settings place; the system's battery-exemption
  dialog and the service's notification as each phone's maker draws them, which no
  emulator shows.
  **Depends on:** the real-constraints plan's results, read from the Measured tables in
  `docs/PLATFORM-POSTURE.md`; the delivery-engine plan's M4.3a and M2.1c-i (the step of M2.1c that builds the
  state); A4; D6. Not M4.4:
  it is a measurement that builds nothing, the state is built by M2.1c-i, and the
  delivery-engine plan now says the same from its side (read at Pass 3: M4.4 depends on
  M4.2 and "nothing of the social-app plan's A5a", and its runbook records the screen if
  A5a has landed). So the sentence is proven by this part's own tests and its own phone
  run, below. M4.3a owns
  the mechanism, the FFI surface and the journey test for the setting; A5a owns the screen and
  its wording and follows it (the ownership rule in § Delivery shape). In the other direction:
  M4.3b (the measurement on the built app) and M4.7
  (`croft-social-v0.3.0`, "with the posture setting") depend on A5a. A5a depends on nothing in
  the helpers plan, and M4.7 no longer waits on M5.
  The order with M4.3b, stated once because the words used to circle (the screen must match
  the posture document, and M4.3b writes that document's product strings from the built
  screen): M4.3a; then A5a's screens, with each background choice's wording marked
  provisional; then M4.3b measures on the built app and writes the strings into
  `docs/PLATFORM-POSTURE.md`; then A5a's last part, the wording check, sets the screen's
  strings to the measured ones and removes the provisional mark; then M4.7. M4.3b's
  Depends-on names M4.3a, MH.8 and this part's screen (read at Pass 3).
  **Write-set:** traced by D6; expected to be three or four parts by screen (settings place
  and theme; background choice; the "no path" sentence; the wording check after M4.3b), each
  within three files. `CHANGELOG.md` is in it.
  **Risks:** the croft rule that a surface never claims a capability it has not confirmed: every
  string here reads a live signal, not a stored setting. The wording must match
  `docs/PLATFORM-POSTURE.md` as M4.3b leaves it (the order above). The cellular run's second leg (with our relay on; it was planned as "a meeting point
  only", and since the owner's decision of 2026-12-22 the relay is fallback carriage for
  chat) is no longer M4's. ANSWERED 2026-12-21 (walk item P1-6; the owner accepted the
  four remaining items together: "Accept all as recommended"): that leg moves into M5, beside
  the relay work, and is now the helpers plan's M5.1f. So in M4 the sentence is proven against the leg with no helper, where "no
  path" is the expected truth, and A5b-i proves it again, in tests, once a relay can make a path. A sentence
  that reads only "no helper is on" and not whether a path exists would pass here and lie in
  M5; the wiring test reads the engine's signal.
  **Done when:**
  1. *Behavioural:* each background choice says what it costs and what it gets, and choosing one
     changes what the phone does; "no path to this person right now" appears when and only when
     there is none, and appears and goes with nothing tapped.
  2. *Verification:* `make gate` green with D6's wiring tests for this part; the strings on
     screen equal to the product strings in `docs/PLATFORM-POSTURE.md` after M4.3b; phone
     screenshots beside the approved frame, as A2.
  **Validation:** broad, on both phones on Wi-Fi [device: android x2] (TESTBED claim and
  device queue first). The sentence's own run: with both apps open on a conversation, the
  Samsung's Wi-Fi is turned off, the sentence appears on the other phone with nothing
  tapped, the Wi-Fi is turned back on, and it goes; the `noPath` log line is read beside
  each screenshot. The run with the Pixel on LTE and no helper is the delivery-engine
  plan's M4.4, which does not wait on this part; if it records a screen that disagrees
  with its log, that reopens A5a. The LTE run with the relay on is the helpers plan's
  M5.1f, after A5b-i.
- [ ] **A5b M5's surfaces: one setting per helper (two parts).** In the settings place A5a
  made, one switch per helper, each named for what it is. Re-study of flow 7 before A5b-i.
  The order across the two plans: the helpers plan's M5.1d, then A5b-i, then its M5.1e and
  M5.1f, then its M5.2a to M5.2c, then A5b-ii, then its M5.2d and the release M5.4. "A5b"
  written alone in a sibling plan means both parts unless it says which.
- [ ] **A5b-i The relay setting, and "no path" with a relay on.**
  **Goal:** a person can turn our relay on and off in settings and read whether the relay
  admitted this device, and "no path to this person right now" is still shown only when true
  once a relay can make a path.
  **Changes:** a helper section in settings with the relay's row: its name in plain product
  nouns, what it does for the person, the switch, and the live line saying whether the relay
  admitted this device; the "no path" sentence of A5a checked against a relay that gives a
  path, and corrected if needed. What the relay does for the person is worded by the
  owner's decision of 2026-12-22 (alignment item AL-44): it carries the chat when the two
  phones cannot reach each other directly, and helps them find a direct path when they
  can. No wording on this screen says the relay does not carry chat. For now anyone may
  use it for chat, up to a byte budget; the row says so if the helpers plan's M5.1d
  carries the budget, and says in words when the relay has stopped carrying (its M5.1b
  case d). The row also says what the relay can see, in one sentence (alignment item
  AL-48): which two devices are talking, when, and how much, and never what is said ("It
  sees endpoint identifiers, timing, and size, never content", P2:111).
  **Call chain:** the settings place (A5a) → the relay setting → what the helpers plan's M5.1d
  lands (the relay setting crossing the FFI). Traced by D6, second run.
  **Wiring test:** not nameable today (D6). Its shape: a journey test that turns the relay on
  and off on the settings screen and reads the relay's live state back through the session,
  not the stored switch; and one, through the view model, that shows no "no path" sentence
  while the relay gives a path and shows it again when the relay is turned off, with
  the screen told to redraw and not asked (Verified Assumption 17).
  **Tests first (Pass 3).** Final titles are D6's; each is RED before the row exists:
  1. *The relay's row has four states and four wordings:* off; on and not yet answered; on
     and admitted; on and refused, with the relay's words. A row that says the relay is
     working because the switch is on fails the second and the fourth. If M5.1d's surface
     gives a test no way to make the relay refuse or stay silent, D6 reports that first.
  2. *Turning it off is also observed:* the row says off when the engine reports the relay
     gone, not when the switch moves.
  3. *"No path" with a relay:* absent while the relay gives a path, whether direct or
     carried by the relay, back when it
     is turned off, unknown still shows nothing; untouched, as A5a's test 2.
  4. *The controls test* and *the accessibility and fit test* for the helper section; the
     row's live line is a polite live region.
  5. *The row says what the relay can see, and does not undersell what it does* (added
     2026-12-22, AL-48 and AL-44). The what-it-can-see sentence is on the row in every one
     of the four states, the switch off included, so a person reads it before turning the
     relay on; the set of strings the row can produce contains no "meeting point only" and
     no claim that messages never pass through the relay; and "admitted" is never worded
     as membership of anything (the helpers plan's M5.1d case 7). RED because the row does
     not exist.
  **Mutation step:** by hand: admitted read from the switch; the refused state folded into
  "not yet answered"; the "no path" sentence tied to the switch.
  **Logging:** the `state:` line gains the relay switch and `admitted=yes|no|refused|unknown`;
  a refusal is a warn line with the relay's words.
  **Depends on:** the helpers plan's M5.1d; A5a; D6. Nothing later in that plan: not its
  M5.1e, M5.1f or anything of M5.2. In the other direction, the helpers plan's M5.1e (the
  phone run with the relay on) depends on A5b-i, and M5.1f follows M5.1e; that plan now says
  the same from its side (read at the cross-plan reconcile, 2026-12-22: M5.1e's Depends-on
  names this part, and M5.1f says its run depends on the screen and the screen does not
  wait on the run). A5b-i proves the sentence in its journey test and on
  the emulator; what the screen says on the Pixel on LTE with the relay on is seen in M5.1f's
  run, which is the helpers plan's to record. M5.1d owns the engine call, the FFI surface and
  the journey test; A5b-i follows with the screen (the ownership rule in § Delivery shape).
  **Write-set:** traced by D6, within three files; expected: the settings composable, its
  test, `CHANGELOG.md`.
  **Risks:** a helper named by its mechanism and not by what it does for the person; the
  settings-copy rule is plain product nouns. A switch that reads its stored value and not
  whether the relay in fact admitted the device would break the claim rule (croft
  `CLAUDE.md`). Whether a discovery helper has a row at all is the helpers plan's open
  question, not settled here.
  **Done when:**
  1. *Behavioural:* the relay can be turned on and off and its row says what it is and whether
     it admitted this device; "no path to this person right now" is absent while the relay
     gives a path and returns, with nothing tapped, when the relay is turned off.
  2. *Verification:* `make gate` green with D6's wiring tests for this part.
  **Validation:** moderate: tests, then the emulator, then one look at the settings place
  on the Samsung at the default and the largest font scale, with phone checks 1 and 5
  (Decided by agent 27; it needs no relay and no second phone). The two phones with the relay on are
  the helpers plan's M5.1e run and the Pixel on LTE its M5.1f run, both after this part; a
  wrong row or a wrong sentence seen in either reopens A5b-i.
- [ ] **A5b-ii The meer setting, and `held by <helper>`.**
  **Goal:** a person can turn the meer (the helper that holds a message for someone who is
  away) on and off in settings, and a message a helper holds says so where a message shows
  its status.
  **Changes:** the meer's row in the helper section, with the retention window the helpers
  plan's M5.2c declares, and one sentence on what the meer can see (alignment item AL-48):
  that mail is waiting for you, roughly how much, and when you collect it, and never
  what it says ("It sees ciphertext and delivery metadata, never content", P2:115; "who
  has mail waiting, roughly how much", P2:2362; this surface "**MUST** be surfaced, not
  hidden", P2:1650). By the owner's decisions of 2026-12-22 (AL-42, AL-43) the meer is
  a person's own inbox: the row says it holds mail for you while you are away, and no
  wording says a helper holds a group's mail or offers a queue for a group, which is not
  offered in this iteration. What it holds is sealed a second time before it leaves the
  phone (the helpers plan's M5.2-seal), so the row does not need, and does not show, a
  notice that the helper can tell which group a message belongs to; the layout and wording around `held by <helper>` beside a message
  (the status word itself is the spec-proposals plan's M0.1 word, used exactly).
  **Call chain:** the settings place (A5a) → the helper section (A5b-i) → the meer setting;
  and `SocialSurface.state()` → the status on a line → the conversation view (A2); both on
  what the helpers plan's M5.2c lands. Traced by D6, third run.
  **Wiring test:** not nameable today (D6). Its shape: a journey test that turns the meer on
  and off on the settings screen and reads its state back through the session; and one,
  through the view model, that shows a message as `held by <helper>` only between the
  events this phone observed (test 2) and never as delivered until the recipient's own
  device acknowledges.
  **Tests first (Pass 3).** Final titles are D6's; each is RED before its screen exists:
  1. *Custody is not delivery.* With a helper holding the message and the recipient's
     acknowledgement withheld, the line reads `held by <helper>` and never
     `delivered to <persona>`; when the acknowledgement arrives it changes, untouched.
  2. *Only on what this phone saw* (reworded 2026-12-22, alignment item AL-16; it read
     "only while held", which would need this phone to know the helper's present state).
     The words start when the helper's accept receipt arrives on this phone, not when
     the offer is sent. They end at the first of two events this phone observes: the
     recipient's acknowledgement arriving, or the helper's declared window passing on
     this phone's own clock, counted from the receipt's arrival. With the helper made to
     drop the message early and no event reaching this phone, the words do not change,
     and the screen claims nothing about what the helper holds now. What the line says
     after the window is whatever state M5.2c carries, and nothing if it carries none.
     The bound: "Any belief about another node's state is **comparative** ... or
     **asserted** ... never canonical" (P1:233-237); a meer "cannot honestly state
     historical status" (TU:108, call 4). D6 item (9) names the three events.
  3. *The meer's row* has the same four states as the relay's row, and the retention
     window on it is the value M5.2c declares, read through the session, not typed into
     the screen. The what-it-can-see sentence is on the row in all four states, and the
     set of strings the row can produce names no group and no queue for a group (added
     2026-12-22, AL-48 and AL-43).
  4. *The controls test,* *the accessibility and fit test,* and the word-set test of A2
     again, now with `held by <helper>` in both sets.
  **Mutation step:** by hand: custody mapped to delivered; the row's state read from the
  switch; the window made a literal.
  **Logging:** the `state:` line gains the meer switch, its live state and the count of
  lines held by a helper.
  **Depends on:** the helpers plan's M5.2c (and through it M5.2b and M5.1e); A5b-i; D6. M5.2c
  owns the engine call, the FFI surface and the journey test; A5b-ii follows with the screen.
  In the other direction: the helpers plan's M5.2d (the phone run with the meer) and M5.4
  (`croft-social-v0.4.0`) depend on A5b-ii, and M5.4 so depends on both parts, unless the
  helpers plan's open question 10 (may that release ship with the relay alone; the owner's)
  is answered that way, in which case M5.4 waits on A5b-i only.
  **Write-set:** traced by D6, within three files; expected: the settings composable, the
  status line's composable or its test, `CHANGELOG.md`.
  **Risks:** helper custody drawn as delivery. What the author's screen says when the meer's
  window has passed and the message is gone from it is not this plan's to decide: it is the
  helpers plan's open question 9 (the owner's, BLOCKING there for M5.2c), and A5b-ii draws whatever state M5.2c then carries
  and invents none. The same naming and stored-value risks as A5b-i.
  **Done when:**
  1. *Behavioural:* the meer can be turned on and off and its row says what it is and how
     long it holds; a message a helper holds says so, and stops saying so when it is
     delivered.
  2. *Verification:* `make gate` green with D6's wiring tests for this part; phone
     screenshots beside the approved frame, as A2.
  **Validation:** broad: tests, the emulator, then both phones [device: android x2] (TESTBED
  claim and device queue first). It is this part's own run unless the helpers plan's
  session has agreed, in writing in both worktrees' `FEATURE.md`, to take these checks into
  its M5.2d run; an agreement not written down means two runs.

### A6 Close-out

- [ ] **A6 Close-out.** Outcome summary; Status; work deferred and where it is filed; ArcaneChat
  removed from the test phone and the TESTBED line with it; the worktree
  `worktrees/social-app` removed; the State cell of this plan's row in the parent's family table
  updated (a discovery PR); Discoveries, each answering "which pass should have caught this?".
  *Checks (Pass 3), each of which can fail:* `git worktree list` shows no `social-app`;
  `grep -c ArcaneChat` over `CroftC/.claude/TESTBED.md` prints 0 and
  `adb shell pm list packages` on the Samsung shows no ArcaneChat package; the study
  account is deleted or recorded as left; the controls test's row set is read once more
  against the table; every mutation survivor recorded as a real gap has a test or a
  `TODO.md` line; the `TODO.md` lines A1d filed (the copied colours, the `themes.xml`
  comment, the croft-pwa accessibility paragraph) are each done or still listed; and every
  box above is ticked from an Execution Log entry that names a commit, or says why not.

## Open Questions

All five questions this plan opened with were answered in the walk (decisions 4–9). The Pass 1
walk has since answered question 2 below, the start gate (header, walk item P1-1: "12") and the
cellular-leg cycle A5a carried as a risk (walk item P1-6). Pass 2 added 8, 9 and 10,
Pass 3 added 11 and the cross-plan reconcile of 2026-12-22 added 12. The spec alignment pass of 2026-12-22 closed 3 and narrowed 7. Open now: 1, 4, 5, 7, 8, 9, 10, 11 and 12; none is BLOCKING. One owner question in another plan bears on a
task here: the release-path plan's Q6 (does the development build get its own application
id), PHASE-GATED there before its M0.5b, which A1b cites.

1. **PHASE-GATED (A1a), the owner's.** Type: do Lora (titles) and Inter (body) come to Android
   in A1, or does the app use the phone's own font for now? Decision 7 named the palette, the
   contrast ratios and the copy rules; `DESIGN.md` also fixes the two typefaces, and carrying
   them means shipping font files in the app.
2. **ANSWERED 2026-12-21 (walk item P1-2).** Where the people view's facts live. The owner:
   "I think 5 and that includes 4 potentially?" The home is the people plan
   (`plans/2026-12-21-plan-people.md`), written so an atproto follow can become a second kind
   of connection in it later; the connections plan stays PARKED as the calling-side rule
   (decision 9, corrected above). A3 depends on PP.1b and A4's people part on PP.2b. What the
   view shows beyond what those reads return (how a person is named, what a connection grants,
   mute and block beside remove) is the people plan's open questions 1 to 4, the owner's and
   open there; this plan draws what the reads return and decides none of it.
3. **CLOSED 2026-12-22 by the spec alignment pass (alignment item AL-13; a correction, told
   to the owner the same day as one that stands unless they object).** It asked: today a fork
   blocks the composer entirely. Does the new conversation view keep that until the follow rules
   are decided, or change it? The spec answers it: a fork must not switch off sending. "Reads
   and content-plane operations **MUST** use best-known state and **MUST NOT** be gated"
   (P2:1080); the gate "**MUST NOT** be extended to reads or to the content plane"
   (P2:1150); "Ordinary content has no such precondition" (P2:1184); a hold "holds the
   *decision*" and "**suspends enactment**" (P2:1381); and the true-up's owner decision 44
   has the finality gate bind "only irreversible governance acts and never the content
   plane" (TU:125). One caveat, recorded: the spec's fork section has no single sentence
   that says sending continues during a fork; the answer rests on the lines above.
   Applied: A2's test 6 and the change to `SocialScreen.kt:113` it names; row 2 of the
   controls table. Keeping the block would be a change to the spec and would go through
   the spec-proposals plan's M0.3. What M0.3's walk still decides is Question 7.
4. **ADVISORY.** Whether the status words fit beside a message at phone width in both themes is
   answered by A2's mock, not here.
5. **ADVISORY, the owner's, later.** Which app identity survives when calling folds in
   (decision 5) is decided at the one-stream plan's R5.
6. **Closed by the cross-plan check (finding 9).** Sibling tasks that write `android/social`
   are listed in § Delivery shape with one ownership rule (Decided by agent 9). One part of it
   stays the owner's: whether the test-rig plan's MH.8b puts its tracing call into today's
   module or waits for the rebuilt app is that plan's own open question (its Q6).
7. **PHASE-GATED (before the delivery-engine plan's M4.6), the owner's, through the
   spec-proposals plan's M0.3 walk.** The follow rules and the fork screen have no builder.
   M0.3 hands them to the delivery-engine plan's M1.5 and to "the social-app plan's fork
   surface"; no task here builds a fork surface, and M4.6 needs both on screen. After the M0.3
   walk, the delivery-engine plan gains the rule task and this plan gains the screen task. No
   task is invented now. Question 3 was the near half of the same gap and is closed.
   *Narrowed 2026-12-22 (alignment item AL-15).* Most of the screen is fixed by the spec,
   and only the default follow rules and their worked examples are the owner's. Fixed
   inputs for the screen task, each opened and read: the subject of an open contradiction
   shows as "neither member nor not-member but `CONTESTED`", "Visible by default, not a
   dial" (P2:1066); the parties are "presented symmetrically, both parties and no presumed
   wrongdoer" (P2:1289), "with no editorial resolution" (P2:1064); a prompt "**MUST** state
   the disagreement factually, not editorially", with "both" easy and "neither" harder to
   pick by accident (P2:1371); the person the dispute is about "**MUST NOT** be given a
   "both" option for their own membership" (P2:1369); standing preferences are
   "overridable in the moment" (P2:1357); there are two exits, "a `Resolution` by the
   Group, or the fork", and "which lineage a member follows after a fork is that member's
   local policy" (TU:114); and the fork statement is factual and non-editorial
   (profile:165). Today's banner, kept until that task, says the group "has diverged and
   cannot accept governance until it is reconciled" (`Rendering.kt:82-83`): one exit and
   no parties named, which is short of the above. Until the screen exists, `CONTESTED`
   being fully visible is a spec requirement a release does not meet, and each release
   cut before it says so in its notes (the release tasks are the sibling plans').
8. **PHASE-GATED (before the identity-and-pairing plan's M3.9), the owner's, through the
   persona-identity plan's question 4.** The second-device screen has no builder. M3.9 puts
   two phones into one persona and is a gate of the `croft-social-v0.2.0` release; that plan
   places M3.9 after A4; A4 draws no second-device screen, because how a second device joins
   is not decided. After that question is answered, this plan gains the screen task (an A4
   part) and M3.9 names it. No task is invented now.
9. **PHASE-GATED (before A2's mock is approved; at the latest before the first release,
   M2.6), the owner's.** Does any milestone gain a first-run screen? Flow 2 (onboarding) is
   one of the seven studied in A0, and decision 10's table gives it to no milestone. As
   planned, a fresh install of the first release opens on an empty chat list with
   create-group and a control that leads to the typed pairing code, which is today's first
   run in the new layout (the controls table). Options: leave it so until a later milestone;
   add a first-run screen to M2, before the first release; add it to M3 with camera pairing.
   Nothing is built for it until answered. A neighbouring question, not the same one: the
   persona-identity plan's question 3 (what a person sees and does at first run: a persona
   made silently, or the person told and asked to back it up), PHASE-GATED there and walked
   in that plan; whichever of the two is answered first is shown as a fact in the other's
   walk, and that plan's IF.7c carries its answer to A0's flow 2 here.
10. **ADVISORY.** The parent's open question 20 recommends that the integrity check a person
    runs from the app be "a social-app task added when M1.7 lands". No such task is here, and
    none is added until the delivery-engine plan's M1.7 lands and says what the command
    calls; recorded so the hand-off is not lost.
11. **PHASE-GATED (before the first published build, M2.6), the owner's.** Today the app
    writes the text being typed into the phone's debug log each time something is done
    (`SocialActivity.kt:160`, Verified Assumption 22). That was harmless in a build only we
    install; a published build would do the same on a stranger's phone. Options: take the
    text out of that line when A2 replaces the composer (the reviewer's recommendation);
    keep it in development builds only; keep it. No task changes that line until answered,
    and no line this plan adds carries what a person wrote (Decided by agent 26). Found at
    Pass 3; not yet walked.
12. **PHASE-GATED (A4's backup-and-restore part and its people part, at D5), the owner's.**
    Handed here by the identity-and-pairing plan's review ("A4 is asked whether an archive's
    age and a not-yet-reached person are shown"). After a restore, does the screen say how
    old the backup was and that pairings made since it are not in it, and does a person
    restored from a backup but not yet reached again look different from one who has been?
    Neither is drawn today: A4's tests say a restore shows what is read from the store and
    a row shows what PP.2b returns. Showing either needs a fact the engine does not carry
    yet (that plan's open question 13, what a restore gives back, may add a field to the
    record; the people plan's PP.2a must not read reachability from a record), so it is
    walked with those two and no part is added until then. Added at the cross-plan
    reconcile, 2026-12-22; not yet walked.

Decided by agent (the owner can override any of these):

1. Decided by agent: the seven notes are seven sections of one file, `docs/FLOW-STUDY.md`,
   because decision 8 says "one written study" and one file is easier to revise per milestone.
2. Decided by agent: A1's shell hosts the existing screen in Conversations until A2 replaces
   it, because each task must leave the app working and MR.0 needs today's app to stay usable.
   "Empty shell" in decision 10's table is read as "no new screens yet".
3. Decided by agent: where a sibling task and a task here touch the same screen, the sibling
   owns the engine call, the words' meaning and the journey test that proves them; this plan
   owns layout, wording on screen and the capture. The sibling lands first.
4. Decided by agent: the theme follows the device until A5a adds the stored choice, because
   `DESIGN.md` says the default comes from the device and the choice from the person, and there
   is no settings place before A5a.
5. Decided by agent: A1 hands over captures; the first full mock page (Current beside Proposed)
   is A2's, because A1 proposes no layout for the owner to choose between.
6. Decided by agent: the task ids A0–A5 stay, although "A1"…"A5" are used for unrelated things
   elsewhere (the delivery-engine plan's "A4/M2 return-backfill", discovery's older documents);
   always written with this plan's name beside them.
7. Decided by agent: ArcaneChat's study account uses whatever relay its own onboarding offers by
   default, with no detail of the owner's entered.
8. Decided by agent: tabs are text-labelled and every control keeps the platform's minimum
   interactive size, which is the Android reading of the 44px floor.
9. Decided by agent: one ownership rule for `android/social`, in the same words in every plan
   that writes it (§ Delivery shape), because two plans each said the other should say who owns
   the Kotlin. It replaces the looser wording of item 3 above where they differ.
10. Decided by agent: dependencies between this plan and the identity-and-pairing plan are by
    lettered part (engine and FFI parts, then A4, then the on-phone parts and M3.6), because as
    whole tasks each plan waited on the other.
11. Decided by agent: A5 is split into A5a (M4's surfaces, gating M4.7) and A5b (the helper
    surfaces, depending on M5.1d and M5.2c, gating M5.4), because one task needed both
    milestones while the first one's release needed the task.
12. Decided by agent: A3 depends on M2.7a to c; M2.6b (the phone run on the dry-run build,
    which carries take-back's phone rung) depends on A3, and M2.6c follows M2.6b; because the
    phone run of take-back starts at A3's screen. Corrected at the cross-plan reconcile,
    2026-12-22: this said M2.7d depends on A3, and the delivery-engine plan moved the phone
    rung out of M2.7d, which is now laptop work that waits on nothing here.
13. Decided by agent: the status words are the spec-proposals plan's M0.1 list, used exactly;
    sentences on screen that are not status words ("no path to this person right now", empty
    states, what "remove" does) are this plan's, and a sibling cites this plan for them.
14. Decided by agent: from A2 until A4, the pairing panel and the members panel are kept as
    the composables they are today, with today's words, on one plain screen reached by a
    text-labelled control from the chat list and from an open conversation; the record offer
    sits above the chat list and the refusal notice above whichever place is in front
    (controls table). Because each must be reachable with and without a selected group (a
    person joining has none), and moving the same composables is the smallest change that
    keeps them reachable. Where they sit is shown in A2's mock, and the owner may move them
    there.
15. Decided by agent: A1c is two parts, A1c-i (the shell, hosting today's screen) and A1c-ii
    (the screen hands its title and insets to the shell, with one run on the Samsung),
    because the honest write-set was four files and the inset change can only be proven on a
    phone with gesture navigation. The title-line removal moved from A1d to A1c-ii, where it
    has a test.
16. Decided by agent: a sibling part may land the plainest composable its journey test needs,
    marked provisional, and the social-app task that follows replaces it; because three
    sibling parts already say they do this and the ownership rule's "composables" would
    otherwise forbid what its "the sibling's wiring lands first" requires.
17. Decided by agent: the theme's colour values live in `CroftTheme.kt` in the module, with a
    register row and a TODO as a known copy of croft-pwa's tokens; because croft's `design/`
    is an empty placeholder with no way to carry a value to Kotlin.
18. Decided by agent: A1b lands both labels and tests the debug one; the release label is
    tested in A1b if D1 finds a release variant today, and otherwise read at the release-path
    plan's M0.5h install; because "whichever lands second checks" named no one.
19. Decided by agent: A5a depends on the delivery-engine plan's M2.1c-i for the no-path state,
    not on M4.4, and M4.4 does not depend on A5a either (corrected at Pass 3 to agree with
    that plan as it now reads); because M4.4 is a measurement read from the log that builds
    nothing, and A5a proves its sentence in its own tests and its own phone run. A5a's
    wording is provisional until M4.3b has measured, and A5a's last part sets it to the
    measured strings.
20. Decided by agent: A5b is two parts, A5b-i (the relay setting; after the helpers plan's
    M5.1d, before its M5.1e) and A5b-ii (the meer setting and `held by <helper>`; after its
    M5.2c), because as one task it waited on M5.2c, which waits through M5.2b on M5.1e, which
    wants the relay screen done first. This refines item 11.
21. Decided by agent: every task with a phone run also takes a screenshot on the phone, at
    the default and the largest font scale, laid beside the approved frame, and a mismatch
    reopens the mock; because captures come from the emulator and the phones differ in font,
    scale, density and navigation.
22. Decided by agent: the controls table is enforced by one test kept in `CroftShellTest.kt`
    from A1c-i on, edited row by row only in the part that lands a row's replacement;
    because a table in prose is checked by nobody, and a separate test file would have
    been A1c-i's fourth.
23. Decided by agent: the mutation step in a part with branching Kotlin is a short list of
    named mutants run by hand under the commit-first rule, not a mutation tool; because
    the repository has none for Kotlin and a new dependency for it is not this plan's to
    add. The owner may ask for a tool instead.
24. Decided by agent: phone screenshots are committed under `mocks/snaps/<slug>/phone/`
    and listed in that set's manifest; because "kept with the run's record" named no
    place, and they are compared with the frames in that directory.
25. Decided by agent: a mock's claims are matched to test titles by a command run in the
    task's Verification, not by a test in the gate; because `MOCKS.md` rule 7 is
    provisional outside fun, and the command still fails on a missing title.
26. Decided by agent: log lines this plan adds carry counts and state names only, never
    what a person wrote, a name or a pairing code; because the first published build
    comes from this module. The existing line that prints the draft is Open Question 11.
27. Decided by agent: A5b-i has one look on the Samsung at two font scales in addition to
    its tests and the emulator; because the helper rows are new controls at the bottom of
    a scrolling place, and the phone runs that would otherwise show them belong to another
    plan and come after this part is called done.

## Review Log

- **Authoring note, 2026-12-21** (was labelled "Pass 0"; not a pass of the phase-plan flow).
  Written beside the family split from three owner statements.
- **Authoring note, 2026-12-21, walked** (was labelled "Pass 1"; not a pass of the phase-plan
  flow). Six items put to the owner one per message; all answered the same day (parent plan
  decisions 45–51; verbatim in the worktree ledger). Twice the reviewer asked two decisions in
  one message (items 3 and 4), against the one-per-message rule; the second question of item 3
  was re-asked alone. One change of the reviewer's was accepted: the simple people list in M2.
  Stays DRAFT.

### Pass 1: Gap-analysis step — 2026-12-21

Run in the session that wrote this plan, after compaction; not a fresh context (owner's choice,
flow item 3).

Reverse search terms, over tracked files in croft, discovery and `CroftC/.claude` (files with a
hit): `Croft (dev)` 1 / 0 / 0 (this plan); `Croft Social (dev)` 2 / 0 / 0; `Theme.CroftSocial`
2 / 0 / 0; `ing.croft.social` 15 / 1 / 0; `tectonic` 1 / 12 / 0; `ArcaneChat` 1 / 7 / 0;
`app_name` 2 / 2 / 0 (the calling app's own resource, a separate application, harmless);
`FLOW-STUDY`, `CroftTheme`, `CroftShell`, `AppLabelTest`, `social-snaps` 0 / 0 / 0 each (free
names); `569` 3 files in croft (this plan, the identity-and-pairing plan, `SocialScreen.kt:321`).
Sibling plans searched for `plan-social-app`, "social-app plan" and `A[0-5]`: the parent's
family table row 6 and decisions 44–51; one unrelated "A4/M2" in the delivery-engine plan.
Base: croft `origin/main` `97c41eb`; worktree HEAD `739c50a` (PR 38). Neighbours: worktrees on
croft are `croft-deps` (dependency scan, landed) and `drystone-apply`; no worktree named
`social-app` or `release-path` exists; no claim file touches `android/social`.

**Found:**
- No test in the module reaches a composable, so no task had a way to prove a screen is wired
  (D1).
- The workspace mock rules need a capture script and a registered population that croft does
  not have (D2).
- A1 as written is eleven files; an "empty shell" landing before MR.0 would have removed the
  app the owner is to be shown.
- A2–A5 cannot name call chains, wiring tests or write-sets: the engine surfaces they draw do
  not exist (D3–D6).
- The label is written in two places, one of them a hardcoded line in the screen.
- No task carried a changelog entry, the croft `CLAUDE.md` sentence, or the S2 runbook note.
- `DESIGN.md` fixes two typefaces that decision 7 did not mention (Open Question 1).
- The fork banner is named as a problem and no task addresses it (Open Question 3).
- Three sibling tasks are screen work in this module with no stated split (Open Question 6).
- The plan had no close-out task and no delivery shape; its worktree was unnamed.

**Concurrency:**
- Map written: all sequential. `android/social/**` recorded as a contested surface shared with
  the engine plans.

**Changed:**
- Problem Statement: "one optimistic send state that turns 'confirmed' whether or not anyone
  received the message" replaced. The screen's word is "sending" and nothing on screen says
  "confirmed"; what was verified is that no state reports receipt.
- Added: Verified Assumptions, Documentation Impact, Delivery shape, Concurrency Map, Phase 0
  (D1–D6), per-task fields, A6 Close-out, tagged Open Questions, eight Decided-by-agent lines,
  Execution Log, Next pass. "## Tasks" became "## Phases" with the task text kept verbatim.
- A1 split into A1a–A1d.
- The two earlier Review Log entries relabelled as authoring notes.

**Confirmed:**
- Ten Kotlin files, five of them tests; the applicationId; the typed 569-character code; the
  fork banner blocking the composer; the palette, its recorded ratios and the `brand-tokens`
  test; the 44 floor; R5's wording; every sibling task id cited, each in exactly one plan;
  parent decisions 45–51 match decisions 4–10 here.

### Pass 1: Gap-analysis step, cross-plan re-check — 2026-12-21

Run in the session that wrote this plan (a fork of it), not a fresh context. Input: the
cross-plan agreement check by a fresh agent (worktree note
`grounding/review-2/K-cross-plan-agreement-check.md`), each finding that names this plan opened
on both sides before acting. Siblings are cited by task id, since their files were being edited
at the same time.

**Found:**
- Finding 1, confirmed. A4 depended on M3.3, M3.4, M3.5 and M3.7 whole, while the
  identity-and-pairing plan's M3.2c, M3.4b and M3.5c depend on A4. A4 also waits on the parked
  social-graph plan, which that plan's release (M3.6) never named.
- Finding 2, confirmed. A5 depended on M4.3, M4.4 and "the helpers plan's tasks"; M4.7 ships
  "with the posture setting" whose screen was A5; the helpers plan waits on M4.7.
- Finding 8, confirmed. A3 depended on all of M2.7; M2.7c starts at A3's screen and M2.7d runs
  on phones.
- Finding 9, confirmed. This plan said "the sibling lands first" while the delivery-engine plan
  said one of the two must own the Kotlin; MH.8b, M3.1d and M4.3a also write the module and were
  not listed here.
- Finding 11, confirmed for this plan in one place: A2 wrote a bare `delivered` where M0.1's
  word is `delivered to <persona>`. "No path to this person right now" is a screen sentence,
  not a status word, and is this plan's.
- Finding 12, confirmed. No task here builds a fork surface, and Open Question 3 said so only
  for A2.
- Finding 28, confirmed. The close-out did not update the parent's State cell.
- Finding 26 (discovery-task ids repeat across plans), checked: this plan cites only its own D1
  to D6, and cites no sibling's. Nothing to change.
- Finding 18's "the social-app plan exists" and finding 6's list are the parent's and the
  owner's; this plan's header already says it waits on the parent ACCEPTED.

**Concurrency:**
- Map still sequential; reworded to name A5a and A5b. The contested-surface line now lists every
  sibling part that writes `android/social` and carries the ownership rule.

**Changed:**
- A3, A4: Depends on rewritten by lettered part, with the reverse dependencies stated (rulings
  R1, R5).
- A5 split into A5a and A5b, each with full fields (R2). D6 runs once for each.
- § Delivery shape: the ownership rule and the list of sibling parts (R6). Open Question 6
  closed into it; MH.8b's placement left as the test-rig plan's owner question.
- A2: status words written exactly as M0.1's, marked pending its walk (R8).
- Open Question 7 added for the fork surface, PHASE-GATED before M4.6 (R9); Open Question 2
  restated with the fact that the social-graph plan is parked, and left for the owner.
- A6 updates the parent's State cell.
- Decided by agent 9 to 13 added.

**Confirmed:**
- Fixed here: findings 1, 2, 8, 9, 11, 12, 28. Left for the owner: the social-graph half of
  finding 1 (ledger P1-2), the ACCEPTED gate (finding 6, P1-1; this plan's header is on the
  "waits" side), MH.8b's placement. Refuted: none. Every sibling part id cited above exists in
  its plan today (M2.7a to d, M4.3a, M4.3b, M3.1d, M3.2b, M3.2c, M3.3a to c, M3.4a, M3.4b,
  M3.5b to d, M3.7c, M5.1d, M5.2c, MH.8b).

### Pass 1: Gap-analysis step, walk answers applied — 2026-12-21

Run by a fresh agent applying the owner's recorded answers (worktree ledger, sections "The
Pass 1 walk: answers", "The Pass 1 walk: the last four items", "Pass 2, carried items for other
plans" and the two DRAFTED notes). Only this file was edited; siblings were being edited at the
same time and are cited by task id and plan name. Base: croft `origin/main` `a5a154f`, worktree
HEAD `9053ca0` (croft PR 39, open); discovery `origin/main` `1c3be6b` (PR 89, open).

**Found:**
- P1-1, answered "12". The header already waited on the parent ACCEPTED; it did not say that
  the looking allowed early is the real-constraints plan's and none of this plan's, and A0 (a
  study, which reads like looking) could have been taken as allowed.
- P1-2, answered "I think 5 and that includes 4 potentially?". Decision 9, decision 10's table,
  A3, A4 and Open Question 2 named the parked connections plan as the home of the people
  view's facts. The people plan now exists with PP.1b and PP.2b; neither A3 nor A4 named them.
- P1-3. The persona-identity plan exists. Its ledger note lists no change for this plan. One
  place touches it: A4 re-studies flow 3 (adding a second device), whose design question is
  that plan's question 4. No question in this plan is the same as its question 4 or 12.
- P1-5 (M1 ends at B+6 plus the departure-against-ban half of B+7). Searched this plan for
  `B+7`, "dormancy", "re-entry", "departure": no hit. A2 draws no surface for the moved work.
  Nothing to change.
- P1-6, answered with the last four items ("Accept all as recommended"). A5a carried the
  cellular cycle as a risk with the sentence possibly moving to A5b; A5a's validation named an
  LTE run without saying which leg; A5b had no check of the "no path" sentence with a relay on.
- P1-8 and P1-9. This plan has no invariant task and reads no phone data. Nothing to change.
- Carried items. One device tag sat in a code span (A0). "MR's numbers" and "MR's results"
  named no file. A1b's "both phones show Croft (dev)" depends on the release-path plan's Q6 and
  did not say so. This plan has no release task, so the dry-run tag form has no place to go
  but a line saying whose it is. The primary-device item and the M5.3 item are other plans'.
- Stale base: Verified Assumptions and Next pass named `97c41eb`, `739c50a` and PR 38.

**Concurrency:**
- Map still sequential. Reworded to name the people plan's parts and the start gate on A0.

**Changed:**
- Header: Status, the family of twelve, Waits on with the P1-1 answer and the people parts.
- Decision 9 rewritten in place with the reviewer's error and the P1-2 answer recorded;
  decision 10's M2, M3 and M5 rows; Verified Assumption 14 gains PP.1b and PP.2b; the base
  paragraph of Verified Assumptions refreshed, with the probe that shows no cited code moved.
- § Delivery shape: PP.1b and PP.2b write nothing in the module; the release line names the
  dry-run tag form as the sibling release tasks'.
- Phases intro and D3–D6: the start gate; which sibling parts D4, D5 and D6 read.
- A0: the device tag written bare.
- A1b: the Q6 risk.
- A3: gate, call-chain start, wiring-test shape and Depends on name PP.1b; the naming risk
  points at the people plan's open question 3.
- A4: gate and Depends on name PP.2b in place of the social-graph plan walked and accepted,
  for the people-view part only; Risks name the people plan and the persona-identity plan's
  question 4.
- A5a: M4.4 is the leg with no helper; the P1-6 answer replaces the open risk; validation
  says which LTE run is its own. A5b: Goal, Changes, wiring-test shape, Depends on, Done when
  and Validation gain the "no path" check against the relay leg.
- "MR's results" now names the Measured tables in `docs/PLATFORM-POSTURE.md`.
- Open Question 2 marked ANSWERED with the quote; the list's opening line says what is open.
- Next pass: base, locked decisions, open items, one risk target.

**Confirmed:**
- Gap-analysis step re-run on the changed parts. Dependencies stay acyclic: M2.1 and M2.7a →
  PP.1 → A3 → M2.7d → M2.6; M3.4a → PP.2 → A4's people part → M3.6; M4.3a and M4.4 → A5a →
  M4.7 → the helpers plan's M5.1d → A5b → M5.1e → M5.1f, and A5b → M5.4. A first draft of this
  entry made A5b's phone check wait on M5.1f; the helpers plan wants A5b done before M5.1e,
  which M5.1f follows, so that would have been a circle and was not written. PP.1 does not depend on M2.7c
  or on A3, and PP.2b does not depend on A4 (read in the people plan today). Nothing here
  depends on work an answer moved out of a milestone: A5a no longer reads the relay leg, and
  A5b, whose tests read the relay setting, sits in the milestone the leg moved to.
- Write-sets: no named write-set changed. A3, A4, A5a and A5b are still traced by D4 to D6 and
  held to three files a part there. A5b's added check may add a part; D6's second run says.
- `git diff --stat 739c50a HEAD -- android ffi core Makefile docs README.md .github` is empty,
  so Verified Assumptions 1 to 13 and 15 stand as checked.
- The relay leg's id, M5.1f, was read in the helpers plan as it stood while this entry was
  written (uncommitted there); M5.1f depends on M5.1e and names no task of this plan. It
  records whether a path was found; it does not say it reads the "no path" sentence on
  screen. Reported to the main session for that plan.
- Not yet true, stated so: `docs/PLATFORM-POSTURE.md` has no table headed Measured today; the real-constraints plan
  writes it, and A5a reads it after that.
- A sibling point for the main session, not fixed here: the people plan's Review Log says A4's
  people part depends on PP.2b "in place of" the social-graph plan, which is now what A4 says;
  the release M3.6 therefore waits on PP.2b through A4, which the identity-and-pairing plan's
  M3.6 should name.

### Pass 2: Independent review — 2026-12-21

Reviewers: general-purpose, model fable passed explicitly, one per lens. Raw totals:
A [1/8/5], B [1/9/7], C [0/8/14]. Their reports are the worktree notes
`grounding/pass2/social-app-A.md`, `-B.md` and `-C.md`. The vetting was done by a fresh agent
under the main session's brief (it wrote none of the plan), which re-checked each claim
against the files before it entered the plan; the main session spot-checks the result before
committing. Two findings came from other plans' reviews (the helpers plan's lens B, the
release-path plan's vetting) and are marked. Base at the vetting: croft `origin/main`
`a5a154f`, worktree HEAD `5f4a25a`; discovery `origin/main` `1c3be6b`; croft PR 39 and
discovery PR 89 open; the family is twelve plans. Only this file was edited; sibling plans
were being edited at the same time and were read as they stood.

**Found (merged):**
- BLOCKER (A1). A2 replaces the one screen and nothing said where create-group, typed
  pairing, invite, the record offer, the members panel, the notice and the fork banner live
  between A2 and A4, and no task builds onboarding. Re-checked: `SocialScreen.kt:61-117` read
  in full (nine things on one screen), `SocialActivity.kt:37-48` (nine callbacks); decision
  10's table has no onboarding row; the delivery-engine plan's M2.6b needs a person to pair.
  Holds.
- BLOCKER (B1). A5a waited on M4.4 for the no-path signal; M4.4 is a measurement with "Call
  chain: none new" and "Wiring test: none", depends on M4.2 only, and its Success needs this
  plan's sentence on screen. The state is built in the delivery-engine plan's M2.1c ("the
  view carries the no-path state when true"). Re-checked by reading both tasks there. Holds.
- BLOCKER (from the helpers plan's lens B). A5b waited on M5.2c; M5.2c depends on M5.2b,
  M5.2b on M5.1e, and M5.1d says A5b is done before M5.1e's phone run. Re-checked in the
  helpers plan as it stood (`Depends on: M5.2a, M5.1e` under M5.2b). Holds; this plan's own
  "M5.1d, A5b, M5.1e, M5.1f" order had hidden it.
- REVISE (A2). The screen redraws only after an action or an inbound artifact
  (`SocialActivity.kt:127-131` and `act`; `SocialSurface.kt:281` reads the peer count only
  when the state is built), so "when and only when" for a state that changes with no
  artifact cannot hold, and a test that calls `state()` itself stays green. Holds.
- REVISE (A3). A2's Done-when claimed "nothing tapped" in M1; the link starts on group
  selection (`SocialActivity.kt:80-83`) and reconnecting without a tap is M2.1's. Holds.
- REVISE (A4, C2). The hosted screen applies `systemBarsPadding()` and draws its own title
  (`SocialScreen.kt:61-62`); the comment at `:55-60` says the emulator does not show the
  navigation-bar defect. A1c's write-set omitted the file and its validation was emulator
  only. Holds.
- REVISE (A5, B4). People's empty state from A1c to A3 would say nobody on a phone that has
  paired peers: the store survives an update (`SocialActivity.kt:66,190`) and no people read
  exists until PP.1b; the people plan's PP.1b raises an error on a failed read. Holds.
- REVISE (A6). The rollback line was one sentence. Re-checked its five cases: A5a stores two
  preferences (this plan's own text); the delivery-engine plan's Delivery shape says that
  after a release rollback is a new release; the tasks stack on the same files; M2.7d and
  M2.6 depend on A3; the meta-repo rows are outside a croft revert. Holds.
- REVISE (A7). No step compared an emulator capture with a phone. Holds (Delivery shape
  said captures come from the emulator and nothing more).
- REVISE (A8, B8). The mock wording did not meet `CroftC/.claude/MOCKS.md`, read at the
  vetting: rule 8 makes Proposed a capture of the branch, so "approved before the screens
  are built" cannot be met; rule 3 wants `mocks/snaps/<mock-slug>/` with its own manifest;
  rules 1 and 2 want `mock-version` and `mock-baseline`; P2 wants a population that stresses
  the row; D2's "fixed script" named no way to seed a two-party state in an app-private
  store. Holds. The longest status word was read in the spec-proposals plan (`:332`).
- REVISE (A9; and the release-path plan's vetting). A1b did not say the uninstall wipes the
  phone's identity; that plan's Q6 says it. Holds.
- REVISE (B2, C4). A1b's order against the release path: that plan says A1b follows M0.5b
  (twice) and its M0.5h expects the old label on the release build; this plan said the
  debug label does not wait. All three read. The disagreement is real. C4's claim that an
  application module has a release build type by default was not run by the reviewer and
  was not run here (no builds); it is not a fact in this plan.
- REVISE (B3). M4.3b's direction was stated two ways: here it depended on A5a, there it
  depends on M4.3a and MH.8 only, and A5a's words must match a document M4.3b writes. Holds.
- REVISE (B5). The identity-and-pairing plan places M3.9 (two phones as one persona, a gate
  of M3.6) after A4; A4 draws no second-device screen. Both read. Holds.
- REVISE (B6). The contested-surface list missed the helpers plan's M5.1d and M5.2c, the
  release-path plan's M0.5b, M0.5c and M0.5h, and the release tasks' version bumps; and
  three sibling parts say they land a plain composable. Each read in its plan. Holds.
- REVISE (B7). `README.md:124` names `design/` for tokens (it holds `.gitkeep` only);
  `SHARED-CODE.md` rule 4 wants a register row and a TODO for a copy; `brand-tokens.test.ts:40-48`
  pairs name three `-ink` tokens outside the design table's ten. All read. Holds.
- REVISE (B9). (a) The parent says A2 to A5 run on phones without a device tag and Pass 2
  adds them; (b) the parent's open question 20 hands an app command to this plan and it was
  not mentioned; (c) A0 said "a test device" where the ledger says "Samsung or emulator" and
  TESTBED has the Pixel as personal, borrowed a run at a time. All read. Holds.
- REVISE (B10). The test-rig plan's MH.8b depends on "the social-app plan's rebuild" with no
  part named; the helpers plan's M5.1e does not name A5b and its M5.1f says A5b "relies on"
  its run. Read. Holds.
- REVISE (C1). D1's probe rendered a composable; A1a and A1c claimed a test "through the
  activity's content function", and there is none: `SocialActivity.kt:34-50` is an inline
  `setContent` whose first line is `viewModel()`. Read. Holds.
- REVISE (C3). A1d's write-set was five kinds of file and its title-line removal had no RED
  test. Holds for A1d.
- REVISE (C4, second half). `which aapt aapt2` prints not found for both; `aapt2` is under
  `~/Library/Android/sdk/build-tools/35.0.0/` (listed). Holds.
- REVISE (C5). The runbook's install is four commands, `make ffi-android` first
  (`ops/RUNBOOK-s2-two-device-sealed-chat.md:99-102`, read). Holds.
- REVISE (C6). D1's dependency list: the build locks every configuration
  (`android/build.gradle.kts:21`, read). Which artifacts a Compose rule under Robolectric
  needs, and on which classpaths, is the reviewer's expectation and was not run.
- REVISE (C7). Worktree HEAD is `5f4a25a`; the uniffi `ChatSession` is `ffi/src/lib.rs:455-485`
  (lines read); `Makefile:76` runs `env/android-local-properties.sh`. Holds.
- REVISE (C8). `CLAUDE.md` has no "single screen" wording (searched); "dev-only" stands in
  `CLAUDE.md:74`, `README.md:86-87`, `build.gradle.kts:1`, `SocialActivity.kt:24`; the
  comment at `themes.xml:2-4` goes stale with A1a. Read. Holds, with one change: the
  release-path plan already hands the "dev-only" wording to the delivery-engine plan's M2.6a.

**Dropped:**
- C3 as to A1b (four files behind "one unit"). Not split: the two `strings.xml` files give
  one resource name its two values and neither is correct alone, which is the skill's atomic
  unit; the reason is now written in the write-set.
- B2's fix "pick one order in both plans" in the form the release-path plan words it (all of
  A1b follows M0.5b). Not adopted: the main session's recorded reconciliation is that only
  the release label waits, decision 10 puts the named shell before any milestone, and
  nothing in the debug label needs a release build. The order is made definite another way
  (Decided by agent 18) and the two sibling sentences are reported.
- A1's fix "name the task that owns first run". No task was named: whether a first-run
  screen is built at all is a product choice, so it is Open Question 9. The controls table
  keeps today's first run reachable meanwhile.
- B1's alternative "A3 gains the sentence". Not taken: decision 10's table, the owner's,
  puts "no path" in M4; the other alternative (the delivery-engine plan drops "A3" from
  M2.1c) is reported to that plan.
- C4's first half and C6's artifact list, as facts: neither was run by anyone. Both entered
  D1 as things its probe records.

**Changed:**
- New section "Today's controls and where each one lives, task by task": the rule, a
  nine-row table, and what it leaves to the owner. A1 (all parts), A2, A3 and A4 cite it;
  D3 to D6 confirm it row by row.
- A2: Goal, a second wiring test (a fresh install creates, pairs by typed code, invites,
  accepts and sends), the mock made as `MOCKS.md` says (sketch, then captured Current and
  Proposed, its own directory, version, baseline and proposal, claims file, stress
  population), Done-when without "nothing tapped", phone screenshots at two font scales,
  the device tag.
- A5a: depends on M2.1c and M4.3a, not M4.4; M4.4 depends on A5a; the order with M4.3b
  stated, with a last wording-check part; validation re-pointed (the LTE run is M4.4's).
- A5b split into A5b-i (relay; after M5.1d, before M5.1e) and A5b-ii (meer and
  `held by <helper>`; after M5.2c), each with full fields. D6 runs three times.
- A1c split into A1c-i and A1c-ii; the title-line removal moved from A1d to A1c-ii with a
  test and one run on the Samsung; the People place says "not built yet"; A1d's write-set is
  the capture unit, `CHANGELOG.md` and `TODO.md`, with captures in `mocks/snaps/shell/`.
- A1a: thirteen values a theme; where they live (Decided by agent 17); the wiring test per
  D1's three outcomes. A1b: where the release label is checked; the wipe; the full `aapt2`
  path; the release-path plan's Q6 cited with its tag.
- D1: a second probe (launch the activity), the lock-state and release-variant records,
  three outcomes. D2: `make ffi-android`, the seeding mechanism, the stress population, the
  per-mock directory. D3 to D6: the controls check and the redraw trigger.
- A0: the Samsung or the emulator, never the Pixel; flow 2's missing builder named.
- A3: the failed-read case; no "no path" sentence here; the device tag. A4: M3.9 named; the
  rule for removing rows 4, 6 and 7; the device tag.
- Verified Assumptions: base refreshed; 4, 9, 10, 11, 12 and 14 corrected or widened; 16 to
  19 added. Documentation Impact: `CLAUDE.md` wording corrected, the "dev-only" lines given
  to M2.6a, `themes.xml`, `TODO.md` and the `SHARED-CODE.md` row. Delivery shape: pull
  requests, phone screenshots, the contested-surface list and the provisional-composable
  reading, MH.8b's part, rollback in five cases. Concurrency Map names the new parts.
- Open Questions 8 (second-device screen), 9 (first-run screen) and 10 (the integrity
  command) added. Decided by agent 14 to 21 added.
- Status and Next pass.

**Confirmed:**
- The reviewers' 26 CONFIRMED items were not all re-run; these were re-checked here and
  hold: the drift probe prints nothing and `origin/main` has no new commit touching
  `android/social`, `ffi` or `plans`; the ownership rule reads the same in the release-path
  and test-rig plans; PP.1b ends at the binding and raises on a failed read; M4.7 depends on
  A5a only and M5.4 on A5b; M5.1f follows M5.1e and records what the screen says; the
  release-path plan's Q6 is PHASE-GATED before M0.5b.
- Gap-analysis step re-run on the changed parts. Dependencies are acyclic as written here:
  M1.16 → A2; M2.1, M2.7a to c, PP.1b → A3 → M2.7d → M2.6; M2.1c, M4.3a → A5a's screens →
  M4.3b → A5a's wording check → M4.4 and M4.7; M5.1d → A5b-i → M5.1e → M5.1f; M5.1e → M5.2b
  → M5.2c → A5b-ii → M5.2d and M5.4. Four of those arrows are not yet written on the
  sibling side (listed in Next pass). Write-sets: A1a three (four with the harness, which
  then lands first), A1b three, A1c-i three, A1c-ii three, A1d three; A2 to A5b-ii are
  traced by D3 to D6 and held to three a part.
- Not verified, stated so: nothing was built or run on a device; D1 and D2 are unrun; the
  line numbers inside `ffi/src/session.rs` were taken from Pass 1 and lens C, not re-read.

### Pass 3: Quality Gates — 2026-12-21

Run by a fresh agent (general-purpose, model fable) that did not write the plan; edits re-checked and committed by the main session.

Deliverable: the Android messaging app rebuilt in place, one milestone's screens at a time, and done is observed as `make gate` green with tests that reach each screen through the activity, a controls test that still reaches everything today's screen offers, and phone screenshots laid beside an owner-approved captured frame. Spot-check: croft `origin/main` `a5a154f`, worktree HEAD `4dd0435`; `git diff --stat 739c50a HEAD -- android ffi core Makefile docs README.md .github` prints nothing and `git log --oneline a5a154f..origin/main -- android/social ffi plans` prints nothing. Read in full: `SocialActivity.kt`, `android/social/build.gradle.kts`, the manifest, `SocialScreen.kt:36-120`, `SocialSurface.kt:255-290`, `Makefile:36-80`, the test titles of the three journey test files, `CroftC/.claude/MOCKS.md`, the non-web paragraph of croft-pwa `ACCESSIBILITY.md`, `MOBILE-FIRST.md` on widths and tap targets, `brand-tokens.test.ts:36-50`. Sibling plans were read as they stood (the delivery-engine plan had uncommitted edits) for every arrow this plan states. Only this file was edited. Nothing was built or run on a device.

**TDD ordering:**
- No part named an order of work. § Delivery shape now fixes it for every part: tests written and seen to fail for a stated reason, then code, then the gate, then the report read.
- Each of A1a, A1b, A1c-i, A1c-ii and A1d gained a "Tests first" block naming the behaviours and their edges. A1a: sixteen pair assertions, worked contrast values at the 4.5 boundary, the colour set against a second hand copy, the two schemes, and a pixel read through the activity. A1c-i: the three edges of the composer's rule, the People sentence at peer counts 0 and 1.
- A2, A3, A4, A5a, A5b-i and A5b-ii cannot name final titles before their discovery runs. Each gained the behaviours no title may omit, and D3 to D6 must now return the titles against that list.
- The controls table was stated and enforced by one test in A2 only. It is now one test written in A1c-i, kept in `CroftShellTest.kt`, run in every part to A4, holding the row ids as a set, edited only in the part that lands a row's replacement (Decided by agent 22).
- Every part whose Kotlin branches ends with a hand-run mutation step, its mutants named (Decided by agent 23).

**Tests that can fail:**
- The second pass's worry held on reading: a test that finds a text node through the activity still passes when the activity never applies the theme. D1 gained a third probe (read a drawn pixel through the activity), A1a's wiring test compares the background with our `bg` after asserting it differs from Material's default, and where D1 leaves the proof to the emulator the capture script makes the same check and is first run against a build that must fail it.
- A capture a person looks at is not a proof. A1d's script now asserts what it captured (place labels present, the app name once, the background pixel) and refuses with words on five named failures.
- The claim rule had a test in A5a and A5b-i only. Every part that shows a state now has a test built to fail when the screen is optimistic: a send with no neighbour, an acknowledgement withheld, a refused "remove", a failed read, a switch on while the relay refuses, a state not yet known. Where a sibling's surface cannot be put in that state from a test, the discovery run reports it and the task does not start on a fake that accepts everything.
- A1b's debug test would pass with the label typed as a literal. The release build's label is the catch, by `aapt2` where a release variant exists and at M0.5h where it does not.
- The harness test D1 promotes describes working code and cannot begin RED. It is seen to fail once with a changed title before it lands.
- A green exit code is not read alone: the module's own build file records a skipped test task reported as a pass (Verified Assumption 21), so each part reads the test report and the running total.
- Dry-run now: A0's three `grep -c` commands, on the missing file (exit 2, "No such file"), on `README.md` (0) and on a scratch file with two headings and a fenced block (2 and 2); `ls` of the pinned toolchain and of `aapt2` (both present); `which aapt aapt2` (neither on `PATH`, as the plan says). Not run: anything that builds.

**Observability:**
- The plan named no logging. § Delivery shape now states the module's existing pattern (Verified Assumption 22) and what each part adds: a `place:` line, a `theme:` line, and state names and counts on the `state:` line for whatever the new screen shows, with refusals and failed reads at warn. Each task names its fields.
- No line this plan adds carries what a person wrote, a name or a pairing code (Decided by agent 26). Today's line prints the draft text; that is Open Question 11, the owner's.
- `make logcat` does not show this module's tag; the command that does is written down.

**Debugging readiness:**
- A Checkpoints rule: one commit a part, the totals, the diff read against the write-set, a launch on the emulator with the `place:` line read, an Execution Log entry, and `git bisect` over the part commits.
- A1c-ii checks an update over existing data by the group and timeline counts in the log before and after, not by looking.
- Phone screenshots have a place, `mocks/snaps/<slug>/phone/`, in the set's manifest (Decided by agent 24).

**Validation calibration:**
- Five phone checks for what the emulator cannot show (the navigation bar by numbers, the keyboard, the status bar, a dark cold start, the largest font scale) are stated once and applied by name in A1c-ii, A2, A3, A4, A5a and A5b-i. A4 adds four that need a real camera and the system's own dialogs.
- A5b-i was tests and the emulator only, with new controls at the bottom of a scrolling place; it gained one look on the Samsung (Decided by agent 27).
- A0's one outward act, a throwaway account on a public relay, is stated as supervised, with nothing of the owner's entered, and undone or recorded at A6.
- A5b-ii's "may be the helpers plan's run if the two sessions agree" became a rule: its own run unless the agreement is written in both worktrees.
- A6 gained checks that can fail.

**Concurrency honesty:**
- Map confirmed; sequential plan. No write-set grew: the controls test lives in a file A1c-i already writes, and the README line for `mocks/` went to A2's mock part because A1d is at three entries.

**Discovery (if Phase 0 exists):**
- D1 `promote` into A1a, now with how the promoted test is seen to fail. D2 `promote` into A1d, now with the script's own checks and its failure cases. D3 to D6 `throwaway`, each run now also returning the optimism test, the accessibility test, the phone checks that apply and the mutants.
- Resolved now by reading, moved to Verified Assumptions 20 to 24: what the build file has and lacks, the lock command, the skipped-test trap, the logging pattern, which states the existing tests can build without a screen (a fork is not one of them), and the workspace rules a screen is held to.
- Not resolvable by reading, left to run: whether the activity launches under Robolectric with the native library, whether a pixel can be read, whether a release variant builds today, and how a two-party state is seeded on one emulator.

**Coherence:**
- One statement was wrong against a sibling as it now reads. This plan said the delivery-engine plan's M4.4 depends on A5a; that plan now says neither waits on the other and the no-path state is read from its log. A5a's Call chain, Depends on and Validation, and Decided by agent 19, were replaced in place, and A5a's sentence is proven by its own run (the Samsung's Wi-Fi off and on). Two notes marked "reported to that plan" were found already answered there (M4.3b names A5a; M2.1c says A3 does not draw the sentence) and now say so.
- Accessibility and fit were cited as rules and tested nowhere. One test a screen now checks names, 48dp targets, 12sp, live regions, three widths and two font scales over the stress population.
- The mock rules were followed in wording; A2 now has commands that check the page's three metas, its shas, its title, and each claim's test title (Decided by agent 25), and writes changed decisions back into the page.
- Scope: nothing added serves anything but the deliverable. The plan still solves its stated problem.
- Still open across plans, an engineering finding and not the owner's: no part of any plan is named as telling the screen to redraw when a state changes with no artifact arriving. D3 and D6 report it before A2 and A5a are built.

**Documentation impact:**
- Added: the `mocks/` directory and where its README line and `MOCKS.md` row are written; the build file and lockfile in the harness commit. Every listed file has a task. No end-of-plan documentation task exists.

**Owner questions.** None BLOCKING. PHASE-GATED: 1, typefaces (A1a); 3, the fork and the composer (A2, through M0.3's walk); 9, a first-run screen (A2's mock, at the latest M2.6); 11, the draft text in the log (M2.6), new in this pass and not yet walked; 7, the fork screen's builder (the delivery-engine plan's M4.6); 8, the second-device screen's builder (the identity-and-pairing plan's M3.9). ADVISORY: 4, 5 and 10. In another plan, bearing on A1b: the release-path plan's Q6.

**Confirmed ready:** yes, to begin at D1, D2 and A0 once the parent plan is ACCEPTED, which is the start gate the owner set and not an open question of this plan. Each later task starts only when its named sibling parts have landed and its discovery run has returned what this pass now requires of it.

### Pass 3: Quality Gates, cross-plan reconcile — 2026-12-22

Run by a fresh agent that wrote none of the plan. Input: every item the worktree ledger and the sibling plans' Pass 3 entries record for this plan, each opened in the sibling as it read on 2026-12-22 and in this file before anything changed. Five sibling plans were being reconciled at the same hour; each was read again after its own reconcile entry was written. Only this file was edited; siblings are cited by task id and plan name. Nothing was built or run.

**Found:**
- The identity-and-pairing plan's vetting: its wiring parts gained M3.4c (the app writes the pairing record when a card is read; "Not A4: this part lands first"), and this plan's list did not have it.
- The delivery-engine plan's vetting: the no-path state is built by M2.1c-i, a step of M2.1c; this plan cited M2.1c whole.
- The delivery-engine plan, by the id check: its M2.7d is now the take-back scenario on the laptop and waits on nothing here; the phone rung moved into M2.6b, which depends on A3 on main, and M2.6c is the real tag. This plan still said M2.7d runs on both phones and depends on A3 (A3's Depends on, rollback case 4, Decided by agent 12).
- The helpers plan: M5.1e names A5b-i, M5.1f says its run depends on the screen, and its own reconcile lists this plan's A5b-i as still saying otherwise. The question A5b-ii's Risks pointed at is now that plan's open question 9, and its open question 10 may narrow M5.4 to A5b-i.
- The release-path and test-rig plans, after their reconciles: each now says what this plan had reported to it (only A1b's release-label check waits on M0.5b; M0.5h states the expected label; MH.8b names A1c-i). A1b's Risks and the contested-surface paragraph still described them as disagreeing.
- The people plan's vetting ("A4: draw a row without how and when"): A4 already said a person with no record shows no "how and when"; it did not say the row is still listed and removable, or name that plan's open question 9.
- The persona-identity plan's vetting and Pass 3: no pointer here for its question 3 (first run) or its question 15 (attestation on a person's row).
- The identity-and-pairing plan's Pass 2 hand-over: whether an archive's age and a not-yet-reached person are shown. That is a choice of what a screen says and rests on facts not yet in the engine.
- The owner's decision of 2026-12-22 on branch protection ("sure, I'm fine w/ turning on branch protection, but it's just us for now so it's not a huge deal"): this plan had no question asking for it and no wording that a red check stops nothing; its gate line named the CI jobs without saying which of them block a merge.

**Changed:**
- § Delivery shape: M3.4c in the contested-surface list, and MH.8b's line as the test-rig plan now reads; the gate line says `gate`, `core-purity` and `ports-and-ffi` are required checks and the macOS job and the security scans are advisory; rollback case 4 names M2.6b.
- A1b: Risks say what the release-path plan now says, in place of the two reported disagreements.
- A3: the reverse dependency rewritten to the delivery-engine plan's present M2.7d, M2.6b and M2.6c; its Risks cite M2.1c-i. Decided by agent 12 corrected in place with the reason.
- A4: Depends on names M3.4c among the wiring parts that land first; the pairing-record test says the row is still listed and removable and names the people plan's open question 9; Risks point at the persona-identity plan's question 15.
- A5a: Call chain, Wiring test, Logging and Depends on cite M2.1c-i; Decided by agent 19 the same.
- A5b-i: the two "reported to that plan" notes replaced by what that plan now says. A5b-ii: Risks name the helpers plan's open question 9; Depends on names its open question 10.
- Open Question 9 gains the pointer to the persona-identity plan's question 3. Open Question 12 added (the archive's age and a person not yet reached again), PHASE-GATED at D5, the owner's, not walked.
- Verified Assumption 14, Status and Next pass (open items; what siblings owe, which is now nothing; the redraw trigger as D6's to name).

**Confirmed:**
- Already agreeing, no edit: A1b's "both phones show Croft (dev)" cites the release-path plan's Q6; no device tag is in a code span (`grep -c` for a backtick before a device tag prints 0); A5b's two parts have ids and definitions; A3 and A4 name PP.1b and PP.2b; M4.4 and A5a do not wait on each other and M4.3b names A5a; the dry-run tag form is cited for M2.6b, the dry-run run, and not as the release; M3.9 names this plan's Open Question 8; D3 to D6 already say the redraw trigger is named before the screen is built and that a missing one is a finding for the sibling plan, which is what the delivery-engine plan's M2.1c-i now says from its side.
- Not applied, with the reason: the persona-identity plan's own IF.7c carries the answers to its questions 3 and 15 here after its walk, so only pointers were written and no flow or row changed; Open Question 12 was recorded and not designed.
- One disagreement left inside a sibling, not this plan's to edit: the delivery-engine plan's agent decisions still carry the line "M2.7d and M2.6 depend on A3", against its own M2.7d task and its later decision that moved the phone rung to M2.6b. This plan follows the task.
- Sibling ids: every id cited outside the Review Log was found by `grep` as a task or part in its plan under that id (delivery-engine M1.3, M1.5, M1.7, M1.15, M1.16, M2.1, M2.1c-i, M2.6, M2.6a to c, M2.7, M2.7a to d, M4.2, M4.3, M4.3a, M4.3b, M4.4, M4.6, M4.7; identity-and-pairing M3.1d, M3.2b, M3.2c, M3.3, M3.3a to c, M3.4, M3.4a to c, M3.5, M3.5b to d, M3.6, M3.7, M3.7c, M3.9; helpers M5.1d to f, M5.2a to d, M5.3, M5.4; people PP.1a, PP.1b, PP.2a, PP.2b; release-path M0.5b, M0.5c, M0.5h, Q6; test-rig MH.8, MH.8b; spec-proposals M0.1, M0.3; real-constraints MR.0). Earlier Review Log entries keep the ids they were written with.
- Quality gates re-checked on the changed lines. Dependencies still acyclic: M2.7a to c and PP.1b → A3 → M2.6b → M2.6c, with M2.7d beside it on M2.7c alone; M3.4a → M3.4c and PP.2b → A4's parts → M3.3c, M3.5d, M3.9, M3.6; M2.1c-i and M4.3a → A5a's screens → M4.3b → A5a's wording check → M4.7; M5.1d → A5b-i → M5.1e → M5.1f, and M5.2c → A5b-ii → M5.2d and M5.4. Write-sets: none changed, each named part is still within three files, and A2 to A5b-ii are still traced by D3 to D6. Nothing here depends on moved work: the one dependency that pointed at work a sibling moved (the phone rung of take-back) now points where it went.

### Spec alignment pass — 2026-12-22

Run by a fresh agent under the brief `grounding/align-apply/BRIEF.md` and its addendum `ADDENDUM.md`, from the de-duplicated list `ALIGNMENT-ITEMS.md` (worktree root). Only this file was edited; no git write; nothing was built or run. Every spec line cited was opened and read before it was written here, and the two code lines cited (`SocialScreen.kt:113`, `Rendering.kt:47` and `:82-83`) were read in the worktree. No task id changed and no task was added, merged or removed.

**Applied:**
- AL-13: a fork must not switch off sending. A2 test 6 is rewritten (the contested group's composer is on, its group-decision controls are off) and names the code change, the `state.forkBanner == null` term at `SocialScreen.kt:113`, with the controls test's row 2 edge rewritten and seen to fail first; row 2 of the controls table; A1c-i test 3 (a note that its first edge is today's behaviour, for A1 only); A2 Mutation step and Risks; D3 item (8); Open Question 3 (closed, with P2:1080, P2:1150, P2:1184, P2:1381 and TU:125).
- AL-15: the fork screen is mostly fixed by the spec, and only the follow rules stay the owner's. Open Question 7 (narrowed, with the fixed inputs listed).
- AL-16: `held by <helper>` rests on events this phone observed, not on the helper's present state. A5b-ii (Wiring test, test 2); D3 to D6 item (9).
- AL-17: no mark may say the system verified a person. A4 (the pairing-record test, Risks).
- AL-18: a view that may be behind says so. D3 to D6 item (7); A2 test 9.
- AL-21: contested, muted and counted states are pinned through the rebuild, and the profile rider's items 2 to 4 have a named owner each. A2 test 10; A2 Risks (the rider paragraph).
- AL-39: "remove" says the person keeps what they hold and never suggests exclusion. A3 test 4.
- AL-48: each helper row says what the helper can see, with a test. A5b-i (Changes, test 5); A5b-ii (Changes, test 3).
- Minor 28: a time beside a message, if one is ever drawn. A2 Risks.
- Minor 29: a title and a persona's name are this phone's labels. A2 Risks; A4 (the invitations test).
- Minor 30: the claim rule's home in the spec is true-up decision 31 (TU:112). § Delivery shape, the claim rule.
- The parent's acceptance (2026-12-22) is noted in Status and Next pass; it was not an item for this plan and changes no task.

**Applied from the addendum (the owner decided these while this pass was running):**
- AL-44, owner: "I think it's 2 but we stub it for now and allow any folks for chat and integrating the authN part comes after". The relay is fallback carriage for chat. A5b-i (Changes, Wiring test, tests 3 and 5) no longer says "meeting point"; the row says the relay carries chat when no direct path forms. A5a Risks (the sentence on the cellular leg).
- AL-42 and AL-43, owner: "3". The meer is a person's own inbox, sealed by the helpers plan's M5.2-seal; no screen says a helper holds a group's mail or offers a queue for a group. A5b-ii (Changes, test 3).
- AL-5 (seal late, then never again) and AL-32 (the root key is the identity, a DID is an address): no wording in this plan depends on either; no edit.

**Awaiting the owner:** none of the alignment items that touch this plan.

**Two items on one passage:**
- AL-13 and the controls rule ("a control keeps the behaviour it has today until its replacement lands"): the fork banner's block is changed in A2, which the table's "Replaced by" cell now names, so the rule's own escape is used and A1 still moves nothing.
- AL-16 and AL-48 both rewrite A5b-ii's row and status tests; they do not conflict (one is about what the status rests on, the other about what the row discloses).
- AL-42 and AL-48 on the meer's row: with the outer seal built first and no `carrier-visible` group, the row carries the what-it-can-see sentence and no group-exposure notice.

**Found while applying:**
- The fix for the blocked composer lands in A2, not earlier. A1 is held to "nothing moves", and no published build exists before the delivery-engine plan's M2.6, which follows A2 and A3, so no release carries the block. If the owner wants it sooner it fits A1c-ii's write-set (`SocialScreen.kt` is already in it).
- Today's banner text already says the group "cannot accept governance"; it is the composer's rule, not the words, that blocks sending.
- Whether the engine accepts a send in a contested group was not checked here; D3 item (8) checks it before A2's test 6 is written.
- Carried to sibling plans, not written here: the delivery-engine plan owes the freshness state (AL-18) and the states for rider items 2 and 4; the people plan owes the task that exports mute to a shell; the release tasks owe the notes line on what a release does not yet draw.

## Execution Log

Empty. Nothing is started.

## Next pass

Paste: `/phase-plan execute /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-social-app.md`

- **Plan:** the path above; in croft it is `plans/2026-12-21-plan-social-app.md`. All three
  planning passes are done (Review Log: `Pass 3: Quality Gates — 2026-12-21`, and
  `Pass 3: Quality Gates, cross-plan reconcile — 2026-12-22`).
- **Base:** croft `origin/main` `a5a154f`, worktree HEAD `4dd0435` at Pass 3; discovery
  `origin/main` `1c3be6b`. The plan rides croft PR 39 and discovery PR 89. The family is
  twelve plans. Before the first task, re-check with
  `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft rev-parse origin/main`,
  read `git log --oneline a5a154f..origin/main -- android/social ffi plans`, and re-read
  Verified Assumptions 1 to 24 against any file that log names.
- **Branch and worktree for execution:** a new worktree
  `/Users/cpettet/git/chasemp/CroftC/worktrees/social-app/croft`, branch `claude/social-app`,
  with its `FEATURE.md` (§ Delivery shape). It does not exist yet. Until it does, the plan
  file is edited on `claude/drystone-apply`.
- **Pass file:** `/Users/cpettet/git/chasemp/coding-agents/skills/phase-plan/execute.md`.
- **Commit OK:** none standing. Ask before the first commit; push and open pull requests
  without asking; merge once checks are green (parent decision 65, owner 2026-12-22).
- **What must be true before the first task starts.**
  (1) The parent plan is ACCEPTED by the owner. Nothing here starts before that, the
  discovery tasks and A0 included (walk item P1-1, "12"). Met: the parent was ACCEPTED on
  2026-12-22.
  (2) No owner question is BLOCKING. Before A1a: Open Question 1 (do the two typefaces come
  to Android now). Before A1b's release half and before a release build is put on a phone:
  the release-path plan's Q6 (does the development build get its own application id).
  (3) Any session holding a worktree on croft that writes `android/social` has been
  messaged (§ Delivery shape, Contested surface).
- **Order of the first tasks.** D1 and D2 (probes, in the new worktree; their results go to
  Verified Assumptions and the Review Log before any part starts). A0 (the study; the
  device part needs a `testbed--` claim and a seat in the device queue; the owner reads the
  chat-list and people sections). Then A1 as one pull request of five commits, in order:
  the harness commit if D1 adds dependencies, A1a, A1b, A1c-i, A1c-ii (one run on the
  Samsung), A1d (captures handed over as full paths). Then A2 when the delivery-engine
  plan's M1.16 and the spec-proposals plan's M0.1 have landed, starting with D3.
- **Locked decisions:** the owner's 1 to 3 and walked 4 to 10 in § Approach (parent
  decisions 45 to 51); the Pass 1 walk's answers (P1-1 "12"; P1-2 "I think 5 and that
  includes 4 potentially?"; P1-6 "Accept all as recommended"); the standing rules, above
  all that no file of ArcaneChat, Delta Chat or Briar enters the tree. Decided by agent 1
  to 27 are the agent's and the owner may override any.
- **Open items.**
  Owner questions, none BLOCKING. Question 3 (the fork and the composer) is closed: a fork
  does not switch off sending, and A2's test 6 changes the line. PHASE-GATED: 1 (typefaces,
  before A1a); 9 (a first-run screen, before A2's mock
  is approved and at the latest before M2.6); 11 (the draft text in the debug log, before
  M2.6; found at Pass 3 and not yet walked); 7 (the fork screen's builder, before the
  delivery-engine plan's M4.6); 8 (the second-device screen's builder, before the
  identity-and-pairing plan's M3.9); 12 (what a restore says about the backup's age and a
  person not yet reached again, at D5 before A4's restore and people parts; added at the
  cross-plan reconcile and not yet walked). ADVISORY: 4, 5, 10.
  Unrun: D1 and D2. D3 to D6 run at the start of their tasks.
  Owed by sibling plans, read again at Pass 3 and at the cross-plan reconcile of
  2026-12-22, after the siblings' own reconciles of that day. Nothing this plan asked of a
  sibling is still unwritten there. One thing is now this plan's to find: no plan names
  what makes the view republish when a state changes with no artifact arriving, and the
  delivery-engine plan's M2.1c-i says the event is named by this plan's D6 before A5a is
  built, with an engine-side task added there only if D6 finds no part provides one. One
  stale line stays in the delivery-engine plan's agent decisions ("M2.7d and M2.6 depend
  on A3"), against its own M2.7d task, which this plan follows (A3, Depends on). Found
  written there: the release-path plan has only A1b's release-label check waiting on its
  M0.5b, and its M0.5h states the expected label before the run; the test-rig plan's
  MH.8b names A1c-i; M4.4 and A5a do not wait on each other; M4.3b names A5a; M2.1c-i says A3
  does not draw the no-path sentence; the helpers plan's M5.1e, M5.1f and M5.4 name the
  A5b parts; the identity-and-pairing plan's M3.9 names this plan's Open Question 8.
  Confirm each against the sibling as it then reads.
- **Risk targets for execution, in this order:** (1) D1's outcome: if the activity does not
  launch under Robolectric, the theme's and the shell's wiring proofs live in the capture
  script on the emulator, outside the gate, and every part must run it; (2) the redraw
  trigger, on which A2's second state, A5a and A5b-i rest; (3) D2's seeding of a two-party
  state on one emulator, without which A2's Proposed frame cannot be captured as the mock
  rules require and the owner is told before the mock is drawn; (4) the controls test: a
  row edited outside the part that replaces it; (5) a sibling's surface that gives a test
  no way to build the refused or not-yet-known state, which would leave an optimism test
  unwritable; (6) the navigation-bar and keyboard checks, which only the Samsung run shows.
- **Deliverable and done-when for the next step:** D1 and D2 run with their results in
  Verified Assumptions, then A0 and A1 landed: the gate green with the theme, label and
  shell tests and the controls test, the Samsung run of A1c-ii recorded with its numbers,
  and the owner handed full paths to a light and a dark capture of the shell.
