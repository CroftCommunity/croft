# Real constraints — what the phones actually allow, measured before the queue is shaped

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. This is one plan of a family; it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestone MR. Feeds the test rig's wake model (MH) and the delivery engine (M1.3, M2.1).
**Waits on:** nothing for MR.0–MR.8; they use the existing social app or a probe app and none of the new queue code. Runs side by side with the test rig.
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
suspended phones have no way to wake each other. `docs/PLATFORM-POSTURE.md:67-96` names Doze,
app-standby and OEM killers and records no measurement.

**Tasks.** Each states its fast variant (forced state or clock) and whether a real-time run is
needed (plan decision 38). Exact adb commands are confirmed against Android's documentation when
the task is written, not assumed. All `[device: android x2]` unless noted; TESTBED claim and
`bash .claude/bin/device-queue.sh --have samsung` first.
- [ ] **MR.0 The owner sees what works today (owner decision of 2026-12-21: "b", alongside the
  experiments; nothing waits on it).** The owner has not personally seen the current app send
  and receive; the S2 runbook's rungs 1–6 were run by sessions on 2026-09-08/09 and not since.
  With the owner holding both phones on one Wi-Fi: pair by the typed code, send each way and see
  it arrive; turn one phone off and send, and see that the message is lost while the sender's
  screen still says sent; restart the app and see that the phones do not find each other again.
  *Output:* a dated, owner-witnessed entry in the S2 runbook; `Verified (rung A, two named
  phones, witnessed)` for what works, and the two failures recorded as the baseline the delivery
  engine is measured against.
- [ ] **MR.1 Wake budget per posture.** Default; battery-optimization exemption granted; a
  foreground service (dataSync or shortService type, never location). Samsung and Pixel. Fast:
  forced idle and forced standby bucket give worst-case numbers. Real time: one run of a day or
  two for typical numbers. *Output:* windows per day, window length, bucket over time → MH's wake
  model; the posture setting's honest strings.
- [ ] **MR.2 Connect and sync inside one window.** Cold iroh endpoint from a granted window,
  connect to a saved peer, pull a small range, disconnect. Fully fast. *Output:* wall time per
  step; whether it fits a maintenance window or a job → the offer-session shape (M1.3).
- [ ] **MR.3 How often two phones are awake together.** Both backgrounded 48 h, windows logged on
  each, overlap computed; variant with one phone foreground. No fast variant: this is the OS's own
  timing. Bluetooth as a wake is a note only. *Output:* P(both awake) per posture pair, expected
  hours to first overlap → whether phone-to-phone with no helper is a product posture or a demo.
- [ ] **MR.4 Finding the peer again.** Reboot, Wi-Fi roam, DHCP change; reconnect from a saved
  address with relay off; NSD availability and behaviour in the background. Fully fast.
  *Output:* which discovery works backgrounded → M2.1.
- [ ] **MR.5 The room with no internet.** One phone as hotspot, mobile data off, relay disabled;
  direct connect; address change on hand-off. Fully fast. *Output:* → M4's hotspot rung and MH's
  address-change event.
- [ ] **MR.6 Battery cost per posture** over MR.3's 48 h: named wake-lock stats, drain per
  20-minute window. *Output:* drain per posture → decision 6 item 4; the posture setting.
- [ ] **MR.7 OEM app-sleeping.** Forced restricted state first; then the app unopened on the
  Samsung for several real days, once. Whether a date change moves usage-based ranking or
  Samsung's sleeping-apps is unknown and is itself measured here. *Output:* → the honest posture
  notice.
- [ ] **MR.8 iOS, by reading.** No iPhone is registered. Background refresh and processing
  budgets, silent-push limits, local network, Bluetooth with state restoration. *Output:* the
  plan states the iOS options honestly (foreground-only exchange plus opportunistic sync;
  Bluetooth proximity; a content-free wake hint as a declared helper). Rung C.

Moved out by the owner's answer (b), 2026-12-21: push as a measured helper goes to M5.5; the
multi-day hold stays after the queue exists (M4.5).

**Exit.** A dated table per experiment in `docs/PLATFORM-POSTURE.md`, each row `Measured (rung A
on the named device; n = runs stated)`, MR.8 `Design` (rung C); the wake model's parameters
handed to MH.2.
