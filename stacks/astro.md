# Astro

## Scaffold

`pnpm create astro@latest <name>` with the minimal template and strict TypeScript. Check current flags with `--help`.

## Layout

- Routes live in `src/pages/`. Keep page files thin.
- FSD layers (`widgets`, `features`, `entities`, `shared`) sit next to it in `src/`. Layouts and global CSS go in `src/app/`.
- `src/pages` clashes with FSD's `pages` layer name. Make Steiger ignore it.
- Astro reads the `@` alias from `tsconfig.json`. Nothing to add in `astro.config`.

## Tailwind

`pnpm astro add tailwind`, then import the global CSS in the base layout.

## Overrides

Turn off `style/noDefaultExport` for `astro.config.*`. Biome only partly checks `.astro` files: turn on what the current Biome version supports for them, and don't add ESLint to cover the rest.

## Motion

CSS first. Use the motion package only inside a React island (`pnpm astro add react`), importing from `motion/react`. Don't add React just for animation that CSS can do.
