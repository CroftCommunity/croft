# Platform posture — what Croft promises, per platform

**Read this before writing a sentence of user-facing copy about background
behaviour, offline, or "works peer-to-peer."** The constraints below are platform
policy, not implementation gaps, and no amount of engineering removes them.

Sources: `discovery/alpha/thinking/ios-opportunistic-p2p.md`,
`thinking/app/platforms/*.md`, `thinking/app/estate-architecture-and-browser-constraints.md`,
`research/2026-07-27-social-tree-factcheck.md` §7, ROADMAP_TODO E71.

## The promise (owner decision, 2026-08-11)

> **Best effort, stated plainly — and not forever.**

Two halves, both binding:

- **Stated plainly.** We do not imply deterministic background delivery on a
  platform that cannot provide it. The limitation is named in the product, not
  buried.
- **Not forever.** This is a *dated posture*, not a permanent excuse. It is
  revisited when any of the triggers below fire.

**Revisit triggers** — any one reopens this document:
1. iOS gains a usable long-lived background socket or an equivalent primitive.
2. The meer's delivery reliability is measured well enough to promise something
   stronger than best-effort.
3. We decide to depend on push (APNs/FCM) as a *guaranteed* wake path rather than
   an opportunistic one — which is a governance decision, not a technical one
   (see "The push dependency" below).

Undated "best effort" is how a limitation becomes permanent by neglect. If this
file has not been reviewed in a year, that itself is the finding.

## iOS — the sharpest case

**You cannot hold a background socket.** Device-to-device P2P is therefore
**opportunistic, never deterministic**, and spontaneous off-grid meshing is
aspirational and unproven.

The structural consequence, and it is not a small one: **the meer is the
dependable backbone, not a bonus.** Any design that treats direct P2P as the
primary path and the meer as a fallback has the dependency backwards on iOS.

The working pattern (as shipped by Delta Chat and Berty):

```
OS event (push / BackgroundTasks) → native shell wakes
  → Rust core over UniFFI → ephemeral endpoint
  → one stateless write/read across the swarm
  → signal completion before the window closes
```

Other iOS facts that bite:

- **Every iOS browser is WebKit.** Browser-engine constraints are iOS constraints,
  not Safari quirks.
- **Cross-subdomain shared storage fails on WebKit** — partitioned per subdomain,
  confirmed on real shipping Safari. Topology is single-origin core + isolated
  subdomains.
- **WebKit evicts script-writable storage after 7 days**, exempted by
  `storage.persist()` **and** Home-Screen install. A web surface must request
  persistence and prefer install.
- **Not available on iOS Safari:** `share_target`, `protocol_handlers`,
  `file_handlers`, Background Sync, Periodic Background Sync,
  `navigator.connection`, File System Access pickers.

### What iOS grants an app with no server and no push (read 2026-12-22)

Read from Apple's own pages for the real-constraints plan (MR.8). **Nothing here was
measured and no iPhone was used**; no iPhone is registered. Each sentence is anchored to the
page it quotes. The full reading, with every quote, the pages read, the pages that could not
be read and what was not found, is `docs/PLATFORM-POSTURE-ios-reading-2026-12-22.md`. Three
options exist, and none of them is chosen here.

**(a) Exchange in the foreground, plus whatever background refresh the system grants.**
In the foreground the app may browse, advertise and connect on the local network once the
person has allowed it. In the background it is at the system's discretion: "The system
decides the best time to launch your background task, and provides your app up to 30 seconds
of background runtime"
(`developer.apple.com/documentation/backgroundtasks/choosing-background-strategies-for-your-app`).
It cannot keep listening: Apple's own instruction for the move to the background is to
"Unregister from Bonjour services and close any listening sockets associated with them"
(`developer.apple.com/documentation/uikit/preparing-your-ui-to-run-in-the-background`), and
the time it has to finish is bounded: "Apps running background tasks have a finite amount of
time in which to run them … If you don't call `endBackgroundTask(_:)` for each task before
time expires, the system kills the app"
(`developer.apple.com/documentation/uikit/uiapplication/beginbackgroundtask(expirationhandler:)`).
What it cannot do: choose when it runs, or count on running at all in Low Power Mode or
with Background App Refresh turned off. Unsourced: how often a refresh is granted (Apple
gives no number), and whether a refresh still runs after the person force-quits the app.

