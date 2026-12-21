# The social app — our own Android shell, built milestone by milestone

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. Pass 1 and its gap-analysis step done 2026-12-21, and the answers of the Pass 1 walk applied the same day; Pass 2 done 2026-12-21; next Pass 3. This is one plan of a family of twelve (the parent, nine children, the people plan and the persona-identity plan); it was written beside the split of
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
    (helpers); M0.5b, M0.5h and Q6 (release-path).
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
  `land:` subject. Push and open without asking; ask before merging.
- **The gate.** croft's declared gate is `make gate`, run with
  `PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"` from the worktree,
  and named in the PR. CI: `gate`, `core-purity`, `ports-and-ffi`, `shell-apple`,
  `security / deps`, `security / secrets`. A dependency added to `social` updates
  `android/social/gradle.lockfile` in the same commit and is read against `SUPPLY-CHAIN.md`
  before it is added.
- **Device and emulator runs.** Any run on a phone claims `testbed--<device>` and seats the
  queue (`bash .claude/bin/device-queue.sh --have samsung`) first. Captures come from the arm64
  emulator, not a phone. Because the emulator does not show the navigation-bar defect
  (Verified Assumption 16) and phones differ in font, font scale and density, A1c-ii and every
  later task with a phone run also take a screenshot on the phone; from A2 on it is laid
  beside the approved frame, and a mismatch reopens the mock.
- **Contested surface.** `android/social/**` is also written by sibling tasks: the
  delivery-engine plan's M1.16, M2.7c and M4.3a; the identity-and-pairing plan's M3.1d, M3.2c,
  M3.3a, M3.3b, M3.4b, M3.5c and M3.7c; the test-rig plan's MH.8b; the helpers plan's M5.1d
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
  agent 16). The test-rig plan's MH.8b says it depends on "the social-app plan's rebuild";
  the part it can need is A1c-i, the last A1 part that edits `SocialActivity.kt`, and no
  later one, because M2.6 gates on MH.8 and on A3 and a wait for the whole rebuild would be a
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
  (4) reverting A3 would leave M2.7c's "remove" with no screen and M2.7d and M2.6 without
  what they depend on, so A3 is fixed forward once M2.7d has run;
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
   `grep -c 'FLOW-STUDY' README.md` prints 1 or more; no fenced code block in the file.
