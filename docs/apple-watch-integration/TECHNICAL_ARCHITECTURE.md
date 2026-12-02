# Technical Architecture

**Status:** Repository facts below were checked against this checkout. The integration design remains a set of candidates, not an approved architecture.

## Current repository and build

At review time the checkout is `docs/apple-watch-integration` at the fork's current `main` base (reviewed commit `b1ac85182a27b1d766ac487df22a6a908a4188f7`). The package manifest declares:

- Swift Package Manager package `AirCursor`, Swift tools 6.0, Swift language mode 5, macOS 15 minimum.
- Executable app target `AirCursor`, depending on `AirCursorCore`; the app links IOBluetooth, CoreMotion, MediaPlayer, and Carbon.
- `AirCursorCore` library target and XCTest targets `AirCursorCoreTests` and `AirCursorAppTests`.
- No iOS app target, watchOS app target, WatchConnectivity code, or Watch-specific tests in the inspected manifest/source tree.

The existing workflows run `swift test` and build an arm64 app bundle on macOS 15 runners. Project contribution guidance places deterministic logic in `AirCursorCore`, integrations in `Sources/AirCursor/Services`, UI in `Sources/AirCursor/Views`, and expects tests for core logic.

## Verified current input path

- `Sources/AirCursor/Services/HeadphoneMotionService.swift` receives AirPods motion via `CMHeadphoneMotionManager` and emits attitude samples.
- `Sources/AirCursor/AppController.swift` owns motion, gesture, pointer, dwell, app-state, and action coordination. Its `perform(_:at:)` routes a `PointerAction` to existing behaviours.
- `Sources/AirCursorCore/Gestures.swift` detects nod, shake, and tilt from motion samples. These are head gestures, not Watch gestures.
- `Sources/AirCursorCore/Actions.swift` defines `Trigger`, `PointerAction`, and the existing trigger/action map. Existing triggers are AirPods stem, head gestures, and dwell.
- `Sources/AirCursor/Services/EventSynthesizer.swift` posts CG mouse, scroll, and keyboard events. It tracks a left-button-down state and has explicit left-down/left-up operations.
- `Sources/AirCursor/Views/MenuContentView.swift` implements the current SwiftUI menu-bar panel; `AirCursorApp.swift` declares the menu-bar scene and main/tour/update windows.
- `Sources/AirCursorCore/Settings.swift` persists current pointer, gesture, action-map, and dwell settings. The current dwell default is enabled; preserving user settings and current behaviour is a compatibility constraint.

The README, `CONTRIBUTING.md`, `CLAUDE.md`, package manifest, services, views, and XCTest sources were reviewed. Existing tests cover pure gesture/action/settings/pointer logic and one AppKit accessibility-probe behaviour; there are no Watch integration tests.

## Proposed boundary (not implemented)

A future design should keep transport and Watch state separate from AirPods motion:

1. A Watch UI expresses explicit activation/deactivation and a supported user gesture.
2. A transport adapter sends a small, validated command with freshness/replay protection.
3. A Mac-side Watch input controller owns a locked-by-default state, connection/activation lifecycle, command validation, and failure handling.
4. Only an authorized, current command reaches a narrow AppController action entry point.
5. Existing `EventSynthesizer` remains the current system-event mechanism, subject to API review and focused tests.
6. Existing AirPods pipeline remains independent; Watch lock must not call `setTracking(false)` or otherwise disable head pointer movement.

The existing `perform(_:at:)` is private to `AppController`; integration therefore needs a carefully scoped, testable interface rather than transport code reaching into controller internals. Exact API and target boundaries are undecided.

## Communication candidates and limits

### WatchConnectivity through iPhone

Apple documents WatchConnectivity as communication between a paired watchOS app and its iOS companion app, not as a direct Watch-to-macOS API. A relay architecture would therefore need an iPhone component and a separate, still-to-be-selected iPhone-to-Mac link. Live `sendMessage` requires the counterpart to be reachable; background transfer mechanisms are opportunistic or queued. Queued user-info transfer must not carry executable mouse actions because delayed delivery conflicts with the no-replay requirement.

### Direct Bluetooth LE

Core Bluetooth is a possible research path, but support and roles must be verified for the actual watchOS/macOS deployment. Apple documents watchOS background scanning in supported contexts, but also documents that `CBPeripheralManager` service advertising is unavailable on watchOS. A Watch-as-central/Mac-as-peripheral design is not yet validated for this product, foreground lifecycle, or failure-detection needs.

### Local network relay

A Watch-to-iPhone WatchConnectivity path followed by an iPhone-to-Mac local network channel is another candidate. It introduces pairing/discovery, local-network permission, security, latency, reachability, and background-execution questions. It is not selected.

## macOS event and permission boundary

The current app already synthesizes events with CGEvent and documents Accessibility permission for pointer control. That demonstrates an existing event path, not proof that every future Watch-originated action, lifecycle, or permission case is safe. A future adapter must marshal actions to the app's established coordination context, validate state immediately before event posting, and ensure releases are idempotent. Hard process termination is a distinct unresolved case: application cleanup callbacks cannot be assumed to run after a crash or force termination.

## Physical test needs

A simulator cannot establish radio routing, pairing, reachability transitions, background suspension, latency, Watch gesture availability, or stuck-button recovery. Those require at least one physical Apple Watch, its paired iPhone, and a Mac running the app; multiple watchOS/iOS/macOS versions and connectivity routes should be included before choosing transport.