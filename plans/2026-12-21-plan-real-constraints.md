# Real constraints — what the phones actually allow, measured before the queue is shaped

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. Pass 1 (with its gap-analysis step) and Pass 2 (independent review)
done 2026-12-21; next Pass 3. This is one plan of a family; it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestone MR. Feeds the test rig's wake model (test-rig M1.2c) and the delivery engine (M1.3, M2.1).
**Waits on:** nothing for MR.0–MR.8 in the work itself; they use the existing social app or a probe app and none of the new queue code. Runs side by side with the test rig. Whether any of it may start before the parent is ACCEPTED is Open Question 1.
**Standing principle (first line of every milestone):** all with local authority, REQUIRING no
central authority or processing, BUT able to leverage it when desired.
**Evidence:** every Success and Exit states `tag (fidelity rung, stand-ins)` in the spec's A.9
terms (plan decision 23). **Paths:** paths are relative to this repository (croft) unless they start `alpha/` or `beta/`, which are in discovery; `§` and `P2:` cite the Drystone spec in discovery `beta/drystone-spec/`.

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

Not verified, carried elsewhere: every adb, dumpsys and `cmd` invocation, how each forced state
is undone, whether battery statistics reset on charging, and which phone can host a hotspot
(D1); every platform rule quoted from sweep G in § Grounding, and the rules this plan relies on
that sweep G does not source (D4, whose probe lists them one by one); whether a process started
by a job or an alarm can load `libcroft_ffi.so` and bind a socket (D3); whether a restart
changes the bound port (MR.4's first step). Failure behaviour of the forced-state commands is
not observed live.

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
4. `ops/real-constraints/` — NEW (MR.Pd, MR.Pf): `summarize.py`, `extract_battery.py`, their
   known-answer fixtures, and under `logs/` what each run commits. What a run may commit from
   the owner's personal phone is Open Question 15; until it is answered no log or dump from the
   Pixel is committed, and a raw system battery dump is committed from neither phone. Grepped
   `ops/real-constraints`: no references.
5. `android/probe/` — NEW (MR.Pa), removed again in the close-out. `env/build-croft-ffi-android.sh`
   and `.gitignore` each gain the probe module in MR.Pe and lose it again in the close-out. Grepped `android/probe` and
   `ing.croft.probe`: no references in croft, discovery or the family. croft `README.md:86` and
   `CLAUDE.md:74` describe the module layout; MR.Pa adds one line to `README.md` and the
   close-out removes it.
6. `CHANGELOG.md` — one `[Unreleased]` line when the first measured table lands (workspace
   `CHANGELOGS.md`: the branch writes its own entry); the probe module is dev-only and ships in
   no artifact.
7. `ops/JOURNAL.md` — gate G4 (croft `CLAUDE.md`): any change to a phone's settings made for a
   run (battery-optimization exemption, developer options, date change) is journalled with the
   run, and undone.
8. Parent plan (discovery) § Open questions 1 and 14, and the proxies table rows that name MR —
   updated by the main session when the numbers exist; this plan does not edit the parent.

## Delivery shape

1. **Worktree and branch.** A new worktree `worktrees/real-constraints/croft`, branch
   `claude/real-constraints`, with its own `FEATURE.md` (workspace rule 1). MR.0 writes one
   runbook entry and may ride on the same branch.
2. **Pull requests.** Three, each a merge commit with a `land:` subject, pushed and opened
   without asking, merged only on the owner's word: (a) the probe module and the runbook with
   D1–D4's findings (MR.Pa–MR.Pf); (b) the results, one commit per experiment, each carrying its
   raw log and its table; (c) the close-out, which removes the probe module.
3. **Gates.** croft's declared gate is `make gate`, run under the pinned toolchain
   (`PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"`, never bare `cargo`);
   CI runs `gate`, `core-purity`, `ports-and-ffi`, `shell-apple`, `security / deps`,
   `security / secrets`. The probe module joins `./gradlew testDebugUnitTest` by being in
   `settings.gradle.kts` (Verified Assumption 3).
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
   - *Read-out order:* pull the log, record what was pulled, confirm the recompute, and only
     then uninstall or re-arm. The log lives in the probe's own storage and an uninstall
     deletes it. A rerun writes a new file; it never appends to or replaces an earlier one.
5. **Calendar.** MR.0 needs the owner in person with both phones; the session installs the
   build on both beforehand, and the owner's part (found a group, pair, send, see the two
   limits) is estimated at forty minutes, unmeasured. MR.3 and MR.6 need both phones for 48
   hours. The Samsung can stay off the cable for that long; the Pixel is the owner's daily
   phone and will be charged, so charging hours are logged and excluded, not forbidden (MR.Pd).
   One 48-hour window measures ONE posture pair in real time (MR.3). MR.1's real-time run is
   one to two days. MR.7's real-time run is several days on the Samsung. Nothing else in the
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
commit made after the run's read-out.