**Validation:** narrow (a document). The owner's read is the gate.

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
  **Risks:** two sibling statements disagree with the order above and are reported to that
  plan, not edited from here: the release-path plan says A1b as a whole follows its M0.5b,
  and its M0.5h tells the owner to expect "Croft Social (dev)" on the release build, which is
  wrong once A1b has landed. The development and release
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
  2. *Verification:* `bash env/social-snaps.sh` exits 0 and lists the files; `make gate` green.
  **Validation:** moderate.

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
| 2 | Fork banner, not dismissible, blocks the composer | in Conversations, unchanged | kept, shown on the conversation of the group it is about, still blocking its composer | kept | kept | nothing yet: Open Questions 3 and 7 |
| 3 | Refusal notice | in Conversations, unchanged | kept, shown above whichever place is in front, since refusals come from pairing as well as from sending | kept | kept | not replaced |
| 4 | Record offer card: accept or decline a group's record | in Conversations, unchanged | kept, shown above the chat list (a person who is joining has no conversation yet) | kept | replaced | A4's invitation screens (on M3.7c) |
| 5 | Group list, and create-group | in Conversations, unchanged | the group list becomes the chat list; create-group stays a control on it | kept | kept | the chat list (A2) |
| 6 | Pairing panel: this device's code, typing the other device's code, the peer count | in Conversations, unchanged | kept as the same composable with the same words, on a plain screen reached by a text-labelled control from the chat list and from an open conversation (Decided by agent 14) | kept; the people list (A3) links to it | camera pairing lands; whether the typed code stays beside it is the identity-and-pairing plan's (its pairing provenance has three values: scan, typed, archive) and A4 removes nothing that plan keeps | A4's pairing screens (on M3.3a, M3.3b) |
| 7 | Invite (a button of the pairing panel, enabled when a group is selected) | in Conversations, unchanged | kept with the pairing panel, row 6 | kept | replaced | A4's invitation screens (on M3.7c) |
| 8 | Members panel | in Conversations, unchanged | kept as the same composable, on the same plain screen as row 6, for the open conversation | kept | kept | not replaced in this plan (the one-stream plan's R5 calls from a member list) |
| 9 | Timeline and composer | in Conversations, unchanged | the conversation view | kept | kept | the conversation view (A2) |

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
fork today and nothing builds the fork screen until M0.3 is walked (Open Questions 3 and 7).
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
**Depends on:** M2.1; the delivery-engine plan's M2.7a, M2.7b and M2.7c (the local act and its
refusal, the enforcement row, the binding and the "remove" action), not all of M2.7; the people
plan's PP.1b (who is in the list: a peer you paired with and have not removed, read across the
FFI; it lands with PP.1a's rules page in one pull request); A2; D4. PP.1b owns the read and the
rule behind it; A3 owns the screen and draws nothing the read does not return.
In the other direction: M2.7d (the scenario and the run on both phones) depends on A3, and M2.6
(the first release) depends on A3 and M2.7d. M2.7c's wiring lands first and A3 follows with the
screen (the ownership rule in § Delivery shape).
**Risks:** "remove" is destructive; the wording says what it does and what it does not (it is
local; it is not removal from a shared Group). A list of people keyed by a hex string is not a
people view; how a person is named and how the list is ordered are the people plan's open
question 3 (the owner's, before PP.1a for order and PP.2a for names), not decided here: D4
reads what PP.1b returns and A3 shows that. The delivery-engine plan's M2.1c builds the
no-path state in this milestone and names "A3 and A5a" for its sentence; A3 draws no such
sentence, because decision 10's table puts it in M4, so from M2.1c until A5a the state is in
the view and nothing on screen reads it (reported to that plan). The pairing panel stays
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
**Depends on:** by lettered part, not by whole task. A4 needs the identity-and-pairing plan's
engine and FFI parts only: M3.2b (the card's chat section checked across the FFI), M3.3a and
M3.3b (the card drawn as a code; the camera reads a card), M3.4a (the pairing record stored and
read back), M3.5b (export and import through the session), M3.7c (the session applies the
invitation decision). Also A3 and D5. In the other direction, that plan's parts that put words
on a screen or run on phones depend on A4: M3.3c, M3.5d, and M3.6 (the
`croft-social-v0.2.0` release). That plan also places its M3.9 (the ring on hardware: two
phones as one persona, a gate of M3.6) after A4, and M3.9 needs a person to put a second
phone into a persona. No part of A4 draws that screen (Risks, below), so M3.9 has no screen
owner today: Open Question 8. That plan's M3.2c and M3.5c write wiring into the module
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
block and remove are one thing or three) are the owner's and shape what the row shows. The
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
  (the posture mechanism behind a setting) and the delivery-engine plan's M2.1c (the no-path
  state carried in the view when true) land. M4.4 lands no code: it is a measurement, the
  Pixel on LTE with no helper, and it reads this part's sentence on the phone.
  Traced by D6, first run.
  **Wiring test:** not nameable today (D6). Its shape: a journey test that changes the
  background choice on the settings screen and reads the mechanism's state back through the
  session, and one, through the view model, that shows the "no path" sentence when the view
  carries M2.1c's state and removes it when the state clears, with the screen told to redraw
  and not asked (Verified Assumption 17; D6 names the event that republishes on a path lost
  or found, and if no part provides one that is a finding for the delivery-engine plan before
  this part is built).
  **Depends on:** the real-constraints plan's results, read from the Measured tables in
  `docs/PLATFORM-POSTURE.md`; the delivery-engine plan's M4.3a and M2.1c; A4; D6. Not M4.4:
  before Pass 2 this part waited on M4.4 for the signal while M4.4's own Success needs this
  part's sentence on the screen, each waiting on the other; the state is built by M2.1c, so
  the dependency points there, and M4.4 depends on A5a (reported to that plan, whose M4.4
  lists only M4.2). M4.3a owns
  the mechanism, the FFI surface and the journey test for the setting; A5a owns the screen and
  its wording and follows it (the ownership rule in § Delivery shape). In the other direction:
  M4.3b (the measurement on the built app), M4.4 (the no-helper cellular run) and M4.7
  (`croft-social-v0.3.0`, "with the posture setting") depend on A5a. A5a depends on nothing in
  the helpers plan, and M4.7 no longer waits on M5.
  The order with M4.3b, stated once because the words used to circle (the screen must match
  the posture document, and M4.3b writes that document's product strings from the built
  screen): M4.3a; then A5a's screens, with each background choice's wording marked
  provisional; then M4.3b measures on the built app and writes the strings into
  `docs/PLATFORM-POSTURE.md`; then A5a's last part, the wording check, sets the screen's
  strings to the measured ones and removes the provisional mark; then M4.7. M4.3b's
  Depends-on names only M4.3a and MH.8 today (reported to that plan).
  **Write-set:** traced by D6; expected to be three or four parts by screen (settings place
  and theme; background choice; the "no path" sentence; the wording check after M4.3b), each
  within three files. `CHANGELOG.md` is in it.
  **Risks:** the croft rule that a surface never claims a capability it has not confirmed: every
  string here reads a live signal, not a stored setting. The wording must match
  `docs/PLATFORM-POSTURE.md` as M4.3b leaves it (the order above). The cellular run's second leg (our relay as a
  meeting point) is no longer M4's. ANSWERED 2026-12-21 (walk item P1-6; the owner accepted the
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
  device queue first). The run with the Pixel on LTE and no helper is the delivery-engine
  plan's M4.4, which follows this part and reads its sentence; a wrong sentence seen there
  reopens A5a. The LTE run with the relay on is the helpers plan's M5.1f, after A5b-i.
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
  meeting point, and corrected if needed.
  **Call chain:** the settings place (A5a) → the relay setting → what the helpers plan's M5.1d
  lands (the relay setting crossing the FFI). Traced by D6, second run.
  **Wiring test:** not nameable today (D6). Its shape: a journey test that turns the relay on
  and off on the settings screen and reads the relay's live state back through the session,
  not the stored switch; and one, through the view model, that shows no "no path" sentence
  while the relay gives a meeting point and shows it again when the relay is turned off, with
  the screen told to redraw and not asked (Verified Assumption 17).
  **Depends on:** the helpers plan's M5.1d; A5a; D6. Nothing later in that plan: not its
  M5.1e, M5.1f or anything of M5.2. In the other direction, the helpers plan's M5.1e (the
  phone run with the relay on) depends on A5b-i, and M5.1f follows M5.1e; M5.1e's Depends-on
  does not name A5b today, and M5.1f says A5b "relies on" its run, which reads as the reverse
  of this (both reported to that plan). A5b-i proves the sentence in its journey test and on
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
  **Validation:** moderate: tests, then the emulator. The two phones with the relay on are
  the helpers plan's M5.1e run and the Pixel on LTE its M5.1f run, both after this part; a
  wrong row or a wrong sentence seen in either reopens A5b-i.
