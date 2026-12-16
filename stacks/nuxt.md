# Nuxt

## Scaffold

`pnpm create nuxt@latest` with the minimal template. Skip the module prompts (ESLint, test utils, etc.) unless the user asked for them. Check current prompts in the Nuxt docs.

## Layout

Nuxt's default folders clash with FSD (its `pages/` is routing, FSD's `pages` is a layer). Remap them in `nuxt.config.ts`; look up current option names (`srcDir`, `dir`) in the Nuxt docs.

- `srcDir` is `src/`. `src/app/` holds `app.vue`, `routes/` (Nuxt's pages dir), `layouts/`, `middleware/` and `plugins/`.
- FSD layers (`widgets`, `features`, `entities`, `shared`) sit next to it in `src/`.
- `server/` stays at the project root, outside FSD.
- Nuxt already aliases `@` to `srcDir`. Don't add a second alias.
- Component files are kebab-case: `user-card.vue`, used as `UserCard`.

## Auto-imports

Turn off auto-imports of components and of composables/utils. Steiger can only check imports it can see. Import Vue APIs from `vue` and Nuxt composables from `#imports`.

## TypeScript

Nuxt generates the tsconfigs. Set the compiler options from step 4 through `nuxt.config.ts`'s `typescript` options, not by editing generated files. The `typecheck` script is `nuxt typecheck`; it needs `vue-tsc` and `typescript` installed.

## Biome and Vue

Check Biome's docs for current `.vue` support and enable it if it's available. If Biome can't lint `.vue` files fully, tell the user which rules only apply to `.ts` files. Biome must ignore `.nuxt/` and `.output/`.

## Overrides

SFCs have an implicit default export; that's fine. Turn off `style/noDefaultExport` for `*.config.ts`, `src/app/middleware/**`, `src/app/plugins/**` and `server/**`.

## Tailwind

`pnpm add tailwindcss @tailwindcss/vite`, add the plugin to `vite.plugins` in `nuxt.config.ts`, add the global CSS to the `css` option.

## Motion

`pnpm add motion-v`. Import from `motion-v`. Skip its Nuxt module: it only adds auto-imports. The "never framer-motion" rule maps to: don't use other Vue animation libraries for what Motion covers.
