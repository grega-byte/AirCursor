# Product Requirements

**Status:** Proposed requirements from the supplied project proposal. They describe intended behaviour, not current AirCursor features.

## Goal

Add Apple Watch as a deliberate mouse-interaction controller while retaining AirPods head tracking as an independent way to position the pointer. The feature must not disrupt existing AirCursor behaviour or change current hover-click defaults without an explicit product decision.

## User experience requirements

1. AirPods head tracking continues positioning the Mac pointer independently of Watch control activation.
2. Apple Watch can request supported deliberate mouse actions. Candidate actions in the proposal are left-click, right-click, double-click, scrolling, and drag; final supported actions depend on technical validation.
3. Watch input is locked on launch, reconnect, session reactivation, and any uncertain state.
4. The user explicitly activates Watch controls. Deactivation makes the Mac reject subsequent Watch commands immediately.
5. The Watch home screen presents connection and lock/active state, explicit Activate/Deactivate controls, feedback, and access to a separate gesture-configuration screen.
6. Users can configure gesture-to-action mappings where the OS and hardware expose suitable gestures reliably.
7. Hover-click remains optional and existing behaviour/settings are preserved.
8. The existing native macOS menu-bar experience remains available. Watch status may be reflected there if the final design supports it.

## Safety and reliability requirements

- Connection loss, app shutdown, command-channel failure, or invalid/stale input locks Watch controls.
- Locking or failure releases any Watch-originated held mouse button/drag.
- Reconnection never restores the prior active state automatically.
- No deferred queue of mouse actions is replayed after reconnection.
- AirPods pointer tracking remains independent of the Watch lock state.
- The interaction has a clear emergency release path. Its exact placement and operation need design and hardware validation.

## Acceptance criteria for a future implementation

- Cold launch and Watch reconnect result in a visibly locked state.
- Only an explicit activation action can authorize Watch-originated mouse input.
- Deactivation prevents any later command from generating a mouse event.
- Simulated and physical connection loss while dragging returns the system to a released, locked state.
- Delayed, duplicated, stale, malformed, or previously queued commands are discarded.
- AirPods pointer tracking and existing actions still work independently.
- Existing hover-click remains configurable and its existing stored setting is not silently reset.
- Gesture mappings shown as configurable correspond only to gestures verified on the supported device/OS matrix.
- Tests cover state transitions and command rejection; physical tests cover real Watch, iPhone, and Mac connectivity.

## Out of scope for this documentation phase

This phase creates no app targets, code, new dependencies, GitHub issues, milestones, or GitHub Project. No interaction mapping or communication mechanism is declared implemented or approved.