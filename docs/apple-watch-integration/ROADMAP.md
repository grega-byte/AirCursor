# Roadmap

**Status:** Proposed sequence. Items are not started or complete merely because they are documented here.

## Phase 1 — Repository and platform discovery

- Keep this architecture inventory aligned with the actual fork checkout.
- Confirm target/signing options for a watchOS companion and any iOS relay while preserving the existing SwiftPM/macOS workflow.
- Verify platform API availability and permission requirements.
- Test WatchConnectivity reachability and direct BLE role candidates on physical Apple Watch, paired iPhone, and Mac hardware.
- Measure latency, background behaviour, disconnect detection, battery impact, and recovery.

**Exit condition:** A reviewed architecture decision records a viable live channel, supported OS/device matrix, and known constraints. If none meets safety requirements, stop or revise product scope.

## Phase 2 — Protocol and safety design

- Define a locked-by-default state machine and explicit activation lifecycle.
- Define command allowlist, expiry/freshness, duplicate rejection, reconnect generation, and no-queue semantics.
- Design idempotent release and abnormal-failure recovery; validate the feasibility of safe drag behaviour.
- Define testable state-controller boundaries and privacy/data handling.

**Exit condition:** Threat/failure review and deterministic tests cover lifecycle and stale-command cases before event synthesis is connected.

## Phase 3 — Interaction and interface design

- Validate available Watch gestures and input conventions on supported hardware.
- Design the simple Watch home screen and separate gesture configuration screen.
- Design distinct Mac indicators for Watch lock/connection and AirPods tracking.
- Create original editable interaction, transport, and safety diagrams using the visual brief.

**Exit condition:** Concepts use only verified gestures and clearly communicate lock, connection, and recovery states.

## Phase 4 — Isolated prototype

- Build a separately reviewable transport prototype with no mouse events.
- Build/test a Mac-side command gate and state controller with fake transport.
- Test loss, delays, duplicates, malformed messages, app suspension, and reactivation.

**Exit condition:** Protocol and recovery behaviour meet safety criteria under injected faults and physical link tests.

## Phase 5 — Controlled AirCursor integration

- Add an explicit action pathway without coupling Watch activation to AirPods tracking.
- Reuse the established event synthesis boundary only after safety review.
- Preserve settings compatibility and optional hover-click behaviour.
- Add regression tests and device-based end-to-end checks.

**Exit condition:** Existing functionality remains intact and all requirement acceptance criteria pass.

## Phase 6 — Documentation and contribution review

- Document setup, supported devices/OS, permissions, limitations, and recovery steps.
- Review the contribution requirements and project rulebook.
- Prepare any proposed contribution for maintainer review; do not imply upstream acceptance.

**Exit condition:** A reproducible, tested proposal is ready for human review.

## Dependencies and decision gates

Transport selection blocks protocol commitments. Physical hardware and OS-version coverage block any claim of background reliability. A proven release strategy blocks drag support. Target/signing decisions block companion-app planning. These gates should be recorded as project decisions before implementation expands.