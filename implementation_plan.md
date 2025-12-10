# Vylos - Implementation Plan

## Goal Description
Create a **highly extensible**, code-first framework for building "Sandbox" style Visual Novels using Vue 3 and TypeScript.
Distributed as an NPM package with a CLI (`vylos`). Supports "Location-First" file organization and explicit plugin overrides.

## User Review Required
> [!IMPORTANT]
> **Project Name**: Vylos.
> **CLI Command**: `vylos`.
> **Asset Handling**: Assets will live inside their respective location folders (e.g., `locations/Bedroom/assets/bg.jpg`).

## Proposed Architecture

### 1. Repository Structure (Monorepo)
- `packages/core`: The main NPM package (`@vylos/core`).
    - `cli/`: `vylos` command logic.
    - `engine/`: Core logic (State, Time, Events).
    - `components/`: Default UI.
- `examples/classic`: Sample Project 1 (House/Neighbor).
- `examples/phone`: Sample Project 2 (Phone OS).

### 2. User Project Structure (Location-First)
- `vylos.config.ts`: Main configuration.
- `plugins/`: Overrides.
- `locations/`:
    - `Bedroom/`:
        - `definition.ts`: Room stats.
        - `assets/`: Images/Audio.
        - `events/`: **Logic**.
            - `FirstDate.ts`: The code that runs.
        - `texts/`: **Content**.
            - `FirstDate/`:
                - `en.ts`: "Hello..."
                - `fr.ts`: "Bonjour..."

### 3. The "Plugins" System (Explicit Overrides)
- `plugins/` mirrors the framework structure for overrides.

### 4. Core Engine Features
- **Recursive Location Loader**: Scans `locations/**`.
- **Event Discovery**: Auto-registers events.
- **i18n**: Native support via `texts/` folders.

## Tech Stack
- **Core**: Vue 3, TypeScript, Pinia.
- **Styling**: TailwindCSS.
- **Build**: Vite.

## Verification Plan
- **Text Loading**: Verify that `FirstDate.ts` can easily load strings from `texts/FirstDate/en.ts`.
