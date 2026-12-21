# The social app — our own Android shell, built milestone by milestone

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. Pass 1 and its gap-analysis step done 2026-12-21, and the answers of the Pass 1 walk applied the same day; next Pass 2. This is one plan of a family of twelve (the parent, nine children, the people plan and the persona-identity plan); it was written beside the split of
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
   `state()` at `:264`) → the generated `ChatSession` bindings (`ffi/src/session.rs`: `open`
   `:127`, `dispatch` `:263`, `view` `:307`) → `Rendering` → `SocialScreen` (`SocialScreen.kt:42`).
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
   `env/gen-kotlin-bindings.sh`, then `cd android && ./gradlew testDebugUnitTest`, which covers
   both modules. The social tests need the generated bindings and the desktop cdylib first
   (`build.gradle.kts` `sourceSets` and `jna.library.path`). CI runs the same in job `gate`
   (`.github/workflows/ci.yml:15-32`).
10. **No make target installs or captures the social app.** `make install`, `run`, `logcat`
    target `ing.croft.call` (`Makefile:43-54`); `make screenshot` writes `/tmp/croft-screen.png`
    from whatever is on screen. The social install is three hand commands in
    `ops/RUNBOOK-s2-two-device-sealed-chat.md:100-102`.
11. **The palette and its checks.** croft-pwa `docs/DESIGN.md:41-62`: ten tokens with recorded
    ratios (ink on bg 14.58:1 down to accent 4.90:1), a dark theme that re-tunes each token,
    raw hex only in `tokens.css`. The asserting test is croft-pwa
    `tests/unit/brand-tokens.test.ts` (it recomputes WCAG ratios per pair for both themes).
    `DESIGN.md` also fixes: two themes and no "auto", the default from the device and the choice
    from the person; display type Lora, body Inter.
12. **Android and the workspace rules.** croft-pwa `docs/ACCESSIBILITY.md:143-156`: the
    standard applies to non-web surfaces; croft has no accessibility gate; the asks when a
    screen grows are `contentDescription` on icon-only controls,
    `minimumInteractiveComponentSize` respected, no content text below 12sp.
    `MOBILE-FIRST.md:71-73`: the tap floor is 44. `CroftC/.claude/MOCKS.md` rule 3 wants a
    repo-owned hermetic capture script and a manifest; its per-repo table has no croft row and
    croft has no `mocks` directory.
13. **The one-stream plan's R5** is "the rendered-principal seam: call from a chat member list"
    (`plans/2026-09-08-plan-one-stream-calling-and-chat.md:101,121`), not started.
14. **Every sibling task this plan names exists**, each in exactly one plan: MR.0
    (real-constraints); M1.3, M1.15, M1.16, M2.1, M2.6, M2.7, M4.3, M4.4 (delivery-engine);
    M3.3, M3.4, M3.5, M3.7 (identity-and-pairing); M0.1 (spec-proposals); PP.1b, PP.2b
    (people; `grep -n 'PP\.[12]b' plans/2026-12-21-plan-people.md` shows both as tasks with
    fields).
15. **`docs/` in croft** holds `CONTRACT.md`, `ENFORCEMENT-SCENARIOS.md`, `PLATFORM-POSTURE.md`,
    `VERSIONING.md` and `adr/`; the README lists documents in a table (`README.md:195`).

Not observed live, carried as risks: the current app has not been run by this pass; what the
owner sees at MR.0 is that plan's evidence, not this one's.

## Documentation Impact

Reverse search of every name this plan adds or changes is in the Review Log. By file:

- `docs/FLOW-STUDY.md` (new) — the seven notes; A0. Each later task's re-study revises its
  sections in the same landing.
- `README.md` — a row for `docs/FLOW-STUDY.md` in the documents table; A0.
- `CHANGELOG.md` `[Unreleased]` — the app is named "Croft", themed and shelled (A1d); one entry
  per later task that changes what a person sees (A2, A3, A4, A5a, A5b), written on the branch.
