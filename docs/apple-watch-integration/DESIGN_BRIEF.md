# Design Brief

**Status:** Direction for future concepts, not a specification of implemented screens.

## Product context

AirCursor is currently a native SwiftUI macOS menu-bar utility. The proposed Watch addition should feel like a small, direct companion interaction rather than a replacement for the existing Mac application. The Mac remains the event-producing host; the Watch is an intended deliberate input surface; AirPods head motion independently positions the pointer.

## Watch information architecture

### Home screen

Show connection state and the locked/active state prominently. Provide an explicit Activate or Deactivate control, clear action feedback, and an entry to gesture configuration. Default state must read as locked. Do not rely on color alone to convey state.

### Gesture configuration

Use a separate screen for mappings. List only gestures demonstrated to be available and reliable on the chosen watchOS/device set. Pair each gesture with its assigned mouse action and offer a way to restore a safe default. Do not copy the poster's proposed gesture names as technical commitments.

## Mac experience

Preserve the menu-bar-first pattern and current head-tracking controls. If Watch status is added, distinguish Watch input lock/connection from AirPods tracking status. Avoid collapsing them into a single “active” indicator because the input paths are independent.

## Visual direction

The supplied [poster reference](images/poster-reference.png) suggests warm ivory surfaces, deep navy type, teal status accents, restrained amber details, fine annotation lines, and polished technical illustration. Use these as inspiration for original editable diagrams and future UI concepts. The poster contains illustrative device and screen renderings; it is **not** a screenshot of the current application and does **not** document a verified system architecture. Its gesture examples are conceptual only.

Create original assets for this project. Keep system diagrams technically accurate and editable. Use Apple Human Interface Guidelines as the platform-specific authority; the poster is a style cue only. No new images are generated in this phase.

## Review questions

- Can locked and active states be understood without interpreting color?
- Is deactivation reachable in one obvious action?
- What feedback is available when the transport is disconnected or inactive?
- Does the Mac menu provide complementary status without confusing Watch state with AirPods head tracking?
- Are gesture choices based on measured hardware support rather than illustrative mockups?