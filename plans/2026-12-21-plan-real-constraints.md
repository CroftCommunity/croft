# Real constraints — what the phones actually allow, measured before the queue is shaped

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. Pass 1 (with its gap-analysis step), Pass 2 (independent review)
done 2026-12-21. Pass 3 done 2026-12-21. Open Questions 1 and 15 were answered by the owner the same day and are
applied below (15: from either phone only a filtered extract of the battery statistics and logs with times relative to
the start of the run are published, never a raw battery dump). No BLOCKING question is open. Open Question 34 (the
Pixel's device row and three things like it, which that answer does not plainly cover) is PHASE-GATED; next is execution. This is one plan of a family; it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestone MR. Feeds the test rig's wake model (test-rig M1.2c) and the delivery engine (M1.3, M2.1).
**Waits on:** nothing in the work itself for MR.0–MR.8; they use the existing social app or a probe app and none of the new queue code. Runs side by side with the test rig. By the owner's answer of 2026-12-21 (Open Question 1): MR.0 (the owner-witnessed run of today's app) and the tasks that only read or only look at the phones as they are (D1, D2, D4, MR.8, and the part of D3 that is reading) may start before the parent is ACCEPTED. The probe app (MR.Pa to MR.Pf), the part of D3 that needs probe code, and every measurement that depends on a probe part wait on ACCEPTED.
**Standing principle (first line of every milestone):** all with local authority, REQUIRING no
central authority or processing, BUT able to leverage it when desired.
**Evidence:** every Success and Exit states `tag (fidelity rung, stand-ins)` (plan decision
23). The tag is one of the spec's A.9 status flags (P2:23-33); `Measured` is one of them, "an
empirical or benchmark measurement" (P2:27). The rung is the methodology note's separate
scale, not an A.9 term. A claim that rests on a vendor's documentation is tagged as anchored
to that source, the way the spec anchors Apple's push guidance (P2:804), or `[confirm]`; it
is never tagged `Design`, which in A.9 means "a design decision the part commits to" (P2:31)
(spec alignment pass, 2026-12-22, AL-54). **Paths:** paths are relative to this repository (croft) unless they start `alpha/` or `beta/`, which are in discovery; `§` and `P2:` cite the Drystone spec in discovery `beta/drystone-spec/`.

## Problem Statement

The first draft of the parent plan measured Android's background limits in its fourth milestone,
after shaping the outbox around a free-running timer in its first. On a phone nobody owns a
timer: the operating system decides when an app may run. Two phones deliver directly only when
both are awake and reachable at once, and nobody has measured how often that is. The owner
(2026-12-21): *"a significant hurdle here for real implementation will be the lack of ability to
run background processes and such on android and apple, I wonder if we should restack this list
to do some experimentation and do some real testing."*

## Approach

Eight experiments on the registered phones plus one owner-witnessed baseline, with no outbox
code. Each has a fast variant by forced state or clock where one exists, and a real-time run only
where the operating system's own timing is the thing measured (plan decision 38).

## Reasoning