- `CLAUDE.md` (croft) — it describes `android/social` as a dev-only surface driven to a single
  screen. The sentence goes stale when A2 replaces that screen; A2 updates it (rule G2: the
  claim ships with the thing that made it true).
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
  screen with no gate. Stale once A1c adds a second surface; a follow-up line there is filed as
  a TODO in A1c, not edited from this plan (another repo's canonical document).
- "Croft Social (dev)": 2 tracked files in croft (`AndroidManifest.xml:26`, `SocialScreen.kt:62`),
  0 in any markdown, 0 in discovery, 0 in `CroftC/.claude`. Both handled (A1b, A1d).
- `Theme.CroftSocial`: 2 files (`AndroidManifest.xml:27`, `themes.xml:5`). Not renamed.

## Delivery shape

- **Where.** A new worktree `worktrees/social-app/croft`, branch `claude/social-app`, with its
  `FEATURE.md`. It does not exist yet. The plan file itself is edited on
  `claude/drystone-apply` until then.
- **Pull requests.** One per task: A0; A1 (four commits, A1a–A1d, each green); then one per
  later task as its gates open. Each rebased on `origin/main`, merged with a merge commit and a
  `land:` subject. Push and open without asking; ask before merging.
- **The gate.** croft's declared gate is `make gate`, run with
  `PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"` from the worktree,
  and named in the PR. CI: `gate`, `core-purity`, `ports-and-ffi`, `shell-apple`,
  `security / deps`, `security / secrets`. A dependency added to `social` updates
  `android/social/gradle.lockfile` in the same commit and is read against `SUPPLY-CHAIN.md`
  before it is added.
- **Device and emulator runs.** Any run on a phone claims `testbed--<device>` and seats the
  queue (`bash .claude/bin/device-queue.sh --have samsung`) first. Captures come from the arm64
  emulator, not a phone.
- **Contested surface.** `android/social/**` is also written by sibling tasks: the
  delivery-engine plan's M1.16, M2.7c and M4.3a; the identity-and-pairing plan's M3.1d, M3.2c,
  M3.3a, M3.3b, M3.4b, M3.5c and M3.7c; the test-rig plan's MH.8b. The people plan's PP.1b
  and PP.2b write no file in the module: their part ends at the generated binding for the
  people read, and the journey test that reads it is A3's and A4's (as that plan's Delivery
  shape says). The ownership rule, stated
  the same way in every plan that writes the module: "The social-app plan owns layout, wording
  and composables. The sibling task owns the engine call, the FFI surface and the journey test.
  Where both touch one Kotlin file, the sibling's wiring lands first and the social-app task
  follows." While any sibling holds a worktree on croft, the two sessions message each other
  before either edits the module (COORDINATION rule 3).
- **Other repositories.** The `MOCKS.md` and `TESTBED.md` lines are PRs to the CroftC meta-repo.
- **Release.** This plan cuts no release and has no release task. The first published build
  is M2.6 through the release-path plan's workflow. The family's dry-run tag form,
  `croft-social-dry-v<versionName>-rc.<N>`, belongs to the sibling release tasks (M2.6b, M3.6,
  M4.7, M5.4); no task here writes a tag.
- **Rollback.** Each task is a revert of its merge commit. A1–A5 change no stored format; the
  app's local store is untouched by this plan.
- **Calendar.** None. A0 needs the owner to read two notes; A1d and later need the owner to
  look at captures.

## Concurrency Map

All tasks sequential: each one edits the files the one before it left (`SocialActivity.kt`, the
shell, the screens), A1 needs A0's chat-list note, and A2, A3, A4, A5a and A5b each wait on a
different sibling plan's parts (A3 and A4 on the people plan's PP.1b and PP.2b among them).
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
  - **Success criteria:** either a green rendered-screen test with the dependency list and its
    reasons recorded here, or a recorded reason it cannot work, in which case every screen stays
    a thin function over a pure state object tested on the JVM and the proof of wiring is the
    emulator capture.
  - **Disposition:** `promote` — the harness and its first test land in A1a.
