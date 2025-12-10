# Sample Project Specification: The "Advanced Core" Sample

This sample will serve as the reference implementation for Vylos V2, demonstrating the improved architecture, particularly the **JIT/Snapshot** execution model and **Shadowing** system.

## Concept: "The Double Life" (Working Title)
A compact slice-of-life VN that touches on all core engine features without excessive content scale.
**Setting**: A near-future apartment complex.
**Characters**:
- **Player (MC)**: Can customize stats (Energy, Money, Social).
- **Neighbor (Love Interest)**: Relationship value changes based on choices.
- **Vendor (Shop)**: Demonstrates economy.

## Core Features to Demonstrate

### 1. The Shadowing System (File Structure)
- **Goal**: Show how to override Core components.
- **Implementation**:
    - `packages/core/src/components/textbox.vue` (Default)
    - `examples/advanced/src/components/textbox.vue` (Custom style)
    - The sample must correctly load the *custom* one automatically via Vite aliases.
- **Legacy Ref**: The V1 sample used heavy location-nesting (`locations/bedroom/events/...`). V2 should keep this clean structure:
    ```
    src/
      locations/
        bedroom/
          actions/ (Interaction defs)
          events/  (Narrative flows)
          assets/  (Images)
          texts/   (i18n strings)
    ```

### 2. JIT Navigation & Snapshots
- **Goal**: Prove the new "Go Back" robustness.
- **Scenario**:
    - **Event A**: "Morning Routine". Choice: Eat Breakfast (Energy+) or Skip (Time+).
    - **Transition**: Move to Hallway.
    - **Event B**: "Encounter Neighbor".
    - **Test**: Player clicks "Back" in Event B. The engine must seamlessly restore the state of Event A (Check if Energy/Time values revert correctly).
- **Logic Ref**: V1 used `try_sleep` action to trigger `sleep` event. V2 should replicate this "Action -> Trigger Flag -> Event" pattern but cleaner.

### 3. Advanced State (Pinia)
- **Flag System**: Track `met_neighbor`, `bought_gift` using `state.flags`.
- **Numeric Stats**: `money`, `energy`, `relationship` (0-100).
- **Time System**:
    - Show `TimeSystem` advancing hours automatically after actions.
    - Day/Night cycle visualized (CSS class on background or reactive UI).
    - **Logic Ref**: V1 `TimeHelper.sleep(state.gameTime)` reset daily activities. V2 should have a `DayCycle` manager.

### 4. Custom Minigame (Component Integration)
- **Goal**: Show dynamic component mounting during an event.
- **Scenario**: "Fixing the Fuse Box".
    - Event pauses.
    - Mounts `<FuseBoxGame />`.
    - User clicks switches.
    - On success: Event resumes, `lights_on = true`.
- **Logic Ref**: V1's `timing_event` setup can be improved by simply awaiting a Component result: `await engine.runMinigame(FuseBoxGame)`.


## Location Structure
- **Bedroom**: Hub. PC (Save/Load), Bed (Sleep -> Next Day).
- **Hallway**: Connector.
- **Coffee Shop**: Social Hub. (Ref: V1 `cafe` location with 'dating' events).
- **Shop**: Economy test (Buy items).

## Technical Requirements for Sample
- Must use `unplugin-vue-router` or similar for file-based routing if applicable (or custom Engine routing).
- Must have strict TypeScript types for `GameState`.
- Must include Unit Tests proving the "Back" function works across boundaries.
