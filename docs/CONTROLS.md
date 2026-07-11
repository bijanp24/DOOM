# Controls Plan

The project should support both modern mouse + keyboard play and fully keyboard-only play.

## Input Goals

- Preserve classic DOOM feel.
- Add modern freelook without making keyboard-only play second-class.
- Keep controls configurable and persist them in user settings.
- Allow menu navigation without a mouse.

## Default Mouse + Keyboard Profile

| Action | Default |
| --- | --- |
| Move forward | `W` |
| Move backward | `S` |
| Strafe left | `A` |
| Strafe right | `D` |
| Turn / aim X | Mouse X |
| Look up/down | Mouse Y |
| Fire | Left mouse |
| Use | `E` |
| Run | `Shift` |
| Previous / next weapon | Mouse wheel |
| Flashlight | `F` |
| Center view | `C` |
| Toggle third person | `V` |
| Toggle renderer/debug mode | Developer-only keybind |

## Keyboard-Only Profile

| Action | Suggested Default |
| --- | --- |
| Move forward/back | Arrow Up / Arrow Down |
| Turn left/right | Arrow Left / Arrow Right |
| Strafe left/right | `,` / `.` or `A` / `D` |
| Look up/down | `Page Up` / `Page Down` |
| Center view | `Home` |
| Fire | `Ctrl` |
| Use | `Space` |
| Run | `Shift` |
| Flashlight | `F` |
| Third person | `V` |

## Freelook Settings

- Enable/disable freelook.
- Mouse sensitivity X/Y.
- Keyboard look speed.
- Invert Y.
- Pitch clamp.
- Center view on movement or weapon fire, optional classic behavior.

## Autoaim Modes

- `classic`: original-style DOOM autoaim.
- `assist`: reduced vertical assistance near current pitch.
- `off`: player shots follow camera pitch directly.

Enemy attacks should continue using monster-specific aiming rules and should not automatically inherit the player's freelook state.

## Flashlight Controls

- Default key: `F`.
- Modes:
  - toggle
  - hold
- Settings:
  - intensity
  - range
  - cone angle
  - color temperature
  - first-person camera attachment
  - third-person player/weapon attachment

## Third-Person Controls

- Default key: `V`.
- Adjustable camera distance.
- Adjustable shoulder side.
- Collision pullback to avoid clipping through walls.
- Optional independent horizontal camera orbit can be considered later, but initial third-person mode should follow the player's aim direction.