- [ ] **D2: Where do hermetic captures of an Android surface come from?** MOCKS rule 3 wants a
  repo-owned script, a named population that is not a live account, standard frames, and a
  refusal on uncommitted UI files; croft has none of these (Verified Assumptions 10, 12).
  - **Probe:** on the arm64 emulator (`make emulator`), install `social-debug.apk`, seed a
    store by a fixed script, set the theme with the platform's night-mode switch, capture with
    `adb exec-out screencap`; record the emulator's pixel size and density and how it maps to
    the 390 × 844 frame.
  - **Success criteria:** two captures (light, dark) of the same seeded state taken twice with
    identical bytes or a named reason they differ; the frame mapping written down.
  - **Disposition:** `promote` — the script lands in A1d.
- [ ] **D3–D6: per-milestone surface tracing (run at the start of A2, A3, A4, and A5a and A5b,
  not now; D6 is run twice, once for each part of A5).**
  The engine surfaces those tasks draw do not exist yet (no status field crosses `ffi` today,
  Verified Assumption 5; no people list, no `PairingRecord`, no setting). D4 reads what the
  people plan's PP.1b landed, D5 what PP.2b landed, and D6's second run what the helpers plan's
  M5.1d and M5.2c landed (the relay leg of the cellular run, its M5.1f, runs after A5b). For
  each task:
  - **Probe:** read the `ffi` surface and the journey tests the gating sibling tasks landed;
    list the files the screen needs; re-run the gap-analysis step on that task.
  - **Success criteria:** the task's Call chain, Wiring test and Write-set name real files and
    test titles, each part within three files, with a Review Log entry.
  - **Disposition:** `throwaway` (knowledge only).

### A0 The up-front flow study

- [ ] **A0 The up-front flow study.** *Probe:* a written note per flow for all seven, in our own
  words: what it does step by step, what we keep, what we change, why. Sources: their source
  and help pages, and ArcaneChat running on a test device with a throwaway relay account
  ([device: android], TESTBED claim and device queue first; the account's credentials are
  never committed). *Success:* seven notes in `docs/`, none quoting their code or layouts; the
  owner has read the chat-list and people notes. *Gates:* parent ACCEPTED.

**Goal:** the lessons we are leaning on are written down before any screen is drawn.
**Call chain:** none; this task produces a document and no code. What keeps it connected: the
README's documents table lists it, and A1c, A2, A3, A4, A5a and A5b each cite the section they build
from and revise it in their own landing.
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
into it. ArcaneChat left installed on a test phone changes that phone's state for other runs;
the TESTBED line records it and it is removed when A5b closes.
**Done when:**
1. *Behavioural:* a person can open one file and read, for each of the seven flows, what their
   app does, what we keep, what we change and why; the owner has read the chat-list and people
   sections (recorded in the Execution Log with the date).
2. *Verification:* `grep -c '^## Flow [1-7]' docs/FLOW-STUDY.md` prints 7;
   `grep -c 'FLOW-STUDY' README.md` prints 1 or more; no fenced code block in the file.
**Validation:** narrow (a document). The owner's read is the gate.

### A1 Theme and shell (four parts)

- [ ] **A1 Theme and shell.** *Probe:* RED-first: the tectonic tokens as a Compose theme, light
  and dark, with each text/background pair's contrast asserted in a test as croft-pwa's
  `brand-tokens` does; the app label "Croft (dev)"; an empty two-tab shell (conversations,
  people). The five existing test files keep passing or are rewritten with the reason stated.
  *Success:* the gate is green; a capture of the engine in both themes, handed over as a full
  path. *Gates:* A0's chat-list note.

Split in Pass 1 because the honest write-set is eleven files. Each part leaves the app
launching and the existing 38 tests green.