- [ ] **A5b-ii The meer setting, and `held by <helper>`.**
  **Goal:** a person can turn the meer (the helper that holds a message for someone who is
  away) on and off in settings, and a message a helper holds says so where a message shows
  its status.
  **Changes:** the meer's row in the helper section, with the retention window the helpers
  plan's M5.2c declares; the layout and wording around `held by <helper>` beside a message
  (the status word itself is the spec-proposals plan's M0.1 word, used exactly).
  **Call chain:** the settings place (A5a) → the helper section (A5b-i) → the meer setting;
  and `SocialSurface.state()` → the status on a line → the conversation view (A2); both on
  what the helpers plan's M5.2c lands. Traced by D6, third run.
  **Wiring test:** not nameable today (D6). Its shape: a journey test that turns the meer on
  and off on the settings screen and reads its state back through the session; and one,
  through the view model, that shows a message as `held by <helper>` only while a helper
  holds it and never as delivered until the recipient's own device acknowledges.
  **Depends on:** the helpers plan's M5.2c (and through it M5.2b and M5.1e); A5b-i; D6. M5.2c
  owns the engine call, the FFI surface and the journey test; A5b-ii follows with the screen.
  In the other direction: the helpers plan's M5.2d (the phone run with the meer) and M5.4
  (`croft-social-v0.4.0`) depend on A5b-ii, and M5.4 so depends on both parts.
  **Write-set:** traced by D6, within three files; expected: the settings composable, the
  status line's composable or its test, `CHANGELOG.md`.
  **Risks:** helper custody drawn as delivery. What the author's screen says when the meer's
  window has passed and the message is gone from it is not this plan's to decide: the helpers
  plan's review raised it against M5.2c, and A5b-ii draws whatever state M5.2c then carries
  and invents none. The same naming and stored-value risks as A5b-i.
  **Done when:**
  1. *Behavioural:* the meer can be turned on and off and its row says what it is and how
     long it holds; a message a helper holds says so, and stops saying so when it is
     delivered.
  2. *Verification:* `make gate` green with D6's wiring tests for this part; phone
     screenshots beside the approved frame, as A2.
  **Validation:** broad: tests, the emulator, then both phones [device: android x2] (TESTBED
  claim and device queue first), which may be the helpers plan's M5.2d run if the two
  sessions agree it.

### A6 Close-out

- [ ] **A6 Close-out.** Outcome summary; Status; work deferred and where it is filed; ArcaneChat
  removed from the test phone and the TESTBED line with it; the worktree
  `worktrees/social-app` removed; the State cell of this plan's row in the parent's family table
  updated (a discovery PR); Discoveries, each answering "which pass should have caught this?".

## Open Questions

All five questions this plan opened with were answered in the walk (decisions 4–9). The Pass 1
walk has since answered question 2 below, the start gate (header, walk item P1-1: "12") and the
cellular-leg cycle A5a carried as a risk (walk item P1-6). Pass 2 added 8, 9 and 10. Open now:
1, 3, 4, 5, 7, 8, 9 and 10; none is BLOCKING. One owner question in another plan bears on a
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
3. **PHASE-GATED (A2), the owner's, through the spec-proposals plan's M0.3 walk.** Today a fork
   blocks the composer entirely. Does the new conversation view keep that until the follow rules
   are decided, or change it? The Problem Statement lists it and no task changes it.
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
   task is invented now. Question 3 is the near half of the same gap.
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
   Nothing is built for it until answered.
10. **ADVISORY.** The parent's open question 20 recommends that the integrity check a person
    runs from the app be "a social-app task added when M1.7 lands". No such task is here, and
    none is added until the delivery-engine plan's M1.7 lands and says what the command
    calls; recorded so the hand-off is not lost.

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
12. Decided by agent: A3 depends on M2.7a to c; M2.7d depends on A3; M2.6 depends on A3 and
    M2.7d, because M2.7's phone run starts at A3's screen.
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
19. Decided by agent: A5a depends on the delivery-engine plan's M2.1c for the no-path state,
    not on M4.4, and M4.4 depends on A5a; because M4.4 is a measurement that needs the
    sentence on screen and builds nothing. A5a's wording is provisional until M4.3b has
    measured, and A5a's last part sets it to the measured strings.
20. Decided by agent: A5b is two parts, A5b-i (the relay setting; after the helpers plan's
    M5.1d, before its M5.1e) and A5b-ii (the meer setting and `held by <helper>`; after its
    M5.2c), because as one task it waited on M5.2c, which waits through M5.2b on M5.1e, which
    wants the relay screen done first. This refines item 11.
21. Decided by agent: every task with a phone run also takes a screenshot on the phone, at
    the default and the largest font scale, laid beside the approved frame, and a mismatch
    reopens the mock; because captures come from the emulator and the phones differ in font,
    scale, density and navigation.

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

## Execution Log

Empty. Nothing is started.

## Next pass

Paste: `/phase-plan pass3 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-social-app.md`

- **Plan:** the path above; in croft it is `plans/2026-12-21-plan-social-app.md`.
- **Base:** croft `origin/main` `a5a154f`, worktree HEAD `5f4a25a` at the Pass 2 vetting;
  discovery `origin/main` `1c3be6b`. The work rides croft PR 39 and discovery PR 89, both
  open. The family is twelve plans. Re-check with
  `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft rev-parse origin/main`
  and read `git log --oneline a5a154f..origin/main -- android/social ffi plans`.
- **Branch and worktree:** `claude/drystone-apply`,
  `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft`.
- **Pass file:** `/Users/cpettet/git/chasemp/coding-agents/skills/phase-plan/pass3.md`.
- **Commit OK:** none standing; the main session commits plan edits.
- **Locked decisions:** the owner's 1–3 and walked 4–10 in § Approach (parent decisions
  45–51); the Pass 1 walk's answers: nothing in this plan starts before the parent is
  ACCEPTED (P1-1, "12"); the people plan is the home of the people view's facts (P1-2, "I
  think 5 and that includes 4 potentially?"); the relay leg of the cellular run is M5's
  (P1-6, "Accept all as recommended"); the standing rules, above all that no file of
  ArcaneChat, Delta Chat or Briar enters the tree. Decided by agent 1 to 21 are the
  agent's and the owner may override any.
