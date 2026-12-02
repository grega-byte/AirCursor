# Safety Model

**Status:** Requirements for a future implementation. No Watch control code currently exists in the checkout.

## Safety invariant

A Watch command may cause a mouse event only while the Watch input controller is explicitly active, its transport/session is currently valid, and the command passes freshness and schema checks. Any uncertainty moves Watch input to locked. AirPods pointer tracking is a separate input path and remains independently controlled.

## State model

| State | Watch commands | Entry conditions | Required behaviour |
|---|---|---|---|
| Locked | Rejected | Initial launch, explicit deactivate, reconnect, invalid session, failure | No Watch-originated mouse action; no pending action queue |
| Active | Eligible for validation | Explicit user activation after a valid live connection | Validate each command again immediately before dispatch |
| Disconnected/Unknown | Rejected | Reachability lost, session inactive, timeout, transport error | Transition to locked; release Watch-held drag/button if one is tracked |
| Releasing | No new commands | Deactivation/failure while a button is held | Send one idempotent release attempt; report/recover if result is uncertain, then locked |

“Active” is not proof that a command is fresh or that the connection remains healthy. Every event needs its own validation.

## Command handling requirements

- Do not use a durable queued-transfer API for actions. Treat it as unsuitable unless a later proof shows it cannot replay commands.
- Include a session/activation generation and monotonic sequence or equivalent freshness token; reject duplicates, old generations, and expired messages. Exact wire format remains open.
- On every connection or application-session reactivation, clear active state and require explicit activation again.
- Deactivation must synchronously close the authorization gate before any asynchronous cleanup or UI update.
- Only permit a finite allowlist of commands; reject unknown values, malformed payloads, and unsupported gesture mappings.
- Drag should be modeled as explicit begin/end state rather than a blind toggle where possible; an end/release must be idempotent.
- Never let a Watch failure disable or reactivate AirPods head tracking.

## Failure and emergency release

The existing application already releases a tracked left-button hold on shutdown, sleep, head-tracking pause, and headphone motion disconnect in inspected code. Those are current AirPods/app lifecycle behaviours and do not yet prove Watch failure handling. A Watch controller must call its release path on deactivation, transport loss, app shutdown, and any command/state inconsistency.

A hard crash or force termination may bypass normal cleanup. The design must not claim guaranteed release until tested and an OS-level recovery strategy is established. Evaluate avoiding long-lived holds, short bounded drag leases/heartbeats, and a watchdog or other supported recovery path. These are candidates, not selected mechanisms. Provide a clear user-visible emergency release action on the Watch and/or Mac after usability and accessibility review.

## Required verification matrix

Test: launch locked; activate/deactivate; loss while idle; loss during held drag; iPhone/watch switching; sleep/wake; app quit; transport timeout; malformed, duplicate, stale and delayed commands; reconnection; Watch app suspension; Mac app termination/crash; and concurrent AirPods motion. Use fault injection for protocol logic and physical hardware for actual disconnect and process lifecycle behaviour.