**(b) Bluetooth proximity between nearby devices.** This is something iOS offers; it is
not a presence source of the spec (P2:776-782) and not one of its helper roles, so adopting
it would be a proposal to the spec through the spec-proposals plan, not a choice this
repository can make by building it. With the Bluetooth background modes declared, the
system wakes a suspended app for Bluetooth events, briefly: "Upon being woken up, an app has
around 10 seconds to complete a task"
(Apple's Core Bluetooth background guide, an archive page of 2013, no longer updated).
A backgrounded iPhone advertises in a reduced form: "While your app is in the background,
the local name isn't advertised and all service UUIDs are in the overflow area"
(`developer.apple.com/documentation/corebluetooth/cbperipheralmanager/startadvertising(_:)`),
which Apple says is discoverable only by an iOS device explicitly scanning for it. And it
does not survive the person closing the app: Apple's table of when Bluetooth state
restoration relaunches an app answers "App Force Quit by the user" with "NO"
(`developer.apple.com/library/archive/qa/qa1962/_index.html`, 2017, archive). Unsourced:
what an Android phone sees of a backgrounded iPhone's advertisement, and how much data the
path carries.

**(c) A content-free wake hint, sent by a declared helper.** A silent push can wake the app
for thirty seconds to attempt (a) or (b). It is not dependable: "The system treats
background notifications as low priority: you can use them to refresh your app's content,
but the system doesn't guarantee their delivery. In addition, the system may throttle the
delivery of background notifications if the total number becomes excessive … don't try to
send more than two or three per hour"
(`developer.apple.com/documentation/usernotifications/pushing-background-updates-to-your-app`).
It does not reach a closed app: "the system does not automatically launch your app if the
user has force-quit it. In that situation, the user must relaunch your app or restart the
device before the system attempts to launch your app automatically again"
(`developer.apple.com/documentation/uikit/uiapplicationdelegate/application(_:didreceiveremotenotification:fetchcompletionhandler:)`).
And it needs something outside the two phones to ask Apple's push service to send it. That
sender is a helper, to be declared like any other, and with it this option is no longer "no
server at all".

**What follows for the promise above.** On iOS, two phones with no helper exchange messages
when both apps are open, and otherwise when the system happens to grant a window on both at
once. The pages give no figure for how often that is, so nothing here says it. The meer as
the dependable path on iOS, stated above, stands.

## Android — first target, and more forgiving

Foreground services + WorkManager give a workable background story — materially
better than iOS, still not guaranteed. Doze, app-standby and OEM battery killers
throttle background sync, with real per-OEM variance.

Keystore for secrets; FCM as the wake path.

## Web

OPFS is available broadly, **but OPFS is speed, not ownership** — same
eviction/quota regime as IndexedDB, not user-visible, gone on clear-site-data.
Never sell it as durability.

Folder-mirrored continuous export (`showDirectoryPicker`) is **desktop-Chromium
only** — not Firefox, not Safari, not Chrome on Android. So it is a desktop
differentiator, and **mobile needs a separate durability story**: second device,
peers who can re-admit you, explicit identity export.

## The push dependency (open, and it is a values question)

APNs and FCM are the only reliable wake primitives on iOS and Android. Depending
on them puts Apple and Google in the delivery path of a project whose stance is
*no central operator*.

This is **unresolved**, on both platforms, and it is the owner's call — not an
engineering trade-off to be optimised away. Options range from push-as-hint (the
payload carries nothing; it only wakes a device that then syncs from the meer) to
push-as-transport (rejected on its face). The hint shape preserves the property
that the wake channel learns nothing, and is the direction to explore first.

## App-store survivability

The gate is **governance posture, not decentralization**. A decentralized
transport does not exempt an app from review and can make it harder to clear: the
reviewer asks whether you can demonstrate control over abuse, discovery and
takedown. The recorded posture is Signal's *deny-the-surface* path — discovery off
by default, scale caps on broadcast, blind admission choke, block and report
handled blind — over Telegram's readable-moderation path.

Full case and reasoning: `discovery/beta/fenced/app-store-survivability-and-abuse-posture.md`.
