# Vite + Vue

## Scaffold

`pnpm create vue@latest` with TypeScript and Vue Router. Skip ESLint, Prettier and the test runner prompts unless the user asked for tests. Check current prompts in the create-vue docs.

## Routing

Vue Router owns routing. Route components live in `src/app/routes/` and stay thin.

## Layout

- `src/app/` holds `main.ts`, the root component, router setup and routes.
- FSD layers (`widgets`, `features`, `entities`, `shared`) sit next to it in `src/`.
- Component files are kebab-case too: `user-card.vue`, registered and used as `UserCard`.

## Biome and Vue

Check Biome's docs for current `.vue` support and enable it if it's available. If Biome can't lint `.vue` files fully, tell the user which rules only apply to `.ts` files.

SFCs have an implicit default export; that's fine. `noDefaultExport` still applies to `.ts` files.

## Tailwind

`pnpm add tailwindcss @tailwindcss/vite`, add the plugin to `vite.config.ts`, import the global CSS in `main.ts`.

## Motion

`pnpm add motion-v`. Import from `motion-v`. The "never framer-motion" rule maps to: don't use other Vue animation libraries for what Motion covers.