Parent plan decision 37 ("let's see real behavior in action so we are building to real
constraints"). The numbers are design inputs: the rig's clock is driven by a wake model built
from them, and the offer session is sized to what fits in one granted window. The test
environment will still not mirror real people's on/off patterns, which the proxies table in the
parent says plainly.

## Verified Assumptions

Checked 2026-12-21 against the worktree at `739c50a` (croft `origin/main` `97c41eb`), and
re-checked the same day in Pass 2 by three independent reviewers against the worktree at
`4a7cb92` (croft `origin/main` `a5a154f`, after croft #38 merged; the commits in between touch
plan files only, so no cited code line moved). Anything not listed here is unverified and is
carried by a discovery task or an open question.

1. **The social app has no background component.** `android/social/src/main/AndroidManifest.xml`
   declares two permissions (`INTERNET`, `ACCESS_NETWORK_STATE`, lines 22–23), one activity, and
   no service, receiver or job (`grep -nE 'service|receiver'` on the manifest: 1 hit, line 18, a
   comment containing the words "discovery service"; no `<service>` or `<receiver>` element;
   `grep -rnE 'Service|WorkManager|AlarmManager|BroadcastReceiver' android/social/src/main`:
   0 hits). So MR.1, MR.3, MR.6 and MR.7 cannot be measured with the existing app; they need the
   probe app (tasks MR.Pa–MR.Pf).
2. **A second dev-only Android module is an existing pattern.** `android/settings.gradle.kts`
   includes `:app` and `:social`; `android/social/build.gradle.kts:32` sets its own
   `applicationId` (`ing.croft.social`), `minSdk = 26`, `targetSdk = 35`; croft `CLAUDE.md:74`
   records why a module was chosen over a flavor.
3. **`make gate` runs every Android module's unit tests.** `Makefile:73-77`: `cargo test
   --workspace`, the Kotlin bindings script, then `cd android && ./gradlew testDebugUnitTest`
   with no module filter. A module added to `settings.gradle.kts` is therefore in the gate.
4. **The link a probe would time already crosses the FFI.** `ffi/src/link.rs`: `GossipLink::start`
   (:91), `add_peer` (:139), `wait_for_peer` (:183), `broadcast_sealed` (:197), `next_artifact`
   (:214), `shutdown` (:233). The social module consumes the generated Kotlin as source and the
   library through JNA (`android/social/build.gradle.kts:53-54, 101`). Gradle does not package
   the cross-compiled `libcroft_ffi.so`: `env/build-croft-ffi-android.sh:88` copies it into the
   `jniLibs` of the modules it names (`for module in social app; do`), and `.gitignore:36`
   ignores it by module path. A third module gets neither until MR.Pe.
5. **The social transport binds no fixed port and contacts no relay.**
   `ports/transport-iroh/src/transport.rs:188-193`: `Endpoint::builder(presets::Minimal)` with
   `.relay_mode(RelayMode::Disabled)` and a bare `.bind()`. That much is read. It is INFERRED
   from the bare bind, and not observed, that a restarted process comes back on a new port, so
   that a saved address of a restarted peer is stale; the S2 runbook (lines 275–276) puts the
   restart failure down to "links are process state" and does not mention the port. MR.4's
   first step observes it. If it holds, it is what delivery-engine task M2.1 fixes, and it
   bounds what MR.4 can measure with today's code.
6. **No range pull exists today.** `ffi/src/link.rs` exposes broadcast and receive of whole
   artifacts only; reconciliation is delivery-engine task M1.13. MR.2's "pull a small range" is
   therefore measured with a stand-in (see MR.2).
7. **What the current app does on restart.** `ops/RUNBOOK-s2-two-device-sealed-chat.md:275`:
   "the swarm does not survive a restart … the pairing code must be exchanged again"; the
   runbook's own heading for it is "Expected, and not a defect". This is the second known limit
   MR.0 shows the owner, and MR.0 keeps the runbook's word for it. The runbook's rung 6 stops
   the app with `adb shell am force-stop ing.croft.social` (line 237). Rungs 1–6 are recorded there as run 2026-09-08/09.
8. **What the current app shows after a send with nobody listening.**
   `android/social/src/main/java/ing/croft/social/SocialSurface.kt:85-92`: with a link, `send()`
   folds the line locally "so the sender sees their own line at once", then broadcasts. No
   string containing "sent" marks a message (`grep -rnE '"[^"]*(sent|Sent)[^"]*"'
   android/social/src/main`: 2 hits, both in `Rendering.kt:209,213`, about removal exposure).
   The first failure MR.0 shows is therefore "the line appears in the sender's timeline with
   nothing saying it did not arrive", not a screen that says "sent". Read, not observed live:
   `ports/transport-iroh/src/transport.rs:331-335` says a send into an empty swarm "is delivered
   to nobody and reports success"; a broadcast that does return an error is turned into an
   on-screen notice (`SocialSurface.kt:307-319`). Which of the two happens on the phones is what
   MR.0 records.
9. **`docs/PLATFORM-POSTURE.md` records no measurement.** Its Android section is lines 67–73
   (Doze, app-standby, OEM killers named; "FCM as the wake path"); the push dependency is lines
   86–96. No number appears in either.
10. **The phones.** `CroftC/.claude/TESTBED.md:41-42`: Samsung SM-S947U1, the standing test
    phone, no SIM, Wi-Fi only; Pixel 9 Pro, the owner's personal phone, borrowed per run, the
    only one with mobile data. No iOS device is registered (`TESTBED.md:178`). TESTBED records
    no Android or One UI version for either phone (`grep -nE 'Android [0-9]+|One UI|API [0-9]+'`:
    0 hits); D2 reads them.
11. **The device-queue tag grammar, and what the parser skips.**
    `CroftC/.claude/bin/device_queue.py:19,129`: an item is `TOKEN`, `TOKEN x N`, `TOKEN × N` or
    `TOKEN=NAME`; `[device: android x2]` and `[device: android=samsung]` both parse. A tag
    written in a code span (the character before it is a backtick) is treated as documentation
    of the syntax, and a bullet whose every tag is quoted that way is skipped
    (`device_queue.py:222-230`). The parser reads one item per bullet, a bullet running to the
    next bullet, blank line, heading or table row (`:176-207`), not one per line. Until Pass 2
    every task tag in this plan was in a code span, so none reached the queue; the task tags
    below are now written bare, as croft `TODO.md:37,58` write theirs.
12. **The sibling tasks this plan feeds exist under the ids it names.** test-rig plan: M1.2c
    (the part that takes MR.1's and MR.3's wake numbers in, and MR.4 for the address-change
    event's timing); M1.1 only defines the scenario's wake model and M1.2 the clock driven by
    it; MH.2 is the invariant checker and takes no wake numbers; MH.8 is the tracing sink.
    delivery-engine plan: M1.3, M1.13, M2.1, M2.6, M4.3, M4.5, M4.8. helpers plan: M5.5.
    social-app plan: A5a (the posture notice; A5 was split in the cross-plan re-check). (Ids only: the siblings were being
    edited by their own Pass 1 on the same day, so their line numbers are not cited.)

Read in Pass 3 (2026-12-21) from Android's developer documentation. Each is what the page says
today, for no particular API level unless the page names one; none is observed on either phone,
and D4 re-reads each against the API levels D2 records. The pages:
`developer.android.com/training/monitoring-device-state/doze-standby` (DOZE),
`…/develop/background-work/services/fgs/restrictions-bg-start` (FGS-START),
`…/develop/background-work/services/fgs/service-types` (FGS-TYPES),
`…/develop/background-work/services/alarms/schedule` (ALARMS),
`…/privacy-and-security/direct-boot` (BOOT),
`…/reference/android/app/job/JobInfo.Builder` (JOB),
`…/develop/connectivity/wifi/use-nsd` (NSD).

13. **What Doze is and what ends it (DOZE).** "If a user leaves a device unplugged and
    stationary for a period of time, with the screen off, the device enters Doze mode." In
    Doze the system "suspends network access", "ignores wake locks", defers standard alarms,
    and "doesn't let JobScheduler run"; a recurring "maintenance window" runs what was deferred
    and allows network, and "over time, the system schedules maintenance windows less
    frequently". "When the user wakes the device by moving it, turning on the screen, or
    connecting a charger, the system exits Doze." Plugging in also releases apps from App
    Standby, and "if the device is idle for long periods of time, the system allows idle apps
    network access about once a day". How long "a period of time" is, and how far apart the
    windows grow, the page does not say (D1 reads what each phone reports; MR.1 measures).
    This sources agent decision 11 (real-time runs are off the cable).
14. **The forcing commands the documentation gives, and their way back (DOZE).** Force idle:
    `adb shell dumpsys deviceidle force-idle`, undone by `adb shell dumpsys deviceidle unforce`.
    Pretend to be unplugged: `adb shell dumpsys battery unplug`, undone by
    `adb shell dumpsys battery reset`. App standby: `adb shell am set-inactive <package> true`,
    undone with `false`, read with `adb shell am get-inactive <package>`. Not on that page, and
    still D1's: the standby-bucket and restricted-state commands, the command that forces a job
    to run, and everything about battery statistics.
15. **The allow-while-idle alarm (DOZE, ALARMS).** "Neither `setAndAllowWhileIdle()` nor
    `setExactAndAllowWhileIdle()` can fire alarms more than once per nine minutes, per app."
    The inexact one is listed among inexact alarms and no permission is named for it; an exact
    alarm needs `SCHEDULE_EXACT_ALARM` (granted by the user, not pre-granted to a fresh install
    targeting API 33 or higher) or `USE_EXACT_ALARM`. "By default, all alarms are canceled when
    a device shuts down." The two pages disagree on one point the probe measures and does not
    assume: ALARMS says "to perform work while the device is in Doze, create an inexact alarm
    using `setAndAllowWhileIdle()`, and start a job from the alarm", while DOZE says jobs do
    not run in Doze.
16. **Starting a foreground service from the background (FGS-START).** "Apps that target
    Android 12 (API level 31) or higher can't start foreground services while the app is
    running in the background, except for a few special cases." The cases that could apply to
    a messenger with no push: the app "transitions from a user-visible state"; the app
    "invokes an exact alarm to complete an action that the user requests"; after
    `ACTION_BOOT_COMPLETED` (but FGS-TYPES: an app targeting Android 15 or higher may not
    launch a `dataSync` service from that receiver); "the user turns off battery optimizations
    for your app"; a high-priority push message. A periodic job is not in the list. So sweep
    G's sentence was too broad, as the Pass 2 reviewer thought: in the default posture a job
    or an inexact alarm cannot start one, and with the battery exemption either can.
17. **The two foreground-service types (FGS-TYPES).** `dataSync`: manifest type `dataSync`,
    permission `FOREGROUND_SERVICE_DATA_SYNC` beside `FOREGROUND_SERVICE`, no runtime
    prerequisite. `shortService`: no type permission, "can only run for a short period of time
    (about 3 minutes)", after which `onTimeout()` is called and then the app gets an ANR; "if a
    user disables battery optimization for your app, it's still affected by the timeout". So a
    `shortService` cannot be a posture held for a run; the foreground-service posture is
    `dataSync` (MR.Pb, MR.1). Whether `dataSync` has a daily time limit is not on the page
    read and stays with D4.
18. **Boot (BOOT, ALARMS).** The default storage "is only available after the user has
    unlocked the device"; `ACTION_BOOT_COMPLETED` is the broadcast for "background processes
    that can act on a delayed notification" after unlock, needs the `RECEIVE_BOOT_COMPLETED`
    permission, and "only works if the app has already been launched by the user at least
    once". Running before unlock needs `directBootAware` components and separate storage, which
    the probe does not use. So a reboot leaves no line until the phone is next unlocked.
19. **The periodic job (JOB, DOZE).** "A minimum value of `JobInfo.getMinPeriodMillis()` is
    enforced"; the number is not on the page, so the probe reads it on the phone and writes it
    in every log header. "`WorkManager` uses `JobScheduler` internally" (DOZE), which settles
    agent decision 8: the probe uses the platform scheduler and adds no library.
20. **Local service discovery (NSD).** The page names no permission and says discovery
    "should be stopped when the parent Activity is paused". Whether it works at all from the
    background, and whether a permission is needed on these phones, is not sourced; MR.4
    measures it and D4 keeps the question.
21. **The system's own posture signal exists (DOZE).** "An app can check whether it is
    currently on the exemption list by calling `isIgnoringBatteryOptimizations()`." The probe's
    posture field reads that, not which button was tapped (croft `CLAUDE.md`: a surface never
    claims from stored intent).
22. **What the repository gives the tests.** The social module's unit tests are JUnit 4 with
    `kotlin.test` (`android/social/build.gradle.kts:113,119`), load the desktop library through
    `jna.library.path` (`:64`), and one of them drives two real links in one JVM
    (`android/social/src/test/java/ing/croft/social/GossipWiringTest.kt`). `GossipLink::start`
    takes a signing key, a 32-byte group id and a list of dial cards (`ffi/src/link.rs:91-95`);
    `broadcast_sealed` takes bytes and checks nothing about them (`:197-199`);
    `wait_for_peer` returns false when nobody came (`:183`). croft has no Python file and no
    Python in `env/toolchain.yml`, in `make gate` or in CI (`find` for `*.py`: 0;
    `grep -n python Makefile env/*.sh .github/workflows/*.yml`: 0 hits); the laptop has
    `python3` 3.14.6. The repository has no commit hook (`core.hooksPath` unset, no
    `.githooks`).

Not verified, carried elsewhere: the adb, dumpsys and `cmd` invocations that item 14 does not
list, whether battery statistics reset on charging, the battery dump's format, and which phone
can host a hotspot (D1); the platform rules items 13 to 21 could not source, listed one by one
in D4; whether a process started by a job or an alarm can load `libcroft_ffi.so` and bind a
socket on a phone (D3, answered by MR.Pc's first run); whether a restart changes the bound port
(MR.4's first step). Failure behaviour of the forced-state commands is not observed live.

## Documentation Impact

Reverse-searched 2026-12-21 for every file this plan adds or changes (terms and counts in the
Review Log).

1. `docs/PLATFORM-POSTURE.md` — gains a dated "Measured" table per experiment under the Android
   section, and the iOS options from MR.8 under the iOS section. Each table lands with the task
   that produced it (MR.1 to MR.8), not at the end. A sentence already in that file that a
   measurement contradicts (its Android section says "a workable background story" at line 69
   and "FCM as the wake path" at line 73) is amended in the same commit as the table (croft
   gate G2). The tables in this file are the one citable home of the results: a sibling that
   says "MR's results file" means these tables. Referenced from 8 croft files (`README.md`,
   `CHANGELOG.md`, `CLAUDE.md`, `docs/adr/0001-client-architecture.md`, three plans of this
   family, `plans/2026-08-25-1-plan-product-shell-adoption.md`) and 3 discovery files; three of
   those cite line ranges (the delivery-engine plan cites `:69-71` and `:67-96`; the helpers
   plan cites `:86-96`). Inserting tables moves those lines: reported to the main
   session as a sibling disagreement to fix when the first table lands (Open Question 5).
2. `ops/RUNBOOK-s2-two-device-sealed-chat.md` — gains the owner-witnessed entry (MR.0). Its own
   § Recording the result (line 332) asks for the status files to move in the same commit; MR.0
   changes no status claim (it re-runs rungs already recorded green and records two known
   limits), so only the runbook is written. Referenced from croft `README.md`, `CLAUDE.md`, two
   older plans, and discovery `alpha/ROADMAP_TODO.md`; none of those references goes stale.
3. `ops/RUNBOOK-real-constraints.md` — NEW (MR.Pd). The confirmed commands (D1), the device
   facts (D2), and one dated entry per run. Grepped `RUNBOOK-real-constraints`: no references.
4. `ops/real-constraints/` — NEW (MR.Pa, MR.Pd, MR.Pf): the golden log
   `fixtures/format-v1.golden.log` (MR.Pa, read by both the Kotlin test and `summarize.py`),
   `summarize.py`, `extract_battery.py`, their known-answer fixtures, and under `logs/` what
   each run commits. What a run may commit is fixed by the owner's answer to Open Question
   15, and it is the same for both phones: a wake log only as its run-relative copy (MR.Pd),
   battery statistics only as the filtered extract (MR.Pf), and never a raw system battery
   dump, a pulled log with clock times in it, or a logcat file. The Pixel's device row and
   its command output are Open Question 34 and stay out until that is answered. These are the first Python files in croft (Verified Assumption 22); the runbook's
   first section says which `python3` ran them. Grepped `ops/real-constraints`: no references.
5. `android/probe/` — NEW (MR.Pa), with its unit tests, removed again in the close-out. `env/build-croft-ffi-android.sh`
   and `.gitignore` each gain the probe module in MR.Pe and lose it again in the close-out. Grepped `android/probe` and
   `ing.croft.probe`: no references in croft, discovery or the family. croft `README.md:86` and
   `CLAUDE.md:74` describe the module layout; MR.Pa adds one line to `README.md` and the
   close-out removes it.
6. `CHANGELOG.md` — one `[Unreleased]` line, written in the commit of whichever of MR.1 to
   MR.8 lands the first table (it counts with that table as one unit of the task's write-set;
   workspace `CHANGELOGS.md`: the branch writes its own entry); the probe module is dev-only
   and ships in no artifact.
7. `ops/JOURNAL.md` — gate G4 (croft `CLAUDE.md`): any change to a phone's settings made for a
   run (battery-optimization exemption, developer options, date change) is journalled before
   it is made, and undone. It is in the write-set of every task that forces a state (D1,
   MR.Pa to MR.Pc, MR.Pe, MR.0 to MR.7), counted with that task's runbook entry as one unit.
8. Parent plan (discovery) § Open questions 1 and 14, and the proxies table rows that name MR —
   updated by the main session when the numbers exist; this plan does not edit the parent.
9. `CroftC/.claude/TESTBED.md` (the workspace repository, not croft) records no OS version for
   either phone (Verified Assumption 10) and D2 reads them. This plan does not edit that file;
   D2's result is reported to the main session, and what of the Pixel's may be written there
   is Open Question 34, item (g).

## Delivery shape

1. **Worktree and branch.** A new worktree `worktrees/real-constraints/croft`, branch
   `claude/real-constraints`, with its own `FEATURE.md` (workspace rule 1). MR.0 writes one
   runbook entry and may ride on the same branch.
2. **Pull requests.** Three, each a merge commit with a `land:` subject, pushed and opened
   without asking, merged once its checks are green (parent decision 65, owner 2026-12-22): (a) the probe module and the runbook with
   D1–D4's findings (MR.Pa–MR.Pf; the Pixel's column of D1's command table and its row of D2's stay empty
   until Open Question 34 is answered); (b) the results, one commit per experiment, each
   carrying its run-relative log, its battery extract where it has one, and its table; (c) the close-out, which removes the probe module.
3. **Gates.** croft's declared gate is `make gate`, run under the pinned toolchain
   (`PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"`, never bare `cargo`);
   CI runs `gate`, `core-purity`, `ports-and-ffi`, `shell-apple`, `security / deps`,
   `security / secrets`. The probe module joins `./gradlew testDebugUnitTest` by being in
   `settings.gradle.kts` (Verified Assumption 3), so its Kotlin tests are gated. The two Python
   scripts are NOT in `make gate` (croft declares no Python, Verified Assumption 22). They are
   gated a different way, and it is the only way they run: each script runs its own
   known-answer cases at the start of every invocation and prints no figure and writes no
   extract if one fails (agent decision 26). `--self-check` runs the cases alone.
   *Checkpoints.* After every lettered part of MR.Pa to MR.Pf: `make gate`, then that part's
   device check, then a commit; a part is not started on a red gate. Before every real-time
   run, in this order and each recorded in the entry: the restore block; both self-checks; the
   Samsung charged to full and taken off the cable; one forced job on each phone leaving a
   line that `summarize.py` reads; the planned hours written into the claim and the journal;
   then arming, which starts a new log file. After arming the probe is not opened and the
   phone is not put on a cable until read-out, so a probe that dies mid-run is found only at
   read-out; that is why MR.1's forced runs come before any real-time run.
4. **Device runs.** Each needs a claim file `CroftC/.coordination/claims/testbed--samsung.md`
   (and `testbed--pixel.md` when the Pixel is used), then `bash .claude/bin/device-queue.sh
   --have samsung` (or `samsung,pixel`). The Pixel is asked for per run.
   - *A run that lasts days holds its claim for the whole run.* The claim is the only thing
     another session checks before plugging a phone in (`TESTBED.md:14-17`), and a phone on a
     cable charges, which ends what MR.1, MR.3 and MR.6 measure. The claim's `expected:` field
     is the read-out time, and its body says: a probe is installed, do not open or force-stop
     it, keep the phone off the cable. Audit check 7 (`workspace-audit.sh:48,179-184`) flags
     any claim untouched for 360 minutes and `COORDINATION.md` lets a peer remove a claim whose
     session is silent; the claim body says the flag is expected until the stated time and
     names this plan. Whether the Samsung may be held that long is Open Question 3.
   - *Every forced state has a way back, run first and last.* D1 records, beside each forcing
     command, the command that undoes it. Those undo commands form one restore block, safe to
     run twice, that is the first and the last step of every run, so a session that dies
     mid-run leaves a phone the next run repairs before it measures. The journal line (gate G4)
     and the claim note are written before anything is forced, not with the result.
   - *A date change runs only under an exclusive claim* on that phone, because a wrong date
     breaks sign-in and secure connections for every other session using it.
   - *Read-out order:* pull the log to a directory outside every working tree, record what
     was pulled, write its run-relative copy and pass the copy through `summarize.py --verify`
     (MR.Pd; Open Question 15, answered), confirm the recompute on the copy, and only
     then uninstall or re-arm. The log lives in the probe's own storage and an uninstall
     deletes it. A rerun writes a new file; it never appends to or replaces an earlier one.
5. **Calendar.** MR.0 needs the owner in person with both phones; the session installs the
   build on both beforehand, and the owner's part (found a group, pair, send, see the two
   limits) is estimated at forty minutes, unmeasured. MR.3 and MR.6 need both phones for 48
   hours. The Samsung can stay off the cable for that long; the Pixel is the owner's daily
   phone and will be charged, so charging hours are logged and excluded, not forbidden (MR.Pd).
   One 48-hour window measures ONE posture pair in real time (MR.3). MR.1's real-time run is
   24 hours, one posture. MR.7's real-time run on the Samsung lasts the number of days fixed
   by D4 item 9 and Open Question 3, written into MR.7 before it starts. Nothing else in the
   family waits on these.
6. **Where unattended work runs.** On the phones only. No server, no scheduled job on the
   laptop, no network service; the logs are pulled by adb at read-out.
7. **Rollback.** Uninstall `ing.croft.probe` from both phones and restore every setting the run
   changed (the journal entry lists them). Results documents are reverted by reverting their
   commit. The probe touches neither `ing.croft.social` nor `ing.croft.call` data, and no run
   installs anything over the calling app (`TESTBED.md:44-52`: a reinstall over the released
   calling APK cleared its data and its identity). MR.0 is the one task that reinstalls the
   social app, and says how. Nothing is uninstalled before its log is pulled (item 4).
8. **Other work that needs the same two phones.** This plan does not have the phones to itself.
   The accepted session-state plan (`plans/2026-09-28-plan-session-state.md`, Phase 5) needs
   both `testbed--` claims and a seat in the queue; the relay-flap item (croft `TODO.md`, tagged
   for the Pixel by name) needs the Pixel at rest; `CroftC/.claude/DEVICE-QUEUE.md` holds older
   rows for two Android phones and for the Pixel. `TESTBED.md` rule 4 says a session that claims
   a device takes the oldest item the phones in hand fulfil. So each claim under this plan runs
   `--have`, and the runbook entry records either the older item it fulfilled first or the
   reason it did not (for example, the older item needs a sign-in this run must not disturb).
   A multi-day hold blocks all of that work on the held phone; that cost is part of Open
   Question 3.

## Concurrency Map

All tasks sequential in their code and documents: every experiment appends to the same two files
(`docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md`) and they share two phones. In
wall-clock time MR.3 and MR.6 are one 48-hour run read out twice, and MR.8 (reading only) can be
done while a real-time run is in progress, because it holds no phone and its write is a separate
commit made after the run's read-out. One candidate for parallel work, flagged in Pass 3 and
not taken: once MR.Pa part (ii) has fixed the golden file, MR.Pd's fixtures and script touch
no file the probe tasks touch except that golden file, which they only read; it stays
sequential here because MR.Pd's cases for link steps wait on MR.Pc.


### MR — Real constraints, measured before the queue is shaped

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** Measure what the phones actually grant, with NO outbox code: a probe app or the
existing social app plus adb and batterystats. Plan decision 37; the owner: *"let's see real
behavior in action so we are building to real constraints."*

**Grounding.** A survey of OS-level background technique (sweep G, worktree-local, techniques
only, no identifiers or code): on Android nobody owns a timer; the mature shape is a
non-persistent, time-boxed session (15–60 s) started by a wake source, re-armed by a periodic job
(15-minute floor), an allow-while-idle alarm and boot receivers; sweep G says that on Android
12+ a battery-optimized app cannot start foreground work from an alarm or a job. Read in Pass
3, that is true of a job and of an inexact alarm in the default posture and false once the
user has turned battery optimization off for the app; the documented exemptions are in
Verified Assumption 16. Wakes that come with
location permission do not transfer to a messenger. On iOS, with no server and no push, two
suspended phones have no way to wake each other. `docs/PLATFORM-POSTURE.md:67-73` names Doze,
app-standby and OEM killers and records no measurement (lines 86–96 are the push dependency).
Every platform rule in this paragraph is sweep G's. Those Pass 3 could read in Android's
documentation are Verified Assumptions 13 to 21, as documentation and not as behaviour of these
phones; the rest are assigned to D1, D3 or D4 below, by name, and no experiment relies on a
rule before its discovery task has answered.

**What the spec requires whatever the phones allow** (added by the spec alignment pass,
2026-12-22; minor item 27, AL-50, AL-57). The spec says nothing about measuring phones, and
this plan cited no spec line, so nothing tied its tables to the requirements they bear on.
These are the ones:

| # | Requirement | Where |
|---|---|---|
| 1 | "Participation **MUST** be possible on a bare node"; "the no-helper path **MUST** stay exercised and real" | P1:478, P1:495 |
| 2 | Direct carriage is "**first-class, not a degraded mode**"; every cell's fallback "is always **D-self with P-none**, direct carriage, participant durability, and recipient-polls presence" | P2:696, P2:842 |
| 3 | "the protocol must never allow *invisible* loss"; a send with nobody connected, "the sender MUST treat it as not sent" | P2:714, TU:102 (true-up decision 21) |
| 4 | "Silence **MUST NOT** be rendered as currency"; a participant tracks time-since-last-heard "*locally*" | P2:1180 |
| 5 | Mobile wake is "**not a requirement of the design**"; a wake "must be able to carry nothing of substance" | P2:798-800 |
| 6 | A hot Group with fewer than 250 live members "**MUST** enforce periodic key-refreshing Updates" (Croft declares a 24 h cadence) | P2:2140, profile:136 |
| 7 | The clock rule, settled 2026-12-22: a node may use its own clock only as "a private input to the mechanics of exchange (leases, timeouts, freshness windows, retry); such uses MUST be few, declared on the profile, and able to affect only whether and when a node is heard, never the authority or validity of what it says" | P2:1860 (T7), P2:154 |

A measured number can change a default or a row of the profile sheet. It cannot remove any
of rows 1 to 7; that takes a spec proposal, through the spec-proposals plan.
Two words, so the tables are not misread against the profile (AL-57). The spec's deployment
modes are Mode 1, relay and meer, and Mode 2, direct peer-to-peer on a local network
(P2:946, P2:958); the profile declares Mode 1 for Croft (profile:133). MR.4's local
discovery and MR.5's room with no internet are Mode 2 conditions, and each table's heading
in `docs/PLATFORM-POSTURE.md` names the mode it was measured in and the plane it bears on
(carriage, durability or presence), so a reader does not take a Mode 2 figure for a
statement about the declared Mode 1 deployment. MR.9's close-out reads every table heading
for the two names. "Posture" in this plan is an Android
battery state of the probe (default, exempt, foreground service); the profile uses the
word for other dials (profile:59, profile:136), and no table here is a profile posture.
**The relay, stated** (AL-44, decided by the owner on 2026-12-22: "I think it's 2 but we stub
it for now and allow any folks for chat and integrating the authN part comes after"). The
relay is fallback carriage for chat: "When a direct path will not form (NAT, mobility, or
firewall), an **iroh relay** forwards the encrypted packets so carriage still succeeds"
(P2:702). This plan never treated the relay as a meeting point only, and it measures no
relayed path: every experiment here runs with the relay off (Verified Assumption 5; MR.4,
MR.5), so it has no direct-versus-relayed comparison of its own. What it does produce is
how often, and for what size of exchange, a direct path fails to form or to re-form on
these phones. Those figures are an input to the relay's byte budget, which the helpers
plan sets; they are not an input to a decision whether the relay carries, which is made.
The chat relay is a separate open listener or instance with a byte budget, stood up by its
own owner-authorized deploy step in the helpers plan; no task of this plan contacts it,
and none touches the production calling relay, which stays on enforce.

**Tasks.** Each states its fast variant (forced state or clock) and whether a real-time run is
needed (plan decision 38). Exact adb commands are confirmed against Android's documentation and on
both phones by discovery task D1 before any experiment uses one. Each task that needs a phone
carries its own device tag (the form is `[device: android x2]`), written bare in the task and
never in a code span: the device queue skips a tag
in a code span and reads one item per bullet (Verified Assumption 11). TESTBED claim and
`bash .claude/bin/device-queue.sh --have samsung` first (Delivery shape, items 4 and 8).

### Phase 0 — Discovery (no probe code)

These answer what the experiments below assume. Read-only; findings go into Verified Assumptions
and into `ops/RUNBOOK-real-constraints.md` when MR.Pd creates it.

- [ ] **D1 — PART ANSWERED 2026-12-22** (`ops/RUNBOOK-real-constraints.md`, § D1): the command
  table with the way back for each, the Samsung's idle constants, that a phone on the
  laptop's cable reports itself as charging, and that the Samsung's statistics are "since
  last charge". The Pixel's column is held outside every working tree (Open Question 34).
  STILL OWED: which battery-dump row kinds carry a date, a clock time or the build (before
  MR.Pf); the two hotspot facts (read from the settings screens with the owner); the exact
  trigger of the statistics reset. A correction to this task's own wording: `dumpsys
  batterystats --checkin` is NOT read-only (its help: "will write (and clear) the last old
  completed stats when they had been reset"); it was run once on each phone before that
  line was read; `-c` is the form to use.
  **D1: Which commands force each state, on these two phones?** [device: android x2]
  - **Answered by reading in Pass 3:** the documented commands for forced idle, the unplug
    simulation and app standby, each with the command that undoes it, and that connecting a
    charger ends Doze (Verified Assumptions 13 and 14). What is left is read on the two
    handsets themselves.
  - **Probe:** read Android's developer documentation for the standby-bucket and
    restricted-state commands, the command that makes a scheduled job run now, and
    `batterystats`; then run each command's own help on both phones (read-only invocations),
    and the commands of Verified Assumption 14, and record what each prints. Record also:
    whether a phone on a USB cable reports itself as charging, and what each phone's own idle
    report says about how long it waits before it dozes (the void rule's unbroken-stretch
    figure in MR.Pd is read against it); for every forcing command, the command that undoes it
    (these become the restore block of Delivery shape item 4); whether the system's battery
    statistics reset when the phone is charged, which MR.6 relies on and nobody has sourced;
    the format of the battery dump, which MR.Pf's filter and fixture are written against (the
    row kinds only, with a note of which kinds carry a date or a clock time and which name
    the build: a sample that names other apps is not copied into the repository); and,
    from each phone's own settings, whether the Pixel hosts a hotspot with mobile data off and
    whether the Samsung, with no SIM, hosts one at all (MR.5 depends on both). A hotspot's
    network name and password are never recorded.
  - **Success criteria:** a table of state → exact command → the command that undoes it →
    documentation URL → the output on the Samsung and on the Pixel, with the commands that are
    refused on a non-rooted user build marked as refused; one line each for the battery-reset
    rule and the two hotspot facts, each with its source or the screen it was read from. The
    Pixel's column is command output read from the owner's phone, which is neither a log nor
    a battery dump, so the answer to Open Question 15 does not plainly cover it: it is filled
    in the repository only after Open Question 34 is answered, and until then it is held
    outside every working tree. Output pasted for either phone has any clock time removed.
  - **Disposition:** `keep-as-fixture` (the table opens `ops/RUNBOOK-real-constraints.md`).
- [x] **D2 — ✅ ANSWERED 2026-12-22** (`ops/RUNBOOK-real-constraints.md`, § D2): the Samsung's
  row is written (Android 16, API 36, One UI 8.5; a freshly installed app is
  battery-optimized by default). The Pixel's row was read and is held outside every working
  tree, cited as "Pixel 9 Pro, row withheld", until Open Question 34 is answered.
  **D2: What exactly are the two phones?** [device: android x2]
  - **Probe:** `adb shell getprop` for Android release, API level, security patch and build; the
    One UI version on the Samsung; whether a freshly installed app is battery-optimized by
    default on each.
  - **Success criteria:** one row per phone, dated; every later table cites it. Cannot be
    answered by reading; it is read off each handset. The Pixel's row (its Android release, security
    patch and build) describes the owner's personal phone, and the answer to Open Question 15 (logs and
    battery statistics) does not plainly cover it, so it is not committed, and not written
    into a log header or a read-out entry, until Open Question 34 says what of it may be;
    until then the Pixel's row is cited as "Pixel 9 Pro, row withheld". A log header names a
    phone by its row's short name (`samsung`, `pixel`), never by release, patch level or
    build.
  - **Disposition:** `keep-as-fixture`.
- [ ] **D3: Can a process started by a job or an alarm load the shared library and bind a
  socket?**
  - **Probe:** read how the shared library reaches an Android module
    (`env/build-croft-ffi-android.sh:78-93` copies it into named modules' `jniLibs`;
    `Makefile:63-64` is the target; `android/social/build.gradle.kts:49-101` holds only the
    generated-Kotlin source directory and the JNA dependency), and Android's documentation on
    network access from a job and from an alarm receiver in each posture.
  - **Answered in part by reading in Pass 3:** how the library reaches a module is Verified
    Assumption 4. On the network, the documentation says that in Doze access is suspended
    outside the maintenance window, that an app the user has exempted from battery
    optimization "can use the network" in Doze, and gives no rule against a job or an alarm
    receiver opening a socket when the phone is not dozing (Verified Assumption 13). Nothing
    read says whether a process started that way can load a native library; no documentation
    is expected to. So the rest of this task is an observation, made as the first run of
    MR.Pc's device check: a forced job and a forced alarm, each in the default posture, once
    with the phone awake and once under forced idle, each line saying one of loaded and bound,
    library not loaded, or bind refused, with the error text.
  - **Success criteria:** yes or no per start source and posture, with the source or the log
    line. If no for every background start, MR.2 is measured from a foreground start only and
    says so.
  - **Disposition:** `throwaway` (reading, then one observation that MR.Pc keeps).
- [x] **D4 — ✅ READ 2026-12-22** (`ops/RUNBOOK-real-constraints.md`, § D4; the pages and quotes
  in `ops/real-constraints/D4-platform-rules-reading.md`). Items 2, 7, 9, 10 and 11 are
  answered by reading; what each changes is in the runbook's table. The three that change
  something outside this plan: a `dataSync` foreground service is limited to 6 hours in 24
  in the background at `targetSdk` 35 (delivery-engine M4.3, social-app A5a); Samsung's
  figures are about 3 days to sleeping and 16 to deep sleeping (MR.7, Open Question 3); and
  Rust's and tokio's timers read the clock that stops in deep sleep (spec-proposals M0.4,
  test-rig M1.2a). One UI's handling of force-stop stays unsourced and is measured by MR.Pa.
  **D4: Are the platform rules this plan quotes from sweep G true for these API levels?**
  - **Probe:** Pass 3 read Android's documentation for items 1 to 6 and 8; what it found is in
    Verified Assumptions 13 to 21. What is left of each, to read at the probe's `targetSdk` of
    35 and the two phones' API levels from D2:
    1. the periodic job's minimum interval: a minimum is enforced (Verified Assumption 19);
       the number is read on each phone by the probe and written in its log header;
    2. the foreground-service types: read (Verified Assumption 17). Left: whether `dataSync`
       has a daily time limit at `targetSdk` 35 (not on the page read);
    3. starting foreground work from the background: read, with its exemptions (Verified
       Assumption 16). Left: nothing to read; MR.Pb's device check observes the refusal in the
       default posture and the start with the exemption;
    4. the Jetpack scheduler: read, it uses the platform job scheduler (Verified Assumption
       19). Closed;
    5. the allow-while-idle alarm: read (Verified Assumption 15): at most once per nine
       minutes per app, and the inexact form needs no exact-alarm permission. The probe arms
       the inexact form only and declares no exact-alarm permission (agent decision 28).
       Closed for reading; the two pages' disagreement about a job started from that alarm in
       Doze is measured in MR.1's forced run;
    6. the boot receiver: read (Verified Assumption 18): delivered after the first unlock, the
       default storage unavailable before it. Closed;
    7. whether a force-stop cancels an app's jobs and alarms (the claim note's "do not
       force-stop" rests on it): not found in the pages read. If still unsourced, MR.Pa's
       device check measures it on the Samsung (arm, force-stop, wait past one alarm period,
       read the log);
    8. local-network service announcement and discovery from the background, and the
       permission it needs (MR.4): the page read names no permission and says nothing of the
       background (Verified Assumption 20). Left open; MR.4 measures;
    9. (added in Pass 3) how many days Samsung's own documentation says an unopened app waits
       before it is put to sleep, and before it is put into deep sleep. MR.7's length is this
       figure plus one day; if Samsung publishes none, the length is the owner's (Open
       Question 3);
    10. (added in Pass 3) which public calls tell an app that the device is in idle mode, that
        the screen is on, and that its background network is blocked. Every TICK line carries
        what these return (MR.Pa); without them a tick cannot tell a granted window from a
        process that happens to be running because the owner is using the phone.
    11. (added by the spec alignment pass, 2026-12-22, AL-4) which of Android's clocks the
        Rust core's timers read. Android has one clock that keeps counting while the phone
        sleeps and one that stops; the probe logs the first (the log format above). Which
        one a timer in the shared library reads decides whether a hold window or a retry
        interval advances while the phone sleeps. Not verified by any pass: the alignment
        report that raised it marks it unverified. Read from Android's documentation of the
        two clocks and from the Rust standard library's and the async runtime's
        documentation of what their timers read on Android. The answer is one line in the
        runbook, and it is handed to the spec-proposals plan's M0.4, because the settled
        clock rule requires each use of a node's own clock to be "declared on the profile"
        and a declared use that does not say which clock cannot be checked. If the reading
        does not settle it, MR.Pc's device check observes it: a timer armed before forced
        idle, read after.
  - **Success criteria:** each of the eleven confirmed with a URL, or corrected in § Grounding
    and in the task that relied on it, with the correction logged. A rule that cannot be
    sourced is marked unsourced and the experiment that needs it measures it instead.
  - **Disposition:** `throwaway` (reading only).

**Done when:** D1–D4 are answered in the runbook, and any answer that changes an experiment has
changed it here first, with a Review Log line.


### The probe app (ids MR.Pa–MR.Pd added in Pass 1, MR.Pe and MR.Pf in Pass 2; nothing is renamed)

Verified Assumption 1 is why these exist. The probe produces numbers, ships in no artifact, and
is removed in the close-out. It is throwaway, and it is still written test-first (Pass 3; the
earlier text exempted it as spike code): everything in it that decides what a log line says is
a pure Kotlin function with a unit test written and seen to fail first, and the Android
classes around those functions only read the system and call them. The Android classes
themselves have no unit test (that would need a new test dependency for code that is deleted
in weeks); each has a device check that names what a failure looks like. The two Python
scripts are written the same way, fixtures first. Each part keeps to three files, a test and
its fixture counting with the file they test as one unit.
Order: MR.Pa, MR.Pb, MR.Pe, MR.Pc, MR.Pd, MR.Pf. MR.Pf does not start until D1 has recorded the
dump's format: its allow-list is the owner's answer to Open Question 15 (the probe's own rows
and whole-device totals) spelled in the row kinds D1 found. It also follows MR.Pd, whose pulled
log gives it the start of the run. Nothing else waits for it except MR.6.

**The log format, version 1 (fixed here so that both sides are written against one text).**
One line per event, fields separated by a tab, the first field the line kind. `H` header, once
at the top of a file: format version, tick interval in milliseconds, probe commit, device row
id from D2, boot count, the platform's minimum job period as read on the phone, run id.
`S` start: source (one of `job`, `alarm`, `boot`, `launcher`), standby bucket, posture (one of
`default`, `exempt`, `fgs`). `T` tick. `E` stop, where the platform gives one. `L` one link
step (MR.Pc): step name, milliseconds taken, or the word `failed` and the reason. Every line
after the header also carries, in this order: milliseconds since boot on the clock that keeps
counting while the phone sleeps, wall time, battery percent, charging or not, device idle or
not, screen on or not (the last two as D4 item 10 names the calls; if no public call exists
the field holds `unknown`, never a guess). Wall time is what the phone writes, and no file
with a wall time in it is committed, from either phone (Open Question 15, answered
2026-12-21). What is committed is the run-relative copy MR.Pd's script writes, in which that
field holds `+` followed by the milliseconds since the start of the run; the script's
`--verify` refuses a file in which any line holds anything else there. The device row id is a
short name (`samsung`, `pixel`), never a release, patch level or build. Arming a run starts a new file. The golden file
`ops/real-constraints/fixtures/format-v1.golden.log` holds one line of each kind; the Kotlin
test asserts the probe writes exactly those lines from fixed inputs, and `summarize.py`'s
known answers include that same file, so a change on either side alone turns one of the two
red.

**The tick interval is 1000 milliseconds (judged in Pass 3; Pass 2 had "every few seconds").**
A window's length is known only to within one tick, and the shortest thing measured is the few
seconds an alarm receiver is allowed, so a tick of several seconds would be most of the answer.
At one second a ten-minute job writes about 600 lines. A process alive without pause would
write about 7 MB a day, which is why the foreground-service posture is held only in forced
runs of minutes and never in a real-time run (MR.1). The interval is in the header, so the
script reads it and assumes nothing. A tick is written only between a start and that start's
end: for a job until the platform's stop signal; for an alarm or boot receiver, which gets no
stop signal, for 60 seconds asked (the top of the session length in § Grounding), the table
reporting "ran N of 60 seconds asked". Ticks do not continue merely because the process is still alive; on the
owner's phone the process is alive whenever the phone is in use, and that is not a grant.
A job started by the probe runs until the platform stops it, so its window is the most the
platform allows, and the table labels it so.

- [ ] **MR.Pa The probe module installs beside both apps and logs every start.** A third
  dev-only module, `applicationId` `ing.croft.probe`. `LogLine.kt` is the pure line writer (no
  Android import). `Probe.kt` holds the Android side: a launcher screen that arms the wake
  sources, a periodic job, an inexact allow-while-idle alarm, a receiver for
  `ACTION_BOOT_COMPLETED`, and the file append. `targetSdk` is 35, the social module's own
  (Verified Assumption 2), because service-type rules depend on it. The lines are those of
  "The log format, version 1" above; wall time is always written on the phone and is never committed: the pulled log stays
  outside every working tree and its run-relative copy is what lands (Open Question 15,
  answered; MR.Pd). A line written at start cannot
  say how long the process was allowed to run: the window's length is the last tick minus the
  start, reported as a lower bound, one tick wide. A reboot leaves no line until the phone is
  next unlocked (Verified Assumption 18); it then shows as a `boot` start with a new boot
  count and a lower time since boot, and the script excludes the gap.
  **Test first, in three lettered parts, each ending green and committed.**
  *(i) The skeleton and the failing test.* The module skeleton, `LogLineTest.kt`, and the
  golden file written by hand from the format above, with a `LogLine` that returns an empty
  string so the test compiles. `./gradlew :probe:testDebugUnitTest` is run and seen to fail on
  an assertion, not on compilation; `./gradlew :app:testDebugUnitTest :social:testDebugUnitTest`
  is run and seen unchanged. The tests, each named for what it shows:
  the header written from fixed inputs equals the golden file's first line byte for byte; a
  start, a tick, a stop and a link step from fixed inputs each equal their golden line; the
  source and the posture are closed sets and their written words are exactly the seven above;
  a field holding a tab or a line break is refused with an exception and nothing is written
  (cases: a tab alone, a trailing line break, an empty string, which is allowed); battery
  percent 0 and 100 are written and -1 and 101 refused; a link step that failed writes the
  word `failed` and its reason and no number. Each fails against the empty writer, and each
  expected line was typed by hand into the golden file, not produced by the code.
  *(ii) `LogLine.kt`* until those tests pass, then one hand mutation each, on the committed
  green state, of the field order, the range check and the separator check, each seen to turn
  a test red and restored with `git checkout HEAD -- <file>` after `git status --porcelain
  <file>` prints nothing.
  *(iii) `Probe.kt` and the `README.md` line.* The Android side, which reads the system and
  calls `LogLine`. A write that fails (storage full, file missing) is shown on the launcher
  screen in words and written to logcat at warning level under the tag `croft-probe`; it is
  never swallowed. Starts and stops also go to logcat at info level under that tag; ticks do
  not. The launcher screen shows, each read from the system when the screen opens and not
  remembered from a tap: which sources are armed, the posture, the number of lines in the
  current file and its last line.
  **Call chain:** the operating system's scheduler → job service / alarm receiver / boot
  receiver in `Probe.kt` → `LogLine` → a file in the app's own storage → `adb` read-out.
  **Wiring check:** on the Samsung, (1) the command D1 confirmed for making a job run now adds
  an `S` line whose source is `job`, followed by ticks one second apart and an `E` line; fails
  if the pulled file has no new `S` line, or one with another source; (2) opening the launcher
  adds an `S` line whose source is `launcher`; (3) after a reboot and an unlock there is an `S`
  line whose source is `boot` with a boot count one higher; (4) the pulled file's first line has
  the seven header fields in the format's order, with this build's commit (it is the first
  real file `summarize.py` is given in MR.Pd, and a refusal there reopens this task); (5) if D4 item 7 is still unsourced:
  arm, force-stop, wait ten minutes (past the nine-minute alarm floor), and record whether any
  line appeared.
  **Depends on:** D1, D2, D4.
  **Write-set:** part (i): the module skeleton, one atomic unit (`android/settings.gradle.kts`,
  `android/probe/build.gradle.kts` with its `android/probe/gradle.lockfile` as the social
  module locks its own, `android/probe/src/main/AndroidManifest.xml`);
  `android/probe/src/test/java/ing/croft/probe/LogLineTest.kt` with
  `ops/real-constraints/fixtures/format-v1.golden.log`; a first
  `android/probe/src/main/java/ing/croft/probe/LogLine.kt`. Part (ii): `LogLine.kt`. Part
  (iii): `android/probe/src/main/java/ing/croft/probe/Probe.kt`; `README.md` (one line beside
  the `android/social` description); `ops/JOURNAL.md` with the device check's note.
  **Risks:** a new module breaks `make gate` or the calling app's build (part (i) runs the
  other two modules' tests for that reason); the probe's own logging holds the phone awake and
  inflates what it measures (the writer takes no wake lock of its own and the entry says so;
  one short append a second while a window is open is the cost, and the table says the figure
  includes it); a process killed mid-write leaves a truncated last line, which `summarize.py`
  must count and skip, not crash on (MR.Pd's fixture has one).
  **Done when:** *Behavioural:* both phones carry the probe beside the two apps, and a forced
  job, a forced alarm and a reboot each leave the lines the format says. *Verification:*
  `make gate` green under the pinned toolchain with `LogLineTest` among the tests it ran (read
  the gradle report for the probe module; a module with no tests is also green); then the
  wiring check's five steps on the Samsung with the log pulled and read. No log is committed by
  this task: a pulled log lands only as its run-relative copy, which MR.Pd's script writes,
  so until MR.Pd exists the pulled logs of both phones stay outside every working tree.
  **Validation:** moderate. **Disposition:** `throwaway` at close-out. [device: android x2]
- [ ] **MR.Pb The three postures.** The probe can be put into each posture MR.1 names: default;
  battery-optimization exemption requested through the system's own screen; a foreground service
  of type `dataSync` (Verified Assumption 17; a `shortService` ends after about three minutes
  and cannot be held). Every line records the posture, and the posture is what the system
  reports at the moment the line is written, never which button was last tapped.
  **Test first.** The decision is a pure function in `Posture.kt`, taking two facts (is the
  app on the system's exemption list; is the probe's foreground service running) and returning
  the posture word; `PostureTest.kt` is written first and seen to fail against a function that
  always returns `default`. The four cases are all of them: neither is `default`; exempt only
  is `exempt`; service running, exempt or not, is `fgs`. The test that pins the rule the
  croft repository keeps relearning: exemption granted, then withdrawn, gives `default` again
  (the function has no memory to get this wrong, and the test fails the day someone adds one).
  **Call chain:** launcher screen in `Probe.kt` → the system's exemption screen, or the
  foreground service's start → `Posture` reading the system → `LogLine`.
  **Wiring check:** on the Samsung, each posture is entered from the launcher and the next line
  records it, and the system's own battery screen agrees with the line. Then the two checks
  that can catch a probe reporting its own optimism: the exemption is withdrawn in the
  system's settings without opening the probe, a job is forced, and its `S` line must say
  `default`; and, in the default posture with the probe in the background, a forced job tries
  to start the foreground service and the line records the platform's refusal by its exception
  name (Verified Assumption 16 predicts one; a start that succeeds is a finding and corrects
  that assumption).
  **Depends on:** MR.Pa, D4.
  **Write-set:** `android/probe/src/main/java/ing/croft/probe/Posture.kt` with
  `android/probe/src/test/java/ing/croft/probe/PostureTest.kt`;
  `android/probe/src/main/java/ing/croft/probe/Probe.kt`;
  `android/probe/src/main/AndroidManifest.xml`.
  **Risks:** a foreground service the platform refuses to start from the background (now
  expected in the default posture, and recorded); an exemption left granted after the run (the
  journal entry and the rollback list it).
  **Done when:** *Behavioural:* a person can put either phone into each of the three postures
  and see which one it is in, and a posture taken away behind the probe's back is reported as
  gone. *Verification:* `make gate` green with `PostureTest` in the probe module's report; the
  three postures entered and read back on the Samsung, and the two refusal checks above.
  **Validation:** moderate. **Disposition:** `throwaway`. [device: android=samsung]
- [ ] **MR.Pc Link timing from a granted window.** When a start source fires, the probe times
  each step of: start the link, add the saved peer, wait for the peer, send one sealed-size
  artifact and receive one, shut down. The listening probe, in the foreground, sends back each
  artifact it receives, so "receive one" is the echo of the one sent. Both probes use one
  fixed 32-byte group id and a signing key each makes at first launch (`GossipLink::start`
  needs all three, Verified Assumption 22); the saved peer is the listening probe's dial card,
  typed or scanned once from its launcher screen.
  **An exchange counts only when it was seen.** A send into an empty swarm reports success
  (Verified Assumption 8), so a step time is never taken from the send returning. If the wait
  for the peer returns false the line says `wait_for_peer failed nobody-came` and the run of
  steps stops there; if no echo arrives within the timeout the line says `echo failed
  timeout`. A start that did not complete is counted as not completed and gives no time.
  **Test first.** `LinkTimingTest.kt` is written before `LinkTiming.kt`, on the JVM, with two
  real links in one process as the social module's `GossipWiringTest` does: (1) with a
  listener that echoes, the six `L` lines are written in order, each with a number, and the
  echoed bytes equal the bytes sent; (2) with no listener, the lines end at `wait_for_peer
  failed nobody-came` and there is no send line at all; (3) with a listener that receives and
  does not echo, the last line is `echo failed timeout`. Case (2) is the one a stub passes
  wrongly: a timing wrapper that records the send's return writes six numbers there. Each is
  seen red against a `LinkTiming` that writes nothing.
  **Call chain:** job or alarm in `Probe.kt` → `LinkTiming.kt` → generated Kotlin `GossipLink`
  → `ffi/src/link.rs` `start` (:91), `add_peer` (:139), `wait_for_peer` (:183), `broadcast_sealed`
  (:197), `next_artifact` (:214), `shutdown` (:233) → `ports/transport-iroh`.
  **Wiring check:** with the second phone's probe in the foreground on the same Wi-Fi, a forced
  job on the first leaves six `L` lines with numbers, and the second phone's log shows the
  artifact arriving and its echo leaving. Then with the second phone's probe force-stopped, the
  same forced job leaves `wait_for_peer failed nobody-came` and no later step. The first run
  of this check also answers D3: forced job and forced alarm, awake and under forced idle,
  each recording loaded and bound, library not loaded, or bind refused.
  **Depends on:** MR.Pa, MR.Pe (without it the probe has no `libcroft_ffi.so` on a phone and
  this part's wiring check fails with an unsatisfied-link error, while `make gate` stays green
  because JVM tests load the host library), D3. If D3 answers no for every background start,
  this part times a foreground start only and MR.2 says so.
  **Write-set:** `android/probe/src/main/java/ing/croft/probe/LinkTiming.kt` with
  `android/probe/src/test/java/ing/croft/probe/LinkTimingTest.kt`;
  `android/probe/src/main/java/ing/croft/probe/Probe.kt`; `android/probe/build.gradle.kts`
  (the `jna.library.path` test property the social module sets at its line 64, so the JVM test
  finds the desktop library).
  **Risks:** the peer's port changes whenever its process restarts (Verified Assumption 5), so
  "a saved peer" means a peer whose process has stayed up since the address was saved; the entry
  states that. No change is made to `ports/transport-iroh` or `ffi` in this plan. The JVM test
  proves the timing code and the generated bindings on the laptop; it says nothing about the
  phone's library, which is MR.Pe's and this task's device check.
  **Done when:** *Behavioural:* one forced start yields the time of every step, or says which
  step failed and why. *Verification:* `make gate` green with `LinkTimingTest` in the probe
  module's report; one forced start on each phone with the other listening, and one with the
  other stopped.
  **Validation:** moderate. **Disposition:** `throwaway`. [device: android x2]
- [ ] **MR.Pd The runbook, and the arithmetic checked before it is trusted.**
  `ops/RUNBOOK-real-constraints.md` opens with D1's command table and D2's device rows and holds
  one dated entry per run. `ops/real-constraints/summarize.py` (standard library only) turns
  wake logs into every figure a table prints: windows per day, window length (the lower bound
  from TICK lines), bucket over time, for two logs the overlap and the hours to first overlap,
  MR.2's step times, and MR.6's drain from the log's own battery-level column. It also decides
  what counts: it splits a run at every boot line and every charging interval, leaves those
  hours out, prints the VALID hours beside `n` on every figure, skips and counts a truncated
  line, and refuses a log whose header names a format version it does not know. A real-time
  run with fewer than half its planned hours valid is VOID: its entry is written and marked
  void, and it is rerun; silence in a log is never read as "the OS granted nothing" unless
  lines on either side show the phone was up and unplugged. Each read-out records in the
  entry, from adb: boot count, battery level, and both phones' clocks against the laptop's
  (and the build fingerprint, for the Samsung; for the Pixel none, until Open Question 34
  is answered). The clocks are recorded as differences in milliseconds, and an entry gives
  the date of a run and never the time of day it was armed or read out, for either phone: a
  start time in the entry would turn every run-relative time back into a clock time.
  *The void rule, judged in Pass 3.* "Half the planned hours" is a convention, not a measured
  number, and it is kept as one: it only decides between "rerun" and "report", and every
  figure prints its valid hours whatever the rule says. Three things it did not say are now
  fixed. (1) For a figure made from two logs the hours that count are those valid on BOTH
  phones at once, so a pair is void under 24 joint hours of 48, however long each phone ran
  alone. (2) Planned hours are given on the command line (`--planned-hours`), are the number
  written in the claim and the journal before arming, and the entry records the command.
  (3) Hours alone do not make a run usable: a phone dozes only after it has been left alone
  for a while and its windows thin out over time (Verified Assumption 13), so 24 valid hours
  in twenty pieces never reach the state being measured. The script prints the longest
  unbroken valid stretch beside every figure, and a run whose longest stretch is shorter than
  the wait-before-doze D1 reads from that phone is void for every Doze figure. If D1 cannot
  read that wait, the stretch is printed and no threshold is applied, and the table says so. The same holds for
  the Pixel while Open Question 34 is open: its wait is part of D1's Pixel column, a threshold
  on the command line would publish it, so none is given and the table says so.
  The Pixel is charged at night, so its valid hours lean to the daytime: the script prints
  valid hours in four six-hour bands of the day, a rate is printed per valid hour and never
  multiplied up to "per day" unless every band has valid hours, and a table says which bands
  are missing. The bands need the time of day, which no committed file holds (Open Question 15,
  answered). They are computed from the pulled log at the moment its run-relative copy is
  written: the four totals are printed then and kept in the entry, marked as the one figure a
  reader cannot recompute from the committed copy, and the same command run on the copy
  prints "bands: not in a run-relative log" in their place.
  *What is committed is a run-relative copy (Open Question 15, answered 2026-12-21; both
  phones, agent decision 35).* `--relative-times <pulled log> [<second pulled log>] --out
  <directory>` writes a copy of each log in which every wall time is replaced by `+` and its
  distance in milliseconds from the start of the run, and nothing else on a line is changed.
  The milliseconds since boot stay as written: they count from the phone's last start, are
  not a time of day, and the rules that split a run read them. The start of the run is the
  first line of the log. For the two logs of one run it is the earlier of the two first
  lines after the recorded clock difference is applied, and both copies count from it, so the
  overlap is computed from the two copies with no clock difference left to apply. A cut-off
  last line is left out of the copy and reported, because a line cut inside its time field
  could hold part of a clock time. `--verify <file>` is the check at staging: it exits
  non-zero, naming the line, unless the file is a probe log in which every line's wall-time
  field is run-relative. Given one copy and one pulled log as a pair, the script refuses.
  *Refusals and what the script says while it works.* To standard error, one line for every
  stretch it leaves out, with the reason (charging, reboot, clock went backwards) and its
  length, and one for every line skipped. It exits non-zero, naming file and line and printing
  no figure, on: an unknown format version; a missing header; an empty file; a malformed line
  anywhere but last (a cut-off line can only be the last one; anywhere else it is damage);
  two logs whose headers name different format versions; a real-time run given no planned
  hours; and its own known answers failing, which it checks at the start of every run.
  *Reruns and disagreement:* a rerun adds a new dated table and never replaces an earlier one;
  each table says which run is current for the test-rig plan's M1.2c; two runs that disagree
  get a line in the runbook saying so, and both stay.
  **Call chain:** `adb` read-out to a directory outside every working tree →
  `summarize.py --relative-times` → the run-relative copy, passed through `--verify` and
  committed under `ops/real-constraints/logs/` → `summarize.py` → the row pasted into
  `docs/PLATFORM-POSTURE.md`.
  **Test first.** The fixtures come before the script. `known-answers.log` is written by hand,
  each case a small log with its answer worked on paper and typed into the case's header; the
  answers never come from running the script. `summarize.py` starts as a file that reads the
  cases and prints nothing, `--self-check` is run and every case is seen to fail by name, and
  the script is then written one case at a time, committing at each green. The cases, with
  their edges:
  (a) *Windows.* Ticks 1000 ms apart are one window; a gap of exactly two tick intervals is
  still one window; two intervals and one millisecond is two windows. A start with no tick is
  a window of length zero and is counted. The golden file from MR.Pa is one of the inputs.
  (b) *Overlap of two logs.* Two windows that touch end to start overlap by zero; overlapping
  by one tick gives one tick; one inside the other gives the shorter; windows that never meet
  give zero and "no overlap in N joint valid hours", not a number of hours to first overlap.
  One case overlaps only after the recorded difference between the two phones' clocks is
  applied, and is disjoint without it.
  (c) *Valid hours.* A charging stretch is left out from its first charging line to the first
  line not charging; a window that charging interrupts is cut at that line; a `boot` start
  splits the run; time since boot going backwards with no `boot` line also splits it. A quiet
  stretch with the phone up and unplugged on both sides counts as valid hours with nothing
  granted; a quiet stretch that ends at a reboot does not count.
  (d) *The void rule.* Planned 48: exactly 24.0 valid hours is not void; 24 hours less one
  tick is void; for a pair, each phone 30 hours valid and 23 of them together is void. A run
  whose longest unbroken stretch is one tick under the given wait-before-doze is void for
  Doze figures, and one at exactly the wait is not.
  (e) *Damage.* A cut-off last line is skipped and "1 line skipped" printed; the same cut-off
  line in the middle is a refusal with its line number; an unknown version, a missing header
  and an empty file are each a refusal with a non-zero exit.
  (f) *Step times.* Ten completed exchanges give the middle value, the least and the most for
  each step; a start that ended at `nobody-came` or `timeout` is counted under "not
  completed" and adds no time; ten starts none completed print "0 of 10 completed" and no
  time.
  (g) *Drain.* 80 percent falling to 74 over six valid hours is 1.0 percent an hour; a
  charging stretch in the middle is left out and the jump across it is not counted as
  negative drain; a 20-minute bin with fewer than 20 valid minutes is dropped and counted.
  (h) *Coverage and intrusion.* Valid hours fall in the right six-hour bands, with a stretch
  that crosses a band edge split at the edge; a `launcher` start after the first line of a
  real-time run is reported as "probe opened at hour N" beside every figure.
  (i) *Run-relative copies (added when Open Question 15 was answered).* Every figure but the
  bands computed from the copy of a known-answer log equals the figure from the log itself;
  for the pair of case (b) that overlaps only after the clock difference is applied, the two
  copies overlap by the same amount with none applied; a copy holds no wall time on any
  line, the first line, the last line and the line after a `boot` start included; a cut-off
  last line is absent from the copy; `--verify` passes a copy, refuses a pulled log, and
  refuses a copy into which one wall time has been typed back on one line in the middle,
  naming that line; a pair of one copy and one pulled log is refused.
  **Mutation step, before this task is called done.** On the committed green state, by hand,
  one at a time: the void comparison changed from "fewer than" to "at most"; the charging
  exclusion removed; the window gap changed from two intervals to three; the overlap's
  earlier-end and later-start swapped; the clock difference not applied; an unknown version
  accepted; a cut-off line counted as a window; joint valid hours replaced by the smaller of
  the two phones' own; the wall time of the line after a `boot` start left unconverted in
  the copy; `--verify` changed to pass a line whose wall-time field does not begin with `+`.
  Each must turn a named case red. Restore with `git checkout HEAD --
  ops/real-constraints/summarize.py` only after `git status --porcelain` on that file shows
  the one mutation and nothing else, and run the whole self-check after each restore. A
  mutant that stays green is either shown equivalent in the Execution Log or gets a case.
  **Wiring check:** the entry point is the command a read-out runs,
  `python3 ops/real-constraints/summarize.py <log> [<second log>] [--planned-hours N]`, and it
  runs the known answers itself before it reads the log. The check has two halves, both
  watched: with the fixture file intact the command prints figures for MR.Pa's pulled Samsung
  log; with one answer in the fixture file changed by hand it prints no figure for that same
  log and exits non-zero. (Editing a fixture line proves the comparison is made; it is the
  mutation step, not this, that proves the rules.) The staging check is watched the same way,
  through the runbook's read-out step that runs it: the run-relative copy of MR.Pa's pulled
  Samsung log passes `--verify`, and the pulled log itself, given to `--verify`, is refused.
  **Depends on:** MR.Pa, MR.Pb, MR.Pc (the line kinds; a later change to the format, as in
  MR.4, raises the format version, adds a golden line and a case here, in one commit before
  the commit that uses it).
  **Write-set:** `ops/RUNBOOK-real-constraints.md` (with `ops/JOURNAL.md`);
  `ops/real-constraints/summarize.py`; `ops/real-constraints/fixtures/known-answers.log` (all
  cases in one file).
  **Risks:** a wrong overlap figure becomes the answer to "does no-helper exchange work with
  both apps in the background" (reworded by the spec alignment pass, AL-50);
  clock difference between the two phones shifts the overlap (each read-out records both phones'
  clocks against the laptop's and the entry states the difference).
  A wall time left in a committed file is publication in a public repository and cannot be
  taken back, and nothing mechanical stops a `git add` of a pulled log (no commit hook,
  Verified Assumption 22): the protection is that a pulled log never sits inside a working
  tree and that `--verify` is run on every log about to be staged, stated as that and no
  more. An entry that gave the time of day a run started would undo the copy, which is why
  entries give dates only.
  **Done when:** *Behavioural:* any table row can be recomputed from a committed log by one
  command, and that command refuses to print anything when its own arithmetic is broken.
  *Verification:* every case seen red and then green; the mutation list run and written up;
  both halves of the wiring check watched, and `--verify` seen to pass a copy and refuse a
  pulled log; `grep` for the run's date and for a colon-separated time in the first copy of
  each phone finds nothing; the entry holds the command and its whole output,
  and running the command again on a clean checkout and comparing with `diff` shows no
  difference.
  **Validation:** narrow. **Disposition:** `keep-as-fixture` (the runbook, the script and the
  logs stay; they are how a number is re-derived later, which is also why every log's header
  names the probe commit: the probe's source is deleted at close-out).
- [ ] **MR.Pe The shared library reaches the probe (added in Pass 2).** The cross-compile
  script copies `libcroft_ffi.so` into two named modules only, and the ignore rule names the
  module path (Verified Assumption 4). The probe is added to both, and takes the JNA dependency
  and the generated-Kotlin source directory the social module uses.
  **Call chain:** `make ffi-android` (`Makefile:63-64`) → `env/build-croft-ffi-android.sh`
  module loop (:88) → `android/probe/src/main/jniLibs/<abi>/libcroft_ffi.so` → loaded by JNA in
  the probe's process on the phone.
  **Seen failing first.** Before the script is touched, the probe is installed on the Samsung
  with the launcher's one call into the library in place, and the launcher is seen to show
  the unsatisfied-link error in words (the red state; `make gate` is green throughout, which
  is why the gate cannot be this task's proof). Then the script and the ignore rule change.
  **Wiring check:** on the Samsung, the probe's launcher screen shows the result of one call
  into the library (the link's address card) and not an unsatisfied-link error;
  `git status --porcelain` after `make ffi-android` prints no line for any `.so`; the sizes of
  the calling app's and the social app's copies, printed by the script, are the same before
  and after the change.
  **Depends on:** MR.Pa.
  **Write-set:** `env/build-croft-ffi-android.sh`; `.gitignore`; `android/probe/build.gradle.kts`
  with `android/probe/gradle.lockfile` (one unit: the JNA dependency the social module already
  pins, the source directory, and the lock).
  **Risks:** the script also serves the two real apps, so its loop is extended, not rewritten,
  and the calling app's and social app's copies are compared by size before and after; a
  22 MB library committed by accident if the ignore row is wrong (the wiring check's `git
  status`). Both edits are reverted at close-out.
  **Done when:** *Behavioural:* the probe on a phone can call the shared library.
  *Verification:* `make gate` green; `make ffi-android`, install, and the launcher's line read
  on the Samsung.
  **Validation:** moderate. **Disposition:** `throwaway` at close-out. [device: android=samsung]
- [ ] **MR.Pf Only a filtered extract of the battery statistics is ever committed (added in
  Pass 2; its allow-list is the owner's answer to Open Question 15).** croft is a public repository
  (`gh repo view CroftCommunity/croft --json visibility` → `PUBLIC`, 2026-12-21). A raw system
  battery dump describes the whole phone, not the probe, and the Pixel is the owner's personal
  phone. `ops/real-constraints/extract_battery.py` (standard library only) reads a raw dump
  held outside every repository and writes only the rows the owner's answer allows: the
  probe app's own rows and whole-device totals, with any time given as its distance from the
  start of the run. The rule is the same for the Samsung's dump and the Pixel's. The raw
  dump is never committed and is deleted after the entry's figures are confirmed.
  **This task does not start until D1 has recorded the dump's row kinds.** Open Question 15
  is answered (2026-12-21): what may be kept is the probe app's own rows and whole-device
  totals, times relative to the start of the run, and never the raw dump. The allow-list is
  that answer spelled in D1's row kinds and nothing wider. A row kind goes on the list as a
  probe row (kept only when the row's package is exactly `ing.croft.probe`) or as a
  whole-device total (a kind that by D1's record carries figures for the whole phone and
  names no app, account or network). A kind D1 cannot place in one of the two is left off
  the list; if MR.6 turns out to need it, that is a question for the owner, not a third
  class decided here.
  **The filter keeps what is named and drops everything else.** It is an allow-list of row
  kinds, each kept only when the row belongs to the probe; a row of a kind it does not know
  is dropped and counted, never passed through. It refuses, with a non-zero exit and no
  output file, a dump whose header it does not recognise, and a dump in which it found no row
  for the probe (an empty extract would pass any "no other app" test). A row of an allowed
  kind that names another package, or holds an account-like or network-name-like string, is
  dropped and counted. A row that names the build, the device or its patch level is neither
  a probe row nor a total and is dropped; the dump's header is read to recognise the dump
  and is not copied. No date and no clock time reaches the extract: where a kept row's kind
  carries one, it is rewritten as the distance from the start of the run, which the script
  reads from the first line of the run's pulled wake log (a file outside every working tree,
  so the start never appears on a command line or in an entry); a kept row in which a date
  or a clock time is still found after that is dropped and counted.
  **Test first.** The fixture dump is written by hand from the row kinds D1 recorded, with
  invented package names, and its header states the exact set of lines the extract must
  contain. `--self-check` is seen to fail against a script that writes nothing, and the
  filter is then written. The fixture's rows, each there to catch one wrong filter: rows for
  other packages; a package whose name only begins with the probe's (`ing.croft.probe2`) and
  one that only ends with it (`xing.croft.probe`); a row of a kind not on the list that
  mentions the probe's name; a row of an allowed kind with an account-like and a
  network-name-like string in a free-text field, which is dropped; a whole-device total,
  which is kept; a row of a total kind that names a network, which is dropped; a probe row
  holding a clock time, which comes out with the time as a distance from the fixture's
  stated run start; a probe row holding a date in a field its kind's rule does not rewrite,
  which is dropped; a row naming a build, which is dropped. The comparison is of sets: the
  output's lines equal the stated set, no line more and none missing. A second fixture file
  is not needed: `--verify` is checked against the expected extract (passes), the fixture
  dump (refused), and the expected extract with one clock time typed into one line
  (refused, naming the line). Mutations run by hand on the committed green state, each to
  turn the check red: the exact-name match loosened to "starts with", then to "contains";
  the unknown kind passed through; the empty-extract refusal removed; the total-kind row
  that names a network kept; the date-and-time check taken out of `--verify`.
  **Call chain:** `adb` read-out to a directory outside every working tree →
  `extract_battery.py` → the extract committed under `ops/real-constraints/logs/` →
  `summarize.py` → MR.6's table.
  **Wiring check:** the mechanism that runs this is the runbook's read-out step, so that is
  what is watched. The step is: run `extract_battery.py <raw dump> <pulled wake log>
  <extract>`, which runs its known answers first; then run `extract_battery.py --verify
  <file>` on every extract about to be staged under `ops/real-constraints/logs/`, which exits
  non-zero if any line is not an allowed row or holds a date or a clock time (every wake log
  about to be staged is passed through `summarize.py --verify`, which refuses a file that is
  not a probe log or that holds a wall time, MR.Pd); then read the first real extract of
  each phone line by line; only then `git add` by name.
  Watched twice through that step, on the Samsung's dump: a real extract passes `--verify`;
  and the raw dump itself, given to `--verify`, is refused. Nothing mechanical stops a `git
  add` of a file that skipped this step (the repository has no commit hook, Verified
  Assumption 22, and a check in CI would run after the push, which in a public repository is
  after publication). The protection is that a raw dump never sits inside a working tree, and
  it is stated as that and no more.
  **Depends on:** D1 (the dump's row kinds, and which of them carry a time or name the
  build); MR.Pd (the pulled wake log that gives the start of the run). Open Question 15 is
  answered and fixes what may be kept.
  **Write-set:** `ops/real-constraints/extract_battery.py`,
  `ops/real-constraints/fixtures/battery-dump-known-answer.txt`,
  `ops/RUNBOOK-real-constraints.md` (the read-out step that names where the raw dump sits and
  when it is deleted).
  **Risks:** a filter written against a guessed format passes its own fixture and leaks on the
  real dump, so the fixture is written from D1's recorded format and the first real extract is
  read line by line by the session before it is staged; a clock time written in a form the
  check does not know passes it, so D1 records every form the dump uses and the first
  extract of each phone is read in full; the extract may lack what MR.6 needs,
  in which case MR.6 reports drain from the probe's own battery-level column only and says so.
  **Done when:** *Behavioural:* an extract holds only the probe's own rows and whole-device
  totals, with no date and no clock time in it, and a file that holds anything else is
  refused at the read-out step before it is staged.
  *Verification:* the self-check seen red and then green; the six mutations run and written
  up; `--verify` seen to pass an extract and refuse a raw dump; the first staged extract of
  each phone read in full; `git log --diff-filter=A --name-only -- ops/real-constraints/logs/` lists exactly
  the files the runbook's entries name.
  **Validation:** narrow. **Disposition:** `keep-as-fixture`.


### The experiments

- [x] **MR.0 — ✅ RUN 2026-12-22** (entry: `ops/RUNBOOK-s2-two-device-sealed-chat.md`, "The owner's baseline"). Step 1 green
  with one group; step 2 outcome (a), which fails TU:102 and P2:714 and is owed by
  delivery-engine M1.4a; step 3 as expected. *Delivered differently from the spec below:* the
  owner witnessed the first attempt and its result and then handed the buttons to the session,
  so the clean run and steps 2 and 3 were driven over adb and reported, not seen in the
  owner's hands; the codes were carried by the session (669 and 917 characters cannot be
  typed); the first attempt failed and is not fully explained; and the run found that a
  second group on a phone silently breaks the first (delivery-engine M1.12 on hardware).
  Verified Assumption 8 (the sender is shown nothing) held.
  **The owner sees what works today (owner decision of 2026-12-21: "b", alongside the
  experiments; nothing waits on it).** The owner has not personally seen the current app send
  and receive; the S2 runbook's rungs 1–6 were run by sessions on 2026-09-08/09 and not since.
  With the owner holding both phones on one Wi-Fi, in this order:
  (1) *Works.* Found a group on one phone, pair by the typed codes, send each way and see each
      line arrive (the runbook's rungs 3 to 5).
  (2) *A message lost.* The receiving phone's app is force-stopped, the action the runbook's own
     rung 6 uses (`adb shell am force-stop ing.croft.social`, run by the session, or the owner
     uses the phone's own "Force stop"). Not the screen turned off, which leaves the process
     running, and not the phone powered down, which is a different event. The owner sends from
     the other phone. One of three things is then on the sender's screen, and the entry records
     which: (a) the line appears with nothing saying it did not arrive, which is what the code
     read predicts (Verified Assumption 8); (b) the line appears and a notice says the send
     failed; (c) the line does not appear. Outcome (a) is not a neutral limit (spec alignment
     pass, 2026-12-22, AL-14). With the only other member stopped the sender has nobody
     connected, and true-up decision 21 settles that case: "swarm empty: accepted, zero
     neighbours, nothing left the device, and the sender MUST treat it as not sent", with
     the check it asks of croft, "is state 3 surfaced to the user or only logged?" (TU:102).
     So the entry records outcome (a) as failing TU:102 and "the protocol must never allow
     *invisible* loss" (P2:714), and names this step as that decision's croft check, run on
     hardware. The fix is the delivery-engine plan's M1.4a.
  (3) *Not found again.* The stopped app is opened. The message from step 2 has not arrived and
     does not arrive, and the two phones exchange nothing until the codes are exchanged again.
     The runbook calls this "expected, and not a defect" (line 275); the entry keeps that word
     and records it as a known limit of today's app.
  *Output:* a dated, owner-witnessed entry in the S2 runbook; `Verified (rung A, two named
  phones, witnessed)` for what works, and the two known limits recorded as the baseline the
  delivery engine is measured against. Of the two, only step (3) is a limit in the plain
  sense; step (2), if it ends in outcome (a), is recorded as a spec requirement today's app
  does not meet (TU:102, P2:714), in those words (AL-14).
  (The numbered steps are written `(1)`, not `1.`, so the device queue reads this task as one
  item.) [device: android x2]
  **Call chain:** the owner's thumbs → `SocialActivity` → `SocialSurface.pairWith`
  (`SocialSurface.kt:147`) and `send` (:85) → `GossipLink.broadcastSealed` (`ffi/src/link.rs:197`)
  → the far phone's `pumpFor` (`SocialSurface.kt:188`). No code changes.
  **Wiring check:** the delivery-engine plan's first release run on two phones (M2.6) names
  this entry as its "before" (checked in Pass 3: that plan's M2.6b says its "before" is "the
  real-constraints plan's MR.0 baseline entry"; if it no longer does when this task starts,
  the entry is unconnected and that is a defect to raise, not to work around). The check on
  the run itself, which can fail: each of the three steps has its expected screen written in
  the entry BEFORE the owner arrives (the counts `peers=` and `timeline=` on both phones after
  each step, as the runbook records them), and the entry records what was seen beside what
  was expected; step (2) is not "seen" unless the receiving phone's `timeline=` count is read
  after step (3) and has not risen.
  **What is written down as it happens.** The session keeps `adb logcat` for
  `ing.croft.social` running to a file outside the repository for the length of the visit,
  so that outcome (b) or (c) can be traced afterwards; the file is never committed (a logcat file is not a filtered extract; Open Question 15,
  answered) and the entry quotes only the lines of `ing.croft.social` that explain an
  outcome, each with its clock time replaced by its distance from the start of the visit.
  The entry gives the date of the visit and no time of day.
  **Depends on:** the owner's time; a claim on both phones. Nothing in this plan. It may
  run before the parent is ACCEPTED (Open Question 1, answered).
  **Write-set:** `ops/RUNBOOK-s2-two-device-sealed-chat.md`.
  **How the build gets on the phones:** before the owner arrives the session reads what social
  build each phone carries. If either differs from `main`, the social app (only
  `ing.croft.social`; never the calling app) is uninstalled and installed fresh on both. That
  wipes the social app's groups on those phones, which are test data from September; the entry
  says so. "A fresh pairing" therefore means founding a new group, inviting and accepting, not
  re-entering an old code, and the owner's part is estimated at forty minutes, unmeasured.
  **Risks:** a result that differs from the 2026-09-08/09 record, or outcome (b) or (c) in step
  2, is written as found, and then the status lines in croft `README.md` and `CLAUDE.md` move
  in the same commit (the runbook's own rule, line 332), and Verified Assumption 8 is
  corrected.
  **Done when:** *Behavioural:* the owner has seen, on phones in their own hands, a message
  arrive each way, a message lost with no warning, and two phones that cannot find each other
  after a restart. *Verification:* the dated entry exists under the runbook's rungs, names both
  phones and the build commit, says which of outcomes (a), (b), (c) was seen, and quotes the
  owner's confirmation; if the outcome was (a), the entry holds the line "fails TU:102
  (true-up decision 21) and P2:714; owed by delivery-engine M1.4a" (AL-14).
  **Validation:** moderate (a person exercises the real app). **Disposition:** `keep-as-fixture`.
- [ ] **MR.1 Wake budget per posture.** Default; battery-optimization exemption granted; a
  foreground service (type `dataSync`, never location; a `shortService` is tried once, started
  from a forced job and from a forced alarm, to record whether the start is allowed and that
  it ends near three minutes). Samsung and Pixel. Fast: forced idle and forced standby bucket
  give worst-case numbers for all three postures. Real time: one run of 24 hours, which holds
  ONE posture, the battery exemption (agent decision 27: MR.3's 48 hours already give the
  default posture its real-time figure, so this run gives a second posture one; the
  foreground-service posture is never run in real time). *Output:* windows per valid hour,
  window length, bucket over time → the test rig's wake model (test-rig M1.2c); the posture
  setting's honest strings.
  [device: android x2]
  *The forced runs, in order, each a file of its own:* for each posture on each phone, the
  restore block; the unplug simulation; a forced job awake; forced idle, then a forced job
  and the wait for one allow-while-idle alarm (at least nine minutes, Verified Assumption 15);
  the alarm starting a job under forced idle, which the documentation's two pages disagree
  about; each forced standby bucket D1 confirmed, with a forced job; the restore block. At
  least five starts per cell, the count printed.
  **Call chain:** OS scheduler → `Probe.kt` start sources → wake log → `summarize.py` → a table
  under `docs/PLATFORM-POSTURE.md` § Android.
  **Wiring check:** the table's figures recompute from the committed logs (`summarize.py` on the
  run's files); the table is cited by test-rig M1.2c (the part that takes MR.1's and MR.3's
  numbers in; M1.1 only defines the model's shape) as the source of its wake model's default
  parameters.
  **Depends on:** MR.Pa, MR.Pb, MR.Pd; D1 (forced idle and forced bucket). The real-time run
  needs the Pixel for 24 hours with the exemption granted (Open Question 2), and every log,
  from either phone, forced or real-time, is committed only as its run-relative copy (Open
  Question 15, answered; MR.Pd). The Pixel's rows cite its device row as withheld until Open
  Question 34 is answered.
  **Write-set:** `docs/PLATFORM-POSTURE.md` (with the `CHANGELOG.md` line if this is the first
  table), `ops/RUNBOOK-real-constraints.md` (with `ops/JOURNAL.md`),
  `ops/real-constraints/logs/` (one file per phone per run; an atomic unit with the entry).
  **Risks:** a phone on the cable is charging and does not doze, so real-time runs are off the
  cable and forced runs use the unplug simulation D1 confirmed; the Pixel is in daily use, which
  is realistic but not repeatable, and the entry says which hours it was in a pocket; a forced
  state is a worst case and is labelled so, never averaged with real time, and is undone by the
  restore block (Delivery shape item 4) whether or not the run finished. The Pixel will be
  charged during a real-time run; those hours are excluded and the valid hours printed (MR.Pd).
  MR.3 later yields a second real-time windows-per-day figure for the same phones: both tables
  stay, and each says which is current for test-rig M1.2c.
  **Done when:** *Behavioural:* for each of three postures on each phone, the plan can say how
  many windows the OS granted and how long each was in the forced worst case; for the
  exemption posture, the same over 24 real hours; and says plainly that the other two
  postures have no real-time figure here (the default posture's comes from MR.3).
  *Verification:* the entry holds each command and its whole output, the table row is that
  output's line, and rerunning the command on the committed logs and comparing with `diff`
  shows no difference; `n`, valid hours, longest unbroken stretch and the device row from D2
  are stated; a run the script marks void is in the entry as void and not in the table.
  **Validation:** broad (real devices, real time). **Disposition:** `keep-as-fixture`.
- [ ] **MR.2 Connect and sync inside one window.** Cold iroh endpoint from a granted window,
  connect to a saved peer, pull a small range, disconnect. Fully fast. *Output:* wall time per
  step; whether it fits a maintenance window or a job → the offer-session shape (M1.3).
  [device: android x2]
  *Stand-in, stated:* no range pull exists in today's code (Verified Assumption 6), so "pull a
  small range" is one sealed-size artifact sent and one received. The entry says so, and
  delivery-engine M1.13 re-times the real pull when it exists.
  *What these numbers are to the spec, stated* (spec alignment pass, 2026-12-22, from the
  session's read of Part 2). The spec lists a measurement it calls "***Load-bearing,
  unearned***": "Per-commit and fan-out cost at hot-N = 500 / 1000 / 2000, on representative
  hardware" (P2:2621-2623). Its own record of what has been measured ends "the figures are on
  **loopback, not representative hardware at hot-N = 500+**" (P2:2625). This plan's phone
  measurements (this task's step times, and MR.4's and MR.5's exchanges) are the first
  numbers at hardware scale that bear on that measurement: real iroh between two real
  phones. They are at a very small group size, two endpoints, and they time a link and one
  artifact, not a commit or a fan-out. So the tables say exactly that: "first hardware-scale
  figures for P2:2623; N = 2; does not earn the measurement", in the table's own heading
  line, and MR.9 hands the tables to the spec-proposals plan as an input to that entry and
  not as its result.
  **Call chain:** as MR.Pc.
  **Wiring check:** the step times in the table recompute from the committed log; the table is
  cited by delivery-engine M1.3 where it sizes the offer session.
  **Depends on:** MR.Pc, D3, MR.Pd. Each phone's log is committed as its
  run-relative copy (Open Question 15, answered); the step times are durations and the copy
  leaves them as they are.
  **Write-set:** `docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md` (with
  `ops/JOURNAL.md`), `ops/real-constraints/logs/`.
  **Risks:** a first bind after a cold process start includes library loading; both the cold and
  the warm figure are recorded. The listening phone must be awake, so this measures one side's
  cost, not a meeting of two sleeping phones (that is MR.3). A start that found nobody is a
  result, not a time: it is printed as "not completed" with its reason, and "fits in a window"
  is claimed only from completed exchanges (MR.Pc).
  **Done when:** *Behavioural:* the plan can say whether bind, connect, exchange and shutdown fit
  inside one granted window in each posture, on each phone, where "fits" means the sum of the
  step times is shorter than the window MR.1 measured for that posture and start source, both
  numbers printed side by side. *Verification:* the entry's command and whole output,
  reproduced with `diff` from the committed log; at least ten COMPLETED exchanges per posture
  per phone, with the count of starts not completed beside it; a posture with fewer than ten
  completed is reported as "not established", not as a time. The table's heading line holds
  the words "first hardware-scale figures for P2:2623; N = 2; does not earn the measurement"
  (`grep -n 'P2:2623' docs/PLATFORM-POSTURE.md` finds it).
  **Validation:** broad. **Disposition:** `keep-as-fixture`.
- [ ] **MR.3 How often two phones are awake together.** Both backgrounded 48 h, windows logged on
  each, overlap computed; variant with one phone foreground. No fast variant: this is the OS's own
  timing. Bluetooth as a wake is a note only. *Output:* P(both awake) per posture pair, expected
  hours to first overlap → whether no-helper exchange works with both apps in the background,
  or only with one in the foreground. Reworded by the spec alignment pass (2026-12-22, AL-50)
  from "whether phone-to-phone with no helper is a product posture or a demo": the no-helper
  path is not this measurement's to keep or drop. "The no-helper path **MUST** stay exercised
  and real" (P1:495) and every cell's fallback "is always **D-self with P-none**" (P2:842).
  The figure can change the product default (what the app does first when helpers are
  available), which is the owner's, and a row of the profile; removing the path would be a
  spec proposal.
  *Clocks, stated* (same pass, minor item 26): the read-out compares both phones' clocks
  with the laptop's (MR.Pd), in the analysis only, to line the two logs up. No code under
  test reads that comparison and no decision about standing, order or validity rests on
  it, so the clock rule (requirement 7) is not engaged; every other time in this plan is
  one device's own clock.
  *One window, one pair, stated:* a 48-hour run holds one posture on each phone, so it measures
  one posture pair. Three postures on two phones, plus the foreground variant, is more runs
  than the one window Open Question 2 asks for. The pair measured in real time is default on
  both phones (no exemption, no foreground service), because that is the case that answers
  "with no special permission". Every other pair, and the foreground variant, is reported as
  "not run in real time", with MR.1's forced worst case beside it, unless the owner offers more
  windows (Open Question 2).
  [device: android x2]
  **Call chain:** as MR.1, on both phones at once; `summarize.py` computes the overlap from the
  two logs.
  **Wiring check:** the overlap figure recomputes from the two committed logs; the figure is
  cited by the parent's proxies table (the row "real phones' on/off patterns").
  **Depends on:** MR.Pa, MR.Pb, MR.Pd; MR.1's forced runs done first so a broken probe is not
  found 48 hours in. The Pixel for 48 hours (Open Question 2). Both logs are committed
  as run-relative copies that count from one start (Open Question 15, answered; MR.Pd), and
  the overlap is recomputed from the two copies.
  **Write-set:** `docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md` (with
  `ops/JOURNAL.md`), `ops/real-constraints/logs/`.
  **Risks:** one run is one sample of two particular phones in one house; the row says `n = 1`
  and the parent's proxies table already says the test environment does not mirror real people.
  The two phones' clocks differ; the read-out records the difference. Another session opening
  the probe or using the Samsung changes its bucket, and any adb use puts it on a cable, which
  charges it; so the claim is held for the whole 48 hours (Delivery shape item 4, Open Question
  3) and any charging the log shows is excluded all the same. An interrupted run is not a
  finding: fewer than 24 hours valid on both phones at once voids it, and so does a longest
  unbroken stretch shorter than the wait-before-doze D1 read (MR.Pd). Nothing enforces the
  claim on another session; what the log does is show the breach (a `launcher` start, a
  charging line) so that it is reported beside the figure and not hidden in it.
  **Done when:** *Behavioural:* the plan can state, for the default pair, how often both phones
  were awake together and how long until the first time, over how many joint valid hours and
  in which bands of the day; and says plainly which pairs were not run. "No overlap in N
  joint valid hours" is a complete answer. *Verification:* the entry's command (with
  `--planned-hours 48`) and whole output, reproduced with `diff` from the two committed logs;
  joint valid hours, longest unbroken stretch, band coverage and `n = 1` printed.
  **Validation:** broad. **Disposition:** `keep-as-fixture`.
- [ ] **MR.4 Finding the peer again.** Reboot, Wi-Fi roam, DHCP change; reconnect from a saved
  address with relay off; NSD availability and behaviour in the background. Fully fast.
  *Output:* which discovery works backgrounded → M2.1; the address-change timing → test-rig
  M1.2c, which cites this task for it.
  [device: android x2]
  *First step, which decides the bound:* restart the social app on the Samsung and compare its
  address card (`GossipLink::dial_card`, `ffi/src/link.rs:117`) before and after. Verified
  Assumption 5 infers the port changes; this observes it.
  *Bound, stated, if the first step confirms it:* today's transport binds no fixed port, so
  after a reboot or an app restart the saved address of that phone is stale whatever the OS
  does. This task then measures, with today's code, the cases where the listening process stays up
  (Wi-Fi roam, DHCP change on either side), and measures local-network service announcement and
  discovery with the platform's own API from the probe, foreground and background. The
  table names the mechanism measured (spec alignment pass, 2026-12-22, minor item 24): it is
  Android's own announcement API, not the spec's realization of local discovery, which is
  the `iroh-mdns-address-lookup` crate (P2:904) and which the true-up lists under "Not
  realized" (TU:96). A row here says what the platform allows an app to announce and find
  in the background; it does not say the spec's mechanism works on these phones, and the
  delivery-engine plan's M2.1, which cites "as MR.4 found it", is told so in the table's
  first line. Reconnecting
  after a reboot is recorded as "not measurable until M2.1's stable port" and handed to M2.1.
  If the first step finds the port unchanged, the bound falls away, reboot reconnection is
  measured here, and agent decision 10 is withdrawn in the same commit.
  **Call chain:** `Probe.kt` (announce and discover through the platform API; reconnect through
  `LinkTiming.kt`) → wake log → table.
  **Wiring check:** the table is cited by delivery-engine M2.1, which already lists MR.4 as a
  gate, and by test-rig M1.2c for the address-change event's default timing.
  **Depends on:** MR.Pa, MR.Pc, MR.Pd; D1, D3. Each phone's log is committed as its
  run-relative copy (Open Question 15, answered). Addresses are part of what this task observes: the entry records
  whether an address or port changed and never the address itself, for either phone.
  **Test first, for the code this task adds.** The announce and discover lines are a new line
  kind, so before `Probe.kt` changes: a golden line and a `LogLineTest` case for it (seen
  red), the format version raised, and a `summarize.py` case that reads it, in one commit.
  That commit's write-set is `LogLine.kt` with its test and golden file, and `summarize.py`
  with `known-answers.log`. The platform calls themselves have a device check only.
  **Write-set:** `android/probe/src/main/java/ing/croft/probe/Probe.kt`,
  `docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md` (with its log and
  `ops/JOURNAL.md`, one unit).
  **Risks:** local-network announcement may need a permission the probe must declare (D4 item
  8 reads which), and a
  permission the social app would have to justify later (the manifest's own comment refuses
  unjustified ones); the entry records exactly what was declared and why. A home router that
  never changes a lease makes "DHCP change" a forced renewal, and the entry says how it was
  forced.
  **Done when:** *Behavioural:* the plan can say which way of finding a peer again works with
  the app in the background on each phone, and which is impossible today for a reason in our own
  code. *Verification:* a dated table with one row per event per phone, at least three trials
  per row with the count stated, each row saying found or not found and after how long, taken
  from log lines the entry cites; the first step's before-and-after port comparison is in the
  entry as "changed" or "unchanged"; a discovery that reports a peer is counted as found only
  if a link step to the address it gave then completes (a name on a list is not a peer
  reached).
  **Validation:** broad. **Disposition:** `keep-as-fixture`.
- [ ] **MR.5 The room with no internet.** One phone as hotspot, mobile data off, relay disabled;
  direct connect; address change on hand-off. Fully fast. *Output:* → M4's hotspot rung
  (delivery-engine M4.8).
  [device: android x2]
  *Which phone hosts, stated:* the plan had said the hotspot is the Pixel's because the Samsung
  has no SIM, and also asked what happens "when the hotspot moves to the other phone". Both
  cannot hold, and neither rests on a source. D1 reads from each phone whether the Pixel hosts
  with mobile data off and whether the SIM-less Samsung hosts at all. If only one phone can
  host, the hand-off is recorded as "not measurable with these two phones" and the address
  change is observed the one way left: the host turns its hotspot off and on and the client
  rejoins.
  **Call chain:** the existing social app, unchanged: `SocialSurface.pairWith` (:147) over the
  hotspot's network → `GossipLink.start` (`ffi/src/link.rs:91`) with relay disabled
  (`transport.rs:191`).
  **Wiring check:** the table is cited by delivery-engine M4.8, which already lists MR.5 as a
  gate. (The test rig's address-change event takes its timing from MR.4, not from here; the
  earlier claim that it cites MR.5 was wrong.)
  **Depends on:** a claim on both phones; D1. No probe code. The Pixel (Open Question 2). The
  entry describes a run on the owner's phone and is neither a log nor a battery dump, so
  the answer to Open Question 15 does not plainly cover it: it lands after Open Question 34,
  item (f). It gives no time of day, and it never
  holds the hotspot's name or password, an address, or a screenshot of a settings screen.
  **Write-set:** `docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md` (with
  `ops/JOURNAL.md`).
  **Risks:** some phones isolate hotspot clients from the host or from each other; with two
  phones only host-to-client is tested, and client-to-client is recorded as not tested. Turning
  mobile data off on the owner's personal phone is journalled and restored.
  **Done when:** *Behavioural:* the plan can say whether two phones with no internet and no
  relay exchange a message over one phone's hotspot, and what happens to the address when the
  network is torn down and rejoined (and when the hotspot moves to the other phone, if D1 finds
  both can host). *Verification:* a dated entry with the screens' own counts
  (`peers=`, `timeline=`) from both phones, as the S2 runbook records them, read before and
  after each send. A message counts as exchanged only when the receiving phone's `timeline=`
  rose by one and shows the line; the sender's own screen is not evidence (Verified
  Assumption 8). The entry also records that mobile data was off and Wi-Fi internet absent,
  each read from the phone and not assumed: with them on, a pass proves nothing about a room
  with no internet.
  **Validation:** broad. **Disposition:** `keep-as-fixture`.
- [ ] **MR.6 Battery cost per posture** over MR.3's 48 h: named wake-lock stats, drain per
  20-minute window. *Output:* drain for the posture that run held (MR.3 measures one pair) →
  decision 6 item 4; the posture setting. Other postures are reported as not run.
  [device: android x2]
  **Call chain:** the probe's own battery-level column → `summarize.py` → table; and the
  system's battery statistics (the command D1 confirmed) → a raw dump held outside every
  repository → `extract_battery.py` (MR.Pf) → the committed extract → `summarize.py`.
  **Wiring check:** the drain figures recompute from the committed log and the committed
  extract; the table is cited by delivery-engine M4.3 (which confirms MR.1 and MR.6 on the
  built app). The test-rig plan's tracing sink (MH.8, its D7) reads MR.1 and MR.3 only and does
  not cite this table; nothing here claims it does.
  **Depends on:** MR.3's run (same 48 hours); D1; MR.Pf. Open Question 15 is answered:
  from both phones the run-relative log and the filtered extract are what land.
  **Write-set:** `docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md`,
  `ops/real-constraints/logs/`.
  **Risks:** if the system's battery statistics reset when the phone is charged (unsourced; D1
  reads it), the system's figures are usable only for a phone that was never charged during the
  run. That can be arranged for the Samsung and not for the Pixel, the owner's daily phone, so
  the Pixel's drain comes from the probe's own battery-level column over its uncharged hours
  and is labelled so. The probe's cost is not the future app's cost, and the row is labelled as
  the cost of waking, not of the product. A raw dump describes every app on the phone and
  croft is public, which is why only MR.Pf's extract is ever committed (Open Question 15,
  answered).
  **Done when:** *Behavioural:* the plan can state the drain for the measured posture over the
  same valid hours the overlap was measured, labelled as the whole phone's drain with the
  probe installed (no run without the probe is planned, so the probe's own share is not
  claimed). *Verification:* the entry's command and whole
  output, reproduced with `diff` from the committed log and extract; every file under
  `ops/real-constraints/logs/` passes `extract_battery.py --verify` or is read by
  `summarize.py` as a probe log; `git log --diff-filter=A --name-only --
  ops/real-constraints/logs/` lists exactly the files the entries name (the two sets
  compared, not their sizes).
  **Validation:** broad. **Disposition:** `keep-as-fixture`.
- [ ] **MR.7 OEM app-sleeping.** Forced restricted state first; then the app unopened on the
  Samsung, once, for the number of days D4 item 9 reads from Samsung's documentation plus one
  (or the number the owner gives under Open Question 3 if Samsung publishes none; the number
  is written here before the run starts and is the run's planned hours). Whether a date change moves usage-based ranking or
  Samsung's sleeping-apps is unknown and is itself measured here. *Output:* → the honest posture
  notice.
  [device: android=samsung]
  **Call chain:** as MR.1; the probe is installed, armed, and then not opened.
  **Wiring check:** the finding is cited by the social-app plan where it writes the posture
  notice (its task A5a gates on MR's numbers), and it answers the parent's open question 14.
  **Depends on:** MR.Pa, MR.Pb, MR.Pd; D1 (the restricted-state command); D4 item 9; MR.1
  done first.
  **Write-set:** `docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md` (with
  `ops/JOURNAL.md`), `ops/real-constraints/logs/`.
  **How the sleep is seen, since the probe cannot report its own silence.** Three readings,
  taken at read-out before the probe is opened: the last line in the log and how long ago it
  was; what the phone's own settings list under sleeping and deep-sleeping apps; and the
  standby bucket adb reports. Then the probe is opened and the first line after says whether
  the job and the alarm were still armed. A log that simply stops is "slept" only if the
  settings list agrees; if the phone was rebooted or flat, the log's boot count and battery
  column say so and the run is void.
  **Risks:** the Samsung is the standing test phone for every repository. Whether it is held
  exclusively for those days, or shared with other sessions whose adb use charges it and
  changes its screen-on time (those hours then logged and reported, the result labelled
  "phone in shared use"), is Open Question 3; the claim is held for the duration either way
  (Delivery shape item 4). The date change runs last, only under an exclusive claim, is
  journalled before it is made, and is undone by the restore block with the phone's automatic
  time restored; if the Samsung cannot be had exclusively, the date-change variant is recorded
  as not run.
  **Done when:** *Behavioural:* the plan can say what the Samsung does to an app nobody opens,
  after how long, what state the app is in when next opened, and whether changing the date
  hurries it. *Verification:* dated table, the log's run-relative copy committed, parent open question 14 answered
  in one sentence.
  **Validation:** broad. **Disposition:** `keep-as-fixture`.
- [x] **MR.8 — ✅ DONE 2026-12-22** (`docs/PLATFORM-POSTURE.md`, "What iOS grants an app with no
  server and no push"; the full reading with every quote is
  `docs/PLATFORM-POSTURE-ios-reading-2026-12-22.md`). The three options are stated with what
  each cannot do; each claim carries its page and quoted words; the Bluetooth sentence says
  it is not a presence source of the spec; nothing is tagged as a design decision or as
  measured. *Delivered:* the reading was done by a research agent from Apple's pages (94
  quotes checked by script against the fetched text) and the section's quotes were checked
  by script against that reading; the session did not re-open each Apple page. Not found,
  and said so in the section: how often a refresh is granted, and whether one runs after a
  force-quit (the likely source page no longer serves its transcript). Several Bluetooth
  statements exist only on Apple archive pages of 2013 and 2017, marked as such.
  **MR.8 iOS, by reading.** No iPhone is registered. Background refresh and processing
  budgets, silent-push limits, local network, Bluetooth with state restoration. *Output:* the
  plan states the iOS options honestly (foreground-only exchange plus opportunistic sync;
  Bluetooth proximity; a content-free wake hint as a declared helper). Rung C.
  No device.
  *Two corrections from the spec alignment pass (2026-12-22).* (i) Minor item 25: Bluetooth
  proximity is not one of the spec's four presence sources (P-none, P-gossip, P-meer,
  P-push; P2:776-782) and not one of its helper roles, a set the spec closes (P2:107). The
  paragraph may describe it as something iOS offers; adopting it would be a spec proposal
  through the spec-proposals plan, and the paragraph says so beside it. (ii) AL-54: the tag
  on this task's sentences is not `Design`. Each is anchored to the page it quotes, as the
  spec does for Apple's push guidance (P2:804), or marked `[confirm]` where the sentence
  could not be found.
  **Call chain:** none; reading Apple's developer documentation and sweep G's iOS section.
  **Wiring check:** the iOS paragraph is cited by the parent's proxies table row for iOS and by
  the helpers plan ("MR.8 states what iOS grants").
  **Depends on:** nothing.
  **Write-set:** `docs/PLATFORM-POSTURE.md`.
  **Risks:** documentation states policy, not behaviour; every sentence is tagged as
  anchored to its source (rung C), never `Design` (which in A.9 is "a design decision the
  part commits to", P2:31; corrected by the spec alignment pass, AL-54), and none is written
  as measured. The iOS section already there (from line 34) is extended, not
  rewritten, and the promise above it (owner decision, 2026-08-11) is untouched.
  **Done when:** *Behavioural:* a reader can see which three iOS options exist for an app with
  no server and no push, and what each cannot do. *Verification:* each claim in the new
  paragraph carries its source URL and the words quoted from it, so a reader can open the
  page and find the sentence; a claim whose sentence cannot be found is removed or marked
  unsourced; no sentence in the paragraph says "measured" or gives a number without its
  source; `grep -n 'Design' docs/PLATFORM-POSTURE.md` finds no line in the new paragraph;
  the Bluetooth sentence carries the words "not a presence source of the spec (P2:776-782)".
  **Validation:** narrow. **Disposition:** `keep-as-fixture`.

Moved out by the owner's answer (b), 2026-12-21: push as a measured helper goes to M5.5; the
multi-day hold stays after the queue exists (M4.5).

- [ ] **MR.9 Close-out (added in Pass 1; always last).** Outcome summary at the top of this
  file; Status line; the probe module removed (`android/probe/`, its `settings.gradle.kts` line
  and its `README.md` line) in its own pull request; `ing.croft.probe` uninstalled from both
  phones and every changed setting restored and journalled; the worktree removed; deferred work
  listed (reboot reconnection, handed to M2.1; hotspot client-to-client; the posture pairs
  not run in real time; anything a run could not reach); the probe rows removed again from
  `env/build-croft-ffi-android.sh` and `.gitignore`; every log pulled and its recompute
  confirmed BEFORE the probe is uninstalled; the parent's family table has this plan's State cell updated (a discovery pull
  request, since the parent lives there); and Discoveries, each answering "which pass should
  have caught this?".
  Added by the spec alignment pass (2026-12-22). (i) AL-51: the spec states some platform
  facts as given, "a backgrounded mobile OS forbids a live connection and only a push can
  wake the app" (P2:782) and "the OS drops it from the swarm" (P2:798), and MR.1 tests
  exactly those; this plan's own reading already has jobs and alarms waking an app with no
  push. So the close-out reads every Measured row against P2:776-804, and any row that
  contradicts a sentence there is filed through the spec-proposals plan (its M0.1 to M0.4)
  with the row and the sentence side by side. Such a filing changes the spec's wording and
  never the rule that wake is "**not a requirement of the design**" (P2:798). (ii) AL-50: no
  result of this plan retires the no-helper path (§ Grounding's table, rows 1 and 2); the
  Outcome summary says what the numbers change, a default or a profile row, in those
  terms. (iii) The hardware-scale tables (MR.2, MR.4, MR.5) are handed to the
  spec-proposals plan as an input to the spec's unearned measurement at P2:2621-2625,
  labelled N = 2. (iv) Every table heading is read for its mode and plane names (AL-57),
  and D4 item 11's answer is confirmed handed to M0.4 (AL-4). (v) AL-44, decided by the
  owner on 2026-12-22: the relay is fallback carriage for chat when a direct path will
  not form (P2:702; § Grounding, "The relay, stated"). The counts this plan records of a
  direct path not forming or not re-forming (MR.2's starts not completed, MR.4's rows "not
  found", MR.5's failures), with the artifact sizes beside them, are handed to the helpers
  plan as an input to the relay's byte budget. They are not offered as evidence for or
  against carrying.
  **Depends on:** MR.0–MR.8. **Done when, for the alignment additions:** the Outcome summary
  has a line "Measured rows against P2:776-804:" followed by either "none contradicts" or
  the list of rows filed, each with its spec-proposals entry; and a line "Handed to the
  helpers plan for the relay's byte budget:" followed by the rows handed over, or "none
  recorded". **Write-set:** this plan; the probe's removal as one unit (the
  module directory, its `settings.gradle.kts` line, its rows in
  `env/build-croft-ffi-android.sh` and `.gitignore`); `README.md`. **Done when:** *Behavioural:* `main` carries the numbers and their logs and no
  probe code. *Verification:* `make gate` green after the removal; before the removal commit,
  every committed log is run through `summarize.py` once more and its output compared with
  `diff` against its entry (after the removal the probe's source is gone and a mismatch can
  no longer be traced); `git grep -l 'ing.croft.probe'` lists only this plan, sibling plans,
  `ops/RUNBOOK-real-constraints.md`, `ops/JOURNAL.md`, `CHANGELOG.md` and files under
  `ops/real-constraints/`, and nothing under `android/`, `env/` or `.gitignore`;
  `adb shell pm list packages ing.croft.probe` prints nothing on either phone; the restore
  block's last run is in the journal.
  **Call chain:** none (removal). **Wiring check:** `android/settings.gradle.kts` no longer
  includes the module and `./gradlew projects` lists two. **Validation:** moderate (the gate,
  then both phones read). **Disposition:** not applicable (it removes the throwaway parts).

**Exit.** A dated table per experiment in `docs/PLATFORM-POSTURE.md`, each row `Measured (rung A
on the named device; n = runs and valid hours stated)`, MR.8 anchored to its sources (rung
C; not `Design`, AL-54); each table's heading names its mode and plane, and the
hardware-scale tables carry "first hardware-scale figures for P2:2623; N = 2; does not earn
the measurement"; the wake
model's parameters handed to the test-rig plan's M1.2c, and the address-change timing from MR.4
to the same part.

## Open Questions

Owner-owned, to be walked by the main session one per message:

1. **ANSWERED 2026-12-21 (was BLOCKING) — May any of this start before the parent plan is
   ACCEPTED?** The owner was given three options (everything waits; looking may start and
   building waits, meaning the witnessed run of today's app and the phone measurements that need
   no new probe app; or looking and spec drafting may start) and answered *"12"*, the second.
   Read into this plan: MR.0 (the owner-witnessed run of today's app) and the tasks that only read or only look at the phones as they are (D1, D2, D4, MR.8, and the part of D3 that is reading) may start before the parent is ACCEPTED. The probe app (MR.Pa to MR.Pf), the part of D3 that needs probe code, and every measurement that depends on a probe part wait on ACCEPTED. Open Question 15, answered the same day, governs
   anything read from the phones, MR.0's entry included.
2. **PHASE-GATED (MR.1 real time, MR.3, MR.5, MR.6) — Will the owner lend the Pixel for
   unattended runs of up to 48 hours, with a probe app installed, a battery exemption granted
   and removed, and mobile data switched off for the hotspot test?** Rationale: the Pixel is the
   owner's personal phone, borrowed per run, and MR.3 cannot be done with one phone.
   Recommendation: yes for one 48-hour window chosen by the owner; if not, MR.3 and MR.6 are
   recorded as not run and how often two backgrounded phones meet with no helper stays
   unmeasured (reworded by the spec alignment pass, AL-50: the path itself is not in question).
   Added in Pass 2, the same question made honest: (a) the Pixel will be charged in 48 hours,
   so "unattended and off the cable" was never achievable; charging hours are excluded and the
   valid hours reported; (b) one window measures one posture pair (default on both phones);
   every other pair is reported as not run unless the owner offers more windows, and how many
   is the owner's to say; (c) the phone may take an OS update or reboot in the window, which
   the log shows and the figures exclude.
   Added in Pass 3: (d) MR.1's real-time run is a second window on the Pixel, 24 hours with
   the battery exemption granted for that day (agent decision 27); if the owner offers only
   the one 48-hour window, MR.1's real-time run is done on the Samsung alone and the Pixel's
   cell says not run; (e) the Pixel's nights on the charger are left out, so its figures
   describe its days, and the table says which parts of the day they cover.
3. **PHASE-GATED (MR.1 real time, MR.3, MR.6, MR.7) — For how long may the Samsung be held
   out of every other repository's use?** Rewritten in Pass 2. It is the standing test phone
   for every repository, and any other session's adb use puts it on a cable, which charges it
   and ends what these runs measure. The earlier recommendation ("other use does not open the
   probe") missed that. Three things to decide: (a) MR.3 and MR.6 need it untouched for 48
   hours; (b) MR.7 needs "several days" unopened, either exclusive (clean, and blocks the
   session-state plan's phone phase and every other device check for those days) or shared
   (other sessions keep using it, their hours are logged, and the result is labelled "phone in
   shared use"); (c) MR.7's date-change variant needs an exclusive hour or is not run.
   Recommendation: exclusive for the 48 hours; shared for MR.7's several days; the date change
   in one exclusive hour at the end.
   Added in Pass 3: (d) "several days" has no number yet. D4 item 9 reads Samsung's own figure
   for when an unopened app is put to sleep; MR.7 runs that long plus a day. If Samsung
   publishes no figure, how many days the phone may be given is the owner's to say, and MR.7
   does not start without it.
4. **ADVISORY — Is one 48-hour sample enough to call phone-to-phone with no helper "a product
   posture or a demo"?** Rationale: `n = 1` on two phones in one house. Recommendation: treat
   the result as the direction and repeat once after the queue exists (M4.5 already holds
   real days).
   Narrowed by the spec alignment pass (2026-12-22, AL-50). "Or a demo" is not on offer: the
   no-helper path stays whatever the sample says (P1:478, P1:495, P2:696, P2:842). The
   question that is yours reads: is one 48-hour sample enough to set the product default,
   meaning what the app does first when helpers are available, and to say whether
   no-helper exchange works with both apps in the background or only with one in the
   foreground? The recommendation is unchanged.
5. **ADVISORY — Sibling plans cite line ranges of `docs/PLATFORM-POSTURE.md` that this plan's
   tables will move.** Not an owner decision; the delivery-engine and helpers plans should cite
   that file by section heading. (The other half of this item, that no sibling cited MR.0's
   baseline, was settled in the cross-plan re-check: delivery-engine M2.6 is the reader.)

15. **ANSWERED 2026-12-21 (was BLOCKING) — What may this plan publish about the owner's
    personal phone?** The main session put this to the owner as walk item P1-9, in a table of
    the four items then left, each with its recommendation (here: the filtered extract, and
    run-relative times) and the offer to accept all as recommended. The owner answered
    *"Accept all as recommended"* (as typed, the message ends with a stray double-quote
    mark). The main session's reading, as the ledger records it: only a filtered extract (the
    probe app's own rows and whole-device totals), with times relative to the start of the
    run; never the raw battery dump; the same rule applied to the Samsung's dumps by agent
    decision.
    Read into this plan, for both phones: (a) battery statistics are committed only as
    MR.Pf's extract, which keeps the probe's own rows and whole-device totals, drops every
    other row (a row naming the build included), holds no date and no clock time, and is
    checked by `--verify` before it is staged; a raw dump is never inside a working tree.
    (b) and (e) A wake log, from a real-time run or a forced one, is committed only as the
    run-relative copy MR.Pd's script writes; the pulled log with its wall times stays outside
    every working tree; `summarize.py --verify` refuses a log that holds a wall time. A
    logcat file is never committed, and a line quoted from one has its clock time replaced.
    An entry gives the date of a run and never the time of day it started, since that would
    undo the copy. The four six-hour band totals are published as computed figures. What the
    answer does not plainly cover (items (c), (d), (f) and (g) below: they are neither a log
    nor a battery dump) is Open Question 34, and stays withheld until that is answered.
    The agent's own readings in applying this are decision 35, open to override.
    *The question as it stood, kept for the record (before anything read from the Pixel was
    committed: the Pixel's part of D1, D2, MR.1, MR.2, MR.4 and MR.5, and all of MR.Pf, MR.3
    and MR.6).* Added in Pass 2
    (lens A, graded BLOCKER; re-checked: croft is a public repository, and the plan said "the
    raw dump is committed"). Two kinds of data are at stake. (a) The system's battery dump
    describes the whole phone: a reviewer states it lists every installed app and its activity
    and commonly account or network names (the content is not verified here; D1 records the
    format). (b) The probe's own wake log carries wall-clock times, battery level and charging
    state for 48 hours, which is the owner's day. Until answered, the plan commits nothing from
    the Pixel, and commits no raw battery dump from either phone (agent decision 20). Options
    for the owner: for (a), a filtered extract holding only the probe's rows and whole-device
    totals (MR.Pf), or no system statistics from the Pixel at all; for (b), wall-clock times
    kept, or times relative to the run's start, or the Pixel's log kept off the repository
    with only the computed table published. Recommendation: the filtered extract, and
    run-relative times for the Pixel. Consequence of the strictest answers: the Pixel's rows
    cannot be recomputed by a reader from committed data, and the table says so.
    Widened in Pass 3, because the tasks named above were not the only ones that would have
    published something read from the Pixel. Not decided here; listed so the answer can cover
    them, and until it does each is held outside every working tree: (c) the Pixel's device
    row from D2 (Android release, security patch level, build), which the plan had also put
    in every log header and in each read-out entry as a build fingerprint; a published patch
    level says how up to date the owner's phone is; (d) the Pixel's column of D1's command
    table, and its two hotspot facts; (e) the logs of the fast runs, MR.2 and MR.4, which
    carry wall times too, and MR.1's forced runs; (f) MR.5's entry, a run on the Pixel's
    hotspot (the hotspot's name, its password and any address are never recorded, whatever
    the answer); (g) whether the Pixel's OS facts may be written into the workspace's
    `TESTBED.md`. The tasks this gates are therefore D1 and D2 (the Pixel's part), MR.Pf
    (wholly: its allow-list is the answer), MR.1, MR.2, MR.3, MR.4, MR.5 and MR.6 (the
    Pixel's part of each; MR.3 and MR.6 wholly, since they need both phones). The Samsung's
    logs and device row are committed as the plan has always said; it is the standing test
    phone and already named with its app versions in the S2 runbook. That too is the owner's
    to overrule in the same answer.
34. **PHASE-GATED (before the Pixel's row of D2, the Pixel's column of D1's command table, or
    MR.5's entry is committed; nothing else waits on it) — What else may be published about
    the Pixel that is neither a log nor a battery dump?** Added 2026-12-21, when the answer
    to Open Question 15 was applied. That answer speaks of battery statistics and of times.
    Four things this plan reads from the owner's phone are neither, and the plan does not
    stretch the answer to them: (c) the Pixel's device row (Android release, API level,
    security patch level, build) and the build fingerprint each read-out entry would carry;
    (d) the Pixel's column of D1's command table (what each command printed on that phone,
    how long it waits before it dozes, and whether it can host a hotspot with mobile data
    off); (f) MR.5's entry, which describes a run on the Pixel's hotspot; (g) whether the
    Pixel's OS facts are written into the workspace's `TESTBED.md`. The letters are those of
    Open Question 15. Today: all four are held outside every working tree; a table names the
    phone as "Pixel 9 Pro, row withheld"; the Pixel's Doze figures are printed with their
    longest unbroken stretch and no threshold (MR.Pd). An example of what that costs: MR.1's
    table would give the Pixel's windows per valid hour and a reader could not tell which
    Android version granted them. Options: (i) nothing more: the four stay withheld, the
    Pixel's figures are published without an OS version, and MR.5 publishes its table row
    and no entry; (ii) the Android release and API level only, with D1's column and MR.5's
    entry published without any clock time, and no patch level, build or fingerprint
    anywhere; (iii) the whole row, patch level and build included. Recommendation: (ii),
    because the release is what a reader needs to read the tables, while the patch level
    says how up to date the owner's phone is and the build identifies it more closely than
    any table needs. Whatever the answer, a hotspot's name, its password and any address are
    never recorded. Until answered the plan behaves as (i).

Decided by agent (override any of these):

6. Decided by agent: the probe is a third dev-only Gradle module in croft, `android/probe`,
   because `android/social` already sets that pattern, the probe needs the same shared library
   for MR.2, and `make gate` picks a module up with no new wiring.
7. Decided by agent: the probe is throwaway spike code removed at close-out, while the runbook,
   the script and the committed logs (run-relative copies, since Open Question 15 was
   answered) are kept, because the numbers must be re-derivable and the
   product's own instrumentation is the tracing sink in the test-rig plan (parent decision 6
   item 4), not this app.
8. Decided by agent: the probe uses the platform's job and alarm interfaces directly and adds no
   scheduling library, because the library runs on that same platform scheduler (confirmed
   by reading in Pass 3, Verified Assumption 19).
9. Decided by agent: MR.2's "pull a small range" is one artifact each way, because no range pull
   exists until M1.13; the real pull is re-timed there.
10. Decided by agent: MR.4 does not change `ports/transport-iroh` to bind a fixed port; reboot
    reconnection is recorded as not measurable with today's code and handed to M2.1, because a
    fixed port is M2.1's own work and building it here would be queue-side code this plan
    promises not to write. (Pass 2: this rests on an inference about the port, which MR.4's
    first step now observes; if the port does not change, this decision is withdrawn.)
11. Decided by agent: real-time runs are off the USB cable with logs pulled afterwards, because
    a charging phone does not doze (the documentation says connecting a charger ends Doze,
    Verified Assumption 13; D1 records whether a USB cable counts as one on each phone).
12. Decided by agent: the task ids MR.Pa–MR.Pd, D1–D4 and MR.9 are new (Pass 1), as are MR.Pe
    and MR.Pf (Pass 2); MR.0–MR.8 keep their ids, and their text is changed only where a pass
    found it wrong, each change listed in the Review Log.
13. Decided by agent (main session's ruling R11, cross-plan re-check): every hand-off this plan
    names is stated on both sides by task id — MR.0 to delivery-engine M2.6, MR.2 to
    delivery-engine M1.13 (which re-times the real pull), the wake numbers to test-rig M1.2c
    (corrected in Pass 2 from "M1.1 and M1.2"), MR.4's address-change timing to the same part —
    because a hand-off written on one side only is a promise nobody has accepted. This
    plan cites siblings by task id and plan name, never by line number.
14. Decided by agent (ruling R3): whether this plan waits on the parent's ACCEPTED is not
    settled here; it stays Open Question 1 and is in the owner's walk.
16. Decided by agent (Pass 2): device tags are written bare, one per task, and a task's own
    steps are never written as `1.` bullets, because the queue's parser skips a tag in a code
    span and splits an item at every bullet.
17. Decided by agent (Pass 2): a multi-day run holds its `testbed--` claim for the whole run
    with `expected:` at the read-out time, accepting that audit check 7 will flag it, because
    the claim is the only thing another session reads before plugging the phone in. How long
    the Samsung may be held is the owner's (Open Question 3).
18. Decided by agent (Pass 2): the log has START, TICK and STOP lines and a versioned header;
    window length is a lower bound from the last TICK; `summarize.py` excludes boot and charging
    intervals, prints valid hours beside every figure, and a real-time run with fewer than half
    its planned hours valid is void and rerun. Because silence must never be read as "the OS
    granted nothing".
19. Decided by agent (Pass 2): the one posture pair measured in real time is default on both
    phones, because it answers "with no special permission"; more pairs need more of the
    owner's windows (Open Question 2).
20. Decided by agent (Pass 2): no raw system battery dump is committed from either phone, and
    nothing from the Pixel is committed before Open Question 15 is answered. This is the
    restrictive default while the owner's decision is pending, not the decision. (The
    owner answered on 2026-12-21: the first half is now the owner's rule; the second half is
    replaced by that rule and, for what it does not cover, by Open Question 34.)
21. Decided by agent (Pass 2): the shared library reaches the probe by extending the existing
    script's module loop and the ignore rule (MR.Pe), not by a symlink into the social module's
    `jniLibs`, because a symlink would make the social module's build depend on a directory the
    close-out deletes.
22. Decided by agent (Pass 2): the "Measured" tables in `docs/PLATFORM-POSTURE.md` are the one
    citable home of the results; this plan creates no separate results file. Siblings that say
    "MR's results file" should cite those tables (reported to the main session).
23. Decided by agent (Pass 2): MR.0 uses force-stop of the receiving app for both known limits,
    because that is the action the S2 runbook's rung 6 already uses and the first draft's "turn
    one phone off" could mean three different things.
24. Decided by agent (Pass 2): reruns add a dated table and never replace one; each table names
    the run current for test-rig M1.2c; disagreement is recorded, not resolved by deletion.
25. Decided by agent (Pass 2): under `TESTBED.md` rule 4 each claim runs `--have` and the entry
    records the older item fulfilled first or the reason it was not.
26. Decided by agent (Pass 3): the two Python scripts check their own known answers at the
    start of every run and print or write nothing if one fails, and are not added to
    `make gate`, because croft declares no Python in its environment or its CI and a gate
    that depends on an undeclared tool is the kind this repository refuses. The other choice,
    open to override: declare Python in `env/toolchain.yml` and run both self-checks in
    `make gate`.
27. Decided by agent (Pass 3): MR.1's one real-time run is 24 hours in the battery-exemption
    posture, because a run holds one posture, MR.3 already gives the default posture 48 real
    hours, and a foreground service held for a day would write a log too large to commit. The
    earlier text promised typical figures for three postures from one run of "a day or two".
28. Decided by agent (Pass 3): the probe arms the inexact allow-while-idle alarm only and
    declares no exact-alarm permission, because the exact one needs a permission the user
    must grant by hand on each phone (Verified Assumption 15). An exact alarm is one of the
    documented ways to start a foreground service from the background, so it is listed in the
    close-out as not measured.
29. Decided by agent (Pass 3): the tick is 1000 ms, written only between a start and its end;
    a job runs until the platform stops it; an alarm or boot receiver asks for 60 seconds.
    The reasons are in "The tick interval" above. 60 seconds is the top of sweep G's session
    range and is a choice, not a measurement.
30. Decided by agent (Pass 3): the void rule keeps "half the planned hours" as a stated
    convention, counts joint hours for a pair, takes planned hours from the command line, and
    adds the longest-unbroken-stretch test against the wait-before-doze D1 reads. The reasons
    are in MR.Pd.
31. Decided by agent (Pass 3): the probe is written test-first where it decides what a line
    says (`LogLine`, `Posture`, `LinkTiming`), and its Android classes have device checks
    only, because testing those on the JVM needs a new test dependency for code that is
    deleted at close-out. The log format is fixed in this plan and pinned by one golden file
    both the Kotlin test and the Python script read.
32. Decided by agent (Pass 3): the counts that make a row a row: at least five forced starts
    per cell in MR.1, ten completed exchanges in MR.2 (as before), three trials per event in
    MR.4. They are floors for calling something observed, chosen for an afternoon's work per
    phone, not statistics.
33. Decided by agent (Pass 3): pending Open Question 15, "nothing from the Pixel" is read
    widely: no log, dump, device row, command output or run entry. This only widens the
    restrictive default of decision 20 to the tasks it had not named; it decides nothing
    about what may eventually be published. (Since 2026-12-21 the owner's answer to Open
    Question 15 governs logs and battery statistics; this default still holds for the four
    things in Open Question 34.)
35. Decided by agent (walk answer applied, 2026-12-21), each a reading made in applying the
    owner's answer to Open Question 15 and open to override: (1) the rule is applied to the
    Samsung's battery dumps (the main session's decision, in the ledger) and, by this plan,
    to the Samsung's wake logs as well, because one path for both phones leaves no branch in
    which the wrong phone's pulled log is staged, and the overlap needs both logs counted
    from one start; (2) "the start of the run" is the first line of the log, and for a pair
    one start for both; (3) the other fields of a probe line (milliseconds since boot, boot
    count, battery percent, charging or not) are kept as the probe's own rows, the count
    since boot being a duration and not a time of day; (4) an entry gives a date and never a
    time of day; (5) the four band totals, computed before the times are removed, are
    published as computed figures; (6) MR.0's entry records the test app's on-screen counts
    from both phones, as the S2 runbook already does, with quoted log lines made relative;
    (7) the Samsung's device row and build fingerprint are committed as before, since the
    answer concerned the owner's personal phone and the Samsung is the standing test phone.

## Review Log

### Pass 1: Gap-analysis step — 2026-12-21
Run in the session that wrote this plan, after compaction; not a fresh context (owner's
choice, flow item 3).
Reverse search terms, over croft, discovery and the nine sibling plans (files containing the
term, croft / discovery): `probe app` 1 / 1 (this plan and the parent); `wake model` 3 / 3;
`posture setting` 2 / 0; `batterystats` 1 / 0; `shortService` 1 / 0; `dataSync` 1 / 1;
`sleeping-apps|sleeping apps` 1 / 1; `NSD` 2 / 8; `android/probe` 0 / 0; `ing.croft.probe`
0 / 0; `RUNBOOK-real-constraints` 0 / 0; `ops/real-constraints` 0 / 0; `MR.n` and `MR` in the
siblings (lines matching, counted while the siblings' own Pass 1 was in progress):
delivery-engine 7, test-rig 6, social-app 9, helpers 5, parent 16, the other four plans 0.
`PLATFORM-POSTURE` is referenced by 8 croft files and 3 discovery files;
`RUNBOOK-s2-two-device` by 4 croft files and 2 discovery files. Base: croft `origin/main`
`97c41eb`, worktree HEAD `739c50a` (the open social-app change only); discovery `origin/main`
`1c3be6b`. Neighbours: one open croft pull request (#38, plans only); worktrees `croft-deps`
(finished), `usage-measurement`, `wbsync`; no claim file on either phone; the session list
showed no other session named for croft or phone work.
**Found:**
- The existing social app has no service, receiver or job, so four of the eight experiments
  cannot use it. The plan said "a probe app or the existing social app" and planned neither.
- No task built the probe, named where it lives, or said what happens to it afterwards.
- No task turned raw logs into the figures the tables print, so no table could be re-derived.
- MR.2 asked for a range pull that does not exist in today's code.
- MR.4 asked for reconnection after a reboot, which fails today for a reason in our own
  transport (no fixed port), not for a reason in the OS; measuring it would have recorded our
  defect as a platform limit.
- The Exit handed the wake model to MH.2, which is the invariant checker; the wake model is
  the test-rig plan's M1.1 and M1.2.
- MR.0 said the sender's screen "still says sent". No such word exists in the app; the line
  simply appears in the sender's timeline.
- The citation `docs/PLATFORM-POSTURE.md:67-96` spans three sections; the Android section is
  67–73.
- "All `[device: android x2]` unless noted" on one line would have seated one queue row for
  nine tasks, and MR.7 needs the Samsung by name.
- TESTBED records no OS version for either phone, and every number here depends on it.
- A phone on a USB cable is charging; nothing said the long runs must be off the cable.
- The Pixel is borrowed per run and the plan assumed it for 48-hour unattended runs.
- The header says "waits on nothing" while the family's queue starts MR after ACCEPTED.
- The hedge "exact adb commands are confirmed … when the task is written" was a deferral with
  no task; it is now D1.
**Concurrency:**
- Sequential, with the reason written. MR.3 and MR.6 share one run; MR.8 may overlap a run in
  wall-clock time because it holds no phone.
**Changed:**
- Added: Verified Assumptions, Documentation Impact, Delivery shape, Concurrency Map, Phase 0
  (D1–D4), the probe tasks MR.Pa–MR.Pd, the close-out MR.9, Open Questions, this log, Execution
  Log, Next pass.
- Every task MR.0–MR.8 gained: its own device tag, call chain, wiring check, depends on,
  write-set, risks, two-tier done-when, validation tier, disposition.
- Corrected in place: the Exit's MH.2 reference; MR.0's "says sent"; the Grounding citation;
  the one-line device tag; the Waits-on line now points at Open Question 1.
- MR.2 and MR.4 each state the stand-in or bound that today's code imposes.
**Confirmed:**
- Parent decisions 37, 38 and 41 say what this plan says they say; decision 6 item 4 is the
  tracing sink that carries wake and battery instrumentation.
- The restart failure MR.0 demonstrates is recorded in the S2 runbook (line 275).
- The sibling task ids this plan feeds (M1.1, M1.2, M1.3, M2.1, M4.3, M4.5, M4.8, M5.5) exist.
- `make gate` runs unit tests for every Android module, so the probe module is gated by being
  included.
- The Reasoning holds: nothing found argues for measuring after the queue is shaped.

### Pass 1: Gap-analysis step, cross-plan re-check — 2026-12-21
Run in the session that wrote this plan; not a fresh context. Input: the fresh agent's
cross-plan agreement check of the ten plans (the feature's grounding sweep K); each finding
that names this plan was opened here and on the other side before acting.
**Found:**
- Finding 6 (waiting on ACCEPTED), confirmed: the header says the work itself waits on nothing
  and Open Question 1 asks whether it may start before ACCEPTED; the release-path, test-rig,
  social-app and identity plans say they wait. Left for the owner (Open Question 1).
- Finding 17, three hand-offs stated only on this side, confirmed on this side: MR.2 says
  delivery-engine M1.13 re-times the real pull; MR.0 named M2.6 as the natural reader of the
  baseline; MR.1 says test-rig M1.1 cites the wake table. The receiving plans add their half.
- Finding 26 (the test-rig plan still said this plan hands the wake model to "MH.2"),
  confirmed as the test-rig plan's to fix: this plan's Exit already names M1.1 and M1.2.
- Finding 28 (only three children update the parent's State cell at close-out), confirmed:
  MR.9 did not.
- Findings 1 to 5, 7 to 16 and 18 to 25 do not name this plan; none of rulings R1, R2 and R4
  to R10 changes anything here (this plan names no ADR, no status word and writes nothing in
  `android/social`).
**Changed:**
- MR.0's wiring check now states the hand-off to delivery-engine M2.6 as made, and says what
  to do if it is found unmade.
- MR.9 updates the parent's State cell.
- Open Question 5 is narrowed to the line-range cites; agent decisions 13 and 14 added.
**Confirmed:**
- No sibling is cited by line number in this plan; the line numbers it does cite are of
  `docs/PLATFORM-POSTURE.md` and the S2 runbook, which are not plans.
- No discovery task of another plan is cited here, so none needed a plan name.

### Pass 2: Independent review — 2026-12-21
Reviewers: general-purpose, model fable passed explicitly, one per lens, fresh contexts,
read-only. Raw totals: A [2 BLOCKER / 8 REVISE / 6 CONFIRMED], B [0 / 6 / 7], C [0 / 9 / 12].
Their reports are kept beside the feature's ledger (`grounding/pass2/real-constraints-A.md`,
`-B.md`, `-C.md`). The vetting below was done by the session that wrote the plan, not a fresh
context: every claim was re-opened in the files before it entered the plan, and a claim a
reviewer marked "from memory" entered only as a discovery item.
**Found (merged):**
- **Raw data from the owner's personal phone would have been committed to a public
  repository** (A1, BLOCKER). Re-checked: `gh repo view CroftCommunity/croft --json visibility`
  → `PUBLIC`; MR.6's Verification said "the raw dump is committed"; the wake log carries wall
  time for 48 hours. What a battery dump contains was not verified here. The decision is the
  owner's: Open Question 15, BLOCKING.
- **An interrupted run read the same as "the OS granted nothing"** (A2, BLOCKER; A3 and C9 on
  window length). Re-checked in the plan's own text: one line per start, written at start, and
  a script that counted lines. Also confirmed that "off the cable for 48 hours" was asked of a
  phone the plan itself calls the owner's daily phone.
- **No device tag in this plan reached the device queue** (B1). Re-checked by reading
  `device_queue.py:222-230` (a tag preceded by a backtick is documentation; a bullet whose tags
  are all quoted is skipped) and `:176-207` (one item per bullet), then by running the parser's
  own `scan_file` on this file after the fix: 14 items, where the reviewer's run before the fix
  gave 0. Verified Assumption 11 was true of the grammar and false of the plan.
- **The probe could not load the shared library on a phone** (C1, C2). Re-checked:
  `env/build-croft-ffi-android.sh:88` is `for module in social app; do`; `.gitignore:36` names
  the social module's path; `android/social/build.gradle.kts:49-101` packages no `.so`.
- **The claim model contradicted itself and the audit** (A5, B2). Re-checked: Delivery shape
  said "held only for set-up and read-out" while MR.3 and MR.7 relied on the claim file for the
  whole run; `workspace-audit.sh:48,179-184` flags a claim after 360 minutes; `TESTBED.md:14-17`
  deletes a claim when the run ends; the Samsung is every repository's default phone
  (`TESTBED.md:41`).
- **One 48-hour run cannot give figures "per posture pair"** (A4). Re-checked in MR.3, MR.6 and
  Open Question 2.
- **Forced states had no way back if a session died** (A6). Re-checked: the journal entry was
  written "with the run"; no restore step existed.
- **MR.0's script was ambiguous** (A7; B6 on the word "failure"). Re-checked:
  `RUNBOOK-s2…:237` uses force-stop and `:275` says "Expected, and not a defect";
  `transport.rs:331-335` says a send into an empty swarm reports success;
  `SocialSurface.kt:307-319` turns a returned error into a notice; the Rollback line forbade the
  reinstall MR.0's own Risks called for.
- **The recompute path did not cover MR.2's or MR.6's figures, and the log format had no
  version** (A8). Re-checked in MR.Pd's text.
- **No rule for two measurements that disagree, and no read-out order** (A9, A10).
- **Hand-offs named the wrong receiver** (B3, C8). Re-checked in the test-rig plan: the part
  that takes the numbers is M1.2c, which cites MR.1, MR.3 and, for the address-change event,
  MR.4; nothing there cites MR.5 or MR.6. The helpers plan's M5.5 and test-rig M1.2c say
  "results file"; this plan produces none.
- **Other accepted work needs the same phones** (B4). Re-checked: the session-state plan's
  Phase 5 (`plans/2026-09-28-plan-session-state.md:370,408`), croft `TODO.md:58` (the Pixel by
  name), `TESTBED.md:159-164` (rule 4, oldest item first).
- **Platform rules stated as fact without a source** (C3, C4, C5, C6). Re-checked against the
  plan: D4 listed four rules while § Grounding said it confirmed all of them; MR.5 said the
  Samsung cannot host and also asked what happens when the hotspot moves to it; Verified
  Assumption 5's "new port" is an inference from a bare bind (`transport.rs:189-193`), and the
  runbook gives a different cause.
- **Small errors** (B5, C7): the manifest grep returns 1 hit (a comment), not 0; the base and
  the open pull request were stale; A5 is now A5a.
**Dropped:**
- A7's statement that whether a broadcast errors with no neighbours is unknown in code:
  `transport.rs:331-335` documents that it reports success. Kept only as "read, not observed
  live", which MR.0 now records either way.
- C4's exemption list for starting foreground work from the background, and C3's corrections to
  individual platform rules: the reviewer said they were from memory. None entered as fact;
  each is an item of D4 or D1.
- A1's description of what a battery dump contains: not verified; D1 records the format and the
  owner's question is asked on the reviewer's description, labelled as such.
- B2's fix "state that the Samsung is unavailable to all repos for 48 hours" as a plan
  statement: it is the owner's to grant (Open Question 3), not the plan's to declare.
**Changed:**
- Device tags (`[device: …]`) written bare; tags added to D1, MR.Pa, MR.Pb, MR.Pc and MR.Pe, which also need a
  phone; MR.0's steps renumbered `(1)` to `(3)` so the parser reads one item.
- New parts: MR.Pe (the library reaches the probe; MR.Pc's write-set shrinks to two files and
  depends on it) and MR.Pf (the battery extract filter, with a fixture that must refuse other
  apps' rows).
- MR.Pa: START, TICK and STOP lines, a versioned header, `targetSdk` 35. MR.Pd: every figure
  any table prints, valid hours, the void rule, the truncated line, reruns and disagreement;
  one fixture file with all cases; depends on MR.Pa to MR.Pc.
- Delivery shape (no `[device: …]` item of its own): the claim held for the whole run, the
  restore block first and last, the date change only under an exclusive claim, the read-out order, the calendar corrected, the
  Rollback line corrected, and a new item on other work that needs the phones.
- MR.0 rewritten as three named steps with three possible outcomes and a stated install.
- MR.3 and MR.6 measure one posture pair and say which; MR.4 gains a first step that observes
  the port; MR.5's contradiction is replaced by a D1 reading; MR.6 no longer commits a raw dump
  or claims the tracing sink cites it; MR.7's risks rewritten around the claim.
- D1, D3 and D4 widened to every rule the plan relies on; § Grounding no longer says D4
  confirms them all.
- Receivers corrected to test-rig M1.2c; Verified Assumptions 1, 4, 5, 7, 8, 11 and 12
  corrected or extended; the base refreshed.
- Open Questions 2 and 3 rewritten, 15 added (BLOCKING); agent decisions 16 to 25 added, 10,
  12 and 13 amended.
**Confirmed:**
- Every hand-off to the delivery-engine plan is accepted there by task id (M1.3, M1.13, M2.1,
  M2.6, M4.3, M4.8), and helpers M5.5 and social-app A5a exist (lens B 7 to 9, lens C 20).
- Every `ffi/src/link.rs` line number, the `SocialSurface.kt` lines, the S2 runbook lines, the
  `docs/PLATFORM-POSTURE.md` section lines, the `TESTBED.md` rows and the gate's shape are as
  cited (lens C 10 to 19).
- No `testbed--` claim exists today and no worktree competes for this scope (lens B 11).
- Parent decisions 37, 38, 40 and 41 and the proxies rows agree with this plan (lens B 9).
- The risk targets Pass 1 named: (a) the reboot bound survived as conditional on an
  observation; (d) the stand-in for the range pull held; (e) the log-directory unit was not
  objected to; (f) every platform rule is now assigned to a discovery item.

### Pass 3: Quality Gates — 2026-12-21
Run by a fresh agent (general-purpose, model fable) that did not write the plan; edits re-checked and committed by the main session.
Deliverable: dated measured tables in `docs/PLATFORM-POSTURE.md` (wake budget, link timing,
overlap, finding a peer again, hotspot, battery, app-sleeping; iOS by reading) and an
owner-witnessed baseline in the S2 runbook, observed when one command reproduces every table
row from a committed log and `main` carries no probe code. Spot-check: worktree HEAD `b62c14c`
(the two commits since Pass 2's base `4a7cb92` touch two plan files only), croft `origin/main`
`a5a154f` locally and by `git ls-remote`; every code line Verified Assumptions 1 to 11 cite was
re-opened and says what the plan says; `android/probe` and `ops/real-constraints` do not exist
yet; no `testbed--` claim exists; croft pull request #39 is the only open one.
**TDD ordering:**
- The probe was exempt from test-first as spike code. That is withdrawn. MR.Pa is now three
  lettered parts with the failing test and its golden file first; MR.Pb gains a pure
  `Posture` function with its test first; MR.Pc gains a JVM test of the link timing with two
  real links, written first; MR.4's new line kind gets its test before its code.
- MR.Pd and MR.Pf now write the fixtures before the script and see every case fail by name
  before any rule is written. Both had "self-check passes and was seen to fail" after the
  fact.
- Each test names its behaviours and edges: the window gap at two intervals and one
  millisecond over; overlap touching, by one tick, contained, never; the void rule at exactly
  half and one tick under, and jointly for a pair; a cut-off line last and in the middle; the
  filter's prefix and suffix look-alike package names.
- Write-sets regrouped so a test and its fixture count with the file they test; `LogLine.kt`,
  `Posture.kt`, the three test files and the golden file are new names; `ops/JOURNAL.md` and
  the `CHANGELOG.md` line, which no task had owned, are in the write-sets that cause them.
**Tests that can fail:**
- "Watched failing once by editing one fixture line" proved the comparison ran, not that the
  rules are right (risk target b). Replaced by a hand-run mutation list for `summarize.py`
  (eight mutants), `extract_battery.py` (four) and `LogLine.kt` (three), each on a committed
  green state with the restore rule spelled out.
- The link timing would have recorded a time for a send nobody received, because a send into
  an empty swarm reports success. An exchange now counts only when the echo is seen, and the
  no-listener case is a named test.
- The posture on a line came from the launcher's last tap. It now comes from the system, with
  a device check that withdraws the exemption behind the probe's back.
- MR.Pf's done-when claimed no commit could carry another app's rows; nothing enforced that.
  The filter is now an allow-list that refuses an unknown dump and an empty extract, compares
  sets, has a `--verify` mode run on every extract at the read-out step, and the plan says
  plainly that the remaining protection is procedural (no commit hook exists, and a CI check
  runs after publication).
- The log format had no check of its own (risk targets d and e). One golden file is asserted
  by the Kotlin test and read by the Python script.
- "Table equals the script's output" had no way to fail. Each entry now holds the command
  and its whole output, compared with `diff` on a clean checkout.
- MR.0, MR.4 and MR.5 each gained a rule for what counts as seen (the receiving phone's
  count, a completed link step after discovery, internet read as off).
- Dry-run now, read-only: the device-queue parser's `scan_file` on this file after the
  edits (14 items, no flags, the same 14 tasks as before); `gh repo view CroftCommunity/croft
  --json visibility` (PUBLIC); the manifest and `sent` greps of Verified Assumptions 1 and 8
  (1 hit, 0 hits, 2 hits, as stated); `git grep` for `ing.croft.probe` (this plan only);
  `git log --diff-filter=A --name-only -- ops/real-constraints/logs/` (runs, empty, as it
  must be today). Not run: anything with adb, gradle, cargo or `make`.
**Observability:**
- `summarize.py` says on standard error what it left out and why, and exits non-zero with
  file and line on every refusal listed in MR.Pd.
- The probe writes starts, stops and write failures to logcat under one tag, shows a failed
  write on its launcher screen, and its launcher shows what is armed as read from the system.
- Every figure prints valid hours, the longest unbroken stretch, coverage by part of the day,
  and any opening of the probe during the run.
- MR.0 keeps a logcat of the visit outside the repository so an unexpected outcome can be
  traced.
**Debugging readiness:**
- A checkpoint after every lettered part (gate, device check, commit), and a pre-flight list
  before every real-time run, are in Delivery shape item 3.
- MR.Pe is seen failing on the phone before the script changes, since `make gate` is green
  either way.
- MR.7 now says how a sleeping app is told from a dead phone.
- MR.9 re-derives every table before the probe's source is deleted.
**Validation calibration:**
- Tiers were declared on every task but MR.9; added. MR.Pd and MR.Pf stay narrow but gain
  the mutation step. No task writes to an external system other than installing on the two
  phones, which Delivery shape items 4 and 7 cover.
- The two numbers Pass 2 flagged (risk target f). *The tick:* "every few seconds" is now
  1000 ms, because a window is known only to within a tick and the shortest windows are a few
  seconds; and a tick is written only between a start and its end, because on a phone in
  daily use the process is often alive for reasons that are not a grant. *The void
  threshold:* half the planned hours is kept, as a convention and labelled so, with three
  repairs: joint hours for a pair, planned hours as an explicit input, and a
  longest-unbroken-stretch test, because a phone has to be left alone for a while before it
  dozes and many short pieces never get there. The Pixel's nightly charging means its valid
  hours are daytime hours; figures are per valid hour with the covered parts of the day
  stated.
- MR.1 promised typical figures for three postures from one run; a run holds one posture.
  It now measures one (the exemption) for 24 hours and says so.
**Concurrency honesty:**
- Map confirmed; sequential plan. One candidate (MR.Pd beside the later probe parts) is
  written in the Map and not taken.
**Discovery (if Phase 0 exists):**
- Resolved now by reading Android's documentation, and moved to Verified Assumptions 13 to
  21 with the sentences quoted: D4 items 3, 4, 5 and 6 closed; items 1, 2 and 8 answered in
  part; D1's documented commands and their undo; D3's network half. D3's other half is an
  observation and is folded into MR.Pc's first device check.
- Not resolvable by reading: D2 (read off each handset), D1's remainder (each handset's own
  output, battery statistics, hotspot), D4 item 7 (not in the pages read; MR.Pa measures it if it
  stays unsourced).
- Added: D4 item 9 (Samsung's own figure for sleeping apps, which fixes MR.7's length) and
  item 10 (the calls that report idle and screen state, without which a tick cannot be
  interpreted).
- Dispositions: D1 and D2 `keep-as-fixture`, D3 and D4 `throwaway`; none is `promote`.
- A correction from the reading: a `shortService` lasts about three minutes, so it cannot be
  the foreground-service posture; and sweep G's rule on starting foreground work from the
  background is true in the default posture and false with the battery exemption.
**Coherence:**
- Hedges closed: "every few seconds" (1000 ms); "a day or two" (24 hours); "several days"
  (D4 item 9, or the owner under Open Question 3); "if D4 item 6 finds" (it was read; the
  boot line comes after unlock); "provided D4 confirms" in agent decision 8 (confirmed);
  "D1 confirms or corrects" in decision 11 (sourced).
- Open Question 15 guarded three tasks. Seven more would have committed something read from
  the Pixel: its device row in D2 and in every log header, the build fingerprint in each
  read-out, its column of D1's table, the fast-run logs of MR.1, MR.2 and MR.4, and MR.5's
  entry. Each now waits on the answer by name. The question itself is not answered here.
- Superseded text replaced in place: the Discovery Exemption paragraph for the probe; MR.Pa's
  three-kinds-of-line description; MR.1's posture list and real-time run; MR.Pf's and MR.6's
  verification; § Grounding's sentence on foreground starts.
- The plan still solves the stated problem and nothing was added that does not serve the
  deliverable. Agent decisions 26 to 33 are new and open to override.
**Documentation impact:**
- Every file in Documentation Impact has a task that writes it, in the task that makes it
  true; there is no closing documentation task. Added: the golden file, the probe's test
  files, the journal and changelog owners, and item 9 (the workspace's `TESTBED.md` lacks the
  OS versions D2 reads; reported, not edited from here).
- Open Question 5 stands: two sibling plans cite line ranges of `docs/PLATFORM-POSTURE.md`
  that the first table will move.
**Confirmed ready:** no. Two BLOCKING owner questions are open: Open Question 1 (may anything
here start before the parent plan is ACCEPTED) and Open Question 15 (what may be published
about the owner's personal phone, which now gates the Pixel's part of D1, D2, MR.1, MR.2, MR.4
and MR.5 and all of MR.Pf, MR.3 and MR.6). PHASE-GATED: Open Question 2 gates MR.1's real-time
run, MR.3, MR.5 and MR.6; Open Question 3 gates MR.1's real-time run, MR.3, MR.6 and MR.7.
ADVISORY: 4 and 5. With 1 answered yes, MR.0, D1 to D4, MR.8 and MR.Pa to MR.Pe can run on the
Samsung without waiting for 15.

*Main session, after the pass, 2026-12-21:* the owner answered Open Question 1 the same day (looking may start, building waits; read into the header). Open Question 15 remains BLOCKING for anything read from the Pixel and for any battery dump. MR.0 and the reading tasks can start on those terms; the probe parts wait on the parent's ACCEPTED. (Superseded later the same day: Open Question 15 was answered; see the next entry.)

### Pass 3: Quality Gates, walk answer applied — 2026-12-21
Run by a fresh agent (model fable) applying a recorded owner decision; it edited this file
only and made no commit. Base re-read: worktree HEAD `9053ca0`; croft `origin/main`
`a5a154f`; discovery `origin/main` `1c3be6b`; croft pull request #39 and discovery pull
request #89 are open and carry this work; the family is twelve plans (the parent, nine
children, the people plan and the persona-identity plan).
**Found:**
- Open Question 15 (walk item P1-9) is answered. The owner's words: *"Accept all as
  recommended"*, to a table whose recommendation for this item was the filtered extract and
  run-relative times. The ledger's reading: only a filtered extract (the probe app's own
  rows and whole-device totals), with times relative to the start of the run; never the raw
  battery dump; applied to the Samsung's dumps too.
- These places waited on the question by name (Status, Documentation Impact items 4 and
  9, Delivery shape item 2, D1, D2, the probe's introduction, MR.Pa, MR.Pd twice, MR.Pf,
  MR.0, MR.1 to MR.6, Next pass). Each still read as if nothing could land.
- MR.Pf's filter and fixtures did not enforce the answer. Nothing in them concerned time:
  a probe row with a date in it would have passed the set comparison if the fixture said so,
  and `--verify` checked row kinds only. The whole-device total was "kept or dropped as the
  owner answered". A row naming the build was not a fixture row.
- The run-relative mode in MR.Pd was conditional and had no check at staging: a pulled log
  with wall times is a valid probe log, so `summarize.py` would have read it and the
  read-out step would have staged it.
- Three ways a clock time could still have reached a committed file with the mode in place:
  an entry stating when a run was armed (which turns every relative time back into a clock
  time); a run start passed to the extract script on a command line the entry records; a
  logcat line quoted in MR.0's entry.
- The answer does not plainly cover four things read from the Pixel that are neither a log
  nor a battery dump: its device row and build fingerprint, its column of D1's table,
  MR.5's entry, and the workspace's `TESTBED.md`.
**Changed:**
- Open Question 15 marked ANSWERED with the quote and what is read into the plan; its old
  text kept under it for the record. Open Question 34 (PHASE-GATED) added for the four
  things not plainly covered, with the restrictive default in force until it is answered.
  Agent decision 35 added (seven readings); decisions 7, 20 and 33 annotated.
- Every task text that waited on Open Question 15 replaced in place with the rule it now
  follows: D1, D2, the probe's introduction, the log format, MR.Pa, MR.Pd, MR.Pf, MR.0 to
  MR.7, Documentation Impact items 4 and 9, Delivery shape items 2 and 4.
- MR.Pd: `--relative-times` is no longer conditional and applies to both phones; one start
  for a pair; `--verify` added as the check at staging; case (i) and two mutations added;
  the wiring check watches `--verify` pass a copy and refuse a pulled log; band totals are
  computed before conversion and marked as not recomputable; entries give dates only.
- MR.Pf: the allow-list is stated as two classes (the probe's own rows by exact package
  name; whole-device totals) with no third; rows naming a build, an account or a network
  are dropped; no date or clock time reaches an extract, and `--verify` refuses one; the
  run's start is read from the pulled wake log, never from a command line; five fixture
  rows and two mutations added (six mutations in all); it now depends on MR.Pd.
- MR.0: the stale "is Open Question 1" sentence corrected; logcat lines quoted with
  relative times.
- Status, the note under the Pass 3 entry, and Next pass.
**Confirmed (the quality gates re-run on the changed part):**
- *TDD ordering:* the new behaviour in both scripts is fixture-first: MR.Pd's case (i) is
  written with the other cases and seen red before the mode exists; MR.Pf's new rows are in
  the hand-written fixture that fails against the script that writes nothing.
- *Tests that can fail:* each new rule has a must-refuse and a must-pass, both watched
  through the runbook's read-out step that runs the check, not only by a hand call:
  `summarize.py --verify` (a copy passes; a pulled log, and a copy with one wall time typed
  back, are refused) and `extract_battery.py --verify` (an extract passes; a raw dump, and
  an extract with one clock time typed in, are refused). Four mutations were added so a
  check that has stopped looking turns a case red.
- *Observability:* both scripts name the file and line they refuse; the conversion reports a
  dropped cut-off line; the extract counts what it dropped.
- *Debugging readiness and validation tiers:* unchanged; MR.Pd and MR.Pf stay narrow with
  their mutation steps.
- *Concurrency and dependencies:* still sequential and acyclic. MR.Pf gained MR.Pd as a
  dependency, which the stated order (MR.Pa, MR.Pb, MR.Pe, MR.Pc, MR.Pd, MR.Pf) already
  satisfied; nothing depends on MR.Pf but MR.6. Write-sets unchanged and within three.
- *Coherence:* no task text now waits on Open Question 15. What remains withheld is named
  in one place (Open Question 34) and each task that touches it cites it.
- *Stated limits, not hidden:* nothing mechanical stops a `git add` of a pulled log or a raw
  dump (no commit hook); the protection is that neither ever sits inside a working tree and
  that `--verify` runs at the read-out step. A clock time in a form the check does not know
  would pass it; D1 records the forms and the first file of each kind from each phone is
  read in full.
- Dry-run now, read-only: the device-queue parser on this file after the edits (result in
  the line below). Not run: anything with adb, gradle, cargo or `make`.
- Device-queue parser (`scan_file` on this file): 14 items, no flags, before the edits and
  after; the same 14 tasks.
**Confirmed ready:** yes, for execution on the terms of Open Question 1 (looking may start;
the probe parts wait on the parent's ACCEPTED). No BLOCKING question is open. PHASE-GATED:
Open Question 2 (the Pixel's windows), Open Question 3 (how long the Samsung is held) and
Open Question 34 (the Pixel's device row, its column of D1's table, MR.5's entry).
ADVISORY: 4 and 5.

### Spec alignment pass — 2026-12-22
Run by a fresh agent under the main session's brief
(`worktrees/drystone-apply/grounding/align-apply/BRIEF.md` and its `ADDENDUM.md`), from
`worktrees/drystone-apply/ALIGNMENT-ITEMS.md`; this file only, no git write, nothing built or
run, no phone touched. Every spec line cited by an edit was opened and its words found there.
No task id was added, removed or renamed; device tags are still bare. One line per item:

- AL-4: D4 gains item 11, which Android clock the Rust core's timers read (it decides whether
  a hold window advances while the phone sleeps), handed to the spec-proposals plan's M0.4;
  the note it came from is unverified and the item says so. Where: D4 Probe and Success
  criteria; MR.9.
- AL-14: MR.0 step (2), outcome (a), is recorded as failing TU:102 (true-up decision 21) and
  P2:714, and as that decision's croft check, not as a neutral known limit. Where: MR.0 step
  (2), Output, Done-when.
- AL-44 (decided by the owner 2026-12-22, from the addendum): the relay is fallback carriage
  for chat. This plan had no "meeting point only" wording and measures no relayed path; its
  counts of a direct path not forming feed the relay's byte budget in the helpers plan, not
  a decision whether to carry. Where: § Grounding, "The relay, stated"; MR.9 (v) and its
  Done-when.
- AL-50: MR.3's output reworded to "whether no-helper exchange works with both apps in the
  background, or only with one in the foreground"; the no-helper path is not this plan's to
  keep or drop (P1:495, P2:842). Where: MR.3 Output; MR.Pd Risks; Open Questions 2 and 4;
  MR.9 (ii).
- AL-51: any Measured row that contradicts P2:776-804 is filed through the spec-proposals
  plan; it changes wording and never the rule that wake is optional. Where: MR.9 (i) and its
  Done-when.
- AL-54: documentation reading is tagged as anchored to its source or `[confirm]`, never
  `Design`; `Measured` is an A.9 status flag and the rung is a separate scale. Where: header
  Evidence line; MR.8; § Exit.
- AL-57: each table names the spec mode and plane it was measured in; "posture" here is an
  Android battery state, not a profile dial. Where: § Grounding; § Exit; MR.9 (iv).
- Minor item 24: MR.4's table names the mechanism measured, Android's own API, not the
  `iroh-mdns-address-lookup` crate (P2:904; TU:96). Where: MR.4.
- Minor item 25: Bluetooth proximity is not a presence source or helper role of the spec;
  adopting it is a spec proposal. Where: MR.8.
- Minor item 26: the comparison of both phones' clocks with the laptop's is analysis only.
  Where: MR.3.
- Minor item 27: the seven requirements the spec sets whatever the phones allow, with their
  lines. Where: § Grounding's new table.
- From the session's own read of Part 2: the phone measurements are the first
  hardware-scale figures for the spec's unearned measurement (P2:2621-2625, measured so far
  at loopback only), at N = 2, and do not earn it. Where: MR.2; § Exit; MR.9 (iii).

**Owner decisions of 2026-12-22 that do not touch this plan:** AL-5 (seal late, then never
again: this plan builds no queue and seals nothing), AL-32, AL-42, AL-43.

**Not applied, with the reason:** agent decision 23 still says "both known limits" for
MR.0's two steps; it is a dated decision about which action is used, and MR.0's own text
now says which of the two is a limit. Minor item 27's line for the clock rule is cited at
P2:1860 and P2:154 with the settled wording, since the alignment report's seventh row
pointed at the ledger.

**Items found wrong on re-check:** none. One thing the coordinator's addendum assumed and
this plan does not have: a direct-versus-relayed measurement. Every experiment here runs
with the relay off, so what is handed to the relay's byte budget is the direct path's
failure counts and sizes, and a relayed timing would be a new task for the helpers plan.

## Execution Log

(empty)

## Next pass

Paste: `/phase-plan execute /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-real-constraints.md`

1. **Plan path:** as above. **Pass file:** `skills/phase-plan/execute.md`.
2. **Base commit:** croft `origin/main` `a5a154f` (croft #38 merged; the same by
   `git ls-remote` on 2026-12-21); re-check with
   `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft rev-parse origin/main`
   after a fetch. The plan itself lives on branch `claude/drystone-apply`, worktree
   `worktrees/drystone-apply/croft`, HEAD `9053ca0` before the walk answer was applied (croft
   pull request #39, plans only; open). Discovery `origin/main` is `1c3be6b` and discovery
   pull request #89 is open with the discovery half of the family, which is twelve plans.
3. **Branch and worktree for the work:** a new worktree `worktrees/real-constraints/croft`,
   branch `claude/real-constraints`, cut from `origin/main` once #39 has merged so the plan is
   in it, with its own `FEATURE.md`.
4. **Commit OK:** none standing. Pushes, pull requests and merges are asked for.
5. **Locked decisions:** parent decisions 37, 38, 40 and 41; the owner's (b) moving push to
   M5.5 and the multi-day hold to M4.5. Task ids MR.0–MR.9, MR.Pa–MR.Pf and D1–D4 are fixed.
   The log format, version 1, is fixed in "The probe app".
6. **Before the first task starts:** nothing further for MR.0 and the reading tasks (Open
   Question 1, answered by the owner 2026-12-21: looking may start, building waits). The probe
   parts and everything that depends on them start after the parent is ACCEPTED.
7. **The publication rule (Open Question 15, answered 2026-12-21), for both phones:** a wake
   log is committed only as its run-relative copy and only after `summarize.py --verify`;
   battery statistics only as MR.Pf's extract and only after `extract_battery.py --verify`;
   no raw dump, pulled log or logcat file is ever inside a working tree; an entry gives a
   date and never a time of day. Still withheld until Open Question 34 is answered: the
   Pixel's row of D2, its column of D1's table, and MR.5's entry.
8. **Phase-gated:** Open Question 2 (the Pixel's windows: 48 hours for MR.3 and MR.6, 24
   hours with the exemption for MR.1, an hour with mobile data off for MR.5); Open Question 3
   (how long the Samsung may be held, and how many days MR.7 may take if Samsung publishes no
   figure); Open Question 34 (what of the Pixel that is neither a log nor a battery dump may
   be published). Advisory: 4 and 5. Agent decisions 6–14, 16–33 and 35 are open to override.
9. **Order of the first tasks (Open Question 1 is answered: steps 1, 2, 3 and 5 may start
   now; steps 4 and 6 wait on the parent's ACCEPTED):**
   (1) the worktree and `FEATURE.md`; (2) D4's remaining reading (items 1, 2, 7, 9, 10) and
   MR.8, which need no phone; (3) a claim on the Samsung, `--have samsung`, then D1 and D2 on
   the Samsung; (4) MR.Pa parts (i) to (iii), MR.Pb, MR.Pe, MR.Pc, MR.Pd, each ending on a
   green `make gate`, its device check and a commit; (5) MR.0 whenever the owner has forty
   minutes with both phones (it needs no probe); (6) MR.1's forced runs on the Samsung.
   The Pixel's half of D1 and D2 is read when the Pixel is lent and held until Open
   Question 34; MR.Pf follows D1 and MR.Pd; the Pixel's forced runs and MR.2 to MR.6 follow
   Open Question 2; MR.7 follows MR.1 and Open Question 3; MR.9 is last.
10. **Deliverable and done-when for execution:** the tables and the baseline entry of the
    Exit, each row reproduced by its entry's command with `diff`, and `main` with no probe
    code (MR.9's verification).