### MR — Real constraints, measured before the queue is shaped

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** Measure what the phones actually grant, with NO outbox code: a probe app or the
existing social app plus adb and batterystats. Plan decision 37; the owner: *"let's see real
behavior in action so we are building to real constraints."*

**Grounding.** A survey of OS-level background technique (sweep G, worktree-local, techniques
only, no identifiers or code): on Android nobody owns a timer; the mature shape is a
non-persistent, time-boxed session (15–60 s) started by a wake source, re-armed by a periodic job
(15-minute floor), an allow-while-idle alarm and boot receivers; sweep G says that on Android
12+ a battery-optimized app cannot start foreground work from an alarm or a job, which a Pass 2
reviewer believes is over-broad (exemptions are thought to exist), so D4 records the list of
exemptions and not a yes or no. Wakes that come with
location permission do not transfer to a messenger. On iOS, with no server and no push, two
suspended phones have no way to wake each other. `docs/PLATFORM-POSTURE.md:67-73` names Doze,
app-standby and OEM killers and records no measurement (lines 86–96 are the push dependency).
Every platform rule in this paragraph is sweep G's and none is verified by this plan's
authors. Each is assigned to D1, D3 or D4 below, by name, and no experiment relies on a rule
before its discovery task has answered.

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

- [ ] **D1: Which commands force each state, on these two phones?** [device: android x2]
  - **Probe:** read Android's developer documentation for testing Doze and App Standby, the
    standby-bucket and restricted-state commands, the battery "unplug" simulation and
    `batterystats`; then run each command's own help on both phones (read-only invocations) and
    record what each prints. Record also: whether a phone on a USB cable counts as charging for
    Doze, since a charging phone does not doze; for every forcing command, the command that
    undoes it (these become the restore block of Delivery shape item 4); whether the system's
    battery statistics reset when the phone is charged, which MR.6 relies on and nobody has
    sourced; the format of the battery dump, which MR.Pf's filter and fixture are written
    against; and, from each phone's own settings, whether the Pixel hosts a hotspot with mobile
    data off and whether the Samsung, with no SIM, hosts one at all (MR.5 depends on both).
  - **Success criteria:** a table of state → exact command → the command that undoes it →
    documentation URL → the output on the Samsung and on the Pixel, with the commands that are
    refused on a non-rooted user build marked as refused; one line each for the battery-reset
    rule and the two hotspot facts, each with its source or the screen it was read from.
  - **Disposition:** `keep-as-fixture` (the table opens `ops/RUNBOOK-real-constraints.md`).
- [ ] **D2: What exactly are the two phones?** [device: android x2]
  - **Probe:** `adb shell getprop` for Android release, API level, security patch and build; the
    One UI version on the Samsung; whether a freshly installed app is battery-optimized by
    default on each.
  - **Success criteria:** one row per phone, dated; every later table cites it.
  - **Disposition:** `keep-as-fixture`.
- [ ] **D3: Can a process started by a job or an alarm load the shared library and bind a
  socket?**
  - **Probe:** read how the shared library reaches an Android module
    (`env/build-croft-ffi-android.sh:78-93` copies it into named modules' `jniLibs`;
    `Makefile:63-64` is the target; `android/social/build.gradle.kts:49-101` holds only the
    generated-Kotlin source directory and the JNA dependency), and Android's documentation on
    network access from a job and from an alarm receiver in each posture.
  - **Success criteria:** yes or no per start source and posture, with the source. If no for
    every background start, MR.2 is measured from a foreground start only and says so.
  - **Disposition:** `throwaway` (reading only).
- [ ] **D4: Are the platform rules this plan quotes from sweep G true for these API levels?**
  - **Probe:** read Android's documentation, at the probe's `targetSdk` of 35 and the two
    phones' API levels from D2, for each rule this plan relies on:
    1. the periodic job's minimum interval;
    2. the foreground-service types `dataSync` and `shortService`, their time limits, and what
       each requires in the manifest at `targetSdk` 35;
    3. the rule on starting foreground work from the background on Android 12 and later, WITH
       its list of exemptions (a Pass 2 reviewer recalls exact alarms, a battery-optimization
       exemption and high-priority push; none of that is verified);
    4. whether the Jetpack scheduler runs on the platform job scheduler at API 26 and above (if
       it does, the probe uses the platform API directly and adds no dependency);
    5. the allow-while-idle alarm: how often it may fire in Doze, and whether an exact alarm
       needs a permission the probe must declare (sweep G names that permission; the plan had
       dropped it);
    6. the boot receiver: when it is delivered, and whether the app's storage is writable
       before the phone is first unlocked after a reboot;
    7. whether a force-stop cancels an app's jobs and alarms (the claim note's "do not
       force-stop" rests on it);
    8. local-network service announcement and discovery from the background, and the
       permission it needs (MR.4).
  - **Success criteria:** each of the eight confirmed with a URL, or corrected in § Grounding
    and in the task that relied on it, with the correction logged. A rule that cannot be
    sourced is marked unsourced and the experiment that needs it measures it instead.
  - **Disposition:** `throwaway` (reading only).