- [ ] **A1a The Croft theme, applied.**
  **Goal:** the app draws in the tectonic palette, light and dark, following the device.
  **Changes:** the ten tokens for both themes as plain values with the role each plays, and a
  Compose colour scheme built from them; `SocialActivity` sets its content inside it.
  **Call chain:** `SocialActivity.onCreate` (`SocialActivity.kt:32`) → `CroftTheme` (new) →
  `SocialScreen`.
  **Wiring test:** per D1. If the harness works: `the activity's content is drawn with the
  Croft scheme in light and in dark` (renders through the activity's content function and reads
  a themed colour). If it does not: the A1d capture in both themes is the wiring proof and this
  part is not done until A1d is. RED at start either way: there is no scheme of ours today.
  **Depends on:** A0's chat-list section; D1; Open Question 1 (type).
  **Write-set:** `android/social/src/main/java/ing/croft/social/CroftTheme.kt` (new),
  `android/social/src/test/java/ing/croft/social/CroftThemeTest.kt` (new),
  `android/social/src/main/java/ing/croft/social/SocialActivity.kt`. If D1 adds dependencies:
  `android/social/build.gradle.kts` with `gradle.lockfile` as one unit, which makes this part
  four files, so the harness then lands as its own commit before A1a.
  **Risks:** a pair passes on the web tokens and fails after Material maps roles differently;
  the test asserts the pairs as the scheme uses them, not as `tokens.css` names them. The
  window theme stays `Material.Light` (`themes.xml:5`), so a dark-mode launch may flash light
  before the first frame; looked for in the A1d capture run and fixed there if seen.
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
  APK with `aapt dump badging` in the verification command).
  **Depends on:** A1a. The release label is only checkable once the release-path plan's M0.5b
  has created the `release` build type; the debug label does not wait on it.
  **Write-set:** `android/social/src/main/AndroidManifest.xml`; the string pair
  `android/social/src/main/res/values/strings.xml` and
  `android/social/src/debug/res/values/strings.xml` (new, one unit);
  `android/social/src/test/java/ing/croft/social/AppLabelTest.kt` (new).
  **Risks:** the release build type gets its configuration from the release-path plan (M0.5);
  whichever lands second checks the release label reads "Croft". The development and release
  builds share one application id today, so a phone holds one of them at a time; whether the
  development build gets its own id is the release-path plan's open question Q6 (the owner's,
  before M0.5b). Until a release build is installed on a phone this does not bite; after it,
  "both phones show Croft (dev)" below is true only if Q6 gives the development build its own
  id or the release build has been uninstalled for the run.
  **Done when:**
  1. *Behavioural:* both phones' launchers show "Croft (dev)" beside "Croft Call".
  2. *Verification:* `make gate` green including `AppLabelTest`;
     `./gradlew :social:assembleDebug` then the label read from the APK.
  **Validation:** narrow.
- [ ] **A1c The two-tab shell.**
  **Goal:** the app opens on a shell with two text-labelled places, Conversations and People.
  **Changes:** a shell composable with the app name in its top bar. Until A2 replaces it, the
  Conversations place hosts the existing screen unchanged, so everything that works today still
  works (MR.0 can run before or after this). People shows an empty state in our copy rules.
  **Call chain:** `SocialActivity.onCreate` → `CroftTheme` → `CroftShell` (new) → `SocialScreen`
  in the Conversations place.
  **Wiring test:** `the shell opens on Conversations and shows the existing screen; People shows
  its empty state` (per D1; without the harness, a pure shell-state test plus the A1d capture).
  **Depends on:** A1b.
  **Write-set:** `android/social/src/main/java/ing/croft/social/CroftShell.kt` (new),
  `android/social/src/test/java/ing/croft/social/CroftShellTest.kt` (new),
  `android/social/src/main/java/ing/croft/social/SocialActivity.kt`.
  **Risks:** an icon-only tab would be the first unlabelled control in croft
  (`ACCESSIBILITY.md:143-156`); the tabs carry text. The existing composer sits above the
  keyboard only because of `adjustResize` and its own insets (found on hardware, rung 5); a
  bottom bar can break that again and no JVM test sees it, so the capture run types into the
  composer.
  **Done when:**
  1. *Behavioural:* a person can move between Conversations and People, and can still pair,
     send and read exactly as before from Conversations.
  2. *Verification:* `make gate` green: the new shell test and all 38 existing tests.
  **Validation:** moderate: tests, then the emulator: open, switch places, send one line.
