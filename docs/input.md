# Input state and named action mapping (`engine/input`)

`engine/input` provides the pure-logic engine-facing input slice (BE-080..084) with no
globals, no native/OS/SDL calls, and no runtime integration yet. It consumes normalized
`platform.PlatformEvent` values fed by the host/runtime and exposes low-level
keyboard/mouse/gamepad state plus named actions. The package depends only on `core` and
`platform`.

Gameplay code should query named actions (`action_down` / `action_pressed` /
`action_released`) rather than raw key codes; low-level key/button/pad queries are
available for tools, editors and explicit low-level APIs.

## Event ingestion model

Runtime order per frame (contract §7.1):

1. `Input.begin_frame()` — starts the input apply phase, resets per-frame mouse motion
   (`mouse_delta`) and `wheel_delta` accumulate values, clears the previous fixed-step edge
   snapshot, and arms edge consumption for the frame. Held state and pending edges are not
   cleared.
2. `Input.apply_event(event)` for each normalized platform event of the frame.
3. `Input.end_frame()` — ends the apply phase; pending edges stay latched until consumed by
   a fixed step.
4. `Input.begin_fixed_step()` once per fixed simulation step.

Applying events outside this order is tolerated but callers must follow the contract above;
events applied after a frame's first fixed step remain pending until the next frame's first
fixed step.

Event handling:

- `KeyChanged`: `pressed = true, repeat = false` sets held and latches a pressed edge only
  if the key was not already down; duplicate presses are ignored. `repeat = true` events
  never change state or re-trigger pressed. `pressed = false` clears held and latches one
  released edge if the key was down; releases for non-held keys and `KeyCode.Unknown` are
  ignored.
- `MouseMoved`: updates current window-relative position (logical pixels, top-left origin,
  +X right, +Y down) and accumulates `dx`/`dy` into the frame delta.
- `MouseButtonChanged`: updates position and button held/pressed/released using the same
  down/edge rules; `MouseButton.Unknown` is ignored.
- `MouseWheel`: accumulates `delta_x`/`delta_y` into the frame wheel delta (positive y =
  wheel up/away from user).
- `GamepadConnected` / `GamepadDisconnected` / `GamepadButtonChanged` /
  `GamepadAxisMoved`: per-`GamepadId` state. Sticks are clamped to `[-1, 1]`, triggers to
  `[0, 1]`; non-finite axis/mouse payloads are ignored. Events for unknown or disconnected
  pads are ignored. Duplicate connect for an already connected pad is ignored. Disconnect
  clears held buttons/axes and latches released edges for held buttons (pending presses stay
  latched); reconnect starts with clean zero state and no edges.
- `WindowFocusChanged`: see focus policy below. Quit/close/resize/unhandled events are
  ignored.

## Frame and fixed-step edge semantics (contract §7.1)

The input tracks **held** state continuously and **pending** pressed/released edges latched
since the last fixed-step consumption.

- Pending edges accumulate across any number of frames with zero fixed steps; they are
  never dropped.
- The **first** `begin_fixed_step` after a `begin_frame` publishes all pending edges as the
  current fixed-step snapshot (`key_pressed`/`released`, `mouse_button_*`,
  `gamepad_button_*`, `action_pressed`/`released`) and clears pending edges/flags.
- Subsequent catch-up `begin_fixed_step` calls in the same frame clear the step snapshot
  (pressed = released = false) and expose held state only.
- `begin_frame` clears the step snapshot and arms the first-fixed-step consumption flag;
  it does not clear pending edges or held state.
- All queries read the current snapshot/held state and are stable during a fixed step;
  systems in the same fixed step observe identical values.
- Press + release before the next consuming fixed step latches **both** `pressed` and
  `released` for that step while held is false. Press, release, press before the next step
  latches both edges with held true. Multiple transitions before a step collapse into two
  boolean latches; there is no event queue.

Held state updates immediately when events are applied, so a press with zero fixed steps is
already `key_down`/`action_down`; its `pressed` edge appears only after the consuming fixed
step.

## Named action mapping

`ActionMap` maps case-sensitive non-empty action names to one or more physical bindings;
bindings within an action combine with **OR** semantics. Action state is computed at the
action level: an action's held state is true if any binding is active; `action_pressed` /
`action_released` latch when the aggregate held state transitions false→true / true→false
(so handing off between two held bindings does not re-trigger pressed or release the
action).

Bindings (`InputBinding`):

- Keyboard key (`add_key`).
- Mouse button (`add_mouse_button`).
- Gamepad button (`add_gamepad_button` for any connected pad, or
  `add_gamepad_button_for_pad` for one `GamepadId`).
