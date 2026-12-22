# MR8: what iOS lets a serverless peer-to-peer messaging app do in the background

Reading only, 2026-12-22; nothing was measured; no iPhone was used.

## How to read this file

The subject is an iOS app with no server of its own and no push notifications, which needs to
exchange small encrypted messages with another device on the same Wi-Fi or nearby.

Every claim below carries a quote id (Q1, Q2, ...), a URL, and a short verbatim quote. The text of
each page was fetched on 2026-12-22 (2:30 PM to 2:50 PM, UTC-6) and the quotes were copied from the
fetched text, not from memory. Sources are marked by kind:

- **[doc]** current Apple developer documentation (`developer.apple.com/documentation/...`).
- **[technote]** a current Apple technote (`developer.apple.com/documentation/technotes/...`).
- **[archive]** Apple's Documentation Archive (`developer.apple.com/library/archive/...`). These
  pages are Apple's own but are no longer updated. Secondary.
- **[wwdc]** a WWDC session transcript on `developer.apple.com/videos/...`. Secondary.
- **[support]** an Apple Support article (`support.apple.com`). Secondary.

Where a sentence could not be found, the text says "not found in the pages read". The full list of
pages read, and of pages that could not be read, is at the end.

Two cautions about the sources themselves:

- The Core Bluetooth background guide (Q40 to Q52) is dated 2013 and the state restoration Q&A (Q53,
  Q54) is dated 2017. Both are archive pages. The current reference pages (Q36 to Q39, Q55 to Q58)
  agree with them where they overlap, but the archive pages are the only place several of the
  statements appear.
- The networking and multitasking technote (Q30 to Q33) is dated 2011 and carries Apple's own banner
  "This document is no longer being updated."

---

## 1. Background App Refresh (BGAppRefreshTask)

**What it is and what it needs.**

- Q1 [doc] https://developer.apple.com/documentation/backgroundtasks/bgapprefreshtask
  > "Use app refresh tasks for updating your app with small bits of information, such as the latest stock values."
- Q2 [doc] same page
  > "Executing app refresh tasks requires setting the `fetch` `UIBackgroundModes` capability."

**What triggers it.** The app submits a request; the system, not the app, chooses the moment.

- Q3 [doc] https://developer.apple.com/documentation/backgroundtasks/choosing-background-strategies-for-your-app
  > "The system decides the best time to launch your background task, and provides your app up to 30 seconds of background runtime. Complete your work within this time period and call `setTaskCompleted(success:)`, or the system terminates your app."
- Q4 [doc] https://developer.apple.com/documentation/backgroundtasks/bgtaskrequest/earliestbegindate
  > "However, the system doesn’t guarantee launching the task at the specified date, but only that it won’t begin sooner."
- Q5 [doc] https://developer.apple.com/documentation/backgroundtasks/bgtaskscheduler/submit(_:)
  > "There can be a total of 1 refresh task and 10 processing tasks scheduled at any time."

**How often.** No number of launches per hour or per day was found in the pages read. What Apple
does state:

- Q6 [doc] https://developer.apple.com/documentation/backgroundtasks/starting-and-terminating-tasks-during-development
  > "The delay between the time you schedule a background task and when the system launches your app to run the task can be many hours."
- Q7 [wwdc] https://developer.apple.com/videos/play/wwdc2019/707/ (Advances in App Background Execution)
  > "How often your app is launched and at what times depends on how the user has historically used your app."
- Q8 [wwdc] same session
  > "This also means that an app that isn't used as frequently may not launch as frequently as well."

**How long it may run.** Up to 30 seconds (Q3). The older fetch entry point states the same figure:

- Q9 [doc] https://developer.apple.com/documentation/uikit/uiapplicationdelegate/application(_:performfetchwithcompletionhandler:)
  > "When this method is called, your app has up to 30 seconds of wall-clock time to perform the download operation and call the specified completion handler block."
- Q10 [doc] https://developer.apple.com/documentation/backgroundtasks/bgtask/expirationhandler
  > "The handler may be called before the background process uses the full amount of its allocated time."

**What makes the system run it less.**

- Q11 [doc] https://developer.apple.com/documentation/uikit/uiapplicationdelegate/application(_:performfetchwithcompletionhandler:)
  > "If your app takes a long time to call the completion handler, it may be given fewer future opportunities to fetch data in the future."
- Q12 [wwdc] https://developer.apple.com/videos/play/wwdc2019/707/
  > "The BG Task Scheduler is your interface to the systems intelligent, dynamic activity scheduler that constantly monitors various system conditions including battery level, app usage, network connectivity, and more."
