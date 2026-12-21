# Real constraints — what the phones actually allow, measured before the queue is shaped

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. Pass 1 and its gap-analysis step done 2026-12-21;
next Pass 2. This is one plan of a family; it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestone MR. Feeds the test rig's wake model (MH) and the delivery engine (M1.3, M2.1).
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

Checked 2026-12-21 against the worktree at `739c50a` (croft `origin/main` `97c41eb`). Anything
not listed here is unverified and is carried by a discovery task or an open question.

1. **The social app has no background component.** `android/social/src/main/AndroidManifest.xml`
   declares two permissions (`INTERNET`, `ACCESS_NETWORK_STATE`, lines 22–23), one activity, and
   no service, receiver or job (`grep -nE 'service|receiver'` on the manifest: 0 hits;
   `grep -rnE 'Service|WorkManager|AlarmManager|BroadcastReceiver' android/social/src/main`:
   0 hits). So MR.1, MR.3, MR.6 and MR.7 cannot be measured with the existing app; they need the
   probe app (tasks MR.Pa–MR.Pd).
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
   library through JNA (`android/social/build.gradle.kts:53-54, 101`).
5. **The social transport binds no fixed port and contacts no relay.**
   `ports/transport-iroh/src/transport.rs:188-193`: `Endpoint::builder(presets::Minimal)` with
   `.relay_mode(RelayMode::Disabled)` and a bare `.bind()`. A restarted process therefore comes
   back on a new port; a saved address of a restarted peer is stale by construction (this is what
   delivery-engine task M2.1 fixes). It bounds what MR.4 can measure with today's code.
6. **No range pull exists today.** `ffi/src/link.rs` exposes broadcast and receive of whole
   artifacts only; reconciliation is delivery-engine task M1.13. MR.2's "pull a small range" is
   therefore measured with a stand-in (see MR.2).
7. **What the current app does on restart.** `ops/RUNBOOK-s2-two-device-sealed-chat.md:275`:
   "the swarm does not survive a restart … the pairing code must be exchanged again". This is the
   second failure MR.0 shows the owner. Rungs 1–6 are recorded there as run 2026-09-08/09.
8. **What the current app shows after a send with nobody listening.**
   `android/social/src/main/java/ing/croft/social/SocialSurface.kt:85-92`: with a link, `send()`
   folds the line locally "so the sender sees their own line at once", then broadcasts. No
   string containing "sent" marks a message (`grep -rnE '"[^"]*(sent|Sent)[^"]*"'
   android/social/src/main`: 2 hits, both in `Rendering.kt:209,213`, about removal exposure).
   The first failure MR.0 shows is therefore "the line appears in the sender's timeline with
   nothing saying it did not arrive", not a screen that says "sent".
9. **`docs/PLATFORM-POSTURE.md` records no measurement.** Its Android section is lines 67–73
   (Doze, app-standby, OEM killers named; "FCM as the wake path"); the push dependency is lines
   86–96. No number appears in either.
10. **The phones.** `CroftC/.claude/TESTBED.md:41-42`: Samsung SM-S947U1, the standing test
    phone, no SIM, Wi-Fi only; Pixel 9 Pro, the owner's personal phone, borrowed per run, the
    only one with mobile data. No iOS device is registered (`TESTBED.md:178`). TESTBED records
    no Android or One UI version for either phone (`grep -nE 'Android [0-9]+|One UI|API [0-9]+'`:
    0 hits); D2 reads them.
11. **The device-queue tag grammar.** `CroftC/.claude/bin/device_queue.py:19,129`: an item is
    `TOKEN`, `TOKEN x N`, `TOKEN × N` or `TOKEN=NAME`; `[device: android x2]` and
    `[device: android=samsung]` both parse.
