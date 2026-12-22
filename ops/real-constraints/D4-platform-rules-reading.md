# D4 — Android platform rules: a reading of the primary documentation

**Date:** 2026-12-22

**Status: reading only. Nothing was measured.** No device was touched, no code was run
against a phone, and no claim below was confirmed by observation. Every claim is a
quotation from a page fetched on the date above; where the pages do not say, the section
says "not found in the pages read".

**Context assumed by the questions:** an app with `targetSdk` 35 doing background work on
Android 14–17 phones (one Samsung One UI, one Pixel), with a Rust shared library (std +
tokio) loaded through JNI.

**How to read the quotes.** Quotes are verbatim, with source line-wraps joined into one
line and markdown link syntax removed. Android pages were read in their markdown form
(the same URL serves it to a fetcher); AOSP and Rust/tokio sources were read as raw files
from the `main`/`master` branch on the date above — **not** from a per-release tag, so a
source quote shows what the code says today, not necessarily what shipped on a given
phone.

---

## 1. `dataSync` foreground service: is there a daily time limit at target API 35?

**Answer.** Yes. For an app targeting Android 15 (API 35) or higher, all of the app's
`dataSync` foreground services together may run for a total of 6 hours in a 24-hour
period while the app is in the background. At the limit the system calls
`Service.onTimeout(int, int)`; the service has "a few seconds" to call `stopSelf()`, and
if it does not the system raises `android.app.RemoteServiceException` ("A foreground
service of type dataSync did not stop within its timeout"). The budget resets when the
user brings the app to the foreground; with the budget spent, starting another `dataSync`
service throws `ForegroundServiceStartNotAllowedException`.

**Evidence.**

- https://developer.android.com/about/versions/15/behavior-changes-15 — "Android 15 introduces a new timeout behavior to `dataSync` for apps targeting Android 15 (API level 35) or higher."
- https://developer.android.com/about/versions/15/behavior-changes-15 — "The system permits an app's `dataSync` services to run for a total of 6 hours in a 24-hour period, after which the system calls the running service's `Service.onTimeout(int, int)` method (introduced in Android 15). At this time, the service has a few seconds to call `Service.stopSelf()`. When `Service.onTimeout()` is called, the service is no longer considered a foreground service. If the service does not call `Service.stopSelf()`, the system throws an internal exception."
- https://developer.android.com/about/versions/15/behavior-changes-15 — "Fatal Exception: android.app.RemoteServiceException: "A foreground service of type dataSync did not stop within its timeout: [component name]""
- https://developer.android.com/about/versions/15/behavior-changes-15 — "The 6-hour time limit is shared by all of an app's `dataSync` foreground services. For example, if an app runs a `dataSync` service for four hours, then starts a different `dataSync` service, that second service will only be allowed to run for two hours. However, if the user brings the app to the foreground, the timer resets and the app has 6 hours available."
- https://developer.android.com/about/versions/15/behavior-changes-15 — "If your app's `dataSync` foreground services have run for 6 hours in the last 24, you cannot start another `dataSync` foreground service *unless* the user has brought your app to the foreground (which resets the timer). If you try to start another `dataSync` foreground service, the system throws `ForegroundServiceStartNotAllowedException` with an error message like "Time limit already exhausted for foreground service type dataSync"."
- https://developer.android.com/develop/background-work/services/fgs/timeout — "If an app targets Android 15 or higher, the system places restrictions on how long certain foreground services are allowed to run while your app is in the background. Currently, this restriction only applies to `dataSync` and `mediaProcessing` foreground service type foreground services."
- https://developer.android.com/develop/background-work/services/fgs/timeout — "The six-hour time limit is tracked separately for `dataSync` and for `mediaProcessing` services."
- https://developer.android.com/develop/background-work/services/fgs/timeout — "Only start `dataSync` or `mediaProcessing` foreground services as a result of direct user interaction; since your app is in the foreground when the service starts, your service has the full six hours after the app goes to the background."
- https://developer.android.com/develop/background-work/services/fgs/timeout — "adb shell device_config put activity_manager data_sync_fgs_timeout_duration duration-in-milliseconds" (the documented way to shorten the limit for a test)
- https://developer.android.com/develop/background-work/services/fgs/service-types — (Data sync section) "Apps that target Android 15 or higher are not allowed to launch a data sync foreground service from a `BOOT_COMPLETED` broadcast receiver."
- https://developer.android.com/about/versions/15/behavior-changes-15 — "If a `BOOT_COMPLETED` receiver tries to launch any of those types of foreground services, the system throws `ForegroundServiceStartNotAllowedException`."

**Related, and it bears on question 2.** Leaving the stopped state delivers
`ACTION_BOOT_COMPLETED` on Android 15 (quoted in question 2), and a `BOOT_COMPLETED`
receiver may not start a `dataSync` service. The pages do not connect those two
statements themselves; the connection is this file's inference.

**What remains unsourced.**

- Whether the 24-hour period is a rolling window or a fixed day. The wording "in the last 24" reads as rolling; no page says so in those words.
- The exact meaning of the two `int` arguments of `onTimeout(int, int)` — the `Service` reference page was not read.
- The `Service types` page describes the same failure for `mediaProcessing` as "an ANR will occur", where the other two pages say `RemoteServiceException`. Which one a `dataSync` service actually produces on a given release was not resolved; the two pages that speak about `dataSync` both say `RemoteServiceException`.
- Whether Android 16 or 17 changed the limit: not found in the pages read (no Android 16/17 behaviour-change page was read).
- Whether One UI changes the limit: not found in the pages read.

Pages read: `about/versions/15/behavior-changes-15`, `develop/background-work/services/fgs/timeout`, `develop/background-work/services/fgs/service-types`.

---

## 2. Does a force-stop cancel the app's JobScheduler jobs and AlarmManager alarms, and are they restored at next launch?

**Answer.** Yes to both cancellations, and no, nothing is restored: the app must
re-register. AOSP's `JobSchedulerService` cancels the package's jobs and
`AlarmManagerService` removes the uid's alarms when the force-stop broadcast
(`ACTION_PACKAGE_RESTARTED`) arrives, and the framework's own API doc says alarms and
jobs "were cleared when the app was force-stopped". On Android 15 and later the system
additionally cancels all of the app's pending intents and, when the user next takes the
app out of the stopped state, delivers `ACTION_BOOT_COMPLETED` so it can re-register;
`ApplicationStartInfo.wasForceStopped()` reports that this launch follows a force-stop.

**Evidence.**

- https://github.com/aosp-mirror/platform_frameworks_base/blob/main/core/java/android/app/ActivityManager.java — (doc comment on `forceStopPackageAsUser`) "Have the system perform a force stop of everything associated with the given application package.  All processes that share its uid will be killed, all services it has running stopped, all activities removed, etc.  In addition, a {@link Intent#ACTION_PACKAGE_RESTARTED} broadcast will be sent, so that any of its registered alarms can be stopped, notifications removed, etc."
- https://github.com/aosp-mirror/platform_frameworks_base/blob/main/core/java/android/app/ActivityManager.java — "@hide This is not available to third party applications due to it allowing them to break other applications by stopping their services, removing their alarms, etc."
- https://github.com/aosp-mirror/platform_frameworks_base/blob/main/core/java/android/content/Intent.java — (doc comment on `ACTION_PACKAGE_RESTARTED`) "Broadcast Action: The user has restarted a package, and all of its processes have been killed.  All runtime state associated with it (processes, alarms, notifications, etc) should be removed.  Note that the restarted package does <em>not</em> receive this broadcast."
- https://github.com/aosp-mirror/platform_frameworks_base/blob/main/apex/jobscheduler/service/java/com/android/server/job/JobSchedulerService.java — "} else if (Intent.ACTION_PACKAGE_RESTARTED.equals(action)) { // possible force-stop" … "cancelJobsForPackageAndUidLocked(pkgName, pkgUid, /* includeSchedulingApp */ true, /* includeSourceApp */ false, JobParameters.STOP_REASON_USER, JobParameters.INTERNAL_STOP_REASON_CANCELED, "app force stopped");"
- https://github.com/aosp-mirror/platform_frameworks_base/blob/main/apex/jobscheduler/service/java/com/android/server/job/JobSchedulerService.java — "// Exclude jobs scheduled on behalf of this app because SyncManager // and other job proxy agents may not know to reschedule the job properly // after force stop. // Proxied jobs will not be allowed to run if the source app is stopped."
- https://github.com/aosp-mirror/platform_frameworks_base/blob/main/apex/jobscheduler/service/java/com/android/server/alarm/AlarmManagerService.java — "case Intent.ACTION_PACKAGE_RESTARTED:" … "// package-removed and package-restarted case" … "removeLocked(uid, REMOVE_REASON_UNDEFINED);"
- https://github.com/aosp-mirror/platform_frameworks_base/blob/main/core/java/android/app/ApplicationStartInfo.java — (doc comment on `wasForceStopped()`) "Informs whether this is the first process launch for an app since it was {@link ApplicationInfo#FLAG_STOPPED force-stopped} for some reason. This allows the app to know if it should re-register for any alarms, jobs and other callbacks that were cleared when the app was force-stopped."
- https://developer.android.com/about/versions/15/behavior-changes-all — "To support the intended behavior, in addition to the existing restrictions, the system also cancels all pending intents when the app enters the stopped state on a device running Android 15. When the user's actions remove the app from the stopped state, the `ACTION_BOOT_COMPLETED` broadcast is delivered to the app providing an opportunity to re-register any pending intents."
- https://developer.android.com/about/versions/15/behavior-changes-all — "Apps should only be removed from the stopped state through direct or indirect user action."
- https://developer.android.com/about/versions/15/behavior-changes-all — "You can call the new `ApplicationStartInfo.wasForceStopped()` method to confirm whether the app was put into the stopped state."
- https://developer.android.com/reference/android/app/job/JobScheduler — (`PENDING_JOB_REASON_USER`, added in API level 34) "JobScheduler is respecting one of the user's actions (eg. force stop or adb shell commands) to defer this job."
- https://developer.android.com/develop/background-work/services/fgs/handle-user-stopping — (the Android 13+ Task Manager **Stop** button, which is *not* a force-stop) "Scheduled jobs execute at their scheduled time." and "Alarms go off at their scheduled time or time window."

**Two layers, kept apart.** (a) Jobs and alarms are removed by the job and alarm services
reacting to `ACTION_PACKAGE_RESTARTED`; that is source code, read on `main`. (b) Pending
intents being cancelled, and `ACTION_BOOT_COMPLETED` on leaving the stopped state, is a
documented Android 15 behaviour change for all apps on an Android 15 device. A device on
Android 14 is covered by (a) only, as far as the pages read go.

**What remains unsourced.**

- No developer.android.com *guide* page read states in plain words "force-stop cancels your jobs and alarms". The authority here is AOSP source and source doc comments; the `JobScheduler` and alarms guide pages read are silent on force-stop (the alarms guide mentions only shutdown: "By default, all alarms are canceled when a device shuts down.").
- The AOSP files were read at `main`, not at the Android 14/15/16 release tags, and Samsung's build is not AOSP. Whether One UI's force-stop does the same is not found in the pages read.
- That `adb shell am force-stop` and Settings > Force stop reach the same code path: not established from the pages read (the `am` shell command source was not read).
- Whether persisted jobs (`setPersisted(true)`) are treated differently on force-stop: the quoted cancel call makes no such distinction, but no page read states it.
- `wasForceStopped()` carries `@FlaggedApi(android.content.pm.Flags.FLAG_STAY_STOPPED)` in source; the API level it shipped at was not read from the reference page.

Pages read: AOSP `ActivityManager.java`, `Intent.java`, `JobSchedulerService.java`, `AlarmManagerService.java`, `ApplicationStartInfo.java` (aosp-mirror, `main`); `about/versions/15/behavior-changes-all`; `about/versions/15/behavior-changes-15`; `reference/android/app/job/JobScheduler`; `develop/background-work/services/alarms`; `develop/background-work/services/fgs/handle-user-stopping`.

---

## 3. Samsung One UI "Sleeping apps" and "Deep sleeping apps": how many days?

**Answer.** Samsung's consumer support pages give no number — only "in a while".
Samsung's own *developer* site does give figures: an app unused for "about 3 days" that
is also "causing poor system health" goes to sleeping mode, and an app unused for a long
period, "currently set to 16 days, but subject to change according to Samsung policies",
goes to deep sleeping mode. So both figures have a first-party source (the developer
page), not only third-party ones; dontkillmyapp.com independently reports 3 days for
sleep and gives no deep-sleep figure.

**Evidence.**

- https://developer.samsung.com/mobile/app-management.html — "Background applications that have not been used for about 3 days and causing poor system health (ex. battery consumption) will go into the sleeping mode. A bucket restriction applies to any sleeping applications, and features such as Job, Alarm, and Foreground-service are restricted."
- https://developer.samsung.com/mobile/app-management.html — "Applications that have not been used for a long period of time (currently set to 16 days, but subject to change according to Samsung policies) will go into the deep sleeping mode. Deep sleeping applications only become active when the user opens them, and become inactive when they go into the background. Inactive applications can't perform any activities, including notifications or updates."
- https://developer.samsung.com/mobile/app-management.html — "If there are applications that need to be set aside as exceptions, the user can do so at the following path: Settings > Device care > Battery > Background usage limits"
- https://developer.samsung.com/mobile/app-management.html — "Since One UI 6.0, foreground services of apps targeting Android 14 will be guaranteed to work as intended so long as they are developed according to Android's new foreground service API policy."
- https://www.samsung.com/us/support/answer/ANS00088422/ — "Put unused apps to sleep : If you haven’t used an app in a while, it will automatically be put to sleep."
- https://www.samsung.com/us/support/answer/ANS00088422/ — "Deep sleeping apps : Shows you all apps that will never run in the background. They'll only work when you open them."
- https://dontkillmyapp.com/samsung — (third party) "By default any app which is not started in 3 days is put to sleep and background tasks including alarms will stop working." (under its Android Pie and 10 heading)
- https://dontkillmyapp.com/samsung — (third party) "On some releases, the period was as short as 3 days." and "Samsung will put your apps back to sleep after a few days (3 by default) even if you have woken them up manually!"

**What remains unsourced.**

- The developer page carries no visible date or One UI version for the 3-day and 16-day figures, and says the 16 is subject to change. Whether they hold on the One UI version on the test phone: not found in the pages read.
- The developer page's 3-day rule is conditional ("and causing poor system health"); the consumer toggle text is unconditional ("haven't used an app in a while"). Which describes the "Put unused apps to sleep" toggle exactly is not resolved by the pages read.
- Whether "used" means opened by the user, or also includes background activity or a notification tap: not found in the pages read.
- Two further Samsung support pages (`samsung.com/ae/support/…/how-to-manage-sleeping-apps…` and `samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/`) were read only through a summarising fetch, which reported no number of days on either; no quote from them is used here.

Pages read: `developer.samsung.com/mobile/app-management.html`, `samsung.com/us/support/answer/ANS00088422/`, `dontkillmyapp.com/samsung`, plus the two summarised Samsung pages named above.

---

## 4. Which public APIs report Doze, screen-on, and blocked background network?

**Answer.** (a) Doze: `PowerManager.isDeviceIdleMode()` (API 23) for deep Doze and
`PowerManager.isDeviceLightIdleMode()` (API 33) for light Doze, each with a
registered-receiver-only change broadcast; both return false during a maintenance window.
(b) Screen: `PowerManager.isInteractive()` (API 20), which reports the interactive state
rather than the literal panel — the docs point to `Display.getState()` for the actual
screen. (c) Network: `ConnectivityManager.NetworkCallback.onBlockedStatusChanged(Network, boolean)`
(API 29) tells the app when access to a network becomes blocked or unblocked;
`ConnectivityManager.getActiveNetwork()` (API 23) returns `null` when the default network
is blocked for the caller; `ConnectivityManager.getRestrictBackgroundStatus()` (API 24)
covers only Data Saver's restriction on *metered* background use.

| # | Class.method / constant | Added | Returns / means (quoted below) |
|---|---|---|---|
| 1 | `PowerManager.isDeviceIdleMode()` | API 23 | `boolean`, true while idle-mode restrictions are actively applied |
| 2 | `PowerManager.ACTION_DEVICE_IDLE_MODE_CHANGED` | API 23 | broadcast when (1) changes; registered receivers only |
| 3 | `PowerManager.isDeviceLightIdleMode()` | API 33 | `boolean`, true while light-idle restrictions are actively applied |
| 4 | `PowerManager.ACTION_DEVICE_LIGHT_IDLE_MODE_CHANGED` | API 33 | broadcast when (3) changes; registered receivers only |
| 5 | `PowerManager.isInteractive()` | API 20 | `boolean`, device awake and ready to interact |
| 6 | `PowerManager.isScreenOn()` | API 7, deprecated 20 | same as (5); name is historical |
| 7 | `PowerManager.isPowerSaveMode()` | API 21 | `boolean`, battery saver on |
| 8 | `PowerManager.isIgnoringBatteryOptimizations(String)` | API 23 | `boolean`, package is on the power allowlist |
| 9 | `ConnectivityManager.NetworkCallback.onBlockedStatusChanged(Network, boolean)` | API 29 | callback; `blocked` is the network's blocked status for this app |
| 10 | `ConnectivityManager.getActiveNetwork()` | API 23 | `Network`, or `null` if none or if the default network is blocked for the caller |
| 11 | `ConnectivityManager.registerDefaultNetworkCallback(NetworkCallback)` | API 24 (Handler overload API 26) | registers (9) for the app's default network |
| 12 | `ConnectivityManager.getRestrictBackgroundStatus()` | API 24 | `int`: `RESTRICT_BACKGROUND_STATUS_DISABLED` (1), `_WHITELISTED` (2), `_ENABLED` (3) |
| 13 | `ConnectivityManager.ACTION_RESTRICT_BACKGROUND_CHANGED` | API 24 | broadcast when (12) changes; registered receivers only |

**Evidence.**

- https://developer.android.com/reference/android/os/PowerManager — (`isDeviceIdleMode`, "Added in API level 23") "Returns true if the device is currently in idle mode. This happens when a device has been sitting unused and unmoving for a sufficiently long period of time, so that it decides to go into a lower power-use state. This may involve things like turning off network access to apps. You can monitor for changes to this state with `ACTION_DEVICE_IDLE_MODE_CHANGED`."
- https://developer.android.com/reference/android/os/PowerManager — (`isDeviceIdleMode` returns) "Returns true if currently in active device idle mode, else false. This is when idle mode restrictions are being actively applied; it will return false if the device is in a long-term idle mode but currently running a maintenance window where restrictions have been lifted."
- https://developer.android.com/reference/android/os/PowerManager — (`ACTION_DEVICE_IDLE_MODE_CHANGED`, "Added in API level 23") "Intent that is broadcast when the state of `isDeviceIdleMode()` changes. This broadcast is only sent to registered receivers."
- https://developer.android.com/reference/android/os/PowerManager — (`isDeviceLightIdleMode`, "Added in API level 33") "Returns true if the device is currently in light idle mode. This happens when a device has had its screen off for a short time, switching it into a batching mode where we execute jobs, syncs, networking on a batching schedule. You can monitor for changes to this state with `ACTION_DEVICE_LIGHT_IDLE_MODE_CHANGED`."
- https://developer.android.com/reference/android/os/PowerManager — (`isInteractive`, "Added in API level 20") "Returns true if the device is in an interactive state. When this method returns true, the device is awake and ready to interact with the user (although this is not a guarantee that the user is actively interacting with the device just this moment). The main screen is usually turned on while in this state."
- https://developer.android.com/reference/android/os/PowerManager — (`isInteractive`) "When this method returns false, the device is dozing or asleep and must be awoken before it will become ready to interact with the user again. The main screen is usually turned off while in this state. Certain features, such as "ambient mode" may cause the main screen to remain on (albeit in a low power state) to display system-provided content while the device dozes."
- https://developer.android.com/reference/android/os/PowerManager — (`isScreenOn`, "Added in API level 7", "Deprecated in API level 20") "The value returned by this method only indicates whether the device is in an interactive state which may have nothing to do with the screen being on or off. To determine the actual state of the screen, use `Display.getState()`."
- https://developer.android.com/reference/android/os/PowerManager — (`isPowerSaveMode`, "Added in API level 21") "Returns true if the device is currently in power save mode."
- https://developer.android.com/reference/android/os/PowerManager — (`isIgnoringBatteryOptimizations`, "Added in API level 23") "Return whether the given application package name is on the device's power allowlist." … "Being on the power allowlist means that the system will not apply most power saving features to the app. Guardrails for extreme cases may still be applied."
- https://developer.android.com/reference/android/net/ConnectivityManager.NetworkCallback — (`onBlockedStatusChanged`, "Added in API level 29") "Called when access to the specified network is blocked or unblocked." Parameter `blocked`: "The blocked status of this `Network`."
- https://developer.android.com/reference/android/net/ConnectivityManager.NetworkCallback — (`onAvailable`) "Starting with `Build.VERSION_CODES.O`, this will always immediately be followed by a call to `onCapabilitiesChanged(Network,NetworkCapabilities)` then by a call to `onLinkPropertiesChanged(Network,LinkProperties)`, and a call to `onBlockedStatusChanged(Network,boolean)`."
- https://developer.android.com/reference/android/net/ConnectivityManager — (`getActiveNetwork`, "Added in API level 23") "This will return `null` when there is no default network, or when the default network is blocked." Returns: "a `Network` object for the current default network or `null` if no default network is currently active or if the default network is blocked for the caller"
- https://developer.android.com/reference/android/net/ConnectivityManager — (`registerDefaultNetworkCallback`, "Added in API level 24") "Registers to receive notifications about changes in the application's default network."
- https://developer.android.com/reference/android/net/ConnectivityManager — (`getRestrictBackgroundStatus`, "Added in API level 24") "Determines if the calling application is subject to metered network restrictions while running on background."
- https://developer.android.com/reference/android/net/ConnectivityManager — (`RESTRICT_BACKGROUND_STATUS_ENABLED`, value 3) "Device is restricting metered network activity while application is running on background. In this state, application should not try to use the network while running on background, because it would be denied."
- https://developer.android.com/reference/android/net/ConnectivityManager — (`RESTRICT_BACKGROUND_STATUS_WHITELISTED`, value 2) "Device is restricting metered network activity while application is running on background, but application is allowed to bypass it."
- https://developer.android.com/reference/android/net/ConnectivityManager — (`RESTRICT_BACKGROUND_STATUS_DISABLED`, value 1) "Device is not restricting metered network activity while application is running on background."
- https://developer.android.com/reference/android/net/ConnectivityManager — (`ACTION_RESTRICT_BACKGROUND_CHANGED`, "Added in API level 24") "A change in the background metered network activity restriction has occurred. Applications should call `getRestrictBackgroundStatus()` to check if the restriction applies to them. This is only sent to registered receivers, not manifest receivers."
- https://developer.android.com/training/monitoring-device-state/doze-standby — "In Doze mode, the system attempts to conserve battery by restricting apps' access to network and CPU-intensive services. It also prevents apps from accessing the network and defers their jobs, syncs, and standard alarms."
- https://developer.android.com/training/monitoring-device-state/doze-standby — "Periodically, the system exits Doze for a brief time to let apps complete their deferred activities. During this *maintenance window*, the system runs all pending syncs, jobs, and alarms, and lets apps access the network."

**What remains unsourced.**

- No API in the pages read reports *why* a network is blocked (Doze, app standby, battery saver, Data Saver, or a vendor rule such as Samsung's sleeping mode). `onBlockedStatusChanged` gives a boolean only.
- That `onBlockedStatusChanged(…, true)` actually fires when Doze suspends network access, and that it fires on One UI for a sleeping app: not found in the pages read. The callback's doc does not list the causes of blocking.
- `getRestrictBackgroundStatus()` is documented for metered restriction only; it says nothing about Doze or app-standby blocking.
- `NetworkCapabilities` (for example a not-restricted or foreground capability) and `Display.getState()` were not read; no API level or return value is given for them here.
- `ActivityManager.isBackgroundRestricted()` and `UsageStatsManager.getAppStandbyBucket()` appear on the `JobScheduler` page only as "See also" names; their own pages were not read.

Pages read: `reference/android/os/PowerManager`, `reference/android/net/ConnectivityManager`, `reference/android/net/ConnectivityManager.NetworkCallback`, `training/monitoring-device-state/doze-standby`.

---

## 5. Clocks: Android's two, Rust's `Instant`, and tokio's timers

**Answer.** (a) Android documents `uptimeMillis()` as stopping in deep sleep and
`elapsedRealtime()` as including it, and recommends the latter for general interval
timing. (b) Rust's `std::time::Instant` on Android/Linux reads `CLOCK_MONOTONIC` — the
same clock as `uptimeMillis()`, so it does **not** advance while the device is in deep
sleep; the std docs say suspend behaviour is unspecified, and the proposals to switch to
`CLOCK_BOOTTIME` were closed unmerged. (c) tokio's `Instant` wraps `std::time::Instant`
and its timers wait via OS calls that use `CLOCK_MONOTONIC` on Linux, so a tokio timer
armed before deep sleep does not advance while the device is asleep: it resumes counting
at wake and fires late by the time spent suspended.

**Evidence — (a) Android.**

- https://developer.android.com/reference/android/os/SystemClock — "`uptimeMillis()` is counted in milliseconds since the system was booted. This clock stops when the system enters deep sleep (CPU off, display dark, device waiting for external input), but is not affected by clock scaling, idle, or other power saving mechanisms. This is the basis for most interval timing such as `Thread.sleep(millis)`, `Object.wait(millis)`, and `System.nanoTime()`. This clock is guaranteed to be monotonic, and is suitable for interval timing when the interval does not span device sleep."
- https://developer.android.com/reference/android/os/SystemClock — "`elapsedRealtime()` and `elapsedRealtimeNanos()` return the time since the system was booted, and include deep sleep. This clock is guaranteed to be monotonic, and continues to tick even when the CPU is in power saving modes, so is the recommend basis for general purpose interval timing."
- https://developer.android.com/reference/android/os/SystemClock — (`uptimeMillis`, "Added in API level 1") "Returns milliseconds since boot, not counting time spent in deep sleep."
- https://developer.android.com/reference/android/os/SystemClock — (`elapsedRealtime`, "Added in API level 1") "Returns milliseconds since boot, including time spent in sleep."
- https://developer.android.com/reference/android/os/SystemClock — "Standard functions like `Thread.sleep(millis)` and `Object.wait(millis)` are always available. These functions use the `uptimeMillis()` clock; if the device enters sleep, the remainder of the time will be postponed until the device wakes up."
- https://developer.android.com/reference/android/os/SystemClock — "The `AlarmManager` can trigger one-time or recurring events which occur even when the device is in deep sleep or your application is not running."

**Evidence — (b) Rust `std::time::Instant`.**

- https://github.com/rust-lang/rust/blob/master/library/std/src/time.rs (rendered at https://doc.rust-lang.org/std/time/struct.Instant.html) — "| UNIX      | [clock_gettime] with `CLOCK_MONOTONIC`                               |" (the "Underlying System calls" table; Android is a UNIX target)
- https://github.com/rust-lang/rust/blob/master/library/std/src/time.rs — "As part of this non-guarantee it is also not specified whether system suspends count as elapsed time or not. The behavior varies across platforms and Rust versions."
- https://github.com/rust-lang/rust/blob/master/library/std/src/time.rs — "**Disclaimer:** These system calls might change over time."
- https://github.com/rust-lang/rust/blob/master/library/std/src/sys/time/unix.rs — "#[cfg(target_vendor = "apple")] pub(crate) const CLOCK_ID: libc::clockid_t = libc::CLOCK_UPTIME_RAW; #[cfg(not(target_vendor = "apple"))] pub(crate) const CLOCK_ID: libc::clockid_t = libc::CLOCK_MONOTONIC;" and "let time = Timespec::now(CLOCK_ID);"
- https://github.com/rust-lang/rust/issues/71860 — (open; title "Android: Instant not advancing while the screen is off") "`Instant::now()` on Android (and other Linux platforms) is currently implemented using `libc::clock_gettime(CLOCK_MONOTONIC)` . Apparently this clock does not advance while the CPU is in deep sleep modes ("Doze"). This is also how Android's `SystemClock.uptimeMillis` method works."
- https://github.com/rust-lang/rust/issues/87906 — (open; title "`Instant::duration_since` returns a shortened duration if a suspend occurred") "`Instant::now` currently uses `CLOCK_MONOTONIC`, which stops ticking during suspend. This means that creating a `Duration` via `Instant::duration_since` will be notably shorter than expected if the system suspended between the `&self` instance and the `earlier` argument."
- https://github.com/rust-lang/rust/pull/88714 — (title "use CLOCK_BOOTTIME in Instant::now"; state closed 2022-12-15, not merged into the source read above, which still says `CLOCK_MONOTONIC`)
- https://github.com/rust-lang/rust/pull/87907 — (title "Switch Instant to use CLOCK_BOOTTIME"; closed 2021-08-18) "For Linux-like platforms, use CLOCK_BOOTTIME which continues ticking during suspend. Without this change, `Duration` between two `Instant`s can bear little relation to reality if a suspend took place in between."

**Evidence — (c) tokio.**

- https://github.com/tokio-rs/tokio/blob/master/tokio/src/time/clock.rs — "By default, `std::time::Instant::now()` is used. However, when the `test-util` feature flag is enabled, the values returned for `now()` are configurable."
- https://github.com/tokio-rs/tokio/blob/master/tokio/src/time/instant.rs (rendered at https://docs.rs/tokio/latest/tokio/time/struct.Instant.html) — "This type wraps the inner `std` variant and is used to align the Tokio clock for uses of `now()`."
- https://github.com/tokio-rs/tokio/issues/3185 — (open since 2020-11-27; title "Provide boottime timers") "On linux, tokio currently delegates to std::sync::Condvar::wait_timeout and epoll_wait. These functions use CLOCK_MONOTONIC. Therefore, time spent in system sleep does not count towards tokio timers."
- https://github.com/tokio-rs/tokio/issues/3185 — "I assume timeouts are also affected by sleep not counting towards them."
- https://github.com/tokio-rs/tokio/issues/3185#issuecomment-923620848 — (a user report, 2021) "In our use case, a networking daemon with long-lived connections (~3 minutes) is losing connections without realizing it on Android because the device has been suspended."
- https://github.com/tokio-rs/tokio/issues/3185#issuecomment-923727239 — (tokio maintainer) "If you just want a separate set of timers that work with CLOCK_BOOTTIME, then that would be pretty easy since you can use a timerfd via Tokio's `AsyncFd` type."
- https://github.com/tokio-rs/tokio/issues/3185#issuecomment-951747848 — (tokio maintainer, 2021-10-26) "It seems like std is going to switch to using CLOCK_BOOTTIME in https://github.com/rust-lang/rust/pull/88714. We will need to implement support for that in Tokio by changing the timer driver to use a timerfd for timeouts."
- https://github.com/tokio-rs/tokio/issues/3185#issuecomment-1868350122 — (2023-12-23) "https://github.com/rust-lang/rust/pull/88714 got closed."

**What remains unsourced.**

- The pairing `elapsedRealtime()` = `CLOCK_BOOTTIME` and `uptimeMillis()` = `CLOCK_MONOTONIC` is stated in the question and in Rust issue #71860's wording, but the Android `SystemClock` page read does not name the POSIX clocks. The native `SystemClock.cpp` was not read.
- tokio's own documentation (the `tokio::time` module and `sleep` pages) says nothing about suspend in the source read; the statement that timers do not count suspended time comes from the issue text (the reporter's, not contradicted by maintainers), plus the `clock.rs` line showing the clock is `std::time::Instant`.
- That tokio's current time driver still parks through `epoll_wait`/condvar timeouts was not re-verified in today's driver source; only `clock.rs`, `instant.rs` and `sleep.rs` were read.
- "Deep sleep" here means CPU suspend. Doze is a different thing: the pages read do not say the CPU is suspended throughout Doze, and a held wake lock (which a running foreground service or job may hold) prevents suspend, in which case `CLOCK_MONOTONIC` keeps ticking. How often each test phone actually suspends with this app running is a measurement, not a reading.
- Whether the Rust toolchain pinned by the project matches `master` for this code: not checked (the std doc's disclaimer says the syscall may change).

Pages read: `reference/android/os/SystemClock`; rust-lang/rust `library/std/src/time.rs`, `library/std/src/sys/time/unix.rs`, `library/std/src/sys/pal/unix/time.rs` (master); rust-lang/rust issues #71860, #87906 and PRs #87907, #88714 (titles, state, opening text); tokio `tokio/src/time/clock.rs`, `instant.rs`, `sleep.rs` (master); tokio issue #3185 with its comments.

---

## Summary

| # | Question | One-line answer | Strength of source |
|---|---|---|---|
| 1 | `dataSync` limit at API 35 | 6 h per 24 h in background, shared across the app's `dataSync` services; `onTimeout(int,int)` then `RemoteServiceException`; resets when the user foregrounds the app | Android docs, explicit |
| 2 | Force-stop vs jobs and alarms | Both cancelled, not restored; re-register (Android 15+: `BOOT_COMPLETED` on un-stop, `wasForceStopped()`) | AOSP source + Android 15 docs; no plain-words guide page |
| 3 | Samsung sleep thresholds | Consumer pages: "in a while". Samsung developer page: about 3 days (sleep, conditional), 16 days (deep sleep, "subject to change") | First-party developer page, undated |
| 4 | Doze / screen / blocked-network APIs | `isDeviceIdleMode` (23), `isDeviceLightIdleMode` (33), `isInteractive` (20), `onBlockedStatusChanged` (29), `getActiveNetwork` null-when-blocked (23), `getRestrictBackgroundStatus` (24, Data Saver only) | Android reference, explicit; no "reason" API found |
| 5 | Clocks | `Instant` and tokio timers use `CLOCK_MONOTONIC` on Android: they stop in deep sleep, like `uptimeMillis()` | Rust source explicit; tokio from source + open issue |