- Q13 [doc] https://developer.apple.com/documentation/uikit/uiapplication/backgroundrefreshstatus
  > "Background App Refresh is disabled automatically when a device is operating in low-power mode. When this happens, the time available for performing background tasks is reduced to save power."
- Q14 [support] https://support.apple.com/en-us/101604 (Use Low Power Mode to save battery life on your iPhone or iPad)
  > "Low Power Mode reduces power usage by limiting certain features:" ... "Turns off Background App Refresh"
- Infrequent use of the app is also a stated cause (Q7, Q8).

**Whether the user can turn it off.** Yes, per app or for the whole system, and a restricted user
cannot turn it back on.

- Q15 [doc] https://developer.apple.com/documentation/uikit/uibackgroundrefreshstatus/denied
  > "The user explicitly disabled background behavior for this app or for the whole system."
- Q16 [doc] https://developer.apple.com/documentation/uikit/uiapplication/backgroundrefreshstatus
  > "A restricted user, such as one who is managed under parental controls, can’t enable Background App Refresh."

**Whether it runs after the user force-quits the app.** Not found in the pages read. No sentence in
the Background Tasks pages read (BGAppRefreshTask, BGAppRefreshTaskRequest, BGTaskScheduler,
`submit(_:)`, `register(...)`, BGTask, expirationHandler, earliestBeginDate, Choosing Background
Strategies, Using background tasks to update your app, Starting and Terminating Tasks During
Development) says what happens to a scheduled refresh task after a force-quit. The WWDC 2020 session
"Background execution demystified" (https://developer.apple.com/videos/play/wwdc2020/10063/) is
indexed as covering the App Switcher as a factor, but that URL redirected to the WWDC20 index page
when fetched and no transcript could be read, so nothing is quoted from it. The force-quit
statements that were found are about two other mechanisms: a background push (Q26, Q27) and
Bluetooth state restoration (Q53).

---

## 2. BGProcessingTask

**When it runs.** When the device is idle; the system picks the time.

- Q17 [doc] https://developer.apple.com/documentation/backgroundtasks/bgprocessingtask
  > "Processing tasks run only when the device is idle. The system terminates any background processing tasks running when the user starts using the device. Background refresh tasks aren’t affected."
- Q18 [doc] https://developer.apple.com/documentation/backgroundtasks/choosing-background-strategies-for-your-app
  > "Schedule these types of background tasks using `BGProcessingTask`, and the system decides the best time to launch your background task."

**Charging.** A request can require external power. A flat statement in the reference pages that
processing tasks run only while charging was not found in the pages read; the reference page says
"idle" (Q17) and offers the option (Q19). The WWDC session describes a tendency, not a rule (Q20).

- Q19 [doc] https://developer.apple.com/documentation/backgroundtasks/bgprocessingtaskrequest/requiresexternalpower
  > "A Boolean specifying if the processing task requires a device connected to power."
- Q20 [wwdc] https://developer.apple.com/videos/play/wwdc2019/707/
  > "Now, depending on the specific type of device and various system conditions and policies, we may tend to launch apps while they're plugged in and on charger anyway."

**How long.** "Minutes", with no fixed figure found in the pages read, and the system can interrupt.

- Q21 [doc] https://developer.apple.com/documentation/backgroundtasks/bgprocessingtask
  > "Although processing tasks can run for minutes, the system can interrupt the process."
- Q22 [wwdc] https://developer.apple.com/videos/play/wwdc2019/707/
  > "Background processing tasks give your apps several minutes of runtime at system friendly times"

**Network availability.** Not assured unless the request asks for it.

- Q23 [doc] https://developer.apple.com/documentation/backgroundtasks/bgprocessingtaskrequest/requiresnetworkconnectivity
  > "A Boolean specifying if the processing task requires network connectivity."
- Q24 [wwdc] https://developer.apple.com/videos/play/wwdc2019/707/
  > "You should make sure to set this to true if you actually require network connectivity for your task because otherwise we may launch your task at a time where there is no network and you won't be able to do much work."

Neither page says whether "network connectivity" means the particular Wi-Fi network a peer is on.
That is not found in the pages read.

**Whether timing can be relied on.** No. The earliest date is a floor only (Q4), the delay can be
many hours (Q6), and the system chooses the time (Q18).

---

## 3. Silent (background) push notifications

For completeness only. The app in question sends none unless a helper is declared.

**Priority, throttling, "not guaranteed", per-hour guidance.**

- Q25 [doc] https://developer.apple.com/documentation/usernotifications/pushing-background-updates-to-your-app
  > "The system treats background notifications as low priority: you can use them to refresh your app’s content, but the system doesn’t guarantee their delivery. In addition, the system may throttle the delivery of background notifications if the total number becomes excessive. The number of background notifications allowed by the system depends on current conditions, but don’t try to send more than two or three per hour."
- Q25a [doc] https://developer.apple.com/documentation/backgroundtasks/choosing-background-strategies-for-your-app
  > "If you send background pushes more frequently than three times per hour, the system imposes rate limitations."
- Q25b [doc] https://developer.apple.com/documentation/usernotifications/sending-notification-requests-to-apns (the `background` push type)
  > "Always use priority `5`. Using priority `10` is an error."
- Q25c [doc] same page (the `apns-priority` header)
  > "Specify `5` to send the notification based on power considerations on the user’s device."
- Q25d [doc] same page
  > "Your notifications may also get throttled, saved in storage, and in some cases, not delivered."
- Q25e [doc] https://developer.apple.com/documentation/usernotifications/pushing-background-updates-to-your-app
  > "When the system receives a new background notification, it discards the older notification and only holds the newest one."

**Payload limit.**

- Q25f [doc] https://developer.apple.com/documentation/usernotifications/generating-a-remote-notification
  > "For all other remote notifications, the maximum payload size is 4 KB (4096 bytes)."

**Run time once delivered.**

- Q25g [doc] https://developer.apple.com/documentation/usernotifications/pushing-background-updates-to-your-app
  > "Your app has 30 seconds to perform any tasks and call the provided completion handler."
- Q25h [doc] https://developer.apple.com/documentation/uikit/uiapplicationdelegate/application(_:didreceiveremotenotification:fetchcompletionhandler:)
  > "Apps that use significant amounts of power when processing remote notifications may not always be woken up early to process future notifications."

**After a force-quit.**

- Q26 [doc] https://developer.apple.com/documentation/uikit/uiapplicationdelegate/application(_:didreceiveremotenotification:fetchcompletionhandler:)
  > "However, the system does not automatically launch your app if the user has force-quit it. In that situation, the user must relaunch your app or restart the device before the system attempts to launch your app automatically again."
- Q27 [doc] https://developer.apple.com/documentation/usernotifications/pushing-background-updates-to-your-app
  > "If something force quits or kills the app, the system discards the held notification."

**The user's setting also applies.** Apple's push metrics page lists, among the things that affect
delivery:

- Q28 [doc] https://developer.apple.com/documentation/usernotifications/viewing-the-status-of-push-notifications-using-metrics-and-apns
  > "A person’s actions, such as disabling push notifications or background refresh"

---

## 4. Local network

**The permission prompt and the two Info.plist keys.**

- Q29 [doc] https://developer.apple.com/documentation/bundleresources/information-property-list/nslocalnetworkusagedescription
  > "Any app that uses the local network, directly or indirectly, should include this description. This includes apps that use Bonjour and services implemented with Bonjour, as well as direct unicast or multicast connections to local hosts."
- Q29a [doc] https://developer.apple.com/documentation/bundleresources/information-property-list/nsbonjourservices
  > "Include all service types that your app expects to use."
- Q29b [technote] https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy
  > "All Bonjour operations require local network access."

  The same technote's table lists "Registering a service with Bonjour", "Browsing for Bonjour
  services" and "Resolving a Bonjour service" each as "yes", and adds:
  > "These checks apply to all APIs that use Bonjour, including `dnssd`, `Network` framework, and Multipeer Connectivity."
- Q29c [wwdc] https://developer.apple.com/videos/play/wwdc2020/10110/ (Support local network privacy in your app)
  > "Apps now trigger a prompt the first time they try to interact with the local network. Until permission is granted, all local network communication is blocked."
- Q29d [wwdc] same session
  > "The permission for your app can be checked and modified at any time in the Privacy panel of Settings under Local Network."
- Q29e [doc] https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.networking.multicast
  > "Your app must have this entitlement to send or receive IP multicast or broadcast on iOS. It also allows your app to browse and advertise arbitrary Bonjour service types."

  (Bonjour browsing and advertising of the app's own declared service types goes through the system
  and is the Q29a/Q29b case; Q29e is for custom multicast and for arbitrary service types.)

**The prompt cannot appear from the background.**

- Q29f [technote] https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy
  > "If an iOS app is in the background and performs a local network operation while its Local Network privilege is undetermined, the system denies that operation without presenting the local network alert."

**Whether Bonjour browsing, advertising, or sockets keep working in the background or suspended.**

A sentence stating that Bonjour browsing or advertising continues, or stops, for a backgrounded app
that has already been granted the permission was not found in the current reference pages read
(NWBrowser, NWListener, NSBonjourServices, NSLocalNetworkUsageDescription, TN3179, TN3151). What
Apple does state:

- Q30 [doc] https://developer.apple.com/documentation/uikit/preparing-your-ui-to-run-in-the-background
  (listed among the tasks to perform during a background transition)
  > "Unregister from Bonjour services and close any listening sockets associated with them."
- Q31 [archive] https://developer.apple.com/library/archive/technotes/tn2277/_index.html (TN2277, Networking and Multitasking, 2011, no longer updated)
  > "When the app is suspended, no code within the app's process executes. This makes it impossible for the app to handle incoming network data. Furthermore, while the app is suspended the system may choose to reclaim resources out from underneath a network socket used by the app, thereby closing the network connection represented by that socket."
- Q32 [archive] same technote, on a listening socket left open
  > "If a client connects to the socket, the kernel will accept the connection but your app won't communicate over it."
- Q33 [archive] same technote
  > "Keep in mind that, when your app closes a listening socket, it should also stop any Bonjour registrations for that socket."
- Q34 [doc] https://developer.apple.com/documentation/multipeerconnectivity
  > "If the app moves into the background, the framework stops advertising and browsing and disconnects any open sessions. Upon returning to the foreground, the framework automatically resumes advertising and browsing, but the developer must reestablish any closed sessions."
- Q35 [technote] https://developer.apple.com/documentation/technotes/tn3151-choosing-the-right-networking-api
  > "This is most important on iOS, iPadOS, tvOS, watchOS, and visionOS, where the system suspends your app shortly after the user moves it to the background."

No background mode for local-network listening exists in the list of `UIBackgroundModes` values read
(audio, bluetooth-central, bluetooth-peripheral, external-accessory, fetch, location,
nearby-interaction, network-authentication, newsstand-content, processing, push-to-talk,
remote-notification, screen-capture, voip;
https://developer.apple.com/documentation/bundleresources/information-property-list/uibackgroundmodes).
The page lists the values; it does not state the absence as a sentence.

---

## 5. Core Bluetooth in the background

**The usage description.**

- Q36 [doc] https://developer.apple.com/documentation/bundleresources/information-property-list/nsbluetoothalwaysusagedescription
  > "This key is required if your app uses the device’s Bluetooth interface."

**Without a background mode.**

- Q40 [archive] https://developer.apple.com/library/archive/documentation/NetworkingInternetWeb/Conceptual/CoreBluetooth_concepts/CoreBluetoothBackgroundProcessingForIOSApps/PerformingTasksWhileYourAppIsInTheBackground.html (Core Bluetooth Programming Guide, 2013)
  > "On the central side, foreground-only apps—apps that have not declared to support either of the Core Bluetooth background execution modes—cannot scan for and discover advertising peripherals while in the background or while suspended. On the peripheral side, advertising is disabled, and any central trying to access a dynamic characteristic value of one of the app’s published services receives an error."
- Q37 [doc] https://developer.apple.com/documentation/corebluetooth/cbperipheralmanager
  > "That said, if your app hasn’t specified the `bluetooth-peripheral` background mode, the contents of its services become disabled when it’s in the background or in a suspended state."

**The two background modes.**

- Q41 [archive] same guide
  > "bluetooth-central—The app communicates with Bluetooth low energy peripherals using the Core Bluetooth framework."
  > "bluetooth-peripheral—The app shares data using the Core Bluetooth framework."
- Q42 [archive] same guide
  > "When your app declares this, the system wakes it up from a suspended state to allow it to handle Bluetooth-related events."
- Q43 [archive] same guide, bluetooth-central
  > "While your app is in the background you can still discover and connect to peripherals, and explore and interact with peripheral data."
- Q44 [archive] same guide, bluetooth-peripheral
  > "When this key-value pair is included in the app’s Info.plist file, the system wakes up your app to process read, write, and subscription events."

**What is restricted when scanning in the background.**

- Q38 [doc] https://developer.apple.com/documentation/corebluetooth/cbcentralmanager/scanforperipherals(withservices:options:)
  > "Your app can scan for Bluetooth devices in the background by specifying the `bluetooth-central` background mode. To do this, your app must explicitly scan for one or more services by specifying them in the `serviceUUIDs` parameter."
- Q45 [archive] the guide
  > "The CBCentralManagerScanOptionAllowDuplicatesKey scan option key is ignored, and multiple discoveries of an advertising peripheral are coalesced into a single discovery event."
- Q46 [archive] the guide
  > "If all apps that are scanning for peripherals are in the background, the interval at which your central device scans for advertising packets increases. As a result, it may take longer to discover an advertising peripheral."

**What is restricted when advertising in the background.**

- Q39 [doc] https://developer.apple.com/documentation/corebluetooth/cbperipheralmanager/startadvertising(_:)
  > "While your app is in the background, the local name isn’t advertised and all service UUIDs are in the overflow area."
- Q39a [doc] same page
  > "These services are discoverable only by an iOS device explicitly scanning for them."
- Q39b [doc] same page
  > "The peripheral manager only supports two keys: `CBAdvertisementDataLocalNameKey` and `CBAdvertisementDataServiceUUIDsKey`."
- Q39c [doc] same page
  > "Core Bluetooth advertises data on a “best effort” basis, due to limited space and because there may be multiple apps advertising simultaneously."
- Q47 [archive] the guide
  > "If all apps that are advertising are in the background, the frequency at which your peripheral device sends advertising packets may decrease."

**How long a Bluetooth wake lasts, and the limits on it.**

- Q48 [archive] the guide
  > "Upon being woken up, an app has around 10 seconds to complete a task. Ideally, it should complete the task as fast as possible and allow itself to be suspended again. Apps that spend too much time executing in the background can be throttled back by the system or killed."
- Q49 [archive] the guide
  > "Even if your app supports one or both of the Core Bluetooth background execution modes, it can’t run forever. At some point, the system may need to terminate your app to free up memory for the current foreground app—causing any active or pending connections to be lost, for instance."
- Q49a [archive] the guide
  > "Apps should be session based and provide an interface that allows the user to decide when to start and stop the delivery of Bluetooth-related events."

**A newer exception.**

- Q50 [doc] https://developer.apple.com/documentation/corebluetooth
  > "In iOS 26 and later, your app can continue certain activities in the background if the app starts a Live Activity before it goes to the background. If your app has an instantiated `CBManager` and starts a Live Activity, it can use the same privileges while in the background that it uses when it is in the foreground."

**State preservation and restoration: what it restores.**

- Q51 [archive] the guide
  > "Because state preservation and restoration is built in to Core Bluetooth, your app can opt in to this feature to ask the system to preserve the state of your app’s central and peripheral managers and to continue performing certain Bluetooth-related tasks on their behalf, even when your app is no longer running. When one of these tasks completes, the system relaunches your app into the background and gives your app the opportunity to restore its state and to handle the event appropriately."
- Q52 [archive] the guide, for a central manager the system keeps track of
  > "The services the central manager was scanning for (and any scan options specified when the scan started)"
  > "The peripherals the central manager was trying to connect to or had already connected to"
  > "The characteristics the central manager was subscribed to"

  and for a peripheral manager
  > "The data the peripheral manager was advertising"
  > "The services and characteristics the peripheral manager published to the device’s database"
  > "The centrals that were subscribed to your characteristics’ values"
- Q55 [doc] https://developer.apple.com/documentation/corebluetooth/cbcentralmanagerdelegate/centralmanager(_:willrestorestate:)
  > "The system invokes this method when relaunching your app to service active or pending connections and scans that were in progress when your app stopped."
- Q56 [doc] https://developer.apple.com/documentation/corebluetooth/cbperipheralmanagerdelegate/peripheralmanager(_:willrestorestate:)
  > "The system invokes this method when relaunching your app to handle active advertising or peripheral operations in progress when your app stopped."
- Q57 [doc] https://developer.apple.com/documentation/corebluetooth/cbcentralmanageroptionrestoreidentifierkey
  > "In scene-based apps that adopt `UISceneDelegate`, `launchOptions` is always `nil` on launch, so `UIApplicationLaunchOptionsBluetoothCentralsKey` is not available to deliver identifiers. Persist the UID yourself (for example, in `UserDefaults`) and pass it to `init(delegate:queue:options:)` on every launch."
- Q58 [doc] https://developer.apple.com/documentation/corebluetooth/cbcentralmanager/connect(_:options:)
  > "Attempts to connect to a peripheral don’t time out."

**Whether it relaunches an app the user force-quit.** No.

- Q53 [archive] https://developer.apple.com/library/archive/qa/qa1962/_index.html (Technical Q&A QA1962, 2017). Table 1, "Conditions for Bluetooth State Restoration to relaunch your app":
  > "App Force Quit by the user" ... "NO"

  The same table gives "App removed from memory ... YES", "App crashed ... YES", "Bluetooth power
  toggled ... NO", and "Device restarted ... YES (see notes)" with the note "If the device requires
  a passcode to unlock, apps will not be relaunched until the device is unlocked for the first time
  after a restart".
- Q54 [archive] same Q&A
  > "Also, it is important to keep in mind that the app will be relaunched and restored if and only if it is pending on a specific Bluetooth event or action (like scanning, connecting, or a subscribed notification characteristic), and this event has occurred."

A current (non-archive) reference page that repeats the force-quit row was not found in the pages
read.

---

## 6. How long an app keeps running after it goes to the background

**By default: seconds, then suspension.**

- Q59 [doc] https://developer.apple.com/documentation/uikit/extending-your-app-s-background-execution-time
  > "When your app moves to the background, the system calls your app delegate’s `applicationDidEnterBackground(_:)` method. That method has five seconds to perform any tasks and return. Shortly after that method returns, the system puts your app into the suspended state."

**With beginBackgroundTask: a finite, unstated amount.** A number of seconds for the extended time
was not found in the pages read. Apple states it as "limited" and "finite", readable at run time.

- Q60 [doc] https://developer.apple.com/documentation/uikit/uiapplication/beginbackgroundtask(expirationhandler:)
  > "Apps running background tasks have a finite amount of time in which to run them. (You can find out the maximum background time available using the `backgroundTimeRemaining` property.) If you don’t call `endBackgroundTask(_:)` for each task before time expires, the system kills the app."
- Q61 [doc] same page, the handler parameter
  > "A handler to be called shortly before the app’s remaining background time reaches 0."
- Q62 [doc] same page
  > "This method returns `invalid` if running in the background isn’t possible."
- Q63 [doc] https://developer.apple.com/documentation/uikit/uiapplication/backgroundtimeremaining
  > "System conditions may end background execution earlier, either by calling the expiration handler, or by terminating the app."
- Q64 [doc] https://developer.apple.com/documentation/backgroundtasks/choosing-background-strategies-for-your-app
  > "The system grants your app a limited amount of time to perform its work once it enters the background. Don’t exceed this time, and use the expiration handler to cover the case where the time has depleted to cancel or defer the work."
- Q65 [doc] same page, on what this is for
  > "Consider this approach if your app needs to finish sending a message or complete saving a file."

**After suspension.**

- Q66 [doc] https://developer.apple.com/documentation/uikit/managing-your-app-s-life-cycle
  > "By contrast, a background app must do as little work as possible, and preferably nothing, because it’s offscreen."
- Q67 [doc] https://developer.apple.com/documentation/xcode/configuring-background-execution-modes
  > "Typically, an app is in a suspended state when it’s in the background."

---

## Closing: the three options, stated without recommendation

Each sentence is tied to the quote ids above. "Not found" means the pages read do not say.

### (a) Exchange only while in the foreground, plus opportunistic background refresh

What it can do:

- While the app is in the foreground it may browse, advertise and connect on the local network once
  the user has granted the local network permission, with the usage string and Bonjour service types
  declared (Q29, Q29a, Q29b, Q29c).
- When the user leaves the app, an exchange already under way can be given a limited, finite amount
  of extra time, and Apple names finishing sending a message as a use for it (Q60, Q64, Q65).
- The app can ask to be launched later for a refresh task of up to 30 seconds (Q3), and for a
  processing task of minutes while the device is idle (Q17, Q21).

What it cannot do:

- It cannot choose when a refresh or processing task runs; the system decides, the earliest date is
  only a floor, and the wait can be many hours (Q3, Q4, Q6, Q18).
- It cannot count on a refresh happening at all for a little-used app, in Low Power Mode, or when
  the user has turned Background App Refresh off (Q8, Q13, Q14, Q15).
- It cannot receive anything while suspended: no code runs, and a listening socket left open accepts
  connections the app never answers (Q31, Q32); Apple's guidance is to unregister Bonjour services
  and close listening sockets on the way to the background (Q30).
- It cannot run past the extended time; the app is suspended shortly after going to the background,
  and is killed if a background task is not ended in time (Q59, Q60, Q63).
- It cannot trigger the local network permission prompt from the background (Q29f).
- Whether a refresh task still runs after a force-quit: not found in the pages read.
- Whether a refresh or processing task that does run will find the other device reachable on the
  same Wi-Fi at that moment: not found in the pages read; a processing task may be launched with no
  network at all unless it asks for one (Q24).

### (b) Bluetooth proximity between nearby devices

What it can do:

- With the `bluetooth-central` and `bluetooth-peripheral` background modes declared, the system
  wakes a suspended app for Bluetooth events, and the app can discover, connect, and handle read,
  write and subscription requests while in the background (Q42, Q43, Q44).
- It can keep advertising and scanning in the background, in a reduced form (Q38, Q39).
- With state preservation and restoration opted in, the system keeps scans, pending connections,
  subscriptions and advertising going after it terminates the app for memory, and relaunches the app
  into the background when one of those events occurs (Q51, Q52, Q55, Q56); a pending connection
  attempt does not time out (Q58).
- In iOS 26 and later, an app that starts a Live Activity before going to the background keeps its
  foreground Bluetooth privileges (Q50).

What it cannot do:

- Without the background modes it cannot scan or advertise at all once in the background or
  suspended (Q40, Q37).
- In the background it cannot advertise a local name, and its service UUIDs move to an overflow area
  that Apple says is discoverable only by an iOS device explicitly scanning for them (Q39, Q39a);
  what a non-iOS scanner sees of a backgrounded iPhone is not stated beyond that sentence.
- In the background it cannot scan without naming service UUIDs, cannot receive duplicate
  discoveries, and scans and advertises less often when every Bluetooth app is in the background
  (Q38, Q45, Q46, Q47).
- It cannot run for long on each wake: around 10 seconds, with throttling or termination for apps
  that take too much (Q48), and it cannot run forever (Q49).
- It is not relaunched after the user force-quits it, nor after Bluetooth power is toggled, and
  after a restart not until the first unlock (Q53); it is relaunched only for a pending Bluetooth
  event that has occurred (Q54).
- The message size or throughput available over this path: not found in the pages read.

### (c) A content-free wake hint (a silent push sent by a declared helper)

What it can do:

- A background push wakes or launches the app in the background without alerting the user and gives
  it 30 seconds (Q25g), which the app could spend on the exchange in (a) or (b).
- The push can be content-free: the payload limit of 4 KB (Q25f) bounds what could be carried, and
  nothing requires the payload to carry message content.

What it cannot do:

- It cannot guarantee a wake: Apple treats background notifications as low priority, does not
  guarantee delivery, and may throttle them (Q25, Q25d).
- It cannot be sent often: Apple's guidance is no more than two or three per hour, with rate limits
  beyond that (Q25, Q25a), and only at priority 5 (Q25b, Q25c).
- It cannot queue: a newer background notification replaces the one being held (Q25e).
- It cannot wake an app the user force-quit; the held notification is discarded and the system does
  not launch the app again until the user relaunches it or restarts the device (Q26, Q27).
- It is affected by the user disabling background refresh (Q28), and an app that uses significant
  power when woken may not be woken early in future (Q25h).
- It cannot exist without something outside the two devices sending the request to Apple's push
  service; that sender is the declared helper, and this option therefore departs from "no server of
  its own" to exactly that extent. (This sentence restates the premise of the option; the pages
  quoted describe the provider request in Q25b and Q25c.)
- Once woken, it has the same local-network and Bluetooth limits as any backgrounded app (Q29f, Q30,
  Q31, Q38, Q39); whether the peer is reachable in those 30 seconds is not found in the pages read.

---

## Pages read

Current documentation [doc], fetched as the page's own JSON
(`developer.apple.com/tutorials/data/documentation/<path>.json`, the data behind
`developer.apple.com/documentation/<path>`):

- backgroundtasks; backgroundtasks/bgapprefreshtask; backgroundtasks/bgapprefreshtaskrequest;
  backgroundtasks/bgprocessingtask; backgroundtasks/bgprocessingtaskrequest;
  backgroundtasks/bgprocessingtaskrequest/requiresexternalpower;
  backgroundtasks/bgprocessingtaskrequest/requiresnetworkconnectivity; backgroundtasks/bgtask;
  backgroundtasks/bgtask/expirationhandler; backgroundtasks/bgtask/settaskcompleted(success:);
  backgroundtasks/bgtaskrequest/earliestbegindate; backgroundtasks/bgtaskscheduler;
  backgroundtasks/bgtaskscheduler/submit(_:);
  backgroundtasks/bgtaskscheduler/register(fortaskwithidentifier:using:launchhandler:);
  backgroundtasks/choosing-background-strategies-for-your-app;
  backgroundtasks/starting-and-terminating-tasks-during-development;
  backgroundtasks/refreshing-and-maintaining-your-app-using-background-tasks;
  backgroundtasks/performing-long-running-tasks-on-ios-and-ipados; backgroundtasks/bgcontinuedprocessingtask
- uikit/using-background-tasks-to-update-your-app; uikit/extending-your-app-s-background-execution-time;
  uikit/about-the-background-execution-sequence; uikit/managing-your-app-s-life-cycle;
  uikit/preparing-your-ui-to-run-in-the-background;
  uikit/uiapplication/beginbackgroundtask(expirationhandler:);
  uikit/uiapplication/beginbackgroundtask(withname:expirationhandler:);
  uikit/uiapplication/backgroundtimeremaining; uikit/uiapplication/backgroundrefreshstatus;
  uikit/uibackgroundrefreshstatus (and /denied, /restricted);
  uikit/uiapplication/setminimumbackgroundfetchinterval(_:);
  uikit/uiapplicationdelegate/application(_:performfetchwithcompletionhandler:);
  uikit/uiapplicationdelegate/application(_:didreceiveremotenotification:fetchcompletionhandler:);
  uikit/uiapplicationdelegate/applicationwillterminate(_:);
  uikit/uiapplication/launchoptionskey/bluetoothcentrals
- usernotifications/pushing-background-updates-to-your-app;
  usernotifications/generating-a-remote-notification;
  usernotifications/sending-notification-requests-to-apns;
  usernotifications/handling-notifications-and-notification-related-actions;
  usernotifications/viewing-the-status-of-push-notifications-using-metrics-and-apns
- bundleresources/information-property-list/nslocalnetworkusagedescription; .../nsbonjourservices;
  .../uibackgroundmodes; .../nsbluetoothalwaysusagedescription;
  bundleresources/entitlements/com.apple.developer.networking.multicast
- network/nwlistener; network/nwbrowser; network/nwparameters/includepeertopeer;
  multipeerconnectivity; multipeerconnectivity/mcnearbyserviceadvertiser
- corebluetooth; corebluetooth/cbcentralmanager; corebluetooth/cbperipheralmanager;
  corebluetooth/cbcentralmanager/scanforperipherals(withservices:options:);
  corebluetooth/cbcentralmanager/connect(_:options:);
  corebluetooth/cbperipheralmanager/startadvertising(_:);
  corebluetooth/cbcentralmanagerscanoptionallowduplicateskey;
  corebluetooth/cbcentralmanageroptionrestoreidentifierkey;
  corebluetooth/cbperipheralmanageroptionrestoreidentifierkey;
  corebluetooth/cbcentralmanagerdelegate/centralmanager(_:willrestorestate:);
  corebluetooth/cbperipheralmanagerdelegate/peripheralmanager(_:willrestorestate:)
- xcode/configuring-background-execution-modes; foundation/processinfo/islowpowermodeenabled;
  foundation/urlsessionconfiguration/sessionsendslaunchevents; swiftui/scene/backgroundtask(_:action:)

Technotes [technote]:

- technotes/tn3179-understanding-local-network-privacy
- technotes/tn3151-choosing-the-right-networking-api
- technotes/tn3111-ios-wifi-api-overview

Archive [archive]:

- https://developer.apple.com/library/archive/documentation/NetworkingInternetWeb/Conceptual/CoreBluetooth_concepts/CoreBluetoothBackgroundProcessingForIOSApps/PerformingTasksWhileYourAppIsInTheBackground.html
- https://developer.apple.com/library/archive/technotes/tn2277/_index.html
- https://developer.apple.com/library/archive/qa/qa1962/_index.html

WWDC transcripts [wwdc]:

- https://developer.apple.com/videos/play/wwdc2019/707/ (Advances in App Background Execution)
- https://developer.apple.com/videos/play/wwdc2020/10110/ (Support local network privacy in your app)

Apple Support [support]:

- https://support.apple.com/en-us/101604

## Pages that could not be read

- https://developer.apple.com/videos/play/wwdc2020/10063/ (Background execution demystified):
  redirected to the WWDC20 index; no transcript. This is the likely home of a force-quit statement
  for Background App Refresh.
- https://developer.apple.com/videos/play/wwdc2017/712/ and .../wwdc2013/703/ (Core Bluetooth
  sessions): no transcript text on the page.
- https://developer.apple.com/library/archive/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/BackgroundExecution/BackgroundExecution.html
  (App Programming Guide for iOS, Background Execution): now redirects to the UIKit documentation
  landing page.
- https://developer.apple.com/forums/thread/685525 (iOS Background Execution Limits) and two other
  developer forum threads: blocked by a browser verification page and an HTTP 429.
- https://developer.apple.com/documentation/backgroundtasks/using-background-tasks-to-update-your-app:
  404 at that path; the page was read at its uikit path instead.

## Not found in the pages read, collected

- Whether a scheduled BGAppRefreshTask or BGProcessingTask runs after the user force-quits the app.
- A numeric frequency for Background App Refresh launches.
- A fixed duration for a BGProcessingTask beyond "minutes".
- A flat rule that BGProcessingTask runs only while charging.
- A number of seconds for the extra time `beginBackgroundTask` grants.
- A current-documentation sentence that Bonjour browsing or advertising by an already-permitted app
  continues or stops in the background (outside Multipeer Connectivity, Q34).
- A current (non-archive) page repeating the Bluetooth state restoration force-quit row.
- What a non-iOS scanner can see of a backgrounded iPhone's Bluetooth advertisement.
- Bluetooth throughput or per-message size limits.