- [ ] **A1d Captures and the record.**
  **Goal:** the owner can look at the app in both themes from files, and the repository records
  the change.
  **Changes:** the capture script from D2; the old in-screen title line goes (the shell's top
  bar carries the name); the changelog entry.
  **Call chain:** `env/social-snaps.sh` → emulator → the installed debug build → PNG files and
  their manifest.
  **Wiring test:** the script itself, run twice on a clean tree, and refused once on a tree with
  an uncommitted UI file (the refusal is watched, not assumed).
  **Depends on:** A1c; D2.
  **Write-set:** `env/social-snaps.sh` with `mocks/snaps/manifest.json` and the PNGs it writes
  (one unit); `android/social/src/main/java/ing/croft/social/SocialScreen.kt` (the title line);
  `CHANGELOG.md`. In the CroftC meta-repo, by its own PR: the croft row in `.claude/MOCKS.md`.
  **Risks:** an emulator capture is not byte-stable (clock, animation); D2 names what differs.
  **Done when:**
  1. *Behavioural:* the owner is handed full paths to a light and a dark capture of the shell
     and has looked at them.
  2. *Verification:* `bash env/social-snaps.sh` exits 0 and lists the files; `make gate` green.
  **Validation:** moderate.

### A2 M1's surface

- [ ] **A2 M1's surface.** The chat list, the conversation view and the status words, on the
  delivery-engine plan's M1.16. A smaller re-study of flow 1 first. *Gates:* M1.3, M1.15, the
  spec-proposals plan's M0.1.

**Goal:** a person sees their conversations as a list, opens one, and reads beside each message
which of the status words is true of it.
**Call chain:** starts as Verified Assumption 4; from `SocialSurface.state()` on it depends on
what M1.16 lands. Traced by D3.
**Wiring test:** not nameable today (D3). Its shape: a journey test through `SocialSurface` and
the rendered conversation that shows a message as `held` and then `delivered to <persona>`. The
status words are the spec-proposals plan's M0.1 list, used exactly and no other; they are
written here pending M0.1's walk and are corrected to its result before A2 starts.
**Depends on:** M1.16 (and through it M1.3, M1.15), M0.1, A1, D3. M1.16 lands first: it owns
the engine call, the FFI surface and the journey test for the status words; A2 follows with
the layout, the composables and the wording on screen (the ownership rule in § Delivery shape).
The first mock under
`MOCKS.md` is this task's: Current beside Proposed, captured by A1d's script, approved by the
owner before the screens are built.
**Write-set:** traced by D3; expected to split by screen (list, conversation, status line).
`CLAUDE.md` and the S2 runbook note are in it (Documentation Impact).
**Risks:** the status words may not fit beside a message at phone width in both themes (Open
Question 4; the mock answers it). Two plans write the status words on this surface (the
ownership rule; Decided by agent 3). The composer is blocked on a fork today and nothing builds
the fork screen until M0.3 is walked (Open Questions 3 and 7).
**Done when:**
1. *Behavioural:* on the emulator and on both phones, a message sent while the other phone is
   off reads `held`, and reads `delivered to <persona>` after the other phone returns, with
   nothing tapped (words pending M0.1's walk).
2. *Verification:* `make gate` green with the wiring test D3 names; the owner-approved mock's
   claims each matched to a test title.
**Validation:** broad: tests, emulator captures, then the two phones (TESTBED claim).

### A3 M2's surface

- [ ] **A3 M2's surface.** The simple people list with "remove" (M2.7); nothing to tap after a
  restart (M2.1). A smaller re-study of flow 5 first. *Gates:* M2.1, M2.7 (its parts a to c; see
  Depends on), the people plan's PP.1b.

**Goal:** People lists everyone paired with, each with "remove", and the app needs no tap to
find a peer again after a restart.
**Call chain / Wiring test / Write-set:** traced by D4 against what M2.1, M2.7 and the people
plan's PP.1b land. What is known today of the chain: the People place of the shell (A1c) →
`SocialSurface` → the people read PP.1b puts across the FFI (that plan names it
`ChatSession::people()`; it does not exist yet). Shape of the wiring test: the People screen
lists the people that read returns and no others; remove a person on the screen, they leave the
list, and the journey test shows their next offer refused with the reason M2.7 gives.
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
reads what PP.1b returns and A3 shows that.
**Done when:**
1. *Behavioural:* a person can see who they have paired with, remove one, and see that person's
   messages stop arriving; after force-stopping both apps and reopening, the conversation
   resumes with nothing tapped.
2. *Verification:* `make gate` green with D4's wiring test.
**Validation:** broad, as A2.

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
`croft-social-v0.2.0` release). That plan's M3.2c and M3.5c write wiring into the module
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
and no part of A4 draws a second-device screen ahead of it.
**Done when:**
1. *Behavioural:* two fresh installs pair by pointing cameras at each other; each person's
   entry shows how and when; an invitation is accepted or declined on screen; a backup restores
   on a wiped phone.
