# Runbook: real constraints — what the phones actually allow

Plan: `plans/2026-12-21-plan-real-constraints.md`. This file opens with the plan's discovery
answers (D1, D2, D4), because every later table cites them. Experiments are appended below
as they are run. Nothing here was measured unless its row says so.

**What is published from a phone.** From either phone: command output and filtered extracts
with clock times removed, never a raw battery dump or a raw log. The Pixel is the owner's
personal phone; its device row and its command output are held outside every working tree
until the plan's Open Question 34 says what of them may be written here, and are cited
below as "held".

## D2: the two phones (read 2026-12-22)

| Short name | Model | Android | API | Security patch | Build | Vendor skin | A freshly installed app is battery-optimized by default | Reports charging on a USB cable |
|---|---|---|---|---|---|---|---|---|
| `samsung` | SM-S947U1 | 16 | 36 | 2026-08-05 | BP4A.251205.006 | One UI 8.5 (`ro.build.version.oneui=80500`) | yes: `ing.croft.social`, installed that day, is not on the `deviceidle whitelist` | yes: `AC powered: true`, `mCharging=true` on the laptop's cable |
| `pixel` | Pixel 9 Pro | row withheld | | | | | held | held |

Read with `adb shell getprop` (release, sdk, security_patch, build id, oneui),
`dumpsys deviceidle whitelist`, `dumpsys battery`. The social app's standby bucket on the
Samsung just after use read `10` (active), from `am get-standby-bucket`.

## D1: the commands that force each state, and the way back

Sources: Android's Doze and App Standby page
(`developer.android.com/training/monitoring-device-state/doze-standby`) for the first three
rows, as the plan's Verified Assumption 14 quotes it; every other row is the phone's own help
output, read on the Samsung on 2026-12-22 (`cmd deviceidle help`, `am help`,
`cmd jobscheduler help`, `cmd battery help`, `dumpsys batterystats -h`). None of the forcing
commands was run; only help and read commands were.

| State | Command | The way back | Source | On the Samsung | On the Pixel |
|---|---|---|---|---|---|
| Pretend to be unplugged | `dumpsys battery unplug` | `dumpsys battery reset` | Doze page; `cmd battery help` ("Force battery unplugged, freezing battery state") | listed | held |
| Deep idle (Doze) now | `dumpsys deviceidle force-idle` (also `force-idle light`) | `dumpsys deviceidle unforce` | Doze page; `cmd deviceidle help` | listed, with `step [light\|deep]` to walk the states one at a time | held |
| App standby, old form | `am set-inactive <package> true` | `am set-inactive <package> false`; read with `am get-inactive` | Doze page; `am help` | listed | held |
| Standby bucket | `am set-standby-bucket <package> active\|working_set\|frequent\|rare\|restricted` | the same command with the bucket read beforehand by `am get-standby-bucket` | `am help` | listed | held |
| Background restriction level | `am set-bg-restriction-level` | the same, with the level read beforehand by `am get-bg-restriction-level` | `am help` | listed | held |
| Run a scheduled job now | `cmd jobscheduler run [-f] [-s] <package> <job id>`; `-f` runs it "even if technical constraints" are unmet, `-s` only if all are met | none needed; `cmd jobscheduler timeout` ends a running job as if its time had expired | `cmd jobscheduler help` | listed | held |
| Exempt an app from battery optimization for a while | `cmd deviceidle tempwhitelist [-d DURATION] <package>` | `cmd deviceidle tempwhitelist -r <package>` | `cmd deviceidle help` | listed | held |

