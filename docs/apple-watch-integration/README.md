# AirCursor — Apple Watch Integration

**Status: Proposed; documentation and feasibility phase.** No Apple Watch integration is implemented in this checkout.

This folder records the product requirements, verified repository context, design direction, safety constraints, feasibility questions, and a staged roadmap for a possible Apple Watch companion to AirCursor. AirPods head tracking remains the independent pointer-positioning input; Watch controls are intended for deliberate mouse actions.

## Documents

- [Product requirements](PRODUCT_REQUIREMENTS.md) — proposed user needs and acceptance criteria.
- [Technical architecture](TECHNICAL_ARCHITECTURE.md) — current code seams and candidate integration boundaries.
- [Design brief](DESIGN_BRIEF.md) — visual and interface direction.
- [Safety model](SAFETY_MODEL.md) — required locked, active, disconnect, and release behaviours.
- [Feasibility report](FEASIBILITY_REPORT.md) — researched platform constraints and unresolved tests.
- [Roadmap](ROADMAP.md) — discovery through validation, without implying implementation.

## Source material

- [Original proposal copy](PROPOSAL_SOURCE.txt) is included for traceability. The supplied original remains outside this repository.
- [Poster reference](images/poster-reference.png) is a supplied visual reference. It is not a screenshot of a working product or an approved architecture diagram.

## Verified project status

The reviewed checkout uses Swift 6.0 tooling with Swift language mode 5, Swift Package Manager, a macOS 15 minimum, a SwiftUI menu-bar app target, an `AirCursorCore` target, and XCTest targets. `Package.swift` currently defines no iOS or watchOS target. No WatchConnectivity session, Watch command channel, Watch activation state, or Watch UI was found in the reviewed source. See [Technical architecture](TECHNICAL_ARCHITECTURE.md) for the file-level review.

Run the existing project checks on a supported Mac with Xcode 16 or later using `swift test` or `make test`. This documentation phase does not add a target or change those build instructions.

## Decision status

Communication topology, supported Watch gestures, background behaviour, command freshness, and emergency release across process failure remain unresolved. Do not treat any candidate in these documents as an approved architecture until it has passed API review and physical-device testing. No application functionality has been implemented by this documentation set.