2. *Verification:* `make gate` green with D5's wiring tests, one per part.
**Validation:** broad, on both phones.

### A5 M4's and M5's surfaces (two parts)

- [ ] **A5 M4's and M5's surfaces.** The background setting, the "no path" wording, one setting
  per helper. Re-study of flows 4 and 7. *Gates:* MR's numbers (the Measured tables in
  `docs/PLATFORM-POSTURE.md`); M4.3; the helpers plan.

Split after the cross-plan check (finding 2): as one task it needed both M4's and the helpers
plan's work while the M4 release (M4.7) needed it and the helpers plan waits on M4.7, which is a
circle. The M4 surfaces and the helper surfaces are separate parts with separate gates.

- [ ] **A5a M4's surfaces: the settings place, the background choice, "no path".**
  **Goal:** a settings place with the background choice worded plainly and a theme choice, and
  "no path to this person right now" shown only when true.
  **Changes:** a settings place reached from the shell; the background (posture) choice, each
  option saying what it costs and what it gets; the stored theme choice (Decided by agent 4);
  the "no path" sentence on a conversation. Re-study of flow 4 first.
  **Call chain:** starts as Verified Assumption 4; from the shell on it depends on what M4.3a
  (the posture mechanism behind a setting) and M4.4 (the signal that there is no path, from its
  one remaining leg: no helper, the Pixel on LTE) land.
  Traced by D6, first run.
  **Wiring test:** not nameable today (D6). Its shape: a journey test that changes the
  background choice on the settings screen and reads the mechanism's state back through the
  session, and one that shows the "no path" sentence when the engine reports none and not
  otherwise.
  **Depends on:** the real-constraints plan's results, read from the Measured tables in
  `docs/PLATFORM-POSTURE.md`; the delivery-engine plan's M4.3a and M4.4 (the leg that needs no
  relay, which is all of M4.4 since the walk's P1-6); A4; D6. M4.3a owns
  the mechanism, the FFI surface and the journey test for the setting; A5a owns the screen and
  its wording and follows it (the ownership rule in § Delivery shape). In the other direction:
  M4.3b (the measurement on the built app) and M4.7 (`croft-social-v0.3.0`, "with the posture
  setting") depend on A5a. A5a depends on nothing in the helpers plan, and M4.7 no longer
  waits on M5.
  **Write-set:** traced by D6; expected to be two or three parts by screen (settings place and
  theme; background choice; the "no path" sentence), each within three files. `CHANGELOG.md` is
  in it.
  **Risks:** the croft rule that a surface never claims a capability it has not confirmed: every
  string here reads a live signal, not a stored setting. The wording must match
  `docs/PLATFORM-POSTURE.md` as M4.3 leaves it. The cellular run's second leg (our relay as a
  meeting point) is no longer M4's. ANSWERED 2026-12-21 (walk item P1-6; the owner accepted the
  four remaining items together: "Accept all as recommended"): that leg moves into M5, beside
  the relay work, and is now the helpers plan's M5.1f. So in M4 the sentence is proven against the leg with no helper, where "no
  path" is the expected truth, and A5b proves it again, in tests, once a relay can make a path. A sentence
  that reads only "no helper is on" and not whether a path exists would pass here and lie in
  M5; the wiring test reads the engine's signal.
  **Done when:**
  1. *Behavioural:* each background choice says what it costs and what it gets, and choosing one
     changes what the phone does; "no path to this person right now" appears when and only when
     there is none.
  2. *Verification:* `make gate` green with D6's wiring tests for this part.
  **Validation:** broad, on both phones, on Wi-Fi and with the Pixel on LTE and no helper
  (TESTBED claim). The LTE run with the relay on is the helpers plan's M5.1f, after A5b.