**The restore block** (the plan's Delivery shape, item 4) is therefore, in this order:
`dumpsys deviceidle unforce`; `dumpsys battery reset`; `am set-inactive <package> false`;
`am set-standby-bucket <package> <the bucket read before>`; and the background restriction
level read before.

**What the Samsung says about how long it waits before it dozes** (`dumpsys deviceidle`,
the constants only):

| Setting | Value |
|---|---|
| light idle: after the screen goes off | 1 min (`light_after_inactive_to`), then idle 5 min growing to 15 min (`light_idle_to`, `light_max_idle_to`) |
| deep idle: inactive before it starts looking | 30 min (`inactive_to`), then sensing 4 min, locating 30 s |
| deep idle: after it decides it is still | a further 30 min (`idle_after_inactive_to`) |
| deep idle: each idle stretch | 1 h growing to 6 h (`idle_to`, `max_idle_to`) |
| deep idle: each maintenance window | 5 min, up to 10 min (`idle_pending_to`, `max_idle_pending_to`) |
| motion resets the wait by | 10 min (`motion_inactive_to`) |
| quick doze, when battery saver is on | 1 min (`quick_doze_delay_to`) |

Both light and deep idle are enabled. So on this phone an unbroken, still, unplugged hour is
the least before deep idle begins on its own, and the plan's void rule (MR.Pd) is read
against that. The Pixel's figures are held.

**A phone on the laptop's cable reports itself as charging** (D2 above), and a charging
phone does not doze (plan Verified Assumption 13). Every forced run therefore starts with
`dumpsys battery unplug`, and every real-time run is off the cable.

**Do battery statistics reset when the phone is charged?** The Samsung's own dump is headed
"Statistics since last charge:" and carries a `RESET:TIME` history line, and the dump takes
`--charged` ("only output data since last charged"). So yes on this phone, by its own
output; the exact trigger (full charge, or unplug after a charge) is not stated there and is
unsourced. MR.6 relies on it and should read the `RESET:TIME` line at the start and end of
its 48 hours.

**The format of the battery dump** (`dumpsys batterystats -c`, checkin form: one
comma-separated row per fact, the fourth field naming the row kind). Row kinds seen on the
Samsung, most frequent first: `wl`, `pr`, `apk`, `uid`, `kwl`, `wua`, `jbc`, `jb`, `ctf`,
`cpu`, `pwi`, `st`. Which kinds carry a date or a clock time, and which name the build, is
NOT yet recorded here: that needs a read of one sample per kind, and a sample names other
apps, so it is read on the phone and only the answer is written down (owed before MR.Pf).

**Use `-c`, not `--checkin`.** The help says `--checkin` "will write (and clear) the last
old completed stats when they had been reset". It was run once on each phone on 2026-12-22
to count row kinds, before this line of the help had been read. Current statistics were not
touched; a completed snapshot from before the last reset, if one existed, was consumed on
each phone. It is not a read-only command and is not used again.

**The two hotspot facts** (does the Pixel host a hotspot with mobile data off; does the
Samsung, with no SIM, host one at all): not read. They are read from each phone's settings
screen with the owner present.

## D4: the platform rules, read (2026-12-22)

Reading only; nothing here was measured. The pages, the quoted sentences and what stayed
unsourced are in `ops/real-constraints/D4-platform-rules-reading.md`, written by a research
agent from the primary pages; the session has not re-opened each page itself. Numbers are
the plan's D4 item numbers.

| D4 item | What the reading found | What it changes |
|---|---|---|
| 2. Does a `dataSync` foreground service have a daily limit at `targetSdk` 35? | Yes: 6 hours in any 24 while the app is in the background, shared by all of the app's `dataSync` services; at the limit the system calls `Service.onTimeout`, and a new start is refused until the user brings the app to the foreground. A boot receiver may not start one at all. | The foreground-service posture cannot be "a `dataSync` service that runs all day". Which service type the posture uses is now a question for delivery-engine M4.3 and the social-app plan's A5a, before either is built. |
| 7. Does a force-stop cancel an app's jobs and alarms? | Yes, both, and they are not restored; the app must register them again when next opened. From Android 15 pending intents are cancelled too. The authority is the platform source, not a guide page; nothing was found for One UI. | The plan's "do not force-stop the probe" note is sourced. MR.Pa's device check still measures it on the Samsung, because One UI is unsourced. |
| 9. How long before Samsung puts an unopened app to sleep? | Samsung's developer page says "about 3 days" for sleeping and "currently set to 16 days, but subject to change" for deep sleeping. The page is undated and names no One UI version. | MR.7's real-time length is the figure plus one day: 4 days to see sleeping, 17 to see deep sleeping. The second is long enough to be the owner's call (the plan's Open Question 3). |
| 10. Which calls tell an app the phone is idle, the screen is on, its network is blocked? | Idle: `PowerManager.isDeviceIdleMode()` and `isDeviceLightIdleMode()`, both false during a maintenance window. Screen: `PowerManager.isInteractive()`. Network: `ConnectivityManager.getActiveNetwork()` returns null when the default network is blocked for the caller, and `NetworkCallback.onBlockedStatusChanged`; nothing read confirms either reports a Doze or a Samsung-sleep block. | The probe's TICK line can carry idle and screen. "Network blocked" is carried as what `getActiveNetwork()` returned, labelled as that and not as a cause. |
| 11. Which clock do the Rust core's timers read? | Rust's `std::time::Instant` reads `CLOCK_MONOTONIC` on Android, the clock that STOPS while the phone is in deep sleep, and tokio's timers are built on it: "time spent in system sleep does not count towards tokio timers" (tokio issue 3185, open). Android's `elapsedRealtime()` is the one that keeps counting. | A retry interval or a hold window timed inside the shared library does not advance while the phone sleeps: a "one hour" timer armed before a six-hour sleep fires about six hours late. The pure cores take time as an input from the shell, so the rule for them is which clock the shell hands in; the transport's own timers are the ones on the stopping clock. Handed to spec-proposals M0.4 (a declared clock use must say which clock) and to the test rig's `Clock` port (M1.2a). Still to observe on a phone: MR.Pc's device check, a timer armed before forced idle and read after. |

Items 1, 3, 4, 5, 6 and 8 were closed or left to measurement by the plan's third pass and
are not repeated here.
