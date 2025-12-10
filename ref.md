# Reference: VueVN V1 Analysis

This document analyzes the legacy V1 codebase (`VueVN-main`) to inform the development of Vylos V2.

## Core Architecture
The V1 engine relies on a **Simulation Pattern**.
- **Events are Functions**: Story segments are async functions.
- **Simulation**: Before an event is played, it is "simulated" safely. The code runs through, creating a list of **Actions** (Text, Choice, Jump) and capturing the **State** at each step.
- **Playback**: The actual game loop just iterates over these pre-calculated Actions, restoring the State and waiting for User Input.

**Benefit**: allows robust "Rollback" and "History" features because every state change is deterministic and recorded.
**Goal for V2**: Refine this system. Ensure the "Simulation" phase is fast and side-effect free.

### CRITICAL REVIEW: Simulation Pattern Issues
**User Feedback**: The V1 Simulation system caused significant bugs with navigation (Go Back / Go Next), especially when crossing Event boundaries.
**Analysis**:
- Pre-calculating an entire event can be fragile if the event is dynamic or depends on user interaction that wasn't simulated (e.g. side effects).
- Restoring state from a simulation queue when moving *between* events is complex.
- **Alternative**: Consider a **Just-In-Time (JIT) Execution** model with **State Snapshots**.
    - Execute code line-by-line.
    - Take a full state snapshot (Pinia) before every user interaction (text/choice).
    - "Back" simply restores the previous snapshot.
    - "Next" just continues execution.
    - Removes the need for a complex "Simulator" class.

## Time System (`TimeHelper.ts`)
- Uses standard JS `Date` object mapped to a game state (Hour/Day/Month/Year).
- **Sleep Logic**: Hardcoded to wake up at 7:00 AM the next day if sleeping after 21:00 or before 4:00.
- **Goal for V2**: Make this more configurable. The logic should be in a `TimeSystem` class that allows different "schedules" or "day transitions" (e.g., passing out, naps).

## State Management (`stores/gameState.ts`)
- **Pinia** is used for persistence.
- **GameState**:
  - `player`: Name, stats.
  - `location_id`: String ID of current location.
  - `flags`: Dictionary of boolean/string flags for story logic.
  - `gameTime`: The time object.
- **Goal for V2**: Keep Pinia. Structured `GameState` is good. Add typing for `flags` or a better "Quest/Objective" tracking system beyond simple flags.

## Action Execution (`ActionExecutor.ts`)
- Handles the loop: `Simulate -> Store Actions -> Play Actions`.
- Supports:
  - `SHOW_TEXT`
  - `SHOW_CHOICES`
  - `JUMP` (Branching)
- **Goal for V2**: Add more action types (e.g., `PLAY_SOUND`, `CHANGE_BG`, `CHAR_ANIM`). Ensure the `Simulate` runner cleanly separates logic from UI side effects.

## Legacy Build & Generation System (`VueVN-main/scripts`)
V1 used a complex **Code Generation** strategy to handle "Shadowing" (overriding engine files with project files).
- **Technique**: "Differential Exports".
- **Process**:
    1. Scripts (`scripts/generate/*.cts`) scan both `engine_src` and `projects/X`.
    2. They verify which files exist in the project folder.
    3. They write new `.ts` files in `src/generate/` that re-export the correct version (Project > Engine).
    4. The app imports from `@generate/...`.
- **Pros**: Explicit, works with standard TS.
- **Cons**: heavy pre-process step (`npm run generate`), clutter, brittle watch mode (`chokidar` complexity).

**Goal for V2**: Replace this with a **Vite Plugin**.
- Use `resolveId` and `load` hooks in Vite.
- "Shadowing" happens in memory / at resolution time.
- No physical file generation.
- Imports like `@vylos/core` will automatically resolve to the Project version if it exists, or fall back to Core.

## UI Components
- Standard Vue components.
- `Default UI`: Need to recreate standard VN interface (Textbox, Choice Overlay, Save/Load Menu).