12. **The sibling tasks this plan feeds exist under the ids it names.** test-rig plan: M1.1 (the
    scenario's wake model), M1.2 (the clock driven by it); MH.2 is the invariant checker and
    takes no wake numbers; MH.8 is the tracing sink. delivery-engine plan: M1.3, M2.1, M4.3,
    M4.5, M4.8. helpers plan: M5.5. social-app plan: A5. (Ids only: the siblings were being
    edited by their own Pass 1 on the same day, so their line numbers are not cited.)

Not verified, carried elsewhere: every adb, dumpsys and `cmd` invocation (D1); the platform
rules quoted from sweep G in § Grounding (D4); whether a process started by a job or an alarm can
load `libcroft_ffi.so` and bind a socket (D3). Failure behaviour of the forced-state commands is
not observed live.

## Documentation Impact

Reverse-searched 2026-12-21 for every file this plan adds or changes (terms and counts in the
Review Log).

1. `docs/PLATFORM-POSTURE.md` — gains a dated "Measured" table per experiment under the Android
   section, and the iOS options from MR.8 under the iOS section. Each table lands with the task
   that produced it (MR.1 to MR.8), not at the end. Referenced from 8 croft files (`README.md`,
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
4. `ops/real-constraints/` — NEW (MR.Pd): `summarize.py`, known-answer fixtures, and the raw
   wake logs each run commits. Grepped `ops/real-constraints`: no references.
5. `android/probe/` — NEW (MR.Pa), removed again in the close-out. Grepped `android/probe` and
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
   D1–D4's findings (MR.Pa–MR.Pd); (b) the results, one commit per experiment, each carrying its
   raw log and its table; (c) the close-out, which removes the probe module.
3. **Gates.** croft's declared gate is `make gate`, run under the pinned toolchain
   (`PATH="$HOME/.rustup/toolchains/1.97.1-aarch64-apple-darwin/bin:$PATH"`, never bare `cargo`);
   CI runs `gate`, `core-purity`, `ports-and-ffi`, `shell-apple`, `security / deps`,
   `security / secrets`. The probe module joins `./gradlew testDebugUnitTest` by being in
   `settings.gradle.kts` (Verified Assumption 3).
4. **Device runs.** Each needs a claim file `CroftC/.coordination/claims/testbed--samsung.md`
   (and `testbed--pixel.md` when the Pixel is used), then `bash .claude/bin/device-queue.sh
   --have samsung` (or `samsung,pixel`). The Pixel is asked for per run. For the runs that last
   days (MR.1 real time, MR.3, MR.6, MR.7) the claim is held only for set-up and read-out; the
   claim file says a probe is installed and must not be opened or force-stopped, and that the
   phone must be off the cable.
5. **Calendar.** MR.0 needs the owner in person with both phones for about twenty minutes. MR.3
   and MR.6 need both phones for 48 hours, off the cable. MR.1's real-time run is one to two
   days. MR.7's real-time run is several days on the Samsung. Nothing else in the family waits
   on these.
6. **Where unattended work runs.** On the phones only. No server, no scheduled job on the
   laptop, no network service; the logs are pulled by adb at read-out.
7. **Rollback.** Uninstall `ing.croft.probe` from both phones and restore every setting the run
   changed (the journal entry lists them). Results documents are reverted by reverting their
   commit. The probe touches neither `ing.croft.social` nor `ing.croft.call` data; no run uses
   `adb install -r` over an installed app (`TESTBED.md` § Devices).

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
(15-minute floor), an allow-while-idle alarm and boot receivers; on Android 12+ a
battery-optimized app cannot start foreground work from an alarm or a job. Wakes that come with
location permission do not transfer to a messenger. On iOS, with no server and no push, two
suspended phones have no way to wake each other. `docs/PLATFORM-POSTURE.md:67-73` names Doze,
app-standby and OEM killers and records no measurement (lines 86–96 are the push dependency).
The platform rules in this paragraph are sweep G's and are confirmed by D4 before any
experiment relies on them.

**Tasks.** Each states its fast variant (forced state or clock) and whether a real-time run is
needed (plan decision 38). Exact adb commands are confirmed against Android's documentation and on
both phones by discovery task D1 before any experiment uses one. Each task carries its own
`[device: …]` tag (the device queue reads one tag per line); TESTBED claim and `bash .claude/bin/device-queue.sh --have samsung` first.

### Phase 0 — Discovery (no probe code)

These answer what the experiments below assume. Read-only; findings go into Verified Assumptions
and into `ops/RUNBOOK-real-constraints.md` when MR.Pd creates it.

- [ ] **D1: Which commands force each state, on these two phones?**
  - **Probe:** read Android's developer documentation for testing Doze and App Standby, the
    standby-bucket and restricted-state commands, the battery "unplug" simulation and
    `batterystats`; then run each command's own help on both phones (read-only invocations) and
    record what each prints. Record also whether a phone on a USB cable counts as charging for
    Doze, since a charging phone does not doze.
  - **Success criteria:** a table of state → exact command → documentation URL → the output on
    the Samsung and on the Pixel, with the commands that are refused on a non-rooted user build
    marked as refused.
  - **Disposition:** `keep-as-fixture` (the table opens `ops/RUNBOOK-real-constraints.md`).
- [ ] **D2: What exactly are the two phones?** `[device: android x2]`
  - **Probe:** `adb shell getprop` for Android release, API level, security patch and build; the
    One UI version on the Samsung; whether a freshly installed app is battery-optimized by
    default on each.
  - **Success criteria:** one row per phone, dated; every later table cites it.
  - **Disposition:** `keep-as-fixture`.
- [ ] **D3: Can a process started by a job or an alarm load the shared library and bind a
  socket?**
  - **Probe:** read how `android/social/build.gradle.kts:49-101` packages `libcroft_ffi.so` and
    the generated Kotlin, and Android's documentation on network access from a job and from an
    alarm receiver in each posture.
  - **Success criteria:** yes or no per start source and posture, with the source. If no for
    every background start, MR.2 is measured from a foreground start only and says so.
  - **Disposition:** `throwaway` (reading only).
- [ ] **D4: Are the platform rules this plan quotes from sweep G true for these API levels?**
  - **Probe:** read Android's documentation for: the periodic job's minimum interval; the
    foreground-service types `dataSync` and `shortService` and their time limits; the rule on
    starting foreground work from the background on Android 12 and later; whether the Jetpack
    scheduler runs on the platform job scheduler at API 26 and above (if it does, the probe uses
    the platform API directly and adds no dependency).
  - **Success criteria:** each rule confirmed with a URL, or corrected in § Grounding with the
    correction logged.
  - **Disposition:** `throwaway` (reading only).

**Done when:** D1–D4 are answered in the runbook, and any answer that changes an experiment has
changed it here first, with a Review Log line.


### The probe app (added in Pass 1; ids MR.Pa–MR.Pd are new, nothing is renamed)

Verified Assumption 1 is why these exist. The probe is spike code under the skill's Discovery
Exemption: it produces numbers, ships in no artifact, and is removed in the close-out. It is
still kept to three files per part, and the one piece whose error would become a design input
(the arithmetic in `summarize.py`) is checked against a known answer before any real log is read.

- [ ] **MR.Pa The probe module installs beside both apps and logs every start.** A third
  dev-only module, `applicationId` `ing.croft.probe`. One Kotlin file holds a launcher screen
  that arms the wake sources, a periodic job, an allow-while-idle alarm, a boot receiver, and
  the writer of one line per start: wall time, time since boot, which source fired, standby
  bucket, battery level, charging or not, how long the process was allowed to run.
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
  and the entry says so).
  **Done when:** *Behavioural:* both phones carry the probe beside the two apps, and a forced
  job, a forced alarm and a reboot each leave a line. *Verification:* `make gate` green under
  the pinned toolchain, then the three forced starts on the Samsung with the log pulled and read.
  **Validation:** moderate. **Disposition:** `throwaway` at close-out.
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
  **Validation:** moderate. **Disposition:** `throwaway`.
- [ ] **MR.Pc Link timing from a granted window.** When a start source fires, the probe times
  each step of: start the link, add the saved peer, wait for the peer, send one sealed-size
  artifact and receive one, shut down.
  **Call chain:** job or alarm in `Probe.kt` → `LinkTiming.kt` → generated Kotlin `GossipLink`
  → `ffi/src/link.rs` `start` (:91), `add_peer` (:139), `wait_for_peer` (:183), `broadcast_sealed`
  (:197), `next_artifact` (:214), `shutdown` (:233) → `ports/transport-iroh`.
  **Wiring check:** with the second phone's probe in the foreground on the same Wi-Fi, a forced
  job on the first leaves a line with five step times and the artifact's arrival on the second.
  **Depends on:** MR.Pa, D3. If D3 answers no for every background start, this part times a
  foreground start only and MR.2 says so.
  **Write-set:** `android/probe/src/main/java/ing/croft/probe/LinkTiming.kt`;
  `android/probe/build.gradle.kts` with `android/probe/gradle.lockfile` (one unit: the JNA
  dependency the social module already pins, and its lock);
  `android/probe/src/main/java/ing/croft/probe/Probe.kt`.
  **Risks:** the peer's port changes whenever its process restarts (Verified Assumption 5), so
  "a saved peer" means a peer whose process has stayed up since the address was saved; the entry
  states that. No change is made to `ports/transport-iroh` or `ffi` in this plan.
  **Done when:** *Behavioural:* one forced start yields the wall time of every step.
  *Verification:* `make gate` green; one forced start on each phone with the other listening.
  **Validation:** moderate. **Disposition:** `throwaway`.
- [ ] **MR.Pd The runbook, and the arithmetic checked before it is trusted.**
  `ops/RUNBOOK-real-constraints.md` opens with D1's command table and D2's device rows and holds
  one dated entry per run. `ops/real-constraints/summarize.py` (standard library only) turns
  wake logs into the figures the tables print: windows per day, window length, bucket over time,
  and for two logs the overlap and the hours to first overlap.
  **Call chain:** `adb` read-out → a log file committed under `ops/real-constraints/logs/` →
  `summarize.py` → the row pasted into `docs/PLATFORM-POSTURE.md`.
  **Wiring check:** `python3 ops/real-constraints/summarize.py --self-check` reads the committed
  known-answer pair in `ops/real-constraints/fixtures/` (two hand-written logs whose overlap is
  worked out by hand in the fixture's header) and fails if any figure differs. Watched failing
  once by editing one fixture line.
  **Depends on:** MR.Pa (the line format).
  **Write-set:** `ops/RUNBOOK-real-constraints.md`, `ops/real-constraints/summarize.py`,
  `ops/real-constraints/fixtures/overlap-known-answer.log` (the pair in one file).
  **Risks:** a wrong overlap figure becomes the answer to "is phone-to-phone a product posture";
  clock difference between the two phones shifts the overlap (each read-out records both phones'
  clocks against the laptop's and the entry states the difference).
  **Done when:** *Behavioural:* any table row can be recomputed from a committed log by one
  command. *Verification:* the self-check passes and was seen to fail.
  **Validation:** narrow. **Disposition:** `keep-as-fixture` (the runbook, the script and the
  logs stay; they are how a number is re-derived later).


### The experiments

- [ ] **MR.0 The owner sees what works today (owner decision of 2026-12-21: "b", alongside the
  experiments; nothing waits on it).** The owner has not personally seen the current app send
  and receive; the S2 runbook's rungs 1–6 were run by sessions on 2026-09-08/09 and not since.
  With the owner holding both phones on one Wi-Fi: pair by the typed code, send each way and see
  it arrive; turn one phone off and send, and see that the message is lost while the sender's
  own timeline still shows the line with nothing saying it did not arrive; restart the app and
  see that the phones do not find each other again.
  *Output:* a dated, owner-witnessed entry in the S2 runbook; `Verified (rung A, two named
  phones, witnessed)` for what works, and the two failures recorded as the baseline the delivery
  engine is measured against.
  `[device: android x2]`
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
  **Risks:** the debug build on a phone is stale or its app data was cleared, so the run starts
  with a rebuild from `main` and a fresh pairing; a result that differs from the 2026-09-08/09
  record is written as found, and then the status lines in croft `README.md` and `CLAUDE.md`
  move in the same commit (the runbook's own rule, line 332).
  **Done when:** *Behavioural:* the owner has seen, on phones in their own hands, a message
  arrive each way, a message lost with no warning, and two phones that cannot find each other
  after a restart. *Verification:* the dated entry exists under the runbook's rungs, names both
  phones and the build commit, and quotes the owner's confirmation.
  **Validation:** moderate (a person exercises the real app). **Disposition:** `keep-as-fixture`.
- [ ] **MR.1 Wake budget per posture.** Default; battery-optimization exemption granted; a
  foreground service (dataSync or shortService type, never location). Samsung and Pixel. Fast:
  forced idle and forced standby bucket give worst-case numbers. Real time: one run of a day or
  two for typical numbers. *Output:* windows per day, window length, bucket over time → MH's wake
  model; the posture setting's honest strings.
  `[device: android x2]`
  **Call chain:** OS scheduler → `Probe.kt` start sources → wake log → `summarize.py` → a table
  under `docs/PLATFORM-POSTURE.md` § Android.
  **Wiring check:** the table's figures recompute from the committed logs (`summarize.py` on the
  run's files); the table is cited by test-rig M1.1 as the source of its wake model's default
  parameters.
  **Depends on:** MR.Pa, MR.Pb, MR.Pd; D1 (forced idle and forced bucket). The real-time run
  needs the Pixel for one to two days (Open Question 2).
  **Write-set:** `docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md`,
  `ops/real-constraints/logs/` (one file per phone per run; an atomic unit with the entry).
  **Risks:** a phone on the cable is charging and does not doze, so real-time runs are off the
  cable and forced runs use the unplug simulation D1 confirmed; the Pixel is in daily use, which
  is realistic but not repeatable, and the entry says which hours it was in a pocket; a forced
  state is a worst case and is labelled so, never averaged with real time.
  **Done when:** *Behavioural:* for each of three postures on each phone, the plan can say how
  many windows a day the OS granted and how long each was, worst case and typical.
  *Verification:* the table row equals `summarize.py`'s output on the committed logs; `n` and
  the device row from D2 are stated.
  **Validation:** broad (real devices, real time). **Disposition:** `keep-as-fixture`.
- [ ] **MR.2 Connect and sync inside one window.** Cold iroh endpoint from a granted window,
  connect to a saved peer, pull a small range, disconnect. Fully fast. *Output:* wall time per
  step; whether it fits a maintenance window or a job → the offer-session shape (M1.3).
  `[device: android x2]`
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
  `[device: android x2]`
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
  the probe or using the Samsung heavily changes its bucket; the claim file says not to.
  **Done when:** *Behavioural:* the plan can state, per posture pair, how often both phones were
  awake together and how long until the first time. *Verification:* table equals the script's
  output on the two logs.
  **Validation:** broad. **Disposition:** `keep-as-fixture`.
- [ ] **MR.4 Finding the peer again.** Reboot, Wi-Fi roam, DHCP change; reconnect from a saved
  address with relay off; NSD availability and behaviour in the background. Fully fast.
  *Output:* which discovery works backgrounded → M2.1.
  `[device: android x2]`
  *Bound, stated:* today's transport binds no fixed port (Verified Assumption 5), so after a
  reboot or an app restart the saved address of that phone is stale whatever the OS does. This
  task therefore measures, with today's code, the cases where the listening process stays up
  (Wi-Fi roam, DHCP change on either side), and measures local-network service announcement and
  discovery with the platform's own API from the probe, foreground and background. Reconnecting
  after a reboot is recorded as "not measurable until M2.1's stable port" and handed to M2.1.
  **Call chain:** `Probe.kt` (announce and discover through the platform API; reconnect through
  `LinkTiming.kt`) → wake log → table.
  **Wiring check:** the table is cited by delivery-engine M2.1, which already lists MR.4 as a
  gate.
  **Depends on:** MR.Pa, MR.Pc, MR.Pd; D1, D3.
  **Write-set:** `android/probe/src/main/java/ing/croft/probe/Probe.kt`,
  `docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md` (with its log, one unit).
  **Risks:** local-network announcement may need a permission the probe must declare, and a
  permission the social app would have to justify later (the manifest's own comment refuses
  unjustified ones); the entry records exactly what was declared and why. A home router that
  never changes a lease makes "DHCP change" a forced renewal, and the entry says how it was
  forced.
  **Done when:** *Behavioural:* the plan can say which way of finding a peer again works with
  the app in the background on each phone, and which is impossible today for a reason in our own
  code. *Verification:* a dated table with one row per event per phone, `n` stated.
  **Validation:** broad. **Disposition:** `keep-as-fixture`.
- [ ] **MR.5 The room with no internet.** One phone as hotspot, mobile data off, relay disabled;
  direct connect; address change on hand-off. Fully fast. *Output:* → M4's hotspot rung and MH's
  address-change event.
  `[device: android x2]` (the hotspot is the Pixel's: the Samsung has no SIM, and mobile data is
  switched off on the Pixel for the run, so the Pixel is the access point with no upstream).
  **Call chain:** the existing social app, unchanged: `SocialSurface.pairWith` (:147) over the
  hotspot's network → `GossipLink.start` (`ffi/src/link.rs:91`) with relay disabled
  (`transport.rs:191`).
  **Wiring check:** the table is cited by delivery-engine M4.8, which already lists MR.5 as a
  gate, and by test-rig M1.1's address-change event.
  **Depends on:** a claim on both phones; D1. No probe code. The Pixel (Open Question 2).
  **Write-set:** `docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md`.
  **Risks:** some phones isolate hotspot clients from the host or from each other; with two
  phones only host-to-client is tested, and client-to-client is recorded as not tested. Turning
  mobile data off on the owner's personal phone is journalled and restored.
  **Done when:** *Behavioural:* the plan can say whether two phones with no internet and no
  relay exchange a message over one phone's hotspot, and what happens to the address when the
  hotspot moves to the other phone. *Verification:* a dated entry with the screens' own counts
  (`peers=`, `timeline=`) from both phones, as the S2 runbook records them.
  **Validation:** broad. **Disposition:** `keep-as-fixture`.
- [ ] **MR.6 Battery cost per posture** over MR.3's 48 h: named wake-lock stats, drain per
  20-minute window. *Output:* drain per posture → decision 6 item 4; the posture setting.
  `[device: android x2]`
  **Call chain:** the system's battery statistics (the command D1 confirmed) and the probe's own
  battery-level column → `summarize.py` → table.
  **Wiring check:** the drain figures recompute from the committed dump and log; the table is
  cited by delivery-engine M4.3 (which confirms MR.1 and MR.6 on the built app) and informs
  test-rig MH.8 (the tracing sink, which the parent's decision 6 item 4 says carries the same
  instrumentation from day one).
  **Depends on:** MR.3's run (same 48 hours); D1.
  **Write-set:** `docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md`,
  `ops/real-constraints/logs/`.
  **Risks:** battery statistics reset when the phone is charged, so the run is off the cable
  from reset to read-out; the probe's cost is not the future app's cost, and the row is labelled
  as the cost of waking, not of the product.
  **Done when:** *Behavioural:* the plan can state the drain per posture over the same hours the
  overlap was measured. *Verification:* table equals the script's output; the raw dump is
  committed.
  **Validation:** broad. **Disposition:** `keep-as-fixture`.
- [ ] **MR.7 OEM app-sleeping.** Forced restricted state first; then the app unopened on the
  Samsung for several real days, once. Whether a date change moves usage-based ranking or
  Samsung's sleeping-apps is unknown and is itself measured here. *Output:* → the honest posture
  notice.
  `[device: android=samsung]`
  **Call chain:** as MR.1; the probe is installed, armed, and then not opened.
  **Wiring check:** the finding is cited by the social-app plan where it writes the posture
  notice (its task A5 gates on MR's numbers), and it answers the parent's open question 14.
  **Depends on:** MR.Pa, MR.Pb, MR.Pd; D1 (the restricted-state command); MR.1 done first.
  **Write-set:** `docs/PLATFORM-POSTURE.md`, `ops/RUNBOOK-real-constraints.md`,
  `ops/real-constraints/logs/`.
  **Risks:** the Samsung is the standing test phone for every repository; other sessions will
  use it during the several days. That does not open the probe, but it changes screen-on time.
  The claim file carries a standing note for the duration. A date change made to test the
  ranking is journalled and undone, and the phone's automatic time is restored.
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
  listed (reboot reconnection, handed to M2.1; hotspot client-to-client; anything a run could
  not reach); the parent's family table has this plan's State cell updated (a discovery pull
  request, since the parent lives there); and Discoveries, each answering "which pass should
  have caught this?".
  **Depends on:** MR.0–MR.8. **Write-set:** this plan, the module skeleton unit (deleted),
  `README.md`. **Done when:** *Behavioural:* `main` carries the numbers and their logs and no
  probe code. *Verification:* `make gate` green after the removal; `grep -rn 'ing.croft.probe'`
  over the repository finds only this plan, the runbook and the changelog.

**Exit.** A dated table per experiment in `docs/PLATFORM-POSTURE.md`, each row `Measured (rung A
on the named device; n = runs stated)`, MR.8 `Design` (rung C); the wake model's parameters
handed to the test-rig plan's M1.1 and M1.2.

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
3. **PHASE-GATED (MR.7) — May the Samsung carry an unopened probe for several days while other
   sessions keep using it for their own device checks?** Rationale: it is the standing test
   phone for every repository. Recommendation: yes; other use does not open the probe, and the
   entry records that the phone was in use.
4. **ADVISORY — Is one 48-hour sample enough to call phone-to-phone with no helper "a product
   posture or a demo"?** Rationale: `n = 1` on two phones in one house. Recommendation: treat
   the result as the direction and repeat once after the queue exists (M4.5 already holds
   real days).
5. **ADVISORY — Sibling plans cite line ranges of `docs/PLATFORM-POSTURE.md` that this plan's
   tables will move.** Not an owner decision; the delivery-engine and helpers plans should cite
   that file by section heading. (The other half of this item, that no sibling cited MR.0's
   baseline, was settled in the cross-plan re-check: delivery-engine M2.6 is the reader.)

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
    promises not to write.
11. Decided by agent: real-time runs are off the USB cable with logs pulled afterwards, because
    a charging phone does not doze; D1 confirms or corrects this.
12. Decided by agent: the task ids MR.Pa–MR.Pd, D1–D4 and MR.9 are new; MR.0–MR.8 keep their ids
    and their text.
13. Decided by agent (main session's ruling R11, cross-plan re-check): every hand-off this plan
    names is stated on both sides by task id — MR.0 to delivery-engine M2.6, MR.2 to
    delivery-engine M1.13 (which re-times the real pull), the wake numbers to test-rig M1.1 and
    M1.2 — because a hand-off written on one side only is a promise nobody has accepted. This
    plan cites siblings by task id and plan name, never by line number.
14. Decided by agent (ruling R3): whether this plan waits on the parent's ACCEPTED is not
    settled here; it stays Open Question 1 and is in the owner's walk.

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

## Execution Log

(empty)

## Next pass

Paste: `/phase-plan pass2 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft/plans/2026-12-21-plan-real-constraints.md`

1. **Plan path:** as above. **Pass file:** `skills/phase-plan/pass2.md`.
2. **Base commit:** croft `origin/main` `97c41eb`; re-check with
   `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/croft rev-parse origin/main`
   after a fetch. Worktree `worktrees/drystone-apply/croft`, branch `claude/drystone-apply`
   (plans only; the work itself gets `worktrees/real-constraints/croft`).
3. **Commit OK:** none standing. The main session commits plan edits; pushes, pull requests and
   merges are asked for.
4. **Locked decisions:** parent decisions 37 (measure before the queue is shaped), 38 (a fast
   variant plus one real-time confirmation), 40 (MR beside MH), 41 (the owner-witnessed
   baseline gates nothing); the owner's (b) moving push to M5.5 and the multi-day hold to M4.5.
   MR.0–MR.8 keep their ids and text.
5. **Open items:** Open Questions 1–4 (owner; 1 is in the owner's walk now), 5 (siblings'
   line-range cites); agent decisions 6–14 open to override; D1–D4 unanswered.
6. **Risk targets for Pass 2 to attack first:** (a) agent decision 10: is declining to measure
   reboot reconnection right, or does it leave M2.1 without its input; (b) the probe as
   throwaway code that still lands on `main` and passes through the gate twice; (c) whether a
   probe's wake budget predicts the real app's (different package, different usage history,
   different standby bucket); (d) MR.2's stand-in for the range pull; (e) the write-sets that
   count a log directory with its entry as one unit; (f) every platform rule in § Grounding,
   none of which this session verified; (g) whether `n = 1` real-time runs can carry the weight
   the parent's proxies table puts on them.
7. **Deliverable and done-when for Pass 2:** three lens reviewers' findings re-checked by the
   main session and folded in, with a `### Pass 2: Independent review` entry; done when every
   BLOCKER is fixed or walked with the owner.
