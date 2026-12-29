# Fighter z — Co-Dev Rules
- **Rig Type**: Strictly R6 (`Enum.HumanoidRigType.R6`).
- **Source Root**: Always edit files inside `src/client`, `src/server`, and `src/shared`.
- **Combat Philosophy**: Grounded, heavy boxing/street-fighting (*Sifu*, *Stand Out*, *Untitled Boxing Game*) — no air-juggles or floaty knockups.
- **Animations**: Store all `rbxassetid://` IDs in `src/shared/Animations.luau` and keep `Humanoid.HipHeight = 0` during normal locomotion.