- **Open items.**
  Owner questions, none BLOCKING: 1 (typefaces, before A1a); 3 and 7 (the fork, through
  M0.3's walk); 8 (the second-device screen, before M3.9); 9 (a first-run screen, before
  A2's mock is approved); 4, 5 and 10 advisory. In another plan and bearing on A1b: the
  release-path plan's Q6.
  Unrun: D1 and D2, each widened in Pass 2.
  Owed by sibling plans, reported and not written from here: the delivery-engine plan's
  M4.4 to depend on A5a and to stop saying "the released app" (M4.7 comes after it), its
  M4.3b to depend on A5a's screens, its M2.1c to drop "A3" as a home of the no-path
  sentence, and M2.1c or M1.16 to say what makes the view republish when a state changes
  with no artifact; the helpers plan's M5.1e to depend on A5b-i, its M5.2d and M5.4 on
  A5b-ii, its M5.1f to say it records the screen and A5b-i does not wait on it, and its
  mentions of "A5b" to name the part; the release-path plan's "A1b follows M0.5b" to read
  "A1b's release-label check" and its M0.5h expectation to allow for "Croft"; the
  identity-and-pairing plan's M3.9 to name its missing screen; the test-rig plan's MH.8b to
  name A1c-i. Confirm each against the sibling as it then reads.
- **Risk targets for the quality gates, in this order:** (1) the controls table: is every
  row's home really reachable in every task, and does Decided by agent 14 invent anything
  the app does not do today; (2) the redraw trigger: no part of any plan is yet named as
  providing a republish on a path lost or found, and A5a, A5b-i and M4.4 all rest on it;
  (3) D1's three outcomes: does outcome (b) or (c) leave A1a, A1c-i and A1c-ii each with a
  proof that would fail if the activity did not call the theme or the shell; (4) the mock
  rules on an Android surface: can D2's seeding put a two-party state on one emulator, and
  if not, what the owner is shown; (5) A5a's four-step order with M4.3b and whether its
  last part is small enough to be a part; (6) the A5b split against the helpers plan as it
  reads after its own vetting; (7) the five-case rollback, above all after M2.6.
- **Deliverable and done-when for Pass 3:** the quality gates of the pass file run on this
  plan, each gate answered from the plan and the code or written as an open question or a
  discovery item where it cannot be; a `Pass 3` entry in the Review Log; Status updated; and
  this section rewritten for execution.
