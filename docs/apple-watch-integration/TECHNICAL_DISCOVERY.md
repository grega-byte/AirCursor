# Technical Discovery: Apple Watch Integration

**Status:** Research and protocol proposal, 2 December 2026. No architecture has been proven on hardware. This document supplements the existing project documents and does not describe implemented functionality.

## 1. Executive summary

Two routes are worth investigating:

1. **Direct BLE:** a watchOS app acts as a BLE central and the macOS AirCursor app exposes a peripheral service. This avoids an iPhone relay and WatchConnectivity durable queues. It is only a candidate: watchOS cannot advertise as a peripheral, background scanning is tightly limited, and the complete Watch-central/Mac-peripheral lifecycle has not been tested.
2. **iPhone relay:** a watchOS app uses WatchConnectivity to reach its paired iOS app; that app forwards short-lived commands to a Mac channel such as an authenticated local-network connection. This follows Apple's documented Watch/iPhone relationship, but adds an iOS target, a second link, more failure states, local-network privacy requirements if that channel is chosen, and a conflict with AirCursor's current no-additional-network-traffic rule.

Neither path can currently be called reliable enough for mouse control. Apple's API references do not specify an end-to-end latency or disconnect-detection bound for either complete route. A physical Watch, paired iPhone, and Mac are required to measure it.

**Recommendation:** begin with a throwaway, no-mouse-event spike of direct BLE in the Watch foreground, with the Mac as peripheral. It is the smallest path and avoids queued WatchConnectivity action transfers and an extra relay. Stop if the Watch cannot sustain a responsive foreground connection, detect loss quickly, or fit the intended interaction. Keep the relay as a fallback only after explicitly reviewing its permissions and network/privacy contract. Do not select either route for production until the physical test gates in section 6 pass.

A separate critical gate is mouse-button recovery: Apple documents posting and observing Quartz events, but the reviewed public API documentation does not promise that macOS synthesizes a matching mouse-up when the posting process terminates. Do not claim automatic or crash-safe release. Test this on a dedicated Mac before supporting a held drag.

Labels below: **Verified platform behaviour** means linked Apple documentation; **Repository observation** means checked in this fork; **Proposal** means engineering design, not existing functionality; **Unverified** means a hardware test or platform guarantee is missing.

## 2. Communication architecture comparison

### Route A — Direct Apple Watch to Mac over BLE