- Gamepad axis with `AxisDirection.Positive`/`Negative` and explicit threshold
  (`add_gamepad_axis` / `add_gamepad_axis_for_pad`). Active when
  `value >= threshold` (Positive) or `value <= -threshold` (Negative); `DEFAULT_AXIS_THRESHOLD`
  is `0.5`. Any-pad axis bindings are active if any connected pad satisfies the threshold;
  disconnected pads read axis 0.0.

Configure the map before passing it to `Input.with_map(move map)`; it is then treated as
immutable data (inspect with `Input.action_map()`). Actions are created implicitly by adding
bindings, or explicitly with `add_action`. Validation failures are `core.Error` with stable
codes and `context.field`:

- Empty action name → `INVALID_ARGUMENT`, field `"action"`.
- `KeyCode.Unknown` → `INVALID_ARGUMENT`, field `"key"`; `MouseButton.Unknown` →
  `INVALID_ARGUMENT`, field `"button"`.
- Axis threshold non-finite, `<= 0`, or `> 1` → `INVALID_ARGUMENT`, field `"threshold"`.
- Duplicate action declaration (`add_action` twice) → `DUPLICATE_ID`, field `"action"`.
- Duplicate identical binding on the same action → `DUPLICATE_ID`, field `"binding"`;
  distinct bindings on the same action are allowed and OR-combined.

Unknown action queries (`action_down`/`action_pressed`/`action_released`) return `false`
(they are not errors). Action names are exact and case-sensitive.

## Focus and disconnect policy

- Input starts focused by default (`focused() == true`), so injected tests need no window
  focus event.
- Focus loss (`WindowFocusChanged { focused: false }`) clears held keyboard keys and mouse
  buttons, resets per-frame mouse delta/wheel, and latches released edges (so actions
  bound to them report held=false, pressed=false, released=true on the next consuming fixed
  step). Gamepads are unaffected by focus loss and follow their own connect/disconnect
  lifecycle.
- While unfocused, keyboard and mouse events are ignored. Gamepad events continue to be
  processed.
- Refocus (`focused: true`) starts with no held keyboard/mouse state and no stale edges;
  new presses produce normal edges.
- Gamepad disconnect releases held buttons/axes for that pad and latches released edges
  for bound actions; events for the disconnected pad are ignored until a clean reconnect.

## API summary

- Construction: `Input.new()` (no actions), `Input.with_map(move map)`, `ActionMap.new()`;
  `Input.action_map()`, `Input.focused()`.
- Frame/step: `Input.begin_frame()`, `Input.apply_event(event)`, `Input.end_frame()`,
  `Input.begin_fixed_step()`.
- Low-level queries: `key_down/key_pressed/key_released`, `mouse_button_down/pressed/released`,
  `mouse_position() -> (f32, f32)`, `mouse_delta() -> (f32, f32)`,
  `wheel_delta() -> (f32, f32)`, `gamepad_connected`, `gamepad_button_down/pressed/released`,
  `gamepad_axis` (clamped; 0.0 when disconnected/unknown).
- Action queries: `action_down(action)`, `action_pressed(action)`,
  `action_released(action)`.
- `ActionMap`: `add_action`, `add_key`, `add_mouse_button`, `add_gamepad_button`,
  `add_gamepad_button_for_pad`, `add_gamepad_axis`, `add_gamepad_axis_for_pad`,
  `has_action`, `action_count`, `binding_count`.

## Implemented

- Keyboard, mouse (position/delta/wheel/buttons) and multi-gamepad state from injected
  `PlatformEvent`s with repeat suppression, clamping and non-finite filtering.
- Pending-edge latching and first-fixed-step consumption semantics across zero-step frames,
  single steps and catch-up steps; press+release edge latching.
- Named action map with OR bindings across keyboard, mouse, gamepad buttons and gamepad
  axis directions/thresholds (any-pad or specific-pad), config validation errors with field
  context, and unknown-action false queries.
- Focus-loss keyboard/mouse release policy and per-pad disconnect/reconnect policy.
- VM tests in `engine/input/input_tests.blood`.

## Deferred

- Runtime integration (wiring `Input` into `engine/runtime` hooks/`advance` and platform
  event pumps), platform SDL event translation (BE-005), action config JSON/schema/file
  loading, rebinding UI/editor, text/IME input, and audio/physics/examples.
- `end_fixed_step`/explicit snapshot object API, multiple edge queues per step (only boolean
  latches exist), action deadzones/response curves beyond threshold, and gamepad
  vibration/rumble.
- Native execution/FFI remains blocked by the missing toolchain/SDL3; all checks are VM-only.
