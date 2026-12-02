# Feasibility Report

**Status:** Initial research, 2 December 2026. No architecture decision or physical-device validation has been completed.

## Repository fit

The existing app is a macOS 15 SwiftUI menu-bar application packaged by Swift Package Manager. `Package.swift` contains only the macOS app, core, and test targets; no iOS or watchOS target exists. The app already centralizes pointer actions in `AppController` and posts mouse/scroll events through `EventSynthesizer`. This offers a potential Mac-side integration seam, but the action entry point is private and the current action map only models AirPods triggers. A Watch companion will require project/target and signing decisions outside the current package shape. That is a material architecture question, not an implemented capability.

## Communication findings

### Watch to iPhone

Apple describes WatchConnectivity as communication between paired watchOS and iOS companion apps. Live messaging requires an activated session and reachable counterpart. Other transfers can occur opportunistically while apps are inactive; `transferUserInfo` is explicitly queued and delivered in order. This means WatchConnectivity can support a companion relay concept, but it does not provide direct Watch-to-macOS communication. Realtime mouse actions must not be sent through a delivery mode that queues them for later execution.

**Open:** Can the desired controls keep the counterpart reachable during realistic use, with tolerable latency and battery cost? How are iPhone absence, unlock state, app switching, multiple Watches, and session activation surfaced?

### Watch to macOS

No direct WatchConnectivity path to the Mac is documented by the reviewed API. Direct Core Bluetooth is a research candidate only. Apple documents that watchOS cannot advertise services using `CBPeripheralManager`; watchOS background scanning has platform-specific support, but this does not establish a robust, always-responsive direct Watch-to-Mac command channel. A Watch-central/Mac-peripheral prototype and lifecycle tests are needed before deciding.

**Open:** Can a watchOS app scan/connect in the required interaction lifecycle, can a macOS app expose a suitable peripheral service, and can link loss be detected quickly enough for safe input? Does either approach require entitlements, permission prompts, or OS versions that conflict with the product contract?

### iPhone relay to Mac

An iPhone companion could receive WatchConnectivity messages and relay them over a separately engineered link to the Mac. Local networking and BLE are possible areas to investigate, not conclusions. This adds a second transport, device discovery/trust, privacy prompts, background limits, latency, and another failure boundary.

**Open:** Which relay mechanism is permitted and reliable when the iOS app is backgrounded or suspended? Can it reject/expire commands end-to-end and guarantee there is no deferred replay?

## Background and activation constraints

Apple's documentation says WatchConnectivity live messages require reachability; background transfers are not equivalent to a realtime control channel. Apple also warns that watchOS background tasks are limited and not guaranteed to run on demand. Core Bluetooth background modes are platform-specific; Apple's current background-mode reference does not list macOS for the iOS-style Bluetooth central/peripheral modes. These constraints make a continuously available relay unproven.

Need physical tests of foreground/background transitions, wrist-down behavior, screen sleep, app suspension, iPhone locked/unavailable, Wi-Fi/Bluetooth routing, and watch switching. Measure message round-trip latency, loss detection, reconnect time, and power impact over sustained sessions.

## macOS mouse event handling

Verified current behaviour: `EventSynthesizer` uses CGEvent for clicks, scroll, keys, and left-button drag, and checks Accessibility trust. `AppController` routes existing `PointerAction` values and already has a left-button release helper for several app/headphone lifecycle events. This is a feasible reuse point, not proof of safe Watch dispatch. A dedicated input gate and testable controller are needed; direct transport callbacks should not post events themselves.

A hard process crash may bypass `shutdown()` and other cleanup. There is no verified existing mechanism that guarantees release after abnormal termination. The requirement to release a held button therefore remains a blocking safety feasibility item until a supported strategy and real failure tests exist.

## Findings and recommendation

1. **Do not select a transport from documentation alone.** First compare WatchConnectivity relay and direct BLE with API prototypes.
2. **Reject queued mouse-action delivery.** Use only commands that are current and live; the receiver must discard stale generations and require reactivation after reconnect.
3. **Prototype safety independent of transport.** Create a pure state/command validator and fault-injection tests before wiring event synthesis in a later implementation phase.
4. **No physical validation yet.** The current environment did not include Apple Watch, iPhone, or Mac hardware testing; all connectivity and performance claims remain unverified here.

## References (Apple documentation)

- [Watch Connectivity overview](https://developer.apple.com/documentation/watchconnectivity) — companion iOS/watchOS communication.
- [WCSession](https://developer.apple.com/documentation/watchconnectivity/wcsession) — activation, reachability, and transfer modes.
- [WCSession.isReachable](https://developer.apple.com/documentation/watchconnectivity/wcsession/isreachable) — live-message reachability conditions.
- [Transferring data with Watch Connectivity](https://developer.apple.com/documentation/watchconnectivity/transferring-data-with-watch-connectivity) — queued user-info and message behaviour.
- [Configuring background execution modes](https://developer.apple.com/documentation/xcode/configuring-background-execution-modes) — platform-specific mode availability.
- [Core Bluetooth background tasks on watchOS](https://developer.apple.com/documentation/watchkit/using-background-tasks) — background task and Bluetooth considerations.
- [CBPeripheralManager](https://developer.apple.com/documentation/corebluetooth/cbperipheralmanager) — watchOS service-advertising limitation.