**Candidate topology:** Watch app uses Core Bluetooth as a central and the macOS AirCursor app exposes a peripheral service. Apple documents Mac BLE peripheral capability in its Core Bluetooth overview. Apple also explicitly says watchOS does not support advertising services through `CBPeripheralManager`, so the Watch must not be designed as the peripheral/advertiser. Whether this precise Watch-central/Mac-peripheral arrangement can provide the required persistent, low-latency interaction is unverified. [Core Bluetooth overview](https://developer.apple.com/library/archive/documentation/NetworkingInternetWeb/Conceptual/CoreBluetooth_concepts/AboutCoreBluetooth/Introduction.html), [CBPeripheralManager](https://developer.apple.com/documentation/corebluetooth/cbperipheralmanager)

| Area | Finding |
|---|---|
| Targets/technology | A watchOS app target using CoreBluetooth; a macOS app-side CoreBluetooth peripheral service. No iPhone app is intrinsically required by this topology. The repository currently has only a macOS SwiftPM app/core/test target set; there is no watchOS target or Xcode project. Target/signing integration is unresolved. |
| Pairing/discovery | CoreBluetooth central/peripheral discovery and GATT connection are proposed. Do not assume AirPods' existing IOBluetooth pairing establishes trust with this service. Device-selection, bonding, app-level identity, and authorization must be designed and tested. Exact OS pairing prompts are unverified. |
| Foreground/background | **Verified:** watchOS 9 and later support some background BLE scanning/alerts, but Apple documents a shared limit of five background-scan or timely-alert opportunities per rolling 24 hours; the budget refreshes on app launch. This is not continuous background scanning. Foreground-only control is the conservative prototype assumption. [watchOS background tasks](https://developer.apple.com/documentation/watchkit/using-background-tasks) |
| Reachability/disconnect | CoreBluetooth reports manager/peripheral state and connection events; exact time from radio loss to an AirCursor lock is unspecified for this use. The Mac must use its own lease/timeout and never equate a remembered connection with an active session. Measure timeouts. |
| Latency | No end-to-end Watch-to-Mac mouse-command latency guarantee was found in the cited docs. BLE connection interval, OS scheduling, app lifecycle, and event dispatch affect measurements. No latency claim is made. |
| Queueing | CoreBluetooth GATT is not the WatchConnectivity `transferUserInfo` durable queue. App buffers, retries, or a reconnecting stream could still replay data. Have no durable action queue, drop pending writes on disconnect, and establish a new session generation after reconnect. |
| Privacy/permissions | Existing macOS `Info.plist` has `NSBluetoothAlwaysUsageDescription`, currently worded for finding/connecting AirPods. If Mac uses CoreBluetooth for Watch commands, the purpose string must also describe that use. Watch-side Bluetooth authorization and signing/capability details must be confirmed. Limit Bluetooth data to needed commands/status. [Protected resources](https://developer.apple.com/documentation/bundleresources/protected-resources) |
| Hardware/OS | A compatible Apple Watch with the chosen watchOS/CoreBluetooth APIs and a BLE-capable Mac are required. Exact minimum Watch model/watchOS for foreground control remains unset. If relying on watchOS 9 background scanning, its budget cannot support an assumption of continuous scanning. Repository Mac minimum is macOS 15. |

**Limit:** Mac peripheral capability and watchOS BLE background APIs do not prove this exact device pair runs continuously or meets the control and failure-detection needs. GATT roles, connection stability, permissions, and timing require physical testing.

### Route B — Watch to iPhone via WatchConnectivity, then iPhone to Mac

**Candidate topology:** watchOS app ↔ paired iOS companion app via `WCSession`; iOS app ↔ AirCursor over a second channel. WatchConnectivity is documented for watchOS and its paired iOS app, not as Watch-to-macOS communication. [WatchConnectivity overview](https://developer.apple.com/documentation/watchconnectivity)

| Area | Finding |
|---|---|
| Targets/technology | watchOS app, iOS companion app, existing macOS app. Use `WCSession` between Watch/iPhone. Separately select a Mac channel, such as Network framework with an authenticated local-network connection and optional Bonjour discovery, or BLE. This adds at least two targets. Apple's sample requires target bundle IDs, companion identifiers, and signing/provisioning for iOS and Watch. [Apple transfer sample](https://developer.apple.com/documentation/watchconnectivity/transferring-data-with-watch-connectivity) |
| Pairing/discovery | `WCSession` communicates with the paired and active Watch/iPhone counterpart; activate sessions and check pairing, app installation, activation, and reachability before interactive messaging. The iPhone must be paired with the Watch and have the companion app installed. The iPhone-to-Mac link needs its own trusted discovery procedure; Watch pairing does not authenticate that Mac connection. |
| Foreground/background | `sendMessage` is for interactive messaging to a reachable counterpart. Apple defines Watch reachability in terms of an in-range paired Watch and the Watch app running in foreground or qualifying high-priority background execution; the iOS side may be woken for a Watch-originated live message. This does not promise a permanent realtime session in arbitrary background states. Background tasks are bounded/system-scheduled. [WCSession.isReachable](https://developer.apple.com/documentation/watchconnectivity/wcsession/isreachable), [Watch background tasks](https://developer.apple.com/documentation/watchkit/using-background-tasks) |
| Reachability/disconnect | WatchConnectivity exposes `isReachable` and activation/deactivation state, but only for the Watch/iPhone hop. Relay separately monitors its Mac channel. Mac's authoritative lock must follow its own lost-heartbeat/transport state; there is no single end-to-end reachability flag. |
| Latency | `sendMessage` is asynchronous, as-soon-as-possible, and requires reachability; Apple publishes no deterministic latency bound. The relay adds a second scheduling/transport hop. Measure round-trip acknowledgement and command latency across the full path. [sendMessage](https://developer.apple.com/documentation/watchconnectivity/wcsession/sendmessage%28_%3Areplyhandler%3Aerrorhandler%3A%29) |
| Queueing | **Critical:** `transferUserInfo` is explicitly queued and delivered in order, even while apps are suspended; background messages may queue too. Never use durable/background transfers for mouse actions, activation grants, or deactivation. Use live `sendMessage` with reply while reachable, do not retry an action after error/reconnect. The iPhone-Mac channel must likewise be volatile and non-retrying across a session boundary. [transferUserInfo](https://developer.apple.com/documentation/watchconnectivity/wcsession/transferuserinfo%28_%3A%29), [WCSession transfer modes](https://developer.apple.com/documentation/watchconnectivity/wcsession) |
| Privacy/permissions | Both companion targets require provisioning. If the Mac link uses local IP networking, local-network privacy applies on macOS 15 and iOS 14+: explain use, obtain the OS grant, include `NSLocalNetworkUsageDescription`, and declare Bonjour service types if used. This is a new permission prompt/network behaviour and conflicts with `CLAUDE.md`'s current no-network-except-updater rule. A BLE second hop instead brings Bluetooth permission/lifecycle issues. No cloud relay is proposed. [Local Network privacy](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy), [NSLocalNetworkUsageDescription](https://developer.apple.com/documentation/BundleResources/Information-Property-List/NSLocalNetworkUsageDescription) |
| Hardware/OS | Requires compatible Apple Watch, paired iPhone with companion installed, and Mac running AirCursor. API availability depends on each target's deployment minimum; repository currently declares only macOS 15. Exact iOS/watchOS minimums, models, and signing/distribution requirements remain undecided. |

### Communication comparison conclusion

- **Direct BLE** has fewer links and avoids WatchConnectivity durable queues, but watchOS background constraints and this exact central/peripheral session remain unproven.
- **iPhone relay** follows the documented Watch/iPhone model but adds latency, targets, failure/trust boundaries, and likely a local-network permission plus privacy-contract review.
- Neither route has an API-guaranteed end-to-end latency or disconnect bound. Any values below are hypotheses to test, not Apple guarantees.
## 3. macOS mouse event and crash recovery findings

### Verified repository behaviour

- `Sources/AirCursor/Services/EventSynthesizer.swift` creates mouse events and posts them with `CGEvent.post(tap:)`. Its event source uses `.hidSystemState`.
- `leftDown(at:)` posts `.leftMouseDown` and sets an in-memory `isLeftButtonDown` flag. `leftUp(at:)` posts `.leftMouseUp` and clears that flag. The flag disappears with the process. It is only local bookkeeping: optional CGEvent construction can fail, and `post(tap:)` has no success result, so the Boolean does not confirm that macOS received or released the button.
- `Sources/AirCursor/AppController.swift` owns shared `isDragging` state. `.toggleDrag` flips between begin and end. Normal app shutdown, head-tracking pause, headphone motion disconnect, and system sleep call the current release helper. These are current AirCursor lifecycle paths, not Watch-specific recovery.
- `AppController.perform(_:at:)` is private. Both AirPods-originated actions and future Watch actions need a controlled shared action/drag boundary; a Watch transport callback must not post CGEvents directly.
- `Resources/Info.plist` has a Bluetooth purpose string for AirPods; no local-network purpose string or Watch/iOS target is present.

### What Apple documentation establishes

Apple documents that `CGEventPost` places the supplied Quartz event into the event stream. Apple documents `CGEventSource.buttonState` as a query for the current button state of a Quartz event source. Neither API reference located in this review specifies what macOS does to an already-posted mouse-down if the posting process terminates, nor promises an automatic mouse-up on process exit. A state query is not itself a release operation and does not establish which app/input path owns a down state. [CGEventPost](https://developer.apple.com/documentation/coregraphics/cgevent/post%28tap%3A%29), [buttonState](https://developer.apple.com/documentation/coregraphics/cgeventsource/buttonstate%28_%3Abutton%3A%29)

**Conclusion:** Automatic release after AirCursor crash is **unknown**, not established as yes or no by the reviewed public documentation. No crash-safe claim is justified without a controlled physical Mac test.

### Watchdog/helper assessment

- An in-process timeout can release after link loss only while the Mac process is still scheduled and capable of posting an event. It cannot run after that process crashes or is force-terminated.
- An external process could monitor a heartbeat and attempt to post mouse-up, but must survive independently, obtain its own required event-posting permission, know AirCursor (rather than a physical mouse or another input path) owns the held button, and recover through sleep, logout, crash, or helper failure. `buttonState` does not provide ownership attribution. This might mitigate some cases; it cannot be called reliable or guaranteed from the reviewed docs.
- A helper/login item expands architecture and conflicts with `CLAUDE.md`'s minimal-permission/no-privileged-helper constraints and statement about processes AirCursor launches. Do not add one without a separate product/maintainer decision. A helper can be investigated, not assumed as the solution.

### Explicit begin/end versus toggle

**Proposal:** Replace Watch-facing blind toggle semantics with idempotent `beginDrag(owner, dragID)` and `endDrag(owner, dragID)`. Duplicate `begin` must not release; duplicate `end` must be harmless; stale owner/session IDs must be rejected. This is safer than toggling because a repeated/retried command cannot invert the state. It does not solve a lost `end` or process crash; disconnect/lease release and crash recovery are separate problems.

### AirPods and Watch action arbitration

Use one Mac-side serial arbiter for synthetic mouse actions and held-button state, likely coordinated through current `@MainActor` `AppController`. Keep Watch activation separate from `trackingEnabled`, gesture detection, and the dwell setting. Assign an owner to a held drag. Define and test what happens if AirPods mapping toggles drag, pauses head tracking, or clicks during a Watch-owned drag. Recommended safe rule: a second input cannot silently take ownership; a conflicting action either rejects with feedback or first performs explicit release under a documented policy. AirPods pointer movement can continue while Watch owns a drag, but its action triggers must not accidentally toggle/release that drag.

## 4. Activation and command protocol proposal

This protocol is transport-independent. It is a proposal for a deterministic Mac-authoritative gate, not implemented code or a claim that the chosen transports meet its timing.

### State ownership and transitions

- **Mac is authoritative.** On process launch, transport loss, app/Watch/iPhone session change, protocol error, sleep/wake, or lease expiry: set Watch input to `LOCKED`, discard buffers, invalidate the old generation, and release a tracked Watch-owned drag if the Mac process is alive.
- **Watch UI is locally safe.** On Deactivate tap, immediately stop generating/sending action commands locally and show `Locking…`; do not display confirmed `Locked` until Mac acknowledges. If acknowledgement cannot arrive, show `Connection lost / state unknown` and treat Watch as locally locked.
- **AirPods and dwell remain separate.** Watch lock does not turn off `trackingEnabled`, alter AirPods mappings, or silently change `DwellSettings.enabled`. Existing hover-click remains independently configurable; its current default is enabled, so it may still produce an AirPods/dwell click while Watch controls are locked. The label must say “Watch controls locked,” not imply all AirCursor input is disabled.

### Handshake and messages

1. **HELLO / HELLO_ACK:** establish protocol version, transport identity, and fresh connection. Mac creates a random `connectionGeneration` and one-time challenge. No old command or active state is restored. A relay binds both hops to this fresh session and never persists/queues commands.
2. **ACTIVATE_REQUEST:** send only after explicit user action, with current generation/challenge and request ID. Mac validates live connection, protocol version, and locked state. It grants a short activation lease and returns **ACTIVATED_ACK** with generation, activation ID, starting sequence, lease policy, and supported command set. Watch shows Active only after this acknowledgement. A lost ack leaves Watch unknown/locked and sends no actions; the unrenewed Mac lease expires.
3. **HEARTBEAT:** while Watch input is actively usable, Watch sends an ephemeral heartbeat. Mac renews the lease only for the current generation. Timeout locks input and releases tracked drag. Do not assume background/suspended execution can sustain heartbeats; loss of runtime expires activation.
4. **ACTION:** include protocol version, generation, activation ID, strictly increasing sequence, command ID, finite-allowlist action, and drag ID/owner for begin/end. Mac validates the full message and current lease immediately before event dispatch. No command is persisted or retried after error. Sequence gaps, repeats, invalid action, expired generation, or unexpected state reject; fail closed and re-handshake on desynchronization.
5. **DEACTIVATE_REQUEST:** Watch locally stops actions synchronously, then sends a high-priority revocation on the same ordered live channel. Mac serially closes the authorization gate first, invalidates the activation ID/generation, drops buffered commands, releases tracked Watch drag, and returns **LOCKED_ACK**. Old-activation messages are rejected even if they arrive after this point.
6. **Reconnect:** any lost channel, reactivation, app restart, or relay replacement creates a new generation and starts locked. Never replay, retry, or import old action messages. `transferUserInfo`, file transfers, and background/application-context state are not action transports.

### Race and freshness semantics

A distributed deactivation cannot make the Mac know about a Watch tap before its revocation packet arrives. The Watch can stop local command production immediately; the Mac can stop accepting commands immediately after processing revocation. A command already authorized/dispatched before that processing cannot be undone. Therefore “immediate” means **synchronous at each endpoint**, with a measured upper bound for remote revocation, not zero network time.

Use per-generation sequences to reject duplicates/reordering and generation IDs to reject prior-session traffic. Do not compare raw Watch and Mac wall clocks. For a strict age check, estimate offset and uncertainty in a handshake using monotonic clocks, or use an equivalent Mac-issued freshness mechanism. Reject commands if the age bound cannot be established or uncertainty exceeds tolerance. The exact method needs a protocol prototype: generation and sequence alone do not reject a delayed, previously unseen command from the current generation.

No network protocol can revoke an already-posted click or undo a command accepted before the revocation barrier. The safety guarantee applies to commands not yet accepted by the Mac; the UI and specification must be honest about that boundary.

### Provisional measurable criteria

The numeric values below are **initial test targets only**, not sourced platform guarantees or accepted product thresholds.

| Criterion | Initial target for prototype | Evidence required |
|---|---:|---|
| Cold launch/reconnect | 100% locked before any action acceptance | State tests plus repeated hardware reconnects |
| Watch local deactivation | Stop producing actions in the same UI event turn | Watch-side instrumentation |
| Mac deactivation acknowledgement | p95 ≤ 500 ms while both links are reachable; report p99/max | At least 500 foreground cycles per route; instrument end-to-end timestamps |
| Lost-link auto-lock | ≤ 1.0 s after last valid heartbeat (start with 250 ms heartbeat / 1.0 s lease) | Abrupt radio-loss and app-suspension tests; battery/reliability data needed |
| Command age | Start with max estimated age 250 ms; reject if clock-offset uncertainty exceeds 50 ms | Calibrated monotonic-clock exchange and injected-delay tests; adjust or remove only with documented safe alternative |
| Duplicate/stale/reordered rejection | 100% rejection for old generation, duplicate/old sequence, expired lease, and buffered post-reconnect command | Deterministic protocol/fault-injection tests |
| Held drag on ordinary link loss | Release attempt and locked state within 1.0 s | Physical Watch disconnect during drag; observe event stream and target app |
| Crash while held | No guaranteed threshold yet | Dedicated Mac crash/force-terminate test; unresolved until an actual recovery guarantee is demonstrated |
## 5. Risk register

| Risk | Severity | Evidence/status | Mitigation or decision gate |
|---|---|---|---|
| No verified foreground/reconnect timing for Watch-central to Mac-peripheral BLE | High | Candidate roles are documented; this exact route is untested | No-event hardware spike; measure connect, loss, reactivation, sustained latency |
| watchOS background BLE scan budget is too limited for continuous discovery | High | Apple documents five background-scan/timely-alert opportunities per rolling 24 hours | Require foreground-connected control for first spike or reject BLE if background control is required |
| WatchConnectivity relay adds a second transport/background dependency | High | Official API is Watch↔iPhone; Mac channel is separate | Prototype only if direct BLE fails; no actions on durable queues; instrument each hop |
| Local-network relay conflicts with AirCursor's no-new-network contract and adds prompts | High | `CLAUDE.md` forbids network requests beyond updater; local-network privacy applies on macOS 15/iOS 14+ | Require explicit maintainer/product-contract decision before selecting local network |
| CGEvent mouse-down may remain held after process termination | Critical | Reviewed public docs do not state automatic release; no physical test | Crash test; do not support long-held drag until safe behaviour is demonstrated |
| Separate watchdog can release the wrong button state or fail itself | High | `buttonState` has no documented per-feature ownership; helper expands contract | Prefer no helper; any helper needs independent permission/security/lifecycle design and owner approval |
| Deactivation races an already in-flight action | Critical | Inherent asynchronous transport property | Local stop + Mac revocation barrier + short lease; document unavoidable in-flight boundary and measure |
| AirPods actions and Watch drag share current global state | High | `toggleDrag` and `releaseButtons` are centralized/global | One arbiter, explicit begin/end, owner-aware release policy |
| Stale unseen command within a live generation | High | Sequence rejects replay but alone cannot detect age | Bounded timestamp/uncertainty or Mac-issued freshness mechanism; fail closed if uncertain |
| Watch UI says Active when Mac did not grant/lost activation | High | Two-hop state can lag | Show Active only after Mac ack; otherwise Requesting/Unknown/Locked |
| Current Bluetooth purpose text describes AirPods, not Watch commands | Medium | Verified `Resources/Info.plist` string | If BLE selected, revise purpose text in a later reviewed change |
| Gesture APIs differ by model and app lifecycle | High | Not covered by communication docs; no device testing | Treat gestures as separate discovery; prototype supported APIs on target Watch models |

## 6. Physical device test plan

### Required equipment and setup

- Mac on macOS 15+ with a test build and dedicated test user/session.
- Paired iPhone and one or more Apple Watch models representing the intended support range.
- Record exact hardware, OS/build numbers, power state, Wi-Fi/Bluetooth routing, accessibility grants, and app lifecycle for each run.
- Use a harmless test window that logs synthetic event types/timestamps. Do not test held-button failures over unsaved work or destructive UI.
- Keep a real mouse/trackpad available for recovery. Use an event observer and `CGEventSource.buttonState` as measurements, not proof that AirCursor owns a down state.

### Communication experiments

1. **Direct BLE foreground:** scan/connect/discover GATT, send request/ack messages, measure round-trip and one-way estimates, then maintain session while Watch view is active. Repeat with Bluetooth toggle, distance/radio loss, Mac sleep/wake, Watch wrist-down, app background, Watch/iPhone switch, and Mac app termination/relaunch.
2. **Direct BLE background:** test only documented watchOS tasks/connection notifications. Record scan budget and behaviour after it is exhausted; do not assume periodic scanning continues.
3. **WatchConnectivity relay:** test live `sendMessage` reachable/unreachable, Watch foreground/background, iPhone locked/unlocked/app suspended, Watch switching, Bluetooth vs Wi-Fi route, and iPhone out of range. Test the iPhone-Mac channel under Mac sleep, LAN change, denied local-network permission, and iOS backgrounding.
4. **Queue/replay:** in a harmless harness, deliberately send background/queued transfer types and confirm receiver rejects anything outside the live generation. Disconnect between hops, reconnect, and confirm no action is replayed.
5. **Measurement:** collect p50, p95, p99, max latency, disconnect-to-lock delay, false disconnects, reconnect duration, and approximate battery use over multi-hour active sessions. API docs provide no suitable end-to-end bound.

### Mouse recovery and concurrency experiments

1. Post one left-down to the harmless test surface, then terminate the event-posting process normally, force-quit it, and induce a crash while down. Observe whether a left-up appears and whether `buttonState` reports down afterward. Repeat on each supported macOS version. Do not infer universal behaviour from one machine/build.
2. If exploring a helper, test helper termination, lost permission, login/logout, sleep/wake, duplicate release, and concurrent physical mouse use. This is not approval to add a helper.
3. Test explicit begin, duplicate begin, end, duplicate end, owner mismatch, lost end, disconnect during hold, timeout during hold, and app shutdown during hold.
4. With Watch drag active, send AirPods pointer movement, AirPods click/drag mapping, hover-click, and tracking pause. Verify ownership/interrupt policy and confirm Watch lock never changes AirPods/dwell configuration.
5. Test deactivation with an action queued at each point before, during, and after the Mac revocation barrier. Verify only actions dispatched before the barrier can occur and quantify the race window.

## 7. Recommended architecture, with rationale

**Recommended next experiment, not final production selection:** direct BLE with Watch as foreground central and Mac as peripheral, sending only small ephemeral commands to a Mac receiver. This minimizes target count, removes the iPhone hop, avoids durable WatchConnectivity transfer semantics, and is the candidate most compatible with the current Bluetooth-only communication shape. The existing macOS app has a Bluetooth purpose string and central action coordinator, but both need careful extension; the existing string names AirPods and needs accurate Watch wording if this path is selected.

Keep the Mac-side design transport-neutral: a single `WatchInputController`/arbiter owns locked/active state, epoch, freshness checks, lease, and drag owner; it serializes validated commands into a narrow AppController action entry point; EventSynthesizer remains the low-level event poster. Transport callbacks never post events. Watch activation does not change AirPods tracking or the current hover-click setting.

This recommendation is conditional. If foreground BLE fails, or the product requires active controls while the Watch app is suspended, stop and compare a paired iPhone relay. For a relay, require live WatchConnectivity messages plus an authenticated, volatile iPhone-Mac channel, explicit local-network/Bluetooth permissions, no durable action retry, and approval of the repository's privacy/network contract. Do not use `transferUserInfo` for commands. If no route meets lifecycle/latency constraints, revise product scope rather than weaken locking or replay requirements.

Before enabling mouse events, prototype/test the protocol arbiter independently, then prove button-release behaviour during link loss and process termination. No reliable crash recovery strategy is currently established.

## 8. Outstanding decisions

1. Must controls work only while the Watch app is foreground, or remain active after wrist-down/background/suspension?
2. Is an iPhone companion acceptable, including its extra target, provisioning, second channel, and local-network/Bluetooth permissions?
3. Does `CLAUDE.md`'s no-additional-network rule permit any iPhone-Mac relay? Who can approve changing that contract?
4. Which Watch models and watchOS/iOS versions are in scope? What minimum Mac hardware and macOS version are supported?
5. Can CoreBluetooth reliably implement Watch-central/Mac-peripheral connection and prompt disconnect handling on the target matrix?
6. What is the explicit deactivation guarantee: local Watch lock immediately, Mac lock on message receipt, and what maximum remote lock time is acceptable?
7. Can command age be bounded across device clocks, or should the protocol rely on a very short Mac-issued lease plus live, ordered, non-retried messages?
8. What user-visible recovery is acceptable if macOS does not release a posted button after a hard crash? Is drag omitted, redesigned, or is an external helper acceptable despite the existing product contract?
9. How should AirPods actions and hover-click behave during a Watch-owned drag? Which source may terminate/release it?
10. Which Watch interactions are intended: on-screen taps, supported primary actions such as Double Tap, or custom motion-sensor gestures? What evidence/device matrix qualifies a mapping as configurable?
11. What latency, disconnect, battery, and false-lock thresholds pass acceptance? Section 4's sample values are provisional until measured and approved.
12. What app-target/signing/distribution structure should the fork use while keeping the SwiftPM macOS workflow and maintainer contribution rules intact?