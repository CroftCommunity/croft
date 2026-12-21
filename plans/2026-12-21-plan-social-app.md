# The social app — our own Android shell, built milestone by milestone

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. This is one plan of a family; it was written beside the split of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** every parent milestone that has a screen: MR.0, M1.16, M2.6, M2.7, M3.3, M3.4, M3.5, M3.7, M4.3, M4.4, M5.
**Waits on:** the parent plan ACCEPTED, before any task below starts. This plan was walked with the owner on 2026-12-21, six items, one per message; the answers are parent plan decisions 45–51 and are quoted in § Approach. It stays DRAFT until the owner accepts it.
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
9. **The people view is split by kind** ("a"). The social-graph plan
   (`plans/2026-10-07-plan-connections-core.md`, PARKED, its widening is the next owner walk)
   owns the facts and rules: what a person in your graph is, how they are added and removed,
   what each relationship grants. This plan owns the screen, its layout and its wording.
10. **Only what each milestone needs** ("a"), in this order:

    | Parent milestone | What the app gains |
    |---|---|
    | before any | the up-front study of all seven flows; the Croft theme in the `social` module; an empty shell named "Croft (dev)" |
    | MR | nothing new; the owner sees the current app send and receive, lose a message, and fail to reconnect (MR.0) |
    | M1 | a chat list and a conversation view; the status words beside each message (M1.16) |
    | M2 | a simple people list: the people you have paired with, each with "remove" (M2.7); reconnection after a restart with nothing to tap; the first published version (M2.6) |
    | M3 | pairing by camera with the one card (M3.3); the full people view on the social-graph plan; how and when you paired, on each person (M3.4); invitation screens per M3.7's table; backup and restore (M3.5) |
    | M4 | the background setting with plain wording per choice (M4.3); "no path to this person right now" only when true (M4.4) |
    | M5 | one setting per helper, each named for what it is |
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

## Open questions

All five questions this plan opened with were answered in the walk (decisions 4–9 above). What
is open now:

1. The people view's content beyond a name, a date and "remove" waits on the social-graph
   plan's walk.
2. Which app identity survives when calling folds in (decision 5) is decided at the one-stream
   plan's R5.
3. Whether the status words fit beside a message at phone width in both themes is answered by
   the first mock, not here.

## Tasks

None starts before the parent plan is ACCEPTED. Each has a Success that can be checked.

- [ ] **A0 The up-front flow study.** *Probe:* a written note per flow for all seven, in our own
  words: what it does step by step, what we keep, what we change, why. Sources: their source
  and help pages, and ArcaneChat running on a test device with a throwaway relay account
  (`[device: android]`, TESTBED claim and device queue first; the account's credentials are
  never committed). *Success:* seven notes in `docs/`, none quoting their code or layouts; the
  owner has read the chat-list and people notes. *Gates:* parent ACCEPTED.
- [ ] **A1 Theme and shell.** *Probe:* RED-first: the tectonic tokens as a Compose theme, light
  and dark, with each text/background pair's contrast asserted in a test as croft-pwa's
  `brand-tokens` does; the app label "Croft (dev)"; an empty two-tab shell (conversations,
  people). The five existing test files keep passing or are rewritten with the reason stated.
  *Success:* the gate is green; a capture of the engine in both themes, handed over as a full
  path. *Gates:* A0's chat-list note.
- [ ] **A2 M1's surface.** The chat list, the conversation view and the status words, on the
  delivery-engine plan's M1.16. A smaller re-study of flow 1 first. *Gates:* M1.3, M1.15, the
  spec-proposals plan's M0.1.
- [ ] **A3 M2's surface.** The simple people list with "remove" (M2.7); nothing to tap after a
  restart (M2.1). A smaller re-study of flow 5 first. *Gates:* M2.1, M2.7.
- [ ] **A4 M3's surface.** Camera pairing, the full people view, the pairing record on a
  person, invitation screens, backup and restore. Re-study of flows 3, 5 and 6. *Gates:* the
  identity-and-pairing plan's tasks and the social-graph plan, walked.
- [ ] **A5 M4's and M5's surfaces.** The background setting, the "no path" wording, one setting
  per helper. Re-study of flows 4 and 7. *Gates:* MR's numbers; M4.3; the helpers plan.

## Review Log

- **Pass 0, 2026-12-21.** Written beside the family split from three owner statements.
- **Pass 1, 2026-12-21 (walked).** Six items put to the owner one per message; all answered the
  same day (parent plan decisions 45–51; verbatim in the worktree ledger). Twice the reviewer
  asked two decisions in one message (items 3 and 4), against the one-per-message rule; the
  second question of item 3 was re-asked alone. One change of the reviewer's was accepted: the
  simple people list in M2. Stays DRAFT.
