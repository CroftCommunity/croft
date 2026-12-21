# The social app — our own Android shell, built milestone by milestone

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. This is one plan of a family; it was written beside the split of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** every parent milestone that has a screen: MR.0, M1.16, M2.6, M2.7, M3.3, M3.4, M3.5, M3.7, M4.3, M4.4, M5.
**Waits on:** an owner walk of this plan (it is NEW material, not moved text; nothing in it is decided except the three owner statements quoted below).
**Standing principle (first line of every milestone):** all with local authority, REQUIRING no
central authority or processing, BUT able to leverage it when desired.
**Evidence:** every Success and Exit states `tag (fidelity rung, stand-ins)` in the spec's A.9
terms (plan decision 23). **Paths:** paths are relative to this repository (croft) unless they start `alpha/` or `beta/`, which are in discovery; `§` and `P2:` cite the Drystone spec in discovery `beta/drystone-spec/`.

## Problem Statement

The social app is ten Kotlin files and about 2,000 lines (`android/social`). It pairs by a typed
569-character code, shows one optimistic send state that turns "confirmed" whether or not anyone
received the message, has no status for a held message, no screen for the people one has paired
with, and a fork banner that blocks sending. The parent plan's milestones each need something on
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

**Proposed, not yet walked.**
- Read their apps for approach; never copy code or layout files. Their files are GPL-3.0 and
  stay out of this tree. A flow we adopt is described in our own words in this plan before it
  is built.
- Only what each milestone needs:

  | Parent milestone | What the app gains |
  |---|---|
  | MR.0 | nothing; the owner sees the app as it is |
  | M1 | a chat list and a conversation view; the status words beside each message (M1.16) |
  | M2 | removing a paired person (M2.7); the app finds its peer after a restart; first release |
  | M3 | pairing by camera with the one card; the people view (with the social-graph plan); the pairing record on a contact; invitation screens per M3.7's table; backup and restore |
  | M4 | the posture setting with honest strings; "no path to this person" only when true |
  | M5 | a setting per helper, each named for what it is |

- Flows to study first, each written up in our words before building: from ArcaneChat / Delta
  Chat — onboarding, the chat list and conversation layout, adding a second device by scanning a
  code on the same network, the ladder of background-connection settings; from Briar — mutual
  scanning, introducing two of your contacts with accept or decline, and how an optional helper
  is presented.
- Workspace rules apply as written: `DESIGN.md`, `MOCKS.md` (the approved frame is a capture of
  the engine, Current beside Proposed), accessibility and the 44px tap floor.

## Reasoning

The fork was measured before it was set aside (worktree note
`grounding/review-2/J-arcanechat-android-measured.md`): ArcaneChat's screens reach its engine
through about 137 distinct calls, mostly generic chat operations, so putting our core under
their shell is a bounded job. The owner chose our own app instead. What that buys: no 79,000
lines of Java beside our Kotlin, no second licence in the tree, no features on screen that the
core cannot honour, and each milestone's surface stays as small as the milestone. What it costs:
the polish their app already has is earned again, one flow at a time. None of the surveyed
messengers was found to have a social-graph view, so that part is new under any choice.

## Open questions for the walk

1. Does the new shell replace the `android/social` module or start as a new module beside it?
2. Its relation to the one-stream plan (calling and chat as one app in the end).
3. The app's name and look ("rebrand it a bit").
4. Which studied flow is built first.
5. Where the people view lives: this plan or the social-graph plan
   (`plans/2026-10-07-plan-connections-core.md`, PARKED 2026-10-27, which this family revives).

## Tasks

None until the walk. The first task after it is the written study of the flows above.