- [ ] **A5b M5's surfaces: one setting per helper.**
  **Goal:** in the settings place A5a made, one switch per helper, each named for what it is,
  the helper-held status words drawn where a message shows its status, and "no path to this
  person right now" still shown only when true once a relay can make a path.
  **Changes:** a helper section in settings; the layout and wording of each helper's setting and
  of `held by <helper>` beside a message; the "no path" sentence of A5a checked, and corrected
  if needed, against the relay leg of the cellular run. Re-study of flow 7 first.
  **Call chain:** the settings place (A5a) → the helper setting → what the helpers plan's M5.1d
  (the relay setting crossing the FFI) and M5.2c (the meer status and its screen wiring) land.
  Traced by D6, second run.
  **Wiring test:** not nameable today (D6). Its shape: a journey test that turns a helper on and
  off on the settings screen and reads the helper's state back through the session; and one
  that shows a message as `held by <helper>` only while a helper holds it; and one that shows
  no "no path" sentence while the relay gives a meeting point and shows it again when the relay
  is turned off.
  **Depends on:** the helpers plan's M5.1d and M5.2c; A5a; D6. The "no path" check needs
  M5.1d's code (the relay setting) and nothing later. It does not depend on the helpers plan's
  M5.1f (the relay leg of the cellular run, moved out of M4.4 by the walk's P1-6): that plan
  wants A5b's relay screen done before its M5.1e phone run, and M5.1f follows M5.1e, so the
  order is M5.1d, A5b, M5.1e, M5.1f. A5b proves the sentence in its journey test and on the
  emulator; what the screen says on the Pixel on LTE with the relay on is seen in M5.1f's run,
  which is the helpers plan's to record. Those parts own the engine call,
  the FFI surface and the journey test; A5b follows with the screen (the ownership rule in
  § Delivery shape). In the other direction: M5.4 (`croft-social-v0.4.0`) depends on A5b.
  **Write-set:** traced by D6; expected to be two parts (the relay setting; the meer setting and
  its status), each within three files. `CHANGELOG.md` is in it.
  **Risks:** a helper named by its mechanism and not by what it does for the person; the
  settings-copy rule is plain product nouns. A switch that reads its stored value and not
  whether the helper is in fact reachable would break the claim rule above. Whether a discovery
  helper has a row at all is the helpers plan's open question, not settled here.
  **Done when:**
  1. *Behavioural:* each helper can be turned on and off and says what it is; a message a helper
     holds says so, and stops saying so when it is delivered; "no path to this person right
     now" is absent while the relay gives a path and returns when the relay is turned off.
  2. *Verification:* `make gate` green with D6's wiring tests for this part.
  **Validation:** broad, on both phones (TESTBED claim). The Pixel on LTE with the relay on
  is the helpers plan's M5.1f run, after A5b; a wrong sentence seen there reopens A5b.

### A6 Close-out

- [ ] **A6 Close-out.** Outcome summary; Status; work deferred and where it is filed; ArcaneChat
  removed from the test phone and the TESTBED line with it; the worktree
  `worktrees/social-app` removed; the State cell of this plan's row in the parent's family table
  updated (a discovery PR); Discoveries, each answering "which pass should have caught this?".

## Open Questions

All five questions this plan opened with were answered in the walk (decisions 4–9). The Pass 1
walk has since answered question 2 below, the start gate (header, walk item P1-1: "12") and the
cellular-leg cycle A5a carried as a risk (walk item P1-6). Open now: 1, 3, 4, 5 and 7.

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

## Execution Log

Empty. Nothing is started.

## Next pass

Paste: `/phase-plan pass2 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-social-app.md`

- **Plan:** the path above; in croft it is `plans/2026-12-21-plan-social-app.md`.
- **Base:** croft `origin/main` `a5a154f` and discovery `origin/main` `1c3be6b` when the walk
  answers were applied (croft was `97c41eb` at Pass 1); the work rides croft PR 39 and
  discovery PR 89, both open. Re-check with
  `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft rev-parse origin/main`
  and read `git log --oneline a5a154f..origin/main -- android/social ffi plans`.
- **Branch and worktree:** `claude/drystone-apply`,
  `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft`.
- **Pass file:** `/Users/cpettet/git/chasemp/coding-agents/skills/phase-plan/pass2.md`.
- **Commit OK:** none standing; the main session commits plan edits.
- **Locked decisions:** the owner's 1–3 and walked 4–10 in § Approach (parent decisions
  45–51); the Pass 1 walk's answers as applied here: nothing in this plan starts before the
  parent is ACCEPTED (P1-1, "12"); the people plan is the home of the people view's facts
  (P1-2, "I think 5 and that includes 4 potentially?"); the relay leg of the cellular run is
  M5's (P1-6, "Accept all as recommended"); the standing rules, above all that no file of ArcaneChat, Delta Chat or Briar enters
  the tree.
