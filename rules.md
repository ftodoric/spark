# Project rules

## Project

- Stack: <!-- filled in at setup -->
- Commands: <!-- filled in at setup -->

Formatting, naming, imports and layer rules are enforced by Biome, Steiger and TypeScript. Run them; don't restate them here. The rules below are the ones tooling can't check.

## Architecture

- Feature-Sliced Design. `src/` holds `widgets`, `features`, `entities`, `shared`. Layers are optional; don't create empty ones.
- The framework owns routing. Route files stay thin: fetch data, compose widgets and features.
- Pages-first: code lives where it's used until something else actually reuses it. Don't extract early.
- Each slice exposes its public API through `index.ts`. Import other slices only through that.

## Code

- Comments explain why, never what. Only comment hidden constraints, workarounds or surprising side effects.
- No commented-out code.
- Booleans start with `is`, `has` or `should`.
- SCREAMING_SNAKE_CASE only for module-level, never-changing primitives (`MAX_RETRIES = 3`). Everything else is camelCase.
- A file is named after its main export: `user-card.tsx` exports `UserCard`.

## Styling and motion

- Tailwind v4, CSS-first. Tokens live in `@theme` in the global CSS. No `tailwind.config` file.
- Simple hovers and fades use Tailwind/CSS transitions.
- The motion package is for layout, exit, gesture and sequenced animation only.