**Done when:** D1–D4 are answered in the runbook, and any answer that changes an experiment has
changed it here first, with a Review Log line.


### The probe app (ids MR.Pa–MR.Pd added in Pass 1, MR.Pe and MR.Pf in Pass 2; nothing is renamed)

Verified Assumption 1 is why these exist. The probe is spike code under the skill's Discovery
Exemption: it produces numbers, ships in no artifact, and is removed in the close-out. It is
still kept to three files per part, and the one piece whose error would become a design input
(the arithmetic in `summarize.py`) is checked against a known answer before any real log is read.
Order: MR.Pa, MR.Pb, MR.Pe, MR.Pc, MR.Pd, MR.Pf.

- [ ] **MR.Pa The probe module installs beside both apps and logs every start.** A third
  dev-only module, `applicationId` `ing.croft.probe`. One Kotlin file holds a launcher screen
  that arms the wake sources, a periodic job, an allow-while-idle alarm, a boot receiver, and
  the log writer. `targetSdk` is 35, the social module's own (Verified Assumption 2), because
  service-type rules depend on it. The log is lines of three kinds, each carrying time since
  boot, wall time (subject to Open Question 15 for the Pixel), battery level and charging or
  not: a START line (which source fired, standby bucket, posture), a TICK line every few
  seconds while the process is alive, and a STOP line where the platform gives a stop signal
  (a job does; an alarm receiver does not). A line written at start cannot say how long the
  process was allowed to run, which the first draft asked of it: the window's length is the
  last TICK minus the START, reported as a lower bound. Every log file opens with a header:
  format version, the probe's commit, the device row from D2, and the boot count. A reboot
  shows as a boot-receiver START with a new boot count, or, if D4 item 6 finds the receiver
  cannot write before first unlock, as a gap closed by the next line's lower time since boot.
  **Call chain:** the operating system's scheduler → job service / alarm receiver / boot
  receiver in `Probe.kt` → the line writer → a file in the app's own storage → `adb` read-out.
  **Wiring check:** on the Samsung, the command D1 confirmed for forcing a job to run produces a
  new line naming the job as its source; the launcher screen opening produces a line naming the
  launcher. (No automated test: Discovery Exemption; the line format is exercised by MR.Pd's
  fixture.)
  **Depends on:** D1, D2, D4.
  **Write-set:** (1) the module skeleton, one atomic unit: `android/settings.gradle.kts`,
  `android/probe/build.gradle.kts` with its `android/probe/gradle.lockfile` (the social module
  locks its dependencies the same way), `android/probe/src/main/AndroidManifest.xml`;
  (2) `android/probe/src/main/java/ing/croft/probe/Probe.kt`; (3) `README.md` (one line beside
  the `android/social` description).
  **Risks:** a new module breaks `make gate` or the calling app's build; the probe's own logging
  holds the phone awake and inflates what it measures (the writer takes no wake lock of its own
  and the entry says so; the TICK interval is chosen in D4's light and recorded); a process
  killed mid-write leaves a truncated last line, which `summarize.py` must count and skip, not
  crash on (MR.Pd's fixture has one).
  **Done when:** *Behavioural:* both phones carry the probe beside the two apps, and a forced
  job, a forced alarm and a reboot each leave a line. *Verification:* `make gate` green under
  the pinned toolchain, then the three forced starts on the Samsung with the log pulled and read.
  **Validation:** moderate. **Disposition:** `throwaway` at close-out. [device: android x2]
- [ ] **MR.Pb The three postures.** The probe can be put into each posture MR.1 names: default;
  battery-optimization exemption requested through the system's own screen; a foreground service
  of the type D4 confirmed. Every line records the posture.
  **Call chain:** launcher screen in `Probe.kt` → the system's exemption screen, or the
  foreground service's start → the same line writer.
  **Wiring check:** on the Samsung, each posture is entered from the launcher and the next line
  records it; the system's own battery screen agrees with what the line says.
  **Depends on:** MR.Pa, D4.
  **Write-set:** `android/probe/src/main/java/ing/croft/probe/Probe.kt`,
  `android/probe/src/main/AndroidManifest.xml`.
  **Risks:** a foreground service type the platform refuses to start from the background
  (D4); an exemption left granted after the run (the journal entry and the rollback list it).
  **Done when:** *Behavioural:* a person can put either phone into each of the three postures
  and see which one it is in. *Verification:* `make gate` green; the three postures entered and
  read back on the Samsung.
  **Validation:** moderate. **Disposition:** `throwaway`. [device: android=samsung]
- [ ] **MR.Pc Link timing from a granted window.** When a start source fires, the probe times
  each step of: start the link, add the saved peer, wait for the peer, send one sealed-size
  artifact and receive one, shut down.
  **Call chain:** job or alarm in `Probe.kt` → `LinkTiming.kt` → generated Kotlin `GossipLink`
  → `ffi/src/link.rs` `start` (:91), `add_peer` (:139), `wait_for_peer` (:183), `broadcast_sealed`
  (:197), `next_artifact` (:214), `shutdown` (:233) → `ports/transport-iroh`.
  **Wiring check:** with the second phone's probe in the foreground on the same Wi-Fi, a forced
  job on the first leaves a line with five step times and the artifact's arrival on the second.
  **Depends on:** MR.Pa, MR.Pe (without it the probe has no `libcroft_ffi.so` on a phone and
  this part's wiring check fails with an unsatisfied-link error, while `make gate` stays green
  because JVM tests load the host library), D3. If D3 answers no for every background start,
  this part times a foreground start only and MR.2 says so.
  **Write-set:** `android/probe/src/main/java/ing/croft/probe/LinkTiming.kt`;
  `android/probe/src/main/java/ing/croft/probe/Probe.kt`.
  **Risks:** the peer's port changes whenever its process restarts (Verified Assumption 5), so
  "a saved peer" means a peer whose process has stayed up since the address was saved; the entry
  states that. No change is made to `ports/transport-iroh` or `ffi` in this plan.
  **Done when:** *Behavioural:* one forced start yields the wall time of every step.
  *Verification:* `make gate` green; one forced start on each phone with the other listening.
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
  TICK or START lines on either side show the phone was up and unplugged. Each read-out records
  in the entry, from adb: build fingerprint, boot count, battery level, and both phones' clocks
  against the laptop's.
  *Reruns and disagreement:* a rerun adds a new dated table and never replaces an earlier one;
  each table says which run is current for the test-rig plan's M1.2c; two runs that disagree
  get a line in the runbook saying so, and both stay.
  **Call chain:** `adb` read-out → a log file committed under `ops/real-constraints/logs/` →
  `summarize.py` → the row pasted into `docs/PLATFORM-POSTURE.md`.
  **Wiring check:** `python3 ops/real-constraints/summarize.py --self-check` reads the committed
  known-answer cases in `ops/real-constraints/fixtures/known-answers.log` (hand-written logs,
  each with its answer worked out by hand in its header: an overlap pair; a run cut by a reboot
  and a charging interval, whose valid hours are stated; a run under the void threshold; a
  truncated last line; a set of step times; a drain) and fails if any figure differs. Watched
  failing once by editing one fixture line.
  **Depends on:** MR.Pa, MR.Pb, MR.Pc (the three line formats; a later change to the format,
  as in MR.4, raises the format version and adds a case here in the same commit).
  **Write-set:** `ops/RUNBOOK-real-constraints.md`, `ops/real-constraints/summarize.py`,
  `ops/real-constraints/fixtures/known-answers.log` (all cases in one file).
  **Risks:** a wrong overlap figure becomes the answer to "is phone-to-phone a product posture";
  clock difference between the two phones shifts the overlap (each read-out records both phones'
  clocks against the laptop's and the entry states the difference).
  **Done when:** *Behavioural:* any table row can be recomputed from a committed log by one
  command. *Verification:* the self-check passes and was seen to fail.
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
  **Wiring check:** on the Samsung, the probe's launcher screen shows the result of one call
  into the library (the link's address card) and not an unsatisfied-link error; `git status`
  after `make ffi-android` shows no untracked `.so`.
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
  Pass 2; waits on Open Question 15).** croft is a public repository
  (`gh repo view CroftCommunity/croft --json visibility` → `PUBLIC`, 2026-12-21). A raw system
  battery dump describes the whole phone, not the probe, and the Pixel is the owner's personal
  phone. `ops/real-constraints/extract_battery.py` (standard library only) reads a raw dump
  held outside every repository and writes only the rows the owner's answer allows; the raw
  dump is never committed and is deleted after the entry's figures are confirmed.
  **Call chain:** `adb` read-out to a directory outside every working tree →
  `extract_battery.py` → the extract committed under `ops/real-constraints/logs/` →
  `summarize.py` → MR.6's table.
  **Wiring check:** `python3 ops/real-constraints/extract_battery.py --self-check` runs the
  filter over a hand-written fixture dump in the format D1 recorded, containing rows for other
  package names, and fails if any package name other than the probe's appears in the output.
  Watched failing once by loosening the filter.
  **Depends on:** D1 (the dump's format); Open Question 15 (what may be kept).
  **Write-set:** `ops/real-constraints/extract_battery.py`,
  `ops/real-constraints/fixtures/battery-dump-known-answer.txt`,
  `ops/RUNBOOK-real-constraints.md` (the read-out step that names where the raw dump sits and
  when it is deleted).
  **Risks:** a filter written against a guessed format passes its own fixture and leaks on the
  real dump, so the fixture is written from D1's recorded format and the first real extract is
  read line by line by the session before it is staged; the extract may lack what MR.6 needs,
  in which case MR.6 reports drain from the probe's own battery-level column only and says so.
  **Done when:** *Behavioural:* no commit under this plan can carry a line about an app other
  than the probe. *Verification:* the self-check passes and was seen to fail; the first staged
  extract was read in full.
  **Validation:** narrow. **Disposition:** `keep-as-fixture`.


### The experiments

- [ ] **MR.0 The owner sees what works today (owner decision of 2026-12-21: "b", alongside the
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
     failed; (c) the line does not appear.
  (3) *Not found again.* The stopped app is opened. The message from step 2 has not arrived and
     does not arrive, and the two phones exchange nothing until the codes are exchanged again.
     The runbook calls this "expected, and not a defect" (line 275); the entry keeps that word
     and records it as a known limit of today's app.
  *Output:* a dated, owner-witnessed entry in the S2 runbook; `Verified (rung A, two named
  phones, witnessed)` for what works, and the two known limits recorded as the baseline the
  delivery engine is measured against.
  (The numbered steps are written `(1)`, not `1.`, so the device queue reads this task as one
  item.) [device: android x2]
  **Call chain:** the owner's thumbs → `SocialActivity` → `SocialSurface.pairWith`
  (`SocialSurface.kt:147`) and `send` (:85) → `GossipLink.broadcastSealed` (`ffi/src/link.rs:197`)
  → the far phone's `pumpFor` (`SocialSurface.kt:188`). No code changes.
  **Wiring check:** the delivery-engine plan's first release run on two phones (M2.6) names
  this entry as its "before" (the hand-off was one-sided until the cross-plan re-check of
  2026-12-21 made it two-sided; if M2.6 does not cite the entry when this task starts, the
  entry is unconnected and that is a defect to raise, not to work around).
  **Depends on:** the owner's time; a claim on both phones. Nothing in this plan. Whether it may
  run before the parent is ACCEPTED is Open Question 1.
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
  owner's confirmation.
  **Validation:** moderate (a person exercises the real app). **Disposition:** `keep-as-fixture`.
- [ ] **MR.1 Wake budget per posture.** Default; battery-optimization exemption granted; a
  foreground service (dataSync or shortService type, never location). Samsung and Pixel. Fast:
  forced idle and forced standby bucket give worst-case numbers. Real time: one run of a day or
  two for typical numbers. *Output:* windows per day, window length, bucket over time → the
  test rig's wake model (test-rig M1.2c); the posture setting's honest strings.
  [device: android x2]
  **Call chain:** OS scheduler → `Probe.kt` start sources → wake log → `summarize.py` → a table
  under `docs/PLATFORM-POSTURE.md` § Android.
  **Wiring check:** the table's figures recompute from the committed logs (`summarize.py` on the
  run's files); the table is cited by test-rig M1.2c (the part that takes MR.1's and MR.3's
  numbers in; M1.1 only defines the model's shape) as the source of its wake model's default
  parameters.
  **Depends on:** MR.Pa, MR.Pb, MR.Pd; D1 (forced idle and forced bucket). The real-time run
  needs the Pixel for one to two days (Open Question 2).
  **Write-set:** `docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md`,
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
  many windows a day the OS granted and how long each was, worst case and typical.
  *Verification:* the table row equals `summarize.py`'s output on the committed logs; `n` and
  the device row from D2 are stated.
  **Validation:** broad (real devices, real time). **Disposition:** `keep-as-fixture`.
- [ ] **MR.2 Connect and sync inside one window.** Cold iroh endpoint from a granted window,
  connect to a saved peer, pull a small range, disconnect. Fully fast. *Output:* wall time per
  step; whether it fits a maintenance window or a job → the offer-session shape (M1.3).
  [device: android x2]
  *Stand-in, stated:* no range pull exists in today's code (Verified Assumption 6), so "pull a
  small range" is one sealed-size artifact sent and one received. The entry says so, and
  delivery-engine M1.13 re-times the real pull when it exists.
  **Call chain:** as MR.Pc.
  **Wiring check:** the step times in the table recompute from the committed log; the table is
  cited by delivery-engine M1.3 where it sizes the offer session.
  **Depends on:** MR.Pc, D3, MR.Pd.
  **Write-set:** `docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md`,
  `ops/real-constraints/logs/`.
  **Risks:** a first bind after a cold process start includes library loading; both the cold and
  the warm figure are recorded. The listening phone must be awake, so this measures one side's
  cost, not a meeting of two sleeping phones (that is MR.3).
  **Done when:** *Behavioural:* the plan can say whether bind, connect, exchange and shutdown fit
  inside one granted window in each posture, on each phone. *Verification:* table equals the
  script's output; `n` at least ten starts per posture per phone.
  **Validation:** broad. **Disposition:** `keep-as-fixture`.
- [ ] **MR.3 How often two phones are awake together.** Both backgrounded 48 h, windows logged on
  each, overlap computed; variant with one phone foreground. No fast variant: this is the OS's own
  timing. Bluetooth as a wake is a note only. *Output:* P(both awake) per posture pair, expected
  hours to first overlap → whether phone-to-phone with no helper is a product posture or a demo.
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
  found 48 hours in. The Pixel for 48 hours (Open Question 2).
  **Write-set:** `docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md`,
  `ops/real-constraints/logs/`.
  **Risks:** one run is one sample of two particular phones in one house; the row says `n = 1`
  and the parent's proxies table already says the test environment does not mirror real people.
  The two phones' clocks differ; the read-out records the difference. Another session opening
  the probe or using the Samsung changes its bucket, and any adb use puts it on a cable, which
  charges it; so the claim is held for the whole 48 hours (Delivery shape item 4, Open Question
  3) and any charging the log shows is excluded all the same. An interrupted run is not a
  finding: fewer than 24 valid hours voids it (MR.Pd).
  **Done when:** *Behavioural:* the plan can state, for the default pair, how often both phones
  were awake together and how long until the first time, over how many valid hours; and says
  plainly which pairs were not run. *Verification:* table equals the script's output on the two
  logs, valid hours and `n` printed.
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
  discovery with the platform's own API from the probe, foreground and background. Reconnecting
  after a reboot is recorded as "not measurable until M2.1's stable port" and handed to M2.1.
  If the first step finds the port unchanged, the bound falls away, reboot reconnection is
  measured here, and agent decision 10 is withdrawn in the same commit.
  **Call chain:** `Probe.kt` (announce and discover through the platform API; reconnect through
  `LinkTiming.kt`) → wake log → table.
  **Wiring check:** the table is cited by delivery-engine M2.1, which already lists MR.4 as a
  gate, and by test-rig M1.2c for the address-change event's default timing.
  **Depends on:** MR.Pa, MR.Pc, MR.Pd; D1, D3.
  **Write-set:** `android/probe/src/main/java/ing/croft/probe/Probe.kt`,
  `docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md` (with its log, one unit). If
  the announce and discover lines change the log format, the format version is raised and a
  case added to MR.Pd's fixture as a separate commit before this one.
  **Risks:** local-network announcement may need a permission the probe must declare (D4 item
  8 reads which), and a
  permission the social app would have to justify later (the manifest's own comment refuses
  unjustified ones); the entry records exactly what was declared and why. A home router that
  never changes a lease makes "DHCP change" a forced renewal, and the entry says how it was
  forced.
  **Done when:** *Behavioural:* the plan can say which way of finding a peer again works with
  the app in the background on each phone, and which is impossible today for a reason in our own
  code. *Verification:* a dated table with one row per event per phone, `n` stated.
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
  **Depends on:** a claim on both phones; D1. No probe code. The Pixel (Open Question 2).
  **Write-set:** `docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md`.
  **Risks:** some phones isolate hotspot clients from the host or from each other; with two
  phones only host-to-client is tested, and client-to-client is recorded as not tested. Turning
  mobile data off on the owner's personal phone is journalled and restored.
  **Done when:** *Behavioural:* the plan can say whether two phones with no internet and no
  relay exchange a message over one phone's hotspot, and what happens to the address when the
  network is torn down and rejoined (and when the hotspot moves to the other phone, if D1 finds
  both can host). *Verification:* a dated entry with the screens' own counts
  (`peers=`, `timeline=`) from both phones, as the S2 runbook records them.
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
  **Depends on:** MR.3's run (same 48 hours); D1; MR.Pf; Open Question 15.
  **Write-set:** `docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md`,
  `ops/real-constraints/logs/`.
  **Risks:** if the system's battery statistics reset when the phone is charged (unsourced; D1
  reads it), the system's figures are usable only for a phone that was never charged during the
  run. That can be arranged for the Samsung and not for the Pixel, the owner's daily phone, so
  the Pixel's drain comes from the probe's own battery-level column over its uncharged hours
  and is labelled so. The probe's cost is not the future app's cost, and the row is labelled as
  the cost of waking, not of the product. A raw dump describes every app on the phone and
  croft is public: see MR.Pf and Open Question 15.
  **Done when:** *Behavioural:* the plan can state the drain for the measured posture over the
  same valid hours the overlap was measured. *Verification:* table equals the script's output
  on the committed log and extract; no raw dump is in the repository
  (`git log --stat -- ops/real-constraints/logs/` read in full).
  **Validation:** broad. **Disposition:** `keep-as-fixture`.
- [ ] **MR.7 OEM app-sleeping.** Forced restricted state first; then the app unopened on the
  Samsung for several real days, once. Whether a date change moves usage-based ranking or
  Samsung's sleeping-apps is unknown and is itself measured here. *Output:* → the honest posture
  notice.
  [device: android=samsung]
  **Call chain:** as MR.1; the probe is installed, armed, and then not opened.
  **Wiring check:** the finding is cited by the social-app plan where it writes the posture
  notice (its task A5a gates on MR's numbers), and it answers the parent's open question 14.
  **Depends on:** MR.Pa, MR.Pb, MR.Pd; D1 (the restricted-state command); MR.1 done first.
  **Write-set:** `docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md`,
  `ops/real-constraints/logs/`.
  **Risks:** the Samsung is the standing test phone for every repository. Whether it is held
  exclusively for the several days, or shared with other sessions whose adb use charges it and
  changes its screen-on time (those hours then logged and reported, the result labelled
  "phone in shared use"), is Open Question 3; the claim is held for the duration either way
  (Delivery shape item 4). The date change runs last, only under an exclusive claim, is
  journalled before it is made, and is undone by the restore block with the phone's automatic
  time restored; if the Samsung cannot be had exclusively, the date-change variant is recorded
  as not run.
  **Done when:** *Behavioural:* the plan can say what the Samsung does to an app nobody opens,
  after how long, what state the app is in when next opened, and whether changing the date
  hurries it. *Verification:* dated table, raw log committed, parent open question 14 answered
  in one sentence.
  **Validation:** broad. **Disposition:** `keep-as-fixture`.
- [ ] **MR.8 iOS, by reading.** No iPhone is registered. Background refresh and processing
  budgets, silent-push limits, local network, Bluetooth with state restoration. *Output:* the
  plan states the iOS options honestly (foreground-only exchange plus opportunistic sync;
  Bluetooth proximity; a content-free wake hint as a declared helper). Rung C.
  No device.
  **Call chain:** none; reading Apple's developer documentation and sweep G's iOS section.
  **Wiring check:** the iOS paragraph is cited by the parent's proxies table row for iOS and by
  the helpers plan ("MR.8 states what iOS grants").
  **Depends on:** nothing.
  **Write-set:** `docs/PLATFORM-POSTURE.md`.
  **Risks:** documentation states policy, not behaviour; every sentence is tagged `Design`
  (rung C) and none is written as measured. The iOS section already there (from line 34) is extended, not
  rewritten, and the promise above it (owner decision, 2026-08-11) is untouched.
  **Done when:** *Behavioural:* a reader can see which three iOS options exist for an app with
  no server and no push, and what each cannot do. *Verification:* each claim in the new
  paragraph carries its source URL.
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
  **Depends on:** MR.0–MR.8. **Write-set:** this plan; the probe's removal as one unit (the
  module directory, its `settings.gradle.kts` line, its rows in
  `env/build-croft-ffi-android.sh` and `.gitignore`); `README.md`. **Done when:** *Behavioural:* `main` carries the numbers and their logs and no
  probe code. *Verification:* `make gate` green after the removal; `grep -rn 'ing.croft.probe'`
  over the repository finds only this plan, the runbook and the changelog.

**Exit.** A dated table per experiment in `docs/PLATFORM-POSTURE.md`, each row `Measured (rung A
on the named device; n = runs and valid hours stated)`, MR.8 `Design` (rung C); the wake
model's parameters handed to the test-rig plan's M1.2c, and the address-change timing from MR.4
to the same part.

## Open Questions

Owner-owned, to be walked by the main session one per message:

1. **BLOCKING — May any of this start before the parent plan is ACCEPTED?** The header says
   this plan waits on nothing and parent decision 41 says the owner-witnessed run "gates
   nothing", while the family's queue puts the phone experiments after the parent's ACCEPTED.
   Rationale: it decides whether MR.0 and Phase 0 can run now. Recommendation: MR.0 and the
   reading tasks (D1, D3, D4, MR.8) may run now; the probe module waits for this plan's Pass 3.
2. **PHASE-GATED (MR.1 real time, MR.3, MR.5, MR.6) — Will the owner lend the Pixel for
   unattended runs of up to 48 hours, with a probe app installed, a battery exemption granted
   and removed, and mobile data switched off for the hotspot test?** Rationale: the Pixel is the
   owner's personal phone, borrowed per run, and MR.3 cannot be done with one phone.
   Recommendation: yes for one 48-hour window chosen by the owner; if not, MR.3 and MR.6 are
   recorded as not run and phone-to-phone with no helper stays an open question.
   Added in Pass 2, the same question made honest: (a) the Pixel will be charged in 48 hours,
   so "unattended and off the cable" was never achievable; charging hours are excluded and the
   valid hours reported; (b) one window measures one posture pair (default on both phones);
   every other pair is reported as not run unless the owner offers more windows, and how many
   is the owner's to say; (c) the phone may take an OS update or reboot in the window, which
   the log shows and the figures exclude.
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
4. **ADVISORY — Is one 48-hour sample enough to call phone-to-phone with no helper "a product
   posture or a demo"?** Rationale: `n = 1` on two phones in one house. Recommendation: treat
   the result as the direction and repeat once after the queue exists (M4.5 already holds
   real days).
5. **ADVISORY — Sibling plans cite line ranges of `docs/PLATFORM-POSTURE.md` that this plan's
   tables will move.** Not an owner decision; the delivery-engine and helpers plans should cite
   that file by section heading. (The other half of this item, that no sibling cited MR.0's
   baseline, was settled in the cross-plan re-check: delivery-engine M2.6 is the reader.)

15. **BLOCKING (before any log or dump from the Pixel is committed: MR.1 real time, MR.3,
    MR.6) — What may this plan publish about the owner's personal phone?** Added in Pass 2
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

Decided by agent (override any of these):

6. Decided by agent: the probe is a third dev-only Gradle module in croft, `android/probe`,
   because `android/social` already sets that pattern, the probe needs the same shared library
   for MR.2, and `make gate` picks a module up with no new wiring.
7. Decided by agent: the probe is throwaway spike code removed at close-out, while the runbook,
   the script and the raw logs are kept, because the numbers must be re-derivable and the
   product's own instrumentation is the tracing sink in the test-rig plan (parent decision 6
   item 4), not this app.
8. Decided by agent: the probe uses the platform's job and alarm interfaces directly and adds no
   scheduling library, provided D4 confirms the library sits on the same platform scheduler;
   otherwise the library is added and the reason recorded.
9. Decided by agent: MR.2's "pull a small range" is one artifact each way, because no range pull
   exists until M1.13; the real pull is re-timed there.
10. Decided by agent: MR.4 does not change `ports/transport-iroh` to bind a fixed port; reboot
    reconnection is recorded as not measurable with today's code and handed to M2.1, because a
    fixed port is M2.1's own work and building it here would be queue-side code this plan
    promises not to write. (Pass 2: this rests on an inference about the port, which MR.4's
    first step now observes; if the port does not change, this decision is withdrawn.)
11. Decided by agent: real-time runs are off the USB cable with logs pulled afterwards, because
    a charging phone does not doze; D1 confirms or corrects this.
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
    restrictive default while the owner's decision is pending, not the decision.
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

## Execution Log

(empty)

## Next pass

Paste: `/phase-plan pass3 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-real-constraints.md`

1. **Plan path:** as above. **Pass file:** `skills/phase-plan/pass3.md`.
2. **Base commit:** croft `origin/main` `a5a154f` (croft #38 merged); re-check with
   `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft rev-parse origin/main`
   after a fetch. Worktree `worktrees/drystone-apply/croft`, branch `claude/drystone-apply`,
   HEAD `4a7cb92` before this pass's edits; croft pull request #39 and discovery #89 are open
   and carry the family's plan work (plans only; the work itself gets
   `worktrees/real-constraints/croft`).
3. **Commit OK:** none standing. The main session commits plan edits; pushes, pull requests and
   merges are asked for.
4. **Locked decisions:** parent decisions 37 (measure before the queue is shaped), 38 (a fast
   variant plus one real-time confirmation), 40 (MR beside MH), 41 (the owner-witnessed
   baseline gates nothing); the owner's (b) moving push to M5.5 and the multi-day hold to M4.5.
   Task ids MR.0–MR.9, MR.Pa–MR.Pf and D1–D4 are fixed.
5. **Open items:** Open Question 1 (BLOCKING, in the owner's walk: what may start before
   ACCEPTED); 15 (BLOCKING before any Pixel data is committed: what may be published about the
   owner's phone); 2 and 3 (PHASE-GATED: the Pixel's window and how many; how long the Samsung
   may be held); 4 and 5 (ADVISORY); agent decisions 6–14 and 16–25 open to override; D1–D4
   unanswered.
6. **Risk targets for the quality gates:** (a) this plan has no automated wiring tests except
   the two self-checks (`summarize.py --self-check`, `extract_battery.py --self-check`); is each
   device "wiring check" specific enough that a second person would know it failed; (b) both
   self-checks must be watched failing, and the plan says by what edit; is that edit a real
   mutation of the thing that matters (the void rule, the charging exclusion, the filter);
   (c) MR.Pf's filter is written against a format D1 has not yet recorded, so its fixture
   cannot be written before D1: is the ordering stated tightly enough; (d) the probe is exempt
   from test-first as spike code, yet its log format is a contract `summarize.py` depends on:
   should the header and line format have a check of their own; (e) MR.Pd depends on MR.Pa to
   MR.Pc while MR.Pa's done-when needs the log "pulled and read": is there a step that can pass
   with the wrong format; (f) the void threshold (half the planned hours) and the TICK interval
   are the session's numbers, not measured ones; (g) the multi-day claim relies on other
   sessions reading the claim file; nothing enforces it.
7. **Deliverable and done-when for Pass 3:** the quality gates applied to every task, with a
   `### Pass 3: Quality Gates` entry; done when each task's verification can fail for the reason
   it names, and Open Questions 1 and 15 are answered or still explicitly blocking.