- **Open items:** Open Questions 1, 3 and 7 are the owner's and not yet walked (2 is answered);
  D1 and D2 are unrun. The part-level dependencies of A3, A4, A5a and A5b were written while
  the sibling plans were being edited, and the walk answers were applied to every plan of the
  family at the same moment; confirm each cited part id and its reverse dependency against the
  siblings as they now read. Two to check first: that the helpers plan's order still reads
  M5.1d, A5b, M5.1e, M5.1f, and that M5.1f records what the screen said about a path (asked of
  that plan, not written into it from here); and that the people
  plan's PP.1b and PP.2b still end at the binding and leave the journey tests to A3 and A4.
  The release-path plan's Q6 (one application id for development and release builds) bears on
  A1b's Done-when.
- **Risk targets for Pass 2, in this order:** (1) the A1 split and whether D1's two outcomes
  really leave every part with a wiring proof; (2) Decided by agent 2, 3 and 9 to 13, which read the
  owner's "empty shell" and the sibling tasks in a particular way and re-cut the dependencies
  with three sibling plans; (3) A2–A5 resting on D3–D6:
  is anything knowable today left untraced, and does A5b's "no path" check hold once the
  helpers plan's relay leg is read; (4) the mock rules as applied to an Android
  surface; (5) Verified Assumptions 5 and 8, on which D1 and the status-word work stand.
- **Deliverable and done-when for Pass 2:** three lens reviews (outcome and failure walk,
  outward consistency, facts against code), every claim re-checked by the main session, a
  `Pass 2: Independent review` entry in the Review Log, and this section rewritten for Pass 3.
