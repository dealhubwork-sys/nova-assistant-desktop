# Nova Desktop — Floating Companion HUD

Status: product and interaction specification; implementation has not started.

## Product intent

Nova should feel present while staying out of the user's way: a small, always-on-top, rounded rectangular liquid-glass companion near the top-centre of the desktop. It is a control surface for Nova, not a replacement for the full workspace.

## 1. Floating form

- Default position: top-centre, with safe margins from display edges and camera/notch areas.
- Shape: compact rounded rectangle, translucent dark glass, subtle edge light, restrained blur and soft shadow.
- Left zone: Nova wordmark/mark and a tiny five-character presence indicator (five characters total, not six).
- Centre zone: current state and a compact context-aware action strip.
- Right zone: microphone, expand/open workspace, pin/unpin, and more/settings controls.
- Draggable by a dedicated grip/empty surface; avoid accidental drags while pressing controls.
- Supports compact, expanded and hidden states; user can move it and choose whether it stays on top.
- Keyboard shortcut opens/focuses it. Escape collapses non-destructive overlays; Stop remains easy to reach.

## 2. Centre content and quick tools

The centre adapts to the current state instead of showing a crowded toolbar:

- Idle: prompt hint and quick actions (Ask Nova, Screen, Tools, Clipboard).
- Listening: clear mic state and live transcription preview only if the user enabled it.
- Thinking/searching: animated Nova orb/assistant motion, short status such as "Searching the web" or "Reading this window", and elapsed time.
- Acting: current step, target app/window, progress and Stop/Pause.
- Verifying: visible check state and result ("Checking that the file saved…").
- Needs approval: concise action summary with Approve / Cancel.
- Done: brief result and Open details.

## 3. Clipboard shelf

Provide a user-controlled clipboard history so copied text or images can be recovered later.

- Off by default until the user opts in.
- Explain that clipboard items may contain passwords, personal messages or financial information.
- Store locally, encrypted at rest where supported; never sync or send clipboard history to an AI provider by default.
- Allow pin, search, copy again, delete one item, clear all, and configurable retention.
- Never capture clipboard contents while locked or in a sensitive/private mode; provide app exclusions and a pause switch.
- Password-manager and private-browsing exclusions should be supported where detectable, with a manual exclusion list.
- Do not expose clipboard contents in screenshots, logs, telemetry or task summaries.

## 4. Screen and camera controls

- Screen understanding is opt-in per task or controlled by a clearly visible screen-sharing session state.
- Webcam is a separate, optional permission. It is OFF by default and must never activate silently.
- When camera is active, show a persistent camera indicator and a clear Stop Camera control.
- Before first use, explain what the camera sees, whether frames stay local or are sent to the selected model/provider, and why it is needed.
- No background recording, face recognition or identity inference. A camera request should be limited to the user's stated task.
- Screen and camera permissions can be revoked from the HUD and settings.

## 5. Task activity and transparency

The expanded HUD opens a vertical activity timeline, similar to a live task log:

1. Request received.
2. Plan prepared.
3. Permission/approval requested when needed.
4. Current action (app, window and concise verb).
5. Verification result.
6. Completion summary or safe stop reason.

Show progress without pretending to know an exact percentage when the work is open-ended. Keep the latest step in the compact HUD; show the full timeline in the expanded panel. Let the user pause, stop, inspect details or take over the mouse at any time.

Do not expose private chain-of-thought. Show concise action summaries, observable checks, and outcomes only.

## 6. Verify-after-action loop

Use bounded, observable verification rather than blind repeated attempts:

- Before an action, confirm the target and permission.
- Perform one small action or a small, well-defined batch.
- Capture fresh screen state and check the expected postcondition.
- If successful, continue.
- If uncertain, re-observe and try a safe correction at most a small configured number of times.
- If still uncertain, stop and explain what could not be verified; never keep retrying indefinitely.
- For destructive, financial, external-send, account/security or system-level actions, ask first and require stronger confirmation.
- Never claim a task is complete until the postcondition is observed.
- User input or a changed target interrupts the automation safely.

## 7. Motion and visual language

- Liquid-glass surface with restrained blur and luminous edge, not a heavy opaque panel.
- Smooth spring transitions with reduced-motion support and no strobing/glitch effects.
- Searching: five-character idle/search animation, subtle orbit/pulse, plus an explicit text status.
- Acting: a small progress trace or moving highlight, not a distracting full-screen animation.
- Verification: calm check animation; failure: clear amber/red status and explanation.
- Keep text high contrast and controls keyboard-accessible.

## 8. Voice and response presentation

- The companion can speak responses through the selected voice provider, with a visible mute/volume control.
- Show a clean, readable response card with optional captions/transcript.
- Voice input, voice output, screen sharing and camera each have independent controls.
- Searching/research responses should show source cards or concise progress labels where available, then a structured answer.

## 9. Suggested layout

```
┌────────────────────────────────────────────────────────────────┐
│ NOVA  •  five assistants     [state / action / prompt]   [mic] │
│                              [Screen] [Clipboard] [Tools] [⋯]   │
└────────────────────────────────────────────────────────────────┘

Expanded activity:
  ✓ Request understood
  ✓ Plan prepared
  ◉ Opening TradingView…
  ○ Checking chart workspace…
  [Pause] [Stop] [Take control]
```

## 10. Acceptance criteria

- HUD remains on top only when the user enables that preference and can be hidden immediately.
- Position, size and compact/expanded state persist across restarts.
- It does not steal keyboard focus while idle.
- Five-character identity is consistent with the product (Nova plus four assistants).
- Clipboard history is opt-in, locally controlled, searchable and deletable.
- Camera is off by default, permission-gated and visibly active when in use.
- Every computer action has a visible status and Stop/Pause path.
- Verification is bounded, checks observable outcomes and safely stops on uncertainty.
- Reduced-motion and keyboard-only operation work.
- Screen-reader labels, focus order and high-contrast text are provided.
- Tests cover pin/unpin, drag, hide/show, clipboard opt-in/clear, camera permission states, task timeline, stop, and failed verification.

## Scope note

This document describes intended Nova Desktop behavior. It does not claim these features are implemented. The current upstream-derived desktop bar, screen-sharing and computer-control capabilities must be audited and adapted before implementation; preserve upstream licensing and attribution.
