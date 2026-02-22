# Input Change Request Specification

## Purpose

This document defines the required structure for requesting modifications
to Unity Input System actions (`*.inputactions`).

AI agents are NOT allowed to directly modify files inside:

Assets/Input System/

Instead, they must generate a structured request using this format.

A human developer is responsible for reviewing and applying the changes
inside the Unity Editor.

---

## Request Template

When requesting a new input action or modification,
the following fields must be completed.

---

# 1. Action Overview

Action Name:
(e.g., Dash)

Action Map:
(e.g., Player)

Action Type:
- Button
- Value
- PassThrough

Expected Control Type:
(e.g., Button, Vector2, Axis, etc.)

---

# 2. Control Schemes

Specify which control schemes this action applies to:

- Keyboard & Mouse
- Gamepad
- Other (specify)

---

# 3. Bindings

List all bindings clearly.

Example format:

Keyboard:
- Path: <Keyboard>/leftShift
- Interactions: Tap
- Processors: None

Gamepad:
- Path: <Gamepad>/buttonSouth
- Interactions: None
- Processors: None

If composite bindings are required (e.g., 2D Vector),
explicitly describe each part.

---

# 4. Interactions

If applicable:

- Tap
- Hold
- Press (PressOnly / ReleaseOnly)
- SlowTap
- MultiTap
- Custom (describe)

---

# 5. Processors

If applicable:

- Deadzone
- Normalize
- Scale
- Invert
- Custom (describe)

---

# 6. Expected Runtime Usage

Describe how the action will be used in code.

Example:

- Polled each frame
- Subscribed via callback
- Triggers ability system
- Requires buffering
- Requires cooldown logic

---

# 7. Related Code Changes

List related C# files that depend on this action.

Example:

- PlayerInputHandler.cs
- DashAbility.cs

---

# 8. Validation Checklist

Before merge, confirm:

[ ] Action Map exists
[ ] Action name matches runtime usage
[ ] Bindings correctly assigned
[ ] Control schemes verified
[ ] No duplicate action names
[ ] Project compiles
[ ] Input works in Play Mode

---

# 9. Example Request

Example:

Action Name: Dash
Action Map: Player
Action Type: Button
Expected Control Type: Button

Keyboard:
- Path: <Keyboard>/leftShift

Gamepad:
- Path: <Gamepad>/buttonSouth

Runtime Usage:
Triggers DashAbility, must support callback subscription.
